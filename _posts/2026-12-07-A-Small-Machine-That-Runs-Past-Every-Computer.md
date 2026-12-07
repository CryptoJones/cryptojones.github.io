---
layout: post
title: "A Small Machine That Runs Past Every Computer"
description: "Scott Aaronson's Busy Beaver survey asks how long a tiny program can run before stopping. No program can compute every value, and some may lie past proof in ZF."
keywords: "Busy Beaver, Scott Aaronson, Turing machine, halting problem, computability, BB(5)"
audio: /audio/posts/A-Small-Machine-That-Runs-Past-Every-Computer.mp3
---

Doctor Scott Aaronson's survey [The Busy Beaver Frontier](https://www.scottaaronson.com/papers/bb.pdf) starts with a simple question. How long can a tiny program run before it stops? How big can that time get? Aaronson taught his young daughter about computability by way of the older game of naming the biggest numbers one can. Follow either question far enough and you hit a wall. Past the wall, no program can keep up.

> A **Turing machine** is the simplest model of a computer. It has a tape that stretches both ways and a head that reads one square at a time. In this game the tape uses only two symbols, 0 and 1. A blank tape is all zeros. At each step the machine writes a symbol, moves left or right, and switches state. That is the whole machine.

> A program **halts** if it stops. It **runs forever** if it never stops. The **halting problem** asks for a general method that can look at any program and say which of those two things will happen. There is no such method.

Tibor Rado defined the Busy Beaver function in 1962. Aaronson wrote his survey 58 years later. He does not just list known values. He asks what the function tells us about programs in general, and he leaves a trail of open problems for other people to pick up.

## The game

Fix a small count of states, say n. Now line up every Turing machine with n states and two symbols. There are only finitely many of them. Run each one on a blank tape. Throw away the machines that run forever. Among the rest, take the longest running time. That longest time is BB(n).

```mermaid
flowchart TD
  all["All n-state machines"] --> run["Run each one on a blank tape"]
  run --> decision{"Does it halt?"}
  decision -->|runs forever| drop["Throw it away"]
  decision -->|halts in k steps| times["Record its running time"]
  times --> longest["Longest halting time is BB(n)"]
```

*Every n-state machine goes in at the top. The ones that never halt drop out. BB(n) is the longest time among the ones that do halt.*

A 2-state machine can run for 6 steps and then halt. So BB(2) is at least 6. It turns out no 2-state machine that halts runs longer. So BB(2) equals 6 exactly. That pattern is the whole game. Find the longest halting run for each n, and prove that nothing longer halts.

## Why no program can keep up

Here is the first hard fact in the survey. Suppose a program could always name a number that sits above BB(n). Then you could solve the halting problem. To test a machine, you would run it for that many steps. If it had not halted by then, it never would. So no program can compute such a bound.

The second hard fact goes further. Take any function a computer can compute. BB(n) eventually passes it and stays ahead. Aaronson gives a way to see this without heavy machinery. A machine can write down a given number, compute the rival function's value for that number, and then waste time in a loop. Add a few states for the overhead. The Busy Beaver for the larger state count must beat that waste loop.

So BB is not just fast. It outruns every computable function, and it does so for good. Each BB value is a clean, finite number. A finite set of integers always has a largest member. The values exist. The problem is that no program can compute them all.

## What we knew, and what changed

Aaronson's table is dated July 2020. It lists exact values for n up to 4, and lower bounds after that.

| States | July 2020 paper | December 2026 |
|---|---|---|
| 1 | 1 | Exact |
| 2 | 6 | Exact |
| 3 | 21 | Exact |
| 4 | 107 | Exact |
| 5 | At least 47,176,870 | Proven equal in 2024 |
| 6 | More than 7.4 x 10^36,534 | Exact unknown; bound far higher now |
| 7 | A tower-sized lower bound | Exact unknown |

