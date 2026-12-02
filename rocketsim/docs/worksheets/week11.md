# Week 11 — Serialisation and errors

### Streams, binary I/O, exceptions and RTTI

| | |
| --- | --- |
| **Lecture material** | The stream hierarchy and `ifstream` / `ofstream` (A, 1–9) · `istringstream` / `ostringstream` and `<iomanip>` (A, 10–13) · `operator<<` / `operator>>` pairs and versioned formats (A, 14–17) · `throw` / `try` / `catch`, unwinding and RAII (B, 1–11) · `std::runtime_error` and custom exceptions (B, 12–15) |
| **Not in the lectures** | The Hard tasks use binary file I/O, `reinterpret_cast`, `seekg` / `tellg`, `dynamic_cast`, `typeid`, `std::unique_ptr` factories and `noexcept`. Each Hard task starts with a short note on its tools. Read up on them yourself before you start |
| **Starting point** | Your Week 10 project, or the Week 10 model solution. M2 uses the Week 10 Hard `makeEngine` factory, and repeats its signature if you don't have it. |
| **Files you will edit** | `telemetry.h/.cpp`, `config.h/.cpp`, `rocket.cpp`, `engine.h/.cpp`, `force.h/.cpp`, `simulation.h/.cpp`, `vec2.h`, `main.cpp`, and a new `errors.h` for your exception types |
| **Reference pages** | [config](../code-reference/config.md) · [main](../code-reference/main.md) |

---

## By the end of this lab

- Flights can be **saved and reloaded** exactly.
- A bad launch file produces **one readable error line** and a non-zero exit code — not a crash.
- *(Medium)* You have your **own exception types**, and a whole rocket (including its engine) can be saved and rebuilt from a file.
- *(Hard)* Telemetry is written as a compact **binary** file you can seek within, and forces are loaded from a file.

---

## Background

### The problem

Run `rocketsim --launch` on a file containing `thrust = lots`. Your Week 7 parser calls `std::stod`, which throws, and since nothing catches it the program dies with a message from the runtime that means nothing to a user.

There are two separate problems here:

1. **Getting data in and out.** Programs need to save their state and read it back. Text is readable and portable; binary is compact and fast. Both need care — especially with floating-point numbers.
2. **Reporting failure.** A function deep in the parser knows *what* went wrong, but only `main` knows *what to do about it*. Return codes must be checked and passed up by hand at every level in between. **Exceptions** carry the error straight to whoever is prepared to handle it, and **RAII** guarantees that everything on the way is cleaned up.

### How an exception travels

```text
  main()                 try { … } catch (const std::exception& e) ◄──┐
   └─ loadLaunchFile()     ifstream closed automatically (RAII) ──────┤ stack
       └─ parseLine()      local strings destroyed ───────────────────┤ unwinds
           └─ throw LaunchFileError("launch.txt", 9, "bad value") ────┘
```

Each function between `throw` and `catch` is exited immediately, and every local object in it is destroyed on the way out. No `if (error) return …;` needed at each level.

### Writer and reader in pairs

A text format is only useful if what `<<` writes, `>>` can read back. Design them **together**:

```cpp
// A generic illustration with an unrelated type.
struct Point3 { double x, y, z; };

std::ostream& operator<<(std::ostream& out, const Point3& p)
{
    return out << p.x << ' ' << p.y << ' ' << p.z;
}

std::istream& operator>>(std::istream& in, Point3& p)
{
    return in >> p.x >> p.y >> p.z;      // returns the stream so `while (in >> p)` works
}
```

---

## Easy — round-trip the log and stop crashing on bad input

The line numbers below are those in the Week 10 model solution (`rocketsim-solutions/week10/src/`). If your code is laid out differently, search for the quoted text instead.

### Task E1 · A round-trip text log

| File | What you change |
| --- | --- |
| `telemetry.h` | Declare `operator<<` and `operator>>` for `Sample`. Add `#include <iosfwd>` |
| `telemetry.cpp` | Define them |
| `main.cpp` | Write a `roundTrip` function above `main`, and call it after the flights. Add `#include <cmath>`, `<fstream>` and `<iomanip>` |

