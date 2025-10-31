<iframe width="700" height="400" src="https://www.youtube.com/embed/videoseries?si=STy1zhcChGTUx2EJ&amp;list=PLqYmG7hTraZDM-OYHWgPebj2MfCFzFObQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

# MDP
# Model-Free Prediction
Model-Free means there’s no knowledge of MDP transition model
## Monte-Carlo Method
Goal: Learn value function $v_{\pi}$ from episodes of experience under policy $\pi$
Recall that the return is the total discounted reward $$G_{t}=R_{t+1}+\gamma R_{t+2}+\dots+\gamma^{T-1}R_{T}$$
Recall that the value function is the expected return $$v_{\pi}(s)=\mathbb{E}_{\pi}[G_{t}|S_{t}=s]$$
Monte-Carlo use empirical mean return instead of expected return
→ It samples many different trajectories (or episodes), calculates the return for each episode, and takes the mean as estimate to the expected return

First-visit Monte-Carlo Policy Evaluation
- For every episode, consider all states that were visited, and consider the first time they were visited
- Increment counter $N(s)\leftarrow N(s)+1$ for that state by 1 for that visit, and increment the value by the return from that state onwards $S(s)\leftarrow S(s)+G_{t}$
- The value is estimated by mean return $V(s)={S(s)}/{N(s)}$. By central limit theorem, $V(s)\to v_{\pi}(s)$ as $N(s)\to \infty$

Every-visit Monte-Carlo Policy Evaluation
- For every episode, consider every time a state is visited, for every state that were visited
- Each time we encounter a specific state (even multiple time in an episode), increment its counter and value by the corresponding amount
- Then value function is estimated the same

Incremental mean
The new mean can be expressed by the old mean and the new observed return
$$\mu_{k}=\frac{1}{k}\sum_{j=1}^kx_{j}=\frac{1}{k}\left( x_{k}+\sum_{j=1}^{k-1}x_{j} \right)=\frac{1}{k}(x_{k}+(k-1)\mu_{k-1})=\mu_{k-1}+\frac{1}{k}(x_{k}-\mu_{k-1})$$
→ This basically means that by taking the mean each steps, we adjust the old mean in the direction of the new observed return with respect to the old mean, to some amount
Incremental Monte-Carlo updates will then be
$$\begin{align}
&N(S_{t})\leftarrow N(S_{t})+1 \\
&V(S_{t})\leftarrow V(S_{t})+\frac{1}{N(S_{t})}(G_{t}-V(S_{t}))
\end{align}$$
For non-stationary problems, it can also be useful to track a running mean (exponentially weighted average mean), i.e. forget old episodes
$$V(S_{t})\leftarrow V(S_{t})+\alpha(G_{t}-V(S_{t}))$$
## Temporal-Difference Learning
Different from MC, TD learns from incomplete episodes, by bootstrapping (update from estimate)
- Instead of completing the episode, we take a few steps, and estimate the return (how much reward we’ll get from here until terminate) that we use for empirical mean 
→ We replace the actual remainder trajectory with our estimate of what will happen from that point onwards
Concretely, we update the value $V(S_{t})$ towards the estimated return $R_{t+1}+\gamma V(S_{t+1})$, instead of the actual return $G_{t}$
$$V(S_{t})\leftarrow V(S_{t})+\alpha(\textcolor{red}{R_{t+1}+\gamma V(S_{t+1})}-V(S_{t}))$$
Basically, our guess using empirical mean is made towards a guess of the actual observed return on every episode
- $\textcolor{red}{R_{t+1}+\gamma V(S_{t+1})}$ is called the TD target
- $\textcolor{red}{R_{t+1}+\gamma V(S_{t+1})}-V(S_{t})$ is called the TD error

MC vs TD???
- MC can only learn from episodic environments, and must wait until the episode end to compute the estimation. It is not suitable for continuous environements
- TD can learn from continuous environments, and updates the estimation each steps on the way
- MC has high variance (because return has high variance, overfitting to the noise). The return it relies on consist of multiple reward and can be noisy It has good convergence properties, and it’s not very sensitive to initial value. 
- TD has low variance, some bias. It only relies on the immediate reward, and try to guess the rest, so it’s less noisy. But by guessing the rest, it subject itself to its own bias. It’s usually more efficient than MC, but it’s more sensitive to initial value. 
- MC doesn’t use the MDP property, which states that previous states consider reward of upcoming states, while TD do (by using the TD target)

# Model-Free Control
On-policy vs off-policy learning
- On-policy means to “learn on the job”, i.e. to learn (update) the policy $\pi$ from experience sampled from $\pi$
- Off-policy means to “learn by looking at someone else’s doing”, i.e. to learn about policy $\pi$ from experience sampled from some other policy $\mu$

## On-policy Monte-Carlo Policy Iteration
Recall Generalized Policy Iteration, where we iteratively evaluate value function of a policy and then improve the policy by acting greedily based on that evaluation
![[Screenshot 2025-03-25 at 17.27.29.png]]
By just plugging in Monte-Carlo learning even if the evaluation is model-free, the policy improvement is not. The transition model is still required to find the best action to perform at each state (by still considering every action and transition to next state, now using the value function)
→ To make policy iteration model-free, we greedily improve the policy over the action value $Q(s,a)$
$$\pi'(s)=\underset{a\in\mathcal{A}}{argmax}Q(s,a)$$

