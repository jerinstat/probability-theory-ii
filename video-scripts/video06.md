# Video 6: Covariance

*Module II · Definition, Properties, and Uncorrelated versus Independent*

Narration script, slide by slide.


## Title slide

Hello students. In the last video we saw that variance of X plus Y has an extra term, two into covariance. Today we study this covariance. Its definition, a working formula, its properties with proofs, and an important result: independent variables are uncorrelated, but uncorrelated variables need not be independent.


## Definition

The covariance between X and Y is the Expectation of X minus Expectation of X, into Y minus Expectation of Y. The Expectation of the product of the two deviations.

Expand the product. X Y, minus X into Expectation of Y, minus Y into Expectation of X, plus Expectation of X into Expectation of Y. Take Expectation term by term. We get Expectation of X Y, minus Expectation of X Expectation of Y, minus Expectation of Y Expectation of X, plus Expectation of X Expectation of Y. Two terms cancel.

So the working formula: covariance of X comma Y is equal to Expectation of X Y minus Expectation of X into Expectation of Y. In problems, always use this formula.

Meaning. A positive covariance means large values of X tend to go with large values of Y. A negative covariance means large values of X go with small values of Y.


## Properties of covariance

Now the properties. Each of these is a separate six mark question in the bank, so learn the proofs. One. Covariance of X comma X is variance of X. Two. Covariance is symmetric. Three. Covariance of X comma minus Y is minus covariance of X comma Y. Four. Covariance of X plus a comma Y plus b is covariance of X comma Y. A change of origin has no effect.

Five. Covariance of a X comma b Y is a b into covariance of X comma Y. A change of scale does affect it. Six. Combining both, covariance of a X plus b comma c Y plus d is a c covariance. Seven. If X and Y are independent, the covariance is zero.


## Proofs

Proofs. Write mu X for Expectation of X and mu Y for Expectation of Y. Property one. Covariance of X comma X is the Expectation of X minus mu X into X minus mu X, which is Expectation of X minus mu X the whole square. That is exactly the variance of X.

Property three. Expectation of minus Y is minus mu Y. So covariance of X comma minus Y is the Expectation of X minus mu X into minus Y plus mu Y. Take the minus sign out. We get minus the Expectation of X minus mu X into Y minus mu Y, that is minus covariance of X comma Y.

Property four. Expectation of X plus a is mu X plus a. So X plus a minus its Expectation is just X minus mu X. The constant a cancels. Similarly for Y plus b. So the deviations are unchanged, and the covariance is unchanged.

Property five. a X minus Expectation of a X is a into X minus mu X. And b Y minus its Expectation is b into Y minus mu Y. Multiply and take Expectation. The constants a b come out. So covariance of a X comma b Y is a b covariance of X comma Y.

Property seven. If X and Y are independent, by the multiplication theorem Expectation of X Y is Expectation of X into Expectation of Y. So the covariance, which is the difference, is zero.


## Uncorrelated variables

Now, the definition. X and Y are said to be uncorrelated if the covariance of X comma Y is zero, that is, if Expectation of X Y is equal to Expectation of X into Expectation of Y. This is the condition asked in the three mark question.

And the theorem. Independent variables are uncorrelated. But the converse is not true. Uncorrelated variables need not be independent. This is a six mark question. The first part we just proved. For the converse, one counter example is enough.


## The converse is not true: a counter example

Counter example. Let X have the p d f half, between minus one and one, and let Y be X square. Y is completely determined by X, so certainly they are dependent. Now Expectation of X is the integral from minus one to one of x by two, which is zero, an odd function. Expectation of X Y is Expectation of X cube, the integral of x cube by two, again an odd function, so zero. So the covariance is zero minus zero into Expectation of Y, which is zero. Uncorrelated, but dependent!

The lesson. Covariance measures only linear relationship. Here Y equal to X square is a perfect relationship, but not linear, and the covariance completely misses it.


## Problem 1: covariance from a table

Problem one. The joint p m f is given at six points. Find the covariance.

Marginals. X equal to zero has one by twelve plus two by twelve plus three by twelve, half. X equal to one also half. For Y: five by twelve, three by twelve and four by twelve. Expectation of X is half. Expectation of Y is three by twelve plus eight by twelve, eleven by twelve. Expectation of X Y: only the cells with x equal to one and y not zero count. One by twelve plus two into one by twelve, three by twelve, one by four.

Covariance is one by four minus half into eleven by twelve, that is six by twenty four minus eleven by twenty four, minus five by twenty four. Negative covariance.


## Problem 2: zero covariance, yet dependent

Problem two. Here is a joint table with X taking zero, three and nine, and Y taking two, four and six. The marginals of X are half, one third, one sixth, and of Y one fourth, half, one fourth.

Expectation of X is zero into half, plus three into one third, plus nine into one sixth, which is five by two. Careful, the first value is zero, not one. Expectation of Y is four. Expectation of X Y: the column x equal to zero contributes nothing. Column three gives four, column nine gives six. So ten.

Covariance is ten minus five by two into four, which is zero. But check independence at three comma two. f of three comma two is one by twenty four, while f one of three into f two of two is one third into one fourth, one by twelve. Not equal. So again, uncorrelated but not independent. A nice discrete example of the theorem.


## Summary

Summary. Covariance is Expectation of X Y minus Expectation of X into Expectation of Y. Covariance of X comma X is variance of X, covariance with minus Y changes sign, origin has no effect, scale multiplies by a b. Independent implies uncorrelated, but not conversely. Remember the example Y equal to X square.

Try this. For f of x comma y is equal to two minus x minus y on the unit square, show that the covariance is minus one by one forty four. In the next video, the correlation coefficient and the Cauchy Schwarz inequality. Thank you.
