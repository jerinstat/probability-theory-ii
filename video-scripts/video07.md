# Video 7: Correlation Coefficient

*Module II · Cauchy-Schwarz Inequality, Limits of Correlation, Solved Problems*

Narration script, slide by slide.


## Title slide

Hello students. Covariance depends on the units of measurement. If we measure height in centimetres instead of metres, the covariance changes by a factor of one hundred. So we need a pure number. That is the correlation coefficient. Today: its definition, the Cauchy Schwarz inequality, why correlation lies between minus one and plus one, and solved problems.


## Correlation coefficient

The correlation coefficient between X and Y, rho X Y, is the covariance of X comma Y divided by the square root of variance of X into the square root of variance of Y. That is, Expectation of X Y minus Expectation of X Expectation of Y, divided by sigma X into sigma Y.

It is a pure number, the covariance of the standardised variables. And it is not affected by change of origin and scale, apart from the sign. The relation with covariance is simple: correlation is covariance divided by the two standard deviations. That is the three mark answer.


## Cauchy--Schwarz inequality

Now the Cauchy Schwarz inequality, a six mark question. For any two random variables X and Y, Expectation of X Y the whole square is less than or equal to Expectation of X square into Expectation of Y square.

Proof. The idea is beautiful. For every real number lambda, lambda X minus Y the whole square is non negative. So its Expectation is non negative. Expand: lambda square Expectation of X square, minus two lambda Expectation of X Y, plus Expectation of Y square, is greater than or equal to zero, for all lambda.

This is a quadratic in lambda which is never negative. So it cannot have two distinct real roots. Its discriminant, b square minus four a c, must be less than or equal to zero. That is four into Expectation of X Y the whole square, minus four Expectation of X square Expectation of Y square, less than or equal to zero. Which is exactly the inequality. Note: less than or equal to zero, not strictly negative.


## Limits of $\rho$

Now an important consequence. The correlation coefficient always lies between minus one and plus one.

Proof. Let U be X minus its Expectation, and W be Y minus its Expectation. Then the covariance is Expectation of U W, variance of X is Expectation of U square, and variance of Y is Expectation of W square. So rho square is Expectation of U W the whole square divided by Expectation of U square into Expectation of W square. By Cauchy Schwarz, this is less than or equal to one. So rho lies between minus one and one.

And rho is plus or minus one only when Y is a linear function of X, Y equal to a X plus b. Plus one if a is positive, minus one if a is negative.


## Problem 1: $f(x,y)=\frac{x+y}{21}$

Problem one. f of x comma y is equal to x plus y by twenty one, x equal to one, two, three and y equal to one, two. The marginals: f one of x is two x plus three by twenty one, and f two of y is six plus three y by twenty one.

Expectation of X is five plus fourteen plus twenty seven by twenty one, forty six by twenty one. Expectation of X square is one fourteen by twenty one, so variance of X is two seventy eight by four forty one. Similarly Expectation of Y is thirty three by twenty one, and variance of Y is one zero eight by four forty one. Work these out carefully.

Expectation of X Y is seventy two by twenty one. The covariance is seventy two by twenty one minus forty six into thirty three by four forty one, which is minus six by four forty one. So rho is minus six divided by the square root of two seventy eight into one zero eight, which is minus zero point zero three four six. A very weak negative correlation.


## Problem 2: $f(x,y)=2$, \ $0\le x\le y\le1$

Problem two, from the bank. f of x comma y is equal to two, on zero less than or equal to x less than or equal to y less than or equal to one. Marginals: f one of x is two into one minus x, and f two of y is two y. Expectation of X is one third, Expectation of X square is one sixth, so variance is one by eighteen. Expectation of Y is two third, Expectation of Y square is half, and variance of Y is also one by eighteen.

Expectation of X Y is the integral from zero to one, integral from zero to y, of two x y. Integrating over x, we get y cube, and the integral of y cube is one fourth. The covariance is one fourth minus one third into two third, that is one by thirty six.

So rho is one by thirty six divided by one by eighteen, which is half. A moderate positive correlation, as expected, because X is always less than Y.


## Problem 3: $f(x,y)=2-x-y$ on the unit square

Problem three. f of x comma y is equal to two minus x minus y on the unit square. f one of x is three by two minus x. Expectation of X is five by twelve, Expectation of X square is one fourth, so variance of X is eleven by one forty four. By symmetry, the same for Y.

Expectation of X Y works out to one sixth. Covariance is one sixth minus twenty five by one forty four, minus one by one forty four. So rho is minus one by eleven.


## Problem 4: three uncorrelated variables

Problem four. X, Y and Z are uncorrelated, with standard deviations five, twelve and nine. Find the correlation between U equal to X plus Y and V equal to Y plus Z.

Covariance of U comma V expands into four covariances. Three of them are zero, because the variables are uncorrelated. Only covariance of Y comma Y remains, which is variance of Y, one forty four. Variance of U is twenty five plus one forty four, one sixty nine. Variance of V is one forty four plus eighty one, two twenty five. So rho is one forty four divided by thirteen into fifteen, which is zero point seven three eight. The common part Y creates the correlation.


## Summary

Summary. Correlation is covariance divided by the product of standard deviations, a pure number. The Cauchy Schwarz inequality, proved with the discriminant of a quadratic. And from it, correlation lies between minus one and plus one, with the extremes only for a perfect linear relation.

Try this, a bank question. For f of x comma y is equal to x plus two y by eighteen, show that the correlation is minus one by two root three eighty five, about minus zero point zero two five five. In the next video, conditional expectation and conditional variance. Thank you.
