# Options for the officer-routing model

This note explains our current plan and two ways to turn the work in
[notebooks/02-model.ipynb](../notebooks/02-model.ipynb) into officer schedules.

## The idea in plain words

We want to decide how many parking officers to hire and where to send them, so
that the fines they collect minus their wages is as large as possible. We don't
know ahead of time which cars will be illegally parked, so we first **predict**
and then **optimize** (choose the best plan).

**Option 0: "What was the best we could have done?"** (our current plan)
We use what actually happened: which cars were illegal and when each one was
there. No prediction is needed. The optimization finds the best schedule after
the fact.

**Option 1: "Is this car illegal?"**
We take the list of cars from the survey, including when each one arrived and
left. A model guesses how likely each car is to be illegal. The optimization then
sends officers, minute by minute, to the cars most worth checking.

**Option 2: "How many illegal cars will show up here?"**
We forget about individual cars. A model guesses how many illegal cars to expect
on each street segment in each 15 minutes. The optimization then tells each
officer which segment to be on for every 15 minutes of the shift.

**How they differ**

| | Option 0 (current) | Option 1 | Option 2 |
|---|---|---|---|
| The prediction is about | nothing, no prediction | one car | one street segment for 15 minutes |
| Prediction model | none | logistic regression | Poisson regression |
| Do we know which cars are illegal? | yes | no, only the chance | no, only how many to expect |
| Do we know when cars arrive? | yes, from the survey | yes, from the survey | no, only how many to expect |
| An officer's instruction | "ticket this car at 9:05" | "ticket this car at 9:05" | "be on this segment from 9:00 to 9:15" |
| Could we make the plan the day before? | no | no | yes |

**Option 2 is the more realistic one**, because in real life nobody knows when a
particular car will arrive. Option 0 is the optimization model already written in
the README, and Option 1 is a small change to it.

## What all options share

- **A segment** is one side of one block (`ELMNTKEY`). There are 28.
- **Two days.** Each segment was surveyed on different calendar dates. We call
  its first date **day 1** and its second **day 2**, so both days cover all 28
  segments. Segment 1022 has a third date with a single car, which we drop.
- **Day:** 7:00 to 18:00.
- **Officers:** 8-hour shifts starting at 7:00, 8:00, 9:00 or 10:00, costing
  $278.84 each.
- **Fines:** $78 in commercial vehicle load zones (`CVLZ`, `CVLZ/PS`,
  `PS-CVLZ`) and $63 in other loading zones (`L/UL`, `LOAD`, `PS-VEN`).
- **Walking:** shortest walking path between segments, at 84 m per minute.
- **A ticket** takes 2 minutes.

---

## Option 0: hindsight (our current plan)

