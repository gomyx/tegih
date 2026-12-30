# dehoh examples

Worked examples for dehoh: each one shows a small input with a alpn lint problem and the exact report it produces.

## Example 1

```
$ dehoh sample1.txt
dehoh: certificate 1: fix (alpn lint)
```

Exit status: 1.

## Example 2

```
$ dehoh sample2.txt
dehoh: certificate 2: fix (alpn lint)
```

Exit status: 1.

## Example 3

```
$ dehoh sample3.txt
dehoh: certificate 3: ok (alpn lint)
```

Exit status: 0.