Another problem is how we are acting greedily, which might prevent us from ever seeing certain state - action pairs, that would give us a correct estimate of the action value.
- There’s a possibility that picking a certain action at a certain state will get you a higher reward, but acting greedily on your current policy might always preferred some other actions

$\varepsilon$-greedy Exploration
- Simplest idea for ensuring continual exploration, because all m actions are tried with non-zero probability
- Randomly choose an action: with a probability of $\varepsilon$ we act completely uniformly random and with a probability of $1-\varepsilon$ we choose the greedy action
$$\pi(a|s)=\begin{cases}
\displaystyle\frac{\varepsilon}{m}+1-\varepsilon &\text{if}\ a*=\underset{a\in\mathcal{A}}{argmax}Q(s,a) \\
\displaystyle\frac{\varepsilon}{m} &\text{otherwise}
\end{cases}$$
Theorem: For any $\varepsilon$-greedy policy $\pi$, the $\varepsilon$-greedy policy $\pi'$ with respect to $q_{\pi}$ is an improvement, i.e. $v_{\pi'}(s)\geq v_{\pi}(s)$
Proof: in slides

Monte-Carlo Policy Iteration: if we try to 
- Policy evaluation: Monte-Carlo evaluation
- Policy improvement: $\varepsilon$-greedy policy improvement
Monte-Carlo Control
- Control means to both predict the value of the policy and performing policy updates (policy iteration involving policy evaluation and policy improvement) to ultimately learn an optimal policy
- Since policy is evaluated every episode explored (by incremental updates), instead of waiting to collect several episode, update policy rightaway after each episode
![[Screenshot 2025-03-25 at 18.45.29.png]]
GLIE - Greedy in the Limit with Infinite Exploration
- A control like above won’t guarantee to converge, simply because it’s exploring everytime, so near the point of optimality, it might still explore to suboptimal options
- GLIE is an approach that guarantee convergence by requiring that 2 conditions are met:
- First, all state-action pairs are explored infinitely many times $$\lim_{ k \to \infty }N_{k}(s,a)=\infty $$this is met in $\varepsilon$-greedy, because exploration probability is non-zero for every action
- Second, the policy converges on a greedy policy $$\lim_{ k \to \infty }\pi_{k}(a|s)=\mathbf{1}(a = \arg\max_{a' \in A} Q_k(s, a')) $$which means that eventually the transition probability will shift all to the greedy action
- $\varepsilon$-greedy would be GLIE if we set $\varepsilon=\frac{1}{k}$ so that $\varepsilon$ eventually reduces to 0