The jump at n equals 5 is already shocking. A machine with five states runs for 47,176,870 steps before it stops. The jump at n equals 6 is worse. The 2020 lower bound was 7.4 times a 1 followed by 36,534 zeros. That is a number where zeros stop being a useful picture. It is still a power of ten, though. What came after 2020 is not.

First, the Busy Beaver Challenge team proved in July 2024 that BB(5) equals 47,176,870. The champion found in 1990 was proven correct. A formal paper on that proof appeared on arXiv in 2025.

Second, the lower bound for BB(6) leapt twice. In 2022, Pavel Kropitz showed that BB(6) growth already needed towers of powers. In June 2025, Aaronson reported that a researcher using the handle mxdys pushed the bound much higher, first about ten million powers tall, with a proof checked by the Coq program, and then higher still.

> **Tetration** is a tower of powers. 10 to the 10 to the 10, stacked ten times, is written 10^^10. Each step raises a number to a power. The stack grows much faster than a single long power.

Between 5 and 6, the function jumps off the edge of what anyone can picture. Aaronson put it plainly in 2025. The millions end at 5. Beyond that, the numbers leave observable reality behind.

## The champions are number theory in disguise

The record machines do not win by brute force alone. They tend to run a number loop that looks like the Collatz map.

> The **Collatz map** sends an even number to half of itself. It sends an odd number to three times itself plus one. Repeat it, and the Collatz conjecture says you always reach 1. Nobody has proved that yet.

The 5-state champion from Marxen and Buntrock applies a similar loop to a number kept on its tape. The loop runs through 0, then 6, then 16, then 34, and on through 12,284, before it stops. Each round of the loop costs a number of steps that grows roughly like the square of the current value. A short list of values carries the machine through tens of millions of steps.

In the paper, the 6-state champion due to Kropitz works the same way, with a loop that grows far faster. Most, though not all, strong contenders over thirty years have used Collatz-like loops. That raises a tempting thought. Progress on small Busy Beaver values may drag in progress on Collatz-like questions. It also raises a warning. A loop that looks tame can be as hard to settle as a famous open conjecture.

His survey adds a stranger twist. John Conway showed that a generalized Collatz problem is Turing-undecidable. In plain terms, no program can settle every case of it. So a number loop is not a toy. It can be a full computer in disguise.

## Small machines that carry big questions

One section of the survey stands out. A machine does not need many states to carry a famous open problem.

> An **axiom system** is a fixed set of starting rules for proof. ZF is the standard rule set for set theory without the axiom of choice. A statement is **provable** in ZF if a proof from those rules exists. A system is **inconsistent** if it can prove a contradiction.

Take Goldbach's conjecture. It says every even number from 4 onward is the sum of two primes. A machine can check even numbers one by one and halt only if it finds a counterexample. Aaronson's paper cites a 27-state machine that does exactly that. It halts if and only if Goldbach is false. Both counts in this section are the paper's figures. Later work reduced them.

Now suppose you knew BB(27). You could run that machine for BB(27) steps. If it had not halted, it never would. Goldbach would be true. Knowing the value settles the question in principle. Running that many steps is a separate matter. Nobody will run them.

The same trick works for other claims checked case by case, forever, until a counterexample shows up. It also works for proof systems themselves. The paper cites a 748-state machine by O'Rear that halts if and only if ZF is inconsistent. Assuming ZF is consistent, ZF cannot prove the value of BB(748). Later work lowered that state count. The point stands.

Aaronson then asks a question rather than giving an answer. Do we agree that BB(2) equals 6 and BB(3) equals 21 are facts independent of all axioms? If so, where would facts stop? At BB(20)? At BB(1,000)? He points out that a fact about a large BB value would also settle consistency questions and famous conjectures. That settlement is abstract. It rests on a finite step count that no one could ever run.

## The frontier he leaves open

The paper ends with open problems, not answers. Four of them show the shape of the whole survey.

