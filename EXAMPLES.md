# varaf examples

Worked examples for varaf: each one shows a small input with a business lint problem and the exact report it produces.

## Example 1

```
$ varaf sample1.txt
varaf: timestamp 1: ok (business lint)
```

Exit status: 0.

## Example 2

```
$ varaf sample2.txt
varaf: timestamp 2: warn (business lint)
```

Exit status: 1.

## Example 3

```
$ varaf sample3.txt
varaf: timestamp 3: ok (business lint)
```

Exit status: 0.

