# desiw examples

Worked examples for desiw: each one shows a small input with a pem guard problem and the exact report it produces.

## Example 1

```
$ desiw sample1.txt
desiw: certificate 1: ok (pem guard)
```

Exit status: 0.

## Example 2

```
$ desiw sample2.txt
desiw: certificate 2: fix (pem guard)
```

Exit status: 1.

## Example 3

```
$ desiw sample3.txt
desiw: certificate 3: warn (pem guard)
```

Exit status: 1.

