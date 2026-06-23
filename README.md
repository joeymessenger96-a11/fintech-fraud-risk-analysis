# Payments Fraud Risk & Threshold Economics

I built this to answer one question: where's the smartest point to start blocking risky payments, without blocking loads of real customers in the process?

**[View the live interactive dashboard](https://public.tableau.com/views/PaymentsFraudRiskThresholdEconomics/Dashboard1)**

![Dashboard](images/fraud-dashboard.png)

## The result

A risk threshold of **0.44** is the sweet spot: lowest total cost at around **£3.45M**, and it still catches **99.4% of fraud**. Go lower and you block too many genuine payments; go higher and the fraud you miss starts piling up fast.

## Why it's a money question

Fraud detection sounds like a modelling problem, but it's really about cost. Every threshold has two things working against each other: the fraud you don't catch, and the real customers you wrongly block. Block too hard and you lose revenue and annoy people; block too softly and fraud eats into the bottom line. The whole point is finding the threshold where those two costs together are lowest, and putting an actual number on it.

## How I did it

I used PaySim, a synthetic mobile-money dataset modelled on real transaction behaviour. I built it to handle proper volume (millions of rows), so I indexed the tables and did the heavy aggregation in SQL before bringing anything into Python.

- **SQL** to find where the fraud sits (by type, amount, time of day) and the total value at risk, then window functions to build the features fraud teams actually use: transaction velocity, time since last transaction, balance-drain ratio.
- **Python** to model it. A simple rules-based score as a baseline, then a trained classifier checked it could beat that baseline. Validated on a stratified hold-out set, judged on precision/recall rather than accuracy (which is useless here, you can be 99% accurate just by guessing "never fraud").
- **The economics**: for every threshold I worked out fraud caught, fraud missed (£), and genuine money wrongly blocked (£), then summed them into a net-cost curve. The best threshold is wherever that curve bottoms out.

## What stood out

1. **Net cost bottoms out at 0.44** (~£3.45M). Below it, false positives and blocked revenue climb steeply; above it, missed fraud climbs even faster.
2. **The trade-off is really lopsided.** False positives drop steadily as you raise the threshold, but missed fraud stays flat and then explodes past about 0.8, which is why the sweet spot sits well below 1.0.
3. **At 0.44 you still catch 99.4% of fraud**, so you're not trading away fraud-catching to save money. You get both.

## What I'd recommend

Run the model at a 0.44 threshold: lowest total cost and still 99.4% of fraud caught. The dashboard lets you drag the threshold around and watch the numbers move, so if the cost of blocking a good customer vs missing a fraud ever changes, say during a fraud spike, you can re-tune it.

## Tools

SQL (SQLite, window functions), Python (pandas, scikit-learn), Tableau Public
