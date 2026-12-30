# tuvut examples

Worked examples for tuvut: each one shows a small input with a keysize lint problem and the exact report it produces.

## Example 1

```
$ tuvut sample1.txt
tuvut: certificate 1: warn (keysize lint)
```

Exit status: 1.

## Example 2

```
$ tuvut sample2.txt
tuvut: certificate 2: warn (keysize lint)
```

Exit status: 1.

## Example 3

```
$ tuvut sample3.txt
tuvut: certificate 3: ok (keysize lint)
```

Exit status: 0.

