# Video 1: Two Dimensional Random Variables

*Module I · Joint Probability Mass Function and Joint Probability Density Function*

Narration script, slide by slide.


## Title slide

Welcome, dear students. Today we are starting Module One of Probability Theory Two, that is, two dimensional random variables. In this session we will understand what a two dimensional random variable is, and then we will see the joint probability mass function and the joint probability density function, with problems. Okay? Let us start.


## Where we stand

So far, what have we studied? We studied one random variable at a time. The number of heads in three tosses, the height of a student, the life of a bulb. Each outcome is represented by a single point on the real line. We call these one dimensional random variables.

But in real life, very often we observe two characteristics on the same outcome. Take one student. We note the height X and the weight Y. Or the marks X in Statistics and the marks Y in Mathematics of the same student. We want to study these two together, and especially, how one depends on the other.

For that we need the idea of a two dimensional random variable. This is the starting point of the whole module.


## Definition

So, the definition. Let S be the sample space of a random experiment. Let X and Y be two random variables defined on the same sample space S. Then the pair X comma Y is called a two dimensional random variable, or a bivariate random variable. Note the word, same sample space. Both are measured on the same outcome. That is the key point.

Now each outcome is represented, not by a point on a line, but by a point x comma y in the plane.

If both X and Y are discrete, we call X comma Y a discrete bivariate random variable. It takes a finite or countably infinite set of pairs x i comma y j. If both are continuous, it is a continuous bivariate random variable, and it takes all values in some region of the x y plane.


## Example: tossing a coin three times

Let us take a simple example. A coin is tossed three times. Let X be the number of heads in all the three tosses, and Y be the number of tails in the last two tosses only.

Write the eight outcomes. H H H gives three heads, and in the last two tosses, no tail. So three comma zero. H H T gives two heads, and one tail in the last two. So two comma one. Go through each one like this. For T T T, zero heads, and two tails in the last two tosses, so zero comma two.

So X comma Y is a discrete bivariate random variable, taking the six values three comma zero, two comma one, two comma zero, one comma two, one comma one and zero comma two. Simple, isn't it?


## Joint probability mass function

Now, the joint probability mass function. If X comma Y is discrete, the function f of x i comma y j is equal to P of X equal to x i and Y equal to y j, is called the joint probability mass function, the joint p m f, of X comma Y. It is simply the probability that X takes the value x i and at the same time Y takes the value y j.

Two properties. One, f of x i comma y j is greater than or equal to zero for all pairs. Two, the summation over i, summation over j, of f of x i comma y j is equal to one. Any function with these two properties is a joint p m f. Remember these two properties. They are asked directly in the examination.


## Joint pmf of the coin example

A joint p m f is usually shown as a two way table, the values of X on one side and the values of Y on the other side, and each cell holds the probability. Or sometimes a formula gives all the probabilities, like f of x comma y is equal to x plus two y by eighteen, for x and y equal to one and two.

For our coin example, each of the eight outcomes has probability one by eight. The pair two comma one came twice, H H T and H T H, so its probability is two by eight. Similarly one comma one came twice, T H T and T T H, so two by eight. All the others came once, so one by eight each. Put them in the table.

Check. All entries are non negative, and the total is one. So this is a valid joint p m f. Note also the row totals and column totals. We will use them in the next video for marginal distributions.


## Joint probability density function

Now the continuous case. If X comma Y is continuous, a function f of x comma y is called its joint probability density function if the probability that X lies between x and x plus d x, and Y lies between y and y plus d y, is equal to f of x comma y into d x into d y. Then, for any region A of the plane, the probability that X comma Y falls in A is the double integral over A of f of x comma y d x d y.

Again two properties. f of x comma y is greater than or equal to zero, and the double integral over the whole plane is equal to one. Same idea as before, only the summation becomes integration.


## Probability over a rectangle

In particular, for a rectangle, the probability that X lies between a and b, and Y lies between c and d, is the integral from c to d, integral from a to b, of f of x comma y d x d y. And strict or not strict inequality makes no difference here, because for a continuous variable the probability of a single point is zero.


## Joint pmf and joint pdf: the difference

Now a very important point, the difference between joint p m f and joint p d f. This is a six mark question in the bank. In the discrete case, f of x comma y is an actual probability, P of X equal to x comma Y equal to y. In the continuous case, f of x comma y is only a density. It is not a probability. It can even be greater than one.

In the discrete case, we find probabilities by adding. In the continuous case, we find probabilities by integrating over a region. The total, the double sum in one case and the double integral in the other, is equal to one. And in the continuous case, the probability of any single point is zero. Write this difference clearly in the exam, point by point.


## Problem 1: find $k$

Let us do some problems. The joint p d f is f of x comma y is equal to k into x square plus y square, for x between zero and two and y between one and four, and zero elsewhere. Find k.

The idea is always the same. Total probability must be one. So the integral from one to four, integral from zero to two, of k into x square plus y square, d x d y, is equal to one. Integrate first with respect to x. x square gives x cube by three, and y square, which is a constant for x, gives x into y square. Put the limits zero to two.

We get eight by three plus two y square. Now integrate with respect to y from one to four. Eight y by three plus two y cube by three. At four, it is thirty two by three plus one hundred and twenty eight by three, that is one sixty by three. At one, eight by three plus two by three, that is ten by three. The difference is one fifty by three, that is fifty. So we get fifty k.

Fifty k is equal to one, so k is equal to one by fifty. That is the answer.


## Problem 2 and Problem 3

Problem two. f of x comma y is equal to c into x plus y, on the unit square. Find c. Integrate with respect to x first. We get half plus y. Integrate with respect to y from zero to one. Half plus half, that is one. So the total is c, and c is equal to one.

Problem three. With the same density, x plus y on the unit square, find the probability that X lies between zero and half, and Y lies between half and one.

Just integrate over that rectangle. Integrating x plus y with respect to y from half to one gives x by two plus three by eight. Then integrate from zero to half. x square by four gives one by sixteen, and three x by eight gives three by sixteen. Total four by sixteen, that is one by four.


## Summary

Let us summarise. A two dimensional random variable is a pair of random variables on the same sample space. The joint p m f is f of x comma y is equal to P of X equal to x comma Y equal to y, non negative, adding to one. The joint p d f is non negative and integrates to one, and probabilities come by integrating over the region. And to find an unknown constant, always put the total probability equal to one.

Try this before the next class. If f of x comma y is equal to k into x into y, for x between zero and one, and y between zero and x, show that k is equal to eight. Be careful with the limits. In the next video we will see the joint distribution function. Thank you.
