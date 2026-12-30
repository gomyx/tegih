# direv examples

Worked examples for direv: each one shows a small input with a expiry guard problem and the exact report it produces.

## Example 1

```
$ direv sample1.txt
direv: certificate 1: fix (expiry guard)
```

Exit status: 1.

## Example 2

```
$ direv sample2.txt
direv: certificate 2: warn (expiry guard)
```

Exit status: 1.

## Example 3

```
$ direv sample3.txt
direv: certificate 3: ok (expiry guard)
```

Exit status: 0.

