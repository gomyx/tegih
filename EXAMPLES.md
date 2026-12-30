# juzuw examples

Worked examples for juzuw: each one shows a small input with a dnssec fix problem and the exact report it produces.

## Example 1

```
$ juzuw sample1.txt
juzuw: record 1: ok (dnssec fix)
```

Exit status: 0.

## Example 2

```
$ juzuw sample2.txt
juzuw: record 2: ok (dnssec fix)
```

Exit status: 0.

## Example 3

```
$ juzuw sample3.txt
juzuw: record 3: fix (dnssec fix)
```

Exit status: 1.

