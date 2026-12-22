# Windows, windows with HTML, and DLLs

## Message boxes and the console: `windows.zu`

```zust
use "windows.zu";

if ask_yes_no("ZUST", "Show your user name?") {
    message_box("Hello", "You are " + user_name());
}
print(colored("done", "green"));
```

## A window made with HTML: `webview.zu`

Your program opens its own window and shows a web page in it, using the WebView2 that
comes with Windows 10 and 11. The page sends text with `zust.send(text)`; the program
receives it with `webview_next()` and answers with `webview_reply(...)`.

```zust
use "webview.zu";

webview_open("Counter",
    "<h1 id=n>0</h1><button onclick=\"zust.send('add').then(t => n.textContent = t)\">+1</button>",
    400, 300);
let count = 0;
cycle true {
    let message = webview_next();          // waits for the page
    if message == "closed" { stop; }
    count = count + 1;
    webview_reply(txt(count));
}
```

Build with `--gui` so no console window appears.

## Drawing and games: `canvas.zu`

```zust
use "canvas.zu";

canvas_open("Move the ball", 640, 480);
let x = 100.0;
cycle canvas_frame() {                      // false once the window is closed
    canvas_clear("#10141c");
    canvas_circle(x, 240, 30, "tomato");
    canvas_text("use the arrow keys", 12, 28, "white", 20);
    if key_held("ArrowRight") { x = x + 4; }
    if key_held("ArrowLeft") { x = x - 4; }
}
```

`canvas_frame()` shows what you drew and waits for the next frame, 60 per second.

## Calling any DLL: `zusdll`

Give `"file.dll:Function"` and a list of arguments. Numbers and flags are passed as
numbers, text as UTF-16 (so use the `W` version of a function), and `none` as 0.
Functions that fill in memory need a buffer:

```zust
let size = zusbuf(8);
let name = zusbuf(512);
zuspoke(size, 4, 256);
zusdll("kernel32.dll:GetComputerNameW", [name, size]);
print(zuspeekwide(name));
zusfree(name);
zusfree(size);
```

To let Windows call your function, pass `zuscallback(@your_function)`. ZUST uses one
thread, so do not give a callback to something that calls it from another thread.

## Making a DLL

Mark what other programs may call with `export`:

```zust
// mathlib.zu
export zusdef add(a: num, b: num) -> num { return a + b; }
export zusdef half(x: dec) -> dec { return x / 2.0; }
```

```powershell
gzu mathlib.zu --dll
```

From C:

```c
long long add(long long a, long long b);
double half(double x);
const char *zust_error(void);
```

- Exported functions take and return `num`, `dec` and `flag`. Text from C arrives as a
  `num` holding its address; read it with `zuspeektxt(address, -1)`.
- The file's top-level code runs on the first call, and globals keep their values.
- `export zusdef on_attach() { }` runs as soon as the DLL is loaded. Keep it short.
- An error never crashes the caller: the function returns 0 and `zust_error()` gives the
  message.
- Call a DLL from one thread at a time. `exit` is not allowed.
