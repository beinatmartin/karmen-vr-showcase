# State-based puzzle design

## Problem
A physical puzzle should recognize a valid configuration regardless of the sequence of player interactions.

## Design approach
Four rotating discs have target orientations. The proposed validation checks all four states before unlocking a reward. It does not rely on counting turns or requiring a fixed interaction sequence.

## Engineering considerations
Orientation comparisons must account for angle wrapping and suitable tolerance. Reward activation should occur only when the intended condition is satisfied. These are design considerations, not independently verified implementation details.

## Status
Prototype progress has been reported by the developer. Script review and headset validation remain pending.

[Back to showcase](../README.md)
