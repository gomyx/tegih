# nikaw examples

Worked examples for nikaw: each one shows a small input with a user lint problem and the exact report it produces.

## Example 1

```
$ nikaw sample1.txt
nikaw: instruction 1: ok (user lint)
```

Exit status: 0.

## Example 2

```
$ nikaw sample2.txt
nikaw: instruction 2: ok (user lint)
```

Exit status: 0.

## Example 3

```
$ nikaw sample3.txt
nikaw: instruction 3: warn (user lint)
```

Exit status: 1.

