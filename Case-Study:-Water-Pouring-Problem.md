The task is to find a purely functional solution to the Water Pouring Problem. The problem is found in the course by Peter Norvig, called Designs of Computer Programs and Udacity where Peter develops a very nice solution in Python: https://www.youtube.com/watch?v=q6M_pco_5Vo

## Problem 

We have a faucet, a sink, and no. of unmarked glasses of different sizes. We want to get the given amount of water in a glass.

## Solution

### States and Moves

We have `n` no. of glasses. 
* Glass: glass number (from 0 to n-1): `Int`
* State: amount of water in a glass: `Vector[Int]` of size `n`. (one entry per glass) 
* Moves: 
    * `Empty(glass)`
    * `Fill(glass)`
    * `Pour(from, to)`

**Example:**<br/>
Lets say we have 2 glasses: glass 0 and glass 1 with capacity 4 and 9. If we fill glass 0, we go from state `(0/0)` to state `(4/0)`. Now we pour from 0 to 1 which gives us state `(0/4)`.

The idea is to start at `(0/0)`, then generate all possible states of length 1 (using 1 move), then generate all possible states of length 2.. and so on until we reach our target or we are out of solutions.

