---
title: File Handling in C++
parent: Object Oriented Programming System (OOPS)
nav_order: 10
---

# File Handling

## Motivation

Values stored only in a program's memory disappear when the program ends. File handling provides persistent storage and a way to exchange data with other programs. Understanding streams, file modes, and error states explains how C++ programs safely move data between memory and external files.

## 1. Concept and Stream Model

A **file** is persistent data stored outside a program's temporary memory. C++ file I/O uses stream abstractions from `<fstream>`. A stream is a sequence of characters or bytes flowing between a program and a source/destination. The stream operators and functions provide a consistent interface for keyboard, screen, string, and file I/O.

- `std::ifstream`: input from a file.
- `std::ofstream`: output to a file.
- `std::fstream`: input and output.

Opening a stream associates it with a path; reading/writing advances its position. Streams maintain state flags to indicate success, end-of-file, or failure.

## 2. Opening a File and Modes

```cpp
#include <fstream>
#include <iostream>

int main() {
    std::ofstream output("notes.txt", std::ios::out | std::ios::app);
    if (!output.is_open()) {
        std::cerr << "Could not open file\n";
        return 1;
    }

    output << "A new line of notes\n";
    if (!output) {
        std::cerr << "Write failed\n";
        return 1;
    }
}
```

The stream closes automatically when its object leaves scope; explicit `close()` is available when the program must close early or inspect the result. Check both open and later operations.

| Mode | Meaning |
|---|---|
| `std::ios::in` | Open for input |
| `std::ios::out` | Open for output |
| `std::ios::app` | Force each output operation to append at end |
| `std::ios::ate` | Initially position at end; later seeking may be allowed |
| `std::ios::trunc` | Discard existing contents when opening |
| `std::ios::binary` | Binary rather than text mode |

Modes are combined with `|`. Defaults depend on stream type and combinations; specify modes explicitly when preservation or truncation matters. Be especially cautious that opening an output file may truncate it unless append or another intended mode is selected.

## 3. Writing Formatted Text

The insertion operator `<<` writes formatted values. Formatting manipulators from `<iomanip>` can control field width, precision, and representation. Text formats are human-readable and often more portable than dumping object memory, but require a defined grammar and validation when read back.

```cpp
#include <fstream>
#include <iomanip>
#include <string>

int main() {
    std::ofstream output("students.txt");
    if (!output) {
        return 1;
    }

    output << 42 << ' ' << std::quoted("Ada Lovelace") << '\n';
}
```

`std::quoted` preserves whitespace and quoting for compatible extraction; include `<iomanip>`. For robust interchange, define encoding, delimiters/escaping, versioning, and validation.

## 4. Reading and Stream State

The extraction operator `>>` reads formatted tokens. `std::getline` reads a line, including spaces up to a newline.

```cpp
#include <fstream>
#include <iostream>
#include <string>

int main() {
    std::ifstream input("notes.txt");
    if (!input) {
        std::cerr << "Could not open file\n";
        return 1;
    }

    std::string line;
    while (std::getline(input, line)) {
        std::cout << line << '\n';
    }

    if (input.bad()) {
        std::cerr << "Underlying I/O error\n";
    }
}
```

Do not write `while (!input.eof())`: EOF is generally set after an attempted read fails, so that pattern can process stale data or repeat a failed extraction. Test the read operation itself.

- `good()`: no error flags are set.
- `eof()`: end-of-file was encountered.
- `fail()`: formatted operation failed or EOF occurred.
- `bad()`: serious underlying I/O error.

Input may be malformed even when the file opens successfully. Validate each field, detect unexpected trailing data where relevant, and distinguish normal EOF from `badbit`.

## 5. Mixing Token and Line Input

After `operator>>` reads a token, a newline may remain in the input buffer. A subsequent `getline` can therefore return an empty line. Consume the remainder deliberately, for example with `ignore` from `<limits>` when the intended behavior is to discard through the newline. Do not indiscriminately ignore input if it might contain meaningful data.

## 6. Random Access

Streams expose separate positions for input (`get` position) and output (`put` position): `seekg`/`tellg` and `seekp`/`tellp`. A seek can be relative to beginning, current position, or end using `std::ios::beg`, `cur`, or `end`.

```cpp
#include <fstream>

int main() {
    std::fstream file("data.bin",
                      std::ios::in | std::ios::out | std::ios::binary);
    if (!file) {
        return 1;
    }

    file.seekg(0, std::ios::end);
    const std::streampos endPosition = file.tellg();
    file.seekg(0, std::ios::beg);
}
```

Text-mode positions are not necessarily simple byte offsets. For fixed-size binary records, validate the record index, compute positions safely, seek, and check every operation.

## 7. Binary Files and Object Representation

Binary mode suppresses text translation on platforms where it applies; it does not define a portable serialization format. Writing raw bytes of an object with `write(reinterpret_cast<const char*>(&object), sizeof object)` is unsafe as a general persistence strategy: pointers, dynamic members, padding, endianness, ABI, compiler versions, and class layout can vary. It is particularly invalid for arbitrary non-trivial objects such as `std::string` or containers. Serialize fields using a documented format or a well-defined serialization library.

## 8. Error Handling

Check stream state after open, read, write, flush, and close when durability matters. The stream can be configured to throw `std::ios_base::failure` for selected state flags using `exceptions()`, but state-checking is also common. Handle missing paths, permissions, malformed content, storage exhaustion, and interrupted operations according to the application requirements. A successful open does not guarantee all later writes succeeded.

## 9. Good Practices

- Use RAII: let stream objects close themselves at scope exit.
- Prefer clear text records for simple data; define parsing and validation rules.
- Use explicit paths and modes; avoid accidental truncation.
- Check every operation that can fail.
- Avoid using EOF as a pre-read condition.
- Do not treat an in-memory object layout as a stable file format.
