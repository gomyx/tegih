# sorub examples

Worked examples for sorub: each one shows a small input with a local guard problem and the exact report it produces.

## Example 1

```
$ sorub sample1.txt
sorub: address 1: warn (local guard)
```

Exit status: 1.

## Example 2

```
$ sorub sample2.txt
sorub: address 2: ok (local guard)
```

Exit status: 0.

## Example 3

```
$ sorub sample3.txt
sorub: address 3: fix (local guard)
```

Exit status: 1.

