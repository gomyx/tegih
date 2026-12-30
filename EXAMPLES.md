# bovik examples

Worked examples for bovik: each one shows a small input with a cipher fix problem and the exact report it produces.

## Example 1

```
$ bovik sample1.txt
bovik: certificate 1: ok (cipher fix)
```

Exit status: 0.

## Example 2

```
$ bovik sample2.txt
bovik: certificate 2: fix (cipher fix)
```

Exit status: 1.

## Example 3

```
$ bovik sample3.txt
bovik: certificate 3: warn (cipher fix)
```

Exit status: 1.