GLIE Monte-Carlo Control
- Sample kth episode using $\pi:\{ S_{1},A_{1},R_{2},\dots S_{T} \}\sim\pi$
- For each state $S_{t}$ and action $A_{t}$ during the episode $$\begin{align}
&N(S_{t},A_{t})\leftarrow N(S_{t},A_{t})+1 \\
&Q(S_{t},A_{t})\leftarrow Q(S_{t},A_{t})+\frac{1}{N(S_{t},A_{t})}(G_{t}-Q(S_{t},A_{t}))
\end{align}$$we incrementally update the count and action value of each state-action paired explored to evaluate the policy. Notice that this incremental update is not a average over a fixed policy, it’s an average over policies that has been updated along the way
- Then after the end of each episode we perform policy improvement rightaway, based on new action-value function$$\begin{align}
\varepsilon&\leftarrow \frac{1}{k} \\
\pi&\leftarrow\varepsilon \text{-greedy}(Q)
\end{align}$$
## On-policy TD Control
Recall: TD evaluation update the value function each timestep, i.e. each transition from one state to another. And it used an estimate of the return for the episode rather than the actual return $$V(S_{t})\leftarrow V(S_{t})+\alpha(R_{t+1}+\gamma V(S_{t+1})-V(S_{t}))$$
Updating action-value functions with Sarsa
- Similarly we estimate the observed return for a state-action S, A pair knowing only the immediate reward received R, and the next state, action S’, A’, hence the name Sarsa. Note that the last action A’ is sampled from our own policy given state S’
$$Q(S,A)\leftarrow Q(S,A)+\alpha(R+\gamma Q(S',A')-Q(S,A))$$
- Next the update will be on just that one state-action pair, which really means the probability distribution at that state is changed to reflect the change in action-value
On-policy Control with Sarsa
- Again, different from Monte Carlo, we evaluate our policy every single timestep. Similarly, we update our policy every single timestep, after evaluating it. So for every time step, we sample an action which lead to a state and we perform:
- Policy evaluation using Sarsa, to get the latest Q value for all (visible) state-action pair
- Policy improvement: by acting epislon-greedily upon our newly founded action-value
Algorithm
$$
\begin{aligned}
&\text{Initialize } Q(s,a), \forall s\in\mathcal{S},a\in\mathcal{A} \text{ arbitrarily, and } Q(\text{terminal state,*}=0) \\
&\text{Repeat for every episode} \\
&\quad \text{Initialize } S \\
&\quad \text{Choose } A\text{ from } S \text{ using policy derived from } Q \text{ (e.g. }\varepsilon \text{-greedy}) \\
&\quad \text{Repeat for every step of episode } \\
&\quad\quad \text{Take action }A,\text{ observe } R,S' \\
&\quad\quad \text{Choose } A'\text{ from } S' \text{ using policy derived from } Q \text{ (e.g. }\varepsilon \text{-greedy})\\
&\quad\quad Q(S,A)\leftarrow Q(S,A) + \alpha(R+\gamma Q(S',A')-Q(S,A)) \\
&\quad\quad S \leftarrow S'; A\leftarrow A' \\
&\quad \text{until S is terminal}
\end{aligned}
$$
- Notice that every step in an episode, we always take the next action based on the our latest policy, then we observe what state we’re end up in and what reward we get (without the transition model) to then switch to evaluate the policy immediately after the timestep
- We update the action-value of the state-action pair we just sampled, by estimating the return for the rest of the episode
- Then we go to the new timestep by updating our state and action to be the one acquired. We choose the action once we have achieved the state to evaluate the action-value using Sarsa
- Notice also that we don’t have an explicit policy function, the policy implicitly update everytime the action-value update.
Sarsa converges to the optimal action-value function, i.e. $Q(s,a)\leftarrow q^*(s,a)$, under the condition that
- The policy is GLIE, meaning its state and action will be infinitely explored as the number of episode tends to infinity and that the policy will eventually be greedy
- The other conditions state that the schedule/step-size have to obey Robbins-Monro sequence of step-sizes (don’t care)
## Off-policy Learning
In on-policy learning, we evaluate and update our policy, then use that same policy to make actions in the sampled episode/timestep.
In off-policy learning, we evaluate a target policy $\pi(a|s)$ to compute (update) $v_{\pi}(s)$ or $q_{\pi}(s,a)$, while following a separate behavioural policy $\mu(a|s)$ $$[S_{1}, A_{1}, R_{2}, \dots,S_{T}]\sim \mu$$This can be important since
- We can learn from observing human or other agents
- We can re-use experience generated from old policies $\pi_{1},\pi_{2},\dots$
- We can follow an exploratory policy to cover all states while keep improving the optimal policy separately
- We can learn multiple policies while following one policy
How to do off-policy learning exactly? By importance sampling
- The idea is that given an old and new distribution of the return, we can correct the value to the new distribution by multiplying the current return with the ratio between old and new probability$$\mathbb{E}_{X\sim P}=\sum P(X)f(X)=\sum Q(X) \frac{P(X)}{Q(X)}f(X)=\mathbb{E}_{X\sim Q}\left( \frac{P(X)}{Q(X)}f(X) \right)$$This is basically saying that given the probabiliy distribution Q, to make the expected return match that of the probability distribution P, we have to multiply the actual return by that ratio $P(X)/Q(X)$
- In Monte-Carlo, we sample an episode using $\mu$, and we get the return from there to evaluate $\pi$. So the return $G_{t}$ we get from $\mu$ need to be adjust based on the probability distributions of $\mu$ and $\pi$. More specifically $$G^{\pi/\mu}_{t}=\frac{\pi(A_{t}|S_{t})}{\mu(A_{t}|S_{t})}\frac{\pi(A_{t+1}|S_{t+1})}{\mu(A_{t+1}|S_{t+1})}\dots\frac{\pi(A_{T}|S_{T})}{\mu(A_{T}|S_{T})}G_{t}$$
→ We then update the value towards the corrected return $$V(S_{t})\leftarrow V(S_{t})+\alpha(G_{t}^{\pi/\mu}-V(S_{t}))$$
- Off-policy Monte Carlo is extremely high variance, and it’s practically useless 

