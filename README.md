# each

[![tests](https://github.com/bold-minds/each/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/each/actions/workflows/test.yaml)
[![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/94bb5c1d22ce09691900a1cc2b362ab4/raw/coverage.json)](https://github.com/bold-minds/each/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/each.svg)](https://pkg.go.dev/github.com/bold-minds/each)
[![License: MIT](https://img.shields.io/github/license/bold-minds/each)](LICENSE)

Find, filter, group: the predicate and key-function slice operations Go's standard library skipped.

## Why

Go's `slices` package covers sorting, searching and in-place edits, but not "find the element by field", "group by category", "split active from inactive" or "count the matches". `each` adds those seven operations, as generic functions with no dependencies.

Finding an element by ID usually takes a loop:

```go
var env Env
found := false
for _, e := range envs {
	if e.ID == envID {
		env = e
		found = true
		break
	}
}
if !found {
	return fmt.Errorf("env %s not found", envID)
}
```

With `each` it is one call:

```go
env, ok := each.Find(envs, func(e Env) bool { return e.ID == envID })
if !ok {
	return fmt.Errorf("env %s not found", envID)
}
```

## Install

```bash
go get github.com/bold-minds/each
```

Requires Go 1.21 or later (see `go.mod`).

## Quick start

```go
package main

import (
	"fmt"

	"github.com/bold-minds/each"
)

type User struct {
	ID     int
	Name   string
	Role   string
	Active bool
}

func (u User) String() string { return u.Name }

func main() {
	users := []User{
		{ID: 1, Name: "alice", Role: "admin", Active: true},
		{ID: 2, Name: "bob", Role: "editor", Active: true},
		{ID: 3, Name: "carol", Role: "admin", Active: false},
		{ID: 4, Name: "dave", Role: "editor", Active: true},
	}

	alice, ok := each.Find(users, func(u User) bool { return u.Name == "alice" })
	fmt.Println(alice.Role, ok)

	active := each.Filter(users, func(u User) bool { return u.Active })
	fmt.Println(active)

	byRole := each.GroupBy(users, func(u User) string { return u.Role })
	fmt.Println(byRole)

	byID := each.KeyBy(users, func(u User) int { return u.ID })
	fmt.Println(byID[3])

	on, off := each.Partition(users, func(u User) bool { return u.Active })
	fmt.Println(on, off)

	fmt.Println(each.Count(users, func(u User) bool { return u.Role == "admin" }))
	fmt.Println(each.Every(users, func(u User) bool { return u.Name != "" }))
}
```

Output:

```text
admin true
[alice bob dave]
map[admin:[alice carol] editor:[bob dave]]
carol
[alice bob dave] [carol]
2
true
```

## API

All seven functions take a slice and a function, never modify the slice, and accept a nil or empty slice (the function argument is then never called).

### `func Find[T any](s []T, pred func(T) bool) (T, bool)`

The first element for which `pred` is true, and `true`; `(zero, false)` if none matches. Unlike `slices.IndexFunc`, it returns the value, not an index. The element is returned by value; use a `[]*T` to avoid copying large structs.

### `func Filter[T any](s []T, pred func(T) bool) []T`

A new slice of the elements for which `pred` is true, in input order. Never nil: no matches gives an empty slice. The result is allocated with capacity `len(s)`; pass it through `slices.Clip` if a very selective filter leaves too much spare capacity.

```go
errLines := each.Filter(logs, func(l LogLine) bool { return l.Level == "error" })
```

### `func GroupBy[T any, K comparable](s []T, keyFn func(T) K) map[K][]T`

Groups elements by `keyFn`. Each element lands in exactly one group, and each group keeps input order.

```go
byRole := each.GroupBy(users, func(u User) string { return u.Role })
fmt.Println(byRole) // map[admin:[alice carol] editor:[bob dave]]
```

### `func KeyBy[T any, K comparable](s []T, keyFn func(T) K) map[K]T`

Indexes elements by `keyFn` for direct lookup. If two elements produce the same key, **the later one wins**; use `GroupBy` to keep all of them.

### `func Partition[T any](s []T, pred func(T) bool) (matched, unmatched []T)`

Splits `s` in one pass, calling `pred` once per element. Both results are non-nil and keep input order. Each half is allocated with capacity `len(s)`, so for a very skewed split of a large slice, two `Filter` calls or a loop use less memory.

### `func Count[T any](s []T, pred func(T) bool) int`

The number of elements for which `pred` is true.

```go
errCount := each.Count(logs, func(l LogLine) bool { return l.Level == "error" })
```

### `func Every[T any](s []T, pred func(T) bool) bool`

`true` if `pred` is true for every element, and for an empty slice. Stops at the first `false`. For "does any element match", use `slices.ContainsFunc`.

## Behaviour

- **Never panics on valid input.** Nil and empty slices are handled; see Nil-safe below.
- **Nil-safe.** For a nil or empty slice: `Filter` and `Partition` return empty non-nil slices, `GroupBy` and `KeyBy` return empty non-nil maps, `Find` returns `(zero, false)`, `Count` returns `0`, `Every` returns `true`.
- **Panics you can cause:** a nil `pred` or `keyFn` panics on the first element, as in `slices.IndexFunc`. A `keyFn` that returns a non-comparable dynamic value (a slice inside an `any`) panics in the map insert; `each` does not recover it.
- **Concurrency:** safe to call concurrently on the same slice as long as nothing modifies it during the call. No package-level state.
- **No reflection, no dependencies.**

## Non-goals

`each` has no `Map`, `Reduce`, `Fold`, `FlatMap` or `Zip`.

- **`Map`**: a transform reads more clearly as a short `for` loop at the call site.
- **`Reduce` / `Fold`**: you name an accumulator type, a reducer and an initial value; a loop with a named variable is easier to read.
- **`FindIndex`** is [`slices.IndexFunc`](https://pkg.go.dev/slices#IndexFunc) and **`Any`** is [`slices.ContainsFunc`](https://pkg.go.dev/slices#ContainsFunc).
- **Set operations** (union, intersect, unique) are in [`bold-minds/list`](https://github.com/bold-minds/list).
- **Iterators:** `each` works on `[]T`, not `iter.Seq`.

### Benchmarks

`go test -bench . -benchmem -run '^$' -count 1` on 1,000-element slices, Go 1.26.0, linux/amd64, Intel Core Ultra 9 275HX:

```text
BenchmarkFind_Hit-24           	 1306338	       887.4 ns/op	       0 B/op	       0 allocs/op
BenchmarkFind_Miss-24          	  755779	      1616 ns/op	       0 B/op	       0 allocs/op
BenchmarkFilter_Half-24        	  104048	     11041 ns/op	   49152 B/op	       1 allocs/op
BenchmarkGroupBy-24            	   32727	     36799 ns/op	  154273 B/op	      20 allocs/op
BenchmarkKeyBy-24              	   45276	     27405 ns/op	  131152 B/op	       5 allocs/op
BenchmarkPartition-24          	   77842	     15637 ns/op	   98304 B/op	       2 allocs/op
BenchmarkCount-24              	  753012	      1447 ns/op	       0 B/op	       0 allocs/op
BenchmarkEvery_AllTrue-24      	  771426	      1396 ns/op	       0 B/op	       0 allocs/op
BenchmarkEvery_EarlyFail-24    	835767801	         1.410 ns/op	       0 B/op	       0 allocs/op
```

`Find`, `Count` and `Every` do not allocate. `Filter` allocates one slice, `Partition` two, and `GroupBy` and `KeyBy` allocate as their maps grow. `Every_EarlyFail` fails on the first element, which shows the short-circuit.

## Related bold-minds packages

- [`list`](https://github.com/bold-minds/list): set operations on slices (Unique, Union, Intersect, Minus, Without).
- [`dig`](https://github.com/bold-minds/dig): nested data navigation; dig out a slice, then filter or group it with `each`.
- [`cond`](https://github.com/bold-minds/cond): a typed ternary and a blank-value check.

## License

MIT. See [LICENSE](LICENSE).
