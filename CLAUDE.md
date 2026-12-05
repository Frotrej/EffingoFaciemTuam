# EffingoFaciemTuam

Windows desktop tool (WPF) that lets the user:

1. Keep 9 rows of text (a main value and a suffix) that persist between launches, and copy a row to the clipboard as `"{rowNumber}: {main}{suffix}"`.
2. Record a **sequence** of input steps (mouse clicks at screen coordinates and keyboard shortcuts) using global hooks, then **replay** it with simulated input. The sequence is saved to JSON automatically.

Each row's "Start" button copies that row to the clipboard first, then replays the sequence. All 9 buttons share **one global sequence** (`SequenceStore.ShareSequence`). That is intended, not a bug.

## Tech stack

| Item | Value |
|---|---|
| Language | C# (`Nullable` enabled, `ImplicitUsings` enabled) |
| Framework | .NET 8, `net8.0-windows`, WPF (`UseWPF`) |
| Project type | Single project, `WinExe` (`EffingoFaciemTuam.csproj`, `EffingoFaciemTuam.sln`) |
| NuGet | `SharpHook` 6.1.2: global mouse/keyboard hooks (`SimpleGlobalHook`) and input simulation (`EventSimulator`) |
| Persistence | Text boxes: `Properties.Settings` (user scope, 18 settings). Sequence: `System.Text.Json` to `UserSequence.json` |
| App version | 1.0.0.x (ClickOnce `ApplicationVersion 1.0.0.*`; no explicit assembly version, so 1.0.0.0) |
| Tests | None |
| IDE | Visual Studio (Polish locale; generated comments and build output are in Polish) |

The installed SDKs are 9.0 and 10.0. Both build the `net8.0-windows` target.

## Build / run / publish

```powershell
dotnet build
dotnet run
```

The build succeeds with 3 nullable warnings (CS8602) in `InputSimulator.cs:42`, `SharphookImplementation.cs:37` and `GetKbdDataFromUserPupUp.xaml.cs:41`, all on `KeyboardKeys`.

Publishing uses a local ClickOnce profile `Properties/PublishProfiles/ClickOnceProfile.pubxml`. It is gitignored (`*.pubxml`). Settings: Release, `win-x86`, self-contained, single-file, ReadyToRun, unsigned, no auto-update, output to a Desktop folder. Its bootstrapper references the .NET 8 **x64** desktop runtime while the RID is x86.

## Repository

- GitHub: `Frotrej/EffingoFaciemTuam`. The main branch is `master`.
- Workflow: feature branch, then a PR into `master`.
- History runs from 2024-12 (clipboard tool) through 2025-07 to 2025-10 (sequence recording, simulation and JSON saving).
- `bin/` and `obj/` are untracked.

## Project layout

Folder names and namespaces **do not always match** (see `SideWindows/`). Check the `namespace` line before adding `using`s.

