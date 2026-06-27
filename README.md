# Runoff — Ranked-Choice Election in C

**Simulate a ranked-choice runoff election: voters rank all candidates in order of preference, and elimination rounds run until one candidate holds a majority.**

## The Problem

Plurality voting can elect a candidate that most voters actively dislike if the opposition is split among many candidates. Ranked-choice voting avoids this: you record your full preference order, and if your first choice is eliminated, your vote transfers to your next choice.

## What It Does

Collects ranked ballots from N voters across up to 9 candidates. In each round, counts first-choice votes among remaining candidates. If any candidate has >50%, they win. Otherwise, the candidate(s) with the fewest votes are eliminated and the next round begins with ballots re-tabulated.

## Tech Stack

`C` · `cs50.h` · 2D preferences array `[voter][rank]` · Candidate struct with elimination flag

## The Hard Part

The `tabulate` function: for each voter, scan their ranked preferences in order and count the first non-eliminated candidate as their current vote. This requires iterating `preferences[voter][0]`, `[1]`, `[2]`... until an un-eliminated candidate is found.

Tie detection in `is_tie`: if every remaining candidate has exactly the minimum vote count, it's a tie — print all remaining candidates and end, rather than looping forever.

## How to Run

```bash
make runoff
./runoff Alice Bob Charlie
```

---
*CS50x — Week 3: Algorithms*
