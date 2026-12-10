---
title: Puzzles
permalink: /puzzles/
description: Mathematical puzzles collected by Shikhar Shah.
math: true
---

*Difficulty ratings are subjective; all puzzles are impossible until you solve them.*

{% include puzzle.html number=1 difficulty=2 %}

Alice and Bob perform the following mathemagical trick. Alice draws 5 cards from a randomly shuffled standard deck of 52 playing cards. She looks at them, chooses 1 to place face-down, and places the other 4 face-up in any order she wants. Bob then looks at the 4 face-up cards and determines what the face-down card is. Alice and Bob repeat this trick to you many times (luck is not involved). How is this trick performed?

{% include puzzle.html number=2 difficulty=3 %}

Alice and Bob play the following game using dice. Start with an $$n_1$$-sided die; Alice rolls the $$n_1$$-sided die and rolls a value of $$n_2$$. Bob then rolls an $$n_2$$-sided die and rolls a value of $$n_3$$. Alice then rolls an $$n_3$$-sided die and rolls a value of $$n_4$$. Alice and Bob continue this procedure, alternating until someone rolls a $$1$$; the player who rolled a $$1$$ is the loser. For which values of $$n_1$$ is Alice more likely to win this game than Bob?

As an example, with $$n_1 = 20$$, the sequence of dice rolls may go

$$18 \to 7 \to 7 \to 4 \to 1$$

in which case, Alice rolled a 1 on the 4-sided die and loses.

{% include puzzle.html number=3 difficulty=4 %}

Let $$X_i \sim U(0, i)$$ for $$i = 1, 2, \ldots, k$$, where $$U(a, b)$$ is the continuous uniform distribution on the interval $$(a, b)$$. Find the probability $$P_k = \operatorname{Pr}(X_1 < X_2 < \ldots < X_k)$$ for all $$k$$.

To check your solution, your answer should satisfy $$P_5 = \frac{9}{100}$$.

{% include puzzle.html number=4 difficulty=2 %}

*See [Puzzle 2](#puzzle-2)*

Alice rolls an $$n_1$$-sided die and rolls a value of $$n_2$$. She then rolls an $$n_2$$-sided die and rolls a value of $$n_3$$. This continues until she rolls a 1, at which point the game is over and her score is equal to the number of dice she rolled (including the die which rolled a 1). Find $$E_k$$, the expected value of her score for $$n_1 = k$$.

As an example, with $$k = n_1 = 20$$, the sequence of dice rolls may go

$$18 \to 7 \to 7 \to 4 \to 1$$

in which case Alice scores $$\boxed{5}$$.

{% include puzzle.html number=5 difficulty=3 %}

$$k$$ cars (point masses with no volume) are on a one-lane circular track. They have random starting positions and equal nonzero angular speed, but are facing random directions (moving clockwise or counterclockwise). Each car begins driving and when two cars collide, they both instantaneously turn around (with no loss of speed) and continue driving. As a function of $$k$$, is there ever a point in time $$t > 0$$ where every car simultaneously returns to its own starting position?

{% include puzzle.html number=6 difficulty=3 %}

Let $$A \in \mathbb{R}^{n \times n}$$ where

$$A_{ij} = \frac{1}{\operatorname{min}(i, j)}$$

for $$1 \leq i, j \leq n$$. Compute $$\operatorname{det}(A)$$ as a function of $$n$$.

{% include puzzle.html number=7 difficulty=2 %}

*See [Puzzle 5](#puzzle-5)*

Find the *first* (i.e., minimum) time $$t_{\text{min}}(k) > 0$$ where every car simultaneously returns to its own starting position. Assume, for simplicity, that each car has an angular speed of $$2\pi$$ so it travels one circumference per unit time. You may introduce any auxiliary parameters in your formula but do not make any additional assumptions about the problem setup.

{% include puzzle.html number=8 difficulty=2 %}

The expression for the $$n$$th derivative of $$\log x$$ (natural logarithm) is well known as

$$f^{(n)}(x) = \frac{(-1)^{n-1}\cdot(n-1)!}{x^n}$$

Find an expression for $$f^{(-n)}(x)$$, the $$n$$th repeated (definite) integral of $$\log x$$.

$$f^{(-1)}(x) = \int_{0}^{x} \log t \ \mathrm{d} t, \quad f^{(-2)}(x) = \int_0^{x} \int_{0}^{y} \log t \ \mathrm{d} t \ \mathrm{d} y, \quad \ldots$$

{% include puzzle.html number=9 difficulty=4 %}

Alice is stuck in the Underworld and must win a game against Hades to escape. A sequence of $$k$$ coins is set up in the town square with the following initial configuration ($$H$$ indicates heads and $$T$$ indicates tails):

$$T\underbrace{HH\cdots HH}_{k-2 \ \text{coins}}T$$

Each day at noon, Alice and Hades look at the left-most coin. If it is tails, Alice moves the coin to the right end of the coin trail, choosing its orientation (which face is up). If it is heads, Hades moves the coin to the right end of the coin trail, choosing its orientation. Alice wins if and only if, some day at noon, all $$k$$ coins show heads. For what $$k$$ does Alice have a winning strategy and what is it?

{% include puzzle.html number=10 difficulty=2 %}

$$m$$ friends are seated at a circular table. Each is wearing a hat of potentially $$m$$ different colors (multiple people may have the same colored hat, and some colors may go unused, but the friends know what the possible $$m$$ colors are). Each person can see every hat (and its color) *except their own*. Simultaneously, each person must announce the color they believe their own hat to be. If *at least* one person is correct, the friends are given a free banquet; otherwise, they receive no food. They may strategize before the hats are placed, but once the hats are placed they may only speak simultaneously to guess their own hat color. Find a strategy by which this group of friends is guaranteed to win. (Hint: the case $$m = 2$$ is a well-known puzzle for non-mathematicians.)

{% include puzzle.html number=11 difficulty=3 %}

Can there be a continuous function $$f : \mathbb{R} \to \mathbb{R}$$ such that $$f$$ of any rational number is irrational, and $$f$$ of any irrational number is rational?

{% include puzzle.html number=12 difficulty=4 %}

$$n$$ points are chosen uniformly at random along the circumference of a circle. Find the probability $$P_n$$ that the convex hull of these $$n$$ points contains the center of the circle.

{% include puzzle.html number=13 difficulty=1 %}

The numbers $$1, 2, \ldots, 100$$ are written on a chalkboard. Each round, Alice chooses two numbers $$p$$ and $$q$$ on the chalkboard, erases them, and writes their product plus their sum (i.e., $$pq + p + q$$) on the chalkboard (leaving one fewer number). This continues until there is only a single number left on the chalkboard. What is the highest final number Alice can achieve?

{% include puzzle.html number=14 difficulty=1 %}

How many trailing zeros does $$200!$$ have? In other words, if $$200! = p \cdot 10^q$$ where $$10 \nmid p$$, what is $$q$$? (Can you find a general formula for how many trailing zeros $$n!$$ has?)

{% include puzzle.html number=15 difficulty=5 %}

*See [Puzzle 12](#puzzle-12)*

$$n$$ points are chosen uniformly at random on the surface of an $$m$$-dimensional ball. Find the probability $$P_{m,n}$$ that the convex hull of these $$n$$ points contains the center of the ball. (Puzzle 12 is simply the case $$m = 2$$.)
