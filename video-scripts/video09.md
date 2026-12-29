# Video 9: Negative Binomial and Hypergeometric Distributions

*Module III · Definitions, MGF, Mean, Variance and Problems*

Narration script, slide by slide.


## Title slide

Hello students. Welcome to Module Three, standard distributions. The discrete uniform and the geometric distributions you have in the earlier videos. Today we take two more discrete distributions, the negative binomial and the hypergeometric. For each: the definition, the mean and variance, the moment generating function where it exists, and problems from the question bank.


## Negative binomial: the set-up

The set up. We have independent Bernoulli trials, probability of success p, and q is one minus p. We continue until the k th success, where k is a fixed positive integer. Let X be the number of failures before the k th success.

For X equal to x, the last trial, that is the x plus k th trial, must be a success. And the first x plus k minus one trials must contain exactly k minus one successes and x failures, in any order. So the probability is x plus k minus one C k minus one, into p raise to k minus one, into q raise to x, into p. That is x plus k minus one C x into p raise to k into q raise to x.


## Definition

So the definition, a three mark question. X has a negative binomial distribution with parameters k and p if f of x is equal to x plus k minus one C x, into p raise to k, into q raise to x, for x equal to zero, one, two, and so on.

Why is it called negative binomial? Because x plus k minus one C x is equal to minus one raise to x into minus k C x. So f of x is minus k C x into p raise to k into minus q raise to x, which is a term in the expansion of p raise to k into one minus q the whole raise to minus k. A binomial with a negative index! And this also shows the total is p raise to k into p raise to minus k, which is one.


## Special case $k=1$

Put k equal to one. We get q raise to x into p. The geometric distribution. So the geometric is the waiting time for the first success, and the negative binomial is the waiting time for the k th success.


## MGF of the negative binomial

Now the moment generating function. M X of t is equal to the summation over x equals to zero to infinity, e raise to t x into x plus k minus one C x into p raise to k into q raise to x. Take p raise to k outside. Inside we get the summation of x plus k minus one C x into q e raise to t, the whole raise to x.

Use the expansion: the summation of x plus k minus one C x into a raise to x is equal to one minus a, the whole raise to minus k. With a equal to q e raise to t, the MGF is p raise to k into one minus q e raise to t, the whole raise to minus k. That is, p by one minus q e raise to t, the whole raise to k. Write this MGF in the exam. It is asked directly.


## Mean and variance

Mean. Differentiate the MGF. M X dash of t is k into p raise to k into one minus q e raise to t, the whole raise to minus k minus one, into q e raise to t. Put t equal to zero. One minus q is p. So we get k into p raise to k into q into p raise to minus k minus one, which is k q by p.

Differentiate once more and put t equal to zero. Expectation of X square is k q by p plus k into k plus one into q square by p square. Subtract the square of the mean, k square q square by p square. The variance is k q by p plus k q square by p square, which is k q into p plus q by p square, that is k q by p square.

So the mean is k q by p and the variance is k q by p square. The variance is greater than the mean. An easy way to remember: X is the sum of k independent geometric variables, so everything is k times the geometric result, and the MGF is the k th power.


## The trial form, and comparison

If instead Y counts the number of trials needed for the k th success, then Y is X plus k. P of Y equal to y is y minus one C k minus one into p raise to k into q raise to y minus k, and the mean is k by p. Read the question carefully: failures or trials.

Now compare the geometric and the negative binomial. This is asked twice in the bank. The geometric counts failures before the first success, the negative binomial before the k th. Their p m f, mean, variance and MGF are in the table. The geometric is the special case k equal to one, and the negative binomial is the sum of k geometrics. And the geometric has the lack of memory property, but the negative binomial does not.


## Problem: 5th success on the 8th trial

A bank problem. If the probability of success in each trial is zero point four, find the probability that the fifth success occurs on the eighth trial.

Eight trials with five successes means three failures before the fifth success. So k is five and x is three. The probability is seven C three into zero point four raise to five into zero point six raise to three. Seven C three is thirty five, zero point four raise to five is zero point zero one zero two four, and zero point six cube is zero point two one six. Multiply: zero point zero seven seven four.


## Hypergeometric: the set-up

Now the hypergeometric distribution. A lot contains N items. M of them are of one kind, call them successes, say defective, and N minus M are of the other kind. We draw a sample of n items without replacement. Let X be the number of successes in the sample.

The x successes can be chosen in M C x ways, and the remaining n minus x items in N minus M C n minus x ways, out of N C n equally likely samples. So f of x is M C x into N minus M C n minus x, divided by N C n, for x from zero up to the minimum of n and M. That is the definition and the p m f.

The probabilities add to one by Vandermonde's identity. Choosing n out of N is the same as choosing x from the M and the rest from the N minus M, summed over all x.


## Mean of the hypergeometric

Now derive the mean, as the bank asks. Use the identity x into M C x is equal to M into M minus one C x minus one. Then Expectation of X is M by N C n, into the summation of M minus one C x minus one into N minus M C n minus x.

By Vandermonde again, this sum is N minus one C n minus one. And N minus one C n minus one divided by N C n is n by N. So Expectation of X is n M by N. With p equal to M by N, this is n p, the same as the binomial.


## Variance of the hypergeometric

For the variance, use x into x minus one into M C x is equal to M into M minus one into M minus two C x minus two. The same steps give Expectation of X into X minus one is equal to n into n minus one into M into M minus one, by N into N minus one.

Then the variance is Expectation of X into X minus one, plus Expectation of X, minus Expectation of X the whole square. Take n M by N outside, and simplify the bracket.

After simplification, the variance is n M into N minus M into N minus n, divided by N square into N minus one. In terms of p, it is n p q into N minus n by N minus one. Smaller than the binomial variance n p q. The factor N minus n by N minus one is called the finite population correction. And note: the hypergeometric has no simple MGF, so we find its moments directly like this.


## Problems

Problems from the bank. Problem one. A box contains ten red and five blue balls. Three are drawn without replacement. Find the probability that exactly two are red. It is ten C two into five C one by fifteen C three. Forty five into five is two twenty five, by four fifty five, which is forty five by ninety one, zero point four nine four five.

Problem two. A batch of twenty items has six defective. A sample of five is taken without replacement. The probability of exactly two defective is six C two into fourteen C three by twenty C five. Fifteen into three sixty four by fifteen thousand five hundred and four, which is zero point three five two two.

And the mean number of defectives is five into six by twenty, one point five. The variance is five into zero point three into zero point seven into fifteen by nineteen, which is zero point eight two eight nine.


## Summary

To summarise. Negative binomial: the p m f, the MGF p by one minus q e raise to t the whole raise to k, mean k q by p and variance k q by p square. Hypergeometric: the p m f with three combinations, mean n M by N, and variance n p q into the finite population correction. And the geometric is the negative binomial with k equal to one.

Try this. A marksman hits a target with probability zero point eight. Find the mean and variance of the number of misses before his fourth hit. The answers are one and one point two five. Thank you.
