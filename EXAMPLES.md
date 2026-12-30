# dixif examples

Worked examples for dixif: each one shows a small input with a dnssec diff problem and the exact report it produces.

## Example 1

```
$ dixif sample1.txt
dixif: record 1: ok (dnssec diff)
```

Exit status: 0.

## Example 2

```
$ dixif sample2.txt
dixif: record 2: warn (dnssec diff)
```

Exit status: 1.

## Example 3

```
$ dixif sample3.txt
dixif: record 3: ok (dnssec diff)
```

Exit status: 0.

