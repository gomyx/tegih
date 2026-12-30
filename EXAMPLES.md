# vigot examples

Worked examples for vigot: each one shows a small input with a unix diff problem and the exact report it produces.

## Example 1

```
$ vigot sample1.txt
vigot: timestamp 1: fix (unix diff)
```

Exit status: 1.

## Example 2

```
$ vigot sample2.txt
vigot: timestamp 2: ok (unix diff)
```

Exit status: 0.

## Example 3

```
$ vigot sample3.txt
vigot: timestamp 3: warn (unix diff)
```

Exit status: 1.