Off-policy learning has to be done using TD
- Again, we use TD targets (estimated return) generated from $\mu$ to evaluate $\pi$, then weight the TD target $R+\gamma V(S')$ by importance sampling
- We now only need a single importance sampling correction $$V(S_{t})\leftarrow V(S_{t})+\alpha\left( \frac{\pi(A_{t}|S_{t})}{\mu(A_{t}|S_{t})}(R_{t+1}+\gamma V(S_{t+1}))-V(S_{t}) \right)$$This has much lower variance than Monte Carlo version

Q-Learning
- Consider off-policy learning of action-value $Q(s,a)$ instead of value function. Here no importance sampling is required
- The next action is always chosen using the behaviour policy, $A_{t+1}\sim \mu(\cdot|S_{t})$
- But we consider an alternative successor action $A'\sim \pi(\cdot|S_{t})$ and we update the action-value $Q(S_{t},A_{t})$ towards the estimation using the alternative action$$Q(S_{t},A_{t})\leftarrow Q(S_{t},A_{t})+\alpha(R_{t+1}+\gamma Q(S_{t+1},A')-Q(S_{t},A_{t}))$$This way the action value still reflects the expected return according to the optimal/target policy. But the action we choose is based on the behavioural policy
- More specifically, the target policy $\pi$ is greedy with respect to $Q(s,a)$ $$\pi(S_{t+1})=\underset{a'}{\arg\max}Q(S_{t+1},a')$$which picks the action with the best possible action-value
- The behavioural policy is not going to be some random agent, but rather the epsilon-greedy policy itself. Here we let the behavioural policy update as well
- Magically, the Q-learning target then simplifies $$\begin{align}
\text{TD target} &=R_{t+1}+\gamma Q(S_{t+1},A') \\
&=R_{t+1}+\gamma Q(S_{t+1},\underset{a'}{\arg\max}Q(S_{t+1},a')) \\
&=R_{t+1}+\max_{a'}\gamma Q(S_{t+1},a')
\end{align}$$
- Keep in mind this is how we update the action-value, the policy we follow to sample is still $\mu$ being an epsilon-greedy policy. This creates opportunity for exploration, while the greed of the alternative successor maximize the action-value

# Value Function Approximation
So far we have represented value fucntion with a look up table
- Every state s has an entry V(s) OR every state-action pair s, a has an entry $Q(s,a)$
→ This pose a problem when dealing with large MDPs
- There are too many states to store in memory efficiently
- It’s too slow to learn the value of the state/actions individually

To solve this we estimate the value function using value function *approximation*
- This means predicting the value of a certain state/action by compressing them into some weights $$\begin{align}
\hat{v}(s,\mathbf{w})&\approx v_{\pi}(s) \\
\hat{q}(s,a,\mathbf{w})&\approx q_{\pi}(s,a)
\end{align}$$By doing this we are *generalising* from seen state to unseen state
- Then we won’t have to learn the value function for every single state/actions, and we won’t have to deal with the problem to lack of memory
- Instead of update the value function, we update the parameter $\mathbf{w}$ using MC or TD learning

## Incremental methods
Gradient Descent
- Take step down the slope $$\Delta \mathbf{w}=-\frac{1}{2}\alpha \nabla_{\mathbf{w}}J(\mathbf{w})$$
- Mean squared error with oracle $$J(\mathbf{w})=\mathbb{E}_{\pi}(v_{\pi}(S)-\hat{v}(S,\mathbf{w}))^2$$Minimize this mean squared error by modifying $\mathbf{w}$ down the gradient $$\begin{align}
\Delta \mathbf{w}&=-\frac{1}{2}\alpha\mathbb{E}_{\pi}\left(2(v_{\pi}(S)-\hat{v}(S,\mathbf{w})) \nabla_{\mathbf{w}}(v_{\pi}(S)-\hat{v}(S,\mathbf{w}))\right) \\
&=\alpha\mathbb{E}_{\pi}(v_{\pi}(S)-\hat{v}(S,\mathbf{w}))\nabla_{\mathbf{w}}\hat{v}(S,\mathbf{w})
\end{align}$$
- Stochastic gradient descent: every training examples, update the weights immediately, not wait until have generated all mappings
Linear features 
- Value function is dot product of weight and features → weighted sum
- Objective function is convex and update is equal to step size x error x feature value
- Table lookup is a special case of linear features
Replacing the oracle with an estimate → Supervised from experience
- MC $$\Delta \mathbf{w}=\alpha(G_{t}-\hat{v}(S_{t},\mathbf{w}))\nabla_{w}\hat{v}(S_{t},\mathbf{w})$$
- TD $$\Delta \mathbf{w}=\alpha(R_{t+1}+\gamma\hat{v}(S_{t+1},\mathbf{w})-\hat{v}(S_{t+1},\mathbf{w}))\nabla_{\mathbf{w}}\hat{v}(S_{t})$$
Training data is generated as state to return pairs learned by sampling experience from environment (whether MC or TD)
- MC: The value function approximation use gradient descent to learn from the training data the mapping. The training data is noisy since the return consist of a lot of reward
- TD: The training data is generated as state to estimate pairs, which is a biased sample
- Keep in mind the training data is generated in each step, incrementally, and the target actually updates based on the policy

Up until now, we’ve been trying to replace the look up table with our approximation model, but that’s only the policy evaluation part, which is actually the value function update.
- As before, we would “approximate” our **action-value** $\hat{q}(\cdot,\cdot,\mathbf{w})\approx q_{\pi}$ to make control model-free
- Then we immediately improve the policy using an exploratory epsilon greedy policy based on the newly updated weights/approximation. 
Action-value function approximation function
- Approximate action-value function using compressed weights $$\hat{q}(S,A,\mathbf{w})\approx q_{\pi}(S,A)$$Minimise mean-squared error between approximate action-value function $\hat{q}(S,A,\mathbf{w})$ and true action-value function $q_{\pi}(S,A)$ $$J(\mathbf{w})=\mathbb{E}_{\pi}[(q_{\pi}(S,A)-\hat{q}(S,A,\mathbf{w}))^2]$$Finally use SGD to find local minimum $$\begin{align}
-\frac{1}{2}\nabla_{\mathbf{w}}J(\mathbf{w})&=(q_{\pi}(S,A)-\hat{q}(S,A,\mathbf{w}))\nabla_{\mathbf{w}}\hat{q}(S,A,\mathbf{w}) \\
\Delta \mathbf{w}&=\alpha(q_{\pi}(S,A)-\hat{q}(S,A,\mathbf{w}))\nabla_{\mathbf{w}}\hat{q}(S,A,\mathbf{w})
\end{align}$$
- State action pairs are represented by feature vectors
- Again, for control you can use MC or Sarsa  to learn the action value and policy. When you do this with linear combination features vector, this is called coarse coding. The idea is that a single weights update cause the approximator to update the action value at different places
Does TD guarantee convergence?
- Not always, for evaluation, it mostly converge
- For control it’s less likely to converge and you may end up in a exploding gradient situation because you don’t know for sure if you’re making progress
## Batch methods
Gradient descent is simple but it’s not sample efficient, meaning that you throw away previous experience and don’t know what’s the best fitting value function. It only make use of the latest updates which can highly correlate 
→ Batch methods seek to find the best fitting value function, given the agent’s experience as the batch
Least Square Prediction
- Given value function approximation $\hat{v}(s,\mathbf{w})\approx v_{\pi}(s)$ and “experience” $\mathcal{D}$ consisting of state value pairs, we want to know which value of the parameters give the best fitting value function $\hat{v}(s,\mathbf{w})$
- Definition: Least squares algorithm find parameter vector $\mathbf{w}$ minimises the sum of square error over all experience between approximation and target values $$LS(\mathbf{w})=\sum_{t=1}^T(v_{t}^\pi-\hat{v}(s_{t},\mathbf{w}))^2=\mathbb{E}_{\mathcal{D}}[(v^{\pi}-\hat{v}(s,\mathbf{w})^2)]$$
Experience replay
- Experience replay is a way to stabilize the minimisation of the least square. Given a the experience consisting of state (action, state) value pair, repeatedly:
- Sample state, value from experience randomly, not taking immediately the latest updates $$\langle s,v^{\pi}\rangle\sim\mathcal{D}$$and apply SGD update using that randomly sampled state - value pair $$\Delta \mathbf{w}=\alpha(v^{\pi}-\hat{v}(s,\mathbf{w}))\nabla_{\mathbf{w}}\hat{v}(s,\mathbf{w})$$
- By repeatedly performing this random sampling the optimisation converges to least squares solution $$\mathbf{w}^{\pi}=\underset{\mathbf{w}}{\arg\min}LS(\mathbf{w})$$
DQN
- DQN uses experience replay and fixed Q-targets to achieve good performance in Atari game
- We sample action $a_{t}$ according to $\varepsilon$-greedy policy and store the transition from the environment in some replay memory $\mathcal{D}$
- After that we sample random minibatch of transitions $(s,a,r,s')$ from $\mathcal{D}$, and we use that to compute the Q-learning targets with respect to a version of the target network $w^{-}$
- We then want to optimise MSE between Q-network and the Q-learning targets $$\mathcal{L}_{i}(w_{i})=\mathbb{E}_{s,a,r,s'\sim\mathcal{D}}\left[\left(r+\gamma\max_{a'}Q(s',a';w_{i}^{-})-Q(s,a;w_{i})\right)^2\right]$$using variants of stochastic gradient descent (minibatch, RMSprop, Adam?)

