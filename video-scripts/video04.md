# Video 4: Independence of Random Variables

*Module I · Definition, Factorisation Criterion and Solved Problems*

Narration script, slide by slide.


## Title slide

Hello students. This is the last video of Module One. Today we see when two random variables are independent, a very useful test called the factorisation criterion, and then we solve some important problems from the module. Let us start.


## Independence

The definition. Two random variables X and Y are said to be stochastically independent, or statistically independent, if f of x comma y is equal to f one of x into f two of y, for all x and y. The joint is equal to the product of the marginals. Equivalently, F of x comma y is equal to F X of x into F Y of y. Otherwise they are dependent.

If they are independent, then f of x given y is equal to f one of x. Knowing the value of Y does not change the distribution of X at all. That is the meaning of independence.


## How to check

Now, how to check. Note this carefully. To prove independence, you must check the product rule for every pair x comma y. But to prove dependence, one single pair where it fails is enough.

A quick trick for tables. If the row and column totals are all positive, and any cell has zero probability, then f of x comma y is zero but the product of marginals is not zero. So they are dependent. Immediately.


## Factorisation criterion

Now the factorisation criterion. Let f of x comma y be positive on a rectangle, a less than x less than b, c less than y less than d, and zero elsewhere. Then X and Y are independent if and only if f of x comma y can be written as h of x into k of y, a function of x alone into a function of y alone.

Proof, very short. If f is h into k, then f one of x is h of x into the integral of k, say c one into h of x. Similarly f two of y is c two into k of y. And the total integral, which is one, is c one into c two. So f one into f two is c one c two into h k, which is h k, which is f. Done.


## The region must be a rectangle

A warning. Very important. The region must be a rectangle. Take eight x y on the triangle zero less than x less than y less than one. It looks like eight x into y, a product. But the marginals are four x into one minus x square, and four y cube, and their product is not eight x y. So they are dependent. Whenever the range of Y depends on x, they cannot be independent. Remember this.


## Problem 1

Problem one, a six mark question. f of x comma y is equal to x plus two y by eighteen, for the four points. Are the variables independent?

From the previous video, f one of x is two x plus six by eighteen and f two of y is three plus four y by eighteen. Take the point one comma one. f of one comma one is three by eighteen, that is one by six. f one of one into f two of one is eight by eighteen into seven by eighteen, which is fourteen by eighty one.

One by six is not equal to fourteen by eighty one. One pair is enough. So X and Y are not independent.


## Problem 2

Problem two, a ten mark question. The joint distribution is given at six points. Verify whether X and Y are independent, and compute P of X less than or equal to two given Y greater than or equal to two.

Write everything in twentieths and make the table. Row totals for Y: twelve by twenty and eight by twenty. Column totals for X: six by twenty, eleven by twenty, and three by twenty.

Part a. f of one comma one is one by ten, but six by twenty into twelve by twenty is nine by fifty. Not equal. So not independent. Part b. Y greater than or equal to two means Y equal to two here. So it is P of X less than or equal to two and Y equal to two, divided by P of Y equal to two. That is four by twenty plus three by twenty, divided by eight by twenty, which is seven by eight.


## Problem 3: a $64$ths table

Problem three. This is a long ten mark question with many parts. The table is given in thirty seconds, sixteenths and sixty fourths. The trick: convert everything into sixty fourths first. Then every part is just adding cells.

P of X equal to one and Y less than or equal to one. Cells one comma zero and one comma one: zero plus four, so four by sixty four, one by sixteen. P of X greater than or equal to three: the column totals for three, four, five and six, eleven plus thirteen plus twelve plus sixteen, fifty two by sixty four, that is thirteen by sixteen.

P of X plus Y equal to six. The pairs are six comma zero, five comma one and four comma two. Six plus eight plus one, fifteen by sixty four. P of X plus Y equal to five given Y equal to two. Then X must be three. So f of three comma two by P of Y equal to two, one by sixty four divided by eight by sixty four, that is one by eight.

One more part, P of X plus Y greater than four. Many cells! Better to use the complement. The cells with x plus y less than or equal to four add to twenty six by sixty four. So the answer is one minus twenty six by sixty four, which is nineteen by thirty two. Using the complement saves time and avoids mistakes.


## Problem 4: independent, find conditionals

Problem four. We saw this density in the last video. The region zero less than x less than one, y greater than zero, is a rectangle, and f is two into one plus x by three, into e raise to minus y. A function of x into a function of y. So by the factorisation criterion, X and Y are independent.

Therefore the conditionals are just the marginals. f of x given y is two into one plus x by three, and f of y given x is e raise to minus y. That is why we got the same answer last time.


## Summary of Module I

Let us summarise the whole of Module One in one table. Joint distribution, total probability one, marginal by summing or integrating out, conditional as joint by marginal, and independence when the joint is the product of the marginals, or in the continuous case, when f factorises on a rectangle.

Try this. f of x one comma x two is equal to k x one square x two square, on zero less than x one less than x two less than one. Show that k is equal to eighteen, and that X one and X two are dependent. That completes Module One. In the next video we start Module Two, bivariate expectation. Thank you.