1. **`telemetry.h`**, straight after `using TelemetryLog = std::vector<Sample>;`, declare the pair:
   ```cpp
   std::ostream& operator<<(std::ostream& out, const Sample& s);
   std::istream& operator>>(std::istream& in, Sample& s);
   ```
2. **`telemetry.cpp`**, at the end of the file, define them as a **matched pair**:
   - `operator<<` writes the five fields `time`, `x`, `y`, `speed`, `fuel` in that order, separated by spaces, and ends the line with `'\n'`. It returns `out`.
   - `operator>>` reads the same five fields in the same order. It returns `in`, so that `while (in >> sample)` works.

   Do **not** set the precision inside `operator<<`. The caller sets it on the stream, so that step 5 can change it.
3. **`main.cpp`**, above `int main`, write:
   ```cpp
   bool roundTrip(const TelemetryLog& log, int precision);
   ```
   It does four things:
   - opens a `std::ofstream` called `flight.log`, calls `out << std::setprecision(precision);`, and writes every sample with `<<`. Put the stream in its own `{ }` block so the file is closed before you read it;
   - opens a `std::ifstream` on `flight.log` and reads it back into a **second** `TelemetryLog` with:
     ```cpp
     Sample sample;
     while (in >> sample)
         back.push_back(sample);
     ```
   - returns `false` if the two vectors are **not the same size**;
   - returns `false` if any field of any sample differs by more than **1e-9**, using `std::fabs(a.time - b.time) > 1e-9` and the same for the other four fields. Otherwise it returns `true`.
4. **`main.cpp`**, after the line `std::cout << "Atmosphere use_count now: " …` (line 108) and before `if (writeCsv(lastLog, …))` (line 110), call it for the last flight's log and print the result:
   ```cpp
   std::cout << "Round trip at precision 17: " << (roundTrip(lastLog, 17) ? "pass" : "fail") << '\n';
   ```
5. Add a second line that calls `roundTrip(lastLog, 6)`, build, and run `rocketsim --quiet --no-window`.

**Done when:** the output shows `pass` at precision 17 and `fail` at precision 6.

---

### Task E2 · A parser built on `istringstream`

| File | What you change |
| --- | --- |
| `config.cpp` | Rewrite the inside of the `while (std::getline(in, line))` loop in `loadLaunchFile` |

Week 10 cuts each line up by hand with `find`, `substr` and a `trim` helper. Replace that with a `std::istringstream`, which splits on spaces for you. `<sstream>` is already included.

1. **Keep** the loop header, `++lineNumber;`, and the lines that strip a `#` comment (lines 46 to 50).
2. **Delete**:
   - the `trim` helper function at the top of the file (lines 13 to 23);
   - `line = trim(line);` and the `if (line.empty())` block after it (lines 51 to 55);
   - the `find('=')` block (lines 56 to 61);
   - the two lines that build `key` and `value` with `substr` (lines 62 and 63).
3. **Add**, straight after the comment stripping:
   ```cpp
   std::istringstream iss(line);
   std::string key, equals;
   if (!(iss >> key))
       continue;                       // a blank or comment-only line
   iss >> equals;                      // the "="
   ```
4. **Keep** the `KNOWN_KEYS` check. It now uses the `key` you just read.
5. **Change each branch** to read its value from `iss`, because `value` no longer exists. Not every key has one number after the `=`:

   | Key | Read with | Replaces in Week 10 |
   | --- | --- | --- |
   | `name`, `engine`, `parachute` | `std::string word; iss >> word;` then use `word` | `spec.name = value;` and the two similar lines |
   | `stage` (Week 9) | `iss >> stage.dryMass >> stage.fuelMass >> stage.thrust >> stage.burnRate;` | the inner `std::istringstream fields(value);` |
   | every other key | `double number; iss >> number;` | `const double number = std::stod(value);` |

`>>` stops at spaces, so this needs a space either side of the `=`, as in all the supplied launch files.

**Done when:** `rocketsim --launch launch.txt --quiet --no-window` prints the same apogee (6,489.1 m) and range (3,823.4 m) as the default flight, and your two stage launch file still flies.

