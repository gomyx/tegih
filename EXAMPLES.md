# mukuk examples

Worked examples for mukuk: each one shows a small input with a bump audit problem and the exact report it produces.

## Example 1

```
$ mukuk sample1.txt
mukuk: version 1: warn (bump audit)
```

Exit status: 1.

## Example 2

```
$ mukuk sample2.txt
mukuk: version 2: fix (bump audit)
```

Exit status: 1.

## Example 3

```
$ mukuk sample3.txt
mukuk: version 3: ok (bump audit)
```

Exit status: 0.

