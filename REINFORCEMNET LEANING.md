- IS NOT [[supervised leaning]]
- Is NOT [[unsupervised leaning]]

reinforcement learning is essentially this mathematical formalism for this trial and error kind of learning right. So how do you learn from this kind of minimal feedback you know, falling down hurts or somebody your mom or somebody stands there and claps, when you finally managed to get on the cycle you know that's kind of a positive reinforcement.

Where if you fall down you get hurt right, that's kind of a negative feedback how do you just use this kinds of minimal feedback and you learn to cycle, so this is essentially the crux of what reinforcement learning is about trial and error right.


1. *Learning from rewards and punishments in the absence of detailed supervision*
2. *Crucial component to this is trial and error learning
3. *Delayed rewards*
4. *Learning a policy*

# Application:[[Online learning]]![[RL_PNG.png]]


# Framework:
* *Close interaction with an environment*
* *Stochastic environment*
* *Sense the state of the environment and figure out what action to take in response to the state*
* *When  apply the action back to the environment this  change the state right away.*
* *My reward is a scalar signal *
* *To learn a mapping from the input to the output*
*  NO **TARGET,ERROR,SUEPRVISION
* *Take an action and get the rewards-->goat to pick action to get highest rewards    (don't know probability distribution of rewards)*
* 

# Method:
1. [[Temporal differencing ]] Learning(TD),Greedy
2. Explore-Exploits dilemma [[bandits]]
3. [[Dynamic programming]](DP)---> just take one step(forward) instead of whole dynamics similar to TD method
4. Go till end and then update probabilities backward
5. Policy search


# This is the modelling for [[bandits]]: #immediate_rl 


# Full RL

- Multiple [[bandits]] problems are called FULL RL problem
- Multiple Start state and Stop state
- Reward are outside the agent control( so on environment control)
- Really tough to model agent and environment
- An action causes the state to change and we receive a reward
- Rewards are positive,negative,0-->*Magnitude matters*
- Bounded rewards
- Maximizing rewards in long run

## Returns:($G$)
-  For games where **we get only the rewards at the end of the game** such as tic tack toe
- Tic-tac-toe we got 5 moves at max for a player
- Discounting the values in the later stages rewards  $(\gamma)$
- We may end the TTT in 3,4,5 steps (so we don't know when we end)
- So if we discount it wit $\gamma$ its btter to complete the TTT game in 3 steps as it maximixes the return at whole
$G_t \triangleq R_{t+1}+R_{t+2}+\cdots+R^t$
$G_t \triangleq R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}\cdots+$

**if** (*$\gamma$ high*) **then** farsighted
**else** near sighted

# MDP: #markov :

![[Pasted image 20230417002757.jpg]]


- **Value function** : Find Expectation over all the available possible sequence of action      ($G_t$)by summing all the expectation of reward in every state. $\sum R_{*}=E[\mathbf{R}_{i+1}\mid\ S_{i}]$


$v_{\pi}(s)~\doteq~\mathbb{E}_{\pi}[G_{t}~|~S_{t}=s]~=~\mathbb{E}_{\pi}\Biggl[\sum_{k=0}^{\infty}\gamma^{k}R_{t+k+1}\left|~S_{t}=s\right|,{\mathrm{~for~all~}}s\in{\mathfrak{S}},$

- Q state adds in the value of defining actions too
- Q function is same as Value function but also considers the expectation available at each state for each actions too.
- MDP just says only the current probabilities enough to find future rewards
$$
\begin{aligned}
& v^\pi(s)=E_\pi\left\{G_t \mid s_t=s\right\} \\
& q^\pi(s, a)=E_\pi\left\{G_t \mid s_t=s, A_t =a\right\} \\
& \operatorname{Pr}\left(S_{t+1}, R_{t+1} \mid S_{t,}, A_t, S_{t-1}, A_{t-1}, \ldots S_0\right) =\operatorname{Pr}\left(s_{t+1,}, R_{t+1} \mid s_{t,}, A_t\right) \\
& \operatorname{Pr}\left(s_{t+1}=s^{\prime}, R_{t=1}= r \mid s_t=s, A_t=a\right)=Pr\left(s^{\prime}, r \mid s, a\right) \\
&
\end{aligned}
$$
1. Probability comes into picture because o stochasticity 
2. **Episodic and Continuous Tasks** -->END state available and not

We define MRP as S , A , $P(s^{'}|a,s)$ , $E[R|s^{'},a,s)]$, $\gamma$ where :
-   S is a set of states,
-   A , all actions available
-   P is the Transition Probability Matrix,
-   R is the Reward function, we saw earlier,
-   ɤ is the discount factor

# Policy($\pi$):
$\pi_t(a)$ 
1. *For every state given probability of action available to choose*
2. Also, $P(a_t=a)$ 
3. There are stationary policy which are fixed for all the states
4. Also there are changing policy for each different state










