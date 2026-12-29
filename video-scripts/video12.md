# Video 12: Practicum with R, Part 1

*Practicum · Getting Started in RStudio, Skewness and Kurtosis*

Narration script, slide by slide.


## Title slide

Hello students. Welcome to the practicum of Probability Theory Two. We do the practicum in R, using RStudio. In this first practicum video, we get started with RStudio, and then we do units one and two of the practicum: measures of skewness and measures of kurtosis. Keep RStudio open and type along with me.


## RStudio

RStudio has four panes. The source editor at the top left, where you type and save your script. The console at the bottom left, where the commands actually run. The environment at the top right, which lists the objects you have created. And the plots and help pane at the bottom right.

Open a new script from File, New File, R Script. Type your code there, and press control enter to run the current line. Always save your script. That becomes your record.


## Entering data

Data are stored in vectors, created with the function c. Here are the marks of fifteen students. length gives the number of observations, mean gives the mean, median gives the median.

The output. Fifteen observations, mean fifty five point one three, and median fifty five. In R, the output lines start with the index in square brackets.

A frequency distribution is entered as two vectors, the values x and the frequencies f. The function rep repeats each value as many times as its frequency, so data holds the fifty individual observations. weighted dot mean of x and f gives the mean directly from the table.

The mean number of defectives is one point eight four.


## Central moments with divisor $n$

An important point. The built in var and sd functions divide by n minus one. But the moment measures of skewness and kurtosis use central moments with divisor n, m r equal to one by n into the summation of x i minus x bar the whole raise to r. So we write our own small function.

Here it is. moment of x comma r is the mean of x minus mean of x, the whole raise to r. One line! Then moment of marks comma two gives the second central moment, and comma three gives the third.

The second central moment is about one hundred point seven eight, and the third is about one hundred and twenty two point two.


## Unit 1: measures of skewness

Unit one, measures of skewness. Karl Pearson's coefficient, three into mean minus median by the standard deviation. Bowley's coefficient, Q three plus Q one minus two Q two, by Q three minus Q one, based on quartiles. And the moment coefficients, beta one equal to m three square by m two cube, and gamma one equal to m three by m two raise to three by two. Gamma one positive means positive skewness.

The code. s is the standard deviation, the square root of the second moment. Karl Pearson's coefficient is three into mean minus median by s. quantile gives the three quartiles. Then Bowley's formula. And gamma one is m three by m two raise to one point five. Finally we round and print all three.


## Skewness: the output

All three coefficients are close to zero. So the marks are very nearly symmetric, with a very slight positive skewness shown by gamma one. Always write such an interpretation in your record.


## Skewness of a frequency distribution

Now the frequency distribution of defectives. Since data already holds all fifty observations, the same moment function works. Compute m two and m three, then beta one and gamma one.

Gamma one is positive, about zero point five. So the distribution is positively skewed, with a longer tail to the right. A few lots have many defectives.


## Unit 2: measures of kurtosis

Unit two, kurtosis. Beta two is m four by m two square, and gamma two is beta two minus three. If beta two is three, the curve is mesokurtic, like the normal. Greater than three, leptokurtic, more peaked. Less than three, platykurtic, flatter.

We write one more small function, kurt, which returns beta two and gamma two. Then apply it to the marks and to the defectives data.


## Kurtosis: the output

For the marks, beta two is about two, less than three. So platykurtic, flatter than the normal curve. For the defectives, beta two is about two point five five, also a little below three, slightly platykurtic.


## For your record

For each practicum problem, write four things in your record. The aim, the R code, the output, and a short interpretation. The interpretation is important. Do not just copy numbers.

Try this. The daily wages of twelve workers are given. Compute Karl Pearson's, Bowley's and the moment coefficients of skewness, and beta two, and comment. Notice the value eight twenty. What will it do to the skewness? In the next practicum video, probability distributions in R. Thank you.