# Policy Gradient Methods
Recap: 
- MDP formulates problems as chains of actions and states, and the best policy maximizes the return, which can be solved with value iteration/policy iteration (Policy is what action to take given a state)
- Model Free prediction evaluate policy without knowledge of transition model. It instead sample from experience and approximate the value function using a (running) average
- Model Free control takes a step further to evaluate action-value instead and act greedily (ish) based on those action-value to learn an optimal policy. 
- Value Function Approximation turns action-value from rigid lookup table into an estimator model function to mitigate space constraint 

## Introduction
Policy Gradients represent policy as a **probability distribution function** of the actions based on current states rather than using a rule-based policy based on a parameterized value function. 
$$\pi_{\theta}(s,a)=\mathbb{P}[a|s,\theta]$$
- In other words, we directly **parameterize the policy**, where we control the parameter that directly effect the probability that we takes a certain action. 
- We again want to look at model-free reinforcement learning, meaning that we want to sample experience from which the agent can learn by itself how to update its parameter in a way that improve the policy so as to get more reward from the environment

There are circumstances where the policy to be improved is much less complicated than the value. 
- For instance, it’s difficult to estimate exactly how much time we will spend to get somewhere, but it is easy to tell whether to take the highway or the normal road if we want to go faster
- This is not to say that a value function can not have a more compact representation than the policy approximation function

Advantages of policy based RL
- Has better convergence properties
- More effective in continuous or high dimensional space (where argmaxing is prohibitively expensive)
- Can learn stochastic policies (as oppose to deterministic policies)
Disadvantages of policy based RL
- Typically converge to local rather than global optimum
- Evaluating a policy is typically inefficient and high variance

### Stochastic policies
Stochastic policies means that there is randomness and it’s not obvious when presented with a state which one action one should take 
- e.g. In rock-paper-scissor, uniformly random policy is optimal compared to any biased policy. This is because there is another agent playing against you where you don’t know their action.

Another example is the aliased gridworld, where the information is no longer complete, meaning we are seeing neither the full state nor the state we end up in if we follow a certain action. 
![[Screenshot 2025-07-25 at 00.01.30.png]]
- We are presented with a feature, like a narrow window to see the actual state. More precisely, this features is an indicator that fires up when the state-action pair are of a specific value
$$\phi(s,a)=\mathbf{1}(\text{wall to N},a=\text{move E})$$
- So at the grey square, the agent will not be able to tell these apart, because whenever they move east the indicator fires up and when they do not the indicator stay 0. This is called **aliasing**
- In such situation, the state that the agent cannot tell apart will receive the same action under a deterministic policy, and there’s a state where if they end up in it somehow they will be stuck there. 
- Even if we introduce exploration with $\varepsilon$-greedy policy, value based RL will learns a near-deterministic policy, so it will traverse the corridor #wtf the corridor for a long time 
$$Q_{\theta}(s,a)=f(\phi(s,a),\theta)$$
- An optimal stochastic policy on the other hand randomly moves E/W in grey states. Policy-based RL can learn the optimal stochastic policy
$$\pi_{\theta}(s,a)=g(\phi(s,a),\theta)$$
### Policy Search
To optimize a policy, we need to know what the objective is, an objective function that quantify the loss/gain so we can optimize over it.
→ Goal: given policy $\pi_{\theta}(s,a)$ parameterized by $\theta$, find the best $\theta$

