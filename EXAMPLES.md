# sexuw examples

Worked examples for sexuw: each one shows a small input with a gallon diff problem and the exact report it produces.

## Example 1

```
$ sexuw sample1.txt
sexuw: quantity 1: ok (gallon diff)
```

Exit status: 0.

## Example 2

```
$ sexuw sample2.txt
sexuw: quantity 2: fix (gallon diff)
```

Exit status: 1.

## Example 3

```
$ sexuw sample3.txt
sexuw: quantity 3: warn (gallon diff)
```

Exit status: 1.

