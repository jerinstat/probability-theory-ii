# Video 13: Practicum with R, Part 2

*Practicum · Probability Distributions, Distribution Functions and Probabilities*

Narration script, slide by slide.


## Title slide

Hello students. This is the second practicum video. Today we do units three to eight of the practicum in R. Obtaining and plotting probability distributions, obtaining and plotting distribution functions, and finding discrete and continuous probabilities. And at the end, one additional problem on a bivariate distribution.


## Four functions for every distribution

In R, every standard distribution has four functions, named by a prefix and the distribution's name. d gives the p m f or the p d f. p gives the distribution function. q gives the quantile. And r gives random numbers.

The names: binom for binomial, geom for geometric, nbinom for negative binomial, hyper for hypergeometric, unif for rectangular, gamma, and beta. So d binom is the binomial p m f, p gamma is the gamma distribution function, and so on.

One caution. In R, the geometric and negative binomial count failures, the same form as in our theory. If a problem counts trials, subtract. The first success on trial y is d geom of y minus one.


## Unit 3: obtain the probability distribution

Unit three. Obtain the probability distribution of the binomial with n equal to six and p equal to zero point three. x is zero to six, px is d binom of x with size six and prob zero point three. We put them in a data frame and round.

Here is the distribution, and the total is one. Write this table in your record.


## A hypergeometric distribution

Another example, the hypergeometric. Ten red and five blue balls, three drawn. In d hyper, m is the number of red, n is the number of blue, and k is the number drawn.

The probabilities for zero, one, two and three red. Look at x equal to two: zero point four nine four five, which is forty five by ninety one, our answer in the theory video.


## Unit 4: plot the probability distribution

Unit four. A discrete distribution is plotted with vertical lines, type equal to h. Here, the binomial with n ten and p zero point three on the left, and the geometric with p zero point three on the right. The geometric probabilities keep decreasing, so its mode is zero.


## Probability curves

Continuous densities are drawn with the function curve. On the left, gamma densities with shape one, two and four. Shape one is the exponential, and as the shape increases the curve moves right and becomes more symmetric. On the right, beta densities. Skewed right when m is less than n, symmetric when m equals n, skewed left when m is greater than n. This is course outcome six, locating probability curves using R.


## Unit 5: obtain the distribution function

Unit five, the distribution function. For a discrete distribution, F is the running total, cumsum of the probabilities, or directly the p function. Here p binom for the binomial and p nbinom for the negative binomial with k two and p half.

The two distribution functions. Notice that they increase towards one.


## Unit 6: plot the distribution function

Unit six, plotting the distribution function. A discrete distribution function is a step function, drawn with stepfun. A continuous one is a smooth S shaped curve rising from zero to one, drawn with curve and the p function.


## Unit 7: a discrete probability

Unit seven, discrete probabilities. Let us verify our theory answers. a: passing on the fourth attempt with p zero point two five, that is three failures, d geom of three. b: fifth success on the eighth trial, three failures before the fifth success, d nbinom. c and d: the two hypergeometric problems.

Zero point one zero five five, zero point zero seven seven four, zero point four nine four five, and zero point three five two two. Exactly the answers we got by hand.


## Unit 8: a continuous probability

Unit eight, continuous probabilities. a: P of mod X less than one for the uniform on minus two to two. b: P of X less than half for beta two comma three. c: P of one less than X less than two for gamma with rate two and shape three. d: the largest of five uniform observations less than zero point eight, F raise to five.

Half, zero point six eight seven five, which is eleven by sixteen, then the gamma probability, and zero point three two seven seven for the order statistic. Again matching our hand calculations.


## Additional problem: a bivariate distribution

The additional problem, linking the practicum to Modules One and Two. The joint p m f x plus two y by eighteen. outer builds the joint table. rowSums and colSums give the marginals. Then Expectation of X, Expectation of Y, Expectation of X Y, the covariance and the correlation.

Covariance minus zero point zero zero six two, that is minus one by one sixty two, and correlation minus zero point zero two five five. The same as in our Module Two video.


## Summary

To summarise. Four functions, d, p, q and r, with the distribution name. Plot with type h, curve and stepfun. Remember the failures form for geometric and negative binomial. And in your record, aim, code, output and interpretation.

Try this. Using d nbinom, find the probability that the third success occurs on the sixth trial when p is half, and check it with the formula. That completes the practicum videos. All the best for your practical examination. Thank you.
