# Getting started

## Install

1. Unzip `zust-<version>-windows.zip`.
2. Double-click **ZUST-Setup.cmd**.
3. Open a **new** terminal and check it worked:

```powershell
gzu --version
```

This puts `gzu` in `%LOCALAPPDATA%\Programs\ZUST`, adds it to your PATH and installs the
VS Code extension. No administrator rights are needed. `uninstall.ps1` in that folder
removes it all.

## Your first program

Save this as `hello.zu`:

```zust
print("What is your name?");
let name = zusin();
print($"Hello, {name}!");
```

```powershell
gzu hello.zu --run
```

GZU writes `hello.exe` and runs it. The `.exe` works on any 64-bit Windows computer
without installing anything.

Two rules to remember:

- Every statement ends with `;`. Blocks in `{ }` do not need one.
- `let` makes a variable. Later, plain `name = value;` changes it.

## A slightly bigger one

A guessing game:

```zust
use "random.zu";

let secret = random_int(1, 100);
let tries = 0;

cycle true {
    write("Guess a number: ");
    let answer = zusin();
    attempt {
        let guess = num(answer);
        tries = tries + 1;
        if guess == secret {
            print($"Right, in {tries} tries!");
            stop;
        } orif guess < secret {
            print("Higher.");
        } else {
            print("Lower.");
        }
    } rescue why {
        print("Please type a number.");
    }
}
```

## Reading errors

GZU checks the whole program before building it and lists **every** mistake at once. If
there is one error, no program is written.

```
game.zu:4:9: error[E046]: cannot add a num and a txt
     4 | print(n + t);
       |         ^
       = help: convert first: txt(5) + "x" or num("5") + 1
```

Read it as: file, line 4, column 9, what is wrong, and how to fix it.

Some mistakes only show up while the program runs, such as using an index past the end
of a list. The program then stops with the file and line:

```
game.zu:12: runtime error: index out of range
```

To catch these and carry on, see [Errors](language.md#errors).

Next: [The language](language.md).