| File | Namespace | Role |
|---|---|---|
| `App.xaml(.cs)` | `EffingoFaciemTuam` | Empty app class. StartupUri is MainWindow. |
| `MainWindow.xaml(.cs)` | `EffingoFaciemTuam` | 9 rows: `CopyButtonN` ("Kopiuj"), `TextBoxN`, `SuffixValueN`, `SimulateButtonN` ("Start"). A "zakotwicz" checkbox toggles Topmost. Menu File → "Automatyzuj" opens SequenceManagement. On start it loads settings and the JSON sequence. On close it saves settings. |
| `Model/SequenceElementModel.cs` | `EffingoFaciemTuam.Model` | `SequenceElement` (INotifyPropertyChanged, but only `KeyboardKeysString` raises it): StepNumber, Delay (ms, default 100), Type (`ElementType.Klawiatura` / `ElementType.Mysz`), `HashSet<KeyCode> KeyboardKeys`, KeyboardKeysString, MouseX, MouseY (short). |
| `Model/SequenceModel.cs` | `EffingoFaciemTuam.Model` | Wraps `ObservableCollection<SequenceElement>`. Add (auto-numbers StepNumber) and remove-last. Its `CollectionChanged` handler calls `UserSequenceRepo.SaveToJson(this)`. |
| `Model/SequenceStore.cs` | `EffingoFaciemTuam.Model` | Static `ShareSequence` (the single shared `SequenceModel`) and `LoadUserSequence()` (clears it, then re-adds elements loaded from JSON). |
| `UserDataHandling/UserSequenceRepo.cs` | `EffingoFaciemTuam.UserDataHandling` | `SaveToJson` / `LoadSequenceFromJson` for `UserSequence.json` (relative path, so it lands in the process's working directory). Returns an empty model if the file is missing. |
| `UserDataHandling/SavingLoadingUserData.cs` | `EffingoFaciemTuam.UserDataHandling` | Copies the 18 text boxes to and from `Properties.Settings`. |
| `UserDataHandling/MainWindowUserDataHolder.cs` | `EffingoFaciemTuam.UserDataHandling` | Singleton that snapshots the 9 rows from MainWindow (`LoadDataFromView`) and formats a row for the clipboard (`GetRowOfData`). |
| `SharpHookImplementation/SharphookImplementation.cs` | `…SharpHookImplementation` | `RefreshMousePositionUntillFirstMouseClick` (live XY until the first click) and `TrackKbdKeys` (adds pressed keys until `hook.Stop()`). |
| `SharpHookImplementation/InputSimulator.cs` | `…SharpHookImplementation` | `SimulateSequence`: for each element, mouse = Sleep(Delay), press and release Button1 at XY; keyboard = press keys in order, release in reverse, Sleep(Delay) before each. |
| `SideWindows/SequenceManagement.xaml(.cs)` | `EffingoFaciemTuam.Windows` | DataGrid of the sequence (binds via `x:Static models:SequenceStore.ShareSequence`). Only the "Opóźnienie" (Delay) column is editable. Buttons: "Testuj sekwencje", + (add wizard), − (remove last), "Zamknij". |
| `SideWindows/AddElementWindowsSequence/ChooseElementType` | `…SideWindows.AddElementWindowsSequence` | Step 1 of the add wizard: "Mysz" or "Skrót klawiszowy". |
| `SideWindows/AddElementWindowsSequence/GetMouseDataFromUserPopUp` | `EffingoFaciemTuam.SideWindows` | Step 2 (mouse): Start, live coordinates, saves XY on the first click. |
| `SideWindows/AddElementWindowsSequence/GetKbdDataFromUserPupUp` | `…SideWindows.AddElementWindowsSequence` | Step 2 (keyboard): Start / Anuluj / Stop / Zapisz. Records pressed keys. |
| `Other/TextBoxSelectAll.Behaviour.cs` | `EffingoFaciemTuam` | Attached property `SelectAllOnFocusBehavior.Enable` (select all on focus or click). |
| `Settings.cs`, `Properties/Settings.*`, `App.config` | `EffingoFaciemTuam.Properties` | User settings `SavedTextBox1..9` and `SavedSuffix1..9`. |
| `ViewModel/` | n/a | Empty folder kept in the csproj (`<Folder Include="ViewModel\" />`) for the planned MVVM move. |
| `ToDo and bugs.txt` | n/a | Polish notes. **Outdated**: the hook-restart bug was fixed in 29ed944 and basic simulation now exists. |

## Conventions and patterns

- **Language mix**: identifiers and commit messages are English. UI strings, enum values (`Klawiatura`, `Mysz`), some comments and MessageBoxes are Polish. Enum names are displayed in the DataGrid and stored in the JSON, so renaming them changes the UI and can break saved sequences.
- **Code-behind heavy**: no MVVM framework, and windows hold the logic. MainWindow controls are reached by name (`TextBox1`…`TextBox9`, `SuffixValue1`…`SuffixValue9`) from helper classes.
- **Adding a row** means touching MainWindow.xaml (copy button, both text boxes, simulate button), `MainWindowUserDataHolder.LoadDataFromView`, `SavingLoadingUserData` (load and save), and two new settings in `Settings.settings`, `Settings.Designer.cs` and `App.config`.
- **Row ID from control name**: `ExtractButtonIDFromItsName` uses the last digit of `CopyButtonN` / `SimulateButtonN`. This works for 1–9 only, and 9 rows already exist.
- **Dialog result pattern**: popups expose `public bool _operationSuccessful { get; private set; }`, which is set before `Close()`. The caller checks it after `ShowDialog()`.
- **Child windows** set `Owner = this` and `WindowStartupLocation = CenterOwner`.
- **Hooks**: each popup creates its own `SharphookImplementation`, and therefore its own `SimpleGlobalHook`. Hook callbacks run off the UI thread, so UI updates go through `Dispatcher.Invoke` (see `UpdateCoordinatesUI`).
- **Indentation**: tabs in most C# files (`SequenceStore.cs` uses spaces).

## Known issues / gotchas

- Simulation runs **on the UI thread** with `Thread.Sleep`, so the app freezes while a sequence plays. There is no abort.
- **Delay edits are not saved on their own.** The JSON is written only on `CollectionChanged` (add, remove, clear). Editing Delay in the DataGrid changes the element without raising that event, so the edit is lost on exit unless an element is added or removed afterwards.
- `LoadUserSequence` clears `ShareSequence` and re-adds each element, which rewrites `UserSequence.json` once per element at startup.
- `UserSequence.json` uses a relative path, so its location depends on the working directory (the output folder when started from Visual Studio or the exe).
- `KeyboardKeys` is a `HashSet`. Press order relies on insertion order, which the type does not guarantee, and a key cannot appear twice in one step.
- Mouse simulation calls `SimulateMousePress(x, y, Button1)` without a prior move.
- The `SequenceElement(HashSet<KeyCode>)` constructor ignores the passed keys and only sets the string. It is currently unused. `_keyboardKeysString` is a public auto-property where a private field was intended, so it also ends up in the JSON.
- In the keyboard popup, "Anuluj" closes the window without disposing the hook. The mouse popup has no cancel button.
- `MainWindowUserDataHolder` does not auto-sync with the text boxes. Code calls `LoadDataFromView(this)` manually before reading.

## Roadmap (planned next steps)

1. **Move to MVVM**: replace code-behind and by-name control access with ViewModels and bindings. `ViewModel/` is the intended home.
2. **Async simulation + abort**: run `SimulateSequence` off the UI thread (async/Task, `Task.Delay`) and add a way to stop a running sequence.

Saving and loading sequences is done (JSON auto-save, PR #20). Its remaining gaps are listed under Known issues.
