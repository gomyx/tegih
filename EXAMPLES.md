# canam examples

Worked examples for canam: each one shows a small input with a issuer watch problem and the exact report it produces.

## Example 1

```
$ canam sample1.txt
canam: certificate 1: ok (issuer watch)
```

Exit status: 0.

## Example 2

```
$ canam sample2.txt
canam: certificate 2: ok (issuer watch)
```

Exit status: 0.

## Example 3

```
$ canam sample3.txt
canam: certificate 3: warn (issuer watch)
```

Exit status: 1.

