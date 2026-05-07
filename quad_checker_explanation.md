# Quad Checker Code Explanation

## Overview

This document explains how the quad checker works. The program reads a drawn shape from standard input, determines its dimensions, checks it against known quad patterns, and prints which quad(s) match.

It does not generate shapes. It only identifies them.

---

## Full Program

```go
package main

import (
    "bufio"
    "fmt"
    "os"
    "sort"
    "strings"
)

func main() {
    scanner := bufio.NewScanner(os.Stdin)

    var lines []string

    for scanner.Scan() {
        lines = append(lines, scanner.Text())
    }

    if len(lines) == 0 {
        fmt.Println("Not a quad function")
        return
    }

    y := len(lines)
    x := len(lines[0])

    for _, l := range lines {
        if len(l) != x {
            fmt.Println("Not a quad function")
            return
        }
    }

    type match struct {
        name string
        x    int
        y    int
    }

    var results []match

    if matchQuadA(lines, x, y) {
        results = append(results, match{"quadA", x, y})
    }
    if matchQuadB(lines, x, y) {
        results = append(results, match{"quadB", x, y})
    }
    if matchQuadC(lines, x, y) {
        results = append(results, match{"quadC", x, y})
    }
    if matchQuadD(lines, x, y) {
        results = append(results, match{"quadD", x, y})
    }
    if matchQuadE(lines, x, y) {
        results = append(results, match{"quadE", x, y})
    }

    if len(results) == 0 {
        fmt.Println("Not a quad function")
        return
    }

    sort.Slice(results, func(i, j int) bool {
        return results[i].name < results[j].name
    })

    var out []string

    for _, r := range results {
        out = append(out, fmt.Sprintf("[%s] [%d] [%d]", r.name, r.x, r.y))
    }

    fmt.Println(strings.Join(out, " || "))
}
```

---

## How the Program Works

1. Reads input line by line
2. Stores the drawing in memory
3. Determines width and height
4. Validates rectangular shape
5. Checks input against all quad rules
6. Collects all matches
7. Sorts matches alphabetically
8. Prints final result

---

## Input Validation

The program ensures:

- Input is not empty
- All rows have equal length
- Shape is a valid rectangle

If any check fails, it prints:

```
Not a quad function
```

---

## Match Structure

Each match stores:

- quad name
- width
- height

This allows consistent output formatting.

---

# MATCHER FUNCTIONS

Each matcher checks whether the input follows a specific quad rule set.

All matchers work by scanning every character in the grid.

---

## matchQuadA

```go
func matchQuadA(lines []string, x, y int) bool {
    for i := 0; i < y; i++ {
        for j := 0; j < x; j++ {
            c := lines[i][j]

            if (i == 0 && j == 0) || (i == 0 && j == x-1) || (i == y-1 && j == 0) || (i == y-1 && j == x-1) {
                if c != 'o' {
                    return false
                }
            } else if i == 0 || i == y-1 {
                if c != '-' {
                    return false
                }
            } else if j == 0 || j == x-1 {
                if c != '|' {
                    return false
                }
            } else {
                if c != ' ' {
                    return false
                }
            }
        }
    }
    return true
}
```

### Logic
- Corners are `o`
- Top and bottom edges are `-`
- Left and right edges are `|`
- Inside is space

---

## matchQuadB

```go
func matchQuadB(lines []string, x, y int) bool {
    for i := 0; i < y; i++ {
        for j := 0; j < x; j++ {
            c := lines[i][j]

            if i == 0 && j == 0 {
                if c != '/' {
                    return false
                }
            } else if i == 0 && j == x-1 {
                if c != '\\' {
                    return false
                }
            } else if i == y-1 && j == 0 {
                if c != '\\' {
                    return false
                }
            } else if i == y-1 && j == x-1 {
                if c != '/' {
                    return false
                }
            } else if i == 0 || i == y-1 || j == 0 || j == x-1 {
                if c != '*' {
                    return false
                }
            } else {
                if c != ' ' {
                    return false
                }
            }
        }
    }
    return true
}
```

### Logic
- Uses `/` and `\` for corners
- Uses `*` for borders
- Inside is space

---

## matchQuadC

```go
func matchQuadC(lines []string, x, y int) bool {
    for i := 0; i < y; i++ {
        for j := 0; j < x; j++ {
            c := lines[i][j]

            if (i == 0 && j == 0) || (i == 0 && j == x-1) {
                if c != 'A' {
                    return false
                }
            } else if (i == y-1 && j == 0) || (i == y-1 && j == x-1) {
                if c != 'C' {
                    return false
                }
            } else if i == 0 || i == y-1 || j == 0 || j == x-1 {
                if c != 'B' {
                    return false
                }
            } else {
                if c != ' ' {
                    return false
                }
            }
        }
    }
    return true
}
```

### Logic
- Top corners are `A`
- Bottom corners are `C`
- Borders are `B`
- Inside is space

---

## matchQuadD

```go
func matchQuadD(lines []string, x, y int) bool {
    for i := 0; i < y; i++ {
        for j := 0; j < x; j++ {
            c := lines[i][j]

            if (i == 0 && j == 0) || (i == 0 && j == x-1) {
                if c != 'A' {
                    return false
                }
            } else if (i == y-1 && j == 0) || (i == y-1 && j == x-1) {
                if c != 'C' {
                    return false
                }
            } else if i == 0 || i == y-1 || j == 0 || j == x-1 {
                if c != 'B' {
                    return false
                }
            } else {
                if c != ' ' {
                    return false
                }
            }
        }
    }
    return true
}
```

### Logic
Same border structure as QuadC rules.

---

## matchQuadE

```go
func matchQuadE(lines []string, x, y int) bool {
    for i := 0; i < y; i++ {
        for j := 0; j < x; j++ {
            c := lines[i][j]

            if i == 0 && j == 0 {
                if c != 'A' {
                    return false
                }
            } else if i == 0 && j == x-1 {
                if c != 'C' {
                    return false
                }
            } else if i == y-1 && j == 0 {
                if c != 'C' {
                    return false
                }
            } else if i == y-1 && j == x-1 {
                if c != 'A' {
                    return false
                }
            } else if i == 0 || i == y-1 || j == 0 || j == x-1 {
                if c != 'B' {
                    return false
                }
            } else {
                if c != ' ' {
                    return false
                }
            }
        }
    }
    return true
}
```

### Logic
- Corners alternate between `A` and `C`
- Borders are `B`
- Inside is space

---

## Final Summary

The quad checker works by:

- reading a shape
- validating its structure
- comparing it against known quad rule sets
- printing all matches found

It is a recognition system, not a generator.

