# zical examples

Worked examples for zical: each one shows a small input with a soa guard problem and the exact report it produces.

## Example 1

```
$ zical sample1.txt
zical: record 1: ok (soa guard)
```

Exit status: 0.

## Example 2

```
$ zical sample2.txt
zical: record 2: warn (soa guard)
```

Exit status: 1.

## Example 3

```
$ zical sample3.txt
zical: record 3: fix (soa guard)
```

Exit status: 1.

