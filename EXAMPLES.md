# rofoc examples

Worked examples for rofoc: each one shows a small input with a wildcard lint problem and the exact report it produces.

## Example 1

```
$ rofoc sample1.txt
rofoc: record 1: ok (wildcard lint)
```

Exit status: 0.

## Example 2

```
$ rofoc sample2.txt
rofoc: record 2: ok (wildcard lint)
```

Exit status: 0.

## Example 3

```
$ rofoc sample3.txt
rofoc: record 3: fix (wildcard lint)
```

Exit status: 1.

