# jabih examples

Worked examples for jabih: each one shows a small input with a duration lint problem and the exact report it produces.

## Example 1

```
$ jabih sample1.txt
jabih: quantity 1: ok (duration lint)
```

Exit status: 0.

## Example 2

```
$ jabih sample2.txt
jabih: quantity 2: warn (duration lint)
```

Exit status: 1.

## Example 3

```
$ jabih sample3.txt
jabih: quantity 3: warn (duration lint)
```

Exit status: 1.

