# Video 5: Expectation of Two Random Variables

*Module II · Addition and Multiplication Theorems, Properties of Variance*

Narration script, slide by slide.


## Title slide

Hello students. Welcome to Module Two, bivariate expectation. In Module One we described X and Y through their joint distribution. Now we want to summarise that joint behaviour with numbers: means, variances, and later covariance and correlation. Today: expectation of a function of two random variables, the addition and multiplication theorems, and the properties of variance.


## Expectation of $g(X,Y)$

The definition. Let g of X comma Y be any function of the two variables. Then Expectation of g of X comma Y is the summation over x, summation over y, of g of x comma y into f of x comma y, in the discrete case. And in the continuous case, it is the double integral of g of x comma y into f of x comma y d x d y. Simply, multiply by the joint probability, and add or integrate.

Special cases. If g is x, we get Expectation of X. We can find it from the joint p d f, or from the marginal f one. The answer is the same. If g is x raise to r into y raise to s, we get the product moment mu dash r s, the Expectation of X raise to r into Y raise to s. In particular mu dash one one is Expectation of X Y. Keep this one in mind. It is needed for covariance.


## Example: $E(X^2Y)$

A quick example from the question bank. f of x comma y is equal to x plus two y by eighteen. The four probabilities are three by eighteen, five by eighteen, four by eighteen and six by eighteen.

Expectation of X square Y. For each cell, x square into y into the probability. At one comma one, one into one into three. At one comma two, one into two into five. At two comma one, four into one into four. At two comma two, four into two into six. Add: three plus ten plus sixteen plus forty eight, seventy seven, by eighteen. So seventy seven by eighteen.


## Addition theorem

Now the addition theorem of expectation. Expectation of X plus Y is equal to Expectation of X plus Expectation of Y. More generally, Expectation of a sum is the sum of the Expectations. And note this: no condition is needed. It holds whether X and Y are independent or not.

Proof, in the continuous case. Expectation of X plus Y is the double integral of x plus y into f. Split it into two. In the first, integrate f over y first, which gives f one of x. In the second, integrate f over x first, which gives f two of y. So we get the integral of x f one of x, plus the integral of y f two of y. That is Expectation of X plus Expectation of Y. For the discrete case, replace integrals by sums.


## Multiplication theorem

Next the multiplication theorem. If X and Y are independent, then Expectation of X Y is equal to Expectation of X into Expectation of Y. And for n independent variables, the Expectation of the product is the product of the Expectations.

Proof. If they are independent, f of x comma y is f one of x into f two of y. So the double integral of x y f one f two separates into the integral of x f one into the integral of y f two. That is Expectation of X into Expectation of Y.

Remember the difference. Addition theorem holds always. Multiplication theorem needs independence. Without independence, Expectation of X Y and Expectation of X into Expectation of Y are in general different, and the difference between them is the covariance, our next video. In the exam, the syllabus asks for the statements. Write the condition clearly.


## Properties of variance

Now the properties of variance. Recall, variance of X is equal to Expectation of X minus Expectation of X, the whole square, which is equal to Expectation of X square minus Expectation of X the whole square.

One. Variance of a constant is zero. Two. Variance of X plus b is equal to variance of X. A change of origin does not affect the variance. Three. Variance of a X is equal to a square into variance of X. So variance of a X plus b is a square into variance of X. The square! Students often forget the square.

Four. Variance of a X plus b Y is equal to a square variance of X, plus b square variance of Y, plus two a b covariance of X comma Y. Five. If X and Y are independent, the covariance term vanishes, so variance of a X plus b Y is a square variance of X plus b square variance of Y. Six. Variance of X plus or minus Y is variance of X plus variance of Y plus or minus two covariance.


## Proof of property 4 and 5

This is a six mark question in the bank: show that for two independent random variables, variance of a X plus b Y is a square variance of X plus b square variance of Y. Let U be a X plus b Y. By the addition theorem, Expectation of U is a Expectation of X plus b Expectation of Y. So U minus Expectation of U is a into X minus Expectation of X, plus b into Y minus Expectation of Y.

Square it and take Expectation. a square into Expectation of X minus Expectation of X the whole square, which is a square variance of X. Plus b square variance of Y. Plus two a b into the Expectation of the product of the deviations, which is the covariance. That proves property four.

If X and Y are independent, the covariance is zero, as we will prove in the next video. So variance of a X plus b Y is a square variance of X plus b square variance of Y. Now put a equal to one and b equal to minus one. Variance of X minus Y is variance of X plus variance of Y. Plus, not minus! Subtracting an independent random quantity also adds uncertainty. Note this point.


## Problems

Problem one. X and Y are independent with variance four and nine. Find variance of three X minus two Y. It is three square into four, plus minus two the whole square into nine. Nine into four is thirty six, four into nine is thirty six. Total seventy two.

Problem two. X and Y are independent with means ten and minus five, and variances four and six. Find a and b so that Z is equal to a X plus b Y has mean zero and variance twenty eight.

Expectation of Z is ten a minus five b, equal to zero, so b is equal to two a. Variance of Z is four a square plus six b square, which is four a square plus twenty four a square, twenty eight a square, equal to twenty eight. So a is plus or minus one, and b is plus or minus two, with the same sign.


## Summary

Summary. Expectation of g of X comma Y is the sum or integral of g into f. The addition theorem holds always. The multiplication theorem needs independence. And variance of a X plus b Y is a square variance of X plus b square variance of Y plus two a b covariance.

Try this. For f of x comma y is equal to x plus y on the unit square, find Expectation of X and Expectation of X Y. The answers are seven by twelve and one by three. In the next video, covariance and its properties. Thank you.
