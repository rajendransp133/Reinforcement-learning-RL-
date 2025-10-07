 # Immediate RL: #immediate_rl

## Getting immediate rewards: 
- AT time $t$,
- Pick action $a_t$ ,
- Receive rewards $R_t$
- we are having a stochasticity ,so try action multiple times(EXPLORATION)
- Then exploit
- Need to find the True expected payoff $q_*(a)$ of the distribution function(CDF).
- $q_*(a_*)$ is best among the a arms and its true expected payoff

#Regret$q_*(a^*)-q_*(a)$

## **Example**:
For 5 coins we need to find the probability of getting heads for each coin which is a *binomial distribution.* Also it will be its expectations too.

For gaussian distribution .we get expectation as $\mu$ 


# Solution:
1. **ASYMPOTOTIC CORRECTNESS**--> As t tends to $\infty$ select arms which has highest payoff
2. **Regret Optimization**-->Lower bound is $a* \log(t)$
3. **Probably approximately correct optimality(PAC)**--> #PAC
	1. Approx.  $\epsilon$--> $q_*(a_*)\approx q_*(a^{'})$ 
	2. With very high probability($\delta$) that the approximately value is correct


# ACTION PICKING:

$Q_t(a)=\frac{\sum_{i=1}^t(1*R_i)}{\sum 1}$

1. **Greedy** : ARGMAX  $Q_t(a)$
2. $\epsilon$ **greedy**: For  ($1-\epsilon$) times ARGMAX A $Q_t(a)$, other times randomly pick from $Q_t(a)$
	1. $\epsilon$ must be cooled down after some time
3. **Soft max**: Soft maxing the actions other than  ARGMAX  $Q_t(a)$  ,where all the other action don't get equal probability of being picked and getting a SoftMax version of being picked when $\epsilon$ is taken
	1. For  all action $\text{Softmax}(x_{i}) = \frac{\exp(Q_t(a))}{\sum_j \exp(Q_t())}$

# Estimation of $Q_t(a)$ 

for each iteration as we cant store all history: Stochastic Averaging equation

$Q_t(a)=\frac{Q_{t-1}(a)*n_a+(1*R_t)}{1+n_a}$

Rearranging,

	$Q_t(a)= Q_{t-1}(a)+\frac{(R_t-Q_{t-1}(a))}{n_a +1}$

we can also make the $\frac{1}{n_a +1}$ can be $\alpha$ constant for non stationary process


# Upper confidence bound:

 1. Do every action once
 2. Puts up a bound for $Q_t(a)$ for all action ,where the true estimation may lie in that bound
 3. For each iteration  the estimation converges to true value for all action 
 4. confidence interval gets shrank for action if it get picked as $n_a$ increase
 5. For every time iteration increase the exploration get increased as $\ln{t}$ increase
 6. Only the action which has the true maximized reward will asymptomatically converge to correctness
 7. No random generator like SoftMax,$\epsilon$ -greedy

*MAXIMIZE* $Q_t(a)+\sqrt{\frac{2*\ln{t}}{n_a}}$

![[UCB.png]]


## PROOF OF Expected REGRET UPPER  #Regret 

Let Ti(n) be the number of times machine i has been played by A during the first n plays.


$$\sum_i\left[E\left[T_i(n)\right] \Delta_i\right.$$
	For K arms and K>1

$$\left[8 \sum_{i: q_*(i)<{q_*}(a^*)}\left(\frac{\ln n}{\Delta_i}\right)\right]+\left(1+\frac{\pi^2}{3}\right)\left(\sum_{j=1}^K \Delta_j\right)$$
First summation is for running over *Arms other than True Optimal arms* 

Also #Regret  of optimal  action is 0 

We show that :
$$E\left[T_j(n)\right] \leq \frac{8}{\Delta_j^2} \ln n+c$$
**Meaning** :I will never play any arms more than above amount of times

## Chernoff-Hoeffding bound: #Chernoff-Hoeffding

Let $X_1$,..., $X_n$ be random variables with common range [0, 1] and such that $E[Xt|X_1,..., X_{t−1}]$= $\mu$. Let Sn = $\frac{X1 +···+ X_n}{n}$ Then for all a ≥ 0

Also, $P\left\{S_n \geq  \mu+\epsilon \right\} \leq e^{-2 \epsilon^2n} \quad \text { and } \quad P\left\{S_n \leq  \mu-\epsilon\right\} \leq e^{-2 \epsilon^2n}$

- Here $S_n$ is equivalent to $Q(i)$ in UCB
- And $\mu$. is equivalent to $Q_*(a)$ -->true optimal arm and Q values corresponding

## Full proof

Let $c_{m,s} = \sqrt{\frac{(2 \ln{m})}{s}}$
Let l be some positive constant where at least l times the arms should be pulled(not including the firsts  times pull of total K)


*We need to find probability of when are the wrong arms picked instead of the  true optimal arms a with optimal q value*

*Counting this we could find the upper bound of how many times we need to pick every arm to reach the correctness *

$$
\begin{aligned}
T_i(n)= & 1+\sum_{m=K+1}^n\left\{I_m=i\right\} \\
\leq & \ell+\sum_{m=K+1}^n\left\{I_m=i, T_i(m-1) \geq \ell\right\} \\
\leq & \ell+\sum_{m=K+1}^n\left\{Q(a_*)+c_{m-1, T^*(m-1)} \leq Q(i)_{ T_i(m-1)}\right. \\
& \left.+c_{m-1, T_i(m-1)}, T_i(m-1) \geq \ell\right\} \\
\leq & \ell+\sum_{m=K+1}^n\left\{\min _{0<s<m} Q(a_*)+c_{m-1, s} \leq \max _{\ell \leq s_i<m} Q(i)+c_{m-1, s_i}\right\} \\
\leq & \ell+\sum_{m=1}^{\infty} \sum_{s=1}^{m-1} \sum_{s_i=\ell}^{m-1}\left\{Q(a_*)+c_{m, s} \leq Q(i)+c_{m, s_i}\right\} .
\end{aligned}
$$

*Just loosen the bound*


When all this condition satisfy for { $Q(a_*)+c_{m, s} \leq Q(i)+c_{m, s_i}$ }:
1. $Q(a^*)  \leq Q_*(a*)-c_{t, s}$,
2. $Q(i) \geq Q_*(i)+c_{t, s_i}$,
3. $Q_*(a^*)  < Q_*(i)+2 c_{t, s_i}$

1. condition means greatly underestimating the Q value of the optimal arm value than the true value of $q_*(a^*)$
2. Condition means greatly overestimating the values of arms other $a^*$ than its original value 
3. Condition says  that for $q_*(a^*)$ lies in between some other non optimal arm's value bound which cause it to get more selected than
Finding probabilities From Chernoff-Hoeffding bound  #Chernoff-Hoeffding

$$
\begin{aligned}
& P\left(Q_s\left(a^*\right) \leq q_*\left(a^*\right)-C_{m, T_{a^*}(s)}\right) \leq m^{-4} \\
& P\left(Q_{s_i}(i) \geq q_*(i)+C_m, T_i\left(s_i\right)\right) \leq m^{-4} \\
& \text {  for } l=\left\lceil8\ln (n) / \Delta_i^2\rceil\right. 
\end{aligned}
$$

Substituting  $l$ in $c_{m,s}$  we get $2\Delta_i$

$q_*\left(a^*\right)-q_*(i)-2 c_{m, T_i\left(s_i\right)}$

$q_*\left(a^*\right)-q_k(i)-\Delta_i$

as the left side is actually the formula for $\Delta_i$,Both get cancelled and $q_*\left(a^*\right)-q_k(i)-\Delta_i=0$


SO we got the $l$ value now,

$$E\left[T_j(n)\right] \leq \frac{8}{\Delta_j^2} \ln n+\text{constant(big three summation)}$$





# Upper bound formulas:

 
 Recalling all concepts from #Chernoff-Hoeffding  and #PAC 

### Markov Inequality #markov :

$P_x(x \geq a) \leq \frac{E(x)}{a}$:

![[Markov_ineql.png]]

### Union Bound:

$P\left(\bigcup_{i=1}^N A_i\right) \leq \sum_{i=1}^N P\left(A_i\right)$

Probability of sum of union of event $A_i$ is less than or equal to probability of rolling sum of $A_i$

# PAC(probably approximately correct):
#incomplete

- ε > 0, δ > 0 for each Arm a ∈ A do
- Sample a , $l =\frac{4}{ε^2} \ln{\frac{2K}{δ}}$ times;
- Let $Q(a)$ be average reward of arm a 
- Return argmax of $Q(a)$

To output Best arm to pick:
$q_*(a^{'}) \geq q_*(a_*)-\epsilon$

To output Bad arms to pick are :
$q_*(a^{'}) \lt q_*(a_*)-\epsilon$




# Thomson Sampling:

Or *posterior sampling*:

Beta distribution limits itself to Rewards(R)$\in [0,1]$ #probability

$f(x)={\frac{x^{a}(1-x)^{b}}{B(a+1,b+1)}}$
![[Beta dist.png]]



**Probability of that 'reward probability' being correct

1. Reward Probability= $Q_t(a)$  (add all rewards /how many times the arm get selected(n))
2. Just play all the arms enough no of times and then calculate the rewards probability
3. Now with the help of  reward probability construct the Beta distribution with $\alpha$= how many times we got rewards selecting the arm i
4. $\beta$= times we dont get rewards when selected the arm i
5. $\alpha +\beta = n_i$
6. Now sample from the beta distribution again
7. pick the arm with greediest value
8. The distribution gets updated for every knowledge acquired
9. The distributions gets narrower
![[Thom_sampling.png]]