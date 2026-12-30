# levas examples

Worked examples for levas: each one shows a small input with a unit lint problem and the exact report it produces.

## Example 1

```
$ levas sample1.txt
levas: quantity 1: fix (unit lint)
```

Exit status: 1.

## Example 2

```
$ levas sample2.txt
levas: quantity 2: ok (unit lint)
```

Exit status: 0.

## Example 3

```
$ levas sample3.txt
levas: quantity 3: warn (unit lint)
```

Exit status: 1.

