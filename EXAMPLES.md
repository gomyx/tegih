# wizuv examples

Worked examples for wizuv: each one shows a small input with a issuer score problem and the exact report it produces.

## Example 1

```
$ wizuv sample1.txt
wizuv: certificate 1: ok (issuer score)
```

Exit status: 0.

## Example 2

```
$ wizuv sample2.txt
wizuv: certificate 2: fix (issuer score)
```

Exit status: 1.

## Example 3

```
$ wizuv sample3.txt
wizuv: certificate 3: warn (issuer score)
```

Exit status: 1.

