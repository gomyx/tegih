# titag examples

Worked examples for titag: each one shows a small input with a dst guard problem and the exact report it produces.

## Example 1

```
$ titag sample1.txt
titag: timestamp 1: fix (dst guard)
```

Exit status: 1.

## Example 2

```
$ titag sample2.txt
titag: timestamp 2: ok (dst guard)
```

Exit status: 0.

## Example 3

```
$ titag sample3.txt
titag: timestamp 3: fix (dst guard)
```

Exit status: 1.

