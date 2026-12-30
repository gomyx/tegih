# didin examples

Worked examples for didin: each one shows a small input with a signal audit problem and the exact report it produces.

## Example 1

```
$ didin sample1.txt
didin: instruction 1: warn (signal audit)
```

Exit status: 1.

## Example 2

```
$ didin sample2.txt
didin: instruction 2: ok (signal audit)
```

Exit status: 0.

## Example 3

```
$ didin sample3.txt
didin: instruction 3: fix (signal audit)
```

Exit status: 1.

