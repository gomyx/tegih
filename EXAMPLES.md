# wahed examples

Worked examples for wahed: each one shows a small input with a octal guard problem and the exact report it produces.

## Example 1

```
$ wahed sample1.txt
wahed: document 1: fix (octal guard)
```

Exit status: 1.

## Example 2

```
$ wahed sample2.txt
wahed: document 2: ok (octal guard)
```

Exit status: 0.

## Example 3

```
$ wahed sample3.txt
wahed: document 3: warn (octal guard)
```

Exit status: 1.

