# fibit examples

Worked examples for fibit: each one shows a small input with a punycode lint problem and the exact report it produces.

## Example 1

```
$ fibit sample1.txt
fibit: URL 1: ok (punycode lint)
```

Exit status: 0.

## Example 2

```
$ fibit sample2.txt
fibit: URL 2: ok (punycode lint)
```

Exit status: 0.

## Example 3

```
$ fibit sample3.txt
fibit: URL 3: fix (punycode lint)
```

Exit status: 1.

