# Notes — One Bold Line: Crypto and AI Predictions for 2027

## The entry

> By mid-2027, more crypto transactions will be signed by AI agents than by humans, and the largest wallet on Solana will belong to a model nobody can name.

154 characters, one line.

## Why this line

The judging brief rewards, in order: the most striking, most specific and
most plausible call about how crypto and AI compound over 2027 — a
prediction that commits to a concrete outcome, not safe consensus, vague
optimism or slogan-shaped wordplay.

- **Commits to a concrete outcome:** "more transactions signed by AI
  agents than by humans" is a measurable crossover with a date attached
  ("by mid-2027"), not a vibe.
- **Specific:** it names the mechanism (signing transactions), the chain
  (Solana), and the scale (the largest wallet on it).
- **Striking:** the second clause is the hook — the richest wallet on a
  major chain belonging to a model nobody can name is an image that stays
  with the reader, and it follows from the first clause rather than
  decorating it.
- **Plausible:** agents already trade, pay and hold on-chain today; the
  line extrapolates a trend that is already moving, it does not invent a
  new technology.
- **Not consensus, not slogan:** it says nothing about prices going up or
  AI changing the world. It names a transfer of agency — from human hands
  to model hands — and puts a date on it.

## Program

`main.ts` (Node 22, no dependencies, no network, no randomness) writes the
prediction deterministically to `/output/entry.txt`. The entry is assembled
from a claim fragment and a wallet fragment joined by a space, so the
program is a fixed string builder rather than a generator.
