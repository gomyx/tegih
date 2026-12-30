# hatod examples

Worked examples for hatod: each one shows a small input with a sig score problem and the exact report it produces.

## Example 1

```
$ hatod sample1.txt
hatod: certificate 1: ok (sig score)
```

Exit status: 0.

## Example 2

```
$ hatod sample2.txt
hatod: certificate 2: fix (sig score)
```

Exit status: 1.

## Example 3

```
$ hatod sample3.txt
hatod: certificate 3: warn (sig score)
```

Exit status: 1.

