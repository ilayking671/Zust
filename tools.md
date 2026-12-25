# Projects and tools

## The `gzu` command

```powershell
gzu app.zu
```

| Option | What it does |
|---|---|
| `-o <file>` | name the program to write (default: `app.exe`) |
| `--run` | build, then run |
| `--check` | only look for errors |
| `--debug` | build a program that can be paused and stepped through |
| `--gui` | a windowed program with no console (`print` goes nowhere) |
| `--dll` | build a DLL, see [Windows](windows.md#making-a-dll) |
| `--target linux` | build a Linux program |
| `--no-warnings` | do not show warnings |
| `-- a b c` | with `--run`: give the program these arguments, see `zusargs()` |
| `-q` | print only errors |
| `--color`, `--no-color` | colors in messages |
| `-v`, `-h` | version, help |

## Projects

```powershell
gzu new myapp
```

```powershell
cd myapp
```

```powershell
gzu run
```

`gzu new` makes `zust.json`, `src/main.zu`, a `libs` folder and a `.gitignore`.
`gzu build`, `gzu run` and `gzu check` work from any folder inside the project.
`gzu run -- a b c` gives the program arguments, which `zusargs()` returns as a list.

```json
{
    "name": "myapp",
    "version": "0.1.0",
    "main": "src/main.zu",
    "output": "bin/myapp.exe",
    "libraries": ["libs"]
}
```

| Field | Meaning |
|---|---|
| `main` | the file the program starts in (required) |
| `output` | the program to write |
| `libraries` | folders that `use` also searches |
| `gui`, `dll` | `true` or `false`, like the options |
| `target` | `"windows"` or `"linux"` |

## VS Code

The setup installs the extension. In a `.zu` file you get:

| | |
|---|---|
| Errors and warnings as you type | including those in the files you `use` |
| Hover | a name's type, a function's parameters and the comment above it |
| `F12` | go to where a name is declared |
| `F2` | rename everywhere |
| `Shift+Alt+F` | format the file |
| `Ctrl+F5` | run (the whole project, if there is a `zust.json`) |
| `Ctrl+Shift+B` | build |
| `F5` | debug |

## Debugging

In VS Code, click left of a line number to set a breakpoint and press **F5**. You can
step over, into and out, and see the call stack and variables.

In a terminal:

```powershell
gzu app.zu --debug --run
```

The program pauses before its first statement. Type:

| Command | Meaning |
|---|---|
| `b 12`, `b util.zu 3` | set a breakpoint |
| `d util.zu` | remove the breakpoints in a file |
| `c` | continue |
| `s`, `n`, `o` | step into, over, out |
| `p` | show variables and the call stack |
| `q` | quit |

## Linux

```powershell
gzu app.zu --target linux
```

This writes a file called `app`. Copy it to a 64-bit Linux computer, then:

```bash
chmod +x app && ./app
```

GZU itself runs on Windows only. These do not work in a Linux program, because they use
Windows DLLs: `zusdll`, `windows.zu`, `webview.zu`, `canvas.zu`, `http.zu`, the folder
functions of `FileSystem.zu` and local time in `time.zu`.

Linux output has so far only been tested with a stand-in for Linux, not on a real Linux
computer. Treat it as experimental.