But how do you define/quantify what’s a good policy $\pi_\theta$
- In episodic environment, we can use a *start value*, which is a definitive start of a episode. If we have a (distribution of) the start state $s_{1}$, the objective function is the total reward from that start state onwards, given the current policy
$$J_{1}(\theta)=V^{\pi_{\theta}}(s_{1})=\mathbb{E}_{\pi_{\theta}}[v_{1}]$$
- In a continuing environment, we can use the “average value”, meaning we treat every state as a possible start state and take the expected value of the total reward we get from any state onwards
 $$J_{avV}(\theta)=\sum_{s}d^{\pi_{\theta}}(s)V^{\pi_{\theta}}(s)$$
 - Or the *average reward per time step* can be used. This means we’re not considering the discounted accumulated total return from a state. Rather we only use the *immediate reward* (that is one time step forward), and we average over all possible action from a state based on our policy
$$J_{avR}=\sum_{s}d^{\pi_{\theta}}\sum_{a}\pi_{\theta}(s,a)\mathcal{R}^a_{s}$$
- where $d^{\pi_{\theta}}$ is the stationary distribution of Markov chain for policy $\pi_{\theta}$

Given the constructed objectives, policy based RL is an optimization problem over that objective function $J(\theta)$. We find $\theta$ that maximizes $J(\theta)$. Optimization techniques are divided into
- Those that do not use gradients (hill climbing, mead, genetics)
- Gradient based method (often more efficient): focus on gradient descent, but there are also conjugate gradient, quasi newton)
- We will also explore methods that exploit sequential structure, which means that we don’t have to wait until an episode is over to evaluate and improve the policy

## Finite Difference Policy Gradient
Let $J(\theta)$ be any policy objective function. Policy gradient algorithms search for a local maximum in $J(\theta)$ by ascending the gradient of policy, w.r.t parameters $\theta$
$$\Delta\theta=\alpha \nabla_{\theta}J(\theta)$$
where $\alpha$ is the step size learning rate and $$\nabla_{\theta}J(\theta)=\begin{pmatrix}
\frac{ \partial J(\theta) }{ \partial \theta_{1} } \\
\frac{ \partial J(\theta) }{ \partial \theta_{2} }  \\
\dots \\
\frac{ \partial J(\theta) }{ \partial \theta_{n} } 
\end{pmatrix}$$
is the **policy gradient**

The naive way of computing gradient is by Newton approximation, which simply mean when we nudge the $k^{th}$ dimension of parameter by a bit, we can compute the $k^{th}$ partial derivatives as
$$\frac{ \partial J(\theta) }{ \partial \theta_{k} } \approx \frac{J(\theta+\varepsilon u_{k})-J(\theta)}{\varepsilon}$$
where $u_{k}$ is the unit vector in the $k^{th}$ dimension
- This is repeated for every $n$ dimensions to compute the policy $gradient$ 
- It’s simple, noisy, inefficient - but sometimes effective
- It works for arbitrary policies, even if policy is not differentiable 

Example: AIBO is a robot dog by Sony. We want to train AIBO to **walk** , to compete in Robocup
- Goal: Learn a fast AIBO walk
- AIBO walk **policy** is controlled by 12 numbers (elliptic loci)
- We need to adapt these parameters by finite difference policy gradient. Meaning to compute gradient separately by difference quotient for all 12 numbers
- Then we evaluate performance of policy by field travel time (reward)

## Monte-Carlo Policy Gradient
### Likelihood Ratios
**Monte-Carlo approach** involve no value function (probably the immediate reward), and is purely policy-driven
- Suppose we want to compute the gradient analytically. We assume that policy $\pi_{\theta}$ is differentiable whenever an action is being considered (so differentiable on relevant state action values)
- **Likelihood ratios** is a trick that is commonly used in policy gradient methods, we will proceed to understand why we use it in the first place. It exploits the following identity
$$\nabla_{\theta}\pi_{\theta}(s,a)=\pi_{\theta}(s,a) \frac{\nabla_{\theta}\pi_{\theta}(s,a)}{\pi_{\theta}(s,a)}=\pi_{\theta}(s,a)\nabla_{\theta}\log \pi_{\theta}(s,a)$$
- The term $\nabla_{\theta}\log \pi_{\theta}(s,a)$ is referred to as the **score function**. The score function is the gradient which tells you where to go if you want to **maximize the likelihood** of observing some data. In this context, it tells you how to adjust the policy in order to get more of something
- If one were to supervise the policy model (hypothetically), by telling it the right action to take, this score function will be indicative of the right adjustment in order to maximize the likelihood of that action undertaking given that state.
→ The main benefit in this situation, however, is that it allows us to **take expectations**, as we will see #wtf 

