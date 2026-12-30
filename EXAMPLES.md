# zifej examples

Worked examples for zifej: each one shows a small input with a timestamp watch problem and the exact report it produces.

## Example 1

```
$ zifej sample1.txt
zifej: timestamp 1: warn (timestamp watch)
```

Exit status: 1.

## Example 2

```
$ zifej sample2.txt
zifej: timestamp 2: fix (timestamp watch)
```

Exit status: 1.

## Example 3

```
$ zifej sample3.txt
zifej: timestamp 3: ok (timestamp watch)
```

Exit status: 0.

