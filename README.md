# fourshots

Decides when to retry a failed UPI AutoPay payment.

In India, a failed UPI AutoPay payment may be tried four times in total: once, plus three retries. After that the payment is cancelled for the cycle. Razorpay's [documented default](https://razorpay.com/docs/payments/subscriptions/payment-retries/) retries on the following days. If the account is empty on the 26th, it is usually still empty on the 27th, 28th and 29th, because salaries arrive around the 1st.

fourshots reads why the payment failed. It spreads retries across the month when the balance was low, and stops when no retry could ever work.

![Daily retries use up all four attempts on 26 to 29 September while the account is empty. fourshots waits and collects on 4 October with two attempts left.](docs/four-attempts.svg)

## Results

Across 20 simulated groups of customers, fourshots recovered **38.8% more money on average** than daily retries, and was ahead in all 20 (from +28.0% to +54.1%).

One group of 2,000 payments in detail. Its settings were fixed before the first run, and it turned out better than average:

| | Daily retries | fourshots | Change |
|:--|--:|--:|--:|
| Payments recovered | 44.1% | 62.8% | +42.4% |
| Money recovered | ₹49,85,233 | ₹74,39,249 | +49.2% |
| Mandates saved | 883 | 1,601 | +81.3% |
| Attempts used | 5,857 | 4,057 | −30.7% |
| Attempts per recovery | 6.63 | 3.23 | −51.3% |
| Attempts that could never work | 1,508 | 453 | |

**Where it is worse**

- **Slower:** the money arrives 6.0 days after the due date on average, against 0.6 for daily retries.
- **Some payments are lost:** daily retries recovered 78 payments worth ₹3,29,169 that fourshots did not. It gained ₹27,83,185 on 452 others, 8.5x as much.
- **It depends on why payments fail:** if low balance causes only 35% of failures instead of the assumed 55%, the gain drops to 8.0%.

## Can you trust a simulation?

There is no public data on why recurring payments fail in India, so the customers are simulated. To keep that fair:

- The settings were committed before the simulator existed, and assumptions are marked as assumptions.
- The retry logic only sees what a merchant would see: the error code, time, amount and attempts used. A test enforces this.
- Both sides follow the same NPCI and RBI rules: four attempts, allowed hours, 24 hours' notice and extra approval for large amounts.
- Those rules are written twice, in Python and in Rust, and compared on 20,000 random cases.
- CI reruns the benchmark and fails if the tables above no longer match it.

## Run it

```bash
pip install -e ".[dev]"
python -m fourshots.benchmark             # the table above
python -m fourshots.benchmark --replicate # all 20 groups
pytest -q                                 # 382 tests
```

It also runs as a service that takes Razorpay webhooks in test mode, books the retry or creates a payment link, and logs each decision so that later edits can be detected. It refuses live keys. Razorpay has no call to retry on a chosen date, so the retry is scheduled but not sent to the bank. See [how to set it up](docs/details.md#running-it).

An optional AI step can read error messages the rules don't recognise. It never chooses when to charge anyone. This repository ships no cache of its answers, so it plays no part in the results above.

## More

- [The idea on one page](https://mohil-ahuja.github.io/fourshots/)
- [Full write-up](docs/details.md), [architecture](ARCHITECTURE.md) and [decisions](DECISIONS.md)

Built for the Razorpay AI Buildathon 2026. MIT license.