To see how this apply in an explicit policy, we first look at **softmax policy**. Remember that our policy is a function that directly approximate the optimal action distribution. Given a **discrete sets of actions**, our model contains a single vector of weights $\theta$. 
- Computing the linear combination (dot product/weighted sum) of features using those weights, we get $\phi(s,a)^\intercal\theta$
- The probability of action is then proportional to exponential weights (to prevent negative or zero values)
$$\pi_{\theta}(s,a)\propto e^{\phi(s,a)^\top\theta}$$
- The score function is then
$$\begin{align}
\nabla_{\theta}\log\pi_{\theta}(s,a)&=\nabla_{\theta}\log \frac{e^{\phi(s,a)^\intercal\theta}}{\sum e^{\phi (s,\cdot)^\top\theta}} \\
&=\nabla_{\theta}\left( \phi(s,a)^\top\theta-\log \sum e^{\phi(s,\cdot)^{\top}\theta} \right) \\
&=\phi(s,a)-\frac{ \nabla_{\theta}\sum e^{\phi(s,\cdot)^\top\theta} }{\sum e^{\phi(s,\cdot)^\top\theta}} \\
&=\phi(s,a)-\sum \frac{e^{\phi(s,\cdot)^\top\theta}}{\sum e^{\phi(s,\cdot)^\top\theta}} \phi(s,\cdot)\\
&=\boxed{\phi(s,a)-\mathbb{E}_{\pi_{\theta}}[\phi(s,\cdot)]}
\end{align}$$
- If the (exponent of) linear combinations is how much emphasis we want to put on a particular action, we can turn it into a probability distribution (individual over sum) to create a **softmax distribution**. The linear combination can be replace with parameterized model (like a neural network). 
- The gradient turns out to be relatively intuitive. It is the difference between the features of observed action and average feature (of a certain state). When a features occurs **more often and with more reward**, this score function will steer the ascent update towards that (like a running average)

Another possible policy is the **Gaussian policy**. In contrast to softmax, the Gaussian policy is natural in **continuous action space**.  
- The way we construct the distribution according to a policy resolves around constructing a mean and a variance, which characterize the Gaussian function
- The mean is often a linear combination of **state features** (where is the action)
$$\mu(s)=\phi(s)^\top\theta$$
- The variance $\sigma^2$ can be either fixed or parameterized. Then the Gaussian policy is
$$a\sim \mathcal{N}(\mu(s),\sigma^2)$$
- The score function is ****
$$\begin{align}
\nabla_{\theta}\log \pi_{\theta}(s,a)&=\nabla_{\theta}\log \frac{1}{\sigma \sqrt{ 2\pi }}e^{-\frac{1}{2}\left(\frac{a-\mu(s)}{\sigma}\right)^2} \\
&=\nabla_{\theta}\log\frac{1}{\sigma \sqrt{ 2\pi }}+\nabla_{\theta}-\frac{1}{2}\left(\frac{a-\mu(s)}{\sigma}\right)^2 \\
&=-\frac{a-\mu(s)}{\sigma}\nabla_{\theta} \frac{a-\phi(s)^{\top}\theta}{\sigma} \\
&=\frac{\mu(s)-a}{\sigma}\left(-\frac{\phi(s)}{\sigma}\right) \\
&=\frac{(a-\mu(s))\phi(s)}{\sigma^2}
\end{align}$$
 - Again, much like with softmax policy, the score function here is a difference between observed action and the mean across all actions.

### Policy Gradient Theorem
Consider a simple class of one-step MDPs, where we start at state s with probability $d(s)$ and we only consider the immediate one-time step reward $r=\mathcal{R}_{s,a}$ in quantifying the objective of our policy
$$\begin{align}
J(\theta)&=\mathbb{E}_{\pi_{\theta}}[r] \\
&=\sum_{s}d(s)\sum_{a}\pi_{\theta}(s,a)\mathcal{R}_{s,a}
\end{align}$$
- Using the likelihood ratios trick, we can compute the policy gradient
$$\begin{align}
\nabla_{\theta}J(\theta)&=\textcolor{red}{\nabla_{\theta}}\sum_{s}d(s)\sum_{a}\pi_{\theta}(s,a)\mathcal{R_{s,a}} \\
&=\sum_{d}d(s)\textcolor{red}{\nabla_{\theta}}\sum_{a}\pi_{\theta}(s,a)\mathcal{R}_{s,a} \\
&=\sum_{d}d(s)\sum_{a}\mathcal{R}_{s,a}\textcolor{red}{\nabla_{\theta}}\pi_{\theta}(s,a) \\
&=\textcolor{red}{\sum_{d}d(s)\sum_{a}\pi_{\theta}(s,a)}\nabla_{\theta}\log \pi_{\theta}(s,a)\mathcal{R}_{s,a} \\
&=\boxed{\mathbb{E}_{\pi_{\theta}}[\nabla_{\theta}\log \pi_{\theta}(s,a)r]} \\
\end{align}$$
- As we can see, leveraging the likelihood ratios trick, we are able to push the action probability out of the gradient, which allows us to **turns the expression into an expectation** of the product of score function and immediate reward across 2 dimension of state and value
- This basically says that in order to maximize the objective function of our policy, we need to adjust the parameter **in the direction of the score function times the reward**. So the more often an action that returns a high reward is observed, the more we prioritize doing better.
- One other note, the benefit of bringing the terms back to expectation, is where we can achieve a **model-free reinforcement learning** process. Since expectation can be approximated by **sampling experience**, we just need to look at some experienced sample and decide that using the mean of those sample can approximate the policy gradient.

