# nuxod examples

Worked examples for nuxod: each one shows a small input with a fqdn guard problem and the exact report it produces.

## Example 1

```
$ nuxod sample1.txt
nuxod: record 1: ok (fqdn guard)
```

Exit status: 0.

## Example 2

```
$ nuxod sample2.txt
nuxod: record 2: ok (fqdn guard)
```

Exit status: 0.

## Example 3

```
$ nuxod sample3.txt
nuxod: record 3: warn (fqdn guard)
```

Exit status: 1.