---

### Task E3 · Make it throw

| File | What you change |
| --- | --- |
| `config.h` | `loadLaunchFile` returns `void` |
| `config.cpp` | `loadLaunchFile` returns `void` and throws. Add `#include <stdexcept>` |
| `main.cpp` | One `try` / `catch` around all of `main`, and the call to `loadLaunchFile` changes. Add `#include <cstdlib>` and `<stdexcept>` |

1. **`config.h`** and **`config.cpp`** (line 31): change `bool loadLaunchFile(…)` to `void loadLaunchFile(…)`. In `config.cpp`, delete the `return true;` at the end of the function (line 109).
2. **`config.cpp`**, the open check (lines 34 to 38): replace the `std::cerr` line and `return false;` with a throw. Put the file name and a line number in the message:
   ```cpp
   throw std::runtime_error(path + ":0: cannot open file");
   ```
3. **`config.cpp`**, every number you read in E2: check that the extraction worked, and throw if not:
   ```cpp
   double number;
   if (!(iss >> number))
       throw std::runtime_error(path + ":" + std::to_string(lineNumber) + ": expected a number");
   ```
   The four `stage` numbers need the same check, so a small helper function that reads one number or throws saves repeating it.
4. **`main.cpp`**: wrap the **whole body** of `main` in one `try`, and add a `catch` after it:
   ```cpp
   int main(int argc, char* argv[])
   {
       try
       {
           // ... everything that was in main ...
           return EXIT_SUCCESS;            // was return 0;
       }
       catch (const std::exception& e)
       {
           std::cerr << "rocketsim: " << e.what() << '\n';
           return EXIT_FAILURE;
       }
   }
   ```
   While you are there, change the unknown option lines (42 and 43) to `throw std::runtime_error("unknown option " + arg);`.
5. **`main.cpp`**, in the loop over the launch files (line 68): `loadLaunchFile` no longer returns anything to test, so change
   ```cpp
   if (loadLaunchFile(file, spec, settings))
   {
       addRocket(spec, settings);
   }
   ```
   to a plain call followed by `addRocket(spec, settings);`.

Test both cases from a terminal (or set the same arguments in CLion):

```sh
./build/rocketsim --launch missing.txt --no-window
echo $?
```

Then copy `launch.txt` to `lots.txt`, change its `thrust` line to `thrust = lots`, and run `--launch lots.txt` the same way.

**Done when:** each case prints one error line starting `rocketsim:`, with the file name and line number, and `echo $?` prints `1`. (The `Atmosphere use_count before the fleet` line from Week 10 still prints first, because it comes before the files are loaded.)

---

## Medium — your own exceptions and polymorphic records

### Task M1 · Custom exception types

Define:

| Class | Derives from | Carries |
| --- | --- | --- |
| `LaunchFileError` | `std::runtime_error` | File name and line number, with accessors |
| `RocketSpecError` | `std::runtime_error` | — |

Throw `RocketSpecError` from the **`Rocket` constructor** in `rocket.cpp` for:

- a dry mass of zero or less,
- negative fuel, or
- a burn rate of zero with fuel present.

Since Week 9 a rocket has a list of stages, so check these for **every** stage in `stages_`.

> [!NOTE]
> A constructor cannot return an error code. That is the lecture's argument for exceptions in one sentence.

**Done when:** an impossible rocket in a launch file produces a `RocketSpecError` message, and a parse failure produces a `LaunchFileError` with its line number.

---

### Task M2 · Saving a rocket with its engine

