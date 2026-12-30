# vunom examples

Worked examples for vunom: each one shows a small input with a lockfile lint problem and the exact report it produces.

## Example 1

```
$ vunom sample1.txt
vunom: version 1: warn (lockfile lint)
```

Exit status: 1.

## Example 2

```
$ vunom sample2.txt
vunom: version 2: fix (lockfile lint)
```

Exit status: 1.

## Example 3

```
$ vunom sample3.txt
vunom: version 3: ok (lockfile lint)
```

Exit status: 0.

