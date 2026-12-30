# moboq examples

Worked examples for moboq: each one shows a small input with a dkim map problem and the exact report it produces.

## Example 1

```
$ moboq sample1.txt
moboq: address 1: fix (dkim map)
```

Exit status: 1.

## Example 2

```
$ moboq sample2.txt
moboq: address 2: fix (dkim map)
```

Exit status: 1.

## Example 3

```
$ moboq sample3.txt
moboq: address 3: ok (dkim map)
```

Exit status: 0.

