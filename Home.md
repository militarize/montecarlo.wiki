**Wiki is under construction.**

# montecarlo
Can you break the bank at Monte Carlo?

## Personal Notes
Developing this to learn:
* software development (whatever that is);
* probability theory;
* statistics;
* gambling theory;

and ideas surrounding _**randomness**_, uncertainty, and risk.

I know nothing more than I know. And even less of the things I know not.

## Goals
The aim of this project is to utilize "games of chance" to illustrate and illuminate probability theory (especially in regards to odds and expectation), following the footsteps of original probability theorists who used "games of chance" to develop and advance the field. Probability is a field of math that is unusual in that it has many applications in the "real world". Yet, so many of us (the creator of this project included!) have extremely misguided intuitions when it comes to probabilities. The primary goal for this project is as a learning tool, but (eventually, the hope is) to have a library to facilitate this learning.

**Examples**

The [birthday problem](https://en.wikipedia.org/wiki/Birthday_problem) is a famous example of a probabilistic result that is unintuitive. The problem can be phrased a number of ways but, in short, involves the probability that among *n* people, two of them will have the same birthday. It surprises many to know that with only 23 people, the probability of two of them sharing a birthday exceeds 50%.

The [Monty Hall problem](https://en.wikipedia.org/wiki/Monty_Hall_problem) might be the most infamous example of a probability experiment whose conclusions are not only unintuitive, but (at least to many people) are "wrong". Even Paul Erdős refused to believe it. Apparently, as is fitting for this project, he apparently became convinced only after being shown a computer simulation.

There are other questions, of course, that we could just as easily ask:
* Given a coin, how many flips before we can determine its fairness?
* Related: do "monkeys throwing darts" have the same stock market precision as hedge fund managers?
* What do those "tiny" fees and commissions really add up to?
* Is it ever "logical" to buy a lottery ticket (and other numbers games)?

## Project Purpose and Scope
In the Preface to *Fooled by Randomness*, Nassim Nicholas Taleb states:

> There are many intellectual approaches to probability and risk — "probability" means slightly different things to people in different disciplines. In this book it is tenaciously qualitative and literary as opposed to quantitative and "scientific" (which explains the warnings against economists and finance professors as they tend to firmly believe that they know something, and something useful at that). It is presented as flowing from Hume's Problem of Induction (or Aristotle's inference to the general) as opposed to the paradigm of the gambling literature.

This project is of "the paradigm of the gambling literature". At the very least, we use "games of chance" as experimental forays. Probability theory was arguably born out of gamblers' whims as related to these "games of chance". Other approaches to probability (such as that of and from logic) are perhaps "easier" to understand. But this project's main purpose is to help understand basic probability, and allow the unintuitive become more intuitive.

## Notes on Games of Chance
For our purposes, games of chance are limited to those in which expectation (or expected value or EV), in terms of some "monetary value", is both the object and subject of the game. That is, uncertainty and expectation are both crucial to playing the game. This necessarily includes "games" such as the stock market, sports betting, crypto, etc., but does not include chess. In chess, there is no "wagering" involved. Perhaps there is amongst bettors on the outcome of a match, but at no point do players wager on outcomes (that is, moves). In games of chance, uncertainty also arises because of information asymmetry. We are not only uncertain of players' motives, but what the draw will bring us. In chess, our model of the game is imperfect because, though we have the information, no human being can be expected to know all of it (at least, not yet). In our games of chance, uncertainty arises from probabilities.