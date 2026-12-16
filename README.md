# verifygate-pr-sample

A tiny demo repository showing [VerifyGate PR](https://github.com/ToniAdreal/verifygate-pr)
as a required pull-request gate.

The spec in `.verifygate/spec.json` defines the acceptance contract:
the unit tests must pass and the repro script must succeed. Every pull
request runs those deterministic checks; the verdict (PASS or FAIL)
comes from exit codes, never from a model. Each run seals a
hash-chained evidence record and publishes it to this repo's
`gh-pages` evidence viewer.

Try it: open a pull request that breaks `total()` in `cart.js` (for
example, drop the tax rate) and watch the VerifyGate check fail with a
replayable evidence record. Fix it and the check passes.

Verify any record yourself:

```bash
pip install "verifygate @ git+https://github.com/ToniAdreal/verifygate"
python3 -m verifygate verify --record <record>.json --spec .verifygate/spec.json --candidate .
python3 -m verifygate replay --record <record>.json --spec .verifygate/spec.json --candidate .
```
