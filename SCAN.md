# Codebase Scan

## (a) Packages and Responsibilities

### `cmd/tuiclicker` — entry point
Loads save file (or creates new game), applies offline progress, launches the Bubbletea program with alt-screen + mouse-cell-motion. No game logic here.

### `cmd/simulate` — balance validator
Simulates 30-clicks/min play to validate cost curves: checks no brick walls (cost ratio ≤ 5×), flesh unlock ≤ 3 minutes. Run before committing balance changes.

### `internal/model` — game logic
Single source of truth. Sub-files:

| File | Responsibility |
|---|---|
| `model.go` | `GameModel` struct; `Init`/`Update`/`View` Bubbletea triad; all event dispatch |
| `resources.go` | `ResourceType` enum (Blood=0, Flesh=1, Bones=2); `ResourceLedger` with Amounts/Rates arrays; formatting helpers |
| `zones.go` | `ZoneType` and `TabID` enums; zone offset constants for hit-test math |
| `mutations.go` | `MutationDef` (static) + `MutationState` (runtime); purchase logic; branch-yield/harvester-buff multipliers |
| `harvesters.go` | `HarvesterDef` (static) + `HarvesterState` (runtime); `RecalcAllRates`; purchase logic |
| `tick.go` | `TickMsg` (1 Hz); `saveCmd` (async snapshot); flash-clear message types |
| `save.go` | `ToSaveData`/`FromSaveData` adapters; `FormatOfflineMsg`; `WithOfflineMsg` |

### `internal/ui` — presentation
Pure rendering; no game state mutations.

| File | Responsibility |
|---|---|
| `art.go` | ASCII creature art, 4 tiers × 3 branches = 12 variants |
| `styles.go` | 16-color Lipgloss palette |
| `panels.go` | Renders 5 panels: resources, creature, zones, mutations, harvesters |
| `layout.go` | 3-column layout assembler; produces final terminal string |

### `internal/balance` — constants
All numeric constants: cost scales, base costs, harvest yield, harvester rates, creature tier thresholds, offline cap. Validated by `cmd/simulate`.

### `internal/persistence` — save/load
Atomic write (temp-file + same-dir rename); JSON marshal/unmarshal; offline progress calculation (rates × elapsed, capped at 4 h). No references to `GameModel` — only operates on `SaveData`.

---

## (b) Race Conditions

**The game loop has no races by design.** Bubbletea's MVU model serializes all mutations through `Update()` on a single goroutine; `View()` uses a value receiver, enforcing read-only access.

The one place where a goroutine crosses a boundary is the async save path:

```
model.go:170   return m, tea.Batch(doTick(), saveCmd(m))
tick.go:42-44  func saveCmd(m GameModel) tea.Cmd {
                   return func() tea.Msg {
                       sd := ToSaveData(m)   // ← snapshot taken here
```

`saveCmd` receives `m` by value — a full copy of `GameModel` — before Bubbletea dispatches the closure to a goroutine. `ToSaveData` (save.go:13-31) copies every field it touches into a fresh `persistence.SaveData` struct (plain value types: `[3]float64` arrays, `[]int` slices allocated fresh). The goroutine therefore operates on data that is structurally independent of the live model. No pointer aliases, no shared slice headers.

**Potential latent race — slice identity in `saveCmd` closure:**

`GameModel.MutationStates` and `HarvesterStates` are `[]MutationState` / `[]HarvesterState` slices (save.go:21-31, harvesters.go:22). When `m` is copied into `saveCmd` the slice headers (pointer + len + cap) are copied, but the backing arrays are shared with the model that `Update()` continues to evolve. `ToSaveData` iterates those slices before returning, so in practice the goroutine reads the backing array while `Update()` could be writing to it on the main goroutine.

Concretely:

- **`save.go:21-28`** — `ToSaveData` reads `m.MutationStates[i].PurchaseCount` and `m.HarvesterStates[i].Owned` in a range loop.
- **`model.go:156-162`** (`TickMsg` handler) and **`harvesters.go:147`** (`TryPurchaseHarvester`) write `m.HarvesterStates[idx].Owned++` through their own copy of the model.

In the current implementation the `TickMsg` handler **does not** mutate `MutationStates` or `HarvesterStates` directly (income is applied via `Ledger.Amounts`, and `RecalcAllRates` only reads those slices). Purchase handlers (`TryPurchaseMutation`, `TryPurchaseHarvester`) do write `Owned` / `PurchaseCount`, but Bubbletea processes one message at a time; a purchase event and a concurrent save goroutine reading the shared backing array **is** a theoretical data race detectable by `-race`.

The race window is narrow (one `range` iteration of ToSaveData) and unlikely to corrupt save data in practice because slice elements are small integers, but it is not safe under the Go memory model.

**Locations:**

| Site | File:Line | Direction |
|---|---|---|
| Read `MutationStates[i].PurchaseCount` | `save.go:23` | goroutine reads |
| Read `HarvesterStates[i].Owned` | `save.go:27` | goroutine reads |
| Write `HarvesterStates[idx].Owned++` | `harvesters.go:147` | Update() writes |
| Write `MutationStates[idx].PurchaseCount++` | `mutations.go` (TryPurchaseMutation) | Update() writes |

---

## (c) Concrete `-race` Test to Add

Add to `internal/model/save_test.go` (or a new `internal/model/race_test.go`):

```go
func TestSaveCmdNoRace(t *testing.T) {
    m := New()
    // Give the model some harvesters so slice backing arrays are non-trivial.
    for i := range m.HarvesterDefs {
        m.HarvesterStates[i].Owned = i + 1
    }
    for i := range m.MutationDefs {
        m.MutationStates[i].PurchaseCount = i + 1
    }

    cmd := saveCmd(m) // captures m by value — backing arrays still shared

    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        defer wg.Done()
        cmd() // goroutine reads MutationStates/HarvesterStates via ToSaveData
    }()

    // Simulate Update() mutating the slice elements concurrently.
    for i := range m.HarvesterStates {
        m.HarvesterStates[i].Owned += 10
    }
    for i := range m.MutationStates {
        m.MutationStates[i].PurchaseCount += 10
    }

    wg.Wait()
}
```

Run with:

```
go test -race ./internal/model/...
```

If the race detector fires, the fix is to deep-copy the slice data **before** spawning the goroutine — i.e., call `ToSaveData(m)` inside `saveCmd`'s outer function (the value-copy step), not inside the returned closure:

```go
func saveCmd(m GameModel) tea.Cmd {
    sd := ToSaveData(m) // snapshot on Update() goroutine — no shared backing arrays
    return func() tea.Msg {
        path, err := persistence.SavePath()
        if err != nil {
            return SaveResultMsg{Err: err}
        }
        return SaveResultMsg{Err: persistence.Save(sd, path)}
    }
}
```

This eliminates the shared reference entirely: `sd` contains fresh `[]MutationStateData` / `[]HarvesterStateData` slices allocated by `ToSaveData`, with no connection to the live model's backing arrays.
