# The language

- [Basics](#basics) · [Types](#types) · [Numbers](#numbers) · [Text](#text)
- [Decisions](#decisions) · [Loops](#loops) · [Functions](#functions)
- [Lists](#lists) · [Dictionaries](#dictionaries) · [Shapes](#shapes) · [Arrays and bytes](#arrays-and-bytes)
- [Errors](#errors) · [Splitting into files](#splitting-into-files)
- [Memory](#memory) · [Checked pointers](#checked-pointers)

## Basics

```zust
// a comment
/* a longer
   comment */
let count = 1;          // a new variable
count = count + 1;      // change it
count += 1;             // the same, shorter; also -= *= /=
print("count is", count);    // count is 3
write("no ");                // write does not end the line
write("newline\n");
```

A `let` at the top of a file is global: every function can read and change it. A `let`
inside `{ }` lives until the closing `}`, so two blocks can use the same name:

```zust
let n = 4;
if n > 3 {
    let word = "big";
    print(word);           // big
} else {
    let word = "small";
    print(word);
}
```

While a name is in use, a block inside cannot declare it again.

## Types

| Type | Holds | Example |
|---|---|---|
| `num` | a whole 64-bit number | `42`, `0xFF`, `0b101` |
| `dec` | a decimal number | `1.5`, `2.5e3` |
| `txt` | text | `"hi"` |
| `flag` | yes or no | `true`, `false` |
| `list` | values in order | `[1, "two", [3]]` |
| `dict` | values by key | `{"a": 1}` |
| `array`, `bytes` | many numbers, fixed length | `array(100)`, `bytes(100)` |
| `func` | a function | `@add` |

Writing the type is optional. When you do, GZU checks it and makes faster code.
`list[num]` is a list that only holds nums; any type or shape can stand between the brackets.

```zust
let age: num = 30;
let ratio: dec = 0.5;
let name: txt = "Ann";
print(zustype(age), zustype(ratio), zustype(name));    // num dec txt
```

Convert between them with `num(...)`, `dec(...)` and `txt(...)`:

```zust
print(num("42") + 1);          // 43
print(dec("1.25") * 2);        // 2.5
print("total: " + txt(7));     // total: 7
```

## Numbers

```zust
print(7 / 2, 7 % 2);           // 3 1        whole numbers stay whole
print(7.0 / 2);                // 3.5        a dec on either side gives a dec
print(-7 / 2);                 // -3         rounds toward zero
print(6 & 3, 6 | 3, 6 ^ 3);    // 2 7 5      bits
print(1 << 4, ~0);             // 16 -1
```

Bit operators bind tighter than comparisons, so `x & 1 == 1` means `(x & 1) == 1`.
`>>>` shifts right and fills with zeros. Dividing by zero is an error.

Comparisons are `== != < > <= >=`; combine them with `and`, `or`, `not`.

## Text

```zust
let word = "banana";
print(len(word), word[0], word[-1]);             // 6 b a
print(split("a,b,c", ","), join([1, 2], "-"));   // ["a", "b", "c"] 1-2
let n = 3;
print($"{n} apples cost {n * 2}");               // 3 apples cost 6
print($"braces: {{n}}");                         // braces: {n}
```

`$"..."` puts values inside text. Positions count bytes from 0, so a letter like `é`
takes two. More text functions are in [`text.zu`](reference.md#textzu).

## Decisions

```zust
let x = 5;
if x > 10 {
    print("big");
} orif x > 3 {
    print("middle");       // prints this
} else {
    print("small");
}
```

A condition must be a `flag`: write `if x != 0`, not `if x`.

## Loops

```zust
let i = 0;
cycle i < 3 {              // repeats while the condition is true
    print(i);
    i = i + 1;
}

for n in 0..3 { print(n); }                  // 0 1 2 (stops before 3)
for fruit in ["apple", "pear"] { print(fruit); }

for k in 0..10 {
    if k == 2 { skip; }    // on to the next round
    if k == 4 { stop; }    // leave the loop
    print(k);              // 0 1 3
}
```

`for` also walks a txt (byte by byte), an array, bytes and the keys of a dict. It loops
over the value as it was when the loop started.

## Functions

```zust
zusdef add(a: num, b: num) -> num {
    return a + b;
}

zusdef factorial(n) {
    if n <= 1 { return 1; }
    return n * factorial(n - 1);
}

print(add(2, 3), factorial(5));     // 5 120
```

Parameter and result types are optional. Functions can be called before they are written.
A function with a result type must return on every path; GZU tells you if one is missing.

`@name` is a function as a value:

```zust
use "lists.zu";

zusdef double(x: num) -> num { return x * 2; }

let f = @double;
print(f(21));                       // 42
print(map([1, 2, 3], @double));     // [2, 4, 6]
```

## Lists

```zust
let xs = [3, 1, 2];
push(xs, 4);                  // [3, 1, 2, 4]
print(pop(xs), xs);           // 4 [3, 1, 2]
print(xs[0], xs[-1], len(xs));    // 3 2 3
xs[0] = 9;
print(xs + [8], has(xs, 9));  // [9, 1, 2, 8] true
```

A part of a part can be changed directly:

```zust
let grid = [[1, 2], [3, 4]];
grid[0][1] = 9;
grid[1][0] += 10;
push(grid[0], 5);
print(grid);                  // [[1, 9, 5], [13, 4]]
```

With `list[type]` GZU checks what goes in:

```zust
let scores: list[num] = [10, 20];
push(scores, 30);             // push(scores, "x"); would be a compile error
zusdef total(xs: list[num]) -> num {
    let sum = 0;
    for x in xs { sum += x; }
    return sum;
}
print(total(scores));         // 60
```

Lists, dicts and shapes are **values**. `let ys = xs;` gives `ys` its own copy, and a
function that changes its parameter changes its own copy. To keep a change, return the
value or use a global.

## Dictionaries

```zust
let ages = {"Ann": 30, "Bob": 25};
ages["Cid"] = 41;
print(ages["Ann"], ages.Bob);          // 30 25
print(keys(ages));                     // ["Ann", "Bob", "Cid"]
print(has(ages, "Dee"), len(ages));    // false 3
remove(ages, "Bob");
for name in ages { print($"{name} is {ages[name]}"); }
```

Keys are txts or nums and keep the order they were added in.

## Shapes

A shape is your own type with named fields.

```zust
shape Point { x: num, y: num }

zusdef moved(p: Point, dx: num) -> Point {
    p.x = p.x + dx;
    return p;
}

let a = Point(1, 2);
let b = moved(a, 10);
print(a.x, b.x, b.y);      // 1 11 2
```

A wrong field name or type is a compile error. Shapes are declared at the top of a file.

## Arrays and bytes

For a lot of numbers, these use far less memory than a list.

```zust
let scores = array(3);     // 3 nums, all 0
let seen = bytes(100);     // 100 values from 0 to 255
scores[-1] = 900000;
seen[42] = 1;
print(scores, seen[42], len(seen));    // [0, 0, 900000] 1 100
```

The length cannot change, and every index is checked.

## Errors

```zust
zusdef half(n: num) -> num {
    if n % 2 != 0 { zusfail($"{n} is odd"); }
    return n / 2;
}

attempt {
    print(half(8));        // 4
    print(half(7));
} rescue problem {
    print("caught:", problem);    // caught: 7 is odd
}
```

`rescue` catches every runtime error, including ones raised deep inside other functions
and a function that calls itself forever ("too much recursion").
`exit(1);` ends the program with an exit code.

## Warnings

GZU warns about variables that are never used and code that can never run, such as
statements after a `return`. The program is still built. Start a name with `_` to say it is
unused on purpose, or build with `--no-warnings`.

## Splitting into files

`use "file.zu";` adds another file. GZU looks next to your file first, then in your
project's library folders, then in the standard libraries. A file is added only once.

```zust
use "math.zu";
use "text.zu" as t;

print(sqrt(81), t.upper("zust"));    // 9 ZUST
```

With `as name`, everything in that file is written `name.thing`, so its names cannot
clash with yours. Do not also make a variable with that name.

A `.zh` header holds `shape`s, `let` constants, small functions and declarations such as
`zusdef area(b: Box) -> num;`, but no statements.

## Memory

There is no garbage collector. Text, lists, dicts and shapes keep a count of who uses
them and are freed the moment nobody does, so there are no pauses and nothing to free by
hand. The one exception is memory you ask for with `zusbuf`, which you free with
`zusfree`, and pointers from `memory.zu`, which you free with `ptr_free`.

A caught error frees the variables of the functions it jumps out of and the values the
failing operation was using. One case is left: in `a + b + f()`, if `f()` fails, the
finished `a + b` is only freed when the program ends. The same goes for finished
arguments and list elements before the one that fails.

Adding to the end of a text or list is cheap, also when it is long: `t += "x";` and
`t = t + "x";` grow `t` where it is, unless another variable shares it. A field, an element
or a variable whose type is not known (`p.name += "x";`) is still copied each time.

## Checked pointers

`memory.zu` gives raw memory with checks. Using memory after freeing it, freeing it
twice, going out of bounds or using a null pointer is an error you can catch, instead of
silently corrupting the program as in C.

```zust
use "memory.zu";

let p = ptr_new(16);           // 16 bytes, all zero
ptr_set(p, 4, 123);            // write 4 bytes
print(ptr_get(p, 4));          // 123
ptr_free(p);
attempt {
    print(ptr_get(p, 4));
} rescue why {
    print(why);                // use after free
}
print(ptr_leaks());            // 0 blocks still in use
```

The checks cost time. Plain `zusbuf`, `zuspeek` and `zuspoke` are faster and unchecked.