This is the [README's optimization model](../README.md#optimization-model) as
written. It uses no prediction: it takes what actually happened on a day, including
which cars were illegal and when each arrived and left, and finds the most
profitable schedule.

### Lookup table

| Symbol | Plain meaning |
|---|---|
| $i$ | one parked car |
| $j, l$ | street segments |
| $k$ | one officer |
| $t, t'$ | a minute of the day, 1 (7:00) to 660 (17:59) |
| $x_i$ | 1 if car $i$ really was illegally parked |
| $p$ | a shift start minute: 1, 61, 121 or 181 (the set $P$) |
| $F_i$ | fine for car $i$ |
| $C$ | cost of one officer's shift ($278.84) |
| $a_i, e_i$ | first and last minute car $i$ is parked |
| $s_i$ | segment where car $i$ is parked |
| $\tau_{jl}$ | minutes to walk from segment $j$ to segment $l$ |
| $y_i$ | **decision:** 1 if car $i$ is ticketed |
| $z_{ikt}$ | **decision:** 1 if officer $k$ starts ticketing car $i$ at minute $t$ |
| $u_{jkt}$ | **decision:** 1 if officer $k$ is on segment $j$ at minute $t$ |
| $w_k$ | **decision:** 1 if officer $k$ is hired |
| $v_{kp}$ | **decision:** 1 if officer $k$ takes the shift starting at $p$ |

### Objective function

```math
\max \underbrace{\sum_{i} F_i x_i y_i}_{\text{fines}} - \underbrace{\sum_{k} C w_k}_{\text{officer wages}}
```

**In plain words:** add up the fine of every illegal car we ticket, then subtract
the wage of every officer we hire. Make the result as large as possible.

### Constraints (the rules)

**Only illegally parked cars are ticketed.**

```math
y_i \le x_i
```

**1. The officer is on the car's segment for both minutes of the ticket.**

```math
z_{ikt} \le u_{s_i kt}, \qquad z_{ikt} \le u_{s_i k,t+1}
```

**2. Each hired officer has exactly one shift.**

```math
\sum_{p \in P} v_{kp} = w_k
```

**3. An officer writes one ticket at a time.** A ticket lasts 2 minutes, so at
most one can have started in this minute or the one before.

```math
\sum_{i} \left( z_{ikt} + z_{ik,t-1} \right) \le 1
```

**4. A car counts as ticketed only if a ticket starts while it is parked.** This
also stops a car being ticketed twice.

```math
y_i = \sum_{k} \sum_{t = a_i}^{e_i - 1} z_{ikt}
```

**5. Officers are only on the street during their shift.**

```math
u_{jkt} \le \sum_{p \in P \,:\, p \le t \le p + 479} v_{kp}
```

**6. Walking takes time.** An officer cannot be on segment $j$ and then on
segment $l$ sooner than the walk allows.

```math
u_{jkt} + u_{lkt'} \le 1 \qquad j \ne l,\ 0 \le t' - t \le \tau_{jl}
```

**7. Every decision is yes or no** (0 or 1).

### The catch

**It is not realistic.** Nobody knows in advance when a car will arrive or whether
it will be illegal, so this schedule could not be handed to an officer. Its use is
as a **benchmark**: the most profit that was possible under these rules.

---

## Option 1: logistic regression

### What it predicts

For each car, the **probability that it is illegally parked**, from three facts:
the segment, the type of space, and the hour it arrived. We call this $p_i$. A
value of 0.60 means "cars like this one are illegal about 60% of the time".

It is a ridge logistic regression (`C=0.3`). On dates it did not train on:

| Measure | Model | Always guessing the overall rate |
|---|---|---|
| AUC (0.5 is a coin flip, 1 is perfect) | 0.663 | 0.500 |
| Log loss (lower is better) | 0.641 | 0.686 |
| Accuracy | 63% | 57% |

So it does better than guessing, but not by a lot.

### How the optimization uses it

We use the [README's optimization model](../README.md#optimization-model) with
one change. The README assumes we know which cars are illegal ($x_i$, 1 or 0).
We replace that with the probability $p_i$. A $78 car with a 0.60 chance is worth
0.60 × $78 = $46.80 to the model.

### Lookup table

| Symbol | Plain meaning |
|---|---|
| $i$ | one parked car |
| $j, l$ | street segments |
| $k$ | one officer |
| $t, t'$ | a minute of the day, 1 (7:00) to 660 (17:59) |
| $p$ | a shift start minute: 1, 61, 121 or 181 (the set $P$) |
| $p_i$ | chance car $i$ is illegal (from the prediction). Not the same as $p$ |
| $F_i$ | fine for car $i$ |
| $C$ | cost of one officer's shift ($278.84) |
| $a_i, e_i$ | first and last minute car $i$ is parked |
| $s_i$ | segment where car $i$ is parked |
| $\tau_{jl}$ | minutes to walk from segment $j$ to segment $l$ |
| $y_i$ | **decision:** 1 if car $i$ is ticketed |
| $z_{ikt}$ | **decision:** 1 if officer $k$ starts ticketing car $i$ at minute $t$ |
| $u_{jkt}$ | **decision:** 1 if officer $k$ is on segment $j$ at minute $t$ |
| $w_k$ | **decision:** 1 if officer $k$ is hired |
| $v_{kp}$ | **decision:** 1 if officer $k$ takes the shift starting at $p$ |

### Objective function

```math
\max \underbrace{\sum_{i} F_i p_i y_i}_{\text{expected fines}} - \underbrace{\sum_{k} C w_k}_{\text{officer wages}}
```

**In plain words:** for every car we ticket ($y_i = 1$), count its fine times the
chance it is really illegal. Add these up. Then subtract the wage of every
officer we hire. Make the result as large as possible.

So one more officer is only hired if the extra expected fines are more than
$278.84.

### Constraints (the rules)

**1. The officer is on the car's segment for both minutes of the ticket.**

```math
z_{ikt} \le u_{s_i kt}, \qquad z_{ikt} \le u_{s_i k,t+1}
```

**2. Each hired officer has exactly one shift.**

```math
\sum_{p \in P} v_{kp} = w_k
```

**3. An officer writes one ticket at a time.** A ticket lasts 2 minutes, so at
most one can have started in this minute or the one before.

```math
\sum_{i} \left( z_{ikt} + z_{ik,t-1} \right) \le 1
```

**4. A car counts as ticketed only if a ticket starts while it is parked.** This
also stops a car being ticketed twice.

```math
y_i = \sum_{k} \sum_{t = a_i}^{e_i - 1} z_{ikt}
```

**5. Officers are only on the street during their shift.**

```math
u_{jkt} \le \sum_{p \in P \,:\, p \le t \le p + 479} v_{kp}
```

**6. Walking takes time.** An officer cannot be on segment $j$ and then on
segment $l$ sooner than the walk allows.

```math
u_{jkt} + u_{lkt'} \le 1 \qquad j \ne l,\ 0 \le t' - t \le \tau_{jl}
```

**7. Every decision is yes or no** (0 or 1).

The README also has $y_i \le x_i$ ("only ticket illegal cars"). We remove it,
because the model no longer knows which cars are illegal. After solving, we score
the plan with the truth: only the ticketed cars that really were illegal earn a
fine.

### The catch

The model knows when every car arrives and leaves. It answers "if we knew when
cars come, but not which are illegal, where should officers go?" We could not
hand this schedule to an officer in advance.

---

## Option 2: Poisson regression

### What it predicts

A **count**: how many illegal cars will arrive on a segment during a 15-minute
block. We call this $\lambda_{lb}$. A value of 0.8 means "on average, 0.8 illegal
cars". It does not say which cars, or exactly when.

Poisson regression is the standard choice for predicting counts, and it never
predicts a negative number. We use a ridge version with the segment, space type,
time block, and segment combined with time block, so each segment can have its
own busy times.

It trains on one day and is tested on the other, then the days swap:

| | Test on day 1 | Test on day 2 |
|---|---|---|
| Mean absolute error (cars per block) | 0.456 | 0.466 |
| Poisson deviance (lower is better) | 0.897 | 0.875 |
| Actual illegal cars | 542 | 523 |
| Forecast illegal cars | 523 | 542 |

The totals are close. A single block is hard to predict: the average block has
about 0.35 illegal cars and the typical miss is 0.46. Use the forecast to compare
busier and quieter places, not to promise a car.

### Why 15 minutes

- **An hour is too long.** 78% of illegal stays last 15 minutes or less, so what
  is parked on a segment changes several times an hour. With hourly predictions,
  officers would have no reason to move within the hour.
- **Much shorter is impractical.** Walking would use up most of a 5-minute block,
  and with one training day we expect such a forecast to be mostly noise.
- **15 minutes is workable.** It leaves time to walk to a nearby segment and
  still write tickets.

This is a design choice. We have not tested 5 or 30 minutes. An hourly forecast
split into quarters was slightly more accurate (error 0.452, deviance 0.845), but
it cannot tell the four blocks of an hour apart.

### How the optimization uses it

The README model needs a list of cars with arrival and departure times. A
forecast has no such list, so this option needs its own optimization model. It
decides, for every officer and every block, **which segment to go to next**
(staying put is allowed).

Walking eats into the block, so the same segment is worth less to an officer who
has to walk there. We work out the value of every possible move **before**
solving, in four steps:

| Step | Plain words | Formula |
|---|---|---|
| 1 | walking time from $j$ to $l$ | $\tau_{jl}$ |
| 2 | minutes left in the block | $m_{jl} = 15 - \tau_{jl}$ |
| 3 | cars the officer can expect to ticket | $g_{jlb} = \min\left( \lambda_{lb} \dfrac{m_{jl}}{15},\ \left\lfloor \dfrac{m_{jl}}{2} \right\rfloor \right)$ |
| 4 | expected fines for the move | $F_{lb} \times g_{jlb}$ |

Step 3 takes the **smaller** of two limits:

- how many illegal cars **show up** in the minutes left (assuming they arrive
  evenly through the block)
- how many the officer **has time to ticket** at 2 minutes each, rounded down

Example for a segment with 0.8 expected cars and a $78 fine (the walking times
are made up):

| Officer was | Walk | Minutes left | Cars show up | Time allows | $g$ | Expected fines |
|---|---|---|---|---|---|---|
| already there | 0 | 15 | 0.80 | 7 | 0.80 | $62 |
| 4 minutes away | 4 | 11 | 0.59 | 5 | 0.59 | $46 |
| 9 minutes away | 9 | 6 | 0.32 | 3 | 0.32 | $25 |

A walk of 15 minutes or more cannot be made in one move.

### Lookup table

| Symbol | Plain meaning |
|---|---|
| $j$ | segment the officer comes from |
| $l$ | segment the officer goes to ($j = l$ means staying) |
| $k$ | one officer |
| $b$ | a 15-minute block, 1 (7:00) to 44 (17:45) |
| $p$ | a shift start block: 1, 5, 9 or 13 (the set $P$) |
| $\lambda_{lb}$ | expected illegal cars on segment $l$ in block $b$ (from the prediction) |
| $\tau_{jl}$ | minutes to walk from $j$ to $l$ |
| $m_{jl}$ | minutes left in the block after walking |
| $g_{jlb}$ | cars the officer can expect to ticket after this move |
| $F_{lb}$ | fine on segment $l$; if it has two space types, their average weighted by the forecast |
| $C$ | cost of one officer's shift ($278.84) |
| $q_{jlkb}$ | **decision:** 1 if officer $k$ goes from $j$ to $l$ for block $b$ |
| $w_k$ | **decision:** 1 if officer $k$ is hired |
| $v_{kp}$ | **decision:** 1 if officer $k$ takes the shift starting at $p$ |
| $n_{lkb}$ | shorthand for $\sum_j q_{jlkb}$: 1 if officer $k$ is on $l$ in block $b$ |

Everything down to $C$ is a **number we already have**. The model only chooses
$q$, $w$ and $v$.

### Objective function

```math
\max \underbrace{\sum_{j,l,k,b} F_{lb}\, g_{jlb}\, q_{jlkb}}_{\text{expected fines}} - \underbrace{\sum_{k} C w_k}_{\text{officer wages}}
```

**In plain words:** every possible move has a dollar value, $F_{lb} g_{jlb}$.
The switch $q_{jlkb}$ is 1 for the moves the officers actually make and 0 for all
others, so only the chosen moves are counted. Add them up, subtract wages, and
make the result as large as possible.

An officer picks the move with the best result over the **whole shift**, not just
the next block, because where they end up affects what they can reach later.

### Constraints (the rules)

**1. Each hired officer has exactly one shift.**

```math
\sum_{p \in P} v_{kp} = w_k
```

**2. On shift, an officer makes exactly one move per block; off shift, none.** A
shift is 32 blocks. This also means one segment at a time.

```math
\sum_{j,l} q_{jlkb} = \sum_{p \in P \,:\, p \le b \le p + 31} v_{kp}
```

**3. A move starts where the officer just was.** You can only walk from $j$ if
you were on $j$ in the block before.

```math
q_{jlkb} \le n_{jk,b-1} \qquad j \ne l
```

**4. You can only stay where you already are.** Without this, an officer could
jump to a new segment by calling it "staying" and skip the walk. The exception is
the first block of a shift, when they may start anywhere.

```math
q_{llkb} \le n_{lk,b-1} + v_{kb}
```

Here $v_{kb}$ is 0 unless $b$ is a shift start, and $n_{lk0} = 0$.

**5. Only one officer gets credit for a segment in a block.** Otherwise three
officers on one segment would earn the same expected cars three times.

```math
\sum_{k} n_{lkb} \le 1
```

**6. Every decision is yes or no** (0 or 1).

Walking time and the 2-minute ticket limit need no rules of their own: they are
already inside $g_{jlb}$. Officers are not forced to move after a block.

### The catch

**Cars already parked are not counted.** The forecast counts cars that *arrive*
in a block, so a car already waiting when an officer walks up earns nothing in
the plan. One fix is to add the expected waiting cars when an officer first
arrives on a segment, and not again while they stay. We have not decided.

---

## How we judge the plans

- **Score with real cars.** After the plan is made, we count the fines it would
  have earned against the cars that were actually there.
- **Compare with hindsight.** We also solve each model using what really
  happened. That is the best any plan could have done: for option 1, this is
  option 0; for option 2, replace the forecast with the actual
  illegal cars in each block.

## What is done and what is not

| Item | Status |
|---|---|
| Logistic regression | built in the notebook |
| Day 1 / day 2 data and Poisson forecast | built in the notebook |
| README optimization model (options 0 and 1) | written out, not coded |
| Block-based optimization model (option 2) | proposed here, not coded |

Before running option 1: the notebook's current $p_i$ values come from a model
fitted on all cars, including the ones it predicts. For a fair test, each day's
probabilities should come from a model fitted on the other day.

## Limitations

- Each segment has only two survey days, so each model learns from one day and is
  tested on the other.
- Combining calendar dates treats segments surveyed on different dates as if
  they were observed on the same day.
- "Illegally parked" is a proxy (`activity_type == 'Private'`), not a confirmed
  violation.
