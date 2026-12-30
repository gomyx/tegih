# sorix examples

Worked examples for sorix: each one shows a small input with a cmyk score problem and the exact report it produces.

## Example 1

```
$ sorix sample1.txt
sorix: color 1: ok (cmyk score)
```

Exit status: 0.

## Example 2

```
$ sorix sample2.txt
sorix: color 2: warn (cmyk score)
```

Exit status: 1.

## Example 3

```
$ sorix sample3.txt
sorix: color 3: fix (cmyk score)
```

Exit status: 1.

