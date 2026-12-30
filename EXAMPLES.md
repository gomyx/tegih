# hazar examples

Worked examples for hazar: each one shows a small input with a datetime lint problem and the exact report it produces.

## Example 1

```
$ hazar sample1.txt
hazar: table 1: ok (datetime lint)
```

Exit status: 0.

## Example 2

```
$ hazar sample2.txt
hazar: table 2: ok (datetime lint)
```

Exit status: 0.

## Example 3

```
$ hazar sample3.txt
hazar: table 3: warn (datetime lint)
```

Exit status: 1.

