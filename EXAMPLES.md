# vofos examples

Worked examples for vofos: each one shows a small input with a hostname audit problem and the exact report it produces.

## Example 1

```
$ vofos sample1.txt
vofos: certificate 1: ok (hostname audit)
```

Exit status: 0.

## Example 2

```
$ vofos sample2.txt
vofos: certificate 2: warn (hostname audit)
```

Exit status: 1.

## Example 3

```
$ vofos sample3.txt
vofos: certificate 3: warn (hostname audit)
```

Exit status: 1.

