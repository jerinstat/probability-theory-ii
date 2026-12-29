# Video 2: The Joint Distribution Function

*Module I · Definition, Properties and Problems*

Narration script, slide by slide.


## Title slide

Hello students. In the last video we saw the joint probability mass function and the joint probability density function. Today we will see the joint distribution function of two random variables, its properties, and how to use it in problems. Okay? Let us start.


## Recall: one variable

First recall. For one random variable X, the distribution function F of x is equal to P of X less than or equal to x. It is the total probability up to the point x.

And we know its properties. It lies between zero and one, it is non decreasing, F of minus infinity is equal to zero, and F of plus infinity is equal to one. Now we extend exactly this idea to two variables.


## Definition

The joint distribution function of X comma Y is F of x comma y is equal to P of X less than or equal to x, and Y less than or equal to y. Both conditions together. This is defined for every x and every y.

In the discrete case, F of x comma y is the summation over u less than or equal to x, summation over v less than or equal to y, of f of u comma v. That means, add all the probabilities in the lower left corner of the table, up to x and up to y.

In the continuous case, it is the integral from minus infinity to y, integral from minus infinity to x, of f of u comma v d u d v. Again, the total probability in the lower left region, the quadrant below and to the left of the point x comma y.


## Properties of $F(x,y)$

Now the properties. This is a six mark question, define the joint distribution function and state its properties, so learn them well. One. F of plus infinity comma plus infinity is equal to one. Two. F of minus infinity comma y is equal to zero, and F of x comma minus infinity is equal to zero. Three. F of x comma y lies between zero and one. Four. F is non decreasing in each argument.

Five. This one is important. F of x comma plus infinity is equal to F X of x, the distribution function of X alone. Why? Because Y less than or equal to infinity is always true. So the condition on Y disappears. Similarly F of plus infinity comma y is the distribution function of Y.

Six. The probability of a rectangle. P of a less than X less than or equal to b, c less than Y less than or equal to d, is equal to F of b comma d, minus F of a comma d, minus F of b comma c, plus F of a comma c. We will see why in the next slide.

Seven. In the continuous case, the joint p d f is the second order mixed partial derivative of F, del square F by del x del y. Eight. X and Y are independent if and only if F of x comma y is equal to F X of x into F Y of y for all x and y.


## Why property 6?

Why does property six hold? Look at the picture. We want the probability of the shaded rectangle, X between a and b, Y between c and d.

F of b comma d gives everything below and to the left of the corner b comma d. From this, remove the strip X less than or equal to a, that is F of a comma d. Also remove the strip Y less than or equal to c, that is F of b comma c. But the small corner, X less than or equal to a and Y less than or equal to c, is removed twice. So we add F of a comma c back once. That is the formula. Understand it with the picture, then you need not memorise it.


## Problem 1

Let us do a problem. f of x comma y is equal to four x y, on the unit square. Find the joint distribution function, and use it to find the probability that X lies between half and one, and Y lies between zero and half.

For x and y inside the unit square, F of x comma y is the integral from zero to y, integral from zero to x, of four u v d u d v. Integrating with respect to u, four u gives two u square, so we get two x square v. Then integrating with respect to v from zero to y, we get x square y square. So F of x comma y is equal to x square into y square.

But F is defined everywhere, so write it fully. If x or y is less than or equal to zero, F is zero. Inside the square, x square y square. If x is inside but y is greater than or equal to one, the condition on Y is always true, so F is x square. Similarly, y square when x is greater than or equal to one. And when both are beyond one, F is equal to one.


## Problem 1 (continued)

Check it. Differentiate x square y square with respect to x and then y. We get four x y, which is our f of x comma y. Correct. And F of x comma infinity is x square, which is the distribution function of X.

Now use property six, with a equal to half, b equal to one, c equal to zero, d equal to half. It is F of one comma half, minus F of half comma half, minus F of one comma zero, plus F of half comma zero.

F of one comma half is one square into half square, that is one by four. F of half comma half is one by four into one by four, one by sixteen. The other two are zero, because y is zero. So the answer is one by four minus one by sixteen, that is three by sixteen.


## Problem 2: a discrete case

Now a discrete case. Take the coin example from the last video. X is the number of heads in three tosses, Y the number of tails in the last two. This is the joint p m f.

Find F of one comma one. That is P of X less than or equal to one and Y less than or equal to one. Add the cells with x equal to zero or one and y equal to zero or one. Zero plus zero plus zero plus two by eight. So F of one comma one is one by four.

F of two comma one. Add also the row x equal to two, for y equal to zero and one. Two by eight plus one by eight plus two by eight, that is five by eight. In the discrete case, just add the lower left block of the table. Simple.


## Summary

To summarise. The joint distribution function is F of x comma y is equal to P of X less than or equal to x and Y less than or equal to y. F of infinity comma infinity is one, F with minus infinity in any place is zero, and it is non decreasing. Putting infinity in one place gives the distribution function of the other variable. The rectangle formula, and the p d f is the mixed partial derivative.

Try this. For the same density four x y, find P of X less than or equal to half and Y less than or equal to half. The answer is one by sixteen. In the next video, marginal and conditional distributions. Thank you.
