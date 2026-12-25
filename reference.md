# Reference

[Builtins](#builtins) come with the language. Everything else needs a `use` line first.

## Builtins

| Function | What it does |
|---|---|
| `print(value...)` | Prints the values separated by spaces, then a newline. |
| `zusin() -> txt` | Reads one line typed by the user. |
| `num(value: num, dec or txt) -> num` | Turns a txt like "42" into a num; a dec loses its fraction. |
| `exit(code: num)` | Ends the program with this exit code. |
| `txt(value) -> txt` | Turns any value into text. |
| `len(value: txt, list or dict) -> num` | Number of characters (bytes) in a txt, elements in a list, or keys in a dict. |
| `push(xs: list, value)` | Adds a value to the end of the list in the variable xs. |
| `pop(xs: list) -> value` | Removes and returns the last element of the list in xs. |
| `split(text: txt, separator: txt) -> list` | Splits text at every separator: split("a,b", ",") is ["a", "b"]. |
| `join(xs: list, separator: txt) -> txt` | Joins the elements into one txt: join([1, 2], "-") is "1-2". |
| `zusread(path: txt) -> txt` | Reads a whole file. |
| `zuswrite(path: txt, text: txt)` | Writes a file (replacing it). |
| `zusappend(path: txt, text: txt)` | Adds text to the end of a file (creating it if needed). |
| `zusexists(path: txt) -> flag` | true if the file exists. |
| `zusdelete(path: txt) -> flag` | Deletes a file; true if it did. |
| `zusargs() -> list` | The words written after the program's name when it was started: for `app one "two words"` it is ["one", "two words"]. |
| `zusclock() -> num` | Milliseconds since the program started. |
| `zusnow() -> num` | Seconds since 1970-01-01 (UTC). |
| `zussleep(ms: num)` | Pauses the program. |
| `write(value...)` | Like print, but stays on the same line (no newline at the end). |
| `ord(c: txt) -> num` | The byte value of the first character: ord("A") is 65 (0 for ""). |
| `chr(code: num) -> txt` | A one-byte txt from a byte value: chr(66) is "B". |
| `zusdll("file.dll:Function": txt, args: list) -> num` | Calls a function in a Windows DLL, like &lt;windows.h> in C: zusdll("user32.dll:MessageBeep", [0]). nums and flags are passed as numbers, txt as UTF-16 text (use the W functions), none as 0. Up to 16 arguments. |
| `zusbuf(bytes: num) -> num` | Allocates zeroed memory for DLL calls and returns its address. Free it with zusfree. |
| `zusfree(address: num)` | Frees memory from zusbuf. |
| `zuspeek(address: num, size: num) -> num` | Reads a 1, 2, 4 or 8 byte unsigned number from memory. |
| `zuspoke(address: num, size: num, value: num)` | Writes a 1, 2, 4 or 8 byte number to memory. |
| `zuspeektxt(address: num, bytes: num) -> txt` | Reads bytes from memory as a txt (-1 = up to the first zero byte). |
| `zuspoketxt(address: num, text: txt)` | Writes a txt into memory, followed by a zero byte. |
| `zuspeekwide(address: num) -> txt` | Reads zero-terminated UTF-16 text (what W functions fill in) as a txt. |
| `dec(value: num, dec or txt) -> dec` | Turns a num or a txt like "2.5" into a decimal number. |
| `keys(d: dict) -> list` | The keys of a dict, in the order they were added. |
| `values(d: dict) -> list` | The values of a dict, in the order they were added. |
| `has(container: list, dict or txt, value) -> flag` | Is this key in the dict, this element in the list, or this part in the txt? |
| `remove(d: dict, key)` | Takes a key out of the dict in the variable d. |
| `zusfail(message: txt)` | Stops with an error. An attempt block can catch it with rescue; otherwise the program ends. |
| `zustype(value) -> txt` | The name of the type a value has now: "num", "dec", "txt", "flag", "list", "dict" or "none". |
| `zusslice(text: txt, start: num, end: num) -> txt` | The part of text from start up to end; negative counts from the end. |
| `zusfind(text: txt, part: txt, from: num) -> num` | Position of part in text at or after from, or -1. |
| `zusmatch(text: txt, part: txt, at: num) -> flag` | Does part stand at this position of text? |
| `zusupper(text: txt) -> txt` | A-Z letters in upper case. |
| `zuslower(text: txt) -> txt` | A-Z letters in lower case. |
| `zustrim(text: txt) -> txt` | Without spaces, tabs and line ends at both ends. |
| `zusrepeat(text: txt, times: num) -> txt` | The text this many times. |
| `zusreverse(text: txt) -> txt` | The bytes of text in reverse order. |
| `zusfloat(operation: num, x: dec, y: dec) -> dec` | Low-level decimal math used by math.zu: 0 sqrt, 1 floor, 2 ceil, 3 round, 4 trunc, 5 sin, 6 cos, 7 tan, 8 atan2, 9 ln, 10 exp, 11 power, 12 log10, 13 abs. |
| `array(length: num) -> array` | A fixed number of nums, all 0, 8 bytes each. Much smaller and faster than a list for big data: let a = array(1000); a[0] = 5; |
| `bytes(length: num) -> bytes` | A fixed number of values from 0 to 255, all 0, 1 byte each: let seen = bytes(1000); seen[3] = 1; |
| `zuscallback(function: func) -> num` | An address Windows or any C code can call, for a ZUST function taking nums, decs or flags: zusdll("user32.dll:EnumWindows", [zuscallback(@visit), 0]). |
| `zuscall(function: num, args: list) -> num` | Calls a function by its address, with the same arguments as zusdll. For COM methods pass the object first. |
| `zushandler(keep: flag) -> num` | Makes a COM callback object for Windows to call. Each call records its last argument; read the count with zuspeek(h + 16, 8) and value i with zuspeek(h + 64 + i * 8, 8). keep = true AddRefs recorded COM objects. |

## Libraries

[math.zu](#mathzu) · [text.zu](#textzu) · [lists.zu](#listszu) · [random.zu](#randomzu) · [time.zu](#timezu) · [json.zu](#jsonzu) · [FileSystem.zu](#filesystemzu) · [memory.zu](#memoryzu) · [http.zu](#httpzu) · [windows.zu](#windowszu) · [canvas.zu](#canvaszu) · [webview.zu](#webviewzu)

## math.zu

Whole-number helpers, sorting and ranges, and functions for decimals.

```zust
use "math.zu";
```

```text
abs(x: num) -> num
sign(x: num) -> num
min(a: num, b: num) -> num
max(a: num, b: num) -> num
clamp(x: num, lo: num, hi: num) -> num
// is lo <= x <= hi?
between(x: num, lo: num, hi: num) -> flag
// the remainder that is never negative for a positive b: mod(-7, 3) = 2
mod(a: num, b: num) -> num
// division rounded down: floor_div(-7, 2) = -4
floor_div(a: num, b: num) -> num
// division rounded up: ceil_div(7, 2) = 4
ceil_div(a: num, b: num) -> num
// division rounded to the nearest whole number (halves away from zero)
round_div(a: num, b: num) -> num
// part out of whole, in percent: percent(1, 4) = 25
percent(part: num, whole: num) -> num
// base to the power exp (exp >= 0), by repeated squaring
pow(base: num, exp: num) -> num
// the whole-number square root (rounded down); 0 for negative numbers
sqrt(x: num) -> num
// the whole-number cube root (rounded toward zero)
cbrt(x: num) -> num
is_square(x: num) -> flag
// how many times x can be halved before it is below 2: log2(1024) = 10
log2(x: num) -> num
// the number of digits minus one: log10(1000) = 3, log10(999) = 2
log10(x: num) -> num
gcd(a: num, b: num) -> num
lcm(a: num, b: num) -> num
factorial(n: num) -> num
// ways to choose k things out of n: binomial(5, 2) = 10
binomial(n: num, k: num) -> num
fib(n: num) -> num
is_even(n: num) -> flag
is_odd(n: num) -> flag
is_prime(n: num) -> flag
// every prime up to n (the sieve of Eratosthenes)
primes_up_to(n: num) -> list
// the prime factors of n, smallest first: factors(60) = [2, 2, 3, 5]
factors(n: num) -> list
// every number that divides n, smallest first: divisors(12) = [1, 2, 3, 4, 6, 12]
divisors(n: num) -> list
// the digits of n: digits(1234) = [1, 2, 3, 4]
digits(n: num) -> list
digit_sum(n: num) -> num
// numbers from start up to (not including) end: range(0, 5) = [0, 1, 2, 3, 4]
range(start: num, end: num) -> list
// like range, counting by step (which may be negative): range_step(10, 0, -3) = [10, 7, 4, 1]
range_step(start: num, end: num, step: num) -> list
sum(xs: list) -> num
product(xs: list) -> num
average(xs: list) -> num
smallest(xs: list) -> num
largest(xs: list) -> num
// a sorted copy of a list of numbers (or of txts); equal items keep their order
// (a merge sort: fast even for long lists)
sort(xs: list) -> list
// a sorted copy in your order: before(a, b) says whether a comes before b
sort_by(xs: list, before: func) -> list
// a sorted copy, largest first
sort_desc(xs: list) -> list
// the middle value (the average of the two middle values for an even count)
median(xs: list) -> num
PI
E
root(x: dec) -> dec    // square root
sin(x: dec) -> dec    // angles in radians
cos(x: dec) -> dec
tan(x: dec) -> dec
atan(x: dec) -> dec
atan2(y: dec, x: dec) -> dec
ln(x: dec) -> dec    // natural logarithm
log(x: dec, base: dec) -> dec
exp(x: dec) -> dec
power(x: dec, y: dec) -> dec
fabs(x: dec) -> dec
// a dec to a whole num
floor(x: dec) -> num
ceil(x: dec) -> num
round(x: dec) -> num
trunc(x: dec) -> num
// round to this many places after the point: round_to(3.14159, 2) = 3.14
round_to(x: dec, places: num) -> dec
radians(deg: dec) -> dec
degrees(rad: dec) -> dec
// the point a part of the way from a to b: lerp(0, 10, 0.25) = 2.5
lerp(a: dec, b: dec, part: dec) -> dec
// distance between two points
hypot(x: dec, y: dec) -> dec
// the average of a list of numbers as a dec: mean([1, 2]) = 1.5
mean(xs: list) -> dec
```

## text.zu

Working with txt. Positions count bytes from 0.

```zust
use "text.zu";
```

```text
is_digit(c: txt) -> flag
is_letter(c: txt) -> flag
is_space(c: txt) -> flag
// every character of t as a list: chars("abc") = ["a", "b", "c"]
chars(t: txt) -> list
// the part of t from start up to (not including) end; negative = from the end
slice(t: txt, start: num, end: num) -> txt
left(t: txt, count: num) -> txt
right(t: txt, count: num) -> txt
// position of part in t at or after start, or -1
find_from(t: txt, part: txt, start: num) -> num
find(t: txt, part: txt) -> num
contains(t: txt, part: txt) -> flag
starts_with(t: txt, part: txt) -> flag
ends_with(t: txt, part: txt) -> flag
// how many times part appears (not overlapping)
count_of(t: txt, part: txt) -> num
replace(t: txt, old: txt, new: txt) -> txt
upper(t: txt) -> txt
lower(t: txt) -> txt
// "hello world" -> "Hello world"
capitalize(t: txt) -> txt
// "hello big world" -> "Hello Big World"
title_case(t: txt) -> txt
trim_left(t: txt) -> txt
trim_right(t: txt) -> txt
trim(t: txt) -> txt
repeat(t: txt, times: num) -> txt
reverse(t: txt) -> txt
// pad to a width: pad_left("7", 3, "0") = "007"
pad_left(t: txt, width: num, fill: txt) -> txt
pad_right(t: txt, width: num, fill: txt) -> txt
center(t: txt, width: num, fill: txt) -> txt
// the words of t, however much space is between them
words(t: txt) -> list
// the lines of t (handles both \n and \r\n)
lines(t: txt) -> list
// "42" and "-7" are numbers; "4x" and "" are not
is_number(t: txt) -> flag
is_blank(t: txt) -> flag
```

## lists.zu

List helpers. They return new lists and leave yours unchanged.

```zust
use "lists.zu";
```

```text
// position of the first element equal to v, or -1
index_of(xs: list, v) -> num
// how many elements are equal to v
count_in(xs: list, v) -> num
first(xs: list)
last(xs: list)
is_empty(xs: list) -> flag
// the elements from start up to (not including) end; negative = from the end
sublist(xs: list, start: num, end: num) -> list
reversed(xs: list) -> list
// a copy with v put in at position at (len(xs) = at the end)
insert_at(xs: list, at: num, v) -> list
// a copy without the element at position at
remove_at(xs: list, at: num) -> list
// a copy without any element equal to v
remove_value(xs: list, v) -> list
// a copy with each value only once, first ones kept
unique(xs: list) -> list
// count copies of v: filled(3, 0) = [0, 0, 0]
filled(count: num, v) -> list
// one list from a list of lists: flatten([[1, 2], [3]]) = [1, 2, 3]
flatten(xss: list) -> list
// pairs of elements: zip([1, 2], ["a", "b"]) = [[1, "a"], [2, "b"]]
zip(a: list, b: list) -> list
// the list cut into pieces of size: chunks([1, 2, 3, 4, 5], 2) = [[1, 2], [3, 4], [5]]
chunks(xs: list, size: num) -> list
// a copy with the elements at i and j swapped
swapped(xs: list, i: num, j: num) -> list
// map([1, 2], @double): each element through the function
map(xs: list, fn: func) -> list
// the elements the function says true for
filter(xs: list, keep: func) -> list
// fold a list into one value: reduce([1, 2, 3], @add, 0) = 6
reduce(xs: list, fn: func, start)
any_of(xs: list, test: func) -> flag
all_of(xs: list, test: func) -> flag
```

## random.zu

Random numbers for games and simulations, not for anything secret.

```zust
use "random.zu";
```

```text
// start over from a fixed seed, so a run can be repeated exactly
seed(n: num)
// a whole number from lo to hi, both included
random_int(lo: num, hi: num) -> num
random_flag() -> flag
// true with the given chance in percent: chance(25) is true about 1 in 4 times
chance(percent: num) -> flag
// one random element of a list
random_pick(xs: list)
// a shuffled copy of a list
shuffle(xs: list) -> list
// a dice roll from 1 to sides: dice(6)
dice(sides: num) -> num
// "heads" or "tails"
coin() -> txt
// count random numbers from lo to hi
random_list(count: num, lo: num, hi: num) -> list
// count different elements of xs in random order (all of them if count is too big)
sample(xs: list, count: num) -> list
// random letters and digits: random_txt(8) = "q7Xk2PaZ"
random_txt(length: num) -> txt
// one element of items, picked more often the bigger its weight:
// weighted_pick(["common", "rare"], [9, 1]) is "rare" about 1 in 10 times
weighted_pick(items: list, weights: list)
// a dec from 0.0 up to (not including) 1.0
random_dec() -> dec
// a dec from lo up to (not including) hi
random_between(lo: dec, hi: dec) -> dec
```

## time.zu

Clocks, timers and dates.

```zust
use "time.zu";
```

```text
// milliseconds since the program started
now_ms() -> num
// milliseconds since start (a value from now_ms())
elapsed(start: num) -> num
// whole seconds since the program started
seconds() -> num
// pause the program
sleep(ms: num)
// seconds since 1970-01-01 00:00:00 UTC
unix_time() -> num
is_leap_year(y: num) -> flag
days_in_month(y: num, m: num) -> num
// [year, month, day, hour, minute, second] for a unix time (UTC)
date_parts(t: num) -> list
// the unix time of a date and time (UTC): to_unix(2000, 1, 1, 0, 0, 0) = 946684800
to_unix(y: num, m: num, d: num, h: num, mi: num, s: num) -> num
// 0 = Monday ... 6 = Sunday, for a unix time (UTC)
weekday(t: num) -> num
weekday_name(t: num) -> txt
// month_name(1) = "January"
month_name(m: num) -> txt
// seconds this computer's clock is ahead of UTC (e.g. 7200 for UTC+2)
local_offset() -> num
// like date_parts, in local time
local_parts(t: num) -> list
year() -> num
month() -> num
day() -> num
hour() -> num
minute() -> num
second() -> num
// two digits: 7 -> "07"
pad2(n: num) -> txt
// "2026-11-03" from date_parts / local_parts
format_date(p: list) -> txt
// "14:05:09" from date_parts / local_parts
format_time(p: list) -> txt
// today, local time: "2026-11-03"
date_txt() -> txt
// now, local time: "14:05:09"
time_txt() -> txt
// "2026-11-03 14:05:09", local time
datetime_txt() -> txt
// "2026-11-03 12:05:09 UTC"
utc_txt() -> txt
// a length of time for people: 250 -> "250 ms", 4250 -> "4.25 s",
// 125000 -> "2m 05s", 3723000 -> "1h 02m 03s"
format_duration(ms: num) -> txt
```

## json.zu

Read and write JSON.

```zust
use "json.zu";
```

```text
// the none value (what JSON calls null)
none_value()
// the value written in a JSON text
json_parse(text: txt)
// a value as compact JSON text
json_text(value) -> txt
// a value as JSON text with one item per line
json_pretty(value) -> txt
// read / write a JSON file
json_load(path: txt)
json_save(path: txt, value)
```

## FileSystem.zu

Files and folders.

```zust
use "FileSystem.zu";
```

```text
// join_path("a", "b.txt") = "a\b.txt"
join_path(folder: txt, name: txt) -> txt
// "c:\pics\cat.png" -> "cat.png"
file_name(path: txt) -> txt
// "c:\pics\cat.png" -> "c:\pics"
parent_folder(path: txt) -> txt
// "cat.tar.gz" -> ".gz", "README" -> ""
file_ext(path: txt) -> txt
// "c:\pics\cat.png" -> "cat"
file_stem(path: txt) -> txt
// the full form of a path
full_path(path: txt) -> txt
is_folder(path: txt) -> flag
is_file(path: txt) -> flag
// size in bytes, -1 if there is no such file
file_size(path: txt) -> num
// when a file last changed, as a unix time (see time.zu); 0 if there is no such file
modified_time(path: txt) -> num
// the names in a folder (not "." and ".."), files and folders together
list_folder(folder: txt) -> list
// every file below a folder, with its path
walk_folder(folder: txt) -> list
// make a folder, and the folders above it if they are missing
make_folder(folder: txt) -> flag
// delete a folder and everything in it
delete_folder(folder: txt) -> flag
copy_file(from: txt, to: txt) -> flag
// move or rename a file or folder
move_file(from: txt, to: txt) -> flag
read_lines(path: txt) -> list
write_lines(path: txt, lines: list)
temp_folder() -> txt
home_folder() -> txt
// ask the user for a file; "" if they cancel. filter: "Text files|*.txt|All files|*.*"
pick_file(title: txt, filter: txt) -> txt
pick_save_file(title: txt, filter: txt) -> txt
```

## memory.zu

Checked pointers.

```zust
use "memory.zu";
```

```text
shape Ptr { id: num, at: num, size: num }
// size bytes of zeroed memory
ptr_new(size: num) -> Ptr
ptr_null() -> Ptr
// true while the memory p points into has not been freed
ptr_alive(p: Ptr) -> flag
// p moved by n bytes (it may leave the block; using it there is an error)
ptr_add(p: Ptr, n: num) -> Ptr
// bytes left from p to the end of its block
ptr_left(p: Ptr) -> num
ptr_free(p: Ptr)
ptr_get(p: Ptr, width: num) -> num
ptr_set(p: Ptr, width: num, value: num)
// write text as UTF-8 and a 0 byte; returns the number of bytes before the 0
ptr_set_txt(p: Ptr, text: txt) -> num
ptr_get_txt(p: Ptr, n: num) -> txt
ptr_copy(to: Ptr, from: Ptr, n: num)
ptr_fill(p: Ptr, value: num, n: num)
// a raw address for zusdll: checked for n bytes now, not while the DLL uses it
ptr_raw(p: Ptr, n: num) -> num
// how many blocks are still allocated: 0 means nothing leaked
ptr_leaks() -> num
// an arena: ptr_mark() now, ptr_release(mark) frees everything allocated since
ptr_mark() -> num
ptr_release(mark: num)
```

## http.zu

Web requests, with https.

```zust
use "http.zu";
```

```text
shape HttpResponse { status: num, body: txt }
// the name requests give for this program; call it before the first request
http_set_agent(name: txt)
// send only the cookies you put in the headers yourself
http_no_cookies()
// a header of the last answer, "" if it had none; the name can be in any case
http_header(name: txt) -> txt
// any request: method "GET", "POST", ...; headers like "X-Key: 1\r\nX-Other: 2"
http_request(method: txt, url: txt, body: txt, headers: txt) -> HttpResponse
// the text at an address; anything but a 2xx answer is an error
http_get(url: txt) -> txt
// send text; kind is its content type, for example "application/json"
http_post(url: txt, body: txt, kind: txt) -> HttpResponse
http_put(url: txt, body: txt, kind: txt) -> HttpResponse
http_delete(url: txt) -> HttpResponse
// save what an address answers to a file
http_download(url: txt, path: txt)
// %XX-encode a txt for use in an address
url_encode(t: txt) -> txt
```

## windows.zu

Message boxes, console colors, keyboard, clipboard and more.

```zust
use "windows.zu";
```

```text
// the low 32 bits of a Windows return value, as a signed number
signed32(v: num) -> num
// text in a color: print(colored("done", "green"))
// colors: black red green yellow blue magenta cyan white, and bright_red etc.
colored(t: txt, color_name: txt) -> txt
// everything printed from now on in this color (and background, or "")
set_color(fg: txt, bg: txt)
reset_color()
bold(t: txt) -> txt
underline(t: txt) -> txt
clear_screen()
// x = column, y = row, both from 0
move_cursor(x: num, y: num)
hide_cursor()
show_cursor()
set_title(title: txt)
message_box(title: txt, text: txt)    // i icon
warning_box(title: txt, text: txt)    // ! icon
error_box(title: txt, text: txt)    // x icon
ask_yes_no(title: txt, text: txt) -> flag
ask_ok_cancel(title: txt, text: txt) -> flag
// a tone: beep(440, 300) plays A4 for 300 ms
beep(frequency: num, ms: num)
ding()
// virtual key codes for key_down
KEY_BACKSPACE
KEY_TAB
KEY_ENTER
KEY_SHIFT
KEY_CTRL
KEY_ESC
KEY_SPACE
KEY_LEFT
KEY_UP
KEY_RIGHT
KEY_DOWN
// the key code of a letter or digit: key_code("a") = 65
key_code(c: txt) -> num
// is this key held down right now? (works without the console having focus)
key_down(key: num) -> flag
// has a key been typed in the console (without waiting)?
key_pressed() -> flag
// wait for one key in the console, without Enter:
// "a", "7", " ", "enter", "esc", "backspace", "tab", "up", "down", "left", "right", ...
get_key() -> txt
screen_width() -> num
screen_height() -> num
// [x, y] of the mouse pointer on the screen
mouse_position() -> list
process_id() -> num
// milliseconds since Windows started
uptime_ms() -> num
is_admin() -> flag
user_name() -> txt
computer_name() -> txt
// an environment variable ("" if it is not set): env("USERPROFILE")
env(name: txt) -> txt
set_env(name: txt, value: txt)
current_folder() -> txt
set_current_folder(folder: txt) -> flag
// open a file, folder or web address with its usual program
open(target: txt) -> flag
// run a command (like typing it in cmd) and return its exit code
run(command: txt) -> num
set_clipboard(t: txt) -> flag
get_clipboard() -> txt
```

## canvas.zu

2D drawing and simple games in a window.

```zust
use "canvas.zu";
```

```text
// open a window with a canvas of this size
canvas_open(title: txt, width: num, height: num)
// frames per second, 60 at the start
canvas_fps(fps: num)
canvas_width() -> num
canvas_height() -> num
// show this frame and wait for the next one; false when the window was closed
canvas_frame() -> flag
canvas_clear(color: txt)
canvas_rect(x: dec, y: dec, width: dec, height: dec, color: txt)
canvas_frame_rect(x: dec, y: dec, width: dec, height: dec, color: txt, thickness: dec)
canvas_circle(x: dec, y: dec, radius: dec, color: txt)
canvas_line(x1: dec, y1: dec, x2: dec, y2: dec, color: txt, thickness: dec)
canvas_text(t: txt, x: dec, y: dec, color: txt, size: num)
// any drawing the page's canvas can do: g is its 2D context
canvas_js(js: txt)
// is this key down right now?
key_held(key: txt) -> flag
// did this key go down during the last frame?
key_hit(key: txt) -> flag
mouse_x() -> num
mouse_y() -> num
mouse_held() -> flag
mouse_clicked() -> flag
```

## webview.zu

A window showing a web page.

```zust
use "webview.zu";
```

```text
// wait until the page has loaded (webview_open and webview_eval do this for you)
webview_wait_loaded()
// show this html (replaces the page)
webview_set_html(html: txt)
// show a web address or file: webview_navigate("https://example.com")
webview_navigate(url: txt)
// run JavaScript in the page: webview_eval("document.body.style.background = 'pink'")
webview_eval(js: txt)
webview_set_title(title: txt)
// close the window (webview_next does this when the user closes it)
webview_close()
// answer the message webview_next returned (the page's zust.send gets it)
webview_reply(answer: txt)
// like webview_eval, and wait until it has run (keeps animations in step)
webview_eval_wait(js: txt)
// let the window run for up to ms milliseconds, or until something happens
webview_idle(ms: num)
// the next message from the page without waiting: "" if there is none,
// "closed" when the window closed. Page messages sent with zust.send still need
// webview_reply; the page can also just call window.chrome.webview.postMessage(text)
webview_poll() -> txt
// wait for the next message from the page; "closed" when the window closes
webview_next() -> txt
// open a window (width x height pixels inside) showing html
webview_open(title: txt, html: txt, width: num, height: num)
```
