# Week 2: Markov Decision Processes

Last week, pulling one arm had no effect on the next pull. In most real problems, what you do now changes what you can do next. If you turn the wrong face of the cube, you are in a new position and have to continue from there.

A Markov Decision Process (MDP) is how we write such a problem down. By the end of this week, your cube from Week 0 will be an environment that an agent can play in.

## Key Ideas

An MDP has these parts:

- States: every situation the agent can be in.
- Actions: what it can do there.
- Transitions: where an action takes it. This can be random.
- Rewards: the number it gets after each action.
- Discount γ (gamma): how much future rewards count, from 0 (not at all) to 1 (as much as the next one).

Markov property: the current state tells you everything you need to predict what happens next. How you got there doesn't matter.

Return: the total reward from now on. This is what the agent tries to make as big as possible, not just the next reward.

```
G = r1 + γ · r2 + γ² · r3 + ...
```

Policy: the agent's rule for choosing an action in each state.

Value: v(s) is the average return if you start in state s and follow your policy.

Bellman equation: the value of a state is the reward you get now, plus the discounted value of where you land, averaged over everything that can happen.

```
v(s) = average of [ r + γ · v(next state) ]
```

For the best possible policy, you take the best action instead of averaging over the actions:

```
v*(s) = max over actions a of ( average of [ r + γ · v*(next state) ] )
```

This week you check that these equations hold. Next week you use them to solve problems.

## Reading

Read Chapter 3 (Finite Markov Decision Processes) of Sutton & Barto. The book is in the Resources folder: [`Sutton & Barto - Reinforcement Learning.pdf`](../Resources/Sutton%20%26%20Barto%20-%20Reinforcement%20Learning.pdf)

| Section | Topic | Priority |
|---|---|---|
| 3.1 – 3.3 | Agent and environment, rewards, returns | Must read |
| 3.5 – 3.6 | Policies, value functions, the Bellman equations | Must read |
| 3.4, 3.7, 3.8 | Notation, approximation, summary | Optional |

> Read Example 3.5 (the gridworld) slowly. It is the first thing you will code.

Try Exercises 3.7, 3.8 and 3.14 on paper. They are short, and the notebooks use the same ideas.

### If you want a second explanation

- Video: [David Silver's RL course, Lecture 2: Markov Decision Processes](https://www.youtube.com/watch?v=lfHX2hHRMVQ)
- Book (optional): *Grokking Deep Reinforcement Learning* by Miguel Morales, Chapter 2. It covers MDPs with more pictures and less maths, and also uses FrozenLake.
- Docs: [FrozenLake in Gymnasium](https://gymnasium.farama.org/environments/toy_text/frozen_lake/)

## Task: MDPs on Small Examples

Open [`mdps.ipynb`](mdps.ipynb).

- Part A: gridworld
  - Exercise 1: write the rules of the gridworld
  - Exercise 2: compute returns
  - Exercise 3: check the Bellman equation on all 25 cells
- Part B: FrozenLake
  - Exercise 4: write out the full MDP of FrozenLake, compared with the one inside Gymnasium
  - Exercise 5: write the loop that lets an agent play, and test three agents

## Task: The Speedcuber Cube

Open [`speedcuber_cube.ipynb`](speedcuber_cube.ipynb). You need your finished `cube_and_timing.ipynb` from Week 0, so finish that first.

- Part A: describe the cube as an MDP
- Part B: build it
  - Exercise 1: the `SpeedcuberCube` environment, where each move costs your own move time and the times stay hidden from the agent
  - Exercise 2: see how far a random agent gets
  - Exercise 3: compare the shortest solution with a faster one
- Bonus: regrips

To run the tasks:
- Run the setup cells first. You don't need to read or change them.
- After each exercise, run the check cell below it. If all the checks pass, move on.
- The "Think about it" questions have no check. Write your answers in the notebook.

Keep `speedcuber_cube.ipynb`. You will use this environment again in Weeks 3 and 4.