1. Write:
   ```cpp
   void save(const RocketSpec&, std::ostream&);
   ```
   A rocket is saved from the `RocketSpec` it was built from, not from the `Rocket` itself. The `Rocket` class does not give access to every field (payload mass, the full stage list, the engine's type tag), and once it has flown its fuel and stages have changed. It writes a header line `rocketsim-v1`, then one `key = value` line per field, in the same format as a launch file. That includes one `stage = <dry> <fuel> <thrust> <burn>` line per stage (Week 9) and the engine line (Week 10):
   ```text
   engine = solid
   ```
   Thrust and burn rate are already on the `stage` lines, so the engine line only needs the type.
2. Write:
   ```cpp
   Rocket load(std::istream&);
   ```
   It checks the header, reads the fields into a `RocketSpec`, and returns `Rocket(spec)`. The `Rocket` constructor builds the engine with the Week 10 factory:
   ```cpp
   std::unique_ptr<Engine> makeEngine(const std::string& type);
   ```
   (write it now if you don't have it, see Week 10 H2).
3. An **unknown engine tag** or **wrong version** throws `LaunchFileError`.

Save the default rocket's spec (`RocketSpec{}`), load it back, fly **both** the original and the loaded rocket, and compare apogees. A `std::stringstream` works as the stream for both calls, so no file is needed.

**Done when:** the saved-and-loaded rocket reaches exactly the same apogee as the original.

---

### Task M3 · Keep flying when one file is bad

1. In `main`, in the Week 10 loop over the launch files, put each `loadLaunchFile` call and the `addRocket` call after it inside their **own** `try` / `catch (const LaunchFileError&)` that reports the problem and `continue`s. Since E3, `loadLaunchFile` throws instead of returning `false`, so the Week 10 `if (loadLaunchFile(…))` becomes this `try`.
2. After the loop, if no rocket was loaded, throw `std::runtime_error("no rocket could be loaded")`, so `main`'s E3 `catch` reports it and the program exits with status 1 instead of flying an empty fleet.
3. Use three launch files and **corrupt one by hand**.
4. Give `Rocket` a destructor message (for the lab) by replacing `Rocket::~Rocket() = default;` in `rocket.cpp` (Week 10 G1) with a destructor that prints the rocket's name. Then show that a rocket built earlier in the same `try` is **destroyed during unwinding**. The fleet's rocket is only built after the load succeeds, so add one before the load, as the first line inside the `try`:
   ```cpp
   Rocket probe(RocketSpec{});   // for the lab: built before the load, so it must be unwound
   ```
   For the corrupt file, its destructor message prints **before** your `catch` reports the error.

**Done when:** two rockets fly and plot, and one `LaunchFileError` is reported with its line number.

---

## Hard — binary recorder, RTTI, and forces from a file

The tools in these tasks are not covered in the lectures. Each task starts with a short note on what they are and where to read about them. Learning them on your own from those pointers is part of the Hard tier. [cppreference.com](https://en.cppreference.com) has a page for every name mentioned.

### Task H1 · A binary flight recorder

> [!TIP]
> **Not covered in the lectures. Read up on these yourself.** Opening a stream with `std::ios::binary` stops it changing any bytes, for example line endings on Windows. `write` and `read` copy raw bytes between memory and the file, and `reinterpret_cast<const char*>` lets you treat a `Sample` as plain bytes for them. `seekg` moves the read position to a byte offset, and `tellg` reports the current one. Look up `std::ostream::write`, `std::istream::read`, `seekg` and `reinterpret_cast`.

1. Write the sample `vector` to `flight.bin`, opened with `std::ios::binary`:
   ```cpp
   out.write(reinterpret_cast<const char*>(log.data()), log.size() * sizeof(Sample));
   ```
2. Read it back with `read`, after sizing the vector from the file length (`seekg(0, std::ios::end)`, `tellg`).
3. Compare the file size with `flight.log`.
4. Use `seekg` to read **only the middle sample**, without loading the rest.

**Done when:** the binary log round-trips exactly, and you can read a single sample from the middle by seeking.

---

### Task H2 · RTTI

> [!TIP]
> **Not covered in the lectures. Read up on these yourself.** RTTI (run-time type information) lets a program ask what type an object really is through a base class pointer or reference. `dynamic_cast<Derived*>(basePtr)` returns a `Derived*` if the object really is a `Derived`, and `nullptr` if not. `typeid(object).name()` returns a name for the object's real type. Look up `dynamic_cast` and `typeid`.

1. The `--events` throttle event in `main` (Week 9, clamped in Week 10) calls `setThrottle` on every engine, and relies on `SolidMotor` quietly ignoring it. Make the intent explicit. `engine()` returns an `Engine&`, so take its address for the cast:
   ```cpp
   if (auto* liquid = dynamic_cast<LiquidEngine*>(&r.engine()))
       liquid->setThrottle(throttle);
   ```
   A solid motor is now simply left alone. Add an `else` that prints a line such as `throttle skipped: solid motor`, using `r.engine().name()`, so you can see the skip happen. Test it with `--events`.
2. In `simulate`, print the force list using `typeid(*force).name()`.
3. Then add `virtual bool canThrottle() const` to `Engine` and **remove the cast**.

Keep both versions.

**Done when:** with `--events`, both versions print `throttle skipped: solid motor` for `Starter-1`, and nothing for a rocket with `engine = liquid`.

---

### Task H3 · Forces from a file

> [!TIP]
> **Not covered in the lectures. Read up on these yourself.** A **factory** is a function that reads a name (here the first word of a line) and creates the matching object. Because the objects are different classes behind one `Force` base class, the factory returns `std::unique_ptr<Force>`, the pointer from the Week 10 given code that deletes its object automatically. `std::make_unique<Gravity>()` creates one. Look up the factory pattern and `std::make_unique`.

Add a `forces.txt` such as:

```text
gravity
thrust
drag
```

Read it through:

```cpp
std::vector<std::unique_ptr<Force>> loadForces(std::istream& in, std::shared_ptr<const Atmosphere> atmosphere);
```

which uses a factory on the **first token** of each line and throws `FormatError` (your own, derived from `runtime_error`) on anything it does not recognise. The `atmosphere` parameter is there because the Week 10 `Drag` is built with the shared atmosphere.

Since Week 10 (G2), `simulate` builds its own force list. Build it in `main` instead, from the file named by a new `--forces FILE` option or the usual three forces when there is none, and pass it to `simulate` as a `const` reference.

> [!NOTE]
> The Week 10 `use_count()` lines will now print 1, then **2** plus the number of rockets, then **2**. That is correct: the force list now lives in `main` for the whole run, and its `Drag` holds one more copy of the atmosphere.

**Done when:** the file builds the same forces as before, and a corrupted line produces a clear message and a clean exit.

---

### Task H4 · `noexcept`

> [!TIP]
> **Not covered in the lectures. Read up on it yourself.** Writing `noexcept` after a function's parameter list promises that the function never throws an exception. The compiler and the standard library can then skip error handling around calls to it. If a `noexcept` function does throw, the program stops immediately. Look up the `noexcept` specifier.

Mark the `Vec2` operators in `vec2.h` `noexcept`. (The Week 10 `Rocket` move constructor and move assignment are already `noexcept`, and the Week 10 `History` has none to mark, because `std::array` provides them.)

**Done when:** the code compiles and the flights are unchanged.

---

## Checkpoint

Before moving on, run your program and check each of the following yourself:

| Tier | Check that… |
| --- | --- |
| Easy | `rocketsim --launch missing.txt` prints **one error line** and exits with status **1** (two lines once M3 is done: the skipped file, then `no rocket could be loaded`). `flight.log` round-trips exactly at precision 17. |
| Medium | Three launch files, one corrupt: **two flights plotted** and one `LaunchFileError` reported with its line number. `--launch missing.txt` alone exits with status **1**. |
| Hard | `flight.bin` is exactly **40 bytes per sample** against roughly **80** for the text log, and with `--events`, `throttle skipped: solid motor` prints for the solid motor. |

---

## Watch out for

- **`while (in >> sample)` needs `operator>>` to return the stream.** It also relies on the stream's fail state being set on a short line. Return `void` and you lose the loop condition.
- **Catch by `const&`.** Catching by value slices a `LaunchFileError` back to a plain `runtime_error`.
- **`reinterpret_cast` on `log.data()` is only correct because `Sample` is five `double`s** with no padding and no pointers. Put a `static_assert(std::is_trivially_copyable_v<Sample>)` beside it.
- **`typeid(*force).name()` is mangled** on GCC and Clang (e.g. `4Drag`). That is expected, not a bug.
