# Video 10: Beta Distribution of the Second Kind

*Module III · Definition, Mean and Variance, with Derivations*

Narration script, slide by slide.


## Title slide

Hello students. In the beta video you saw the beta distribution of the first kind, on the interval zero to one. The question bank also asks you to derive the mean and the variance of the beta distribution of the second kind. So in this short video we do exactly that, step by step.


## Recall: the beta function

First recall the beta function. B of m comma n is the integral from zero to one of x raise to m minus one into one minus x the whole raise to n minus one, d x. And it is equal to gamma m into gamma n by gamma m plus n.

And the second form, which we need today. B of m comma n is also equal to the integral from zero to infinity of x raise to m minus one, divided by one plus x the whole raise to m plus n. You can get it by putting x equal to y by one plus y in the first form. Keep this formula in front of you.

And the basic property of the gamma function: gamma of p plus one is p into gamma p.


## Definition

The definition, a three mark question. X has a beta distribution of the second kind with parameters m and n, both positive, if f of x is equal to one by B of m comma n, into x raise to m minus one by one plus x the whole raise to m plus n, for x from zero to infinity. We write X follows beta two m comma n.


## Total probability

By the second form of the beta function, the total probability is one by B m n into B m n, which is one. Note the difference from the first kind. The first kind lives on zero to one. The second kind lives on zero to infinity.


## The $r$-th raw moment

The key step is the r th raw moment. Expectation of X raise to r is one by B m n, into the integral from zero to infinity of x raise to m plus r minus one, divided by one plus x the whole raise to m plus n.

Here is the trick. Write m plus n as m plus r, plus n minus r. Then the integrand is x raise to m plus r minus one, by one plus x the whole raise to m plus r plus n minus r. This is exactly the second form of the beta function, with parameters m plus r and n minus r. We need n minus r to be positive.

So Expectation of X raise to r is B of m plus r comma n minus r, divided by B of m comma n. Write both in terms of gamma functions. The gamma of m plus n cancels. We get gamma m plus r into gamma n minus r, by gamma m into gamma n. Valid for r less than n.


## Mean

Now the mean. Put r equal to one. We need n greater than one. Expectation of X is gamma m plus one into gamma n minus one, by gamma m into gamma n.

Use the gamma property. Gamma m plus one is m into gamma m. And gamma n is n minus one into gamma n minus one. Substitute.

Gamma m cancels and gamma n minus one cancels. So the mean is m by n minus one, for n greater than one.


## Variance

For the variance, put r equal to two, with n greater than two. Expectation of X square is gamma m plus two into gamma n minus two, by gamma m into gamma n. Gamma m plus two is m plus one into m into gamma m. And gamma n is n minus one into n minus two into gamma n minus two. So Expectation of X square is m into m plus one, by n minus one into n minus two.

The variance is Expectation of X square minus the square of the mean. m into m plus one by n minus one into n minus two, minus m square by n minus one the whole square. Take the common denominator, n minus one the whole square into n minus two. The numerator is m into, m plus one into n minus one, minus m into n minus two.

Expand the bracket. m n minus m plus n minus one, minus m n plus two m. The m n terms cancel, and we get m plus n minus one. So the variance is m into m plus n minus one, divided by n minus one the whole square into n minus two, for n greater than two.


## Remarks and an example

Two remarks. The moments exist only for r less than n, because the density has a long right tail. So the beta distribution of the second kind has no moment generating function. And if X is beta two m comma n, then X by one plus X is beta one m comma n. That connects the two kinds.

Example. X follows beta two with m equal to three and n equal to four. The mean is three by four minus one, that is one. The variance is three into three plus four minus one, that is eighteen, divided by three square into two, also eighteen. So the variance is one.


## Summary

To summarise. The density, the r th raw moment through the second form of the beta function, the mean m by n minus one, and the variance m into m plus n minus one by n minus one the whole square into n minus two.

Try this. Find the mean and variance of beta two with m equal to two and n equal to five. The answers are half and one fourth. In the next video, order statistics. Thank you.
