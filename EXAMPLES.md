# vapal examples

Worked examples for vapal: each one shows a small input with a serial guard problem and the exact report it produces.

## Example 1

```
$ vapal sample1.txt
vapal: certificate 1: fix (serial guard)
```

Exit status: 1.

## Example 2

```
$ vapal sample2.txt
vapal: certificate 2: warn (serial guard)
```

Exit status: 1.

## Example 3

```
$ vapal sample3.txt
vapal: certificate 3: ok (serial guard)
```

Exit status: 0.

