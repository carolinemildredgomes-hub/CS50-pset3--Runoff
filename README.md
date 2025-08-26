# CS50 Problem Set: Runoff

![CS50](https://img.shields.io/badge/CS50-Harvard-red)
![Election](https://img.shields.io/badge/assignment-runoff-blue)

## Overview
This project simulates a **ranked-choice instant runoff election**.  
Voters rank candidates in order of preference. If no candidate has a majority, the candidate(s) with the fewest votes are eliminated and preferences are recalculated.

## How to Run
Compile:
```bash
gcc -o runoff runoff.c -lcs50


Run with candidates:
./runoff Alice Bob Charlie

Follow prompts to enter number of voters and their ranked preferences. Program prints winner(s).

Features

Supports up to 9 candidates and 100 voters.

Handles invalid votes.

Automatically eliminates last-place candidates and recalculates votes.
Correctly identifies ties and multiple rounds.

Author: Caroline Mildred Gomes
Course: CS50 Harvard University (edX)


Correctly identifies ties and multiple rounds.
