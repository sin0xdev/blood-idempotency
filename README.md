# blood-idempotency

A model of one payment behind an idempotency key, checked exhaustively with the model checker in
[Blood](https://blood-lang.org)'s `verify` package. It checks four designs of the request handler, prints the
shortest run that breaks each flawed one, and proves the last.

The write-up is on my blog:
[Never charge twice](https://sin0xdev-pearl.vercel.app/posts/never-charge-twice/).

## What is modelled

One payment, one idempotency key, and everything that touches it:

- a client that sends the request and retries after a timeout, up to a fixed number of attempts,
- two workers that can pick up requests at the same time,
- a sweeper that finishes records left in progress,
- a card processor that counts charges,
- crashes, lost replies and duplicate requests, in any order.

Three rules must hold in every reachable state:

| Rule | Meaning |
| --- | --- |
| charged twice | The processor never charges the card more than once. |
| confirmed without a charge | The client is never told the payment succeeded when it did not. |
| stuck | The system never comes to rest with the key claimed for good, or with a charge and no record of it. |

A liveness check adds a fourth: every run ends with the record completed, with no fairness assumed.

## Results

`blood run --release` prints these, with the failing run for each violation:

| Design | Verdict |
| --- | --- |
| 1. Read the record, charge, write it | Charged twice, in 6 steps |
| 2. Claim the key before charging | Stuck, in 5 steps |
| 3. Claim, plus a sweeper | Charged twice, in 5 steps, with no crash |
| 4. Claim, sweeper, and a derived key at the processor | Proved: 170 reachable states |
| 4, with 3 attempts and 4 crashes | Proved: 940 reachable states |
| 5. Processor key only, one crash | Proved: 41 reachable states |
| 5, with two crashes | Stuck, in 7 steps |

The tests also prove design 4, rules and liveness, for every bound from 1 attempt and 0 crashes up to 3 attempts and
4 crashes.

Row 5 is there as a warning about bounds: a design can pass at one crash and fail at two.

## Files

| File | What it holds |
| --- | --- |
| `model.blood` | State, actions, the four designs, the step function and the rules |
| `report.blood` | Runs the checker and renders a failing run step by step |
| `main.blood` | Prints the verdict for each design |
| `model_tests.blood` | The same verdicts as tests, the sweep over bounds, and the liveness checks |

## Run it

Needs Blood 0.0.26 and Clang 16 or newer. Blood is pre-alpha and changes between releases; `package.blood` pins the
version.

```sh
blood test            # 7 tests
blood run --release   # verdicts and failing runs
```

## What a proof here means

The checker visits every state the model can reach, so "proved" is exhaustive for the model at the stated bounds. It
says nothing about code that does not match the model, or about failures the model leaves out: requests that never
arrive, a processor that forgets keys, key expiry, or a database that loses a committed write.
