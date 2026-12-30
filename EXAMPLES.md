# dulax examples

Worked examples for dulax: each one shows a small input with a idn guard problem and the exact report it produces.

## Example 1

```
$ dulax sample1.txt
dulax: URL 1: ok (idn guard)
```

Exit status: 0.

## Example 2

```
$ dulax sample2.txt
dulax: URL 2: warn (idn guard)
```

Exit status: 1.

## Example 3

```
$ dulax sample3.txt
dulax: URL 3: ok (idn guard)
```

Exit status: 0.