First, when does BB(n) first exceed the Ackermann function? The Ackermann function is an older example of explosive growth, built by nested recursion. Green showed a lower bound of that shape in 1964. By 2016, a forum post had shown that BB(18) already exceeds Graham's number, a famously huge number built by repeating exponentiation in layers. Aaronson wrote that he knew only that the first crossing lay somewhere from 5 to 18. His 7-year-old daughter Lily asked him that question, which tells you how natural it feels.

Second, can we prove that BB(n+1) is more than twice BB(n) once n is large enough? The guess feels safe given the growth we have seen. The paper shows only that the doubling holds for infinitely many n. A proof for all large n is missing. Aaronson points to one plain obstacle in that section. To stretch a machine's run a lot, you quickly add many states. Turing machines have no built-in subroutines, meaning reusable chunks of program that other parts can call.

Third, where does provability stop? Aaronson conjectures that ZF does not prove the value of BB(20). The paper's concrete result was the 748-state machine above. The guess is a bet that the real cliff sits much lower, and that we have barely started looking for it.

Fourth, how much help does BB(n) give toward BB(n+1)? Gregory Chaitin asked whether a smaller Busy Beaver needed to evolve into a larger one. An **advice bit** is a small hint given along with a known value. For languages like Lisp, where a program can be treated as data, the needed hint is on the order of log n bits. In the paper's terms, that hint grows about as fast as the number of bits needed to write down n. For classic Turing machines, Aaronson's bound in the survey is weaker. The hint needs on the order of n bits. Whether that can be cut down is open.

There are smaller curiosities too. Do Busy Beavers halt on every finite input, not just the blank tape? The paper notes that the 2, 3, and 4-state winners do. The 5-state champion appears to as well, if a Collatz-like claim holds. Is BB(n) even or odd? The paper's census was BB(1), BB(3), and BB(4) odd, and BB(2) even. BB(5) has since been proven even, at 47,176,870. Is the set of n with odd BB(n) computable? The paper leaves that as a question from Andy Drucker.

## Why the game matters

Aaronson gives a defense of the whole enterprise. Yes, BB depends on one model of computer. Yes, the rules look arbitrary. His reply is that agreed rules are how hard problems get started. Chess rules are arbitrary too. The interest lies in what emerges once you follow the rules honestly.

The Busy Beaver game picks a goal no normal programmer would pick. It asks for the longest halting run, full stop. Then it watches what kinds of tiny machines win. Repeatedly, the winners turn out to be tangled number loops. They are not clean programs with parts. They look like spaghetti. That pattern is data about the space of all programs.

The survey closes on proof itself. Any fixed proof system can settle only finitely many BB values. Each new value, if it can be known at all, is a one-off challenge. It needs fresh insight. Sometimes it may need fresh axioms as well. That is a rare thing in mathematics. A function with a finite value at every input, and no systematic way to find them.

## Sources

- Scott Aaronson, [The Busy Beaver Frontier](https://www.scottaaronson.com/papers/bb.pdf) (survey, table dated July 2020)
- Busy Beaver Challenge, [We have proved BB(5) = 47,176,870](https://discuss.bbchallenge.org/t/july-2nd-2024-we-have-proved-bb-5-47-176-870/237), 2 July 2024
- Ben Brubaker, [Amateur Mathematicians Find Fifth Busy Beaver Turing Machine](https://www.quantamagazine.org/amateur-mathematicians-find-fifth-busy-beaver-turing-machine-20240702/), Quanta Magazine, 2 July 2024
- Blanchard et al., [Determination of the fifth Busy Beaver value](https://arxiv.org/abs/2509.12337), arXiv:2509.12337, 2025
- Scott Aaronson, [BusyBeaver(6) is really quite large](https://scottaaronson.blog/?p=8972), Shtetl-Optimized, 28 June 2025
- Tibor Rado, On Non-Computable Functions, Bell System Technical Journal, 1962

*I don't know shit about fuck. Where this post disagrees with Aaronson's paper, the paper wins. Trust him. Nobody paid me for this post. But if you're interested in paying me for my word vomit please hit me up!*
