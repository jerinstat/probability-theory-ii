# Video 8: Conditional Expectation and Conditional Variance

*Module II · Definitions, Two Key Theorems and Solved Problems*

Narration script, slide by slide.


## Title slide

Hello students. This is the last video of Module Two, and this unit carries the most hours in the module. Conditional expectation and conditional variance. Today: the definitions, what we mean by regression, two key theorems, Expectation of the conditional expectation, and the variance decomposition, and then problems from the question bank.


## Conditional expectation

The conditional expectation, or conditional mean, of X given Y equal to y is simply the mean of the conditional distribution of X given Y equal to y. In the discrete case, the summation over x of x into f of x given y. In the continuous case, the integral of x into f of x given y d x.

Similarly, Expectation of Y given X equal to x. And for any function g, Expectation of g of X given Y equal to y is the summation of g of x into f of x given y. Same rule, just use the conditional distribution in place of the ordinary one.


## Regression

Note: for each y, Expectation of X given Y equal to y is a number. As y changes, it changes. So it is a function of y. This function is called the regression of X on Y, and its graph is the regression curve. That is the meaning of regression.


## Conditional variance

The conditional variance of X given Y equal to y is the variance of the conditional distribution. Working formula: Expectation of X square given y, minus the square of Expectation of X given y. Exactly like the ordinary variance.

A three mark question: what is the conditional expectation if X and Y are independent? If they are independent, f of x given y is just f one of x. So Expectation of X given Y equal to y is simply Expectation of X, and the conditional variance is just the variance. Knowing Y tells nothing about X.


## Theorem 1: \ $E[E(X\mid Y)]=E(X)$

Now Theorem one. For any two random variables, Expectation of the conditional expectation of X given Y is equal to Expectation of X. A six mark question.

Proof. Expectation of X given Y equal to y is the integral of x into f of x comma y by f two of y, d x. This is a function of y. Now take its Expectation with respect to Y, that is, multiply by f two of y and integrate over y.

The f two of y cancels. We get the double integral of x f of x comma y. Integrate over y first, which gives f one of x. So we get the integral of x f one of x d x, which is Expectation of X. Done. In words: the average of the conditional averages is the overall average.


## Theorem 2: variance decomposition

Theorem two. Variance of X is equal to Expectation of the conditional variance, plus the variance of the conditional expectation. Also a six mark question.

Proof. Conditional variance is Expectation of X square given Y minus the square of Expectation of X given Y. Take Expectation. By Theorem one applied to X square, the first term becomes Expectation of X square. So Expectation of V of X given Y is Expectation of X square minus Expectation of the square of Expectation of X given Y.

Next, the variance of Expectation of X given Y. It is the Expectation of its square, minus the square of its Expectation. And its Expectation, by Theorem one, is Expectation of X. So it is Expectation of the square of Expectation of X given Y, minus Expectation of X the whole square.

Add the two lines. The middle terms cancel, and we get Expectation of X square minus Expectation of X the whole square, which is variance of X. Proved. The total variance is the average variance within, plus the variance between the conditional means.


## Problem 1: discrete

Now problems. Problem one, from the bank. f of x comma y is equal to x plus two y by eighteen. Find the conditional variance of X given Y equal to two, and of Y given X equal to one.

From Module One, f of x given Y equal to two is x plus four by eleven, five by eleven and six by eleven. The conditional mean is one into five by eleven plus two into six by eleven, seventeen by eleven. Expectation of X square given Y equal to two is five by eleven plus four into six by eleven, twenty nine by eleven. So the conditional variance is twenty nine by eleven minus seventeen by eleven the whole square, which is thirty by one twenty one.

Similarly f of y given X equal to one is one plus two y by eight, three by eight and five by eight. The mean is thirteen by eight, Expectation of Y square is twenty three by eight, and the variance is twenty three by eight minus one sixty nine by sixty four, which is fifteen by sixty four.


## Problem 2: $f(x,y)=2$, \ $0\le x\le y\le 1$

Problem two. f of x comma y is equal to two on the triangle. f two of y is two y. So f of x given y is two by two y, one by y, for x between zero and y. Given Y equal to y, X is uniform on zero to y.

Conditional mean: integral of x by y from zero to y, which is y by two. Expectation of X square given y is y square by three. So the conditional variance is y square by three minus y square by four, that is y square by twelve.

Let us verify Theorem two here. Expectation of Y square is half, so Expectation of Y square by twelve is one by twenty four. Variance of Y by two is one fourth of variance of Y, one fourth into one by eighteen, one by seventy two. Adding, three by seventy two plus one by seventy two is one by eighteen, which is exactly the variance of X we found in the last video. Beautiful.


## Problem 3: $f(x,y)=8xy$, \ $0<x<y<1$

Problem three, from the bank. f of x comma y is equal to eight x y on the triangle. Find Expectation of X Y given X equal to x. From Module One, f of y given x is two y by one minus x square. So Expectation of Y given x is the integral from x to one of two y square by one minus x square, which is two into one minus x cube, by three into one minus x square. Cancel one minus x: two into one plus x plus x square, by three into one plus x.

Now the trick. Given X equal to x, X is just the constant x. So it comes outside. Expectation of X Y given X equal to x is x into Expectation of Y given x, that is two x into one plus x plus x square, by three into one plus x.


## Problem 4: $f(x,y)=\frac34x$, \ $0<x<y<2$

Problem four. f of x comma y is three x by four, for zero less than x less than y less than two. f one of x is three x by four into two minus x, and f two of y is three y square by eight. So f of y given x is one by two minus x, uniform on x to two.

And f of x given y is two x by y square. The conditional mean is two y by three, Expectation of X square given y is y square by two, and the conditional variance is y square by two minus four y square by nine, which is y square by eighteen.


## Summary of Module II

Summary of Module Two. The addition and multiplication theorems. Covariance and correlation, with correlation between minus one and one. The conditional mean and conditional variance, computed from the conditional distribution. And the two theorems: Expectation of the conditional expectation is the Expectation, and the variance decomposition.

Try this. For f of x comma y is equal to x plus y by twenty one, show that Expectation of X given Y equal to two is thirteen by six, and the conditional variance is twenty three by thirty six. That completes Module Two. Next we go to Module Three, standard distributions. Thank you.
