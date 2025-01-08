For $k\in \mathbb{N}$, denote by $c_k$ the $k$'th command entered into the shell, by $d_k$ the directory from which $c_k$ is executed and by $n_k$ the number of commands which were executed since the last time $c_k$ was executed. I.e. if the shell history reads
<pre>
0. cd /home/myself/myrepo
1. git status
2. git add myfile
3. git status
</pre>
then $n_3=1$.

Bayesh predicts the $k$'th command by ranking all candidates according to $P(c_{k} | c_{k-1},d_{k},n_{k})$. According to Bayes theorem

$P(c_{k} | c_{k-1},d_{k},n_{k}) = \frac{P(n_{k} | c_k,c_{k-1},d_{k}) P(c_{k} | c_{k-1},d_{k})}{P(n_{k} | c_{k-1},d_{k})}$

So Bayesh ranks $c_k$ according to $P(n_{k} | c_k,c_{k-1},d_{k}) P(c_{k} | c_{k-1},d_{k})$. Two simple models are used to compute each of these contributions

### The model for $P(c_{k} | c_{k-1},d_{k})$ 
For every $k$ the triple $(c_{k},c_{k-1},d_{k})$ is recorded as a row in an sqlite database with a counter. The next time that event occurs, the counter is incremented by 1. Now $P(c_{k} | c_{k-1},d_{k})$ is just the counter associated with the triple $(c_{k},c_{k-1},d_{k})$, normalized so all the probabilities sum to 1.

### The model for $P(n_{k} | c_k,c_{k-1},d_{k})$
Requiring $1 \leq n_k \leq K$ for some $K>0$ (e.g. $k=10$) we can add another column to our sqlite db which records an array, called $a$ (as a json string) of length $K$. Initially $a_j=1, j=1,...,K$. When the event $(n_{k},c_k,c_{k-1},d_{k})$ is observed the $a$ in the row of $(c_k,c_{k-1},d_{k})$ is updated according to 

$a_{n_k} = a_{n_k} + 1$

With this model we get

$P(n_{k} | c_k,c_{k-1},d_{k}) = \frac{a_{n_k}}{\sum_j a_j}$

What we are doing here is actually Bayesian inference using a [Dirichlet distibution](https://en.wikipedia.org/wiki/Dirichlet_distribution) as the prior.