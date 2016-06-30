* [[What is the Gibbs sampling?|Gibbs-sampling#what-is-gibbs-sampling]]
* [[How to use it in Bayesian Networks?|Gibbs-sampling#how-to-use-it-in-bayesian-networks?]]
* [[How to use it with 2-dimensional distributions?|Gibbs-sampling#how-to-use-it-in-2-dimensional-distributions?]]

### What is the Gibbs sampling?

[Gibbs sampling on Wikipedia](https://en.wikipedia.org/wiki/Gibbs_sampling)

It's a method for generating a sample set from a given probability distribution with a dimension of **k**. Basically, we generating every coordinate separately by leaving it free, fixing other coordinates and counting probability of every possible resulting set (we can do that because we got **k**-dimensional probability function).

Every time we generating new coordinate, we substitute existing coordinate with the new one.

### How to use it in Bayesian Networks?

[PDF in russian](https://github.com/anotherbugmaster/stuff-i-learned/blob/master/Machine-Learning/Gibbs%20Sampling%20(Bayesian%20Networks).pdf)

### How to use it with 2-dimensional distributions?

[PDF in russian](https://github.com/anotherbugmaster/stuff-i-learned/blob/master/Machine-Learning/Gibbs%20sampling%20(2-dimensional%20distibutions).pdf)