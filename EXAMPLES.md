# xecan examples

Worked examples for xecan: each one shows a small input with a leap scan problem and the exact report it produces.

## Example 1

```
$ xecan sample1.txt
xecan: timestamp 1: ok (leap scan)
```

Exit status: 0.

## Example 2

```
$ xecan sample2.txt
xecan: timestamp 2: fix (leap scan)
```

Exit status: 1.

## Example 3

```
$ xecan sample3.txt
xecan: timestamp 3: warn (leap scan)
```

Exit status: 1.

