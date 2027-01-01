# Examples — Viral Hook Scorecard

## Example 1: shipped scores

```sh
nadi run main.nadi
```

```text
curiosity=89
clarity=73
emotion=84
novelty=91
total=337 average=84 grade=strong
strong metrics=[89, 91]
```

## Example 2: tests

```sh
nadi test main.nadi
```

```text
test "total is exact" ... ok
test "grade matches average" ... ok
2 passed, 0 failed
```

## Example 3: your own scores

Edit `let scores = [...]` in `main.nadi`, update the two `test` blocks with
your expected total/grade, then run `nadi test main.nadi` before trusting
the report. A metric under 50 prints `watch: <score>`.