This likelihood ratio trick is generalized to multi-step MDPs by the **policy gradient theorems**
- Here, we replace the instantaneous reward $r$ with the long-term action-value $Q^\pi(s,a)$
- And by just doing so, we get the policy gradient, which applies to start state objective, average reward and average value objective
**Policy Gradient Theorem**: For any differentiable policy $\pi_{\theta}(s,a)$, for any of the objective function $J=J_{1},J_{avR}, \displaystyle\frac{1}{1-\gamma}J_{avV}$, the policy gradient is
$$\nabla_{\theta}J(\theta)=\mathbb{E}_{\pi_{\theta}}[\nabla_{\theta}\log \pi_{\theta}(s,a)\textcolor{red}{Q^{\pi_{\theta}}(s,a)}]$$

That leads us to the Monte-Carlo Policy Gradient method, or *REINFORCE*
- It updates parameters using **stochastic gradient descent** and it uses the policy gradient theorem to plug in the return on an action starting from a state
- It uses the return $v_{t}$ (accumulated reward from now till the end of episode) as an unbiased sample of $Q^{\pi_{\theta}}(s_{t},a_{t})$. So at **each time step** t, the parameter update is policy gradient using that return
$$\Delta\theta_{t}=\alpha \nabla_{\theta}\log \pi_{\theta}(s,a)v_{t}$$
$$\begin{aligned}
&\textbf{REINFORCE}\\
&\text{Initialize }\theta \text{ arbitrarily} \\
&\textbf{for each episode }\{ s_{1},a_{1},r_{2},\dots s_{T-1},a_{T-1},r_{T}\} \textbf{ do} \\
&\quad \textbf{for } t=1\textbf{ to } T-1 \textbf{ do} \\
&\quad\quad \theta \leftarrow \theta+\alpha \nabla_{\theta}\log \pi_{\theta}(s,a)v_{t}\\
&\quad \textbf{end for} \\
&\textbf{end for}
\end{aligned}$$
As an example, puck world is where you have this puck on a board that is very sensitive to any action. 
- So you need to exert small **continuous force** on it. You want to move it towards a certain target. 
- Puck is rewarded for moving **closer** to target and target is reset every 30 second
- Using monte-carlo policy gradient, as oppose to value-based RL, achieve a pretty smoother learning curve
![[Screenshot 2025-07-27 at 17.27.15.png]]
- However, the time to converge is very long, possibly because of the high variance for using the return of the episode.
- The rest of the class is focus on mitigating that variance to achieve faster convergence
## Actor-Critic Policy Gradient
Now one problem with Monte-Carlo Policy Gradient is obviously its high variance using the actual return of the episode
- To mitigate this we introduce a **critic** to estimate the action-value to reduce variance
$$Q_{w}(s,a)\approx Q^{\pi_{\theta}}(s,a)$$
- In this **actor-critic** scheme we now maintain 2 sets of parameters
	- Actor: controls the policy, picking actions and decisions of what to do, parameterized by $\theta$
	- Critic: watching the actor, evaluating what it does, sort of giving the actors feedback on how good it’s doing by approximating the action-value, parameterized by $w$
- Actor-critic algorithm follow an approximate policy gradient
$$\begin{align}
\nabla_{\theta}J(\theta)&\approx \mathbb{E}_{\pi_{\theta}}[\nabla_{\pi_{\theta}}\log \pi_{\theta}(s,a) Q_{w}(s,a)] \\
\Delta \theta&=\alpha \nabla_{\pi_{\theta}}\log \pi_{\theta}(s,a)Q_{w}(s,a)
\end{align}$$
- As for estimating the action-value, this become a familiar problem, we have done using **value function approximation**. The only difference is now we’re not updating the value function to in turn update the policy. We’re only criticizing a separate **actor** and for that we can use Monte-Carlo, Temporal Difference, etc.

Action-Value Actor Critic (Q Actor-Critic)
$$\begin{aligned}
&\mathbf{function} \text{ QAC}\\
&\quad\text{Initialise }\theta,\sigma\\
&\quad\text{Sample }a\sim \pi_{\theta}\\
&\quad\textbf{for }\text{each step}\textbf{ do}\\
&\quad\quad\text{Sample reward }r=\mathcal{R}^s_{a}\text{; Sample transition }s'\sim \mathcal{P}_{s}^a\\
&\quad\quad\text{Sample action }a'\sim \pi_{\theta}(s',a')\\
&\quad\quad\delta \leftarrow r+\gamma Q_{w}(s',a')-Q_{w}(s,a)\\
&\quad\quad\theta\leftarrow\theta+\alpha \nabla_{\theta}\log \pi_{\theta}(s,a)Q_{w}(s,a)\\
&\quad\quad w\leftarrow w+\beta\delta \phi(s,a)\\
&\quad\quad a\leftarrow a';s\leftarrow s'\\
&\quad\textbf{end for}\\
&\textbf{end function}
\end{aligned}$$
Here:
- $\delta$ is the TD target, the difference between the approximated return based on new reward and old approximated return
- $\gamma$ is the discount factor for TD learning of critic function based on policy $\pi_{\theta}$
- $\alpha,\beta$ is the learning rate for stochastic gradient descent of the actor and the critic respectively
- The critic estimator is a simple linear combination between features and weights $\phi(s,a)^{\top}w$.
- We are following TD learning for the critic, so this is an online update since we don’t need the return but use the critic’s estimation directly, which update each step using TD error
- The critic update is simply the learning rate times the gradient of the objective function, which turns out to be TD error times the gradient of prediction. The gradient of prediction happens to be the features itself in this simple case
### Advantage Function Critic