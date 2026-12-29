# Video 3: Marginal and Conditional Distributions

*Module I · Discrete and Continuous Cases, with Problems*

Narration script, slide by slide.


## Title slide

Hello students. We have the joint distribution of X and Y. Now two natural questions. What is the distribution of X alone? And what is the distribution of X when we know the value of Y? The first gives the marginal distribution, the second gives the conditional distribution. That is our topic today.


## Marginal distributions

In the discrete case, the marginal probability function of X is f one of x is equal to P of X equal to x, is equal to the summation over y of f of x comma y. And f two of y is the summation over x of f of x comma y. In the continuous case, f one of x is equal to the integral over y of f of x comma y d y, and f two of y is the integral over x of f of x comma y d x.

In one line: to get the marginal of X, sum or integrate out Y. That is all. Why the name marginal? Because in a two way table, these are the row totals and column totals, written in the margins of the table.

And the marginal is an ordinary one variable distribution. It is non negative, and it adds or integrates to one. So you can always check your answer this way.


## Example 1: discrete

Example. f of x comma y is equal to x plus two y by eighteen, for x equal to one and two and y equal to one and two. Find the marginal distributions of X and Y. This is a ten mark question in the bank.

First make the table. f of one comma one is one plus two by eighteen, three by eighteen. f of one comma two, one plus four, five by eighteen. f of two comma one is four by eighteen, and f of two comma two is six by eighteen. Row totals give f one: eight by eighteen and ten by eighteen. Column totals give f two: seven by eighteen and eleven by eighteen.

In formula form. f one of x is the summation over y equals to one to two of x plus two y by eighteen. That is x plus two, plus x plus four, by eighteen, which is two x plus six by eighteen. And f two of y is one plus two y plus two plus two y, by eighteen, which is three plus four y by eighteen. Check: put x equal to one, eight by eighteen. Correct.


## Watch the limits!

Now a very important point, where students make mistakes. When the region is not a rectangle, for example zero less than x less than y less than one, the region is a triangle, above the line y equal to x. Always draw the region first.

For the marginal of X, fix x, and y runs from x to one. For the marginal of Y, fix y, and x runs from zero to y. The limits depend on the other variable. Note this point carefully.


## Example 2: $f(x,y)=24x(1-y)$, \ $0<x<y<1$

Example. f of x comma y is equal to twenty four x into one minus y, on the triangle zero less than x less than y less than one. For f one of x, integrate with respect to y from x to one. We get twenty four x into y minus y square by two, from x to one. That is twenty four x into half minus x plus x square by two, which simplifies to twelve x into one minus x the whole square.

For f two of y, integrate with respect to x from zero to y. Twenty four x gives twelve x square, at y it is twelve y square, into one minus y. So f two of y is twelve y square into one minus y. Both are valid densities on zero to one.


## Example 3 and Example 4

Example three. f of x comma y is equal to eight x y on the same triangle. f one of x is the integral from x to one of eight x y d y, which is four x into one minus x square. f two of y is the integral from zero to y of eight x y d x, which is four y cube.

Example four. f of x comma y is equal to x plus y by three, for x between zero and two and y between zero and one. Here the region is a rectangle. Integrating over y from zero to one gives x plus half by three, that is two x plus one by six. Integrating over x from zero to two gives two plus two y by three. Do these steps yourself. Both are ten mark questions in the bank.


## Conditional distributions

Now the conditional distribution. In the discrete case, the conditional probability function of X given Y equal to y is f of x given y, is equal to P of X equal to x given Y equal to y, which is f of x comma y divided by f two of y, provided f two of y is positive. In the continuous case, exactly the same formula. f of x given y is equal to f of x comma y by f two of y, and f of y given x is equal to f of x comma y by f one of x.

Remember it in words. Conditional is equal to joint divided by the marginal of the given variable. For a fixed y, f of x given y is itself a distribution in x. It is non negative and adds or integrates to one.

Rearranging, f of x comma y is equal to f two of y into f of x given y. So the joint can be built from a marginal and a conditional. We will use this in a problem.


## Example 5: discrete conditional

Take Example one again. f of x comma y is equal to x plus two y by eighteen. f two of two is eleven by eighteen.

So the conditional distribution of X given Y equal to two is x plus four by eighteen, divided by eleven by eighteen, which is x plus four by eleven. For x equal to one, five by eleven, and for x equal to two, six by eleven. They add to one. Good.

Similarly, given X equal to one, f one of one is eight by eighteen, so f of y given x equal to one is one plus two y by eight. That is three by eight and five by eight.


## Example 6: continuous conditional

Example six, a ten mark question. f of x comma y is equal to two into one plus x into e raise to minus y, by three, for x between zero and one and y positive. Find the conditional p d f of X given Y equal to y and of Y given X equal to x.

First the marginals. f one of x: integrate over y. The integral of e raise to minus y from zero to infinity is one, so f one of x is two into one plus x by three. f two of y: integrate over x. The integral from zero to one of two into one plus x by three is two by three into three by two, that is one. So f two of y is e raise to minus y.

Now divide. f of x given y is two into one plus x by three. And f of y given x is e raise to minus y. Look! Each conditional is the same as the corresponding marginal. Knowing Y does not change the distribution of X. That means X and Y are independent. That is the topic of the next video.


## Example 7: joint from conditional

One more. Given the conditional p d f f of x given y is equal to c one x by y square, for x between zero and y, and the marginal f two of y is equal to c two y raise to four, find c one, c two and the joint p d f.

Each one is a distribution, so it must integrate to one. The integral from zero to y of c one x by y square is c one by two. So c one is equal to two. And the integral of c two y raise to four from zero to one is c two by five, so c two is equal to five.

Then the joint p d f is f two of y into f of x given y, that is five y raise to four into two x by y square, which is ten x y square, on zero less than x less than y less than one.


## Summary

To summarise. Marginal: sum or integrate out the other variable. Always draw the region, and be careful with the limits. Conditional is equal to joint divided by the marginal of the given variable. And the joint is a marginal into a conditional.

Try this. For the same function x plus two y by eighteen, find P of X equal to two given Y equal to one. The answer is four by seven. In the next video we will see independence of random variables. Thank you.
