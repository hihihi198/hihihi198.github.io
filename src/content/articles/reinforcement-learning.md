---
title: "Reinforcement Learning Basics"
date: 2026-07-22
summary: "From MDPs and Bellman equations to REINFORCE and actor-critic: the groundwork for RL on LLMs."
tags: [reinforcement-learning, machine-learning]
draft: false
---

## Markov Decision Process (MDP)

The process models an agent following $s_0, a_0, s_1, a_1,\cdots$:
$$
\mathcal M=(\mathcal S, \mathcal A, P, R,\gamma)
$$
Where

- $\mathcal S$: set of states
- $\mathcal A$: set of actions
- $P(s'|s,a)$: transition probability. (Markov property: the past is irrelevant for predicting the next state)
- $R(s,a,s')$: reward
- $\gamma\in[0,1)$: discount factor (strictly below 1 for infinite horizons, which the contraction argument below relies on)

The objective of the agent is to maximize the return
$$
G_t=\sum_{k=0}^{\infty}\gamma^kr_{t+k+1}
$$

### Policy

A rule for deciding what to do is a policy: probability of choosing $a$ under state $s$:
$$
\pi(a|s)
$$
The goal of RL: to find the best policy
$$
\pi^*=\arg\max_{\pi}\mathbb E_{\pi}(G_t)
$$

### Value Functions

Turning "expected return" into computable quantities.

Define the **state-value** function and **action-value** function:
$$
V^{\pi}(s)=\mathbb E_{\pi}[G_t\mid S_t=s]\qquad Q^{\pi}(s, a)=\mathbb E_{\pi}[G_t\mid S_t=s, A_t=a]
$$
Their relationship:
$$
\begin{aligned}
V^{\pi}(s)&=\sum_a\pi(a|s)Q^{\pi}(s,a)\\
Q^{\pi}(s,a)&=\sum_{s'}P(s'|s,a)[R(s,a,s')+\gamma V^{\pi}(s')]
\end{aligned}
$$
So
$$
V^{\pi}(s)=\sum_a\pi(a|s)\sum_{s'}P(s'|s,a)[R(s,a,s')+\gamma V^{\pi}(s')]
$$
This is the **Bellman expectation equation**.

### Bellman Optimality

Replacing "average over $\pi$" with "max over actions" gives the Bellman optimality equation:
$$
V^*(s)=\max_{a}\sum_{s'}P(s'|s,a)[R(s,a,s')+\gamma V^*(s')]
$$

$$
Q^*(s,a)=\sum_{s'}P(s'|s,a)[R(s,a,s')+\gamma\max_{a'}Q^*(s',a')]
$$

As long as we solve $Q^*$, we will get the optimal policy: $\pi^*=\arg\max_{a}Q^*(s, a)$.

Bellman optimality operator $T^*$:
$$
(T^*V)(s)=\max_a\sum_{s'}P(s'|s,a)[R(s, a, s')+\gamma V(s')]
$$
Obviously, if $V$ is not optimal, $T^*V$ is not necessarily optimal because it still evaluates the value of $s'$ with $V$. **However, its fixed point is the true optimal value function:**
$$
V^*=T^*V^*
$$
The crucial theorem is that for a discounted finite MDP, $T^*$ is a contraction:
$$
\big|(T^* V)(s) - (T^* U)(s)\big| \le \gamma \max_{s'} |V(s') - U(s')| = \gamma \|V - U\|_\infty
$$
Since $\gamma < 1$, it has exactly one fixed point, and repeated application of $T^*$ converges to it geometrically. That's why value iteration (VI) works.

### Classic Value-Based RL Methods (to be expanded)

- Monte Carlo
- Temporal Difference
  - SARSA
  - Q-learning, DQN

Many value-based methods require iterating through actions, which is awkward for LLM. More importantly, what really matters is not just the next token but the entire future sequence. That's why policy-based methods are more favorable for LLM training. Basically, we sample $a_t\sim\pi_{\theta}(\cdot|s_t)$ then increase or decrease the probability of this action based on the outcome.

## Policy gradient

To maximize the return
$$
J(\theta)=\mathbb E_{\tau\sim\pi_{\theta}}[G(\tau)]=\sum_{\tau}P_{\theta}(\tau)G(\tau)
$$
We need to calculate its gradient $\nabla_{\theta}J(\theta)$ and do gradient ascent.

### REINFORCE

**The log-derivative trick**
$$
\nabla_{\theta}p_{\theta}(x)=p_{\theta}(x)\nabla_{\theta}\log p_{\theta}(x)
$$
The latter is easier to compute.

For an MDP, we have
$$
P_{\theta}(\tau)=p(s_0)\prod_{t}\pi_{\theta}(a_t|s_t)P(s_{t+1}|s_t,a_t)
$$
take log:
$$
\log P_{\theta}(\tau)=\log p(s_0)+\sum_t\log\pi_{\theta}(a_t|s_t)+\sum_t\log P(s_{t+1}|s_t, a_t)
$$
Only the policy depends on $\theta$. Therefore
$$
\nabla_{\theta}\log P_{\theta}(\tau)=\sum_{t}\nabla_{\theta}\log\pi_{\theta}(a_t|s_t)
$$
Hence
$$
\begin{aligned}
\nabla_{\theta}J(\theta)&=\sum_{\tau}\nabla_{\theta}P_{\theta}(\tau)G(\tau)\\
&=\sum_{\tau}P_{\theta}(\tau)G(\tau)\nabla_{\theta}\log P_{\theta}(\tau)\\
&=\mathbb E_{\tau\sim\pi_{\theta}}[G(\tau)\nabla_{\theta}\log P_{\theta}(\tau)]\\
&=\mathbb E_{\tau\sim\pi_{\theta}}[G(\tau)\sum_{t}\nabla_{\theta}\log\pi_{\theta}(a_t|s_t)]\\
&=\mathbb E_{\tau\sim\pi_{\theta}}[\sum_{t}G_t\nabla_{\theta}\log\pi_{\theta}(a_t|s_t)]\\
&\approx\frac 1N\sum_{i=1}^N\sum_tG_t^{(i)}\nabla_{\theta}\log\pi_{\theta}(a_t^{(i)}|s_t^{(i)})
\end{aligned}
$$
Intuitively, a positive $G$ rewards $\nabla_{\theta}\log P_{\theta}(\tau)$ in the gradient ascent, making this trajectory more likely to happen.

The step from $G(\tau)$ to $G_t$ (the reward-to-go) holds because $a_t$ cannot affect rewards that came before it. Those past-reward terms are not zero sample by sample, but they vanish **in expectation**, since $\mathbb E_{a_t\sim\pi_\theta}[\nabla_{\theta}\log\pi_{\theta}(a_t|s_t)]=0$. Dropping them keeps the estimator unbiased and lowers its variance.

For the same reason we can subtract a baseline and use $A_t=G_t-b(s_t)$ instead of $G_t$. Any $b(s_t)$ that does not depend on $a_t$ keeps the gradient unbiased; a good one (close to $V^{\pi}(s_t)$) just reduces variance.

> It works but has high variance — it uses full episode returns as the learning signal, which is noisy and requires waiting until an episode ends.

### Actor-Critic

> Actor-Critic lets you update after every step (or few steps), reduces variance by using the critic's value estimate instead of raw returns, and still supports continuous action spaces.

Skipping the derivation, the **policy gradient theorem** gives
$$
\nabla_{\theta}J(\theta)=\mathbb E_{s,a\sim\pi_{\theta}}[Q^{\pi}(s,a)\nabla_{\theta}\log\pi_{\theta}(a|s)]
$$
(For the derivation, see Sutton & Barto, *Reinforcement Learning: An Introduction*, ch. 13.)

$Q^{\pi}(s,a)$ can be positive for every action, so on its own it pushes up all of them, just by different amounts. What matters is whether an action is better than the policy's average at that state. Using $V^{\pi}(s)$ as the baseline gives the advantage:
$$
A^{\pi}(s,a)=Q^{\pi}(s,a)-V^{\pi}(s)
$$
and policy gradient becomes
$$
\mathbb E[A^{\pi}(s,a)\nabla_{\theta}\log\pi_{\theta}(a|s)]
$$
We use a critic to predict $V_{\phi}(s)\approx V^{\pi}(s)$, then we can estimate the advantage with the **TD error** $\hat A_t=r_{t+1}+\gamma V_{\phi}(s_{t+1})-V_{\phi}(s_t)$.

Good, now we can update actor with the estimated value.

---

*Work in progress — next: training the critic, PPO, and GRPO.*
