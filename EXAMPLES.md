# jadig examples

Worked examples for jadig: each one shows a small input with a unix audit problem and the exact report it produces.

## Example 1

```
$ jadig sample1.txt
jadig: timestamp 1: ok (unix audit)
```

Exit status: 0.

## Example 2

```
$ jadig sample2.txt
jadig: timestamp 2: warn (unix audit)
```

Exit status: 1.

## Example 3

```
$ jadig sample3.txt
jadig: timestamp 3: ok (unix audit)
```

Exit status: 0.

