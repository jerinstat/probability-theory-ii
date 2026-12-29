# Video 11: Order Statistics

*Module III · Definition, Distribution Function of a Single Order Statistic, Examples*

Narration script, slide by slide.


## Title slide

Hello students. The last topic of Module Three is order statistics. When we arrange a sample in increasing order, the smallest value, the largest value, the median, all become random variables. Today we define order statistics, find the distribution function of a single order statistic, and do examples.


## Definition

Let X one, X two, up to X n be a random sample of size n from a continuous distribution with p d f f of x and distribution function capital F of x. Independent, each with the same distribution. Now arrange the observed values in increasing order. X bracket one, less than or equal to X bracket two, and so on up to X bracket n.

Definition, a three mark question. X bracket r, the r th smallest value in the sample, is called the r th order statistic, for r from one to n. In particular, X bracket one is the minimum, the smallest observation, and X bracket n is the maximum, the largest observation.


## Why order statistics?

The order statistics are random variables, because they change from sample to sample. And many common statistics are built from them. The sample range is X n minus X one. The sample median, for odd n equal to two k plus one, is X bracket k plus one. And in reliability, a series system fails when its first component fails, so its life is the minimum. A parallel system works till the last one fails, so its life is the maximum.


## Example

A small example. A sample of five gives seven point two, three point one, five point six, nine point zero and four point four.

Arrange them. X bracket one is three point one, X bracket two is four point four, X bracket three is five point six, which is the median, X bracket four is seven point two, and X bracket five is nine point zero. The range is nine minus three point one, five point nine. Simple.


## Distribution function of $X_{(r)}$

Now the main result. The distribution function of the r th order statistic. F r of x, that is P of X bracket r less than or equal to x, is equal to the summation over j equals to r to n, of n C j into F of x the whole raise to j, into one minus F of x the whole raise to n minus j.

The proof is very nice, using the binomial. Fix a point x. Each observation is either less than or equal to x, with probability F of x, or greater than x, with probability one minus F of x, independently of the others. So N x, the number of observations less than or equal to x, is a binomial variable with parameters n and F of x.

Now the key idea. The r th smallest value is less than or equal to x exactly when at least r of the observations are less than or equal to x. Think about it. So F r of x is P of N x greater than or equal to r, which is the binomial sum from j equal to r to n. That proves it.


## Largest and smallest

Two special cases. The largest, r equal to n. Only the term j equal to n remains. So F n of x is F of x the whole raise to n. Directly: the maximum is less than or equal to x if and only if all n observations are less than or equal to x. Differentiating, the p d f is n into F of x the whole raise to n minus one into f of x.

The smallest, r equal to one. The sum from one to n is one minus the term with j equal to zero. So F one of x is one minus, one minus F of x the whole raise to n. Directly: the minimum is greater than x if and only if all the observations are greater than x. The p d f is n into one minus F of x the whole raise to n minus one into f of x.

And in general, the p d f of the r th order statistic is n factorial by r minus one factorial into n minus r factorial, into F raise to r minus one, into one minus F raise to n minus r, into f of x. Meaning: r minus one observations below x, one at x, and n minus r above x.


## Example 1: sample from $U(0,1)$

Example one. A sample of n from the rectangular distribution on zero to one. f is one and F of x is x. The largest has p d f n x raise to n minus one, and its mean is the integral of n x raise to n, which is n by n plus one. The smallest has p d f n into one minus x raise to n minus one, and its mean is one by n plus one.

In general, the r th order statistic from the uniform is a beta distribution of the first kind, with parameters r and n minus r plus one, and its mean is r by n plus one. On average, the n order statistics divide the interval into n plus one equal parts. Beautiful result.


## Example 2: numerical

Example two. A sample of five from the uniform on zero to one. The probability that the largest is less than zero point eight is zero point eight raise to five, which is zero point three two seven seven. The probability that the smallest exceeds zero point two is one minus zero point two, the whole raise to five, again zero point three two seven seven.

And for a sample of three, the median is X bracket two. P of X two less than or equal to half is three C two into half cube plus three C three into half cube, which is four by eight, half, as expected by symmetry. Its p d f is three factorial into x into one minus x, that is six x into one minus x.


## Example 3: a series system

Example three. A series system has three independent components, each with an exponential lifetime of mean one hundred hours. So one minus F of x is e raise to minus x by one hundred.

The system fails when the first component fails, so its life is the minimum. P of X one greater than x is e raise to minus x by hundred, the whole raise to three, which is e raise to minus three x by hundred. So the minimum is again exponential, with mean one hundred by three hours. The probability that the system survives fifty hours is e raise to minus one point five, zero point two two three one.


## Summary of Module III

To summarise. X bracket r is the r th smallest value in a sample of n. The distribution function is a binomial tail sum. The maximum has distribution function F raise to n, and the minimum has one minus, one minus F the whole raise to n.

Try this. A sample of four from the uniform on zero to two. Find the probability that the largest exceeds one point five. The answer is one minus zero point seven five raise to four, zero point six eight three six. That completes Module Three. Thank you.
