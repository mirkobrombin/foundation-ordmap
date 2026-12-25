# ordmap

Maps for Foundation programs whose keys stay in order, so that neighbours, ranges and positions are
found as fast as single keys.

- `NewTexts` makes a map with texts as keys, `NewNumbers` one with numbers, and `New` one with keys of
  any type in the order that a function gives them.
- `Set`, `At`, `Visit`, `Edit`, `Has` and `Remove` work on one key.
- `First`, `Last`, `Floor` and `Ceiling` find neighbours, `Each` and `EachBetween` visit keys in
  order.
- `Rank`, `VisitAt`, `RemoveAt` and `EachPart` work with positions, for pages, medians and
  percentiles.

The keys stand in a tree that is balanced by weight, and all of this takes time with the logarithm of
the size. When the order does not matter, the `Map` of `vec` is faster.

## Use

```
dependency ordmap ^0.1.0 registry foundation
```

```foundation
import ordmap

fn best(scores ordmap.Map<i64, String>, count usize) String {
    var out = ""
    const size = scores.Len()
    const from = size - count if size > count else 0
    scores.EachPart(from, size, fn(score i64, name String) void capture(&out) {
        out += name + "\n"
    })
    out
}

fn sample() String {
    var scores = ordmap.NewNumbers<String>()
    discard scores.Set(70, "Ada")
    discard scores.Set(95, "Grace")
    discard scores.Set(81, "Alan")
    best(scores, 2)
}
```

The tests make 20000 random changes, compare every answer with that of a plain table, and check the
balance of the tree.

## License

MIT OR Apache-2.0.
