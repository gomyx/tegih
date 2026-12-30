# guvom examples

Worked examples for guvom: each one shows a small input with a datetime guard problem and the exact report it produces.

## Example 1

```
$ guvom sample1.txt
guvom: table 1: warn (datetime guard)
```

Exit status: 1.

## Example 2

```
$ guvom sample2.txt
guvom: table 2: ok (datetime guard)
```

Exit status: 0.

## Example 3

```
$ guvom sample3.txt
guvom: table 3: fix (datetime guard)
```

Exit status: 1.

