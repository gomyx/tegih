# niluh examples

Worked examples for niluh: each one shows a small input with a expose guard problem and the exact report it produces.

## Example 1

```
$ niluh sample1.txt
niluh: instruction 1: ok (expose guard)
```

Exit status: 0.

## Example 2

```
$ niluh sample2.txt
niluh: instruction 2: ok (expose guard)
```

Exit status: 0.

## Example 3

```
$ niluh sample3.txt
niluh: instruction 3: warn (expose guard)
```

Exit status: 1.

