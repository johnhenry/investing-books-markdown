## Francesca Biagini Massimo Campanino 

**==> picture [31 x 94] intentionally omitted <==**

Elements of Probability and Statistics 

**==> picture [102 x 94] intentionally omitted <==**

An Introduction to Probability with de Finetti’s Approach and to Bayesian Statistics 

## UNITEXT - La Matematica per il 3+2 

## Volume 98 

## Editor-in-chief 

A. Quarteroni 

## Series editors 

- L. Ambrosio 

- P. Biscari 

- C. Ciliberto 

- M. Ledoux 

- W.J. Runggaldier 

More information about this series at http://www.springer.com/series/5418 

## Francesca Biagini • Massimo Campanino 

## Elements of Probability and Statistics 

An Introduction to Probability with de Finetti’s Approach and to Bayesian Statistics 

123 

Francesca Biagini Massimo Campanino Department of Mathematics Department of Mathematics Ludwig-Maximilians-Universität Università di Bologna Munich Bologna Germany Italy 

ISSN 2038-5722 ISSN 2038-5757 (electronic) UNITEXT - La Matematica per il 3+2 ISBN 978-3-319-07253-1 ISBN 978-3-319-07254-8 (eBook) DOI 10.1007/978-3-319-07254-8 

Library of Congress Control Number: 2015958841 

Translation from the Italian language edition: Elementi di Probabilità e Statistica di Francesca Biagini e Massimo Campanino, © Springer-Verlag Italia, Milano 2006. All rights reserved. © Springer International Publishing Switzerland 2016 

This work is subject to copyright. All rights are reserved by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. 

The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. 

The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, express or implied, with respect to the material contained herein or for any errors or omissions that may have been made. 

Cover design: Simona Colombo, Giochi di Grafica, Milano, Italy 

Printed on acid-free paper 

This Springer imprint is published by SpringerNature The registered company is Springer International Publishing AG Switzerland 

Nous ne possédons une ligne, un surface, un volume que si notre amour l’occupe. 

M. Proust 

To Thilo and Oskar 

Francesca Biagini 

To my brother Vittorio 

Massimo Campanino 

## Preface 

This book is based on the lectures notes for the course, Probability and Mathematical Statistics, taught for many years by one of the authors (M.C.) and then, divided into two sections, by both authors at the University of Bologna (Italy). 

We follow the approach of de Finetti, see de Finetti [1] for a complete detailed exposition. Although de Finetti [1] was conceived as a textbook of probability for mathematics students, it was also meant to illustrate the point of view of the author on the foundations of probability and mathematical statistics and discuss it in relation to prevalent approaches, resulting often of difficult access for beginners. This was the main reason that prompted us to arrange the lectures notes of our courses into a more organic way and to write a textbook for an initial class on probability and mathematical statistics. 

The first five chapters are devoted to elementary probability. After that in the next three chapters we develop some elements of Markov chains in discrete and continuous time also in connection with queueing processes, and introduce basic concepts in mathematical statistics in the Bayesian approach. Then we propose six chapters of exercises, which cover most of the topics treated in the theoretical part. In the appendices we have inserted summary schemes and complementary topics (two proofs of Stirling formula). We also informally recall some elements of calculus, as this has often proved useful for the students. 

This book offers a comprehensive but concise introduction to probability and mathematical statistics without requiring notions of measure theory; hence it can be used in basic classes on probability for mathematics students and is particularly suitable for computer science, physics and engineering students. 

ix 

Preface 

x 

We are grateful to Springer for allowing us to publish the English version of the book. We wish to thank Elisa Canova, Alessandra Cretarola, Nicola Mezzetti and Quirin Vogel for their fundamental help with latex, for both the Italian and the English version. 

Munich Francesca Biagini Bologna Massimo Campanino June 2015 

## Contents 

## Part I Probability 

|1|Random Numbers . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|Random Numbers . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|3|
|---|---|---|---|
||1.1|Introduction. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|3|
||1.2|Events . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|5|
||1.3|Expectation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|8|
||1.4|Probability of Events . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|10|
||1.5|Uniform Distribution on Partitions . . . . . . . . . . . . . . . . . . . . .|12|
||1.6|Conditional Probability and Expectation . . . . . . . . . . . . . . . . .|14|
||1.7|Formula of Composite Expectation and Probability. . . . . . . . . .|15|
||1.8|Formula of Total Expectation and Total Probability . . . . . . . . .|16|
||1.9|Bayes Formula. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|16|
||1.10|Correlation Between Events. . . . . . . . . . . . . . . . . . . . . . . . . .|17|
||1.11|Stochastic Independence and Constituents . . . . . . . . . . . . . . . .|20|
||1.12|Covariance and Variance. . . . . . . . . . . . . . . . . . . . . . . . . . . .|22|
||1.13|Correlation Coeffcient . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|23|
||1.14|Chebychev’s Inequality. . . . . . . . . . . . . . . . . . . . . . . . . . . . .|25|
||1.15|Weak Law of Large Numbers . . . . . . . . . . . . . . . . . . . . . . . .|25|
|2|Discrete Distributions. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||27|
||2.1|Random Numbers with Discrete Distribution . . . . . . . . . . . . . .|27|
||2.2|Bernoulli Scheme. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|27|
||2.3|Binomial Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|28|
||2.4|Geometric Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|29|
||2.5|Poisson Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|30|
||2.6|Hypergeometric Distribution . . . . . . . . . . . . . . . . . . . . . . . . .|31|
||2.7|Independence of Partitions. . . . . . . . . . . . . . . . . . . . . . . . . . .|32|
||2.8|Generalized Bernoulli Scheme . . . . . . . . . . . . . . . . . . . . . . . .|33|
||2.9|Multinomial Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . .|33|
||2.10|Stochastic Independence for Random Numbers||
|||with Discrete distribution . . . . . . . . . . . . . . . . . . . . . . . . . . .|35|
||2.11|Joint Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|35|



xi 

xii 

Contents 

||2.12|Variance of Discrete Distributions . . . . . . . . . . . . . . . . . . . . .|36|
|---|---|---|---|
||2.13|Non-correlation and Stochastic Independence. . . . . . . . . . . . . .|38|
||2.14|Generating Function . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|39|
|3|One-Dimensional Absolutely Continuous Distributions. . . . . . . . . .||43|
||3.1|Introduction. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|43|
||3.2|Cumulative Distribution Function. . . . . . . . . . . . . . . . . . . . . .|43|
||3.3|Absolutely Continuous Distributions. . . . . . . . . . . . . . . . . . . .|44|
||3.4|Uniform Distribution in ½0;1�. . . . . . . . . . . . . . . . . . . . . . . . .|46|
||3.5|Uniform Distribution on an Arbitrary Interval ½a;b�. . . . . . . . .|47|
||3.6|Exponential Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . .|48|
||3.7|A Characterization of Exponential Distribution. . . . . . . . . . . . .|49|
||3.8|Normal Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|50|
||3.9|Normal Tail Estimate . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|51|
||3.10|Gamma Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|52|
||3.11|χ2-Distribution. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|54|
||3.12|Cauchy Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|55|
||3.13|Mixed Cumulative Distribution Functions . . . . . . . . . . . . . . . .|55|
|4|Multi-dimensional Absolutely Continuous Distributions . . . . . . . . .||57|
||4.1|Bidimensional Distributions. . . . . . . . . . . . . . . . . . . . . . . . . .|57|
||4.2|Marginal Cumulative Distribution Functions . . . . . . . . . . . . . .|58|
||4.3|Absolutely Continuous Joint Distributions . . . . . . . . . . . . . . . .|58|
||4.4|The Density of Z ¼XþY. . . . . . . . . . . . . . . . . . . . . . . . . . .|60|
||4.5|Beta Distribution Bðα;βÞ . . . . . . . . . . . . . . . . . . . . . . . . . . .|62|
||4.6|Student Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|63|
||4.7|Multi-dimensional Distributions . . . . . . . . . . . . . . . . . . . . . . .|64|
||4.8|Absolutely Continuous Multi-dimensional Distributions . . . . . .|65|
||4.9|Multi-dimensional Gaussian Distribution . . . . . . . . . . . . . . . . .|66|
|5|Convergence of Distributions . . . . . . . . . . . . . . . . . . . . . . . . . . . .||73|
||5.1|Convergence of Cumulative Distribution Functions. . . . . . . . . .|73|
||5.2|Convergence of Geometric Distribution to Exponential||
|||Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|75|
||5.3|Convergence of Binomial Distribution||
|||to Poisson Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|76|
||5.4|De Moivre-Laplace Theorem . . . . . . . . . . . . . . . . . . . . . . . . .|77|
|6|Discrete Time Markov Chains . . . . . . . . . . . . . . . . . . . . . . . . . . .||81|
||6.1|Homogeneous Discrete Time Markov Chains||
|||with Finite State Space . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|81|
||6.2|Transition Probability in n Steps . . . . . . . . . . . . . . . . . . . . . .|83|
||6.3|Equivalence Classes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|84|
||6.4|Ergodic Theorem . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|86|



xiii 

Contents 

|7|Continuous Time Markov Chains. . . . . . . . . . . . . . . . . . . . . . . . .|89|
|---|---|---|
||7.1<br>Introduction. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|89|
||7.2<br>Homogeneous Continuous Time Markov Chains||
||with Countable State Space . . . . . . . . . . . . . . . . . . . . . . . . . .|90|
||7.3<br>Poisson Process . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|91|
||7.4<br>Queueing Processes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|94|
||7.5<br>M=M=1 Queueing Systems . . . . . . . . . . . . . . . . . . . . . . . . .|95|
||7.6<br>M=M=1 Queueing Systems . . . . . . . . . . . . . . . . . . . . . . . . . .|97|
||7.7<br>M=M=n Queueing Systems . . . . . . . . . . . . . . . . . . . . . . . . . .|98|
||7.8<br>Queueing Systems in Stationary Regime||
||and Little’s Formulas . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|100|
|8|Statistics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|103|
||8.1<br>Bayesian Statistics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|103|
||8.2<br>Conditional Density for Two Random Numbers . . . . . . . . . . . .|104|
||8.3<br>Statistical Induction on Bernoulli Distribution . . . . . . . . . . . . .|105|
||8.4<br>Statistical Induction on Expectation of Normal Distribution . . . .|107|
||8.5<br>Statistical Induction on Variance of Normal Distribution . . . . . .|108|
||8.6<br>Improper Distributions . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|109|
||8.7<br>Statistical Induction on Expectation and Variance||
||of Normal Distribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|109|
||8.8<br>Bayesian Confdence Intervals and Hypotheses' Testing . . . . . .|111|
||8.9<br>Comparison of Expectations for Normal Distribution . . . . . . . .|111|
|Part|II<br>Exercises||
|9|Combinatorics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|117|
||Exercise 9.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|117|
||Exercise 9.2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|118|
||Exercise 9.3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|120|
||Exercise 9.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|122|
||Exercise 9.5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|124|
||Exercise 9.6 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|125|
|10|Discrete Distributions. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|127|
||Exercise 10.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|127|
||Exercise 10.2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|129|
||Exercise 10.3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|131|
||Exercise 10.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|133|
||Exercise 10.5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|135|
||Exercise 10.6 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|137|
||Exercise 10.7 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|139|



xiv 

Contents 

|11|One-Dimensional Absolutely Continuous Distributions. . . . . . . . . . 143|
|---|---|
||Exercise 11.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 143|
||Exercise 11.2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 144|
||Exercise 11.3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 147|
||Exercise 11.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 148|
|12|Absolutely Continuous and Multivariate Distributions. . . . . . . . . . 151|
||Exercise 12.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 151|
||Exercise 12.2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 153|
||Exercise 12.3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 156|
||Exercise 12.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 162|
||Exercise 12.5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 167|
||Exercise 12.6 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 170|
||Exercise 12.7 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 174|
||Exercise 12.8 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 176|
|13|Markov Chains . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 181|
||Exercise 13.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 181|
||Exercise 13.2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 184|
||Exercise 13.3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 188|
||Exercise 13.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 192|
|14|Statistics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 197|
||Exercise 14.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 197|
||Exercise 14.2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 199|
||Exercise 14.3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 202|
||Exercise 14.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205|
||Exercise 14.5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 207|
||Exercise 14.6 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 208|
||Exercise 14.7 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 210|
||Exercise 14.8 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 211|
|Appendix A: Elements of Combinatorics. . . . . . . . . . . . . . . . . . . . . . . 213||
|Appendix B: Relations Between Discrete and Absolutely Continuous||
||Distributions. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 217|
|Appendix C: Some Discrete Distributions . . . . . . . . . . . . . . . . . . . . . . 219||
|Appendix D: Some One-Dimensional Absolutely||
||Continuous Distributions . . . . . . . . . . . . . . . . . . . . . . . . 221|
|Appendix E: The Normal Distribution. . . . . . . . . . . . . . . . . . . . . . . . . 223||
|Appendix F: Stirling’s Formula. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 225||



|Contents<br>xv|
|---|
|Appendix G: Elements of Analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . 231|
|Appendix H: Bidimensional Integrals . . . . . . . . . . . . . . . . . . . . . . . . . 235|
|References . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 243|
|Index . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 245|



**Part I Probability** 

## **Chapter 1 Random Numbers** 

## **1.1 Introduction** 

Probability Theory deals with the quantification of our degree of uncertainty. Its main object of interest are random entities and, in particular, random numbers. What is meant by _random number_ ? 

A random number is a well defined number, whose value is not necessarily known. For example we can use random numbers to describe the result of a determined experiment, or the value of an option at a prefixed time, or the value of a meteorological magnitude at a given time. All these quantities have a well defined value, but may not be known either because they refer to the future and there are no means to predict their values with certainty or, even if they refer to the past, there is no available information at the moment. 

We shall denote random numbers with capital letters. Even if the value of a random number is in general not known, we can speak about _the set of its possible values_ , that will be denoted by _I (X )_ . Certain numbers can be considered as particular cases of random numbers, whose set of possible values consists of a single element. 

_Example 1.1.1_ Let the random numbers _X, Y_ represent respectively the results of throwing a coin and a die. If we denote head and tail by 0 and 1 and the sides of the die with the numbers from 1 to 6, we have: 

**==> picture [101 x 24] intentionally omitted <==**

The random number X is: 

- _upper bounded_ if I(X) is upper bounded (sup _I (X ) <_ +∞); 

- _lower bounded_ if I(X) is lower bounded (inf _I (X ) >_ −∞); 

- _bounded_ if I(X) is both upper and lower bounded (sup _I (X ) <_ +∞, inf _I (X ) >_ −∞). 

© Springer International Publishing Switzerland 2016 

3 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_1 

1 Random Numbers 

4 

Given two random numbers X and Y, we denote by _I (X, Y )_ the set of pairs of values that ( _X, Y_ ) can attain. In general given _n_ random numbers _X_ 1 _, . . . , X n_ , we denote by _I (X_ 1 _, . . . , X n)_ the set of possible values that _(X_ 1 _, . . . , X n)_ can attain. The random numbers X and Y are said to be _logically independent_ if 

**==> picture [104 x 10] intentionally omitted <==**

where _I (X )_ × _I (Y )_ denotes the Cartesian product of _I (X )_ and _I (Y )_ . 

Similarly the random numbers _(X_ 1 _. . . , X n)_ are said to be _logically independent_ if _I (X_ 1 _, . . . , X n)_ = _I (X_ 1 _)_ × · · · × _I (X n)_ . 

_Example 1.1.2_ In a lottery two balls are consecutively drawn without substitution from an urn that contains 90 balls numerated from 1 to 90. Let _X_ and _Y_ represent the random numbers corresponding respectively to the first and the second drawing. The set of possible pairs is then 

**==> picture [204 x 10] intentionally omitted <==**

Clearly _I (X, Y )_ ̸= _I (X )_ × _I (Y )_ as _I (X, Y )_ does not contain pairs of the type _(i, i)_ , with _i_ ∈{1 _, . . . ,_ 90}. The random numbers X and Y therefore are _not_ logically independent. 

By using random numbers we can perform usual arithmetic operations, obtaining again random numbers. We introduce the following operations that we will apply to random numbers. For real _x_ and _y_ 

1. _x_ ∨ _y_ := max _(x, y)_ ; 

2. _x_ ∧ _y_ := min _(x, y)_ ; 

3. _x_ ˜ := 1 − _x_ . 

As it is easy to verify, these operations satisfy the following properties: 

1. distributive property 

|||_x_∨_(y_∧_z)_=_(x_ ∨_y)_∧_(x_ ∨_z),_|(1.1)|
|---|---|---|---|
|||_x_ ∧_(y_∨_z)_=_(x_ ∧_y)_∨_(x_ ∧_z)_;|(1.2)|
|2.|associative property|||
|||_x_ ∨_(y_∨_z)_=_(x_ ∨_y)_∨_z,_|(1.3)|
|||_x_ ∧_(y_∧_z)_=_(x_ ∧_y)_∧_z_;|(1.4)|
|3.|commutative property|||
|||_x_ ∨_y_ = _y_∨_x,_|(1.5)|
|||_x_ ∧_y_ = _y_∧_x_;|(1.6)|



5 

1.1 Introduction 

4. furthermore 

**==> picture [194 x 46] intentionally omitted <==**

These properties are easily extended to operations to _n_ real numbers _x_ 1 _, . . . , xn_ . 

## **1.2 Events** 

Events are a particular case of random numbers. An event _E_ is a random number such that _I (E)_ ⊆{0 _,_ 1}. In the case of two events _E_ and _F_ , _E_ ∨ _F_ is called _logical sum_ and _E_ ∧ _F logical product_ . It is easy to verify that: 

1. _E_ ∨ _F_ = _E_ + _F_ − _E F_ ; 

2. _E_ ∧ _F_ = _E F_ . 

Given an event E, one defines the _complementary_ event _E_ by 

**==> picture [49 x 10] intentionally omitted <==**

From (1.7) we have _E_[˜˜] = _E_ . From (1.8) we have 

**==> picture [242 x 12] intentionally omitted <==**

so that 

**==> picture [98 x 8] intentionally omitted <==**

Analogously 

**==> picture [255 x 27] intentionally omitted <==**

so that 

**==> picture [229 x 9] intentionally omitted <==**

Other two operations on events are: 

1. _Difference_ of E and F: _E_ \ _F_ = _E_ − _E F_ . 

2. _Symmetric difference_ of E and F: _E_ △ _F_ = _(E_ \ _F)_ ∨ _(F_ \ _E)_ = _E_ + _F(_ mod 2 _)_ . 

From now on we shall use the symbol ⊢ to indicate that what follows is certainly true. For example, ⊢ _X_ ≤ _Y_ indicates that _I (X, Y )_ ⊂{ _(x, y)_ | _x_ ≤ _y_ }. 

6 

1 Random Numbers 

We use the notation 

**==> picture [89 x 10] intentionally omitted <==**

and 

**==> picture [84 x 8] intentionally omitted <==**

that is equivalent to _E_ ⊂ _F_ and _F_ ⊂ _E_ . When an event _E_ is equal to 1 we say that _E_ happens, when _E_ is equal to 0 we say that it does not happen. The logical sum _E_ ∨ _F_ happens if and only if at least one of the events E and F takes place, whereas the logical product _E_ ∧ _F_ = _E F_ happens if and only if both E and F take place. The complementary event _E_[˜] happens if and only if E does not happen. Note that _E_ ⊂ _F_ means that _E_ implies _F_ , i.e. when _E_ takes place also _F_ does. 

**Definition 1.2.1** We define the following relations for events: 

1. **incompatibility** : _E_ , _F_ are said to be incompatible if ⊢ _E F_ = 0; 

2. **exhaustivity** : _E_ 1,…, _En_ are said to be exhaustive if ⊢ _E_ 1 + · · · + _En_ ≥ 1; 

3. **partition** : _E_ 1,…, _En_ are said to be a partition if ⊢ _E_ 1 + · · · + _En_ = 1 (i.e. they are exhaustive and two by two incompatible). 

_Example 1.2.2_ An event _E_ and its complementary _E_[˜] are a partition. 

Given _n_ events _E_ 1 _, . . . , En_ , we can always build up a partition combining them and their complementary sets. This partition is called _partition of constituents_ . We introduce the following notation. Given an event _E_ , we put 

**==> picture [47 x 25] intentionally omitted <==**

A constituent of _E_ 1 _, . . . , En_ is a product 

**==> picture [65 x 11] intentionally omitted <==**

It easy to check that the set of all constituents are a partition. 

In general, not all constituents are possible. If _I (Ei )_ = {0 _,_ 1} for _i_ = 1 _, . . . , n_ , all constituents are possible if and only if _E_ 1 _, . . . , En_ are logically independent. The possible constituents are a partition. Indeed 

**==> picture [185 x 23] intentionally omitted <==**

Impossible constituents can be obviously skipped in the sum. 

1.2 Events 

7 

If _E_ 1 _, . . . , En_ are already a partition, then the possible constituents are: 

**==> picture [63 x 60] intentionally omitted <==**

Let us now introduce the concept of logical dependence and independence of an event _E_ from _n_ given events _E_ 1 _, . . . , En_ . The constituents _Q_ of _E_ 1 _, . . . , En_ can be classified in the following way with respect to a given event _E_ : 

- (i) constituent of I type if _Q_ ⊂ _E_ ; 

- (ii) constituent of II type if _Q_ ⊂ _E_[˜] ; 

(iii) constituent of III type otherwise. 

We say that the event _E_ is: 

- _logically dependent_ from _E_ 1,…, _En_ if all constituents of _E_ 1,…, _En_ are of I or II type; 

- _logically independent_ from _E_ 1,…, _En_ if all constituents of _E_ 1,…, _En_ are of the III type; 

- _logically semidependent_ from _E_ 1,…, _En_ otherwise. 

If _E_ is logically dependent from _E_ 1,…, _En_ , then we can write 

**==> picture [83 x 40] intentionally omitted <==**

_Example 1.2.3_ Let us consider two events _E_ 1 _, E_ 2. The logical sum _(E_ 1 ∨ _E_ 2 _)_ can be written as 

**==> picture [143 x 11] intentionally omitted <==**

In general an event _E_ is logically dependent from _E_ 1,…, _En_ if and only if _E_ can be written as _E_ = _Φ(E_ 1 _, . . . , En)_ for some function _Φ_ . 

_Example 1.2.4_ Let us throw five times a coin. Let _Ei_ be the event that we get head at the _i_ th trial, i.e. _Ei_ = 1. Set _Y_ = _E_ 1 + _E_ 2 + _E_ 3 + _E_ 4 + _E_ 5 ( _Y_ is the total number of heads in the five throws) and consider the event 

**==> picture [56 x 10] intentionally omitted <==**

1 Random Numbers 

8 

Then _E_ is logically semidependent from _E_ 1 _E_ 2 _E_ 3. Indeed there are constituents of the 

I type: _E_ 1 _E_ 2 _E_ 3 ⊂ _E_ ; II type: _E_[˜] 1 _E_[˜] 2 _E_[˜] 3 ⊂ _E_[˜] ; III type: _E_[˜] 1 _E_ 2 _E_[˜] 3. 

## **1.3 Expectation** 

Given a random number _X_ , we look for a non-random number that expresses our evaluation of _X_ . We call this quantity _expectation_ of _X_ . In economic terms, if we think of the expectation of _X_ as a non-random gain that we judge equivalent to _X_ . 

Following de Finetti [1] the expectation **P** _(X )_ assigned to the random number _X_ can be defined in an operative way as follows. 

Two equivalent operative definitions can be used to define the expectation: 

1. **Bet method** : we think of _X_ as a random gain (or loss, if it is negative). We have to choose a value **P** _(X )_ (non-random) that we judge equivalent to _X_ . After this choice is made, we must accept any bet with gain (or loss) given by 

**==> picture [43 x 10] intentionally omitted <==**

where _λ_ ∈ R is a constant. The corresponding coherence principle is that no choice is allowed for which there is a bet giving a certain loss. The chosen value _x_ ¯ is our evaluation for the expectation of _X_ . 

- ¯ 

- 2. **Penalty method** : in this case we choose a value _X_ − _x_[¯] and we accept to pay a penalty given by 

**==> picture [55 x 12] intentionally omitted <==**

where _λ_ ∈ R[+] is a proportionality coefficient. In this case the coherence principle is that _x_ ¯[¯][′] is not allowed if there exits a different value _X_ − _x_ ¯[¯][′] such that _λ(X_ − _x_ ¯[¯][′] _)_[2] is certainly less than _λ(X_ − _x_ ¯[¯] _)_[2] . The value _x_ ¯[¯] that we can choose is our evaluation of the expectation **P** _(X )_ . 

It can be shown that these two operative definitions are equivalent (see [1]). 

**Proposition 1.3.1** (Properties of the expectation) _Given a random number X, the expectation_ **P** _(X ) has the following properties:_ 

_1. monotonicity:_ inf _I (X )_ ≤ **P** _(X )_ ≤ sup _I (X );_ 

_2. linearity: if X_ = _α_ 1 _X_ 1 + · · · + _αn X n, then_ **P** _(X )_ = _α_ 1 **P** _(X_ 1 _)_ + · · · + _αn_ **P** _(X n)._ 

- _Proof_ 1. _Monotonicity_ : Assume that _x_ ¯ _<_ inf _I (X )_ , then for _λ <_ 0: 

**==> picture [70 x 10] intentionally omitted <==**

1.3 Expectation 

9 

If _x_ ¯ _>_ sup _I (X )_ , then for _λ >_ 0 we again get: 

**==> picture [72 x 10] intentionally omitted <==**

i.e. a certain loss. It follows that these choices are not coherent according to the 

**==> picture [107 x 10] intentionally omitted <==**

¯ 2 ¯ 2 then ⊢ � _X_ − _x_[¯] � _< (X_ − inf _I (x))_ or ⊢ � _X_ − _x_[¯] � _< (X_ − sup _I (x))_ respectively. In this case these choices are not coherent according to the second criterium. 

2. _Linearity_ : Let _Z_ = _X_ + _Y_ . Assume that we choose _z_ ¯ = **P** _(Z )_ , _x_ ¯ = **P** _(X )_ , _y_ ¯ = **P** _(Y )_ , then according to the bet method we are ready to accept any combination of bets on _X_ , _Y_ and _Z_ that gives a total gain 

**==> picture [199 x 25] intentionally omitted <==**

where _c_ 1, _c_ 2, _c_ 3 are arbitrary constants. If we choose 

**==> picture [64 x 7] intentionally omitted <==**

(so that the random part of _G_ cancels), then we have that the total gain is: _G_ = _c_ 3 _(x_ ¯ + _y_ ¯ −¯ _z)_ . Then if _x_ ¯ + _y_ ¯ −¯ _z_ = 0, one can choose _c_ 3 so that ⊢ _G <_ 0. In this case this choice is not coherent according to the first criterium. On the other side if we follow the penalty method we will pay a penalty proportional to 

**==> picture [316 x 12] intentionally omitted <==**

The orthogonal projection _P_[′] of _P_ = _(x_ ¯ _, y_ ¯ _,_ ¯ _z)_ on the plane _z_ = _x_ + _y_ has a distance less or equal to the distance of _P_ from every possible _(X, Y, Z )_ , that lies on the plane, with a strict inequality if _P_ does not lie on the plane. Therefore by the second criterium we obtain _z_ ¯ = _x_ ¯ + _y_ ¯. The proof that _Z_ = _αX_ , _α_ ∈ R, by the first or the second criterium is completely analogous. In general, if _X_ = _α_ 1 _X_ 1 + · · · + _αn X n_ , it follows that 

**==> picture [231 x 9] intentionally omitted <==**

The monotonicity of expectation implies that: 

⊢ _X_ ≥ _c_ =⇒ **P** _(X )_ ≥ _c_ ; 

> If _c_ 1 ≤ _c_ 2, ⊢ _c_ 1 ≤ _X_ ≤ _c_ 2 =⇒ _c_ 1 ≤ **P** _(X )_ ≤ _c_ 2; 

> ⊢ _X_ = _c_ =⇒ **P** _(X )_ = _c_ . 

1 Random Numbers 

10 

_Remark 1.3.2_ For unbounded random numbers _X_ (for which inf _I (X )_ = −∞, or sup _I (X )_ = ∞, or both) an evaluation of **P** _(X )_ is not necessarily finite or even may not exist. We refer to [1] for a discussion on the definition of the expectation for unbounded random numbers. 

## **1.4 Probability of Events** 

If _E_ is an event, i.e. a random number such that _I (E)_ ⊂{1 _,_ 0}, then its expectation **P** _(E)_ is also called _probability_ of _E_ . From monotonicity it follows that: 

1. the probability of an event _E_ is a number between 0 and 1, 0 ≤ **P** _(E)_ ≤ 1; 

2. _E_ ≡ 0 =⇒ **P** _(E)_ = 0; 

3. _E_ ≡ 1 =⇒ **P** _(E)_ = 1. 

When _E_ ≡ 1, _E_ is called _certain event_ . If _E_ ≡ 0, _E_ is called _impossible event_ . Furthermore for any given events _E_ 1, _E_ 2 we have that 

**==> picture [206 x 9] intentionally omitted <==**

and that 

**==> picture [127 x 9] intentionally omitted <==**

In general for a partition _E_ 1 _, . . . , En_ , i.e. if ⊢ _E_ 1 + · · · + _En_ = 1, we have 

**==> picture [61 x 28] intentionally omitted <==**

The function that assigns to the events of a partition their probabilities is called _probability distribution_ of the partition. If _E_ is logically dependent from the events { _E_ 1 _, . . . , En_ } of a partition, then we can express the probability of _E_ in terms of the probabilities of _E_ 1 _, . . . , En_ . Indeed we have 

**==> picture [50 x 23] intentionally omitted <==**

so that 

**==> picture [82 x 24] intentionally omitted <==**

Let us now compute the expectation of a random number _X_ with a finite number of possible values _I (X )_ = { _x_ 1 _, . . . , xn_ } in terms of the probabilities of events _Ei_ := _(X_ = _xi )_ . We use the convention that some proposition within brackets represents a quantity which is 1 when the proposition is true and 0 when it is false. We have: 

1.4 Probability of Events 

11 

**==> picture [219 x 28] intentionally omitted <==**

Indeed 

**==> picture [167 x 93] intentionally omitted <==**

where we have used the fact that _X Ei_ is a random number that is equal to _xi_ when _Ei_ = 1 and to 0 when _Ei_ = 0, i.e. _X Ei_ = _xi Ei_ . 

In general, if _φ_ is any function _φ_ : R → R, we have 

**==> picture [233 x 29] intentionally omitted <==**

Theproofiscompletelyanalogoustotheoneof (1.10),whichdealswiththeparticular case _φ(x)_ = _x_ . 

_Example 1.4.1_ Let _X_ be a random number representing the result of throwing a symmetric die with faces numbered from 1 to 6. By symmetry it is natural to assign the same probability (that must be[1] 6[) to all possible values. In this case:] 

**==> picture [123 x 30] intentionally omitted <==**

Note that in this case the expectation does not coincide with one of the possible values of _X_ . 

_Example 1.4.2_ Let us throw a symmetric coin. Let _X_ = 1 if the result is head and _X_ = 0 if we obtain tail. Also in this case by symmetry it is natural to assign the same probability (that must be equal to 2[1][) to both values. In this case] 

**==> picture [111 x 22] intentionally omitted <==**

1 Random Numbers 

12 

## **1.5 Uniform Distribution on Partitions** 

In some situations, for reasons of symmetry, it is natural to assign the same probability to all events of a partition. This is the case of hazard games. If the events _E_ 1 _, . . . , En_ are assigned the same probability, we say that the partition has the _uniform distribution_ . Since the probabilities of a partition add up to 1, we have then 

**==> picture [51 x 22] intentionally omitted <==**

Let _E_ an event which depends logically from the partition _E_ 1 _, . . . , En_ , then the probability of _E_ is given by: 

**==> picture [159 x 37] intentionally omitted <==**

In the case of uniform distribution on the partition, we have 

**==> picture [89 x 22] intentionally omitted <==**

This formula is commonly expressed by saying that the probability is given by the number of favorable cases (i.e. the elements _Ei_ contained in _E_ ), divided by the number of possible cases (i.e. the total number of _Ei_ ), as shown below: 

**==> picture [227 x 24] intentionally omitted <==**

This identity is valid only if the events of the partition are judged equiprobable. 

_Example 1.5.1_ A symmetric coin is thrown _n_ times. Let _X_ be the random number that counts the number of heads in the _n_ throws and let _Ei_ be the event that the _i_ th throw gives head. We consider the event 

**==> picture [101 x 24] intentionally omitted <==**

where _Q_ ranges over all constituents _E_ 1[∗] _[. . .][E] n_[∗][of] _[E]_[1] _[, . . . ,][ E][n]_[.][The][symmetry][of] the coin leads to assign the same probability to all constituents. The probability of _E_ is then obtained by formula (1.12). The possible cases are 2 _[n]_ since a constituent is determined by _n_ two-valued choices. 

1.5 Uniform Distribution on Partitions 

13 

_n_ The favorable cases are , since they are determined by choosing _k_ elements _k_ � � out of _n_ where the result head is obtained. Therefore 

**==> picture [73 x 25] intentionally omitted <==**

It follows from the properties of binomial coefficients that when _n_ is even, the largest value for **P** _(E)_ is obtained for _k_ = _[n]_ 2[. If] _[ n]_[ is odd, the largest value for] **[ P]** _[(][E][)]_[ is obtained] for _k_ = _[n]_[−][1] and _k_ = _[n]_[+][1] 2 2[.] 

_Example 1.5.2_ We perform _n_ drawings with replacement from an urn containing _N_ identical balls. In the urn there are _H_ white balls and _(N_ − _H )_ black balls. Let _X_ be the random number of white balls which is obtained after _n_ drawings. The set _I (x)_ of possible values of _X_ is clearly {0 _, . . . , n_ }. In order to compute **P** _(X_ = _k)_ for 0 ⩽ _k_ ⩽ _n_ we can use formula (1.12), provided that we assign by symmetry reasons the same probability to the _N[n]_ sequences of length _n_ that have exactly _k_ white balls; their number is 

**==> picture [91 x 25] intentionally omitted <==**

_n_ since the position of the _k_ white balls can be chosen in ways and after that we _k_ � � must choose a sequence of length _k_ from the set of _H_ white balls and one of lenght _n_ − _k_ from the set of _N_ − _H_ black balls. We have therefore 

**==> picture [148 x 26] intentionally omitted <==**

Let us now consider the same problem, in the case when the drawings are made without replacement. In this case _n_ must be less than or equal to _N_ , as we cannot perform more than _N_ drawings without replacement. Also _X_ has some extra constraints, as the number _X_ of the extracted white balls must be less than or equal to _H_ and the number _n_ − _X_ of extracted black balls must be less than or equal to _N_ − _H_ . Therefore 

**==> picture [172 x 10] intentionally omitted <==**

In this case the possible cases are represented by all possible sets of extracted balls. An event corresponds to a set of extracted balls. The number of possible cases is then 

**==> picture [31 x 25] intentionally omitted <==**

1 Random Numbers 

14 

Also here by symmetry it is natural to assign the same probability to all events. If we do so, we can apply formula (1.12) and get 

**==> picture [133 x 52] intentionally omitted <==**

for _k_ ∈ _I (X )_ , as the favorable cases are determined by a choice of _k_ elements from the _H_ white balls and _n_ − _k_ from the _N_ − _H_ black balls. 

We could instead consider as possible cases the set of sequences of length _n_ with distinct elements, i.e. we can take into account the order of the drawings. Of course in this case we have to take into account the order also when we count the favorable 

## **1.6 Conditional Probability and Expectation** 

Conditional expectation and probability are very important concepts of probability. We now introduce the definition of expectation and probability under the condition that an event takes place. Let _X_ be a random number and _H_ an event. Conditional expectation can be defined in an operative way as ordinary expectation using bets or penalties. 

1. **Bet method** : we have to choose a quantity with the agreement that we must be ready to accept any bet with gain 

**==> picture [74 x 9] intentionally omitted <==**

where _c_ is a constant (positive or negative). The chosen value is then our evaluation of the _conditional expectation_ of _X_ given by _H_ and denoted by **P** _(X_ | _H )_ . 

2. **Penalty method** : Here we have to choose a value _x_ ¯[¯] with the condition that we accept to pay a penalty. 

**==> picture [78 x 12] intentionally omitted <==**

where _λ_ is a _positive_ constant. Note that the penalty is null when the event _H_ does not take place, similarly as in the definition based on bets. According to this definition _x_ ¯[¯] is our evaluation of the conditional expectation **P** _(X_ | _H )_ of _X_ . 

It can be shown, as in the case of ordinary expectation, that the two definitions are equivalent. 

In the particular case when we consider an event _E_ we speak about the _conditional probability_ **P** _(E_ | _H )_ of _E_ given _H_ . 

15 

1.6 Conditional Probability and Expectation 

Let _I (X_ | _H )_ ⊆ _I (X )_ denote the set of possible values of _X_ when _H_ takes place. Conditional expectation enjoys the same properties as ordinary expectation, i.e. for _X, Y_ random numbers, _λ_ a constant and _H_ an event, we have: 

- inf _I (X_ | _H )_ ≤ **P** _(X_ | _H )_ ≤ sup _I (X_ | _H )_ ; 

- **P** _(X_ + _Y_ | _H )_ = **P** _(X_ | _H )_ + **P** _(Y_ | _H )_ ; 

- **P** _(λX_ | _H )_ = _λ_ **P** _(X_ | _H )_ , 

as it is easily obtained from the coherence principles. 

## **1.7 Formula of Composite Expectation and Probability** 

Let _X_ be a random number and _H_ an event, then 

**==> picture [219 x 9] intentionally omitted <==**

We call (1.13) the _formula of composite expectation_ . If _X_ is also an event, (1.13) is said to be the _formula of composite probability_ . In order to show that it follows from the coherence principle, let us put _z_ = _P(X H )_ , _x_ = _P(H )_ and _y_ = _P(X_ | _H )_ . Following the definition based on bets, this means that we are willing to accept any combination of bets with total gain: 

**==> picture [189 x 25] intentionally omitted <==**

where _c_ 1, _c_ 2 and _c_ 3 are arbitrary constants. As in previous cases, let us fix _c_ 1, _c_ 2 and _c_ 3 in such a way that the random part of _G_ cancels: _c_ 2 = − _c_ 3 and _c_ 1 = _c_ 2 _y_ . Then 

**==> picture [137 x 10] intentionally omitted <==**

If _z_ ̸= _xy_ , then it is possible to choose _c_ 2 so that ⊢ _G <_ 0. Therefore by coherence principle 

**==> picture [33 x 8] intentionally omitted <==**

Analogously this equality follows by using the definition based on penalty. If **P** _(H ) >_ 0, then 

**==> picture [85 x 23] intentionally omitted <==**

In the case of an event _E_ the formula 

**==> picture [80 x 23] intentionally omitted <==**

16 

1 Random Numbers 

has a logical meaning, as _E H_ is the logical product of _E_ and _H_ , i.e. the event that both _E_ and _H_ take place. In particular: 

**==> picture [145 x 24] intentionally omitted <==**

**==> picture [233 x 22] intentionally omitted <==**

## **1.8 Formula of Total Expectation and Total Probability** 

Given _X_ a random number and _H_ 1 _, . . . , Hn_ a partition, then 

**==> picture [225 x 28] intentionally omitted <==**

We call (1.14) the _fomula of total expectation_ . If _X_ is also an event, (1.14) is said to be the _formula of total probability_ . Indeed, 

**==> picture [175 x 60] intentionally omitted <==**

## **1.9 Bayes Formula** 

Let _E, H_ beevents with **P** _(H ) >_ 0. Byapplyingtwicetheformulaof total probability we obtain _Bayes’ formula_ : 

**==> picture [155 x 23] intentionally omitted <==**

This formula is a fundamental tool in statistical inference. 

_Example 1.9.1_ Consider an urn contain _N_ identical balls of which some are white and some are black. Let _Y_ be the random number of the white balls present in the urn (the composition of the urn is unknown). 

The events _Hi_ = _(Y_ = _i)_ , for _i_ = 0 _, . . . , N_ form a partition. Let _E_ be the event that we obtain a white ball in a drawing from the urn. Using the formula of total probability (1.14) we obtain: 

1.9 Bayes Formula 

17 

**==> picture [180 x 30] intentionally omitted <==**

Indeed if the composition of the urn is known, i.e. if we condition with respect to _Hi_ for some _i_ , we can apply usual symmetry considerations and get **P** _(E_ | _Hi )_ = _Ni_[.] In the case we assign to the partition _H_ 0 _, . . . , HN_ the uniform distribution 

**==> picture [126 x 23] intentionally omitted <==**

we get 

**==> picture [121 x 30] intentionally omitted <==**

Wenowevaluatetheprobabilitythat theurncontains _i_ whiteballs if wehaveextracted a white ball. This question is answered by Bayes’ formula: 

**==> picture [215 x 29] intentionally omitted <==**

We see that distribution on the partition conditional to the event that a white ball is drawn is no longer uniform, but it gives higher probabilities to compositions with a large number of white balls. 

## **1.10 Correlation Between Events** 

An event _E_ is said to be _positively correlated_ with the the event _H_ if 

**==> picture [71 x 9] intentionally omitted <==**

Analogously _E_ is said to be _negatively correlated_ with _H_ if 

**==> picture [71 x 9] intentionally omitted <==**

If **P** _(E_ | _H )_ = **P** _(E)_ , we say that _E_ is _non-correlated_ with _H_ . If _E_ is positively (resp. negatively) correlated with _H_ , the information that _H_ takes place increases (resp. decreases) our evaluation of the probability of _E_ . When _E_ is not correlated with _H_ , our evaluation does not change. 

When **P** _(H ) >_ 0 and **P** _(E) >_ 0, one can give a symmetric formulation of correlation as it follows from the formula of composite probability. _E_ and _H_ are said to be: 

1 Random Numbers 

18 

- _positively correlated_ if **P** _(E H ) >_ **P** _(E)_ **P** _(H )_ ; 

- _negatively correlated_ if **P** _(E H ) <_ **P** _(E)_ **P** _(H )_ ; 

- _non-correlated_ if **P** _(E H )_ = **P** _(E)_ **P** _(H )_ . 

If _E_ is positively correlated with _H_ , so is _E_[˜] . Indeed in this case 

**==> picture [187 x 12] intentionally omitted <==**

In the same way, if _E_ is non-correlated with _H_ , so is _E_[˜] . 

_Example 1.10.1_ We consider an urn with _H_ white balls and _N_ − _H_ black balls. We perform two drawings. Let _Ei_ be the event that a white ball is extracted at the _i_ th extraction, _i_ = 1 _,_ 2. For drawings with replacement we have 

**==> picture [93 x 22] intentionally omitted <==**

Indeed the urn composition in the two drawings is the same. In this case _E_ 1 and _E_ 2 are non-correlated, as by (1.12) 

**==> picture [133 x 24] intentionally omitted <==**

Let us now consider the case of drawings without replacement. We use again formula (1.12) to compute probabilities and conditional probabilities. We have **P** _(E_ 1 _)_ = _[H] N_ and by the formula of total probability (1.14) applied to the event _E_ 2 and the partition _E_ 1 _, E_[˜] 1 we get 

**==> picture [185 x 38] intentionally omitted <==**

Here **P** _(E_ 1 _)_ and **P** _(E_ 2 _)_ are both equal to _[H] N_[and] **[ P]** _[(][E]_[1] _[),]_ **[ P]** _[(][E]_[2] _[)]_[ are negatively corre-] lated, as 

**==> picture [145 x 22] intentionally omitted <==**

if 0 _< H < N_ . 

We say that two events are stochastically independent if 

**==> picture [105 x 10] intentionally omitted <==**

When **P** _(E_ 1 _) >_ 0 and **P** _(E_ 2 _) >_ 0 this definition coincides with non-correlation. When one or both of _E_ 1 and _E_ 2 have 0 probability, then _E_ 1 and _E_ 2 are stochastically independent, as in this case **P** _(E_ 1 _)_ **P** _(E_ 2 _)_ = 0 and 

1.10 Correlation Between Events 

19 

**==> picture [133 x 9] intentionally omitted <==**

The definition of stochastic independence extends to the case of an arbitrary number of events. 

**Definition 1.10.2** The events _E_ 1 _, . . . , En_ are said to be _stochastically independent_ if for every subset { _i_ 1 _, . . . , ik_ } in {1 _, . . . , n_ } we have 

**==> picture [236 x 11] intentionally omitted <==**

We remark that in general _n_ events are not stochastically independent if the events are only pairwise stochastically independent. 

We shall see that if the events _E_ 1 _, . . . , En_ are stochastically independent, then the events _E_ 1[∗] _[, . . .][,][ E] n_[∗][are][stochastically][independent][for][every][possible][choice][of] _Ei_[∗][between] _[E][i]_[and] _[E]_[˜] _[i]_[, for] _[ i]_[=][ 1] _[, . . . ,][ n]_[.] 

**Definition 1.10.3** Let _H_ = { _H_ 1 _, . . . , Hn_ } be a partition. The events _E_ 1, _E_ 2 are said to be _stochastically independent conditionally to the partition H_ if 

**==> picture [225 x 9] intentionally omitted <==**

_Example 1.10.4_ Let us consider an urn with unknown composition containing _N_ identical balls, of which some are white and some are black. Let _Y_ be the random number of white balls in the urn. We perform two drawings with replacement. Let _Ei_ , _i_ = 1 _,_ 2, be the event that in the _i_ th drawing we extract a white ball. 

Consider the partition 

**==> picture [120 x 10] intentionally omitted <==**

It is easy to see that the events _E_ 1 and _E_ 2 are stochastically independent conditionally to the partition _H_ . We want to see whether _E_ 1 and _E_ 2 are stochastically independent, assuming that we assign the uniform distribution to _H_ , i.e. **P** _(Hi )_ = _N_ 1+1[for] _[i]_[=] 0 _,_ 1 _, . . . , N_ . We compute: 

1. the probability of the first drawing: 

**==> picture [122 x 117] intentionally omitted <==**

1 Random Numbers 

20 

2. the probability of the second drawing: 

**==> picture [88 x 22] intentionally omitted <==**

3. the probability that we draw a white ball in both drawings: 

**==> picture [176 x 101] intentionally omitted <==**

Using the fact that 

**==> picture [117 x 11] intentionally omitted <==**

we have 

**==> picture [310 x 30] intentionally omitted <==**

and 

**==> picture [182 x 25] intentionally omitted <==**

For _N_ →+∞, **P** _(E_ 1 _E_ 2 _)_ tends to[1] _[N][,][ E]_[1][and] _[E]_[2] 3[. Therefore at least for large] are positively correlated. This shows that stochastic independence conditionally to a partition does not imply stochastic independence. 

## **1.11 Stochastic Independence and Constituents** 

**Proposition 1.11.1** _The events E_ 1 _, . . . , En are stochastically independent if and only if_ 

**==> picture [218 x 11] intentionally omitted <==**

**==> picture [208 x 11] intentionally omitted <==**

1.11 Stochastic Independence and Constituents 

21 

_Proof_ ⇒ _)_ Let _Q_ = _E_ 1[∗][· · ·] _[ E] n_[∗][be][a][constituent][of] _[E]_[1] _[, . . .][,][ E][n]_[.][Developing][the] products, we can express _Q_ as a polynomial _φ_ of _E_ 1 _, . . . , En_ where the degree in every variable is 1: 

**==> picture [115 x 11] intentionally omitted <==**

For example, consider the constituent _Q_ of the events _E_ 1 _, E_ 2 _, E_ 3 given by 

**==> picture [213 x 12] intentionally omitted <==**

Here _φ(x_ 1 _, x_ 2 _, x_ 3 _)_ = _x_ 2 _x_ 3 − _x_ 1 _x_ 2 _x_ 3 = _(_ 1 − _x_ 1 _)x_ 2 _x_ 3. 

If the events _E_ 1 _, . . . , En_ are stochastically independent, the probabilities of products factorize into products of probabilities so that 

**==> picture [130 x 40] intentionally omitted <==**

where the last equality is obtained by collecting terms in _φ_ and using that **P** _(E_[˜] _i )_ = 1 − **P** _(Ei )_ . In the example _Q_ = _E_[˜] 1 _E_ 2 _E_ 3. We have 

**==> picture [288 x 61] intentionally omitted <==**

⇐ _)_ We assume that (1.16) holds for all constituents of the events _E_ 1 _, . . . , En_ . Let { _i_ 1 _, . . . , ik_ } ⊂{1 _, . . . , n_ } and { _j_ 1 _, . . . , jn_ − _k_ } = {1 _, . . . , n_ } \ { _i_ 1 _, . . . , ik_ }. Then 

**==> picture [218 x 56] intentionally omitted <==**

where the sum ranges over all possible choices of _E[⋆] jl_[for] _[ l]_[=][1] _[, . . . ,][ n]_[−] _[k]_[.][By] collecting terms we get: 

**==> picture [316 x 27] intentionally omitted <==**

since the last _n_ − _k_ factors are all equal to 1. □ 

1 Random Numbers 

22 

## **1.12 Covariance and Variance** 

Given two random numbers _X_ and _Y_ , the _covariance_ between _X_ and _Y_ is defined by 

**==> picture [171 x 10] intentionally omitted <==**

_X_ and _Y_ are said to be: 

- _positively correlated_ if **cov** _(X, Y ) >_ 0; 

- _negatively correlated_ if **cov** _(X, Y ) <_ 0; 

- _non-correlated_ if **cov** _(X, Y )_ = 0. 

By developing the product in the definition of the covariance, we obtain: 

**==> picture [319 x 9] intentionally omitted <==**

The _variance_ of a random number _X_ is defined by 

**==> picture [85 x 11] intentionally omitted <==**

Other notations for the variance of _X_ are **var** _(X )_ and **D** _(X )_ . From the two expressions for the covariance we get two expressions for the variance: _**σ**_[2] _(X )_ = **P** _(X_[2] _)_ − **P** _(X )_[2] and _**σ**_[2] _(X )_ = **P** � _(X_ − **P** _(X ))_[2][�] . From the second expression we see that 

**==> picture [49 x 11] intentionally omitted <==**

as it is the expectation of a non-negative random number. We also define: 

- _quadratic expectation_ : 

**==> picture [79 x 13] intentionally omitted <==**

- _standart deviation_ : 

**==> picture [149 x 14] intentionally omitted <==**

**Proposition 1.12.1** (Properties of covariance and variance) _Covariance and variance satisfy the following properties:_ 

_1. bilinearity:_ 

**==> picture [244 x 10] intentionally omitted <==**

_2. behavior with respect to linear transformations:_ 

**==> picture [237 x 34] intentionally omitted <==**

1.12 Covariance and Variance 

23 

_Proof_ 1. From the definition of covariance we have 

**==> picture [316 x 55] intentionally omitted <==**

2. Again from the definition of covariance and the linearity of the expectation we have: 

**==> picture [313 x 54] intentionally omitted <==**

**Proposition 1.12.2** (Variance of the sum of random numbers) _Let X_ 1 _, . . . , X n n be random numbers, then:_ 

**==> picture [225 x 72] intentionally omitted <==**

_Proof_ By the bilinearity property (1.17) we have: 

**==> picture [288 x 90] intentionally omitted <==**

## **1.13** 

It is useful to introduce an index of the correlation of two random numbers _X, Y_ , called _correlation coefficient_ . As we shall see, it has the property that if _X_ and _Y_ correspond to observed quantities, it does not depend on the units of measure of _X_ and _Y_ . 

1 Random Numbers 

24 

**Definition 1.13.1** For _X, Y_ random numbers with _**σ** (X ) >_ 0, _**σ** (Y ) >_ 0 the _correlation coefficient_ of _X_ and _Y_ is defined by 

**==> picture [98 x 24] intentionally omitted <==**

Let us state two important properties of the _correlation coefficient_ : 

1. If _X, Y_ are random numbers with _**σ** (X ) >_ 0, _**σ** (Y ) >_ 0 and _a, b, c, d_ are constants with _a_ ̸= 0 and _c_ ̸= 0, we have 

**==> picture [164 x 10] intentionally omitted <==**

where sgn _(x)_ = 1 for _x >_ 0 and sgn _(x)_ = −1 for _x <_ 0. 

_Proof_ By using the properties (1.18) and (1.19) we get 

**==> picture [271 x 81] intentionally omitted <==**

2. −1 ≤ _**ρ** (X, Y )_ ≤ 1. Let 

**==> picture [159 x 23] intentionally omitted <==**

These are the so-called standardized random numbers: they are obtained from _X, Y_ by means of suitable linear transformation such that **P** _(X_[∗] _)_ = 0, **P** _(Y_[∗] _)_ = 0 and _**σ**_[2] _(X_[∗] _)_ = 1, _**σ**_[2] _(Y_[∗] _)_ = 1 by using linearity of the expectation and (1.19). By (1.18) we get 

**==> picture [162 x 24] intentionally omitted <==**

Computing the variance of _X_[∗] + _Y_[∗] using Proposition 1.12.1 we get: 

**==> picture [228 x 27] intentionally omitted <==**

25 

1.13 

so that _**ρ** (X, Y )_ ≥−1. Similarly computing the variance of _X_[∗] − _Y_[∗] , we obtain 

**==> picture [244 x 27] intentionally omitted <==**

so that _**ρ** (X, Y )_ ≤ 1. 

## **1.14 Chebychev’s Inequality** 

The Chebychev’s inequality allows to estimate the probability that a random number takes value far from its expectation. It can be formulated in two ways: 

1. Let _X_ be a random number with _PQ(X ) >_ 0. For every _t >_ 0 

**==> picture [103 x 22] intentionally omitted <==**

2. Let _X_ be a random number with _**σ**_[2] _(X ) >_ 0. Let _m_ = **P** _(X )_ , ∀ _t >_ 0: 

**==> picture [115 x 22] intentionally omitted <==**

_Proof_ 1. Let _E_ be the event _E_ = �| _X_ | ≥ _t PQ(X )_ �. We compute **P** � _X_[2][�] using the formula of total expectation with respect to the partition _E, E_[˜] : 

**==> picture [191 x 19] intentionally omitted <==**

Since _X_[2] is non-negative, the last term on the right-hand side is non-negative. Moreover inf _I (X_[2] | _E)_ ≥ _t_[2] . Then _PQ(X )_[2] = _t_[2] _P(X )_[2] in force of the definition of _E_ . Therefore we have **P** _(X )_[2] ≥ _t_[2] **P** _(X_[2] _)P(E)_ . This implies the first inequality. 

2. The second inequality follows from the first by applying it to the random number _Y_ = _X_ − _m_ and using that **P** _Q(Y )_ = _**σ** (X )_ . □ 

## **1.15 Weak Law of Large Numbers** 

**Theorem 1.15.1** _(Weak law of large numbers). Let (X n)n_ =1 _,_ 2 _,... be a sequence of random numbers such that all have the same expectation,_ **P** _(Xi )_ = _m, the same variance_ _**σ**_[2] _(Xi )_ = _**σ**_[2] _and_ **cov** _(Xi , X j )_ = 0 _,_ ∀ _i, j with i_ ̸= _j. If we put Sn_ = _X_ 1 + · · · + _X n, we have that for all λ >_ 0 

26 

1 Random Numbers 

**==> picture [127 x 25] intentionally omitted <==**

_Proof_ The proof is based on the second form of Chebychev’s inequality. First we compute the expectation of _[S] n[n]_[:] 

**==> picture [174 x 25] intentionally omitted <==**

and its variance 

**==> picture [253 x 26] intentionally omitted <==**

where we have used Proposition 1.12.2 and the fact that random numbers of the sequence are pairwise uncorrelated. From the second form of Chebychev’s inequality we get 

**==> picture [123 x 25] intentionally omitted <==**

**==> picture [333 x 83] intentionally omitted <==**

that tends to 0 as _n_ →+∞. 

> [+] _[ E][n]_ The quantity _[S][n][E]_[1][ + · · ·] is called _frequence_ . In this case the weak law _n_[=] _n_ of large numbers shows that for a large sequence of trials (events) the frequence of success is close to the probability of a single event with large probability. 

_Example 1.15.2_ In particular one can apply the weak law of large numbers to the case of a sequence of uncorrelated events _(Ei )i_ =1 _,_ 2 _,..._ with the same probability **P** _(Ei )_ = _p_ . Note that for an event _Ei_ , 

**==> picture [237 x 12] intentionally omitted <==**

so the _Ei_ ’s have automatically the same variance. Hence for all _λ >_ 0 we have 

**==> picture [99 x 25] intentionally omitted <==**

for _n_ →∞. 

## **Chapter 2 Discrete Distributions** 

## **2.1 Random Numbers with Discrete Distribution** 

The distribution of a random number _X_ is said to be _discrete_ if there is a finite or enumerable set _A_ ⊂ _I (X )_ such that **P** _(X_ ∈ _A)_ = 1. This is obviously the case when _I (X )_ is itself finite or enumerable, since in this case we may take _A_ = _I (X )_ . Let _A_ = { _x_ 1 _, x_ 2 _, . . ._ } and define _p(xi )_ = **P** _(X_ = _xi )_ . In the examples of discrete distributions that we shall consider, we always have 

**==> picture [61 x 29] intentionally omitted <==**

This property is not a consequence of the basic properties of expectation that we have derived from the coherence principles (from linearity and monotonicity we only get that[�] _i_[∞] =1 _[p][(][x][i][)]_[≤][1). It can be considered as a regularity property of the] expectation. See [dF] for a thorough discussion of this problem. In the following we introduce some of the most common discrete distributions. 

## **2.2 Bernoulli Scheme** 

A simple and useful model from which some discrete distributions can be derived is the _Bernoulli scheme_ . It can be thought of as a potentially infinite sequence of trials, each of them with two possible outcomes called success and failure. Each trial is performed in the same known conditions and we assume that there is no influence between different trials. Formally a _Bernoulli scheme_ with parameter _p,_ 0 _< p <_ 1, is a sequence _E_ 1 _, E_ 2 _, . . ._ of stochastically independent equiprobable events with **P** _(E_ 1 _)_ = _p_ . 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_2 

27 

2 Discrete Distributions 

28 

_Example 2.2.1_ A concrete example for which one can use as a model a Bernoulli scheme with _p_ = 2[1][is][a][sequence][of][throws][of][a][symmetric][coin,][where] _[E][i]_[is][the] event that one gets head at the _i_ th throw. 

## **2.3 Binomial Distribution** 

Given a Bernoulli scheme _(Ei )i_ ∈N with **P** _(Ei )_ = _p_ , let _Sn_ the random number of successes in the first _n_ trials. _Sn_ can be written as 

**==> picture [87 x 10] intentionally omitted <==**

The set of possible values of _Sn_ is _I (Sn)_ = {0 _, . . . , n_ }. 

Let us compute, using the constituents of the events _E_ 1 _, . . . , En_ , the probability distribution of _Sn_ : 

**==> picture [117 x 24] intentionally omitted <==**

We must determine the probability of a constituent of _I_ type with respect to the event _(Sn_ = _k)_ . An example of such a constituent is 

**==> picture [221 x 12] intentionally omitted <==**

that is the event that _k_ successes are obtained in the first _k_ trials, whereas the remaining _n_ − _k_ trials yield failures. 

Analogously,anyotherconstituentof _I_ typewillbeaproductofthesamekindasin (2.1). Since the events are stochastically independent, in force of Proposition 1.11.1, every constituent _Q_ of _I_ type has the same probability, given by 

**==> picture [217 x 29] intentionally omitted <==**

In order to compute **P** _(Sn_ = _k)_ we must therefore multiply this value times the _n_ number of constituents of _I_ type. This is equal to , that is the number of ways _k_ � � of choosing a subset of _k_ elements out of _n_ trials. Therefore we have 

**==> picture [141 x 25] intentionally omitted <==**

_Sn_ is said to have _binomial distribution_ Bn _(n, p)_ with parameters _n, p_ . It is easy to check that[�] _[n] k_ =0 **[P]** _[(][S][n]_[=] _[k][)]_[=][1,][as][it][must][be][since][the][events] _(Sn_ = _k)_ , _k_ = 0 _, . . . , n_ , make up a partition. Indeed, using Newton’s formula, we have: 

2.3 Binomial Distribution 

29 

**==> picture [187 x 28] intentionally omitted <==**

The simplest way to compute the expectation of _Sn_ is through the linearity of expectation: 

**==> picture [191 x 29] intentionally omitted <==**

_Example 2.3.1_ Consider an urn containing _N_ identical balls, of which _H_ are white and _N_ − _H_ are black. We perform a sequence of _n_ drawings with replacement. It is easy to check that by symmetry the sequence of events _(Ei )i_ = 1 _,_ 2 _, ..._ where _Ei_ = _(_ a white ball is drawn at the _i_ th drawing _)_ makes up a Bernoulli scheme, with parameters _p_ = _[H] N_[. Indeed for 1][ ≤] _[i]_[1] _[<][ i]_[2] _[< . . . <][ i][k]_ 

**==> picture [133 x 27] intentionally omitted <==**

where the possible cases correspond to the _N[k]_ sequences of balls that may be drawn in the drawings _i_ 1 _, . . . , ik_ , whereas the favorable cases correspond to the _H[k]_ sequences where white balls are drawn. 

## **2.4 Geometric Distribution** 

Let _(Ei )i_ = 1 _,_ 2 _, ..._ be a Bernoulli scheme; let _T_ be the random number representing the number of the trial when the first success is obtained, i.e. _T_ = min{ _n_ | _En_ = 1}. The set of possible values of _T_ is given by: 

**==> picture [97 x 10] intentionally omitted <==**

It is easy to see that **P** _(T_ = ∞ _)_ = 0 since for all _n >_ 0, _(T_ = ∞ _)_ ⊆ _E_[˜] 1 _. . . E_[˜] _n_ so that **P** _(T_ = ∞ _)_ ≤ **P** _(E_[˜] 1 _. . . E_[˜] _n)_ = _(_ 1 − _p)[n]_ for every _n_ . Let us compute the probability distribution of _T_ for finite values: 

**==> picture [319 x 18] intentionally omitted <==**

_T_ is said to have _geometric distribution_ with parameter _p_ . Using the formula for the sum of geometric series (see Appendix G.1), one verifies that 

**==> picture [309 x 30] intentionally omitted <==**

2 Discrete Distributions 

30 

The expectation of _T_ can be computed by an extension of formula (1.10) to the case of enumerable set of values. This can be justified (providing that the series converges) as a regularity property, thinking that _T_ can be approximated with random numbers with a finite but arbitrarily large number of values. We then get 

**==> picture [312 x 30] intentionally omitted <==**

where we used that for | _x_ | _<_ 1 

**==> picture [285 x 31] intentionally omitted <==**

The geometric distribution is said to be “ _memoryless_ ”. Indeed for _m >_ 0, _n >_ 0 

**==> picture [153 x 10] intentionally omitted <==**

i.e. the conditional probability of no success up and including the _(m_ + _n)_ th trial given that there was no success up and including the _n_ th trial is equal to the probability of no success up and including the _m_ trial: everything starts from scratch. We have namely that 

**==> picture [281 x 24] intentionally omitted <==**

But **P** _(T > n)_ = _(_ 1 − _p)[n]_ since _(T > n)_ = _E_[˜] 1 − _E_[˜] _n_ . Hence 

**==> picture [267 x 25] intentionally omitted <==**

## **2.5 Poisson Distribution** 

A random number _X_ is said to have _Poisson distribution_ with parameters _λ_ , _λ_ ∈ R+, if _I (X )_ = N and 

**==> picture [83 x 24] intentionally omitted <==**

As in the case of a geometric distribution[�] _i_[+∞] =0 **[P]** _[(][X]_[=] _[ i][)]_[=][ 1. Indeed] 

**==> picture [227 x 30] intentionally omitted <==**

2.5 Poisson Distribution 

31 

In order to compute the expectation, we use the extension of the formula for random numbers with a finite number of possible values to the case of a enumerable set of possible values as we did for geometric distribution and as we will do in similar cases (provided that the series is convergent). We obtain 

**==> picture [236 x 65] intentionally omitted <==**

## **2.6 Hypergeometric Distribution** 

Consider an urn containing _N_ balls of which _H_ are white and _N_ − _H_ black, where 0 _< H < N_ . We perform _n_ drawings without replacement from the urn with _n_ ≤ _N_ . Let _X_ be the random number that counts the number of white balls in the sample that we draw. 

Since we perform drawings without replacement, _X_ is less than or equal to _H_ and _n_ − _X_ , the number of black balls in the sample, is less than or equal to _N_ − _H_ . From this it follows that the set of possible values of _X_ is given by 

**==> picture [168 x 9] intentionally omitted <==**

Let _i_ ∈ _I (X )_ . Due to the symmetry of the situation with respect to interchange of balls, we evaluate **P** _(X_ = _i)_ using formula (1.12). When defining possible cases and consequently favorable cases, we can consider the set of the _n_ drawn balls, i.e. we can avoid to consider the order of drawings, as the event does not involve the order. In this way the possible cases correspond to the subset of size _n_ from a set of _N_ elements: 

**==> picture [115 x 25] intentionally omitted <==**

A sample with _i_ white balls contains _(n_ − _i)_ black balls. The number of favorable cases that correspond to such samples is therefore given by: 

**==> picture [172 x 25] intentionally omitted <==**

The random number _X_ is said to have _hypergeometric distribution_ with parameters _n, H, N_ . By the former discussion we have: 

2 Discrete Distributions 

32 

**==> picture [133 x 52] intentionally omitted <==**

In order to compute the expectation of _X_ , it is convenient to decompose it as 

**==> picture [46 x 29] intentionally omitted <==**

where _Ei_ is the event that a white ball is chosen at _i_ th drawing. Therefore by the linearity of the expectation 

**==> picture [125 x 9] intentionally omitted <==**

In the evaluation of **P** _(Ei )_ we can still use symmetry by interchange of balls, but when defining possible cases we must take into account the order, since the event depends on the order of the drawings. Possible cases correspond to sequences of length _n_ of distinct elements from a set of _N_ elements. Their number is _Dn[N]_ = _(N )n_ = _N (N_ − 1 _)_ − _(N_ − _n_ + 1 _)_ . Favorable cases correspond to those sequences that have a white ball at the _i_ th place. This ball can be chosen in _H_ ways. The remaining balls form a sequence of lenght _n_ − 1 of distinct elements from a set of _N_ − 1 elements. Therefore 

**==> picture [192 x 27] intentionally omitted <==**

and 

**==> picture [57 x 22] intentionally omitted <==**

## **2.7 Independence of Partitions** 

Two partitions _H_ = _(H_ 1 _, . . . , Hm)_ , _L_ = _(L_ 1 _, . . . , L n)_ are said to be _stochastically independent_ if for every _i, j_ with 1 ≤ _i_ ≤ _m_ , 1 ≤ _j_ ≤ _n_ 

**==> picture [113 x 13] intentionally omitted <==**

Stochastic independence can be extended to the case of _r_ partitions _H_ 1 _, . . . , Hr_ . Consider the partitions 

**==> picture [90 x 14] intentionally omitted <==**

for 1 ≤ _l_ ≤ _r_ . _H_ 1 _, . . . , Hr_ are said to be _stochastically independent_ if for every _i_ 1 _, . . . , ir_ with 1 ≤ _il_ ≤ _nl, . . . ,_ 1 ≤ _l_ ≤ _r_ 

2.7 Independence of Partitions 

33 

**==> picture [179 x 19] intentionally omitted <==**

Partitions can be thought as _pluri-events_ , with a certain number of possible results, such as in the case of drawings from an urn containing balls of several colors. In the case of partitions with two events, one can select an event from each partition. In this case stochastic independence of partitions is equivalent to stochastic independence of the selected events. 

## **2.8 Generalized Bernoulli Scheme** 

Let _H_ 1 _, H_ 2 _, . . ._ be a sequence of partitions, each composed by _r_ events, _Hi_ = _E_ 1 _[(][i][)][, . . .][,][ E] r[(][i][)]_ for _i_ ≥ 1. We assume that _H_ 1 _, . . . , Hn_ are stochastically inde� � pendent for every _n_ and that **P** _(Ek[(][i][)][)]_[=] _[p][k]_[,] _[k]_[=][1] _[, . . . ,][r]_[,][for][all] _[i]_[≥][1,][with] _p_ 1 + · · · + _pr_ = 1. The sequence _H_ 1 _, H_ 2 _, . . ._ is called a _generalized Bernoulli scheme_ . In the case _r_ = 2 a generalized Bernoulli scheme is equivalent to the ordinary Bernoulli scheme _(F_ 1 _, F_ 2 _, . . .)_ where _Fi_ = _E_ 1 _[(][i][)]_ with parameter _p_ = _p_ 1. We can represent a generalized Bernoulli scheme in an array: 

**==> picture [64 x 93] intentionally omitted <==**

where the events belonging to the same column are equiprobable, whereas the events of each row constitute stochastically independent partitions. 

## **2.9 Multinomial Distribution** 

Starting from a generalized Bernoulli scheme, as defined in Sect. 2.2, we can now define the _multinomial distribution_ in the same way as the binomial distribution can be defined starting from an ordinary Bernoulli scheme. Given _n >_ 0, let us consider the random numbers _Y_ 1 _, . . . , Yr_ defined by 

**==> picture [117 x 29] intentionally omitted <==**

2 Discrete Distributions 

34 

In the array of the previous section, the _Yl_ ’s are obtained by adding up the events along the columns. We have 

**==> picture [169 x 43] intentionally omitted <==**

The idea of constituents can be extended in a natural fashion from events to partitions. A _constituent_ of the partition _H_ 1 _, . . . , Hn_ is an event of the form 

**==> picture [59 x 12] intentionally omitted <==**

where _H_ ∗ _[i]_[is an event of the partition] _[ H][i]_[. If] _[ H]_[1] _[, . . . ,][ H][n]_[ are stochastically independent] (as in the case of generalized Bernoulli scheme) we have: 

**==> picture [109 x 13] intentionally omitted <==**

We want to compute 

**==> picture [102 x 10] intentionally omitted <==**

for _k_ 1 ≥ 0 _, kr_ ≥ 0 such that _k_ 1 + · · · + _kr_ = _n_ . We can decompose this probability in terms of constituents of I type: 

**==> picture [155 x 23] intentionally omitted <==**

where _Q_ varies among the constituents of I type contained in the event _(Y_ 1 = _k_ 1 _, . . . , Yr_ = _kr )_ . In the product defining a constituent of I type there will be _kl_ events of index _l_ with 1 ≤ _l_ ≤ _r_ . Therefore since the partitions are stochastically independent, the probability of a constituent of I type is given by: 

**==> picture [89 x 13] intentionally omitted <==**

The number of constituents of I type is equal to the way of partitioning a set of _n n_ ! elements into _r_ subsets with _k_ 1 _, . . . , kr_ elements, i.e. _k_ 1! _. . . kr_ ![. We have therefore:] 

**==> picture [299 x 37] intentionally omitted <==**

The multinomial distribution depends on the parameters _r, p_ 1 _, . . . , pr_ −1, since _pr_ = 1 −[�] _[r] i_ =[−] 1[1] _[p][i]_[. For] _[ r]_[=][ 2 the multinomial distribution reduces to the binomial one.] 

35 

2.10 Stochastic Independence for Random Numbers … 

## **2.10 Stochastic Independence for Random Numbers with Discrete distribution** 

Let _X_ and _Y_ be two random numbers with _I (X )_ = { _x_ 1 _, . . . , xm_ } and _I (Y )_ = { _y_ 1 _, . . . , yn_ }. We consider the partitions _H_ and _K_ generated by the events _Hi_ = _(X_ = _xi )_ , for _i_ = 1 _, . . . , m_ , and _K j_ = _(Y_ = _y j )_ , for _j_ = 1 _, . . . , n_ . 

The random numbers _X_ and _Y_ are said to be _stochastically independent_ if the partitions _H_ and _K_ are stochastically independent. 

## **2.11 Joint Distribution** 

Let us consider two random numbers _X_ and _Y_ , that we can look at as a _random vector (X, Y )_ , assuming a finite number of possible values _I (X, Y )_ . If _I (X )_ = { _x_ 1 _, . . . , xm_ } and _I (Y )_ = { _y_ 1 _, . . . , yn_ } we define the _joint distribution_ of _X_ and _Y_ . This is the function 

**==> picture [126 x 10] intentionally omitted <==**

defined on _I (X )_ × _I (Y )_ . We can associate to it the matrix 

**==> picture [121 x 43] intentionally omitted <==**

The _marginal distribution_ of _X_ is the function 

**==> picture [82 x 10] intentionally omitted <==**

for _i_ = 1 _, . . . , m_ . The marginal distribution can be obtained from the joint distribution: 

**==> picture [218 x 30] intentionally omitted <==**

i.e. adding up the elements on the rows of the matrix. It is called marginal because it is customarily written at the margin of the matrix. Similarly the _marginal distribution_ of _Y_ is defined by: 

**==> picture [152 x 29] intentionally omitted <==**

36 

2 Discrete Distributions 

It follows that two random numbers _X_ and _Y_ are stochastically independent if and only if 

**==> picture [218 x 11] intentionally omitted <==**

for _i_ = 1 _, . . . , m_ and _j_ = 1 _, . . . , n_ . Given _ψ_ : R[2] −→ R, the expectation of the random number _Z_ = _ψ(X, Y )_ can be obtained from the joint distribution of _X, Y_ : 

**==> picture [269 x 30] intentionally omitted <==**

The proof is completely analogous to that one in the case of a single random number. For example, we can compute **P** _(XY )_ : 

**==> picture [172 x 30] intentionally omitted <==**

If _X_ and _Y_ are stochastically independent and _φ_ 1 _, φ_ 2 are two real functions _φi_ : R −→ R with _i_ = 1 _,_ 2, we have that 

**==> picture [245 x 10] intentionally omitted <==**

Indeed 

**==> picture [242 x 105] intentionally omitted <==**

## **2.12 Variance of Discrete Distributions** 

We compute the variances of the distributions that we have previously introduced. 

1. _Variance of an event_ : 

**==> picture [266 x 13] intentionally omitted <==**

where we use that for an event _E_[2] = _E_ since _E_ can take only values 0 and 1. 

2.12 Variance of Discrete Distributions 

37 

2. _Binomial distribution_ : For _X_ with binomial distribution with parameters _nx_ and _p_ , we use the representation _X_ = _E_ 1 + _. . ._ + _En_ , where the _Ei_ ’s are stochastically independent and hence pairwise uncorrelated. We get: 

**==> picture [198 x 29] intentionally omitted <==**

3. _Geometric distribution_ : we need to compute **P** _(X_[2] _)_ as we have already computed: 

**==> picture [129 x 29] intentionally omitted <==**

Hence 

**==> picture [314 x 168] intentionally omitted <==**

Therefore the variance of the geometric distribution is given by 

**==> picture [154 x 24] intentionally omitted <==**

4. _Poisson distribution_ : if _X_ has Poisson distribution with parameter _λ_ , we have: 

**==> picture [314 x 64] intentionally omitted <==**

where we have used the computation of the expectation of the Poisson distribution. 

2 Discrete Distributions 

38 

We have then 

**==> picture [191 x 12] intentionally omitted <==**

5. _Hypergeometric distribution_ : with the notation of Sect. 2.6, we use the representation _X_ = _E_ 1 +· · · + _En_ . The events _Ei_ ’s in this case are not stochastically independent and are actually pairwise negatively correlated. Indeed, for 0 _< H < N_ for every pair _i, j_ with _i_ ̸= _j_ , we have: 

**==> picture [238 x 22] intentionally omitted <==**

as 

**==> picture [264 x 28] intentionally omitted <==**

Here we have used formula (1.12); possible cases are sequences with no repetition of length _n_ from a set of _N_ elements, whereas in counting favorable cases we first select two different white balls for the _i_ th and the _j_ th drawings and then the remaining _n_ − 2 balls from a set of _N_ − 2 elements. 

The variance of _X_ is then obtained by means of the formula for the variance of the sum of _n_ random numbers: 

**==> picture [288 x 63] intentionally omitted <==**

where _n(n_ − 1 _)_ is the number of ordered pairs _i, j_ , with _i_ ̸= _j_ , which can be chosen out of {1 _, . . . , n_ }. 

## **2.13 Non-correlation and Stochastic Independence** 

Let us consider two random numbers _X_ and _Y_ with discrete joint distribution given by: 

**==> picture [157 x 10] intentionally omitted <==**

and marginal distributions given by: 

**==> picture [184 x 34] intentionally omitted <==**

2.13 Non-correlation and Stochastic Independence 

39 

_X_ and _Y_ are non-correlated if 

**==> picture [85 x 10] intentionally omitted <==**

i.e. if 

**==> picture [151 x 23] intentionally omitted <==**

Moreover, the following relations are satisfied: 

**==> picture [199 x 25] intentionally omitted <==**

**==> picture [70 x 24] intentionally omitted <==**

Assume that we want to find values _pi, j_ of the joint distribution, such that _X_ and _Y_ are non-correlated and have two fixed marginal distributions { _pi_ } _i_ =1 _,...,m_ and � _q j_ � _j_ =1 _,...,n_[.] We observe first of all that _pi, j_ must satisfy the relation[�] _i, j[p][i][,][ j]_[=][1. In order to] determine the marginal distributions we must verify other additional _(m_ −1 _)_ + _(n_ −1 _)_ linear relations. We have _(m_ −1 _)_ + _(n_ −1 _)_ and not _m_ + _n_ , since once _(m_ −1 _)_ + _(n_ −1 _)_ relations are satisfied, the last two follow from the fact that[�] _i, j[p][i][,][ j]_[=][ 1,][ �] _i[p][i]_[=][ 1,] � _j[q][ j]_[=][ 1. Finally in order to impose non-correlation, an extra linear relation must] be verified on the _pi, j_ ’s: 

**==> picture [105 x 24] intentionally omitted <==**

where _m_ 1 =[�] _i[m][x][i][ p][i]_[and] _[m]_[2][=][�] _[n] j[y][ j][q][ j]_[.][We][have][therefore][a][system][of][1][+] _(m_ − 1 _)_ + _(n_ − 1 _)_ + 1 = _m_ + _n_ linear equations for _mn_ unknowns. This system has the solution _pi, j_ = _pi q j_ , for which _X_ and _Y_ are stochastically independent. This will be the only solution if the number of linearly independent equations is equal to the number of the unknowns, i.e. if _m_ + _n_ = _mn_ , or _mn_ − _m_ − _n_ = _(m_ −1 _)(n_ −1 _)_ −1 = 0. This happens only if _m_ = _n_ = 2. It follows that non-correlation does not imply in general stochastic independence. If _m_ = _n_ = 2, then there is just one solution so that non-correlation and stochastic independence coincide. This is the case of events: _two events are non-correlated if and only if they are stochastically independent_ . 

In Sect. 2.11 we have shown that stochastic independence implies non-correlation and that in fact it implies non-correlation of any two functions of the random numbers. 

## **2.14 Generating Function** 

Let _X_ be a random number with discrete distribution on a subset of N. The _generating function_ of _X_ is defined for _u_ ∈ C, | _u_ | ≤ 1, by 

2 Discrete Distributions 

40 

**==> picture [245 x 24] intentionally omitted <==**

The expectation of a complex random variable is defined as the expectation of the real part plus _i_ times the expectation of the imaginary part. The condition | _u_ | ≤ 1 guarantees that the series (2.5) is convergent in the case of infinitely many possible values. We will use characteristic functions just for real values of _u_ . We have that 

**==> picture [81 x 9] intentionally omitted <==**

In general, computing the _n_ th derivative of (2.5) in _u_ = 0, we obtain 

**==> picture [123 x 23] intentionally omitted <==**

for every _n_ ∈ N. This shows that the probability distribution of _X_ can be obtained from its generating function. 

**Proposition 2.14.1** _If_ **P** _(X )_ =[�] _k_ ∈ _I (X )[k]_ **[P]** _[(][X]_ = _k) <_ ∞ _, then_ **P** _(X )_ = lim _u_ →1[−] _φ_[′] _X[(][u][)][.][Moreover]_ **[P]** _[(][X][)]_[=][�] _k_ ∈ _I (X )[k]_ **[P]** _[(][X]_[=] _[k][)]_[=][+∞] _[if][and][only][if]_ lim _u_ →1 _φ_[′] _X[(][u][)]_[= ∞] _[.]_ 

This is a particular case of the following result. 

**Proposition 2.14.2** _If_ **P** _(X (X_ − 1 _) . . . (X_ − _k_ + 1 _))_ =[�] _k_ ∈ _I (X )[(][k][(][k]_[−][1] _[) . . . (][k]_[−] _n_ + 1 _))_ **P** _(X_ = _k) <_ ∞ _, then_ 

**==> picture [187 x 18] intentionally omitted <==**

_Furthermore_[�] _k_ ∈ _I (X )[(][k][(][k]_[−][1] _[) . . . (][k]_[−] _[n]_[+][1] _[))]_ **[P]** _[(][X]_[=] _[k][)]_[=][∞] _[if][and][only][if]_ lim _u_ →1[−] _φ[(] X[n][)][(][u][)]_[ = ∞] _[.]_ 

Previous results are easily obtained by taking the derivatives of the generating function. In particular the variance of _X_ can be obtained from the generating function: 

**==> picture [265 x 19] intentionally omitted <==**

where _φ_[′] _X_[and] _[φ]_[′′] _X_[denote][respectively][the][first][and][the][second][derivatives][of] _[φ][X]_[.] Generating functions of some common discrete distributions are easily obtained: 

1. Event E with probability _p_ 

**==> picture [96 x 9] intentionally omitted <==**

2.14 Generating Function 

41 

2. Binomial distribution Bn _(n, p)_ with parameters _n, p_ : 

**==> picture [232 x 62] intentionally omitted <==**

where Newton’s binomial formula has been used. 

3. Geometric distribution with parameter _p_ : 

**==> picture [202 x 63] intentionally omitted <==**

where the formula for the sum of geometric series has been used. 

4. Poisson distribution with parameter _λ_ : 

**==> picture [145 x 63] intentionally omitted <==**

If _X_ and _Y_ are two stochastically independent random numbers with values in N, i.e. **P** _(X_ = _i, Y_ = _j)_ = **P** _(X_ = _i)_ **P** _(Y_ = _j)_ for all _i, j_ ∈ _I (X )_ × _I (Y )_ , then it is easy to show that 

_φX_ + _Y (u)_ = _φX (u)φY (u)._ 

Indeed: 

**==> picture [209 x 125] intentionally omitted <==**

2 Discrete Distributions 

42 

Of course if we have _n_ stochastically independent random numbers we obtain similarly: _φX_ 1+···+ _X n (u)_ = _φX_ 1 _(u) . . . φX n (u)_ . One can also consider the case of the sum of a random number _N_ of stochastically independent random numbers. Let _X_ 1 _, X_ 2 _, . . ._ be an infinite sequence of stochastically independent random numbers with values in N. This means that if we take any finite number of them, they are stochastically independent. We assume that _X_ 1 _, X_ 2 _, . . ._ are identically distributed. Let _N_ be a random number with values in N, such that 

**==> picture [58 x 9] intentionally omitted <==**

are stochastically independent. Let _SN_ be defined by 

**==> picture [90 x 9] intentionally omitted <==**

We now compute the generating function of _SN_ : 

**==> picture [219 x 156] intentionally omitted <==**

where _φN_ is the generating function of _X_ and we have used the fact that the random numbers _Xi_ have the same distribution and hence the same generating function. See e.g. [3] or [6] for a more complete treatment of generating functions. 

## **Chapter 3 One-Dimensional Absolutely Continuous Distributions** 

## **3.1 Introduction** 

For random numbers with discrete distribution, the distribution is completely specified by the probabilities of taking single values. If we want to introduce random numbers that take values on intervals or on the whole line, then the specification of the probabilities of taking single values is no longer sufficient to determine their distributions. For example for a random number corresponding to a random choice in an interval [ _a, b_ ], the probabilities of taking single values must be clearly equal to 0, but that in no way specifies the probability of taking value in a subinterval of [ _a, b_ ]. In the following we will see how it is possible to describe the distribution of a random number in general. 

## **3.2 Cumulative Distribution Function** 

Given a random number _X_ , its _cumulative distribution function_ (c.d.f) is defined by: 

**==> picture [121 x 9] intentionally omitted <==**

The cumulative distribution function _F(x)_ verifies the following properties: 

1. 0 ≤ _F(x)_ ≤ 1 since it is the probability of an event. 

2. It is _non-decreasing_ : for _a < b_ we have _F(b)_ − _F(a)_ = **P** _(a < X_ ≤ _b)_ ≥ 0, so that _F(a)_ ≤ _F(b)._ 

We introduce now some further properties that are usually assumed to be verified by cumulative distribution function. They can be thought of as regularity properties, as they state that the probability of an event _E_ is equal to the limit of the sequence _P(En)_ , where _En_ is a monotonic sequence converging to _E_ . In particular: 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_3 

43 

3 One-Dimensional Absolutely Continuous Distributions 

44 

1. _continuity from the right_ : _F(x)_ = lim _y_ → _x_[+] _[ F][(][y][)]_[;] 

2. _limit from the left_ : lim _[<][x][)]_[;] _y_ → _x_[−] _[F][(][y][)]_[ =] **[ P]** _[(][X]_ 

3. lim _x_ →+ ∞ _[F][(][x][)]_[ =][ 1;] 

4. lim _x_ →−∞ _[F][(][x][)]_[ =][ 0.] 

In all examples of p.d.f.’s these extra properties will be satisfied, even if it is possible to consider cases where they do not hold true. It follows from 1 and 2 that 

**==> picture [235 x 11] intentionally omitted <==**

where _F(x_ 0[−] _[)]_[denotes][lim] _x_ → _x_ 0[−] _[F][(][x][)]_[.][This][limit][always][exists][as] _[F][(][x][)]_[is][bounded] non-decreasing. 

_Example 3.2.1 (Discrete case)_ In the case of a random number _X_ with discrete distribution _I (X )_ = { _x_ 1 _, x_ 2 _, . . ._ } one has: 

**==> picture [150 x 23] intentionally omitted <==**

The probability that a random number _X_ takes value in an interval _(a, b_ ] can be obtained from its c.d.f. _F_ by: 

**==> picture [167 x 39] intentionally omitted <==**

## **3.3 Absolutely Continuous Distributions** 

Let _X_ be a random number. We say that _X_ has _absolutely continuous distribution_ if there exists a function _f_ : R → R[+] with such that the c.d.f. _F(x)_ of _X_ can be written as: 

**==> picture [84 x 24] intentionally omitted <==**

The function _f_ is the called a _probability density function_ (p.d.f.) of _X_ . Note that _f_ is not unique. Indeed if the values of _f_ are changed on a finite set of points, the new function is still a density of _X_ , as its integrals are the same. It follows from fundamental theorem of calculus that if _x_ is a continuity point of _f_ , then 

**==> picture [58 x 11] intentionally omitted <==**

45 

3.3 Absolutely Continuous Distributions 

Since lim _x_ →∞ _F(x)_ = 1, then if _f_ is a p.d.f. of _X_ we have 

**==> picture [213 x 24] intentionally omitted <==**

If _x_ is a continuity point of _f_ , then _f (x)_ ≥ 0. Indeed assume that _f (x) <_ 0, then by continuity there would be a neighborhood _(a, b)_ of _x_ where _f_ is still strictly negative but then 

**==> picture [154 x 25] intentionally omitted <==**

so that _F_ would not be non-decreasing. We have that for _a < b_ 

**==> picture [317 x 26] intentionally omitted <==**

Let us now see how to compute the expectation of _X_ from the p.d.f. _f_ . We consider the particular case when _I (X )_ is contained in some interval [ _a, b_ ] and the p.d.f. _f_ is continuous (and zero outside [ _a, b_ ]). We subdivide [ _a, b_ ] into _n_ intervals _Ii_ , _i_ = 1 _, . . . , n_ of length _[b]_[−] _n[a]_[.][It][is][not][important][that][the][extremes][are][included:][we] assume that the intervals are closed on the r.h.s. and open on the l.h.s. except for _I_ 1 that is closed on both sides. We define two random numbers with discrete distribution _X_ − _[(][n][)]_[and] _[X]_ + _[(][n][)]_[:][if] _[X]_[takes][value][in] _[I][i]_[,][then] _[X]_ − _[(][n][)]_[is][equal][to][the][left][endpoint][of] _[I][i]_[,] _X_ + _[(][n][)]_[is][equal][to][the][right][endpoint.][Since] _[X]_ − _[(][n][)]_[and] _[X]_ + _[(][n][)]_[have][discrete][distribution] with a finite number of possible values, we can compute their expectations using the formula (1.10). They are given by: 

**==> picture [234 x 68] intentionally omitted <==**

Since _X_ − _[(][n][)]_[≤] _[X]_[≤] _[X]_ + _[(][n][)]_[, then] 

**==> picture [113 x 13] intentionally omitted <==**

It is easy to see, using the continuity of _f (x)_ , that as _n_ →∞ both _P(X_ − _[(][n][)][)]_[and] _P(X_ + _[(][n][)][)]_[ converge to] 

**==> picture [116 x 26] intentionally omitted <==**

46 

3 One-Dimensional Absolutely Continuous Distributions 

that is hence the value of **P** _(X )_ . Approximation arguments lead to extend this formula to the case of a general _X_ with absolutely continuous distribution with probability density _f (x)_ provided that 

**==> picture [207 x 24] intentionally omitted <==**

i.e. one assume that, when (3.1) holds true, the expectation of _X_ in the absolutely continuous case is given by: 

**==> picture [99 x 24] intentionally omitted <==**

Analogously if _ψ_ : R → R is a real function such that _ψ(x) f (x)_ is integrable, we are lead to assign to **P** _(ψ(X ))_ the value 

**==> picture [231 x 25] intentionally omitted <==**

It follows that the variance can be obtained by: 

**==> picture [204 x 42] intentionally omitted <==**

provided that the integrals exist. In the following sections we shall introduce some of the most common one-dimensional absolutely continuous distributions. 

## **3.4 Uniform Distribution in [0** _**,**_ **1]** 

A random number _X_ has _uniform distribution_ in [0 _,_ 1] if its c.d.f. is given by: 

**==> picture [101 x 37] intentionally omitted <==**

It is a continuous distribution since 

**==> picture [133 x 9] intentionally omitted <==**

for every _x_ ∈ R. Indeed it is easy to check that it is an absolutely continuous distribution with p.d.f. _f (x)_ given by: 

3.4 Uniform Distribution in [0,1] 

47 

**==> picture [98 x 37] intentionally omitted <==**

As in the following examples the values of the p.d.f. in discontinuity points can be chosen in an arbitrary way. The expectation is given by 

**==> picture [196 x 28] intentionally omitted <==**

and the variance by 

**==> picture [186 x 28] intentionally omitted <==**

## **3.5 Uniform Distribution on an Arbitrary Interval [** _**a, b**_ **]** 

A random number _X_ has _uniform distribution_ in [ _a, b_ ] if its c.d.f. is given by: 

**==> picture [131 x 36] intentionally omitted <==**

In order to compute the constant _c_ , we impose the continuity in the point _x_ = _b_ and get _c(b_ − _a)_ = 1, that is: 

**==> picture [47 x 22] intentionally omitted <==**

The expectation is given by: 

**==> picture [197 x 28] intentionally omitted <==**

and the variance by: 

**==> picture [240 x 90] intentionally omitted <==**

3 One-Dimensional Absolutely Continuous Distributions 

48 

## **3.6 Exponential Distribution** 

A random number _X_ has _exponential distribution_ with parameter _λ_ if its c.d.f. is given by: 

**==> picture [111 x 25] intentionally omitted <==**

If _X_ is the time when a certain fact happens (for example when the atom of some isotope decays), the exponential distribution has the property of _absence of memory_ . Given _x, y_ ≥ 0 we have: 

**==> picture [242 x 10] intentionally omitted <==**

i.e. the probability that the fact does not occur for an extra amount of time _x_ , given that has not occurred up to time _y_ , is the same as the probability starting from the initial time. We obtain (3.3) by using the formula of composite probability: 

**==> picture [199 x 107] intentionally omitted <==**

In the following we shall see that the exponential distribution can be obtained as limit of suitably rescaled geometric distributions. Geometric distribution has also the property of absence of memory for discrete times, as we have remarked in Sect. 2.4. The expectation of exponential distribution with parameter _λ_ is equal to 

**==> picture [261 x 25] intentionally omitted <==**

The variance is equal to 

**==> picture [202 x 117] intentionally omitted <==**

3.7 A Characterization of Exponential Distribution 

49 

## **3.7 A Characterization of Exponential Distribution** 

The exponential distribution can be characterized in terms of its _hazard rate_ . 

Given a non-negative random variable with absolutely continuous distribution that describes the time of occurence of some fact, its _hazard rate h(x)_ at time _x_ is defined by: 

**==> picture [161 x 22] intentionally omitted <==**

We can express _h(x)_ in terms of the probability density. Let 

**==> picture [141 x 24] intentionally omitted <==**

Then 

**==> picture [248 x 23] intentionally omitted <==**

For exponential distribution with parameter _λ_ , it is easy to see that the hazard rate is equal to _λ_ for all _x_ . Indeed: 

**==> picture [135 x 26] intentionally omitted <==**

Exponential distribution can be characterized as the unique distribution with _constant hazard rate_ . To see that, we first show that c.d.f. can be obtained from the hazard rate. 

Since _X_ is assumed to be non-negative and with absolutely continuous distribution, we have: _F(_ 0 _)_ = **P** _(X_ ≤ 0 _)_ = 0. Using that 

**==> picture [117 x 22] intentionally omitted <==**

we have that for _x_ ≥ 0 

**==> picture [272 x 79] intentionally omitted <==**

If the hazard rate is constant equal to _λ >_ 0, then 

**==> picture [118 x 12] intentionally omitted <==**

50 

3 One-Dimensional Absolutely Continuous Distributions 

since _X_ is non-negative, _F(x)_ = 0 for _x <_ 0. Therefore _X_ has exponential distribution with parameter _λ_ . 

## **3.8 Normal Distribution** 

A random number _X_ has standard _normal distribution N (_ 0 _,_ 1 _)_ if its probability density function is: 

**==> picture [95 x 15] intentionally omitted <==**

Although the indefinite integral of _e_[−] _[x]_ 2[2] cannot be expressed in terms of elementary functions, it can still be computed over the whole line and so the constant _K_ . We have: 

**==> picture [200 x 148] intentionally omitted <==**

where a change to polar coordinates _x_ = _r_ cos _θ, y_ = _r_ sin _θ_ has been used. The Jacobian determinant of this change of variable is _r_ (see Appendix H). +∞ It follows that �−∞ _[e]_[−] _[x]_ 2[2] = ~~√~~ 2 _π_ and so 

**==> picture [47 x 24] intentionally omitted <==**

The cumulative distribution function will be denoted by _N (x)_ : 

**==> picture [89 x 24] intentionally omitted <==**

Since _n_ is an even function and its integral over the whole line is equal to 1, we have: 

**==> picture [87 x 11] intentionally omitted <==**

51 

3.8 Normal Distribution 

Therefore in tables of _N (x)_ , only values for positive values of _x_ are usually tabulated. The expectation of standard normal distribution is 

**==> picture [121 x 25] intentionally omitted <==**

as it follows immediately since _f (x)_ = − _f (x)_ , where _f (x)_ = _xn(x)_ , _x_ ∈ R. The variance of standard normal distribution is obtained by integration by parts, using the fact that _n_[′] _(x)_ = − _xn(x)_ : 

**==> picture [298 x 25] intentionally omitted <==**

We introduce now the general _normal distribution_ which has two parameters _m, σ_[2] and will be denoted by _N (m, σ_[2] _)_ . We start with _X_ ∼ _N (_ 0 _,_ 1 _)_ and consider _Y_ = _m_ + _σ X_ , where _σ >_ 0. Then _Y_ has normal distribution _N (m, σ_[2] _)_ . The c.d.f. of _Y_ is given by: 

**==> picture [110 x 82] intentionally omitted <==**

The probability density function of _Y_ is obtained by chain rule for the derivative of a composite function: 

**==> picture [249 x 25] intentionally omitted <==**

The expectation and the variance of _Y_ are obtained as follows: 

**==> picture [164 x 10] intentionally omitted <==**

**==> picture [169 x 12] intentionally omitted <==**

## **3.9 Normal Tail Estimate** 

As we have said, there is no formula in terms of elementary functions for _N (x)_ and therefore for the probability that a random number _X_ ∼ _N (_ 0 _,_ 1 _)_ is greater than some _x >_ 0. It is however possible to give asymptotic estimates for this probability as _x_ tends to infinity. 

52 

3 One-Dimensional Absolutely Continuous Distributions 

**Proposition 3.9.1** _Let X be a random number with standard normal distribution. For every x >_ 0 _, we have:_ 

**==> picture [145 x 22] intentionally omitted <==**

**==> picture [105 x 24] intentionally omitted <==**

The upper bound is obtained by integration by parts: 

**==> picture [212 x 73] intentionally omitted <==**

A second integration by parts gives the lower bound: 

**==> picture [281 x 74] intentionally omitted <==**

## **3.10 Gamma Distribution** 

Let _α_ and _λ_ be strictly positive real numbers. The random number _X_ is said to have _gamma distribution Γ (α, λ)_ if its probability density function is given by 

**==> picture [134 x 25] intentionally omitted <==**

Note that exponential distribution is a particular case of gamma distribution corresponding to the choice _α_ = 1. 

The normalizing constant _K_ can be expressed in terms of _Euler’s gamma function Γ (α)_ : 

**==> picture [108 x 25] intentionally omitted <==**

53 

3.10 Gamma Distribution 

for _α >_ 0. The function _Γ_ satisfies the recursive property: 

1. _Γ (α_ + 1 _)_ = _αΓ (α)_ , since 

**==> picture [199 x 65] intentionally omitted <==**

2. It follows by iteration that for integer _α >_ 0 

**==> picture [70 x 10] intentionally omitted <==**

+∞ since _Γ (_ 1 _)_ = �0 _e_[−] _[x]_ d _x_ = 1. Now for the p.d.f. _gα,λ_ we have 

**==> picture [323 x 22] intentionally omitted <==**

Hence 

**==> picture [49 x 24] intentionally omitted <==**

The expectation and the variance of the gamma distribution can be computed using the recurrence property of gamma function: 

**==> picture [128 x 102] intentionally omitted <==**

It follows that: 

**==> picture [211 x 24] intentionally omitted <==**

54 

3 One-Dimensional Absolutely Continuous Distributions 

## **3.11** _**χ**_ **[2] -Distribution** 

From the normal distribution we can derive another distribution of wide use in statistics, the _χ_[2] _-distribution_ . In this section we introduce the _χ_[2] -distribution with parameter _ν_ = 1. In Chap. 4 we shall consider general _χ_[2] -distributions with parameter _ν_ ∈ N \ {0}. 

Let _X_ be a random number with standard normal distribution _N (_ 0 _,_ 1 _)_ and let _Y_ = _X_[2] . We first consider the c.d.f. of _Y_ . If _y <_ 0 

**==> picture [96 x 9] intentionally omitted <==**

since _Y_ is non-negative. If _y_ ≥ 0, then 

**==> picture [190 x 73] intentionally omitted <==**

The c.d.f. of _Y_ is therefore 

**==> picture [143 x 25] intentionally omitted <==**

Let us compute the p.d.f. _fY_ of _Y_ (for _y >_ 0): 

**==> picture [175 x 53] intentionally omitted <==**

where the derivative has been computed by using chain rule for the derivative of composite functions. The density _fY (y)_ is of course zero for negative _y_ . It follows that _Y_ has distribution _Γ (_ 2[1] _[,]_ 2[1] _[)]_[. Moreover by comparing the normalizing constants,] we get 

**==> picture [104 x 30] intentionally omitted <==**

so that 

**==> picture [63 x 25] intentionally omitted <==**

3.11 _χ_[2] -Distribution 

55 

By using the recurrence formula _Γ (α_ + 1 _)_ = _αΓ (α)_ , we have: 

**==> picture [175 x 25] intentionally omitted <==**

for _k_ = 1 _,_ 2 _, . . ._ . 

## **3.12 Cauchy Distribution** 

We now consider a distribution for which the expectation defined in Sect. 3.3 does not exist. This is the _Cauchy distribution_ . This is the distribution of a random number _Y_ = tan _Θ_ , where the random number _Θ_ has uniform distribution in the interval [− _[π][y]_[∈][R][ that:] 2 _[,][ π]_ 2[]][. We have for] 

**==> picture [151 x 24] intentionally omitted <==**

The p.d.f. of _Y fY_ is obtained by deriving _FY_ : 

**==> picture [83 x 26] intentionally omitted <==**

The formula for the expectation of _Y_ gives an integral 

**==> picture [68 x 25] intentionally omitted <==**

which is undefined, as the integrand behaves like[1] _y_[for] _[y]_[→∞][.] 

## **3.13 Mixed Cumulative Distribution Functions** 

In addition to discrete and absolutely continuous c.d.f.’s, there are continuous but not absolutely continuous c.d.f.’s. These will be not considered in this elementary book. Here we briefly speak about mixed c.d.f.’s that are convex linear combinations of discrete and absolutely continuous c.d.f.’s. 

For 0 _< p <_ 1, let _F_ 1 be a discrete c.d.f. and _F_ 2 be an absolutely continuous c.d.f. Then we can consider a c.d.f. _F(x)_ : 

**==> picture [134 x 9] intentionally omitted <==**

56 

3 One-Dimensional Absolutely Continuous Distributions 

which is neither of discrete nor of absolutely continuous type. _F(x)_ is said to be a _mixed c.d.f_ . If _X_ is a random number with c.d.f. _F(x)_ , it is easy to see that the expectation of a function _φ(X )_ is given by 

**==> picture [179 x 10] intentionally omitted <==**

where _X_ 1 and _X_ 2 are random numbers with c.d.f. _F_ 1 and _F_ 2 respectively, provided that the terms on the right-hand side both make sense. The first term is expressed by a sum or a series, while the second by an integral. 

An example of random number with mixed c.d.f is the time _T_ of function of some device, for example a lamp, when there is a positive probability _p_ that the device does not work already at the initial time and otherwise the distribution is absolutely continuous, for example exponential with parameter _λ_ . The c.d.f of _T_ is then given by: 

**==> picture [182 x 31] intentionally omitted <==**

It is easy to check that **P** _(T )_ =[1][ −] _[p]_ . _λ_ 

## **Chapter 4 Multi-dimensional Absolutely Continuous Distributions** 

## **4.1 Bidimensional Distributions** 

Let _X, Y_ be two random numbers that we can consider as a random vector _(X, Y )_ . The _joint cumulative distribution function_ ( j.c.d.f.) is defined as: 

**==> picture [118 x 10] intentionally omitted <==**

Then _F_ is a map from R[2] to [0 _,_ 1]: 

**==> picture [74 x 11] intentionally omitted <==**

The probability that _(X, Y )_ belong to the rectangle _(a_ 1 _, b_ 1] × _(a_ 2 _, b_ 2] is given by: 

**==> picture [325 x 38] intentionally omitted <==**

**==> picture [209 x 20] intentionally omitted <==**

We shall always assume that the following _continuity properties_ are verified: 

1. lim _F(x, y)_ = 1; _x_ →+∞ _y_ →+∞ 

2. lim lim _x_ →−∞ _[F][(][x][,][ y][)]_[ =] _y_ →−∞ _[F][(][x][,][ y][)]_[ =][ 0;] 

3. lim _F(x, y)_ = _F(x_ 0 _, y_ 0 _)_ ; _x_ → _x_ 0[+] _y_ → _y_ 0[+] 

**==> picture [307 x 11] intentionally omitted <==**

57 

© Springer International Publishing Switzerland 2016 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_4 

58 

4 Multi-dimensional Absolutely Continuous Distributions 

where _F(x_ 0[−] _[,][ y]_[0] _[)]_[ :=][ lim] _x_ → _x_ 0[−] _[F][(][x][,][ y]_[0] _[)]_[,] _[F][(][x]_[0] _[,][ y]_ 0[−] _[)]_[ :=][ lim] _y_ → _y_ 0[−] _[F][(][x]_[0] _[,][ y][)]_[ and] _[F][(][x]_ 0[−] _[,] y_ 0[−] _[)]_[ :=][lim] _F(x, y)_ . _x_ → _x_ 0[−] _y_ → _y_ 0[−] 

Other analogous properties will also be assumed. We shall quote them when they will be needed. 

## **4.2 Marginal Cumulative Distribution Functions** 

Given two random numbers _X, Y_ with j.c.d.f. _F(x, y)_ , the c.d.f.’s _F_ 1 _, F_ 2 of _X_ and _Y_ are called _marginal cumulative distribution functions_ (m.c.d.f.’s). The m.c.d.f. of _X_ is obtained from the j.c.d.f. by taking the limit: 

**==> picture [154 x 15] intentionally omitted <==**

as follows by usual continuity hypothesis. Similarly the m.c.d.f. of _Y_ is obtained by: 

**==> picture [149 x 14] intentionally omitted <==**

Two numbers are said to be _stochastically independent_ if: 

**==> picture [91 x 10] intentionally omitted <==**

for every _(x, y)_ ∈ R[2] . 

## **4.3 Absolutely Continuous Joint Distributions** 

Two random numbers _X, Y_ or equivalently the random vector _(X, Y )_ has an absolutely continuous distribution if there exists a function _f_ 

**==> picture [55 x 11] intentionally omitted <==**

such that the j.c.d.f. _F_ of _X, Y_ can be expressed as: 

**==> picture [137 x 24] intentionally omitted <==**

Such function _f_ is called _joint probability density (j.p.d.)_ . Applying formula (4.1) for the probability that _(X, Y )_ belong to a rectangle _(a, b_ ] × _(c, d_ ], we get: 

59 

4.3 Absolutely Continuous Joint Distributions 

**==> picture [282 x 10] intentionally omitted <==**

**==> picture [186 x 82] intentionally omitted <==**

By usual limiting procedure one gets that the probability that a random vector _(X, Y )_ belongs to a sufficiently regular region _A_ of R[2] is given by the integral of the j.p.d.f. over _A_ , i.e. 

**==> picture [148 x 23] intentionally omitted <==**

Moreover, if _ψ_ : R[2] → R is a sufficiently regular function such that the function _ψ f_ is integrable, then, as in the one-dimensional case, we have that for _Z_ = _ψ(X, Y )_ 

**==> picture [236 x 24] intentionally omitted <==**

For example, if _Z_ = _XY_ we get 

**==> picture [127 x 23] intentionally omitted <==**

if the integrand function _st f (s, t)_ is integrable. In order to derive probability densities of _X_ and _Y_ , that are called _marginal probability densities_ , we start by deriving their c.d.f.’s: 

**==> picture [187 x 25] intentionally omitted <==**

It follows that the marginal probability density of _X_ is given by: 

**==> picture [103 x 25] intentionally omitted <==**

Analogously _fY_ , the marginal probability density of _Y_ , is given by 

**==> picture [103 x 25] intentionally omitted <==**

It is easy to check out that, if _f (X, Y )_ can be expressed as a product of two functions, 

**==> picture [83 x 9] intentionally omitted <==**

60 

4 Multi-dimensional Absolutely Continuous Distributions 

then _X_ and _Y_ are stochastically independent and their marginal probability densities are proportional to _u(x)_ and _v(y)_ . Conversely if _X_ and _Y_ are stochastically independent and their joint distribution is absolutely continuous, then their joint probability density can be expressed as the product of their marginal probability densities: 

**==> picture [212 x 10] intentionally omitted <==**

As in the case of discrete distributions, it follows from (4.3) that if _X, Y_ are stochastically independent and _φ_ 1 _, φ_ 2 are real functions such that _φ_ 1 _f X_ and _φ_ 2 _fY_ are integrable, then by Fubini’s theorem we obtain: 

**==> picture [157 x 10] intentionally omitted <==**

## **4.4 The Density of** _**Z**_ **=** _**X**_ **+** _**Y**_ 

Let _X_ and _Y_ be two random numbers with joint probability density _f (x, y)_ . We want to determine the density of 

**==> picture [50 x 8] intentionally omitted <==**

First we compute the c.d.f. of _Z_ : 

**==> picture [280 x 54] intentionally omitted <==**

where we have made the change of variable _t_ = _x_ + _y_ for fixed _x_ , that allows then to exchange the order of integration in the final equality. It follows from the last expression that 

**==> picture [84 x 24] intentionally omitted <==**

with 

**==> picture [123 x 25] intentionally omitted <==**

i.e. _f Z_ is the density of _Z_ . In particular when _X_ and _Y_ are stochastically independent and _f (x, y)_ = _f X (x) fY (y)_ , then 

**==> picture [139 x 25] intentionally omitted <==**

61 

4.4 The Density of _Z_ = _X_ + _Y_ 

Hence _f Z_ is obtained by the _convolution of f X and fY_ and is denoted by _f X_ ∗ _fY_ . An example of application of this formula is the sum of two stochastically independent gamma distributed random numbers with parameters respectively _α, λ_ and _β, λ_ . Using the previous formula we obtain the probability density of _Z_ = _X_ + _Y_ : 

**==> picture [317 x 54] intentionally omitted <==**

where _I A_ denotes the indicator function of the set _A_ . The integral can be written as 

**==> picture [157 x 26] intentionally omitted <==**

if _z >_ 0 and it is equal to 0 if _z_ ≤ 0. For _z >_ 0 we make the change of variable d _x_ = _z_ d _t_ and obtain 

**==> picture [220 x 125] intentionally omitted <==**

with 

**==> picture [248 x 25] intentionally omitted <==**

It follows that _Z_ has distribution _Γ (α_ + _β, λ)_ . 

_Remark 4.4.1_ Since the constant _K_ must be equal to the normalizing constant of the distribution _Γ (a_ + _b, λ)_ , by (4.4) we obtain 

so that 

**==> picture [213 x 71] intentionally omitted <==**

62 

4 Multi-dimensional Absolutely Continuous Distributions 

## **4.5 Beta Distribution** _**B(α, β)**_ 

Let _α >_ 0 and _β >_ 0. A random number _X_ is said to have _beta distribution B(α, β)_ if its density _f (x)_ is given by 

**==> picture [165 x 37] intentionally omitted <==**

It follows from the computation at the end of the previous section that 

**==> picture [255 x 27] intentionally omitted <==**

The expectation can be obtained from the recursion property of Euler’s gamma function. If _X_ has _B(α, β)_ distribution, then 

**==> picture [143 x 26] intentionally omitted <==**

The value of the integral is obtained by (4.5) by replacing _α_ with _α_ + 1 so that 

**==> picture [309 x 24] intentionally omitted <==**

Similarly we can compute **P** _(X_[2] _)_ : 

**==> picture [184 x 53] intentionally omitted <==**

where the integral is obtained by replacing _α_ with _α_ + 2 in formula (4.4). By using the recursion property of the Gamma function we get 

**==> picture [197 x 25] intentionally omitted <==**

so that 

**==> picture [124 x 24] intentionally omitted <==**

4.5 Beta Distribution _B(α, β)_ 

63 

and 

**==> picture [285 x 42] intentionally omitted <==**

## **4.6 Student Distribution** 

We now introduce the _Student distribution_ of parameter _ν_ . Let _Z_ and _U_ be stochastically independent random numbers. We assume that _Z_ has standard normal distribution and _U_ has gamma distribution _Γ ν_[1] where _ν_ ∈ N. The latter dis� 2 _[,]_ 2 � tribution is called _χ_[2] -distribution with _ν_ degrees of freedom and plays an important −[1] _U_ 2 role in statistics. Let _T_ = _Z_ . In order to obtain the probability density of � _ν_ � _T_ , we first derive its c.d.f. 

where 

**==> picture [255 x 74] intentionally omitted <==**

By taking the derivative of _FT (t)_ with respect to _t_ , it follows from the fundamental calculus theorem that for density of the Student distribution is given for _t >_ 0 by 

**==> picture [193 x 87] intentionally omitted <==**

where the integral has been computed by using the formula for the normalizing constant of the gamma distribution. Note that for _ν_ = 1 the Student distribution coincides with the Cauchy distribution. Since 

**==> picture [80 x 28] intentionally omitted <==**

64 

4 Multi-dimensional Absolutely Continuous Distributions 

must be finite for the existence of **P** _(T )_ , we have that **P** _(T )_ exists and is finite if and only if _ν >_ 1. We have that 

**==> picture [195 x 29] intentionally omitted <==**

since the integrand is an odd function.To compute the variance, we calculate 

**==> picture [274 x 85] intentionally omitted <==**

Hence the variance exists finitely if _ν >_ 2. 

## **4.7 Multi-dimensional Distributions** 

Let _(X_ 1 _, X_ 2 _, . . . , X n)_ be an _n_ -dimensional random vector. The function 

**==> picture [72 x 10] intentionally omitted <==**

defined by: 

**==> picture [227 x 10] intentionally omitted <==**

is called _joint cumulative distribution function_ (j.c.d.f.) of _(X_ 1 _, X_ 2 _, . . . , X n)_ . In the following we shall always assume that the following continuity properties are satisfied by j.c.d.f.’s: 

**==> picture [332 x 60] intentionally omitted <==**

Here _Fi_ 1 _,...,ik (xi_ 1 _, . . . , xik )_ := **P** _(Xi_ 1 ≤ _xi_ 1 _, . . . , Xik_ ≤ _xik )_ , _xi_ 1 _, . . . , xik_ ∈ R, is called the _marginal cumulative distribution_ function (m.c.d.f.) of _Xi_ 1 _, . . . , Xik_ . As in the two-dimensional case the probability that _X_ 1 _, . . . , X n_ belongs to some intervals _(a_ 1 _, b_ 1] _, . . . , (an, bn_ ] can be computed using the j.c.d.f. Precisely: 

**==> picture [267 x 22] intentionally omitted <==**

65 

4.7 Multi-dimensional Distributions 

with _c_ = _(c_ 1 _, . . . , cn)_ , where _ci_ can be _ai_ or _bi_ , and _ϵ(c)_ is equal to the number of _i_ ’s such that _ci_ = _ai_ . The proof of this formula is completely analogous to the one for (4.1) in the two-dimensional case. 

The random numbers _X_ 1 _, . . . , X n_ are said to be stochastically independent if 

**==> picture [142 x 10] intentionally omitted <==**

where _Fi_ is the m.c.d.f. of _Xi_ for _i_ = 1 _, . . . , n_ . If _X_ 1 _, . . . , X n_ are stochastically independent, then 

**==> picture [277 x 53] intentionally omitted <==**

## **4.8 Absolutely Continuous Multi-dimensional Distributions** 

The random vector _(X_ 1 _, . . . , X n)_ has an absolutely continuous distribution if there exists a function 

**==> picture [55 x 10] intentionally omitted <==**

such that the j.c.d.f. F of _(X_ 1 _, X_ 2 _, . . . , X n)_ is given by: 

**==> picture [264 x 24] intentionally omitted <==**

It follows from Property 1 of Sect. 4.7 that 

**==> picture [178 x 25] intentionally omitted <==**

Moreover it can be shown that one can always choose a non-negative _f_ . The function _f_ is called _joint probability density_ ( j.p.d.) of _(X_ 1 _, . . . , X n)_ . What we have said about two-dimensional joint probability density generalizes in a natural way to the _n_ -dimensional case. 

If _A_ is a sufficiently regular region _A_ ⊂ R _[n]_ then 

**==> picture [233 x 24] intentionally omitted <==**

66 

4 Multi-dimensional Absolutely Continuous Distributions 

If _ψ_ is a function _ψ_ : R _[n]_ −→ R such that _ψ f_ is integrable, then 

**==> picture [245 x 25] intentionally omitted <==**

If _f (t_ 1 _, . . . , tn)_ = _g_ 1 _(t_ 1 _)_ · · · _gn(tn)_ , then _X_ 1 _, . . . , X n_ are stochastically independent and the marginal density of _Xi_ can be taken proportional to _gi_ for _i_ = 1 _, . . . , n_ . Conversely if _X_ 1 _, . . . , X n_ are stochastically independent with absolutely continuous distribution,thej.p.d.of _X_ 1 _, . . . , X n_ canbetakenas _f (t_ 1 _, . . . , tn)_ = _f_ 1 _(t_ 1 _) . . . fn(tn),_ where _f_ 1 _, . . . , fn_ are marginal probability density functions of _X_ 1 _, X_ 2 _, . . . , X n_ . 

## **4.9 Multi-dimensional Gaussian Distribution** 

A random vector _(X_ 1 _, X_ 2 _, . . . , X n)_ has _n_ -dimensional _Gaussian distribution_ if its density has the form: 

**==> picture [134 x 14] intentionally omitted <==**

where _x_ = _(x_ 1 _, x_ 2 _, . . . , xn)[t]_ ∈ R _[n]_ , _b_ = _(b_ 1 _, b_ 2 _, . . . , bn)[t]_ ∈ R _[n]_ and _A_ ∈ R _[n]_[ ×] _[ n]_ is a symmetric positive definite matrix.[1] The symbol _A[t]_ denotes the _transpose matrix_ of _A_ , with elements 

**==> picture [65 x 12] intentionally omitted <==**

We remind that _b_ · _x_ is the _scalar product_ of _b_ and _x_ , given by 

**==> picture [63 x 29] intentionally omitted <==**

and that _Ax_ is the vector with elements 

**==> picture [75 x 24] intentionally omitted <==**

Let _ai, j_ denote [ _A_ ] _i, j_ . The expression _Ax_ · _x_ is a quadratic form 

**==> picture [48 x 23] intentionally omitted <==**

> 1Recall that a matrix _A_ ∈ R _n_ × _n_ is 

> • symmetric if _A[t]_ = _A_ , i.e. _ai j_ = _a ji_ , 

> • positive definite if _Ax_ · _x >_ 0 for all _x_ ̸= 0 _, x_ ∈ R. 

67 

4.9 Multi-dimensional Gaussian Distribution 

If we have a quadratic form 

**==> picture [82 x 24] intentionally omitted <==**

we can always replace the matrix _B_ with a symmetric matrix _A_ such that 

**==> picture [126 x 24] intentionally omitted <==**

where _ai j_ is defined by 

**==> picture [132 x 37] intentionally omitted <==**

We consider first the simplest case: 

**Case 1:** _**A**_ **diagonal and** _**b**_ **= 0** Let 

**==> picture [92 x 61] intentionally omitted <==**

and _b_ = 0. We obtain[2] 

**==> picture [265 x 26] intentionally omitted <==**

By computing the marginal densities, it is easy to get 

**==> picture [193 x 11] intentionally omitted <==**

where 

**==> picture [125 x 27] intentionally omitted <==**

> 2Here the notation exp _(x)_ is introduced to denote the exponential function _ex_ . 

68 

4 Multi-dimensional Absolutely Continuous Distributions 

is the marginal density of _Xi_ . It follows that 

**==> picture [185 x 45] intentionally omitted <==**

**==> picture [155 x 30] intentionally omitted <==**

The _expectation vector_ is given by 

**==> picture [137 x 10] intentionally omitted <==**

and the _covariance matrix_ is: 

**==> picture [269 x 97] intentionally omitted <==**

**==> picture [82 x 85] intentionally omitted <==**

## **Case 2: Computation of the expectation vector in the general case** 

Let now _A_ be symmetric and positive definite and _b_ ̸= 0. By making a _translation_ we can reduce the density to the case _b_ = 0. Let _U_ = _X_ − _c_ with _c_ ∈ R. The j.c.d.f. of the random vector _U_ can be expressed in terms of that of _X_ : 

**==> picture [278 x 9] intentionally omitted <==**

69 

4.9 Multi-dimensional Gaussian Distribution 

It follows that the joint probability density can be similarly obtained from that of _X_ : 

**==> picture [328 x 99] intentionally omitted <==**

where we have used the fact that 

**==> picture [66 x 9] intentionally omitted <==**

since _A_ is symmetric. In order to reduce the density to the case _b_ = 0, we must choose _c_ so that the first degree part cancels, i.e.: 

**==> picture [51 x 8] intentionally omitted <==**

## We choose therefore 

**==> picture [43 x 10] intentionally omitted <==**

Note that A is invertible since it is positive definite. For this choice of _c_ the density _fU (u_ 1 _, u_ 2 _, . . . , un)_ is given by: 

**==> picture [317 x 110] intentionally omitted <==**

It is easy to see that **P** _(Ui )_ = 0 for _i_ = 1 _,_ 2 _, . . . , n_ , since the density of − _U_ and _U_ are the same. Using previous results, we obtain that 

**==> picture [209 x 12] intentionally omitted <==**

i.e. in vectorial notation: 

**==> picture [63 x 12] intentionally omitted <==**

4 Multi-dimensional Absolutely Continuous Distributions 

70 

where the expectation of a random vector is defined as the vector of the expectations of its components. The normalizing constant is 

**==> picture [111 x 25] intentionally omitted <==**

where _K_[′] is the normalizing constant for the case with _b_ = 0. The covariance matrix of _X_ is equal to one of _U_ , as a translation leaves variances and covariances unchanged: 

**==> picture [269 x 221] intentionally omitted <==**

## **Case 3: computation of covariance matrix and normalization constant in the general case** 

As it is shown we can reduce to the case _b_ = 0 by making a translation. Since _A_ is symmetric, there exists an orthogonal matrix _O_ , i.e. such that _O[t] AO_ = _D_ , where _D_ is diagonal. 

If _U_ is the random vector _U_ = _O_[−][1] _X_ , its density is given by 

**==> picture [173 x 80] intentionally omitted <==**

4.9 Multi-dimensional Gaussian Distribution 

71 

Now for _U_ we are in the situation of a diagonal matrix that we have already considered. The covariance matrix of _X_ , is given by: 

**==> picture [167 x 27] intentionally omitted <==**

Here the expectation of a random matrix denotes a matrix whose entries are the expectations of the corresponding entries. We have used the easily verifiable fact that if _Z_ is a random matrix and _A, B_ are constant matrices, such that the product _AZ B_ is defined, then **P** _(AZ B)_ = _A_ **P** _(Z )B_ . 

We have found that in the general case 

1. the _normalization constant_ is 

**==> picture [99 x 30] intentionally omitted <==**

2. the _expectation_ is 

**==> picture [63 x 11] intentionally omitted <==**

3. the _covariance matrix_ is 

**==> picture [41 x 10] intentionally omitted <==**

_Remark 4.9.1_ It is easy to check that the marginal distribution of the _Xi_ ’s and of subsets of the _Xi_ ’s are gaussian. In particular, if **cov** _(Xi , X j )_ = 0 for some _i, j i_ ̸= _j_ , thenthecovariancematrixof( _Xi , X j_ )isdiagonal,sothat _Xi_ and _X j_ arestochastically independent as it is shown in the next remark. 

_Remark 4.9.2_ When _n_ = 2, the covariance matrix is given by: 

**==> picture [99 x 37] intentionally omitted <==**

where _σ_ 1[2][=] _**[σ]**_[2] _[(][X]_[1] _[),][ σ]_ 2[2][=] _**[σ]**_[2] _[(][X]_[2] _[)]_[and] _[ρ]_[=] _**[ρ]**[(][X]_[1] _[,][ X]_[2] _[)]_[.][The][matrix] _[A]_[can][be] obtained as: 

**==> picture [182 x 81] intentionally omitted <==**

4 Multi-dimensional Absolutely Continuous Distributions 

72 

**==> picture [132 x 61] intentionally omitted <==**

The density of two-dimensional gaussian distribution with parameters _m_ 1 = **P** _(X_ 1 _), m_ 2 = **P** _(X_ 2 _), σ_ 1[2][=] _**[ σ]**_[2] _[(][X]_[1] _[),][ σ]_ 2[2][=] _**[ σ]**_[2] _[(][X]_[2] _[),][ ρ]_[ =] _**[ ρ]**[(][X]_[1] _[,][ X]_[2] _[)]_[ is therefore given by:] 

**==> picture [311 x 56] intentionally omitted <==**

## **Chapter 5 Convergence of Distributions** 

## **5.1 Convergence of Cumulative Distribution Functions** 

It is natural to introduce a notion of _convergence for sequences of cumulative distribution functions_ , i.e. to give a meaning to the expression _Fn_ → _F_ . One possible meaning could be pointwise convergence, i.e.: _Fn(x)_ → _F(x)_ for every _x_ ∈ R. However this notion of convergence turns out to be too restrictive. For example consider the sequence _Fn(x)_ defined as: 

**==> picture [99 x 31] intentionally omitted <==**

If the random number _X n_ has c.d.f. _Fn_ , then **P** _(X n_ = _n_ 1 _[)]_[=][1.][For][a][reasonable] convergence notion we should have _Fn_ → _F_ , where 

**==> picture [95 x 31] intentionally omitted <==**

However it is not true in this case that _Fn(x)_ → _F(x)_ for every _x_ ∈ R. Indeed _Fn(_ 0 _)_ = 0 for every _n_ , whereas _F(_ 0 _)_ = 1. Therefore it is natural to introduce a weaker definition of convergence. 

**Definition 5.1.1** We say that _Fn_ → _F_ for every _x_ if for every _ϵ >_ 0 there exists _N_ such that for _n_ ≥ _N_ 

**==> picture [160 x 10] intentionally omitted <==**

If _x_ is a continuity point of _F_ , this definition implies that 

**==> picture [81 x 14] intentionally omitted <==**

© Springer International Publishing Switzerland 2016 

73 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_5 

5 Convergence of Distributions 

74 

Conversely if for every continuity point _x_ of _F_ lim[=] _[F][(][x][)]_[, then] _[F][n]_[→] _[F]_[.] _n_ →∞ _[F][n][(][x][)]_ For a cumulative distribution, continuity points make up an everywhere dense set since discontinuity points are denumerable. Indeed there cannot be more than _n_ discontinuity points with jump larger than or equal to _n_[1][because] _[F]_[is bounded by 1] from above. Let then _x_ ∈ R and _ϵ >_ 0. There exist two continuity points _x_ 0 _, x_ of _F_ such that _x_ − _ϵ < x_ 0 _< x < x_ 1 _< x_ + _ϵ_ . We have then 

**==> picture [135 x 14] intentionally omitted <==**

and also 

**==> picture [139 x 13] intentionally omitted <==**

On the other side for every _n_ 

**==> picture [107 x 10] intentionally omitted <==**

Therefore for _n_ sufficiently large we have 

**==> picture [160 x 10] intentionally omitted <==**

It is easy to build up examples of sequences of absolutely continuous c.d.f.’s converging to a discrete (pure jump) c.d.f. For example if _Fn(x)_ = _N (_[√] _nx)_ , the c.d.f. of normally distributed _X n_ with **P** _(X )_ = 0 and _σ_[2] _(X n)_ = _n_[1][, then] _[F][n]_[→] _[F]_[with] 

**==> picture [95 x 31] intentionally omitted <==**

Conversely we can build up examples of discrete c.d.f’s converging to an absolutely continuous c.d.f. For example if 

**==> picture [127 x 43] intentionally omitted <==**

where [ _x_ ] denotes the integer part of _x_ , then _Fn_ → _F_ , where _F_ is the c.d.f. of the uniform distribution in [0 _,_ 1]: 

**==> picture [115 x 42] intentionally omitted <==**

5.2 Convergence of Geometric Distribution to Exponential Distribution 

75 

## **5.2 Convergence of Geometric Distribution to Exponential Distribution** 

We have seen that geometric and exponential distributions share the property of absence of memory, the former among discrete distributions, the latter among absolutely continuous distributions. Let us now consider a sequence _(X n)n_ ∈N of random numbers with geometric distributions with parameters _pn_ : 

**==> picture [161 x 12] intentionally omitted <==**

We assume that _npn_ converges to _λ >_ 0, as _n_ →∞. We put _Yn_ = _[X] n[n]_[and denote by] _FYn_ the c.d.f. of _Yn_ . We have that 

**==> picture [41 x 10] intentionally omitted <==**

where _F_ is the c.d.f. of exponential distribution with parameter _λ >_ 0, i.e.: 

**==> picture [126 x 31] intentionally omitted <==**

Indeed for _x <_ 0, _FYn_ ≡ 0, as ⊢ _Yn_ ≥ 0. For _x_ ≥ 0 

**==> picture [170 x 122] intentionally omitted <==**

where we have used the formula for the sum of geometric series. We write 

_nx_ = [ _nx_ ] + _δn,_ with 0 ≤ _δn <_ 1 _._ 

We obtain therefore 

**==> picture [116 x 12] intentionally omitted <==**

5 Convergence of Distributions 

76 

which tends to 1 − _e_[−] _[λ][x]_ for _n_ →∞, since 

**==> picture [215 x 10] intentionally omitted <==**

which tends to − _λx_ for _n_ →∞, whereas 

**==> picture [81 x 16] intentionally omitted <==**

as 0 ≤ _δn <_ 1 and _pn_ −−−→ _n_ →∞[0.] 

## **5.3 Convergence of Binomial Distribution to Poisson Distribution** 

We now provide an approximation of the binomial distribution when we consider the number of successes in a large number of trials. 

Let _(X n)n_ ∈N be a sequence of binomially distributed random numbers with parameters _n, pn_ such that _npn_ → _λ_ with _λ >_ 0 as _n_ →∞. For example _X n_ represent the number of successes in _n_ Bernoulli trials with parameter _pn_ . As the number of trials grows to infinity we send to 0 the probability of success in a single trial. For 0 ≤ _k_ ≤ _n_ : 

**==> picture [181 x 59] intentionally omitted <==**

multiplication and division by _n[k]_ 

**==> picture [211 x 25] intentionally omitted <==**

We observe that: 

**==> picture [209 x 25] intentionally omitted <==**

- _(npn)[k]_ tends to _λ[k]_ for _n_ →∞; 

- _(_ 1 − _pn)_[−] _[k]_ tends to 1 for _n_ →∞; 

- _(_ 1 − _pn)[n]_ tends to _e_[−] _[λ]_ for _n_ →∞ as 

**==> picture [196 x 10] intentionally omitted <==**

tends to − _λ_ . 

5.3 Convergence of Binomial Distribution to Poisson Distribution 

77 

It follows that for _k_ ∈ N 

**==> picture [105 x 24] intentionally omitted <==**

and therefore the sequence of binomial c.d.f.’s with parameters _n, pn_ tends to Poisson c.d.f. with parameter _λ_ . 

## **5.4 De Moivre-Laplace Theorem** 

We consider now another type of convergence for sequences of binomial c.d.f’s. We send the number of trials to infinity but this time we keep fixed the probability of success in a single trial. In order to obtain convergence we need to perform a linear rescaling. 

**Theorem 5.4.1** _Let (X n)n_ ∈N _be a sequence of random numbers with binomial distribution Bn(n, p) with_ 0 _< p <_ 1 _and let X n_[∗] _[be][the][corresponding]_[standardized] _random numbers given by_ 

**==> picture [128 x 26] intentionally omitted <==**

˜ _for n_ ∈ N \ {0} _. Where p_ = 1 − _p. Then we have for all n_ ∈ N \ {0} 

**==> picture [127 x 24] intentionally omitted <==**

1 _where hn_ = _and the error En(x) tends uniformly to_ 0 _when x ranges on_ ~~�~~ _np_ ˜ _p I (X n_[∗] _[)]_[ �][[−] _[K][,][ K]_[]] _[ for any fixed constant][K.]_ 

_Proof_ The set _I (X n)_ of the possible values of _X n_ is _I (X n)_ = {0 _,_ 1 _, . . . , n_ }. Therefore 

**==> picture [201 x 11] intentionally omitted <==**

1 where _hn_ = ~~�~~ _np_ ˜ _p_ is the spacing between possible values of _X n_[∗][.] We define _φn(x)_ = log **P** _(X n_[∗][=] _[x][)]_[for] _[x]_[∈] _[I][ (][X] n_[∗] _[)]_[and][consider][its][incremental] ratio: 

**==> picture [195 x 25] intentionally omitted <==**

5 Convergence of Distributions 

78 

Putting _k_ = _np_ + _x_ � _np_ ˜ _p_ , we obtain 

**==> picture [226 x 144] intentionally omitted <==**

Using the 1-order expansion of the logarithm log _(_ 1 + _x)_ = _x_ + _O(x_[2] _)_ , we obtain 

**==> picture [241 x 145] intentionally omitted <==**

The function _φn(x)_ is not defined everywhere, but only for _x_ in _I (X n_[∗] _[)]_[. We can extend] it to values between two elements of _I (X n_[∗] _[)]_[ by linear interpolation. In this way we] can write 

**==> picture [333 x 69] intentionally omitted <==**

**==> picture [187 x 82] intentionally omitted <==**

5.4 De Moivre-Laplace Theorem 

79 

Since _φn(x)_ = log **P** _(X n_[∗][=] _[x][)]_[, we obtain] 

**==> picture [135 x 16] intentionally omitted <==**

3 | _x_ | + | _x_ | where _En(x)_ = _O_ . � ~~√~~ _n_ � We can estimate _e[φ][n][(]_[0] _[)]_ in the following way: _X n_[∗][is a standardized random number,] i.e. **P** _(X n_[∗] _[)]_[ =][ 0 and] _[ σ]_[2] _[(][X] n_[∗] _[)]_[ =][ 1. By the Chebychev inequality, we have that:] 

**==> picture [87 x 22] intentionally omitted <==**

_K_ can be chosen so that this probability is arbitrary small, that is for every _ϵ >_ 0 there is _K_ such that: 

**==> picture [155 x 22] intentionally omitted <==**

**==> picture [244 x 13] intentionally omitted <==**

**==> picture [129 x 23] intentionally omitted <==**

Moreover 

**==> picture [219 x 26] intentionally omitted <==**

Since _En(X )_ tends uniformly to 0 on bounded interval and[�] _x,_ | _x_ | _<K[h][n][e]_[−] _[x]_ 2[2] is the _K_ Riemann sum for the function _e_[−] _[x]_ 2[2] and tends to �− _K[e]_[−] _[x]_ 2[2] _dx_ , we have for _n_ sufficiently large that: 

**==> picture [137 x 25] intentionally omitted <==**

Let _K_ tending to infinity, we obtain 

**==> picture [101 x 25] intentionally omitted <==**

so that 

**==> picture [82 x 25] intentionally omitted <==**

5 Convergence of Distributions 

80 

It follows that 

**==> picture [133 x 24] intentionally omitted <==**

where _En(x)_ is an error that tends uniformly to 0 for _x_ ranging on the possible values of _X n_[∗][in a bounded interval.] 

As application of the theorem, one obtains an approximation of the c.d.f. of the binomial distribution. Given _a, b, a < b_ : 

**==> picture [249 x 28] intentionally omitted <==**

1 This is the Riemann sum of _n(x)_ = _e_[−] _[x]_ 2[2] , therefore it converges to ~~√~~ 2 _π_ 

**==> picture [144 x 26] intentionally omitted <==**

where _N (x)_ is the c.d.f. of standard Gaussian distribution. The c.d.f. _Fn(x)_ of _X n_[∗] converges to _N (x)_ since 

**==> picture [229 x 27] intentionally omitted <==**

with lim _n[(][x][)]_[=][0.][The][Chebychev][inequality][states][that] **[P]** _[(][X] n_[∗][≤−] _[k][)]_[can][be] _n_ →∞ _[E]_[′] made arbitrarily small. Also _N (_ − _k)_ tends to 0 for _k_ −→∞. Therefore the c.d.f. of standardized binomial distributions tend to _N_ . 

## **Chapter 6 Discrete Time Markov Chains** 

## **6.1 Homogeneous Discrete Time Markov Chains with Finite State Space** 

We define a _homogeneous Markov chain_ with _finite state space S_ ⊂ R as a sequence of random numbers _(Xi )i_ ∈N ⊂ _S_ for _i_ ∈ N such that: 

**==> picture [253 x 11] intentionally omitted <==**

where 

1. _ρsi_ , _si_ ∈ _S_ , is called _initial distribution_ : 

**==> picture [152 x 23] intentionally omitted <==**

2. _ps,s_[′] = [ _P_ ] _s,s_[′] , are called _transition probabilities_ and satisfy: 

   - 0 ≤ _pi j_ ≤ 1; 

**==> picture [147 x 12] intentionally omitted <==**

They can be arranged in a matrix _P_ called _transition probability matrix_ of entries 

**==> picture [62 x 10] intentionally omitted <==**

The Markov chain _(Xi )i_ ∈N can be seen as representing the evolution of a system that moves from one state to another in a random fashion. We have assumed that _S_ ⊂ R, but it may be convenient to consider in some situations a general finite set _S_ . In this case _Xi_ are not random numbers, but random entities. However what follows goes through without any change. 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_6 

81 

6 Discrete Time Markov Chains 

82 

We show now that _ps,s_[′] is the probability to go from state _s_ to state _s_[′] . Moreover we show that the probability that _Xr_ +1 = _s_[′] conditional to all previous history _X_ 0 = _s_ 0 _, . . . , Xr_ −1 = _sr_ −1 _, Xr_ = _s_ depends just on _s_ and is equal to _ps,s_[′] ( _Markov property_ ). Indeed: 

**==> picture [245 x 81] intentionally omitted <==**

provided that the probability of the conditioning event, which is at denominator, is positive (this is required to compute the conditional probability). 

_Example 6.1.1 (Random walk)._ A _random walk_ in an integer interval [ _a, b_ ] ⊂ Z, with _absorbing boundary conditions_ is a Markov chain with state space _S_ = [ _a, b_ ] and transition probability matrix: 

**==> picture [154 x 97] intentionally omitted <==**

where 0 _< p <_ 1. Boundary conditions are determined by the transition probabilities from state _a_ and _b_ . Other boundary conditions can be considered: reflecting, mixed, …In the case _p_ = 2[1][we speak of] _[ symmetric random walk]_[.] 

_Example 6.1.2 (Bernoulli-Laplace chain)._ Let us consider two urns _A_ and _B_ , each containing _N_ balls. The balls are assumed to be identical apart from their colors. Among the balls there are _N_ white balls and _N_ black balls. At each integer time we choose one ball from each urn and exchanges them. 

Let _Xi_ be the random number of white balls in _A_ at time _i_ . The state space is 

**==> picture [77 x 10] intentionally omitted <==**

The transition probability from state _k_ to state _l_ is given by: 

**==> picture [276 x 36] intentionally omitted <==**

6.1 Homogeneous Discrete Time Markov Chains with Finite State Space 

83 

**==> picture [244 x 11] intentionally omitted <==**

**==> picture [288 x 66] intentionally omitted <==**

The transition probabilities to other states are zero. This applies also to the case _k_ = 0 and _k_ = _N_ . The transition matrix is therefore: 

**==> picture [176 x 73] intentionally omitted <==**

## **6.2 Transition Probability in n Steps** 

By using composite probability formula we can compute the probability for a Markov chain to go from state _s_ to state _s_[′] in _n_ steps. Let _s_ 0 _, s_ 1 _, . . . , sm_ −1 _, s_ be a sequence of states such that _ρs_ 0 _ps_ 0 _,s_ 1 _ps_ 1 _,s_ 2 · · · _psm_ −1 _,s_ are strictly positive. We have: 

**==> picture [207 x 11] intentionally omitted <==**

**==> picture [221 x 24] intentionally omitted <==**

**==> picture [249 x 154] intentionally omitted <==**

6 Discrete Time Markov Chains 

84 

Thisprobability _doesnot_ dependon _m_ ,butjuston _n_ ,thatisthenumberofintermediate steps. It is obtained as the element with coordinates _s, s_[′] of the _n_ -th power of the transition matrixprobability: _P_ . In the following we will use the common notation _ps[(][n] ,s[)]_[′][for this] 

**==> picture [174 x 16] intentionally omitted <==**

By convention one defines: 

**==> picture [128 x 37] intentionally omitted <==**

## **6.3 Equivalence Classes** 

Let _(Xi )i_ ∈N be a homogeneous Markov chain. We say that the state _s communicates_ with the state _s_[′] if there exists _n >_ 0 such that 

**==> picture [38 x 15] intentionally omitted <==**

that is if there exists a path _s, s_ 1 _, . . . , sn_ −1 _, s_[′] such that all transition probabilities _ps,s_ 1 _, ps_ 1 _,s_ 2 _, . . . , psn_ −1 _,sn_ are strictly positive. We will use the notation _s_ ≺ _s_[′] to indicate that _s_ communicates with _s_[′] . 

Two states _s_ , _s_[′] , are said to be _equivalent_ if _s_ ≺ _s_[′] and _s_[′] ≺ _s_ . This is an equivalence relation, i.e. it is reflexive, symmetric and transitive. The first two properties are evident. Transitivity follows from transitivity of communication. Assume that _s_ ≺ _s_[′] and _s_[′] ≺ _s_[′′] . Then there are _n_ 1 _, n_ 2 such that _ps[n] ,_[1] _s_[′] _[>]_[ 0 and] _[p] s[n]_[′][2] _,s_[′′] _[>]_[ 0. It follows that] _s_ ≺ _s_[′′] . Indeed: 

**==> picture [240 x 28] intentionally omitted <==**

The communication relation ≺ between states can be extended without ambiguity to equivalence classes. We indicate with [ _s_ ] the equivalence class of the state _s_ , i.e. the set of all states _s_[′] equivalent to _s_ according to the previously introduced relation. When _s_ ≺ _s_[′] we say that _s_[′] _follows s_ . We say that [ _s_ ] communicates with [ _s_[′] ] and write [ _s_ ] ≺[ _s_[′] ] if _s_ ≺ _s_[′] . Using the transitivity property it is easy to check that this is a well-posed definition, i.e. it does not depend on the choices of the representatives in the equivalence classes. 

An equivalence class is said to be _maximal_ if it is not followed by any other class with respect to the communication relation. If a Markov time is in a state of a maximal equivalence class, then at all subsequent times, it will be in states of the same class with probability 1. 

85 

6.3 Equivalence Classes 

Another characteristic of a state of a Markov chain is its _period_ . Let _s_ ∈ _S_ be a state of a Markov chain and let: 

**==> picture [102 x 14] intentionally omitted <==**

If _A_[+] _s_[̸=][∅][, we define the] _[ period]_[of] _[ s]_[ as the greatest common divisor (GCD) of the] elements of _A_[+] _s_[. If the period of] _[ s]_[ is 1, we say that] _[ s]_[ is an] _[ aperiodic]_[ state. For example,] in the random walk on the interval [ _a_ , _b_ ] with absorbing boundary conditions all states _s_ with _a < s < b_ have period 2. 

_All states of an equivalence class have the same period_ . Therefore one can speak of the period of an equivalence class. 

_Proof_ Let us consider two equivalent states _s_ ∼ _s_[′] , and _q_ , _q_[′] their periods. It is enough to show that _q_[′] divides every _n_ ∈ _A_[+] _s_[. In force of the equivalence, there is] _[ n]_[1] such that _ps[(][n] ,s_[1][′] _[)][>]_[ 0 and there is] _[ n]_[2][such that] _[p] s[(][n]_[′] _,_[2] _s[)][>]_[ 0. Then] _[ (][n]_[1][ +] _[ n]_[2] _[)]_[ ∈] _[A] s_[+][since] 

**==> picture [166 x 23] intentionally omitted <==**

Similarly _(n_ 1 + _n_ 2 _)_ ∈ _A_[+] _s_[′][; hence] _[ q]_[ and] _[ q]_[′][both divide] _[ (][n]_[1][ +] _[ n]_[2] _[)]_[. Moreover for all] _n_ ∈ _A_[+] _s_[,] _[ (][n]_[ +] _[ n]_[1][ +] _[ n]_[2] _[)]_[ ∈] _[A]_[+] _s_[′][, since] 

**==> picture [140 x 15] intentionally omitted <==**

Hence, _q_ and _q_[′] divide _(n_ + _n_ 1 + _n_ 2 _)_ for all _n_ ∈ _A_[+] _s_[and for all] _[ n]_[∈] _[A]_[+] _s_[′][. Since] _[ n]_[1] _[,][ n]_[2] are divisible by _q_ and by _q_[′] , _q_ and _q_[′] are both common divisors of _A_[+] _s_[and of] _[A]_[+] _s_[′][, so] that 

**==> picture [33 x 11] intentionally omitted <==**

An equivalence class _C_ of period _q <_ ∞ can be decomposed in _q_ subsets: 

**==> picture [118 x 11] intentionally omitted <==**

with the property that if _s_ ∈ _Ci_ , _s_[′] ∈ _C j_ and _ps[(][n] ,s[)]_[′] _[>]_[0 then] 

**==> picture [95 x 10] intentionally omitted <==**

If a maximal equivalence class _C_ has period _q_ , _C_ 0 _, C_ 1 _, . . . , Cq_ −1 are cyclically visited by the Markov chain: i.e. if _X_ 0 ∈ _Ci_ , then _X_ 1 ∈ _C_ [ _i_ +1] _modq_ , _X_ 2 ∈ _C_ [ _i_ +2] _modq_ with probability 1, where we use the notation [ _k_ ] _q_ for the element of the set {0 _, . . . , q_ − 1} that is equivalent to _k_ modulo _q_ . 

86 

6 Discrete Time Markov Chains 

## **6.4 Ergodic Theorem** 

We want to study the behavior of a Markov chain as time proceeds. 

An important result states that a Markov chain with finite state space and a single aperiodic equivalence class has the property that the distribution on state space converges to a limit that does not depend on the initial state. This is the result of the following theorem called _ergodic_ theorem (see e.g. Gnedenko (1997) for a proof). 

**Theorem 6.4.1** (Ergodic theorem) _Let (Xi )i_ ∈N _be a homogeneous Markov chain with a finite state space. If the chain is irreducible (i.e. there is a unique equivalence class) and aperiodic (i.e. the period is 1), then there is a probability distribution Π_ = _(πs)s_ ∈ _S on the state space and constants C >_ 0 _and_ 0 ≤ _δ <_ 1 _such that for all s_[′] _, s_ ∈ _S :_ 

**==> picture [86 x 15] intentionally omitted <==**

_In other words there are πs, s_ ∈ _S, such that:_ 

**==> picture [69 x 9] intentionally omitted <==**

**==> picture [73 x 27] intentionally omitted <==**

**==> picture [66 x 17] intentionally omitted <==**

_with exponential speed._ 

This theorem can be used also in the case when the period _q_ is strictly larger than 1, by considering the Markov chain with transition matrix _P[q]_ . Indeed, the restriction of this chain to each of the subsets _C_ 0 _, C_ 1 _, . . . , Cq_ −1 satisfies the hypothesis of ergodic theorem. 

The probability distribution _Π_ that appears in the statement of the ergodic theorem is an _invariant_ (or stationary) distribution for the Markov chain: this means that if we take it as initial distribution, so that **P** _(X_ 0 = _s)_ = _πs_ for every _s_ ∈ _S_ , then for every _s_ ∈ _S_ and for every _n_ ≥ 0 

**==> picture [71 x 9] intentionally omitted <==**

This property allows us to compute _πs_ as the solution of a system of linear equations. Indeed: 

**==> picture [108 x 64] intentionally omitted <==**

6.4 Ergodic Theorem 

87 

Moreover, since _πs_ is a probability distribution, we have 

**==> picture [53 x 23] intentionally omitted <==**

Under the hypothesis of the ergodic theorem one can show that there is one and only one solution for this system of | _S_ | + 1 equations in | _S_ | unknowns; one of the equations, in this case one of the first | _S_ | equations, is a linear combination of the others and therefore it can be skipped in the solution of the system: 

**==> picture [203 x 25] intentionally omitted <==**

where we have represented _Π_ as | _S_ |-dimensional vector. The ergodic theorem tells us that as time advances the Markov chain forgets the initial state and reaches an equilibrium. We show now the _uniqueness_ of the invariant measure. 

_Proof_ Let us assume that _(μs)s_ ∈ _S_ is another probability distribution on the state space satisfying system (6.4). We have 

**==> picture [70 x 25] intentionally omitted <==**

where we have represented the distribution _(μs)s_ ∈ _S_ as the | _S_ |-dimensional column vector _μ_ . We have 

**==> picture [219 x 12] intentionally omitted <==**

If _n_ tends to infinity, by ergodic theorem _P[n]_ converges to the matrix: 

**==> picture [70 x 55] intentionally omitted <==**

therefore for _s_ ∈ _S_ 

**==> picture [140 x 23] intentionally omitted <==**

By taking the limit lim _n_ →+∞ _ps[(][n]_[′] _,[)] s_[=] _[ π][s]_[, we have] 

**==> picture [153 x 37] intentionally omitted <==**

## **Chapter 7 Continuous Time Markov Chains** 

## **7.1 Introduction** 

In this chapter we shall introduce some simple queueing systems. For further reading, we refer to [7, 8]. 

A _queueing system_ can be described in terms of servers and a flow of clients who access servers and are served according to some pre-established rules. The clients after service can either stay in the system or leave it, also according to some established rules. 

The simplest case is when there is a single set of servers and a flow of clients accessing to it. If there is at least one free server, then an incoming client is served right away. Otherwise, i.e. if all servers are engaged, he is put in a queue and waits for his turn. Once a client is served, he leaves the system. 

Usual hypotheses are that service times are stochastically independent, identically distributed, and moreover that they are stochastically independent from the flow of clients’ arrivals. One would like to obtain the probabilities that, at given times, there are some numbers of clients in the system. For this one needs to introduce a random number for each time _t_ ; this leads us to introduce the notion of _stochastic process_ . 

**Definition 7.1.1** _A stochastic process (X t )t_ ∈ _I with I interval of_ R _, is a family of random numbers with index varying in some interval I of_ R _._ 

Speaking of stochastic processes therefore one refers to continuous index space, where the index is usually interpreted as time. Markov chains, introduced in previous chapter, can be considered as _discrete time stochastic processes_ . 

We model the flow of incoming clients by a stochastic process _Nt_ , representing the number of clients arrived before time _t_ , which is assumed to be stochastically independent from service times. For fixed _t_ , _X t_ represents the random number of the clients who are present in the system at time _t_ . 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_7 

89 

7 Continuous Time Markov Chains 

90 

In order to characterize a system such as that we have described, one needs to specify: 

1. the stochastic process ruling the flow of incoming clients; 

2. the distribution of service times; 

3. the number of servers. 

It is customary to adopt the following notation to indicate the specifications of a given queueing system: 

1. _M_ denotes the Poisson process for the flow of incoming clients or exponential distribution for service times; 

2. _Er_ denotes the Erlang distribution with parameter _r_ for the inter-arrival times of clients (that are supposed to be stochastically independent and identically distributed) or for service times. The Erlang distribution with parameter _r_ is the distribution of a sum of _r_ stochastically independent exponential random numbers with the same parameter; 

3. _D_ denotes deterministic (non-random) inter-arrival times or service times; 

4. _G_ indicates that one does not make any particular hypothesis on the inter-arrival times or service times (that however are always assumed to be stochastically independent). 

A process of the type we have described will be indicated by three symbols separated by two slashes. The first symbol refers to the distribution of inter-arrival times, always assumed to be stochastically independent and identically distributed (i.i.d.). The second symbol refers to the distribution of service times. The third symbol indicates the number of servers; it can possibly take the value ∞. 

We shall consider three examples of queueing systems and precisely the systems _M/M/_ 1, _M/M/n_ with _n >_ 1 and _M/M/_ ∞. Before that we shall speak about continuoustimeMarkovchainswithcountablestatespace,andinparticularintroduce the Poisson process _Nt_ , _t_ ≥ 0, that for these queueing systems represents the number of clients who entered the system before time _t_ . 

## **7.2 Homogeneous Continuous Time Markov Chains with Countable State Space** 

An homogeneous continuous time Markov chain is a stochastic process _(X t )t_ ≥0 with _I (X t )_ = N characterized by the initial distribution _(ρs)s_ ∈N, and for every _t >_ 0 a transition matrix _p(t)s,s_[′] = [ _Π_ ] _ss_ ′ _(t)_ . As in the case of discrete time case they must respectively satisfy 

**==> picture [144 x 50] intentionally omitted <==**

7.2 Homogeneous Continuous Time Markov Chains with Countable State Space 

91 

for every _t >_ 0. If 0 = _t_ 0 _< t_ 1 _<_ · · · _< tn_ −1 _< tn_ , then 

**==> picture [207 x 26] intentionally omitted <==**

It follows from conditions of compatibility that transition matrices are related by _Chapman-Kolmogorov equations_ that can be expressed in synthetic form by: 

**==> picture [156 x 11] intentionally omitted <==**

or explicitly: 

**==> picture [144 x 22] intentionally omitted <==**

In order to treat interesting examples, such as those arising from queueing theory, we need to consider the case of strictly denumerable state spaces. In this case _Π(t)_ is a matrix with infinitely many rows and columns with non-negative entries, such that the sum of the series of the elements of each row is equal to 1. 

The product of two matrices of this kind can be defined according to the usual row times column rule, where the finite sum is replaced by a series. It is easy to check that the result is still a matrix of this kind. 

Inthecaseofdiscretetimethetransitionprobabilitiesinmorestepscanbeobtained from those in one step. In the case of continuous time analogously transition probabilities in a finite time _t_ can be obtained starting from their behavior as _t_ becomes infinitely small. The simplest case is the Poisson process. 

## **7.3 Poisson Process** 

A _Poisson process_ is a continuous time Markov chain with state space _S_ = N. In the following we shall use a Poisson process as a model for the flow of clients entering a queueing system. For the quantities that we shall consider the order in which clients are served does not matter. A Poisson process _N_ = _(Nt )t_ ≥0 with parameter _λ_ , where _λ >_ 0, is characterized by the following properties: 

1. _ps,s(h)_ = 1 − _λh_ + _o(h)_ ; 

2. _ps,s_ +1 _(h)_ = _λh_ + _o(h)_ ; 

3. _ps,s_[′] _(h)_ = _o(h)_ for _s_[′] ∈{ _/ s, s_ + 1}, 

where _o(h)_ is infinitesimal of order larger than _h_ , uniformly in _s_ and _s_[′] . 

Starting from this hypothesis we can obtain the _Kolmogorov forward equations_ , a system of infinitely many differential equations for transition probabilities. Let us fix _s_ ¯ = 0 and the initial distribution _ρ_ 0 = 1 _, ρs_ = 0 for _s_ ̸= 0, i.e. **P** _(N_ 0 = 0 _)_ = 1. 

7 Continuous Time Markov Chains 

92 

We put: 

**==> picture [111 x 11] intentionally omitted <==**

and denote by _μ_[′] _s_[the][first][derivative][of] _[μ][s]_[.][The][functions] _[μ][s]_[verify][the][system][of] equations: 

**==> picture [254 x 25] intentionally omitted <==**

> [+] _[ h][)]_[ −] _[μ][s][(][t][)]_ as we now show. Consider for _s >_ 0 the incremental ratio _[μ][s][(][t]_ for _h h >_ 0. We have: 

**==> picture [322 x 143] intentionally omitted <==**

By taking the limit _h_ ↓ 0, we obtain an equation for the right derivative: 

**==> picture [169 x 11] intentionally omitted <==**

where we have used the notation for the derivative since it is easy to show that it exists. For _s_ = 0, we obtain for _h >_ 0: 

**==> picture [316 x 101] intentionally omitted <==**

7.3 Poisson Process 

93 

that in the limit _h_ ↓ 0 converges to the equation 

**==> picture [77 x 12] intentionally omitted <==**

As we show below the solution of the system is given by 

**==> picture [125 x 22] intentionally omitted <==**

i.e. for each _t_ we have that _Nt_ has Poisson distribution with parameter _λt_ . ¯ ¯ If we take _ρs_ ¯ = 1 and _ρs_ = 0 for _s_ ̸= _s_ i.e. assume that **P** _(N_ 0 = _s)_ for some arbitrary state _s_ ¯, then we obtain the transition probabilities starting from _s_ ¯: 

**==> picture [243 x 37] intentionally omitted <==**

Let us prove that (7.2) provides a solution for the system with initial state _s_ ¯. Let us consider the generating function: 

**==> picture [96 x 22] intentionally omitted <==**

We derive _Φ(z, t)_ with respect to _t_ . It is easy to see that the derivative can be exchanged with the series. By applying the system of equation for _μs(t)_ = _ps_ ¯ _,s(t)_ , we obtain 

**==> picture [325 x 29] intentionally omitted <==**

Therefore 

**==> picture [194 x 24] intentionally omitted <==**

so that 

**==> picture [120 x 10] intentionally omitted <==**

¯ that is _Φ(z, t)_ = _e[K] e[λ][(][z]_[−][1] _[)][t]_ . Since _μs_ ¯ _(_ 0 _)_ = 1 and _μs(_ 0 _)_ = 0 for _s_ ̸= _s_ , we have _Φ(z,_ 0 _)_ = _z[s]_[¯] . We have therefore: 

**==> picture [225 x 28] intentionally omitted <==**

7 Continuous Time Markov Chains 

94 

**Fig. 7.1** Scheme of Poisson process with parameter _λ_ 

**==> picture [192 x 50] intentionally omitted <==**

**----- Start of picture text -----**<br>
λ λ λ λ<br>0 1 2 3<br>**----- End of picture text -----**<br>


¯ It follows that _ps_ ¯ _,s(t)_ = 0 for _s < s_ , _ps_ ¯ _,s(t)_ = _([(] s[λ]_ −¯ _[t][)][s] s_[−¯] _)[s]_ ! _[e]_[−] _[λ][t]_[for] _[ s]_[≥¯] _[s]_[. The Poisson] process is non-decreasing with probability 1. It can be represented as in Fig. 7.1, when an arrow connecting two states with superscript _λ_ indicates that the transition intensity from one state to the other one is equal to _λ_ . We observe that an arrow enters every state _s_ with _s_ ≥ 1. These two arrows, one in-coming and one exiting, correspond to two terms, one with plus sign and one with minus sign, on the righthand side of the differential equation. For _s_ = 0 there is just an out-coming arrow, corresponding to the single term, with minus sign, on the right-hand side of the differential equation. 

If we indicate with _Ps(t)_ = _P(Nt_ = _s)_ the probability that Poisson process at time _t_ is in the state _s_ , then we have 

**==> picture [95 x 23] intentionally omitted <==**

where _ρs_ is the initial distribution. It follows that for every initial distribution the functions _(Ps(t))s_ ∈N satisfy the same system of differential equations. 

**==> picture [174 x 25] intentionally omitted <==**

The functions _( ps_ ¯ _,s(t))s_ ∈N can be considered as particular cases in which _ρs_ ¯ = 1 and _ρs_ = 0 for _s_ ̸= _s_ ¯. 

## **7.4 Queueing Processes** 

We now consider some examples of continuous time Markov chains that serve as models of queueing processes. As we have said in Sect. 7.1, in queueing theory there is a symbolic notation to indicate the type of a queueing system. In the examples we consider the flow of incoming clients follows a Poisson process with parameter _λ_ . Clients who find a free server start a service time and after service leave the system. When an arriving client finds all servers engaged, he is put in a queue. When a server becomes free, if there are clients waiting in queue, one of them starts its service time. 

For what we are interested in, the order in which clients access the service does not matter; we can assume, for example, that the order is randomly chosen, but other possible choices would not change the results. We assume that service times 

95 

7.4 Queueing Processes 

are stochastically independent, identically distributed and stochastically independent from the Poisson process ruling the flow of arrivals. We also assume that service times are exponentially distributed with some parameter _μ_ . 

A process of this type will be indicated with the symbol _M/M/n_ . The first _M_ means that the flow of arrivals is Poisson, the second _M_ means that service times are exponentially distributed, while _n_ denotes the number of servers and can vary from 1 to ∞ (∞ is an admissible value). 

## **7.5** _**M/M/**_ **∞ Queueing Systems** 

We consider an idealized situation in which there are infinitely many servers. The flow of arrivals is ruled by a Poisson process with parameter _λ_ and service times are exponentially distributed with parameter _μ_ . 

Let _X_ = _(X t )t_ ≥0 be the process indicating the number of clients who are in the system at time _t_ . As initial distribution we assume that: 

**==> picture [124 x 25] intentionally omitted <==**

i.e. no client is present in the system at time 0. As stated in previous section, service times are stochastically independent between themselves and from the arrivals’ process. In order to compute the intensity of service process, we obtain the probability that a client is served in time interval _(t, t_ + _h)_ , given that he has not been served up to time _t_ . If _T_ is service time for a client, we have: 

**==> picture [181 x 95] intentionally omitted <==**

where we have used first order expansion of the exponential _e_[−] _[μ][h]_ = 1 − _μh_ + _o(h)_ for small _h_ . Assume that there are _n_ clients in the system. If no one of them has been served up to time _t_ , the probability that at least one of them is served in time interval _(t, t_ + _h)_ is then: 

**==> picture [261 x 26] intentionally omitted <==**

96 

7 Continuous Time Markov Chains 

**Fig. 7.2** Graphical representation of a _M/M/_ ∞ queueing system 

**==> picture [198 x 72] intentionally omitted <==**

**----- Start of picture text -----**<br>
λ λ λ λ<br>0 1 2 3<br>μ 2μ 3μ 4μ<br>**----- End of picture text -----**<br>


where _T_ 1 _, . . . , Tn_ denote the service times of the clients and we have used the fact that they are stochastically independent and identically distributed. Therefore a client exits the system with an intensity which is proportional to the number of clients present in the system. The process can be represented as in Fig. 7.2. Putting _p_ 0 _,s(t)_ = _μs(t)_ , we can write forward Kolmogorov equations by using the rule described in Sect. 7.3: 

**==> picture [236 x 25] intentionally omitted <==**

for _i_ ≥ 1, where _μi_[′] _[(][t][)]_[ denotes the derivative of] _[ μ][i]_[.] 

We have seen that _n_ -steps transition probabilities of discrete time Markov chains satisfying the hypothesis of ergodic theorem converge as _n_ →∞ to the stationary distribution. Analogous results hold for continuous time Markov chains. Therefore we look for a stationary solution _( pi )i_ ≥0 of the system of equations, that is a solution which does _not_ depend on the time. We impose _μi_[′] _[(][t][)]_[=][0][so][that] _[μ][i][(][t][)]_[=] _[p][i]_[and] obtain: 

**==> picture [234 x 55] intentionally omitted <==**

By adding up the equations up to the _i_ -th one, we obtain the recursive formula: 

**==> picture [128 x 27] intentionally omitted <==**

> +∞ 1 _λ i_ By imposing the condition � _i_ =0 _i_ ! � _μ_ � _p_ 0 = 1, we obtain: 

**==> picture [92 x 30] intentionally omitted <==**

7.5 _M/M/_ ∞ Queueing Systems 

97 

**==> picture [245 x 53] intentionally omitted <==**

which is Poisson distribution with parameter _μ[λ]_[. We come to the conclusion that for] _M/M/_ ∞ the queueing system stationary distribution exists for all values of _λ_ and _μ_ . 

## **7.6** _**M/M/**_ **1 Queueing Systems** 

Also for _M/M/_ 1 service times are assumed to be stochastically independent and identically distributed with exponential distribution with parameter _μ_ . The arrival flow of clients is ruled by a Poisson process with parameter _λ_ which is stochastically independent from service times. 

For this system there is just one server. Therefore the intensity for a client to exit the system is equal to _μ_ independently from the number of clients present in the system. _M/M/_ 1 queueing system can be graphically represented as shown in Fig. 7.3. 

¯ The system of differential equations for the function _μs(t)_ = _ps_ ¯ _,s(t)_ , where _s_ is some fixed state, is then: 

**==> picture [112 x 24] intentionally omitted <==**

Also in this case we look for a _stationary solution_ , i.e. such that _μi_[′] _[(][t][)]_[ =][ 0 for] _[ i]_[∈][N] with _μi (t)_ = _pi_ , where _pi_ is a probability distribution. We obtain then the system of linear equations: 

**==> picture [152 x 55] intentionally omitted <==**

**Fig. 7.3** Scheme of _M/M/_ 1 queueing system 

**==> picture [193 x 72] intentionally omitted <==**

**----- Start of picture text -----**<br>
λ λ λ λ<br>0 1 2 3<br>μ μ μ μ<br>**----- End of picture text -----**<br>


7 Continuous Time Markov Chains 

98 

From this system we obtain, by adding up the first _n_ equations, the recursive relation 

**==> picture [117 x 26] intentionally omitted <==**

By imposing the condition[�] _i_[+∞] =0 _[p][i]_[=][ 1, we obtain] 

**==> picture [99 x 31] intentionally omitted <==**

This series is convergent if _μ[λ][<]_[ 1. In this case we get] 

**==> picture [54 x 24] intentionally omitted <==**

The stationary probability distribution is then 

**==> picture [158 x 26] intentionally omitted <==**

The stationary probability distribution is a shifted geometric distribution with parameter _μ[λ]_[(the][set][of][possible][values][is][N][instead][of][N][ \ {][0][}][).][It][exists][if][and][only][if] _μλ[<]_[1][or] _[λ][<][μ]_[,][i.e.][if][the][intensity][of][arrivals][of][clients][is][strictly][less][than][the] parameter of the exponential distribution of service times. 

## **7.7** _**M/M/n**_ **Queueing Systems** 

We finally consider _M/M/n_ queueing systems with _n_ ≥ 2, i.e. with a finite number of servers larger than 1. From considerations similar to those developed for the other cases we obtain the following system of equations for transition probabilities _μ_[′] _s[(][t][)]_[=] _[p][s]_[¯] _[,][s][(][t][)]_[, where] _[s]_[¯][is some fixed state:] 

**==> picture [256 x 85] intentionally omitted <==**

7.7 _M/M/n_ Queueing Systems 

99 

**==> picture [400 x 73] intentionally omitted <==**

**----- Start of picture text -----**<br>
λ λ λ λ λ λ<br>0 1 2 3 n−1 n n+1 n+2<br>μ 2μ 3μ n μ n μ n μ<br>**----- End of picture text -----**<br>


**Fig. 7.4** Scheme of a _M/M/n_ queueing system with initial state in 0 

where _λ_ and _μ_ are, as in previous cases, respectively the parameter of the Poisson process ruling the arrival of clients and of the exponential distribution of service times. The system is graphically represented in Fig. 7.4. 

Let us now look for the stationary distribution by imposing _μi_[′] _[(][t][)]_[=][0][for][all] _i_ ∈ N. If we denote _pi_ ≡ _μi (t)_ , we obtain the following system of linear equations: 

**==> picture [124 x 115] intentionally omitted <==**

We obtain the following recursive equations: 

**==> picture [132 x 51] intentionally omitted <==**

Therefore we have: 

**==> picture [156 x 57] intentionally omitted <==**

A solution of the system exists if 

**==> picture [169 x 30] intentionally omitted <==**

7 Continuous Time Markov Chains 

100 

The first term on the left-hand side is a finite sum. The series of the second term can be rewritten by putting _j_ = _i_ − _n_ as 

**==> picture [92 x 31] intentionally omitted <==**

The condition of convergence is therefore _n[λ] μ[<]_[ 1, i.e.] _[ λ][ <][ n][μ]_[. This result answers] the problem of how many servers are needed for a queueing system with some fixed Poisson flow of incoming clients so that the queue stabilizes (so that a stationary distribution exists). For _λ < nμ_ we have: 

**==> picture [256 x 94] intentionally omitted <==**

## **7.8 Queueing Systems in Stationary Regime and Little’s Formulas** 

For Markov queueing systems introduced in the previous sections the existence of an invariant distribution allows us to consider a stationary regime for the process _X_ representing the number of clients present in the system. In the stationary regime probabilistic characteristics of the process don’t vary in time. The stationary regime is obtained by taking as initial distribution the stationary distribution. 

It can be shown that, when a stationary distribution exists, these queueing systems evolve towards stationary regime and moreover temporal averages of observables tend, as the length of the temporal interval tends to infinity, to the expectations of the observables computed in stationary regime. All this should be precisely stated and supported with proofs. We limit ourselves to accept it and to reason at intuitive level. We now consider some quantities or observables, which are relevant for the study of queueing systems and their efficiency, and establish some useful relations. From now on we shall always refer to queueing systems in stationary regime. 

In order to evaluate the efficiency of a queueing system, we introduce the _utilization factor ρ_ . This quantity is defined as the client’s average arrival rate _λ_ times the average service time _T_[¯] divided by the number _m_ of servers. It can be shown that the utilization factor is equal to the average percentage rate of utilization of servers. For a non-deterministic system in stationary regime it is known that _ρ <_ 1, see also [12], 

7.8 Queueing Systems in Stationary Regime and Little’s Formulas 

101 

i.e. that with probability one servers do not work full time. A server will be free for a positive percentage of time. Other interesting quantities are: 

1. the average number _L_ of clients present in the system; 

2. the average number _L q_ of clients waiting in queues; 

3. the average time _W_ that a client spends in the system; 

4. the average time _Wq_ that a client spends waiting in queues. 

The last two quantities are related by the equation 

**==> picture [59 x 13] intentionally omitted <==**

where _T_[¯] is the equation of service time. 

Let us assume that every client pays an amount equal to the time he spends in the system. In a time interval of length _t_ the expectation of the amount paid by clients is given, apart from quantities of order smaller than _t_ , by _λt_ (expectation of the number of clients entering the system in a time interval of length _t_ ) times _W_ (expectation of the time a client spends in the system). Alternatively the same quantity is given by _Lt_ . By equating the expressions and letting _t_ tend to infinity, we get first _Little’s formula L_ = _λW_ . 

Analogously if we assume that a client pays an amount equal to the time he spends in queue, we get the second _Little’s formula L q_ = _λWq_ . 

Little’s formulas apply to a large class of queueing systems in stationary regime. 

Let us consider the case of _M/M/_ 1 queueing system. As we have seen, this system has an invariant distribution if and only if _λ < μ_ , where _λ_ is the parameter of Poisson process of incoming clients and _μ_ is the parameter of the exponential distribution of service time. In this case the stationary distribution for the number of clients present in the system is given by: 

**==> picture [95 x 27] intentionally omitted <==**

We have therefore 

and 

**==> picture [261 x 92] intentionally omitted <==**

Therefore by using Little’s formulas we have: 

**==> picture [135 x 24] intentionally omitted <==**

7 Continuous Time Markov Chains 

102 

that satisfy the equation _W_ = _Wc_ + _T_[¯] , where _T_[¯] =[1] _μ_ distribution with parameter _μ_ ). 

_μ_[(expectation of exponential] 

In this case the utilization factor is _[λ] μ_[. We observe that, as] _[ ρ]_[ tends to 1, the average] number of clients present in the system and waiting in queue, as well as the average time spent by a client in the system, all tend to infinity. This is a general characteristics of random queueing systems. If one tries to increase utilization factor, one has to pay the price of an increase of the number of clients in queue and of their typical waiting times. Value 1 for the utilization factor is not reachable by a random queueing system in stationary regime, but it can be obtained by a deterministic system with one server where clients arrive at regular time intervals equal to the service time. 

## **Chapter 8 Statistics** 

We now introduce some basic notions in Bayesian statistics. For further reading, we refer to [5, 9, 10]. 

## **8.1 Bayesian Statistics** 

Assume that we know the value _xi_ of some characteristics, for example the height for every individual _i_ of a population _i_ = 1 _, . . . , N_ . We can then build up a cumulative distribution function _F(x)_ defined by 

**==> picture [89 x 22] intentionally omitted <==**

_F(x)_ can be interpreted as the c.d.f. of a random number _X_ , where _X_ is the height of an individual randomly chosen from the population (every individual is chosen with equal probability _N_[1][). Some relevant quantities can be extracted from] _[F][(][x][)]_[, such as] the expectation, the variance, the median and others. 

_F(x)_ (called _empirical c.d.f._ ) will always be of discrete type, but for large _N_ it is possible that it is well approximated by an absolutely continuous c.d.f. Similarly for two quantities _xi , yi_ for example height and weight relative to each individual, we can obtain the joint c.d.f. _F(x, y)_ defined by 

**==> picture [131 x 22] intentionally omitted <==**

_F(x, y)_ is the joint c.d.f. of the random vector _(X, Y )_ , where _X_ and _Y_ are respectively the height and the weight of a randomly chosen individual in the population. Also in this case relevant indices such as covariance, correlation coefficient, etc. can be 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_8 

103 

8 Statistics 

104 

extracted from _F(x, y)_ . The study of empirical c.d.f.’s is part of _descriptive statistics_ and is obviously related to the study of probability distributions. 

Often the data about the entire population we are interested in are not available. In this case one tries to form an evaluation of the distributions of quantities in the whole population starting from results obtained by sampling (that is by randomly extracting a subset of individuals of the population). These methods are part of what is called _statistical inference_ or _statistical induction_ , in the Bayesian approach, that we shall follow in this chapter. They are an application of Bayes’ Formula and therefore are part of Probability Theory. We deal here just with a few relevant examples in which a model based on some distribution is assumed to be fixed and one makes inference on one or a certain number of unknown parameters, that in Bayesian approach are treated as _random numbers_ . 

## **8.2 Conditional Density for Two Random Numbers** 

We now introduce the _conditional density_ of a random number _Y_ given another random number _X_ . Let _f (x, y)_ be the joint probability density function of _(X, Y )_ and _f X , fY_ the probability density functions of _X, Y_ , respectively. The conditional probability of the event _(a_ ≤ _Y_ ≤ _b)_ given _(x_ − _h_ ≤ _X_ ≤ _x_ + _h)_ is then given by 

**==> picture [260 x 28] intentionally omitted <==**

In order to give a meaning to the conditional probability given _(X_ = _x)_ , we let _h_ tend to 0. Assume that _f (x, y)_ satisfies the following conditions: 

1. _f (x, y)_ is continuous; 

2. _f X (x)_ is continuous. 

Then it is easy to see that if _f X (x) >_ 0 

**==> picture [235 x 26] intentionally omitted <==**

Previous argument justifies the definition of conditional density _f X (y_ | _x)_ of _Y_ given _X_ = _x_ under the condition _f X (x) >_ 0 as given by 

**==> picture [88 x 24] intentionally omitted <==**

We obtain then _Bayes’ formula for densities_ . From 

**==> picture [109 x 11] intentionally omitted <==**

105 

8.2 Conditional Density for Two Random Numbers 

and 

**==> picture [111 x 11] intentionally omitted <==**

we get 

**==> picture [125 x 24] intentionally omitted <==**

These formulas generalize to the _n_ -dimensional case. Let _X_ 1 _, . . . , X n_ be random numberswithjointprobabilitydensity _f (x_ 1 _, . . . , xn)_ .Let { _i_ 1 _, . . . , ik_ } beapropersubset of {1 _, . . . , n_ } and assume that the marginal density function _fi_ 1 _,...,ik (xi_ 1 _, . . . , xik )_ of _Xi_ 1 _, . . . , Xik_ is strictly positive at the point _(xi_ 1 _, . . . , xik )_ . Let { _j_ 1 _, . . . , jn_ − _k_ } = {1 _, . . . , n_ }\{ _i_ 1 _, . . . , ik_ }. Then the conditional density of _X j_ 1 _, . . . , X n_ − _k_ given _(Xi_ 1 = _xi_ 1 _, . . . , Xik_ = _xik )_ , provided that _fi_ 1 _,...,xik (xi_ 1 _, . . . , xik ) >_ 0, is defined by 

**==> picture [163 x 39] intentionally omitted <==**

As in the two-dimensional case we get Bayes’ formula for densities 

**==> picture [280 x 39] intentionally omitted <==**

This formula is applied to statistical inference in the Bayesian approach that will be treated in following sections. 

## **8.3 Statistical Induction on Bernoulli Distribution** 

Let us consider a sequence of events _(Ei )i_ =1 _,_ 2 _,..._ stochastically independent conditionally on the knowledge of a parameter _Θ_ such that 

**==> picture [91 x 10] intentionally omitted <==**

where 0 _< θ <_ 1. 

The events _Ei_ can be thought of as the result of experiments; their stochastic independence conditionally on the knowledge of the value of _Θ_ means that 

**==> picture [239 x 29] intentionally omitted <==**

for any _ϵi_ ∈{0 _,_ 1} for _i_ = 1 _, . . . , n_ . 

106 

8 Statistics 

Let _Θ_ have an a priori _probability density_ . We want to find out how the distribution of _Θ_ changes after _n_ experiments are performed. Assume that the results are _E_ 1 = _ϵ_ 1 _, . . . , En_ = _ϵn_ . The conditional density of _Θ_ given _E_ 1 = _ϵ_ 1 _, . . . , En_ = _ϵn_ is denoted by 

**==> picture [115 x 10] intentionally omitted <==**

and it is called a posteriori _density_ . By the composite probability law we have, given 0 ≤ _a < b_ ≤ 1 that 

**==> picture [310 x 24] intentionally omitted <==**

(8.1) 

By using the formula of total probabilities, that can be easily extended to this continuous case, and the conditional independence of _E_ 1 _, . . . , En_ given _Θ_ = _θ_ we can rewrite the right-hand side of (8.1) as 

**==> picture [160 x 32] intentionally omitted <==**

Therefore we have 

**==> picture [154 x 36] intentionally omitted <==**

for 0 ≤ _θ_ ≤ 1 where 

**==> picture [300 x 26] intentionally omitted <==**

In particular, if a priori distribution of _Θ_ is beta _B(α, β)_ with parameters _α_ and _β_ , the a posteriori distribution will also be beta _B(α_[′] _, β_[′] _)_ with parameters 

**==> picture [190 x 29] intentionally omitted <==**

where[�] _i[n]_ =1 _[ϵ][i]_[and] _[ n]_[ −][�] _i[n]_ =1 _[ϵ][i]_[are respectively the number of events that have and] have not taken place. Therefore 

**==> picture [294 x 38] intentionally omitted <==**

8.4 Statistical Induction on Expectation of Normal Distribution 

107 

## **8.4 Statistical Induction on Expectation of Normal Distribution** 

Let _(Xi )i_ = 1 _,_ 2 _,..._ be a sequence of random numbers that are stochastically independent given the knowledge of a parameter _Θ_ with conditional probability density 

**==> picture [147 x 26] intentionally omitted <==**

for some _σ >_ 0. 

By using Bayes’ formula for densities on _X_ 1 _, . . . , X n, Θ_ we get an expression for the a posteriori density of _Θ_ , i.e. the conditional density given _X_ 1 = _x_ 1 _, . . . , X n_ = _xn_ : 

**==> picture [227 x 56] intentionally omitted <==**

where _pn(x_ 1 _, . . . , xn)_ is the marginal density of _X_ 1 _, . . . , X n_ and we have denoted by a constant _K_ the quantity _pn(x_ 1 _, . . . , xn)_[−][1] , since it does not depend on _θ_ and can therefore thought of as a normalizing constant for the probability density _πn(θ_ | _x_ 1 _, . . . , xn)_ . In the future we shall denote any normalization constant by _K_ , even if its value changes from one formula to the other, in order not to introduce too many constants. If the a priori distribution of _Θ_ is Gaussian _N (μ_ 0 _, σ_ 0[2] _[)]_[, we obtain] 

**==> picture [317 x 146] intentionally omitted <==**

where 

8 Statistics 

108 

**==> picture [184 x 54] intentionally omitted <==**

and _K_ is the normalizing constant. If _x_ ¯ denotes the _sample average x_ ¯ = _[x]_[1][+][···] _n_[+] _[x][n]_ , the a posteriori distribution of _Θ_ is Gaussian 

**==> picture [153 x 31] intentionally omitted <==**

The expectation can be thought of as a weighted average of _μ_ 0 and _x_ ¯ with weights _σ_ 0[−][2] and _nσ_[−][2] . 

## **8.5 Statistical Induction on Variance of Normal Distribution** 

We consider now statistical induction on the variance of normal distribution. It is convenient to use as parameter the inverse of the variance, called _precision_ ; it is clear that precision carries the same amount of information as the variance. The term precision is related to the interpretation of random numbers as measurements of some quantity. Let _(X n)n_ =1 _,_ 2 _,..._ be a sequence of random numbers stochastically independent conditionally on the knowledge of the value of the parameter _Φ_ . 

Assume that the conditional probability density of each of the _Xi_ , given that _(Φ_ = _φ)_ , is equal to 

**==> picture [195 x 27] intentionally omitted <==**

where _μ_ is some constant. The conditional density of _X_ 1 _, . . . , X n_ given _(Φ_ = _φ)_ called the _likelihood factor_ is given by 

**==> picture [181 x 60] intentionally omitted <==**

where 

**==> picture [88 x 23] intentionally omitted <==**

8.5 Statistical Induction on Variance of Normal Distribution 

109 

is the _average of the squares of the deviations_ of the _xi_ ’s from _μ_ . If we assume that the a priori distribution of _Φ_ is _Γ (α_ 0 _, λ_ 0 _)_ , then the a posteriori density of _Φ_ , given that _X_ 1 = _x_ 1 _, . . . , X n_ = _xn_ , is given by: 

**==> picture [216 x 26] intentionally omitted <==**

for _φ >_ 0 and 0 otherwise. That is the a posteriori distribution of _Φ_ is gamma _Γ (α_ 0 + _[n]_ 2 _[,][ λ]_[0][ +] _[nS]_ 2[2] _[)]_[.] 

## **8.6 Improper Distributions** 

Let us go back to the induction on the expectation of normal distribution. We want to describe a vague initial state of information. This can be achieved by choosing an a priori distribution with large variance. We can let the variance tend to infinity. In the limit we do not get a probability distribution. 

Nonetheless we observe that the corresponding a posteriori distributions converge. The limiting a posteriori distribution can be alternatively obtained by introducing as a priori distribution the so called _uniform improper distribution_ density _π_ 0 _(θ)_ = _K_ . This _π_ 0 does not correspond to a probability distribution, but it must be interpreted in terms of the limiting procedure we have just described. 

## **8.7 Statistical Induction on Expectation and Variance of Normal Distribution** 

Let us now consider the case of statistical induction on both expectation and variance of a normal distribution. Assume that we are in a state of vague information, that, as we have said, can be described by means of an improper distribution. We have now two unknown parameters _Θ_ and _Φ_ , respectively the expectation and the precision, that is the inverse of the variance. Since _Φ_ can take only positive values, we consider as a priori distribution an improper uniform distribution for _Θ_ and log _Φ_ . This corresponds to the improper density: 

**==> picture [119 x 12] intentionally omitted <==**

Assume that we have a sequence of random numbers that are stochastically independent conditionally on the event that _Θ_ and _Φ_ take some definite values _θ_ and _φ_ and that their conditional density is: 

**==> picture [169 x 25] intentionally omitted <==**

8 Statistics 

110 

The conditional joint density of _X_ 1 _, . . . , X n_ , given _Θ_ = _θ, Φ_ = _φ_ , which is called likelihood factor, is then 

**==> picture [229 x 59] intentionally omitted <==**

_n n_ ¯ � _i_ =1 _[x][i]_ � _i_ =1 _[(][x][i]_[−¯] _[x][)]_[2] where _x_ = , _ν_ = _n_ − 1, _s_[2] = . The joint a posteriori density _n ν_ of _Θ, Φ_ is obtained by Bayes’ formula for densities and is given by: 

**==> picture [243 x 25] intentionally omitted <==**

From joint a posteriori probability density of _Θ_ and _Φ_ we can get their marginal densities by integrating with respect to the other variable. The integral with respect to _φ_ reduces to the integral of the gamma function. After collecting in the constant _K_ all factors that do not depend on _θ_ , we obtain 

**==> picture [281 x 27] intentionally omitted <==**

> [−] _[θ]_ From this it follows that the random number _T_ = _[x]_[¯][density with] _s_ ~~[√]~~ _ν_[has Student] _[ t] ν_ degrees of freedom 

**==> picture [109 x 29] intentionally omitted <==**

Analogously we obtain the a posteriori density of _Φ_ by integrating the conditional density _πn(θ, φ_ | _x_ 1 _, . . . , xn)_ with respect to _θ_ . It is a Gaussian integral that, apart from constant factors, gives a factor _φ_[−] 2[1] . The a posteriori marginal probability density of _Φ_ is 

**==> picture [303 x 26] intentionally omitted <==**

with _φ >_ 0. By making a linear change of variable we see that the random number _νs_[2] _Φ_ has a posteriori distribution with density 

**==> picture [78 x 19] intentionally omitted <==**

with _u >_ 0, i.e. is _χ_[2] -distribution with _ν_ degrees of freedom. The normalizing 1 constant is therefore given by _K_ = _ν_ 2 2 _Γ ([ν]_ 2 _[)]_[.] 

8.8 Bayesian Confidence Intervals and Hypotheses’ Testing 

111 

## **8.8 Bayesian Confidence Intervals and Hypotheses’ Testing** 

A synthetic description of a posteriori distribution can be achieved by means of confidence intervals or, in the multidimensional case, confidence regions. Given 0 _< α <_ 1, an _α_ - _level confidence interval_ or _confidence region_ is an interval or respectively a region whose a posteriori probability is 1 − _α_ . The choice of an interval or a region with this property is clearly arbitrary. In concrete situations one can base the choice on symmetry criteria if the a posteriori density is symmetric or alternatively one can choose the region with minimal volume in parameters’ space. 

In the Bayesian approach to statistics, hypotheses’ testing can be related to the definitions of confidence intervals or regions. The hypotheses that parameters have a given value is rejected if the value does not belong to the confidence interval or region. This procedure, it must be stressed, is arbitrary, since, as we have said, the interval or region can be arbitrarily chosen. Nevertheless, since in many situations there is a preferential choice, the use of hypotheses’ testing in Bayesian approach can be accepted as a shortened and less precise form of induction with respect to the complete analysis based on a posteriori distribution. 

## **8.9 Comparison of Expectations for Normal Distribution** 

Assume that we have two samples of size respectively _n_ 1 and _n_ 2 that, conditionally on the knowledge that the parameters _Θ_ 1 and _Θ_ 2 are equal respectively to _θ_ 1 and _θ_ 2, are stochastically independent samples with Gaussian distribution _N (θ_ 1 _, σ_ 1[2] _[)]_[ and] _N (θ_ 2 _, σ_ 2[2] _[)]_[respectively.][If][the][a][priori][density][of] _[Θ]_[1][and] _[Θ]_[2][is][uniform][improper,] _Θ_ 1 and _Θ_ 2 are stochastically independent a posteriori with Gaussian distribution _N (x_ ¯1 _,[σ] n_ 1[2] _[)]_[and] _[N][(][x]_[¯][2] _[,][σ] n_ 2[2] _[)]_[respectively,][where] _[x]_[¯][1] _[,][x]_[¯][2][are][the][sample][averages][of][the] samples. 

Indeed, since the samples are stochastically independent and _Θ_ 1 and _Θ_ 2 are stochastically independent in the a priori distribution, we can separately apply to the samples the results on the induction on the expectation of normal distribution in the case of uniform improper a priori distribution. If we define _Θ_ = _Θ_ 2 − _Θ_ 1, then the a posteriori distribution of _Θ_ is in _N (x_ ¯2 −¯ _x_ 1 _,[σ]_ 2[2] + _[σ]_ 1[2] _)_ . _n_ 2 _n_ 1 

Let us now consider the case when there is an extra parameter _Φ_ such that conditionally on the knowledge that _Φ_ = _φ_ and _Θ_ 1 = _θ_ 1, _Θ_ 2 = _θ_ 2, the two samples are stochastically independent with distributions respectively _N (θ_ 1 _, φ_[−][1] _)_ and _N (θ_ 2 _, φ_[−][1] _)_ . The conditional probability densities of the random numbers of the first and the second sample are then respectively 

8 Statistics 

112 

**==> picture [193 x 69] intentionally omitted <==**

Also here we consider the case of improper a priori distribution and precisely we assume that _Θ_ 1, _Θ_ 2, log _Φ_ are stochastically independent with uniform improper distribution on R. This corresponds for _Θ_ 1, _Θ_ 2, _Φ_ to an a priori improper density 

**==> picture [131 x 12] intentionally omitted <==**

Consider first statistical induction for _Φ_ . Here we can apply without any essential change what we have seen about the induction for normal distributions with two unknown parameters and obtain that the a posteriori density of _Φ_ is given by: 

**==> picture [102 x 26] intentionally omitted <==**

where _s_[2] = _ν_ 1 _s_ 1[2][+] _[ ν]_[2] _[s]_ 1[2][with] _[ ν][i]_[=] _[ n][i]_[−][1,] _[ i]_[=][ 1] _[,]_[ 2,] 

**==> picture [97 x 26] intentionally omitted <==**

and _xi, j_ is the _j_ -th value of the _i_ -th sample. By combining these results we can obtain the a posteriori probability density of _Θ_ = _Θ_ 2 − _Θ_ 1 in the case when _Φ_ is unknown. Indeed we have: 

**==> picture [318 x 154] intentionally omitted <==**

8.9 Comparison of Expectations for Normal Distribution 

113 

where we have used the change of variable _y_ = 2[1] � _(θ_ ~~�~~ − _n(_ 11 _x_ ¯2[+] −¯ _n_[1] _x_ 21 ~~�~~ _))_[2] + _s_[2] � _φ_ to express the integral in terms of a Gamma function. We obtain 

**==> picture [193 x 42] intentionally omitted <==**

where _ν_ = _ν_ 1 + _ν_ 2 and _K_ is now a suitable normalization constant. If we define 

**==> picture [81 x 36] intentionally omitted <==**

we see that the a posteriori distribution of _T_ is Student with _ν_ = _ν_ 1 + _ν_ 2 degrees of freedom. This allows us to use Student distribution’s table to obtain confidence intervals for _Θ_ . 

# **Part II Exercises** 

## **Chapter 9 Combinatorics** 

**Exercise 9.1** The game of bridge is played with 52 cards. Compute: 

1. The number of different ways a player can receive an handful of 13 cards. 

2. The number of different ways the cards can be distributed among 4 players. 

3. The number of different ways a player can receive an handful of 13 cards all different in values. Which is the number of different ways in which all 4 players receive cards all different in values? 

4. The number of different ways a player can receive flush number cards of the same sign. In how many ways can a player obtain at least 2 cards with equal value? 

**Solution 9.1** 1. The number of different ways a player can receive an handful of 13 cards is given by the simple combinations 

**==> picture [32 x 25] intentionally omitted <==**

Namely one has to choose 13 elements out of 52 without repetitions and without taking in account of the order. 

2. For the first player we have already computed the number of different ways she can receive an handful of 13 cards. For the second player we can choose 13 cards out of the 52 − 13 = 39 remaining ones. Analogously for the third player. The fourth player receives the remaining 13 cards. The number of different ways in which all 4 players receive cards all different in values is then 

**==> picture [154 x 25] intentionally omitted <==**

The multinomial coefficient counts the number of ways of making 4 groups of 13 elements each out of a set of 52 cards. 

3. Since the cards are all different in values, we can think that they are in increasing order. For the first card, we can choose one of the four aces. For the second one, one of the 4 twos, and so on. The number of different ways a player can receive 

© Springer International Publishing Switzerland 2016 117 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_9 

9 Combinatorics 

118 

an handful of 13 cards all different in values is then in 

**==> picture [74 x 26] intentionally omitted <==**

different ways. If we consider all 4 players, we have that for the second player the choices for each card will reduce to 

**==> picture [75 x 26] intentionally omitted <==**

different ways. Then the 4 players receive cards all different in values in 

**==> picture [108 x 12] intentionally omitted <==**

different ways. 

4. A player can receive flush number cards of the same sign in 4 different ways, since there exist flush number cards of 4 different signs. If we consider 4 players, the number of ways of assigning them flush number cards of the same sign is given by the number of permutations of the 4 signs, i.e. 

**==> picture [66 x 8] intentionally omitted <==**

The number of ways in which a player can obtain at least 2 cards with equal value is equal to 

**==> picture [51 x 25] intentionally omitted <==**

that is the number of all possible choices minus the number of ways of obtaining an handful of all different cards. 

**==> picture [7 x 6] intentionally omitted <==**

**Exercise 9.2** At the ticket counter of a theatre there are available tickets with numbers from 1 to 100. The tickets are randomly distributed among the buyers. Four friends _A, B, C, D_ buy separately a ticket each. 

1. Which is the probability that they have received the tickets with numbers 31 _,_ 32 _,_ 33 and 34? 

2. Which is the probability that they have received the tickets 31 _,_ 32 _,_ 33 and 34 in this order? 

3. Which is the probability that they have received tickets with 4 consecutive numbers? 

4. Which is the probability that _A_ , _B_ , _C_ receive tickets with a number greater than 50? 

9 Combinatorics 

119 

- **Solution 9.2** 1. To compute this probability we use the formula 

**==> picture [73 x 24] intentionally omitted <==**

The possible cases are all the ways of choosing 4 numbers out of 100, i.e. 

**==> picture [37 x 25] intentionally omitted <==**

There exists only 1 favorable case, i.e. to choose the numbers 31 _,_ 32 _,_ 33 and 34. Hence the probability that the three friends have received the tickets with numbers 31 _,_ 32 _,_ 33 _,_ 34 is given by 

**==> picture [59 x 38] intentionally omitted <==**

2. Here the number of possible cases is given by 

**==> picture [56 x 22] intentionally omitted <==**

The probability that the 4 friends receive the tickets 31 _,_ 32 _,_ 33 _,_ 34 in this order is then 

**==> picture [83 x 25] intentionally omitted <==**

3. One can obtain tickets with consecutive numbers in 

**==> picture [56 x 8] intentionally omitted <==**

different ways. We need also to consider the case {97 _,_ 98 _,_ 99 _,_ 100}. The probability of receiving 4 consecutive tickets is then 

**==> picture [78 x 38] intentionally omitted <==**

4. The probability that _A_ , _B_ and _C_ receive tickets with numbers greater than 50 is 

**==> picture [71 x 23] intentionally omitted <==**

For the first case the are 50 favorable cases (all tickets with number from 51 up to 100) out of 100. For the second ticket there are 49 possibilities out of the 99 tickets left. And so on. 

9 Combinatorics 

120 

**Exercise 9.3** A credit card PIN consists of 5 numbers. We assume that every sequence of 5 digits is generated with the same probability. Compute: 

1. The probability that the numbers composing the PIN are all different. 

2. The probability that the PIN contains at least 2 numbers which are equal. 

3. The probability that the numbers composing the PIN are all different if the first digit is different from 0. 

4. The probability that the PIN contains exactly 2 numbers which are equal, if the first digit is different from 0. 

- **Solution 9.3** 1. A PIN differs from another one if the digits are in different order. The possible cases are given by 

**==> picture [18 x 10] intentionally omitted <==**

The favorable cases, when all digits are different, are 

**==> picture [51 x 22] intentionally omitted <==**

The probability that the numbers composing the PIN are all different is then 

**==> picture [47 x 24] intentionally omitted <==**

2. The probability that the PIN contains at least 2 numbers which are equal is 

**==> picture [115 x 22] intentionally omitted <==**

where _p_ 1 is the probability that the numbers composing the PIN are different. 

3. In this case the number of possible cases is 

**==> picture [78 x 8] intentionally omitted <==**

For the first digit we have 9 possibilities (all numbers from 1 to 9). We need to choose the remaining digits without repetitions and taking in account the order: we have _D_ 4[9][ways. The number of favorable cases is then] 

**==> picture [98 x 12] intentionally omitted <==**

The probability that the numbers composing the PIN are all different if the first digit is different from 0 is then 

**==> picture [65 x 23] intentionally omitted <==**

9 Combinatorics 

121 

4. The possible cases are still given by 

**==> picture [30 x 10] intentionally omitted <==**

In order to compute the number of ways in which the PIN contains exactly 2 numbers which are equal, if the first digit is different from 0, we can proceed as follows: 

- (a) For the digit that is repeated: without loss of generality we can think that it is equal to the first digit in the string. There are 9 ways of choosing it (remember: the 0 is now excluded). 

- (b) We choose the place of the repeated digit in the string: there are 

**==> picture [23 x 25] intentionally omitted <==**

positions where it can be placed. 

- (c) The other digits must be different from the first one. They can be placed in 

**==> picture [12 x 13] intentionally omitted <==**

different ways in the string. In total we have 

**==> picture [53 x 25] intentionally omitted <==**

possibilities. The procedure illustrated in _(a)_ , _(b)_ , and _(c)_ will be called in the sequel the _string rule_ . 

- (d) If the repeated digit is different from the first one, we have 

   - 9 ways of choosing the first digit; 

   - 9 ways of choosing the repeated digit; 

   - 4 

   - • ways of choosing the place in the string; 2 

   - � � 

   - _D_ 2[8][ways of placing the remaining digits.] 

   - Totally we have 

**==> picture [71 x 25] intentionally omitted <==**

The total number of favorable cases is then 

**==> picture [316 x 25] intentionally omitted <==**

9 Combinatorics 

122 

where we have used the formula 

**==> picture [136 x 25] intentionally omitted <==**

**==> picture [7 x 6] intentionally omitted <==**

**Exercise 9.4** Four fair dice are thrown at the same time. Their faces are numbered from 1 to 6. Compute: 

- (a) The probability of obtaining four different faces. 

- (b) The probability of obtaining at least 2 equal faces. 

- (c) The probability of obtaining exactly 2 equal faces. 

- (d) The probability that the sum of the faces is equal to 5. 

- (e) We throw only 2 dice. Compute the probability that the sum of the faces is an odd number. 

**Solution 9.4** (a) To compute the probability we use the formula 

**==> picture [202 x 24] intentionally omitted <==**

The possible cases are given by 

**==> picture [137 x 12] intentionally omitted <==**

This is given by the number of all possible dispositions of 4 elements out of 6. The favorable cases are given by the simple dispositions of 4 elements out of 6, since the faces are required to be different from each other: 

**==> picture [145 x 13] intentionally omitted <==**

The probability of obtaining four different faces is then 

**==> picture [225 x 24] intentionally omitted <==**

- (b) The probability of obtaining at least 2 equal faces can be computed by using the probability obtained above, since: 

   - **P** _(_ the thrown dice have at least 2 same faces _)_ 

      - = 1 − **P** _(_ all the thrown dice have different faces _)_ 

**==> picture [71 x 24] intentionally omitted <==**

9 Combinatorics 

123 

- c) Also in this case we use the string rule as in Exercise 9 _._ 3. The number of the ways of obtaining exactly 2 equal faces is then: 

**==> picture [58 x 25] intentionally omitted <==**

where 

**==> picture [222 x 53] intentionally omitted <==**

Recall that the remaining faces must be different among each other and with respect to the one which is repeated. 

- (d) In order to have the sum of the faces equal to 5, the only possibility is that 3 faces present the number 1 and one the number 2, since we are dealing with 4 dice. We compute first the favorable cases. After having chosen the places for the number 1, it remains only one possibility for the number 2, i.e. we have 

**==> picture [52 x 25] intentionally omitted <==**

favorablecases.Thepossiblecasesaregivenby6[4] waysofhavingaconfiguration of 4 dice. Hence the probability that the sum of the faces is equal to 5 is given by 

**==> picture [33 x 22] intentionally omitted <==**

- (e) The sum of the faces is odd if one of the faces presents an odd number and the other one an even number. Hence 

**==> picture [152 x 25] intentionally omitted <==**

2 where counts the number of ways for a die to come out with an even face. 1 � � Hence 

**==> picture [263 x 24] intentionally omitted <==**

More simply, one can consider that the sum of the faces can be either odd or even. Hence: 

9 Combinatorics 

124 

_♯_ possible cases = 2 

_♯_ favorable cases = 1 _,_ 

and consequently 

**P** _(_ the sum of the faces is given by an odd number _)_ =[1] 

2 _[.]_ 

⊓⊔ 

**Exercise 9.5** Two factories _A_ and _B_ produce garments for the same trademark _Y_ . For the factory _A_ , 5% of the garments present some production defect; for the factory B, 7% of the garments present some production defect. Furthermore 75% of the garments sold by Y derive from the the factory _A_ , while the remaining 25% comes from the factory _B_ . We suppose that a garment is chosen randomly with equal probability among all the garments on sale. Compute: 

1. The probability of purchasing a garment of the trademark _Y_ which presents some production defect. 

2. The probability that the garment comes from the factory _A_ , subordinated to the fact that it presents some production defect. 

## **Solution 9.5** We denote by: 

- with _A_ the event 

_A_ = {the garment comes from the factory A}; 

- with _B_ the event 

_B_ = {the garment comes from the factory B}; 

- with _D_ the event 

_D_ = {the garment presents some production defect} _._ 

1. The probability of purchasing a garment of the trademark Y which presents some production defect can be computed with the formula of the total probabilities, since we do not know whether it comes from factory _A_ or _B_ . Hence 

**==> picture [162 x 10] intentionally omitted <==**

**==> picture [130 x 22] intentionally omitted <==**

125 

9 Combinatorics 

2. The probability that the garment comes from the factory _A_ , if it presents some production defect, is given by: 

**==> picture [132 x 24] intentionally omitted <==**

This subordinated probability has been computed with Bayes’ Formula. 

⊓⊔ 

**Exercise 9.6** We consider 3 different elementary schools _E, M, S_ . The percentage of pupils wearing glasses is 10% in the school _E_ , 25% in the school _M_ and 40% in the school _S_ . Compute: 

1. The probability that by choosing randomly 3 pupils, one out of each school, at least one of them wears glasses. 

2. The probability that a pupil wears glasses, if we randomly choose her or him out of the three schools (each school can be picked up with the same probability). 

3. The probability that the pupil belongs to school E, if she wears glasses. 

**Solution 9.6** 1. The quickest method to compute the probability that by choosing by chance 3 pupils, one out of each school, at least one of them wears glasses, is to evaluate the probability that none of them wears glasses. If _B_ is the event that at least one of the 3 pupils wears glasses, then 

**==> picture [84 x 19] intentionally omitted <==**

˜ 75 60 In this case **P** _B_ =[90][81] � � 100 100 100[=] 200[, from which] **P** _(B)_ = 1 −[81][119] 200[=] 200 _[.]_ 

2. Let _O_ be the event 

_O_ = {the pupil wears glasses} _._ 

Theprobabilityof _O_ canbecomputedbyusingtheformulaofthetotalprobability, since we do not know which school the pupil belongs to. We set 

- _E_ = {the pupil belongs to school E}; 

- _M_ = {the pupil belongs to school M}; 

- _S_ = {the pupil belongs to school S}. 

We then have: 

**P** _(O)_ = **P** _(O_ | _E)_ **P** _(E)_ + **P** _(O_ | _M)_ **P** _(M)_ + **P** _(O_ | _S)_ **P** _(S)_ 

**==> picture [114 x 22] intentionally omitted <==**

126 

9 Combinatorics 

Note that we have assumed that each school can be picked up with the same probability. 

3. The probability that the pupil belongs to school _E_ , if she wears glasses, can be computed by using Bayes’ formula: 

**==> picture [136 x 24] intentionally omitted <==**

⊓⊔ 

## **Chapter 10 Discrete Distributions** 

**Exercise 10.1** Two friends _A_ and _B_ are playing with a deck of cards consisting of 52 cards, 13 for each sign. They choose out 2 cards each. Player _A_ starts. In order to win, the player has to be the first to extract the ace of spade or 2 cards of diamonds. After having chosen the 2 cards, they put the 2 cards back in the deck and mix it. Compute the probability that: 

- (a) Player _A_ wins after 3 trials (i.e. after each player has done 2 extractions). 

- (b) Player _A_ wins, player _B_ wins, nobody wins. 

- (c) Let _T_ be the random number representing the number of the trial, when one of the player first wins. Compute the expectation of _T_ . 

- (d) Which is the probability distribution of _T_ ? 

- **Solution 10.1** (a) The trials of the 2 players can be represented as a sequence of stochastically independent and equally distributed random trials. The probability that player _A_ wins after 3 trials (i.e. after each player has done 2 extractions) is then equal to the probability of first success after 

**==> picture [58 x 8] intentionally omitted <==**

trials. The player _A_ wins if she extracts the ace of spade or 2 cards of diamonds. The probability of this event is given by 

**==> picture [202 x 52] intentionally omitted <==**

where we have used the fact that the events are incompatible and that: 

© Springer International Publishing Switzerland 2016 

127 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_10 

10 Discrete Distributions 

128 

**==> picture [292 x 106] intentionally omitted <==**

Let _T_ be the random number representing the first time of success. The probability that _A_ wins at the third trial is 

**==> picture [100 x 12] intentionally omitted <==**

where _p_ is given by (10.1). 

(b) If _A_ wins, the game stops with an odd trial. The probability that _A_ wins is then 

**==> picture [196 x 63] intentionally omitted <==**

If _B_ wins, the game stops with an even trial. The probability that _B_ wins is then 

**==> picture [170 x 147] intentionally omitted <==**

The probability that nobody wins is given by 

10 Discrete Distributions 

129 

**P** _(_ nobody wins _)_ = 1 − **P** _(A_ wins _)_ − **P** _(B_ wins _)_ 

**==> picture [178 x 74] intentionally omitted <==**

- (c)–(d) The random number _T_ that represents the time when the game is decided, has a geometric distribution of parameter _p_ since it denotes the first time of success in a sequence of stochastically independent and identically distributed trials. Hence the expectation of _T_ is given by: 

**==> picture [212 x 52] intentionally omitted <==**

**Exercise 10.2** Let _X, Y_ be two stochastically independent random numbers with Poisson distribution with parameters _μ_ and _σ_ , respectively. 

1. Let _Z_ = _X_ + _Y_ . Compute the expectation and the variance of _Z_ . 

2. What is the set _I (Z )_ of possible values for _Z_ ? 

3. Compute **P** _(Z_ = _i)_ , for _i_ ∈ _I (Z )_ . 

4. Compute **cov** _(Z , X,_ ). 

5. Let _u >_ 0; compute the generating function _φZ (u)_ = **P** _(u[Z] )_ of _Z_ . 

- **Solution 10.2** 1. By the linearity of the expectation we obtain 

**==> picture [200 x 10] intentionally omitted <==**

To compute the variance, we use the formula of the variance of the sum 

**==> picture [194 x 11] intentionally omitted <==**

Since _X, Y_ are stochastically independent, we have 

**==> picture [65 x 9] intentionally omitted <==**

Hence 

**==> picture [176 x 12] intentionally omitted <==**

10 Discrete Distributions 

130 

2. The set _I (Z )_ of possible values for _Z_ is given by 

**==> picture [160 x 10] intentionally omitted <==**

3. We now compute the probability distribution of _Z_ . The event { _Z_ = _i_ } can be written as 

**==> picture [298 x 44] intentionally omitted <==**

since the events { _X_ = _k, Y_ = _i_ − _k_ } are disjoint for _k_ = 0 _, . . . , i_ . By the linearity of the expectation we obtain 

**==> picture [164 x 30] intentionally omitted <==**

Furthermore _X, Y_ are stochastically independent, hence 

**==> picture [205 x 9] intentionally omitted <==**

so that 

**==> picture [183 x 129] intentionally omitted <==**

where we have used Newton’s binomial formula. Therefore _Z_ has Poisson distribution with parameter _μ_ + _λ_ . 

4. In order to compute the covariance between _Z_ and _X_ , we proceed as follows: 

**==> picture [216 x 69] intentionally omitted <==**

10 Discrete Distributions 

131 

5. For _μ >_ 0, the generating function of _Z_ is given by 

**==> picture [127 x 11] intentionally omitted <==**

Since _X, Y_ are stochastically independent, we have 

**==> picture [178 x 12] intentionally omitted <==**

We now compute **P** _(u[X] )_ by using the formula for the expectation of a function of _X_ : 

**==> picture [103 x 80] intentionally omitted <==**

where in the last step we have used the series: 

**==> picture [58 x 30] intentionally omitted <==**

It follows that 

**==> picture [97 x 40] intentionally omitted <==**

Since the generating function uniquely identifies the distribution, this proves that _Z_ has Poisson distribution with the parameter _μ_ + _σ_ . ⊓⊔ 

**Exercise 10.3** In a small village with 200 inhabitants, 5 inhabitants are affected by a particular genetic disease. A sample of 3 individuals is chosen randomly among the population (all subsets have the same probability of being chosen). Let _X_ be the number of individuals in the sample who are affected by the disease. 

1. Determine the set _I (X )_ of possible values for _X_ . 

2. Determine the probability distribution of _X_ . 

3. Compute the expectation and the variance of _X_ . 

10 Discrete Distributions 

132 

**Solution 10.3** 1. The possible values of _X_ are 0 _,_ 1 _,_ 2 and 3, i.e. the minimum number of people affected by the disease in the sample is 0 and the maximum number is 3. 

2. Consider the event { _X_ = _i_ } _, i_ ∈ _I (X )_ . To determine the probability distribution of _X_ , we need to compute 

**==> picture [96 x 10] intentionally omitted <==**

To this purpose we use the formula 

**==> picture [73 x 24] intentionally omitted <==**

The number of possible cases is given by the number of ways of choosing 3 people out of 200 inhabitants, i.e. 

**==> picture [37 x 25] intentionally omitted <==**

The number of favorable cases is given by the number of ways of choosing _i_ people out of the group of inhabitants affected by the disease and _(_ 3 − _i)_ people out of the group of ‘healthy’ people, i.e. 

**==> picture [69 x 25] intentionally omitted <==**

We obtain 

**==> picture [125 x 52] intentionally omitted <==**

The distribution of _X_ is then hypergeometric. 

3. We can compute directly the expectation of _X_ , since _I (X )_ consists only of 4 values: 

**==> picture [204 x 102] intentionally omitted <==**

10 Discrete Distributions 

133 

For the variance the computations is analogous. It is sufficient to apply the formula 

**==> picture [109 x 12] intentionally omitted <==**

**==> picture [317 x 30] intentionally omitted <==**

**Exercise 10.4** At a horse race there are 10 participants. Gamblers can win if they correctly predict the first 3 horses in order of arrival. We suppose that all the orders have the same probability of occurrence and that the gamblers choose independently of each other and with the same probability the 3 horses on which to bet. 

1. Compute the probability that one of the gamblers wins. 

2. If the gamblers are 100 in total, let _X_ be the random numbers counting the number of gamblers who win. Determine _I (X )_ and **P** _(X_ = _i)_ for _i_ = 1 _,_ 2 _,_ 3. 

3. Compute expectation and variance of _X_ . 

4. Suppose that the gamblers are numbered from 1 to 100. Compute the probability that there is at least one winner and that the winner with the minimal number has a number greater or equal to 50. 

**Solution 10.4** 1. The probability that a gambler wins can be computed with the formula 

**==> picture [75 x 24] intentionally omitted <==**

In this case, the possible cases are given by the simple dispositions of 3 elements out of 10. They represent the number of ways of assuming the first 3 positions for the 10 horses. Only one is the winning triplet, hence the probability of winning for a gambler is given by 

**==> picture [116 x 25] intentionally omitted <==**

2. If _X_ is the random numbers counting the number of gamblers who win, we can write 

**==> picture [118 x 9] intentionally omitted <==**

where the event _Ei_ is verified if the _i_ -th gambler wins. The events _Ei_ , _i_ = 1 _, . . . ,_ 100, are stochastically independent and identically distributed since the gamblers choose independently of each other and with the same probability the 3 horses on which to bet. Hence _X_ has binomial distribution Bn _(n, p)_ of parameters 1 _n_ = 100 and _p_ = 720[. The set of possible values is then] 

10 Discrete Distributions 

134 

**==> picture [100 x 10] intentionally omitted <==**

and 

**==> picture [203 x 27] intentionally omitted <==**

In particular, we obtain: 

i = 1 

**==> picture [153 x 27] intentionally omitted <==**

i = 2 

**==> picture [179 x 27] intentionally omitted <==**

i = 3 

**==> picture [179 x 27] intentionally omitted <==**

3. The expectation of _X_ is given by linearity by 

**==> picture [160 x 45] intentionally omitted <==**

Analogously by the formula of the variance of the sum of _n_ random numbers, we have: 

**==> picture [168 x 91] intentionally omitted <==**

Here we have used that the events _Ei_ are stochastically independent. 

4. In order to have a winner with minimal number greater than or equal to 50, we need that the first 49 gamblers do not win and that at least one of the gamblers with number from 50 to 100 wins. Let _E_ be the event that all the all the gamblers with number from 1 to 49 lose and _F_ the event that at least one of the gamblers 

135 

10 Discrete Distributions 

with number from 50 to 100 wins. The probability that there is at least one winner and that the winner with the minimal number has a number greater than or equal to 50 is then 

**==> picture [216 x 31] intentionally omitted <==**

where **P** _(F)_ = 1 − **P** _(F_[�] _)_ and _F_[�] is the event that no gambler with number from 50 to 100 wins. ⊓⊔ 

**Exercise 10.5** In an opinion poll 100 people are asked to answer a questionnaire with 5 questions. Each question can be answered only yes or no. For each person the probability of all possible answers is the same and their choices are stochastically independent. Let _N_ be the number of interviewed people that answer yes to the first questions or answer yes at least to 4 questions. 

1. Which is the probability distribution of _N_ ? 

2. Compute the expectation, the variance and the generating function of _N_ . 

**Solution 10.5** 1. Let _Ei_ be the event that the _i_ -th interviewed person has answered yes to the first questions or yes at least to 4 questions. We can rewrite _N_ as 

**==> picture [120 x 10] intentionally omitted <==**

The events are stochastically independent and identically distributed since every person answers independently of the other ones. Furthermore we have assumed that the probability of all possible answers is the same. It is sufficient to compute the probability of each _Ei_ . We put: 

- _Fi_ = {the _i_ -th interviewed person answers yes to the first question}; 

- _Gi_ = {the _i_ -th interviewed person answers yes at least to 4 questions}. 

We obtain that _Ei_ = _Fi_ ∨ _Gi_ e 

**==> picture [164 x 9] intentionally omitted <==**

The probability of _Fi_ , _Gi_ e _Fi_ ∧ _Gi_ are given by: 

(a) 

**==> picture [95 x 22] intentionally omitted <==**

For all question we have 2 possible cases (yes and no), while for the first question we have only one possible choice (yes). 

(b) 

**==> picture [158 x 27] intentionally omitted <==**

136 

10 Discrete Distributions 

A person answers yes at least to 4 questions if she answers yes to exactly 4 questions or to exactly 5 questions. 

(c) 

**==> picture [179 x 27] intentionally omitted <==**

In the case the events happen at the same time, we need to choose only the other 2, respectively 3 questions to which the candidate answer yes. Finally 

**==> picture [256 x 25] intentionally omitted <==**

We obtain that _I (N )_ = {0 _, . . . ,_ 100} and 

**==> picture [194 x 27] intentionally omitted <==**

i.e. _N_ has binomial distribution Bn _(_ 100 _,_ 16[5] _[)]_[.] 

2. The expectation of _N_ is given by 

**==> picture [168 x 30] intentionally omitted <==**

The variance of _N_ is given by 

**==> picture [168 x 75] intentionally omitted <==**

The generating function of _N_ is given by 

**==> picture [189 x 77] intentionally omitted <==**

where we have used Newton’s binomial formula. 

**==> picture [7 x 6] intentionally omitted <==**

10 Discrete Distributions 

137 

**Exercise 10.6** A box contains 8 balls: 4 white and 4 black. We draw 4 balls. Let _Ei_ be the event that the _i_ -th ball extracted is white. Let _X_ = _E_ 1 + _E_ 2 _, Y_ = _E_ 3 + _E_ 4. 

- (a) Compute the joint distribution of _X_ and _Y_ . 

- (b) Compute **P** _(X ),_ **P** _(Y ),_ _**σ**_[2] _(X ),_ _**σ**_[2] _(Y )_ . 

- (c) Compute **cov** _(X, Y )_ , the correlation coefficient _**ρ** (X, Y )_ . Are _X_ and _Y_ stochastically independent? 

**Solution 10.6** (a) Consider the random vector _(X, Y )_ . The set of possible values for _(X, Y )_ is given by 

**==> picture [177 x 10] intentionally omitted <==**

To compute the joint distribution of _(X, Y )_ , we need to calculate 

**==> picture [191 x 10] intentionally omitted <==**

for all _(i, j)_ ∈ _I (X, Y )_ . The probability of extracting a white ball in the first 2 extractions is given by 

**==> picture [120 x 52] intentionally omitted <==**

8 Here the possible cases are since we consider only the first 2 extractions. 2 � � Moreover 

**==> picture [187 x 107] intentionally omitted <==**

After the first 2 extractions, only 6 balls are left in the box. We have to draw 2 more balls, _j_ among the remaining white ones _(_ 4 − _i)_ and _(_ 2 − _j)_ among the remaining black ones 4 − _(_ 2 − _i)_ = 2 + _i_ . The joint distribution of _X_ and _Y_ is then 

10 Discrete Distributions 

138 

**==> picture [238 x 52] intentionally omitted <==**

- (b) To compute **P** _(X )_ and **P** _(Y )_ we use the fact that the events _Ei_ have equal probability (but they are not stochastically independent!), hence 

**==> picture [149 x 22] intentionally omitted <==**

and 

**==> picture [79 x 9] intentionally omitted <==**

The events _E_ 1 and _E_ 2 (and consequently also _E_ 3 e _E_ 4) are negatively correlated with covariance: 

**==> picture [189 x 51] intentionally omitted <==**

The variance of _X_ is then 

**==> picture [246 x 36] intentionally omitted <==**

Also in this case _**σ**_[2] _(Y )_ = _**σ**_[2] _(X )_ =[13] 

**==> picture [15 x 9] intentionally omitted <==**

(c) We have: 

**==> picture [290 x 52] intentionally omitted <==**

Here we have used that fact that the covariance is a bilinear function. Finally, the coefficient of correlation between _X_ and _Y_ is equal to: 

**==> picture [256 x 50] intentionally omitted <==**

10 Discrete Distributions 

139 

**Exercise 10.7** Let _E_ 1 _, E_ 2 _, F_ 1 _, F_ 2 bestochasticallyindependenteventswith **P** _(E_ 1 _)_ = **P** _(E_ 2 _)_ =[1][1] _[X]_[=] _[E]_[1][ +] _[ E]_[2] _[,][ Y]_[=] _[F]_[1][ +] _[ F]_[2][.] 4[,] **[ P]** _[(][F]_[1] _[)]_[ =] **[ P]** _[(][F]_[2] _[)]_[ =] 3[. Let] 

(a) Compute the set of possible values and the probability distributions of _X_ and _Y_ . (b) Compute **P** _(X_ + _Y )_ , _**σ**_[2] _(X_ + _Y )_ . 

(c) Compute **P** _(X_ = _Y )_ , **P** _(X_ = − _Y )_ . 

**Solution 10.7** (a) Since _E_ 1 _, E_ 2 are events, i.e. random numbers that can assume only the values 0 and 1, we have that the set of possible values of _X_ is given by 

**==> picture [71 x 9] intentionally omitted <==**

Analogously for _Y_ 

**==> picture [70 x 10] intentionally omitted <==**

To compute the probability distribution of _X_ means that we have to calculate with which probability _X_ assumes each of the possible values. For example, we have that 

**==> picture [216 x 34] intentionally omitted <==**

Since _X_ is equal to the sum of 2 stochastically independent events with the same probability, we can immediately say that the distribution of _X_ is binomial Bn _(n, p)_ with parameters _n_ = 2 and _p_ =[1][Analogously] _[Y]_[has][binomial] 4[.] distribution Bn _(_ 2 _,_[1] 3 _[)]_[ and we have that] 

**==> picture [201 x 57] intentionally omitted <==**

(b) To compute the expectation, we can use the linearity 

**==> picture [190 x 49] intentionally omitted <==**

For the variance, we use the formula of the variance of a sum: 

**==> picture [187 x 12] intentionally omitted <==**

10 Discrete Distributions 

140 

Since _X_ and _Y_ have binomial distribution, we have 

**==> picture [101 x 55] intentionally omitted <==**

To compute the covariance between _X_ and _Y_ we use the fact that the events _E_ 1 _, E_ 2 _, F_ 1 _, F_ 2 are stochastically independent in the following way: 

**==> picture [150 x 9] intentionally omitted <==**

**==> picture [242 x 23] intentionally omitted <==**

Hence 

**==> picture [117 x 22] intentionally omitted <==**

(c) To compute **P** _(X_ = _Y )_ we note that the event 

**==> picture [36 x 9] intentionally omitted <==**

is given by 

**==> picture [271 x 9] intentionally omitted <==**

Hence 

**==> picture [235 x 172] intentionally omitted <==**

10 Discrete Distributions 

141 

On the other side the event 

**==> picture [44 x 10] intentionally omitted <==**

is verified only if 

**==> picture [126 x 10] intentionally omitted <==**

Hence 

**==> picture [284 x 22] intentionally omitted <==**

## **Chapter 11 One-Dimensional Absolutely Continuous Distributions** 

**Exercise 11.1** The random numbers _X, Y_ and _Z_ are stochastically independent with exponential distribution of parameter _λ_ = 2. 

- (a) Compute the density of the probability of _X_ + _Y_ and of _X_ + _Y_ + _Z_ . 

- (b) Let _E, F, G_ be the events _E_ = _(X_ ≤ 2 _), F_ = _(X_ + _Y >_ 2 _), G_ = _(X_ + _Y_ + _Z_ ≤ 3 _)_ . Compute **P** _(E),_ **P** _(F),_ **P** _(G)_ e **P** _(E F)_ . 

- (c) Determine if _E, F_ and _G_ are stochastically independent. 

- **Solution 11.1** (a) The exponential distribution is a particular case of the gamma distribution with parameter 1 _, λ_ . If _X, Y_ and _Z_ are stochastically independent random numbers with exponential distribution of parameter _λ_ = 2, i.e. Gamma distribution _Γ (_ 1 _,_ 2 _)_ , we can use the following property of the the sum of stochastically independent random numbers with Gamma distribution 

**==> picture [146 x 10] intentionally omitted <==**

Hence _W_ 1 = _X_ + _Y_ has distribution _Γ (_ 2 _,_ 2 _)_ . We can iterate this procedure and obtain that 

**==> picture [117 x 9] intentionally omitted <==**

has distribution _Γ (_ 3 _,_ 2 _)_ . 

- (b) We have: 

**==> picture [137 x 40] intentionally omitted <==**

**==> picture [171 x 53] intentionally omitted <==**

© Springer International Publishing Switzerland 2016 

**==> picture [14 x 7] intentionally omitted <==**

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_11 

11 One-Dimensional Absolutely Continuous Distributions 

144 

**==> picture [127 x 15] intentionally omitted <==**

**==> picture [204 x 96] intentionally omitted <==**

and 

**==> picture [217 x 39] intentionally omitted <==**

Here we have used the fact that _X_ and _Y_ are assumed to be stochastically independent, as well as that the product of 2 events denotes that both conditions must be simultaneously satisfied. 

- (c) To determine if _E, F, G_ are stochastically independent, we need to verify all the following conditions: 

**==> picture [121 x 55] intentionally omitted <==**

If one of them is not verified, then the events are not stochastically independent. We can immediately see that 

**==> picture [86 x 10] intentionally omitted <==**

by using the results above. Hence the three events are not stochastically independent. □ 

**Exercise 11.2** Let _X_ be a random number with standard normal distribution. Let _Y_ = 3 _X_ + 2 and _Z_ = _X_[2] . 

1. Compute the c.d.f. and the density of _Y_ . 

2. Estimate **P** _(Y_ ≥ _y)_ , where _y >_ 0. 

3. Compute the expectation and the variance of _Z_ . 

4. Compute the c.d.f. and the density of _Z_ . 

145 

11 One-Dimensional Absolutely Continuous Distributions 

**==> picture [93 x 8] intentionally omitted <==**

**==> picture [72 x 24] intentionally omitted <==**

We compute the c.d.f. _FY_ of _Y_ = 3 _X_ + 2. Given _y_ ∈ R 

**==> picture [164 x 10] intentionally omitted <==**

**==> picture [234 x 28] intentionally omitted <==**

where we have used the change of variable _t_ = _[z]_[ −][2] . The density _fY_ of _Y_ is 3 obtained by the derivation of _FY_ : 

**==> picture [154 x 24] intentionally omitted <==**

It follows that _Y_ has normal distribution _N (_ 2 _,_ 9 _)_ . 

2. To estimate the probability **P** _(Y_ ≥ _y)_ , _y >_ 0, we use that 

**==> picture [221 x 25] intentionally omitted <==**

if _X_ has standard normal distribution. Since **P** _(Y_ ≥ _y)_ = **P** � _X_ ≥ _[y]_[−] 3[2] � for _y >_ 0, we obtain 

**==> picture [296 x 25] intentionally omitted <==**

3. The expectation of _Z_ is given by: 

**==> picture [228 x 26] intentionally omitted <==**

where we have used the formula **P** _(ψ(x))_ = � _ψ(x) f X (x)_ d _x_ . To compute the variance of _Z_ , we use the formula 

**==> picture [107 x 11] intentionally omitted <==**

It remains to compute 

146 

11 One-Dimensional Absolutely Continuous Distributions 

**==> picture [116 x 12] intentionally omitted <==**

**==> picture [211 x 66] intentionally omitted <==**

4. To compute the c.d.f. _FZ_ of _Z_ , we proceed as above, i.e. 

**==> picture [144 x 12] intentionally omitted <==**

Since _Z_ = _X_[2] is a non negative random number, we can distinguish 2 cases: (a) for _z <_ 0 we have that _FZ (z)_ = 0; (b) if _z_ ≥ 0 

**==> picture [207 x 104] intentionally omitted <==**

Finally we get 

**==> picture [160 x 49] intentionally omitted <==**

To compute the density _f Z_ , we can take the derivative of the c.d.f.. For _z_ ≥ 0 

**==> picture [233 x 102] intentionally omitted <==**

11 One-Dimensional Absolutely Continuous Distributions 

147 

We obtain 

**==> picture [139 x 49] intentionally omitted <==**

Hence _Z_ has Gamma distribution of parameters _Γ (_ 2[1] _[,]_ 2[1] _[)]_[, i.e.] _[ χ]_[2][-distribution of] parameter 1. □ 

**Exercise 11.3** Let _X_ be a random number with exponential distribution with parameter _λ_ = 2. 

1. Compute the moments of order _n_ of _X_ , i.e. **P** _(X[n] ), n_ ∈ N. 

2. Consider the family of random numbers _Zu_ = _e[uX] , u < λ_ . Given a fixed _u < λ_ , compute the expectation _ΨX (u)_ = **P** _(e[uX] )_ of _Zu_ . The function _ΨX (u)_ is called _moment generating function_ of _X_ . 

- **Solution 11.3** 1. The moment of order _n_ ∈ N for _X_ can be computed with the formula 

**==> picture [126 x 23] intentionally omitted <==**

for a given function _Ψ_ : R −→ R such that the integral above exists and is finite. In this case _Ψ (x)_ = _x[n]_ . We then obtain 

**==> picture [173 x 78] intentionally omitted <==**

In particular for _n_ = 1 we have that **P** _(X )_ =[1] 

**==> picture [11 x 9] intentionally omitted <==**

2. We compute the expectations of _Zu_ = _e[uX] , u_ ∈ R. 

**==> picture [118 x 67] intentionally omitted <==**

11 One-Dimensional Absolutely Continuous Distributions 

148 

Note that here _u_ is a given parameter. The integral is well-defined since _u < λ_ . We obtain that 

**==> picture [242 x 22] intentionally omitted <==**

**Exercise 11.4** The random number _X_ has uniform distribution on the interval [−1 _,_ 1]. 

(a) Write the density of _X_ . 

Let _Z_ = log | _X_ |. 

(b) Compute _I (Z )_ e **P** _(Z )_ . 

(c) Compute the c.d.f. and the density of _Z_ . 

(d) Calculate **P** _(Z <_ − 2[1][|] _[X][>]_[ −] 2[1] _[)]_[.] 

**Solution 11.4** (a) The density of _X_ is equal to 

**==> picture [117 x 33] intentionally omitted <==**

(b) The random number _X_ has as set of possible values 

**==> picture [67 x 9] intentionally omitted <==**

hence the set of possible values for _Z_ = log | _X_ | is given by 

**==> picture [73 x 9] intentionally omitted <==**

The random number _Z_ is not defined if _X_ assumes the value 0 ∈ _I (X )_ . To compute the expectation we can proceed as follows: 

**==> picture [228 x 10] intentionally omitted <==**

**==> picture [202 x 22] intentionally omitted <==**

where we have used the fact that 

**==> picture [120 x 22] intentionally omitted <==**

Verify this by direct computation! 

11 One-Dimensional Absolutely Continuous Distributions 

149 

We need only to calculate 

**==> picture [241 x 41] intentionally omitted <==**

**==> picture [243 x 55] intentionally omitted <==**

hence 

**==> picture [102 x 10] intentionally omitted <==**

(c) To compute the c.d.f. of _Z_ , we need to exclude again the value 0. We have 

**==> picture [194 x 25] intentionally omitted <==**

If _z_ ≥ 0, then _FZ (z)_ = 1. Let _z <_ 0. We obtain: 

**==> picture [237 x 10] intentionally omitted <==**

We now compute 

**==> picture [245 x 53] intentionally omitted <==**

and 

**==> picture [256 x 54] intentionally omitted <==**

Hence 

**==> picture [89 x 10] intentionally omitted <==**

150 

11 One-Dimensional Absolutely Continuous Distributions 

The density of _Z_ is given by 

**==> picture [97 x 25] intentionally omitted <==**

**==> picture [334 x 60] intentionally omitted <==**

where 

**==> picture [268 x 53] intentionally omitted <==**

Here we have used that 

**==> picture [184 x 25] intentionally omitted <==**

It follows that 

**==> picture [221 x 28] intentionally omitted <==**

and furthermore 

**==> picture [301 x 103] intentionally omitted <==**

Finally 

## **Chapter 12 Absolutely Continuous and Multivariate Distributions** 

**Exercise 12.1** Let _X_ be the random number with density 

**==> picture [132 x 25] intentionally omitted <==**

- (a) Compute _K_ . 

- (b) Compute the c.d.f., the expectation and the variance of _X_ . 

- (c) Let _Y_ be a random number which is stochastically independent and has exponential distribution with parameter _λ_ = 2. Write the joint density function and the joint c.d.f. of _(X, Y )_ . 

**Solution 12.1** (a) The normalization constant _K_ is such that 

**==> picture [69 x 26] intentionally omitted <==**

Hence 

**==> picture [86 x 27] intentionally omitted <==**

- (b) The c.d.f. of _X_ is given by 

**==> picture [139 x 24] intentionally omitted <==**

151 

© Springer International Publishing Switzerland 2016 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_12 

152 

12 Absolutely Continuous and Multivariate Distributions 

Hence 

**==> picture [202 x 49] intentionally omitted <==**

Furthermore the expectation of _X_ is equal to 

**==> picture [158 x 25] intentionally omitted <==**

The variance is given by 

**==> picture [141 x 69] intentionally omitted <==**

(c) The density of _Y_ is given by 

**==> picture [111 x 37] intentionally omitted <==**

If _X_ and _Y_ are stochastically independent, then the joint density is given by the product of the marginal densities: 

**==> picture [309 x 44] intentionally omitted <==**

Analogously the joint c.d.f. coincides with the product of the marginal distribution functions: 

**==> picture [309 x 71] intentionally omitted <==**

153 

12 Absolutely Continuous and Multivariate Distributions 

**Exercise 12.2** Let _(X, Y )_ be a random vector with uniform distribution on the disk of radius 1 and center at the origin of the axes. 

1. Compute the joint density function _f (x, y)_ of _(X, Y )_ . 

2. What is the marginal density _f X_ of _X_ ? 

3. Let _Z_ = _X_[2] + _Y_[2] , compute P _(_[1][≤][1] _[)]_[.] 4[≤] _[Z]_ 

4. Compute the c.d.f. and the density of _Z_ . 

**Solution 12.2** 1. Since _(X, Y )_ have uniform distribution on the disk 

**==> picture [129 x 13] intentionally omitted <==**

the joint density _f (x, y)_ is constant on _D_ 1 and 0 outside. We obtain that 

**==> picture [173 x 45] intentionally omitted <==**

The density domain is shown in Fig. 12.1. The value of the density _f_ on _D_ 1 can be determined by imposing that 

**==> picture [186 x 24] intentionally omitted <==**

i.e. 

**==> picture [153 x 26] intentionally omitted <==**

2. To compute the marginal density of _X_ , we distinguish 4 cases as follows. 

**Fig. 12.1** Representation of the area _D_ 1 on the plane 

**==> picture [143 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>D1<br>O x<br>**----- End of picture text -----**<br>


154 

12 Absolutely Continuous and Multivariate Distributions 

**Fig. 12.2** Case 0 ≤ _x_ ≤ 1 

**Fig. 12.3** Case −1 ≤ _x_ ≤ 0 

**==> picture [143 x 300] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>O x x<br>y<br>x O x<br>**----- End of picture text -----**<br>


- Case _x >_ 1: _f X (x)_ = 0. 

- Case 1 ≥ _x_ ≥ 0: set the _x_ coordinate; _y_ varies along the line orthogonal to the _x_ -axis and passing through _(x,_ 0 _)_ . The extremes are the points where this line intersects the graph of _D_ 1 as shown in Fig. 12.2. We obtain: 

**==> picture [243 x 28] intentionally omitted <==**

- Case −1 ≤ _x <_ 0: by symmetry, we obtain as shown in Fig. 12.3, that 

**==> picture [89 x 24] intentionally omitted <==**

- Case _x <_ −1: also here we have _f X (x)_ = 0. 

155 

12 Absolutely Continuous and Multivariate Distributions 

Summing up: 

**==> picture [145 x 37] intentionally omitted <==**

3. Let _Z_ = _X_[2] + _Y_[2] ; to compute **P** ( ~~-~~ 41[≤] _[Z]_[≤][1] )[is equivalent to calculate the prob-] ability that the random vector _(X, Y )_ belongs to the region _A_ of the plane between the disk with center _O_ and radius[1] _[O]_[and radius 1, i.e.] 2[and the disk with center] 

Hence 

**==> picture [198 x 77] intentionally omitted <==**

We can compute this integral by passing to the polar coordinates 

**==> picture [126 x 10] intentionally omitted <==**

To perform the change of variables in the integral, we need to take account of the absolute value of the Jacobian determinant (Fig. 12.4). In the case of polar coordinates, this is equal to 

**==> picture [40 x 10] intentionally omitted <==**

**Fig. 12.4** Area of the region _(x, y)_ | ~~}~~ 4[1][≤] _[x]_[2][ +] _[ y]_[2][≤][1] 

**==> picture [102 x 108] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>A<br>bind O x<br>**----- End of picture text -----**<br>


156 

12 Absolutely Continuous and Multivariate Distributions 

It follows that 

**==> picture [294 x 56] intentionally omitted <==**

4. To compute the c.d.f. _FZ (z)_ of _Z_ we use again spherical symmetry. • _z <_ 0: In this case _FZ (z)_ = 0. • 1 ≥ _z_ ≥ 0: 

**==> picture [126 x 52] intentionally omitted <==**

where _Dz_ = { _(x, y)_ : _x_[2] + _y_[2] ≤ _z_ }. It follows that 

**==> picture [240 x 26] intentionally omitted <==**

• _z >_ 1: In this case _FZ (z)_ = _P_ � _X_[2] + _Y_[2] ≤ _z_ � = 1. Summing up: 

**==> picture [120 x 61] intentionally omitted <==**

The density function of _Z_ is given by 

**==> picture [217 x 56] intentionally omitted <==**

The random number _Z_ has therefore a uniform density in [0 _,_ 1]. **Exercise 12.3** Let _(X, Y )_ be a random vector with joint density 

**==> picture [124 x 37] intentionally omitted <==**

157 

12 Absolutely Continuous and Multivariate Distributions 

where _T_ = { _(x, y)_ ∈ R[2] | 0 ≤ _y_ ≤− _x_ + 2 _,_ 0 _< x <_ 2}. 

1. Compute the normalization constant _k_ . 

2. Computetheprobability **P** _(X >_ 1 _, Y <_[1] _[>]_ 2 _[)]_[andtheconditionalprobability] **[P]** _[(][X]_ 

1| _Y <_[1] 2 _[)]_[.] 

3. Let _Z_ = _X_ + _Y_ . Compute the probability that **P** _(_ 0 _< Z <_ 1 _)_ . 

4. Compute the p.d.f. and the density of _Z_ . 

- **Solution 12.3** 1. To compute the normalization constant _k_ we impose that 

**==> picture [112 x 24] intentionally omitted <==**

The integral of _f_ can be computed by using Fubini-Tonelli Theorem: 

**==> picture [195 x 26] intentionally omitted <==**

**==> picture [260 x 74] intentionally omitted <==**

It follows that 

**==> picture [34 x 22] intentionally omitted <==**

2. The probability **P** _(X >_ 1 _, Y <_[1] 2 _[)]_[ is given by the integral of the joint density on] 

the region _D_ given by the intersection 

**==> picture [164 x 22] intentionally omitted <==**

see Figs. 12.5 and 12.6. 

To find the extremes, it is easier this time to fix _y_ and let _x_ vary. The extremes are given by the intersection of the border of _D_ with the line passing in _(_ 0 _, y)_ which is parallel to the _x_ -axis, as we can see in Fig. 12.7. 

158 12 Absolutely Continuous and Multivariate Distributions **Fig. 12.5** Representation of _y_ the area _T_ on the plane T _O x_ ~~:~~ **Fig. 12.6** Representation of the area _D_ on the plane _y_ T D _O x_ E = {(x,y)| x>1, y<1/2} ~~a.~~ **Fig. 12.7** Extremes of variation of x _y_ y _O x_ ~~aia~~ 

159 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [201 x 171] intentionally omitted <==**

The conditional probability **P** _(X >_ 1| _Y <_[1] 2 _[)]_[ can be obtained as follows:] 

**==> picture [166 x 28] intentionally omitted <==**

We simply need to compute **P** _(Y <_ 2[1] _[)]_[.][To][this][purpose][we][do][not][necessarily] need to know the marginal density of _Y_ . This probability is given by the integral of the _joint_ probability _f (x, y)_ on the domain _D_ 1 given by the intersection of _E_ 1 = { _(x, y)_ ∈ R[2] | _y <_ 2[1][}][ and of] _[ T]_[ , i.e.] 

**==> picture [63 x 9] intentionally omitted <==**

see Fig. 12.8. We can obtain the probability that _Y_ is less than 2[1][by computing the joint prob-] ability that there are no restrictions on _X_ and that _Y_ is less than 2[1][. We obtain:] 

**==> picture [271 x 86] intentionally omitted <==**

The conditional probability is then given by 

**==> picture [195 x 29] intentionally omitted <==**

160 

12 Absolutely Continuous and Multivariate Distributions 

**Fig. 12.8** Representation of the area _D_ 1 on the plane 

**==> picture [102 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>T<br>D1<br>O x<br>E 1<br>**----- End of picture text -----**<br>


3. We now consider the random number _Z_ = _X_ + _Y_ . To compute the probability **P** _(_ 0 _< Z <_ 1 _)_ we can use the joint density of _(X, Y )_ . We obtain 

**==> picture [160 x 40] intentionally omitted <==**

Note that in this case _X_ and _Y_ are both positive, hence the condition _X >_ − _Y_ reduces to _X >_ 0. In Fig. 12.9 we represent the region where the integral of the joint density of _X, Y_ must be calculated to obtain **P** _(_ 0 _< Z <_ 1 _)_ . 

**Fig. 12.9** Region where 0 _< Z <_ 1 

**==> picture [164 x 145] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>D<br>O x<br>X+Y=1<br>r<br>**----- End of picture text -----**<br>


161 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [198 x 137] intentionally omitted <==**

4. The m.d.f. of _Z_ is given by 

**==> picture [234 x 10] intentionally omitted <==**

If we consider the line _x_ + _y_ − _z_ = 0, the distribution function of _Z_ is given by the integral of the joint density of _X, Y_ on the region _R_ delimited by this line on _T_ , as shown by Fig. 12.10. We obtain: 

- for _z <_ 0: **P** _(Z < z)_ = 0; 

- for _z >_ 2: **P** _(Z < z)_ = 1; 

- for 0 ≤ _z_ ≤ 2: 

**Fig. 12.10** Region R 

**==> picture [116 x 146] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>D<br>O x<br>X+Y=Z<br>fs<br>**----- End of picture text -----**<br>


162 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [171 x 161] intentionally omitted <==**

Summing up: 

**==> picture [126 x 68] intentionally omitted <==**

The density can be obtained by deriving the distribution function 

**==> picture [220 x 127] intentionally omitted <==**

or by means of the formula 

**Exercise 12.4** Let _X, Y_ be two random numbers with joint distribution function 

**==> picture [201 x 25] intentionally omitted <==**

(a) Compute _K_ . 

(b) Compute the m.d.f. and the expectation of _X_ . 

163 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [67 x 88] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>1 2<br>−1<br>**----- End of picture text -----**<br>


**Fig. 12.11** Region _R_ of definition of the density 

- (c) Compute **cov** _(X, Y )_ . 

- (d) Compute **P** _(_ 0 _< X_ − _Y <_ 1 _)_ . 

- **Solution 12.4** (a) As in previous exercises, first we draw the picture of the region _R_ of definition of the joint density, as shown by Fig. 12.11. 

   - Since the integral of a density must be equal 1, the constant of normalization is given by 

**==> picture [80 x 25] intentionally omitted <==**

where 

**==> picture [170 x 113] intentionally omitted <==**

164 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [503 x 218] intentionally omitted <==**

**----- Start of picture text -----**<br>
x<br>**----- End of picture text -----**<br>


**Fig. 12.12** Extremes of variation y 

We conclude that _K_ =[1] 3[.] 

(b) To compute the marginal density of _X_ we apply the formula 

**==> picture [94 x 24] intentionally omitted <==**

To find the extremes of integration, we apply the general method as shown in Fig. 12.1. 

We have to pay attention, since the expressions for the extremes of integration vary if 0 _< x <_ 1 _,_ 1 _< x <_ 2 _,_ 2 _< x <_ 3 (see Fig. 12.12). We have that if 0 _< x <_ 1, then _y_ varies between the lines 

**==> picture [73 x 10] intentionally omitted <==**

If 1 _< x <_ 2, then _y_ varies between the lines 

**==> picture [91 x 10] intentionally omitted <==**

If 2 _< x <_ 3, then _y_ varies between 

**==> picture [98 x 10] intentionally omitted <==**

165 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [72 x 7] intentionally omitted <==**

**==> picture [72 x 8] intentionally omitted <==**

**==> picture [111 x 67] intentionally omitted <==**

**==> picture [72 x 8] intentionally omitted <==**

**==> picture [141 x 26] intentionally omitted <==**

Summing up: 

**==> picture [151 x 109] intentionally omitted <==**

We now verify that _f X (x)_ is a probability density. We need to have that 

**==> picture [70 x 24] intentionally omitted <==**

Indeed 

**==> picture [196 x 68] intentionally omitted <==**

The expectation of _X_ is given by: 

166 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [229 x 108] intentionally omitted <==**

(c) The covariance **cov** _(X, Y )_ is given by: 

## **cov** _(X, Y )_ = **P** _(XY )_ − **P** _(X )_ **P** _(Y ),_ 

where 

**==> picture [249 x 84] intentionally omitted <==**

To compute the expectation of Y, we do not need to compute the marginal distribution of _Y_ . In fact it holds that 

**==> picture [131 x 78] intentionally omitted <==**

Hence 

**==> picture [141 x 112] intentionally omitted <==**

167 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [69 x 70] intentionally omitted <==**

**----- Start of picture text -----**<br>
R<br>R1<br>**----- End of picture text -----**<br>


**Fig. 12.13** The region _R_ 1 

We obtain 

**==> picture [143 x 22] intentionally omitted <==**

i.e. _X_ and _Y_ are positively correlated. 

(d) To compute **P** _(_ 0 _< X_ − _Y <_ 1 _)_ , we note that 

**==> picture [194 x 10] intentionally omitted <==**

since the region 

**==> picture [121 x 10] intentionally omitted <==**

contains entirely the domain of definition of the density, see Fig. 12.13. □ 

**Exercise 12.5** Let _X, Y_ be two stochastically independent random numbers with the following marginal density: 

**==> picture [144 x 21] intentionally omitted <==**

- (a) Compute _K_ . 

- (b) Compute the joint c.d.f., the expectation, the variance and the covariance of _X_ and _Y_ . 

168 

12 Absolutely Continuous and Multivariate Distributions 

- (c) Let _Z_ = _X_[2] . Compute the c.d.f., the expectation and the variance of _Z_ . 

(d) Compute the correlation coefficients _**ρ** (X, Z )_ , _**ρ** (X_ + _Y, Z )_ . 

**Solution 12.5** (a) Since K is the normalization constant, we obtain 

**==> picture [166 x 34] intentionally omitted <==**

- (b) Since the random numbers _X_ and _Y_ are stochastically independent, their joint c.d.f. is given by the product of the marginal c.d.f.’s: 

**==> picture [183 x 10] intentionally omitted <==**

It is sufficient to compute 

**==> picture [253 x 117] intentionally omitted <==**

We obtain 

Hence 

**==> picture [297 x 109] intentionally omitted <==**

Since _X_ and _Y_ are stochastically independent, we have immediately 

**==> picture [65 x 9] intentionally omitted <==**

169 

12 Absolutely Continuous and Multivariate Distributions 

- Finally, we compute the expectation and the variance as follows: 1. Expectation 

**==> picture [215 x 55] intentionally omitted <==**

2. For the variance, we need first to calculate 

**==> picture [156 x 56] intentionally omitted <==**

Hence 

**==> picture [178 x 27] intentionally omitted <==**

- (c) We now compute the c.d.f. of _Z_ = _X_[2] : 

**==> picture [137 x 11] intentionally omitted <==**

For _z <_ 1, we have immediately _FZ (z)_ = 0. For 1 ≤ _z <_ 4, i.e. for 1 ≤ ~~[√]~~ _z <_ 2, we have 

**==> picture [253 x 45] intentionally omitted <==**

For _z_ ≥ 4, _FZ (z)_ = 1. Summing up: 

**==> picture [183 x 55] intentionally omitted <==**

The expectation of _Z_ coincides with the expectation of _X_[2] , i.e. 

**==> picture [91 x 22] intentionally omitted <==**

12 Absolutely Continuous and Multivariate Distributions 

170 

To compute the variance, we note that 

**==> picture [166 x 57] intentionally omitted <==**

Hence the variance is given by 

**==> picture [186 x 27] intentionally omitted <==**

(d) We now compute the correlation coefficient _**ρ** (X, Z )_ : 

**==> picture [99 x 24] intentionally omitted <==**

Sincewehavealreadydetermined _**σ**_[2] _(X ),_ _**σ**_[2] _(Z )_ ,wehaveimmediatelythemean square deviations _**σ** (X ),_ _**σ** (Z )_ . It remains to compute 

**==> picture [250 x 87] intentionally omitted <==**

Finally to obtain the correlation coefficient _**ρ** (X_ + _Y, Z )_ we simply note that 

**==> picture [195 x 10] intentionally omitted <==**

**==> picture [316 x 10] intentionally omitted <==**

**Exercise 12.6** The random numbers _X_ and _Y_ are stochastically independent. The probability density _f X (x)_ of _X_ is given by: 

**==> picture [99 x 25] intentionally omitted <==**

while the probability density of _Y_ is given by 

**==> picture [104 x 25] intentionally omitted <==**

12 Absolutely Continuous and Multivariate Distributions 

171 

- (a) Compute **P** _(X ),_ **P** _(Y ),_ _**σ**_[2] _(X ),_ _**σ**_[2] _(Y )_ . 

- (b) Determine the joint c.d.f. and the joint density of _(X, Y )_ . 

- (c) Let _Z_ = _X_ + _Y_ . Compute **P** _(Z ),_ _**σ**_[2] _(Z )_ the c.d.f. and the density of _Z_ . 

**Solution 12.6** (a) We compute the first moments of _X_ and _Y_ : 

**==> picture [208 x 54] intentionally omitted <==**

The random number _Y_ has exponential density of parameter _λ_ = 1, hence we can immediately write 

**==> picture [156 x 22] intentionally omitted <==**

- (b) The random numbers _X_ and _Y_ are stochastically independent, hence their joint density is equal to 

**==> picture [94 x 10] intentionally omitted <==**

i.e. 

**==> picture [181 x 25] intentionally omitted <==**

We compute the joint c.d.f. 

**==> picture [130 x 24] intentionally omitted <==**

after having identified the domain _D_ of definition of the joint density as shown in Fig. 12.14. 

We obtain that 

**==> picture [278 x 61] intentionally omitted <==**

- (c) Consider now _Z_ = _X_ + _Y_ . To compute **P** _(Z )_ e _**σ**_[2] _(Z )_ we use: 

   - (i) the linearity property of the expectation: 

**==> picture [153 x 22] intentionally omitted <==**

12 Absolutely Continuous and Multivariate Distributions 

172 

**Fig. 12.14** The domain _D_ of definition of the joint density 

**==> picture [172 x 132] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 1<br>**----- End of picture text -----**<br>


(ii) the formula for the variance of the sum of 2 random numbers: 

**==> picture [223 x 37] intentionally omitted <==**

To compute the distribution function of _Z_ = _X_ + _Y_ , we use the fact that 

**==> picture [168 x 53] intentionally omitted <==**

where for all fixed _z_ , _Dz_ is the region of the plane determined by the intersection of the domain _D_ of definition of the density and of the semi-plane 

**==> picture [102 x 10] intentionally omitted <==**

Figures 12.15 and 12.16 show the region intersected by _Sz_ on _D_ when _z_ varies. We obtain that: 

**==> picture [101 x 10] intentionally omitted <==**

**==> picture [77 x 10] intentionally omitted <==**

**==> picture [235 x 51] intentionally omitted <==**

12 Absolutely Continuous and Multivariate Distributions 

173 

**==> picture [322 x 263] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 1<br>Fig. 12.15 Case 0  < z <  1<br>Fig. 12.16 Case  z >  1<br>><br>0 1<br>bh<br>**----- End of picture text -----**<br>


12 Absolutely Continuous and Multivariate Distributions 

174 

**==> picture [59 x 10] intentionally omitted <==**

**==> picture [135 x 26] intentionally omitted <==**

**==> picture [148 x 26] intentionally omitted <==**

We obtain the density of _Z_ by deriving the c.d.f. of _Z_ , i.e.: 

**==> picture [240 x 45] intentionally omitted <==**

**Exercise 12.7** The random numbers _X_ and _Y_ have bidimensional Gaussian density 

**==> picture [106 x 22] intentionally omitted <==**

Let _U_ = 2 _X_ + 3 _Y_ and _V_ = _X_ − _Y_ . Compute: 

1. The covariance matrix of _U_ and _V_ . 

2. The joint density of _U_ and _V_ . 

**Solution 12.7** 1. We compute the covariance matrix of _U_ and _V_ : 

**==> picture [141 x 37] intentionally omitted <==**

In order to compute _C_ we use the formula of the variance of the sum of 2 random numbers and the bilinearity of the covariance: 

• _**σ**_[2] _(U )_ 

**==> picture [197 x 41] intentionally omitted <==**

**==> picture [37 x 11] intentionally omitted <==**

**==> picture [165 x 41] intentionally omitted <==**

175 

12 Absolutely Continuous and Multivariate Distributions 

**==> picture [53 x 9] intentionally omitted <==**

**==> picture [255 x 38] intentionally omitted <==**

The covariance matrix is 

**==> picture [84 x 37] intentionally omitted <==**

2. To compute the joint density of _(U, V )_ , we first compute the joint c.d.f. of _(U, V )_ given by 

**==> picture [260 x 9] intentionally omitted <==**

This probability is given by the integral of the joint density on the domain _Du,v_ of R[2] where 

**==> picture [200 x 13] intentionally omitted <==**

We obtain 

**==> picture [140 x 25] intentionally omitted <==**

To solve the integral, we perform the change of variables 

**==> picture [118 x 10] intentionally omitted <==**

to transform the domain _Du,v_ into the region 

**==> picture [151 x 13] intentionally omitted <==**

with sides which are parallel to the axes. If we now compute _x, y_ as function of _z_ and _t_ , we obtain 

**==> picture [148 x 22] intentionally omitted <==**

It follows that the Jacobian matrix is equal to 

**==> picture [137 x 39] intentionally omitted <==**

176 

12 Absolutely Continuous and Multivariate Distributions 

_z_ + 3 _t_ where _(x, y)_ = _Ψ (z, t)_ = _(Ψ_ 1 _(z, t), Ψ_ 2 _(z, t))_ = _,[z]_[ −][2] _[t]_ , with � 5 5 � determinant |det _JΨ_ | =[1] 5 _[.]_ 

We obtain: 

**==> picture [209 x 108] intentionally omitted <==**

The joint density of _(U, V )_ is then 

**==> picture [137 x 22] intentionally omitted <==**

Note that _(U, V )_ have again joint Gaussian distribution with covariance matrix equal to _C_ . 

To verify these results, compute the inverse matrix of _A_ , where 

**==> picture [196 x 37] intentionally omitted <==**

**Exercise 12.8** A random vector _(X, Y, Z )_ has joint density given by 

**==> picture [167 x 13] intentionally omitted <==**

1. Compute _k_ . 

2. Compute the expectations **P** _(X )_ , **P** _(Y )_ and **P** _(Z )_ . 

3. Compute the density of the random vector _(X, Z )_ . 

4. Compute the correlation coefficient between _X_ and _Z_ and between _X_ and _Y_ . 

5. Let _W_ = _X_ + _Z_ ; compute the probability density of _W_ . 

12 Absolutely Continuous and Multivariate Distributions 

177 

**Solution 12.8** 1. If we write the density in the standard form 

**==> picture [107 x 14] intentionally omitted <==**

where _A_ is the symmetric matrix 

**==> picture [97 x 61] intentionally omitted <==**

_b_ is the vector in R[3] 

**==> picture [61 x 37] intentionally omitted <==**

and _v_ is given by 

**==> picture [54 x 37] intentionally omitted <==**

We can compute the normalization constant _k_ as follows: 

**==> picture [98 x 30] intentionally omitted <==**

It is now sufficient to calculate the determinant and the inverse matrix of _A_ . We obtain: 

**==> picture [85 x 82] intentionally omitted <==**

from which 

**==> picture [63 x 37] intentionally omitted <==**

12 Absolutely Continuous and Multivariate Distributions 

178 

and 

**==> picture [161 x 29] intentionally omitted <==**

2. The expectations of _X, Y, Z_ are given respectively by 

**==> picture [100 x 65] intentionally omitted <==**

3. The random vector _(X, Z )_ has bidimensional Gaussian density of covariance matrix _D_ given by 

**==> picture [171 x 38] intentionally omitted <==**

and vector _d_ of expectations 

**==> picture [51 x 24] intentionally omitted <==**

To prove this, we derive the joint density _f X,Z (x, z)_ from _f (x, y, z)_ as follows: 

**==> picture [205 x 103] intentionally omitted <==**

Here we can consider 

**==> picture [102 x 23] intentionally omitted <==**

as the integral of a one-dimensional Gaussian distribution with coefficients depending on the parameter _x_ . In the same notation as above, we obtain 

**==> picture [124 x 9] intentionally omitted <==**

12 Absolutely Continuous and Multivariate Distributions 

179 

from which we obtain 

**==> picture [161 x 41] intentionally omitted <==**

We can obtain the same result also by completing the square 

**==> picture [73 x 22] intentionally omitted <==**

in the integral I. It follows that 

**==> picture [172 x 68] intentionally omitted <==**

4. The correlation coefficient between _X_ and _Z_ can be obtained by the formula 

**==> picture [104 x 23] intentionally omitted <==**

From the covariance matrix we have that 

**==> picture [70 x 10] intentionally omitted <==**

hence 

**==> picture [118 x 27] intentionally omitted <==**

5. The probability density of _W_ can be computed via the formula 

**==> picture [136 x 24] intentionally omitted <==**

12 Absolutely Continuous and Multivariate Distributions 

180 

Hence with the same method used above: 

**==> picture [171 x 136] intentionally omitted <==**

The random number _W_ has normal density with expectation 

**==> picture [118 x 10] intentionally omitted <==**

and variance 

**==> picture [256 x 12] intentionally omitted <==**

## **Chapter 13 Markov Chains** 

**Exercise 13.1** A Markov chain _(X n)n_ ∈ N with states _S_ = {1 _,_ 2 _,_ 3 _,_ 4} has the following transition matrix 

**==> picture [59 x 86] intentionally omitted <==**

and initial distribution 

**==> picture [141 x 22] intentionally omitted <==**

- (a) Determine the equivalence classes of the states and their periods. (b) Compute _p_ 2 _[(]_[2] _,_ 1 _[)][,][p]_ 1 _[(]_[2] _,_ 4 _[)][,][p]_ 1 _[(]_[2] _,_ 1 _[)]_[.] 

- (c) Check the existence of the following limits and compute them, if they exist: 

**==> picture [136 x 17] intentionally omitted <==**

- **Solution 13.1** (a) To determine equivalence classes of the states, we can draw a graph of the transition probabilities by using the matrix _P_ . We first represent the states (see Fig. 13.1) and then connect with an arrow two states such that the transition probability from one to the other is strictly positive. For example, since 

**==> picture [49 x 22] intentionally omitted <==**

© Springer International Publishing Switzerland 2016 

181 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_13 

13 Markov Chains 

182 

**==> picture [269 x 184] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2 3 4<br>1 2<br>1<br>1 2 3 4<br>**----- End of picture text -----**<br>


**Fig. 13.1** The states 

**Fig. 13.2** The chain has positive probability of going from 1 to 2 

**Fig. 13.3** The chain have positive probability of remaining in the state 1 

**Fig. 13.4** Graph of the relations among the states 

the chain has positive probability to go from the state 1 to the state 2 in one step. We represent this on the graph by connecting 1 and 2 with an arrow going from 1 to 2, see Fig. 13.2. 

Analogously, [ _P_ ]1 _,_ 1 = 4[1][means that the chain has positive probability of remain-] ing in the state 1. This can be represented as illustrated in Fig. 13.3. By using this procedure we can construct the graph of Fig. 13.4. 

From the graph we deduce that all elements can communicate with each other, i.e. there exists paths that connect each state to all the other ones with positive probability. We conclude that there exists only one equivalence class [1]. Furthermore we can deduce from the graph that the period of the chain is 1, since there exists a path of length 1 from state 1 to itself, i.e. 

**==> picture [76 x 15] intentionally omitted <==**

- (b) To compute _p_ 2 _[(]_[2] _,_ 1 _[)]_[, i.e. the probability of going in 2 steps from the state 2 to the] state 1, we write 

**==> picture [79 x 23] intentionally omitted <==**

This formula shows how the probability of going in 2 steps from the state 2 to the state 1 can be computed as the sum of the probabilities of all possible paths from 2 to 1. 

From the graph relative to the matrix _P_ we obtain 

**==> picture [119 x 22] intentionally omitted <==**

13 Markov Chains 

183 

Note that we can compute _p_ 2 _[(]_[2] _,_ 1 _[)]_[by taking the product of the matrix column with] the matrix row 

**==> picture [58 x 14] intentionally omitted <==**

where _P_ 2 denotes the second row and _P_[1] the first column of the matrix _P_ . Analogously we compute _p_ 1 _[(]_[2] _,_ 4 _[)]_[and] _[p]_ 1 _[(]_[2] _,_ 1 _[)]_[.] 

- (c) Since the chain is irreducible and aperiodic, the ergodic theorem guarantees the existence of the limit 

**==> picture [64 x 17] intentionally omitted <==**

where _π_ 3 can be obtained by the solution of the linear system 

**==> picture [107 x 105] intentionally omitted <==**

In this case 

**==> picture [77 x 104] intentionally omitted <==**

By using standard methods for the solution of linear systems of equations, we obtain: 

**==> picture [40 x 22] intentionally omitted <==**

Hence 

**==> picture [66 x 22] intentionally omitted <==**

13 Markov Chains 

184 

To compute lim[=][ 2] _[)]_[, we note that] _n_ →∞ **[P]** _[(][X][n]_ 

**==> picture [248 x 31] intentionally omitted <==**

Since for all _i_ 

**==> picture [64 x 16] intentionally omitted <==**

we have 

**==> picture [209 x 30] intentionally omitted <==**

**==> picture [316 x 22] intentionally omitted <==**

**Exercise 13.2** A Markov chain _X n_ , _n_ = 0 _,_ 1 _,_ 2 _. . ._ with states 

**==> picture [99 x 10] intentionally omitted <==**

has the following transition matrix 

**==> picture [83 x 75] intentionally omitted <==**

and initial distribution 

**==> picture [264 x 22] intentionally omitted <==**

1. Determine the equivalence classes of the states and their periods. 

2. Check the existence of the following limits and compute them, if they exist: 

**==> picture [224 x 16] intentionally omitted <==**

3. Compute **P** _(X_ 2 _<_ 3 _)_ . 

- **Solution 13.2** 1. As in the previous exercise, we draw the graph of the states as in Fig. 13.5, in order to determine the equivalence classes of the states and their periods. We connect the states with an arrow in the case there exists a positive 

185 

13 Markov Chains 

**==> picture [402 x 173] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fig. 13.5 Graph of the states<br>1 2 3 4 5 6<br>Fig. 13.6 Graph of the<br>probabilities of transition<br>1 2 3 4 5 6<br>**----- End of picture text -----**<br>


probability to pass from the state, where the arrow starts, to the state where the arrow ends. 

By using the transition matrix _P_ we obtain the graph shown in Fig. 13.6, where we can see that there exists only one equivalence class. We note that the number of steps needed to come back to the state from where we started is always even. Furthermore _p_ 1 _[(]_[2] _,_ 1 _[)][>]_[ 0, hence it follows that the period of the equivalence class is] 2. Namely 

**==> picture [61 x 12] intentionally omitted <==**

where _A_[+] _s_ = { _n_ | _ps[(][n] ,s[)][>]_[ 0][}][.] 

2. Tostudythelimits,weconsidertheequivalenceclassesofthematrix _P_[2] ;weobtain two equivalence classes, each of period 1. To derive the equivalence classes, it is not necessary to compute the whole matrix _P_[2] ; for example, the equivalence class of 1 will be given by all states that communicate with 1 with an even number of steps. We obtain 

**==> picture [68 x 24] intentionally omitted <==**

Since 2 and 5 do not communicate with an even number of steps, we immediately have that 

**==> picture [43 x 15] intentionally omitted <==**

for all _n_ , hence 

**==> picture [67 x 17] intentionally omitted <==**

186 

13 Markov Chains 

The state 5 belongs to the class [1] calculated with respect to _P_[2] . Hence we can apply the ergodic theorem to that class, since it has period 1 with respect to _P_[2] . The submatrix of _P_[2] relative to [1] is given by: 

**==> picture [66 x 62] intentionally omitted <==**

By the ergodic theorem we have that 

**==> picture [69 x 17] intentionally omitted <==**

where _π_ 5 is the solution of the system 

**==> picture [119 x 69] intentionally omitted <==**

We obtain 

**==> picture [152 x 22] intentionally omitted <==**

Hence 

**==> picture [70 x 22] intentionally omitted <==**

To obtain the asymptotic behavior of _p_ 3 _[(][n] ,_ 5 _[)]_[for] _[ n]_[ going to infinity, we note that] (a) on the even steps, i.e. for _n_ = 2 _k_ , we have 

**==> picture [62 x 17] intentionally omitted <==**

(b) on the odd steps, i.e. for _n_ = 2 _k_ + 1, we have 

**==> picture [51 x 14] intentionally omitted <==**

since the probability of going from the state 3 to the state 5 in an odd number of steps is zero. Since the limit on two subsequences is different, we can conclude that 

**==> picture [37 x 16] intentionally omitted <==**

13 Markov Chains 

187 

does not exist. To compute 

**==> picture [74 x 14] intentionally omitted <==**

we use the formula of total probability: 

**==> picture [198 x 66] intentionally omitted <==**

We need to distinguish the following 2 cases: 

- (a) what happens on the even steps, i.e. for _n_ = 2 _k_ . We have: 

**==> picture [163 x 22] intentionally omitted <==**

- (b) what happens on the odd steps, i.e. for _n_ = 2 _k_ + 1. We have: 

**==> picture [215 x 31] intentionally omitted <==**

6 that tends to[2] 3 _[π]_[5] � _p_ 2 _[(]_[1] _,i[)]_[=][2] 3 _[π]_[5][ for] _[ k]_[→∞][, since we have that] _[p]_ 2 _[(]_[1] _,i[)]_[̸=][ 0] _i_ =1 for the _i_ such that we have _k_ lim→∞ _[p] i[(] ,_[2] 5 _[k][)]_[=] _[ π]_[5][.] 

Since we obtain different limits, we can conclude that the limit 

**==> picture [70 x 14] intentionally omitted <==**

does not exist. 

3. To compute **P** _(X_ 2 _<_ 3 _)_ we note that 

**==> picture [119 x 30] intentionally omitted <==**

since the event _(X_ 2 _<_ 3 _)_ = _(X_ 2 = 1 _)_ + _(X_ 2 = 2 _)_ . It is then sufficient to compute 

13 Markov Chains 

188 

**==> picture [192 x 92] intentionally omitted <==**

and 

**==> picture [192 x 92] intentionally omitted <==**

**==> picture [320 x 22] intentionally omitted <==**

**Exercise 13.3** A Markov chain _X n_ , _n_ = 0 _,_ 1 _,_ 2 _. . ._ with states 

**==> picture [75 x 9] intentionally omitted <==**

has the following transition matrix 

**==> picture [80 x 86] intentionally omitted <==**

and initial distribution 

**==> picture [203 x 22] intentionally omitted <==**

1. Determine the equivalence classes of the states and their periods. 

2. Compute **P** _(X_ 5 = 2| _X_ 2 = 3 _)_ , _p_ 1 _[(]_[2] _,_ 4 _[)]_[and] **[ P]** _[(][X]_[2] _[)]_[.] 

3. Check the existence of the following limits and compute them, if they exist: 

**==> picture [224 x 17] intentionally omitted <==**

13 Markov Chains 

189 

## **Fig. 13.7** Graph of the states 

**==> picture [225 x 68] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2 3 4<br>**----- End of picture text -----**<br>


- **Solution 13.3** 1. To find the equivalence classes we draw the graph of the states as shown in Fig. 13.7. 

   - Since we can reach all other states by starting from the state 1 and the state 1 can be reached from all other states, there exists only one equivalence class. Furthermore by starting from 1, we return to it always with only an even number of steps and _p_ 1 _[(]_[2] _,_ 1 _[)][>]_[ 0. We conclude that the period of the class is equal to 2.] 

2. To compute the conditional probability **P** _(X_ 5 = 2| _X_ 2 = 3 _)_ we use the fact that the chain is homogeneous. It holds that 

**==> picture [184 x 15] intentionally omitted <==**

To compute this probability, we need to calculate the element on the row 3 and column 2 of the matrix _P_[3] , We can obtain this element by multiplicating the third row of _P_[2] with the second column of _P_ . 

Anyways without any computation we can immediately state that the probability of going from the state 3 to the state 2 in a odd number of steps is 0! 

Furthermore 

**==> picture [95 x 22] intentionally omitted <==**

We now compute the expectation of the state of the chain at time _t_ = 2 by using the formulas of the expectation of a random number with discrete distribution and of the total probabilities: 

**==> picture [323 x 137] intentionally omitted <==**

13 Markov Chains 

190 

The matrix of _P_[2] is given by: 

**==> picture [105 x 86] intentionally omitted <==**

Hence the expectation of _X_ 2 is then: 

**==> picture [243 x 25] intentionally omitted <==**

3. We now compute the limits. The Markov chain observed on the even steps can be considered as a Markov chain with transition matrix equal to _P_[2] . We can immediately see that the state 3 cannot be reached from the state 1 with an even number of steps. In fact, the equivalence classes relative to _P_[2] are given by 

**==> picture [59 x 33] intentionally omitted <==**

It follows that 

**==> picture [67 x 16] intentionally omitted <==**

The state 4 belongs to the equivalence class [1] relative to _P_[2] . This class has period 1. Hence we can apply the ergodic theorem to this irreducible aperiodic subchain to compute 

**==> picture [44 x 16] intentionally omitted <==**

If we put _π_ 4 = _n_ lim→∞ _[p]_ 1 _[(]_[2] _,_ 4 _[n][)]_[and] _[π]_[1][=] _n_ lim→∞ _[p]_ 1 _[(]_[2] _,_ 1 _[n][)]_[,][by][the][ergodic][theorem][we] obtain 

**==> picture [95 x 37] intentionally omitted <==**

13 Markov Chains 

191 

The solution of the system is 

**==> picture [106 x 22] intentionally omitted <==**

It follows that 

**==> picture [74 x 22] intentionally omitted <==**

To compute _n_ lim→∞ _[p]_ 2 _[(][n] ,_ 3 _[)]_[we observe the behavior of the chain on the even steps and] on the odd ones. 

- (a) First we note that 2 ∈[3] relative to _P_[2] . 

By the ergodic theorem we have that on the even steps (i.e. if _n_ = 2 _k_ ) 

**==> picture [60 x 17] intentionally omitted <==**

where _π_ 3 is the solution of the system 

**==> picture [96 x 37] intentionally omitted <==**

- (b) There exists no path with an odd number of steps from the state 2 to the state 3, hence 

**==> picture [104 x 10] intentionally omitted <==**

We can obtain the same result by computing 

**==> picture [173 x 43] intentionally omitted <==**

Summing up 

**==> picture [91 x 39] intentionally omitted <==**

Hence the limit _n_ lim→∞ _[p]_ 2 _[(][n] ,_ 3 _[)][does not]_[ exist.] 

13 Markov Chains 

192 

Finally, to compute lim[=][ 2] _[)]_[ we proceed as in the previous case. First we] _n_ →∞ **[P]** _[(][X][n]_ use the formula of the total probability to compute **P** _(X n_ = 2 _)_ : 

**==> picture [303 x 76] intentionally omitted <==**

By using the results above, we obtain 

(a) if _n_ = 2 _k_ 

**==> picture [189 x 22] intentionally omitted <==**

which tends to[2][for] _[ k]_[→∞][;] 3 _[π]_[2] (b) if _n_ = 2 _k_ + 1 

**==> picture [251 x 82] intentionally omitted <==**

which tends to[1] 3 _[π]_[2] � _p_ 1 _[(]_[1] _,_ 2 _[)]_[+] _[p]_ 1 _[(]_[1] _,_ 3 _[)]_ � =[1] 3 _[π]_[2][for] _[ k]_[→∞][.] Summing up, if we put _pn_ = **P** _(X n_ = 2 _)_ , we have that 

**==> picture [75 x 46] intentionally omitted <==**

i.e. the limit lim[=][ 2] _[)]_[ does not exist.] ⊓⊔ _n_ →∞ **[P]** _[(][X][n]_ 

**Exercise 13.4** A Markov chain _(X n)n_ ∈ N with states _S_ = {1 _,_ 2 _,_ 3 _,_ 4 _,_ 5} has the following transition matrix 

13 Markov Chains 

193 

**Fig. 13.8** Graph of states 

**==> picture [268 x 54] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2 3 4 5<br>**----- End of picture text -----**<br>


**==> picture [81 x 110] intentionally omitted <==**

and initial distribution 

**==> picture [214 x 21] intentionally omitted <==**

(a) Determine the equivalence classes of the states and their periods. 

(b) Check the existence of the following limits and, if they exist, compute them: 

**==> picture [232 x 17] intentionally omitted <==**

(c) Compute **P** _(X_ 1 ≤ 2 _)_ and **P** _(X_ 2 = 5 _)_ . 

**Solution 13.4** (a) To determine the equivalence classes of the states and their periods we draw the graph of the states, see Fig. 13.8. 

We first note that all the states comunicate among each other. Consider the set 

**==> picture [78 x 13] intentionally omitted <==**

i.e. the set of the lengths of the paths that starts and ends in 1. We note that there exists a path of length 2 (for example, from 1 to 2 and from 2 to 1) and of length 3 (from 1 to 3, from 3 to 2, from 2 to 1). We have 

**==> picture [44 x 12] intentionally omitted <==**

The period _d_ of the equivalence class [1] is given by 

**==> picture [70 x 12] intentionally omitted <==**

13 Markov Chains 

194 

hence _d_ must be equal to 1 since it must divide 2 and 3. We conclude that there exists only one equivalence class of period 1. 

- (b) By the ergodic theorem it follows that all the limits exist since the chain has a unique equivalence class of period 1. First we note that 

**==> picture [109 x 17] intentionally omitted <==**

since the starting state (1 to 3) does not count. Furthermore 

**==> picture [169 x 29] intentionally omitted <==**

and finally 

**==> picture [232 x 101] intentionally omitted <==**

since _n_ lim→∞ _[p] i[(] ,[n]_ 5 _[)]_[=] _[ π]_[5] _[,]_[∀] _[i]_[=][ 1] _[, . . . ,]_[ 5 and][ �] _i_[5] =1 _[μ(][i][)]_[ =][ 1. To obtain] _[ π][i]_[, it is suf-] ficient to solve the system 

**==> picture [60 x 24] intentionally omitted <==**

i.e. 

**==> picture [77 x 111] intentionally omitted <==**

In this system we have already taken out a redundant equation. We obtain 

**==> picture [105 x 22] intentionally omitted <==**

195 

13 Markov Chains 

Hence, summing up 

**==> picture [260 x 47] intentionally omitted <==**

(c) To compute the probabilities, we note that 

**P** _(X_ 1 ≤ 2 _)_ = **P** _(X_ 1 = 1 _)_ + **P** _(X_ 1 = 2 _)_ 

**==> picture [242 x 81] intentionally omitted <==**

The second probability can be computed by using the formula of the total probability: 

**==> picture [167 x 105] intentionally omitted <==**

**==> picture [7 x 6] intentionally omitted <==**

## **Chapter 14 Statistics** 

**Exercise 14.1** The events _E_ 1, _E_ 2 _, . . ._ are stochastically independents subordinately to the random parameter _Θ_ with **P** _(Ei_ | _Θ_ = _θ)_ = _θ_ . The a priori density of _Θ_ is given by 

**==> picture [100 x 37] intentionally omitted <==**

**==> picture [156 x 9] intentionally omitted <==**

**==> picture [332 x 60] intentionally omitted <==**

4. Compute arg max _π_ 4 _(Θ_ | _E_ 1 = 0 _, E_ 2 = 1 _, E_ 3 = 1 _, E_ 4 = 1 _)_ .[1] 

5. Compute the a posteriori expectation of _E_ = _E_ 5 ∧ _E_ 6. 

- **Solution 14.1** 1. The a posteriori density can be computed by using the formula 

**==> picture [256 x 24] intentionally omitted <==**

> 1Here and in the sequel, for a given function _f_ we denote by arg max _( f )_ the points where _f_ achieves its maximum. 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8_14 

197 

14 Statistics 

198 

Since the events _Ei_ are stochastically independent subordinately to the random parameter _Θ_ , the probability 

**==> picture [177 x 10] intentionally omitted <==**

can be factorized in 

**==> picture [311 x 36] intentionally omitted <==**

Hence the a posteriori density is given by 

**==> picture [222 x 11] intentionally omitted <==**

where _k_ is a normalization constant. Since the a posteriori density _π_ 4 corresponds to a beta distribution _B(_ 6 _,_ 2 _)_ , we have 

**==> picture [128 x 24] intentionally omitted <==**

1 2. The a priori probability that _Θ_ belongs to the interval is given by: � 2 _[,]_[ 1] � 

**==> picture [178 x 58] intentionally omitted <==**

1 3. The a posteriori probability that _Θ_ belongs to the interval is given by: � 2 _[,]_[ 1] � 

**==> picture [210 x 86] intentionally omitted <==**

4. By calculating the derivative 

**==> picture [247 x 22] intentionally omitted <==**

14 Statistics 

199 

we have that it is equal 0 in _θ_[¯] =[5] 6[. Since] 

**==> picture [167 x 24] intentionally omitted <==**

we can conclude that arg max _π_ 4 _(Θ_ | _E_ 1 = 0 _, E_ 2 = 1 _, E_ 3 = 1 _, E_ 4 = 1 _)_ =[5] 6[.] 5. The a posteriori expectation of the event 

**==> picture [158 x 10] intentionally omitted <==**

coincides with its a posteriori probability 

**==> picture [238 x 231] intentionally omitted <==**

Here we have used the following formula[2] 

**==> picture [233 x 26] intentionally omitted <==**

**Exercise 14.2** The events _E_ 1, _E_ 2 _, . . ._ are stochastically independents subordinately to _Θ_ with **P** _(Ei_ | _Θ_ = _θ)_ = _θ_ . The a priori density _Θ_ is given by 

> 2 For this, see the proof for the density of the sum of _Γ (α, λ)_ + _Γ (β, λ)_ , where _Γ (α, λ), Γ (β, λ)_ are stochastically independent. 

14 Statistics 

200 

**==> picture [134 x 37] intentionally omitted <==**

**==> picture [195 x 9] intentionally omitted <==**

1. Compute the normalization constant _K_ . 

2. Compute the a posteriori density of the event _Θ_ and the a posteriori probability of _(Θ <_ 2[1] _[)]_[.] 

3. Compute the a posteriori expectation of _X_ = _E_ 6 + _E_ 7 and the a posteriori probabilities of _E_ = _E_ 6 _E_ 7 and _F_ = _E_ 6 ∨ _E_ 7. 

- **Solution 14.2** 1. To compute the constant _k_ , we impose that the integral of the density is equal to 1, i.e. 

**==> picture [78 x 26] intentionally omitted <==**

It follows that 

**==> picture [95 x 27] intentionally omitted <==**

The value of this integral is well-known and equal to: 

**==> picture [137 x 25] intentionally omitted <==**

hence 

**==> picture [144 x 23] intentionally omitted <==**

2. The a posteriori density is given by 

**==> picture [187 x 10] intentionally omitted <==**

= _π_ 0 _(θ)_ **P** _(E_ 1 = 0 _, E_ 2 = _E_ 3 = 1 _, E_ 4 = 0 _, E_ 5 = 1| _θ)_ 

**==> picture [288 x 9] intentionally omitted <==**

**==> picture [118 x 12] intentionally omitted <==**

**==> picture [70 x 11] intentionally omitted <==**

Here we denote with _c_ the normalization constant of the a posteriori density. In this case the a posteriori probability distribution is a beta _B(_ 6 _,_ 4 _)_ . It follows that 

14 Statistics 

201 

**==> picture [190 x 24] intentionally omitted <==**

˜ ˜ If we put _W_ = _E_ 1 _E_ 2 _E_ 3 _E_ 4 _E_ 5, the a posteriori density is given by 

**==> picture [157 x 37] intentionally omitted <==**

To find the a posteriori probability of the event _(Θ <_ 2[1] _[)]_[ it is sufficient to integrate] the a posteriori density between 0 and[1] 2[:] 

**==> picture [316 x 27] intentionally omitted <==**

3. The a posteriori expectation of _X_ = _E_ 6 + _E_ 7 is given by 

**==> picture [176 x 45] intentionally omitted <==**

We obtain: 

**P** _(X_ = 1| _W )_ = **P** _(E_ 6 = 1 _, E_ 7 = 0| _W )_ + **P** _(E_ 6 = 0 _, E_ 7 = 1| _W )_ 

**==> picture [215 x 133] intentionally omitted <==**

and 

**==> picture [261 x 40] intentionally omitted <==**

14 Statistics 

202 

**==> picture [155 x 106] intentionally omitted <==**

The a posteriori expectation of _X_ is equal to 

**==> picture [131 x 22] intentionally omitted <==**

Note that _X_ = _E_ 6 + _E_ 7 is a random number, but not an event since it can assume 3 possible values: 0, 1 or 2. 

The a posteriori probability of the events _E_ = _E_ 6 _E_ 7 e _F_ = _E_ 6 ∨ _E_ 7 can be calculated in the same way: 

**==> picture [233 x 22] intentionally omitted <==**

and 

**==> picture [240 x 81] intentionally omitted <==**

**Exercise 14.3** The events _E_ 1 _, E_ 2 _, . . ._ are stochastically independents subordinately to _Θ_ with **P** _(Ei_ | _Θ_ = _θ)_ = _θ_ . The a prior density _Θ_ is given by 

**==> picture [156 x 25] intentionally omitted <==**

We observe the values of the first 4 events: _E_ 1 = 0 _, E_ 2 = 1 _, E_ 3 = _E_ 4 = 1. 

- (a) Compute the normalization constant _K_ . 

- (b) Compute the a posteriori density and the a posteriori expectation of _Θ_ . 

- (c) Compute the a posteriori probability of the event _F_ = _E_ 5[2][and the a posteriori] variance of expectation of _E_[˜] 6. 

14 Statistics 

203 

**Solution 14.3** (a) To compute _K_ we impose that 

**==> picture [67 x 26] intentionally omitted <==**

i.e. 

**==> picture [93 x 27] intentionally omitted <==**

since the integral of a probability density must be equal to 1. The integral appearing at the denominator is well-known and equal to 

**==> picture [109 x 25] intentionally omitted <==**

hence 

**==> picture [110 x 24] intentionally omitted <==**

- (b) The a posteriori density of _Θ_ given the events _E_ 1 = 0 _, E_ 2 = _E_ 3 = _E_ 4 = 1 is given by the formula 

**==> picture [215 x 25] intentionally omitted <==**

**==> picture [238 x 26] intentionally omitted <==**

_Γ (_ 10 _)_ where _K_ =[504][and] _[θ]_[∈[][0] _[,]_[ 1][]][.][For] _[θ]_[∈[] _[/]_[0] _[,]_[ 1][]][,][the][a][posteriori] _Γ (_ 6 _)Γ (_ 4 _)_[=] density is equal to 0. To compute the a posteriori expectation of _Θ_ , we apply the formula of the expectation for absolutely continuous distributions, i.e. 

**==> picture [218 x 95] intentionally omitted <==**

14 Statistics 

204 

- (c) The event _F_ = _E_ 5[2][coincides with] _[ E]_[5][ since it assumes only the value 0 or 1. The] a posteriori probability of _F_ is given by 

**==> picture [242 x 71] intentionally omitted <==**

To compute the a posteriori variance of _E_[˜] 6, we consider the usual formula for the variance. To simplify the notations, we put _A_ = _E_[�] 1 _E_ 2 _E_ 3 _E_ 4. We obtain 

**==> picture [202 x 63] intentionally omitted <==**

where we have used that 

**==> picture [39 x 13] intentionally omitted <==**

We need only to compute the a posteriori expectation of _E_[˜] 6. For this purpose we apply the formula of the total probabilities. Hence 

**==> picture [256 x 218] intentionally omitted <==**

205 

14 Statistics 

**==> picture [129 x 50] intentionally omitted <==**

Note that the a posteriori probabilities of _E_ 5 and _E_ 6 coincide. ⊓⊔ 

**Exercise 14.4** The events _E_ 1 _, E_ 2 _, . . ._ are stochastically independent subordinately to _Θ_ with **P** _(Ei_ | _Θ_ = _θ)_ = _θ_ . The a priori density of _Θ_ is given by 

**==> picture [154 x 25] intentionally omitted <==**

We observe the values of the first 4 events: _E_ 1 = 1 _, E_ 2 = 0 _, E_ 3 = 0 _, E_ 4 = 1. 

- (a) Compute the normalization constant _K_ . 

- (b) Compute the a posteriori density _π_ 4 _(θ_ | _E_ 1 = 1 _, E_ 2 = _E_ 3 = 0 _, E_ 4 = 1 _)_ of _Θ_ and arg max _π_ 4 _(θ_ | _E_ 1 = 1 _, E_ 2 = _E_ 3 = 0 _, E_ 4 = 1 _)_ . 

- (c) Compute the a posteriori covariance of the events _E_ 6 and _E_ 7. 

- **Solution 14.4** (a) The normalization constant _K_ makes the integral of the density equal to 1, hence 

**==> picture [94 x 27] intentionally omitted <==**

We know that 

**==> picture [134 x 29] intentionally omitted <==**

hence 

**==> picture [181 x 29] intentionally omitted <==**

- (b) We compute the a posteriori density by using the fact that the events are stochastically independent subordinately to _Θ_ . We have 

   - _π_ 4 _(θ_ | _E_ 1 = 1 _, E_ 2 = _E_ 3 = 0 _, E_ 4 = 1 _)_ 

      - = _K_ **P** _(E_ 1 = 1 _, E_ 2 = _E_ 3 = 0 _, E_ 4 = 1| _θ)π_ 0 _(θ)_ 

      - = _K_ **P** _(E_ 1 = 1| _θ)_ · **P** _(E_ 2 = 0| _θ)_ · **P** _(E_ 3 = 0| _θ)_ · **P** _(E_ 4 = 1| _θ)π_ 0 _(θ)_ 

      - 5 

      - = _K θ_[4] _(_ 1 − _θ)_ 2 _,_ 

206 

14 Statistics 

where 

**==> picture [202 x 29] intentionally omitted <==**

Hence 

**==> picture [283 x 45] intentionally omitted <==**

The arg max can be computed by finding the zeros of the first derivative. We have 

**==> picture [296 x 79] intentionally omitted <==**

The derivative is equal to 0 in the extremes of the interval as well in 

**==> picture [34 x 22] intentionally omitted <==**

8 Since _π_ 4[′] _[>]_[0][for] _[θ]_[∈] 0 _,_[8] and _π_ 4[′] _[<]_[0][for] _[θ]_[∈] , we have that � 13 � � 13 _[,]_[ 1] � arg max _π_ 4 _(θ_ | _E_ 1 = 1 _, E_ 2 = _E_ 3 = 0 _, E_ 4 = 1 _)_ =[8] 13[.] 

(c) The a posteriori covariance of the events _E_ 6 and _E_ 7 is given by 

**==> picture [163 x 9] intentionally omitted <==**

**==> picture [160 x 9] intentionally omitted <==**

**==> picture [292 x 9] intentionally omitted <==**

In Exercise 14.3 we have proved that 

**==> picture [236 x 55] intentionally omitted <==**

14 Statistics 

207 

Analogously 

**==> picture [230 x 40] intentionally omitted <==**

We conclude that 

**==> picture [285 x 26] intentionally omitted <==**

**Exercise 14.5** The random numbers _X_ 1 _, X_ 2 _, . . ._ are stochastically independents subordinately to _Θ_ with the same conditional marginal density given by 

**==> picture [187 x 26] intentionally omitted <==**

We assume that _Θ_ has standard normal distribution. We observe the values of the first 4 experiments: 

**==> picture [197 x 10] intentionally omitted <==**

- (a) Write the a priori density of _Θ_ . 

- (b) Compute the a posteriori density _π_ 4 _(θ_ | _x_ 1 = 0 _._ 1 _, x_ 2 = 2 _, x_ 3 = −1 _, x_ 4 = 0 _._ 5 _)_ of _Θ_ and arg max _π_ 4 _(θ_ | _x_ 1 = 0 _._ 1 _, x_ 2 = 2 _, x_ 3 = −1 _, x_ 4 = 0 _._ 5 _)_ . 

- (c) Compute the a posteriori expectation and variance of _Θ_ . 

- **Solution 14.5** (a) Since _Θ_ hasastandardnormaldistributionasaprioridistribution, we can write immediately the a priori density 

**==> picture [124 x 24] intentionally omitted <==**

- (b) We compute the a posteriori density by using the fact that the random numbers are stochastically independent subordinately to _Θ_ : 

**==> picture [176 x 25] intentionally omitted <==**

**==> picture [230 x 59] intentionally omitted <==**

14 Statistics 

208 

Notethatallfactorswhichareindependentof _θ_ arenowincludedintheconstant _k_ . We obtain that the a posteriori distribution is Gaussian _N (_[8] 25 _[,]_[ 1] 5 _[)]_[, hence] 

**==> picture [44 x 27] intentionally omitted <==**

The graph of the a posteriori density is _bell shaped_ with symmetry axis _x_ =[8] 25[.] Then arg max _π_ 4 _(θ_ | _x_ 1 = 0 _._ 1 _, x_ 2 = 2 _, x_ 3 = −1 _, x_ 4 = 0 _._ 5 _)_ = 258[. Verify this by] computing the derivatives of the density function. 

(c) The parameters of the a posteriori density provide us with: 

1. the a posteriori expectation 

**==> picture [205 x 22] intentionally omitted <==**

2. the a posteriori variance 

**==> picture [252 x 22] intentionally omitted <==**

**Exercise 14.6** The random numbers _X_ 1 _, X_ 2 _, . . ._ are stochastically independent subordinately to _Θ_ with the same conditional marginal density given by 

**==> picture [191 x 26] intentionally omitted <==**

The a priori distribution of _Θ_ is given by 

**==> picture [182 x 26] intentionally omitted <==**

We observe the values of the first 3 experiments: 

**==> picture [141 x 10] intentionally omitted <==**

(a) Compute the likelihood factor. 

- (b) Compute the a posteriori density of _Θ_ . 

(c) Estimate the a posteriori probability of the event _(Θ >_ 1000 _)_ . 

14 Statistics 

209 

**Solution 14.6** (a) By definition, the likelihood factor is given by 

**==> picture [226 x 77] intentionally omitted <==**

- (b) By the computations for the likelihood factor, we immediately obtain the a posteriori density as follows 

**==> picture [195 x 83] intentionally omitted <==**

where we have put in the constant _k_ all terms which are independent of _θ_ . We obtain that the a posteriori distribution is a normal distribution _N (_[1][with] 2 _[,]_[ 4] 5 _[)]_ 

√5 normalization constant _k_ = 2 ~~√~~ 2 _π_ . 

- (c) To estimate the a posteriori probability of the event _(Θ >_ 1000 _)_ we use the tail estimation for the Gaussian distribution. To this purpose we need first to express _Θ_ as function of a random variable _Y_ with distribution _N (_ 0 _,_ 1 _)_ . Since the a posteriori distribution of _Θ_ is Gaussian _N (_[1] 2 _[,]_[ 4] 5 _[)]_[, we have] 

**==> picture [74 x 24] intentionally omitted <==**

where _Y_ ∼ _N (_ 0 _,_ 1 _)_ . Hence 

**==> picture [262 x 25] intentionally omitted <==**

By the tail estimation of the standard normal distribution, we obtain that 

**==> picture [144 x 22] intentionally omitted <==**

14 Statistics 

210 

**==> picture [316 x 46] intentionally omitted <==**

**==> picture [193 x 24] intentionally omitted <==**

**Exercise 14.7** The random numbers _X_ 1 _, X_ 2 _, . . ._ are stochastically independent subordinately to _Φ_ with the same conditional marginal density given by 

**==> picture [205 x 26] intentionally omitted <==**

The a priori distribution of _Φ_ is given by a Gamma distribution _Γ (_ 2 _,_ 1 _)_ . We observe the values of the first 3 experiments: 

**==> picture [141 x 9] intentionally omitted <==**

- (a) Write the a priori density of _Φ_ . 

- (b) Compute the a posteriori density _π_ 3 _(φ_ | _x_ 1 = 1 _._ 5 _, x_ 2 = 0 _._ 5 _, x_ 3 = 2 _)_ of _Φ_ and arg max _π_ 3 _(φ_ | _x_ 1 = 1 _._ 5 _, x_ 2 = 0 _._ 5 _, x_ 3 = 2 _)_ . 

- (c) Compute the a posteriori expectation and variance of _Φ_ . 

- **Solution 14.7** (a) Since the a priori distribution of _Φ_ is given by a Gamma distribution _Γ (_ 2 _,_ 1 _)_ , we can write immediately the a priori density: 

**==> picture [101 x 25] intentionally omitted <==**

- (b) The a posteriori density is given by 

**==> picture [187 x 77] intentionally omitted <==**

for _φ_ ≥ 0, 0 otherwise. Note that we have put in the constant _k_ all factors which are independent of _φ_ . The a posteriori distribution is then a Gamma distribution _Γ (_[7][7] 2 _[,]_ 4 _[)]_[ with normalization constant] 

14 Statistics 

211 

**==> picture [119 x 30] intentionally omitted <==**

Furthermore we have that 

**==> picture [258 x 24] intentionally omitted <==**

if _φ_ =[10] 7[. We immediately obtain that arg max] _[ π]_[3] _[(][φ]_[|] _[ x]_[1][=][ 1] _[.]_[5] _[,][ x]_[2][=][ 0] _[.]_[5] _[,][ x]_[3][=] 2 _)_ =[10] 7[by analyzing the sign of the first derivative.] 

(c) The parameters of the a posteriori density provide us with 

1. the a posteriori expectation 

**==> picture [159 x 10] intentionally omitted <==**

2. the a posteriori variance 

**==> picture [252 x 22] intentionally omitted <==**

**Exercise 14.8** The random numbers _X_ 1 _, X_ 2 _, . . ._ are stochastically independent subordinately to _Φ_ with the same conditional marginal density given by 

**==> picture [181 x 26] intentionally omitted <==**

The a priori distribution of _Φ_ is given by an exponential distribution with parameter _λ_ = 2. We observe the values of the first 4 experiments: 

**==> picture [191 x 12] intentionally omitted <==**

- (a) Write the a priori density of _Φ_ and the a priori probability of the event _(Φ >_ 2 _)_ . (b) Compute the a posteriori density of _Φ_ and the a posteriori probability of the event _(Φ >_ 2 _)_ . 

- (c) Compute the a posteriori expectation of _Z_ = _Φ_[2] . 

- **Solution 14.8** (a) Since the a priori distribution of _Φ_ is given by an exponential distribution with parameter _λ_ = 2, i.e. a Gamma distribution _Γ (_ 1 _,_ 2 _)_ , we can write immediately the a priori density: 

**==> picture [101 x 25] intentionally omitted <==**

14 Statistics 

212 

The a priori probability of the event _(Φ >_ 2 _)_ is given by 

**==> picture [144 x 25] intentionally omitted <==**

(b) The a posteriori density is given by 

**==> picture [170 x 79] intentionally omitted <==**

for _φ_ ≥ 0, 0 otherwise. Note that we have put in the constant _k_ all factors which are independent of _φ_ . The a posteriori distribution is then a Gamma distribution _Γ (α_ 4 _, λ_ 4 _)_ = _Γ (_ 3 _,_[45] 8 _[)]_[ with normalization constant] 

**==> picture [106 x 27] intentionally omitted <==**

The a posteriori probability of the event _(Φ >_ 2 _)_ is given by 

**==> picture [234 x 96] intentionally omitted <==**

(c) To compute the a posteriori expectation of _Z_ = _Φ_[2] it is sufficient to note that 

**==> picture [259 x 78] intentionally omitted <==**

## **Appendix A Elements of Combinatorics** 

_n_ Consider a set _Ω_ = { _a_ 1 _, . . . , an_ } of _n_ elements. We recall that the symbol is _r_ � � 

_n n_ ! called _binomial coefficient_ and that = � _r_ � _r_ ! _n_ − _r_ ![.] 

## **A.1 Dispositions** 

We count the number of ways of choosing _r_ elements out of a set of _n_ elements with repetitions and taking in account of their order, i.e. the number of _dispositions_ of _r_ elements out of _n_ . We have: 

**==> picture [109 x 9] intentionally omitted <==**

**==> picture [117 x 9] intentionally omitted <==**

**==> picture [46 x 32] intentionally omitted <==**

_r_ th elements −→ _n_ choices _._ 

Totally, the dispositions are _n_ · _n . . . n_ = _n[r]_ . They count the number of functions from a set of _r_ elements to a set of _n_ elements. 

© Springer International Publishing Switzerland 2016 

213 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

Appendix A: Elements of Combinatorics 

214 

## **A.2 Simple Dispositions** 

We count the number of ways of choosing _r_ elements out of a set of _n_ elements without repetitions and taking in account of their order, i.e. the number of _simple dispositions_ of _r_ elements out of _n_ . We have: 

**==> picture [106 x 9] intentionally omitted <==**

**==> picture [135 x 10] intentionally omitted <==**

**==> picture [135 x 10] intentionally omitted <==**

**==> picture [46 x 32] intentionally omitted <==**

**==> picture [153 x 10] intentionally omitted <==**

_n_ ! Totally, the simple dispositions are _n_ · _(n_ − 1 _) . . . (n_ − _r_ + 1 _)_ = _(n_ − _r )_ ![and are] denoted by the symbol _Dr[n]_[or] _[ (][n][)][r]_[. They count the number of injective functions from] a set of _r_ elements to a set of _n_ elements. If _r_ = _n_ , they are called _permutations_ . 

## **A.3 Simple Combinations** 

We count the number of ways of choosing _r_ elements out of a set of _n_ elements without repetitions and without taking in account of their order, i.e. the number of _simple combinations_ of _r_ elements out of _n_ . Given a simple combination of _r_ elements out of _n_ , we obtain _r_ ! dispositions by permutating the _r_ elements. The number of simple combinations is then 

**==> picture [120 x 25] intentionally omitted <==**

They count the number of injective functions from a set of _r_ elements to a set of _n_ elements which have a different image. 

215 

Appendix A: Elements of Combinatorics 

## **A.4 Combinations** 

Wecountthenumberofwaysofchoosing _r_ elementsoutofasetof _n_ elementswithout taking in account of their order, i.e. the number of _combinations_ of _r_ elements out of _n_ . Given a combination { _a_ 1 _, . . . , ar_ }, without loss of generality, we can suppose that _a_ 1 ≤· · · ≤ _ar_ . Starting from this combination, we now construct a simple combination of _r_ elements out of _n_ + _r_ − 1 elements in the following way: 

**==> picture [71 x 84] intentionally omitted <==**

On the other way round, we can always associate a combination to a simple combination. Hence the _r_ -combinations are as many as the _r_ -simple combinations in _n_ + _r_ − 1 _n_ + _r_ − 1, elements, i.e. . _r_ � � 

## **A.5** 

The number of ways of forming _k_ groups of _r_ 1 _, . . . , rk_ elements respectively, where _r_ 1 + · · · + _rk_ = _n_ is given by the _multinomial coefficient_ 

**==> picture [54 x 23] intentionally omitted <==**

_n_ To form the first group of _r_ 1 elements, we have possibilities. For the second � _r_ 1 � group, we have _n_ − _r_ 1 ways. Analogously we proceed for the remaining groups. � _r_ 2 � We obtain 

**==> picture [245 x 25] intentionally omitted <==**

## **Appendix B Relations Between Discrete and Absolutely Continuous Distributions** 

In Table B.1 we summarize some analogies between discrete and absolutely continuous distributions. 

**Table B.1** Some analogies between discrete and absolutely continuous distributions 

|C. Discrete||C. Abs. Continuous|
|---|---|---|
|Probability||Density|
|_P(X_ = _x)_|−→|_f (x)_|
|Cumulative<br>�<br>_i_∈_I (X),i_≤_x_<br>_P(X_ =_i)_|distribution function<br>−→|_P(X_ ≤_x)_<br>�_x_<br>−∞_f (s)_d_s_|
|�<br>_i_∈_I (X)_<br>_i P(X_ =_i)_|Expectation of X<br>−→|�+∞<br>−∞_s f (s)_d_s_|
|Expectation of<br>�<br>_i_∈_I (X)_<br>_Ψ (i) P(X_ =_i)_|_Y_ =_Ψ (X)_<br>−→|�+∞<br>−∞_Ψ (s) f (s)_d_s_|
||_P(X_ ∈_A)_||
|~~�~~<br>_i_∈_I (X),i_∈_A_<br>_P(X_ =_i)_|−→|~~�~~<br>_A f (s)_d_s_|



© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

217 

**Appendix C Some Discrete Distributions** 

We present in Table C.1 an overview of the discrete distributions presented in Chap. 2. 

**Table C.1** Some discrete distributions 

|Distribution|_I (X)_|**P**_(X_ =_k)_|**P**_(X)_|**_σ_**2_(X)_|
|---|---|---|---|---|
|Bernoulli _p_|{0_,_1}|**P**_(X_ =1_)_= _p_|_p_|_p(_1−_p)_|
|Binomial<br>Bn_(n, p)_|{0_, . . . , n_}|~~�~~<br>_n_<br>_k_<br>~~�~~<br>_pk (_1−_p)n_−_k_|_np_|_np (_1−_p)_|
|Geometric _p_|{1_,_2_, . . ._}|_p (_1−_p)k_−1|1<br>_p_|1−_p_<br>_p_2|
|Hypergeometric<br>_(n, N, b)_|{0∨_(n_−_(N_ −<br>_b)), . . . , n_∧_b_}|~~⎛~~<br>⎝_b_<br>_k_<br>~~⎞~~<br>⎠<br>~~⎛~~<br>⎝_N_ −_b_<br>_n_−_k_<br>~~⎞~~<br>⎠<br>~~⎛~~<br>⎝_N_<br>_n_<br>~~⎞~~<br>⎠|_n_ _b_<br>_N_|_n_<br>�<br>_N_−_n_<br>_N_−1<br>�<br>_b_<br>_N_<br>�<br>1−_b_<br>_N_<br>�|
|Poisson_λ_|N|_λk_<br>_k_! _e_−_λ_|_λ_|_λ_|



© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

219 

## **Appendix D Some One-Dimensional Absolutely Continuous Distributions** 

We recall in Table D.1 the most common one-dimensional absolutely continuous distributions. 

**Table D.1** Some one-dimensional absolutely continuous distributions 

|Distribution|_I (X)_|Density|**P**_(X)_|**_σ_**2_(X)_|
|---|---|---|---|---|
|Uniform[_a, b_]|[_a, b_]a|1<br>_b_−_a I_[_a,b_]|_a_+_b_<br>2|_(b_−_a)_2<br>12|
|Exponential_λ_|R+|_λ e_−_λx I_{_x_≥0}|1<br>_λ_|1<br>_λ_2|
|Std. normal _N(_0_,_1_)_|R|1<br>~~√~~<br>2_π e_−_x_2<br>2|0|1|
|Gen. normal _N(μ, σ_2_)_|R|1<br>~~√~~<br>2_πσ_2 _e_−_(x_−_μ)_2<br>2_σ_2|_μ_|_σ_2|
|Gamma_Γ (α, β)_|R+|_λα_<br>_Γ (α) xα_−1_e_−_λx I_{_x_≥0}|_α_<br>_λ_|_α_<br>_λ_2|
|Beta_B(α, β)_|[0_,_1]|_Γ(α_+_β)_<br>_Γ (α)Γ (β) xα_−1_(_1−_x)β_−1|_α_<br>_α_+_β_|_αβ_<br>_(α_+_β)_2 _(α_+_β_+1_)_|



> a _b > a_ 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

221 

**Appendix E The Normal Distribution** 

We present in Table E.1 a summary on the normal distribution. 

**Table E.1** The normal distribution in a nutshell 

|Density|_f (x_1_, . . . , xn)_=_k e(_−1<br>2 _Ax_·_x_+_b_·_x)_<br>_x_ =<br>⎛<br>⎜⎜⎝<br>_x_1<br>_..._<br>_xn_<br>⎞<br>⎟⎟⎠_, A_∈_S(n), b_=<br>⎛<br>⎜⎜⎝<br>_b_1<br>_..._<br>_bn_<br>⎞<br>⎟⎟⎠|
|---|---|
|Normalization constant|_k_ =<br>~~�~~<br>det_A_<br>_(_2_π)n_ _e_−1<br>2 _A_−1_b_·_b_|
|Expectation|**P**_(X)_ = _A_−1_b_⇒**P**_(Xi)_ = _(A_−1_b)i_|
|Variance and covariance matrix|_C_ = _A_−1|
|Marginal distribution of _Xi_|_Xi_ ∼_N_<br>~~�~~<br>_(A_−1_b)i,_[_A_−1]_ii_<br>~~�~~|



© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

223 

## **Appendix F Stirling’s Formula** 

Inthis chapter wepresent _Stirling’s formula_ , whichdescribes theasymptoticbehavior of _n_ ! with _n_ increasing. It holds that: 

**==> picture [227 x 13] intentionally omitted <==**

Different kinds of proofs can be used to prove this formula. Here we present the classical proof and a more general result, of which the Stirling’s formula represents a particular case. 

We start with the classical proof which can be found in [2]. Here we recall it for reader’s convenience. 

## **F.1 First Proof** 

Here we obtain Stirling’s formula modulo a multiplicative constant. This value can be shown to be equal to √2 _π_ , as a consequence of Theorem 5.4.1 by approximating the probability that a random number with binomial distribution Bn _(_ 2 _n,_ 2[1] _[)]_[ assumes] the value _n_ . 

The Stirling’s formula is equivalent to 

**==> picture [103 x 25] intentionally omitted <==**

In order to compute this limit, we look for an estimation of 

**==> picture [225 x 10] intentionally omitted <==**

Since log _x_ is an increasing function, it can be approximated as follows: 

225 

© Springer International Publishing Switzerland 2016 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

226 

Appendix F: Stirling’s Formula 

**==> picture [169 x 26] intentionally omitted <==**

Hence summing up 

**==> picture [203 x 29] intentionally omitted <==**

we have 

**==> picture [191 x 10] intentionally omitted <==**

This inequality suggests to use log _n_ ! to approximate 

**==> picture [77 x 22] intentionally omitted <==**

We can namely think that _(n_ + 2[1] _[)]_[ log] _[ n]_[ represents a sort of average. If we put] 

we have 

**==> picture [276 x 69] intentionally omitted <==**

however 

**==> picture [87 x 48] intentionally omitted <==**

and 

**==> picture [226 x 29] intentionally omitted <==**

Since 

**==> picture [327 x 47] intentionally omitted <==**

1 using (F.2) with _x_ = ± 2 _n_ + 1[we obtain] 

Appendix F: Stirling’s Formula 

227 

**==> picture [307 x 80] intentionally omitted <==**

from which it follows 

**==> picture [63 x 10] intentionally omitted <==**

Hence _dn_ is decreasing. It follows that the limit of _dn_ exists (finite or infinite). To prove that the limit is finite, we note that 

**==> picture [263 x 75] intentionally omitted <==**

i.e. the sequence 

**==> picture [62 x 22] intentionally omitted <==**

is increasing. Since 

**==> picture [113 x 10] intentionally omitted <==**

and it holds that 

**==> picture [163 x 25] intentionally omitted <==**

we obtain that the limit of _dn_ exists finite since the two sequences _an_ e _dn_ are bounded by each other. 

## **F.2 Proof by Using the Gamma Function** 

Consider the Gamma function given by 

**==> picture [102 x 25] intentionally omitted <==**

where _α >_ 0. It represents a generalization of factorial _n_ , since for all _α >_ 0 it holds that 

Appendix F: Stirling’s Formula 

228 

**==> picture [85 x 9] intentionally omitted <==**

This can be easily verified by integration by parts. If _α_ is a natural number, by iteration we obtain 

**==> picture [63 x 10] intentionally omitted <==**

To prove Stirling’s formula we show the more general result that 

**==> picture [175 x 13] intentionally omitted <==**

We consider logarithm of _φ(x)_ = log _(x[α] e_[−] _[x] )_ = _α_ log _x_ − _x_ . We compute the Taylor expansion of _φ(x)_ at the maximum point _α_ : 

**==> picture [333 x 28] intentionally omitted <==**

where _ξ_ ∈[ _α, x_ ]. In the integral we perform the change of variable 

**==> picture [121 x 22] intentionally omitted <==**

We obtain 

**==> picture [171 x 27] intentionally omitted <==**

where 

**==> picture [226 x 29] intentionally omitted <==**

with _ξ_ ∈[0 _, u_ ]. We divide the integral in three parts: 

**==> picture [225 x 12] intentionally omitted <==**

where _δ >_ 0 s sufficiently small constant. For what concerns _I_ 1 _, I_ 3 we note that _φ(u)_ is a concave function. Hence we obtain that also the function 

**==> picture [87 x 23] intentionally omitted <==**

obtained by _φ_ by adding a constant and by a linear transformation of the underlying variable, is concave. For _u_ ≤− _α[δ]_ we have 

**==> picture [83 x 20] intentionally omitted <==**

Appendix F: Stirling’s Formula 

229 

and for _u_ ≥ _α[δ]_ 

**==> picture [70 x 19] intentionally omitted <==**

By the expansion of _ψ(u)_ with _n_ = 2 we note that for _α_ sufficiently big and _δ <_[1] 6 

**==> picture [297 x 23] intentionally omitted <==**

**==> picture [71 x 24] intentionally omitted <==**

It follows that 

**==> picture [234 x 55] intentionally omitted <==**

We now consider _I_ 2. If we choose _n_ = 3 we obtain 

**==> picture [248 x 26] intentionally omitted <==**

with _ξ_ ∈[0 _, u_ ] ⊂ _I_ 2 and for | _u_ | _< α[δ]_ . It follows that 

**==> picture [315 x 44] intentionally omitted <==**

and hence 

**==> picture [175 x 13] intentionally omitted <==**

## **Appendix G Elements of Analysis** 

In this appendix we recall some definitions and results of analysis in one variable to facilitate the theoretical comprehension and the execution of the exercises. 

## **G.1 Limit of a Sequence** 

Let _(an)n_ ∈ N be a sequence of real numbers. This is called 

1. _convergent_ if 

**==> picture [82 x 14] intentionally omitted <==**

i.e. if for all _ϵ >_ 0 there exists _N_ = _N (ϵ)_ such that for all _n > N_ 

**==> picture [58 x 10] intentionally omitted <==**

2. _divergent_ if 

**==> picture [70 x 14] intentionally omitted <==**

i.e. if for all _M >_ 0 there exists _N_ = _N (M)_ such that for all _n > N_ 

**==> picture [38 x 9] intentionally omitted <==**

or lim _n_ →∞ _an_ = −∞ respectively, i.e. if for all _M >_ 0 there exists _N_ = _N (M)_ such that for all _n > N_ 

**==> picture [38 x 9] intentionally omitted <==**

A sequence may neither be convergent nor divergent. For example, the sequence _an_ = _(_ −1 _)[n]_ oscillates between 1 and −1. 

© Springer International Publishing Switzerland 2016 

231 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

Appendix G: Elements of Analysis 

232 

## **G.2 Limit of Functions** 

A function _f_ : R −→ R has: 

1. _finite limit_ in _x_ if 

**==> picture [92 x 15] intentionally omitted <==**

i.e. if for all _ϵ >_ 0 there exists _δ_ = _δ(ϵ)_ such that for all _y_ with | _y_ − _x_ | _< δ_ 

**==> picture [68 x 9] intentionally omitted <==**

2. _infinite limit_ in _x_ if 

**==> picture [79 x 16] intentionally omitted <==**

i.e. if for all _M >_ 0 there exists _δ_ = _δ(M)_ such that for all _y_ with | _y_ − _x_ | _< δ_ 

**==> picture [47 x 10] intentionally omitted <==**

or lim _y_ → _x f (y)_ = −∞ meaning that, for all _M >_ 0 there exists _δ_ = _δ(M)_ such that for all _y_ with | _y_ − _x_ | _< δ_ 

**==> picture [46 x 10] intentionally omitted <==**

## **G.3 Limits of Special Interest** 

We recall the following limits of special interest: 

1. 

2. ∀ _x_ ∈ R 

**==> picture [94 x 65] intentionally omitted <==**

3. 

**==> picture [90 x 22] intentionally omitted <==**

Appendix G: Elements of Analysis 

233 

## **G.4 Series** 

We recall the following series: 

1. the _geometric_ series 

**==> picture [67 x 29] intentionally omitted <==**

for all | _x_ | _<_ 1; 

2. the series 

**==> picture [93 x 28] intentionally omitted <==**

- for all | _x_ | _<_ 1, which is obtained as derivative of the geometric series; 

- 3. the _exponential_ series 

**==> picture [52 x 29] intentionally omitted <==**

for all _x_ ∈ R. 

## **G.5 Continuity** 

A function is said to be _continuous_ in the point _x_ 0 if 

**==> picture [147 x 17] intentionally omitted <==**

where lim _f (x)_ , lim _f (x)_ are called _left limit_ and _right limit_ respectively. The _x_ → _x_ 0[−] _x_ → _x_ 0[+] left limit is taken over _x < x_ 0, the right limit is taken over _x > x_ 0. 

## **G.6 Table of the Principal Rules of Derivation** 

We summarize the most common derivatives as well as the principal rules of derivation in Table G.1 and in Table G.2, respectively. 

Appendix G: Elements of Analysis 

234 

**Table G.1** Derivatives 

|Function _f (x)_|Derivative _f_ ′_(x)_|
|---|---|
|_xn_|_n xn_−1|
|_ex_|_ex_|
|log _x_|1<br>_x_|
|sin _x_|cos _x_|
|cos _x_|−sin _x_|
|_e_−_x_2<br>2|−_x e_−_x_2<br>2|



**Table G.2** Rules of derivation 

|d<br>d_x_ [_f (x)_+_g(x)_]|_f_ ′_(x)_+_g_′_(x)_|
|---|---|
|d<br>d_x_ [_f (x) g(x)_]|_f_ ′_(x) g(x)_+ _f (x) g_′_(x)_|
|d<br>d_x_<br>~~�~~<br>_f (x)_<br>_g(x)_<br>~~�~~|_f_ ′_(x) g(x)_−_f (x) g_′_(x)_<br>_g_2_(x)_|
|d<br>d_x_ [_f (g(x))_]|_f_ ′_(g(x))_·_g_′_(x)_|



## **G.7 Integrals** 

## 1. **Integration by parts formula** 

**==> picture [230 x 26] intentionally omitted <==**

## 2. **Change of variable** 

**==> picture [116 x 11] intentionally omitted <==**

**==> picture [173 x 28] intentionally omitted <==**

## **Appendix H Bidimensional Integrals** 

In this appendix we recall some notions of analysis in several variables to facilitate the comprehension of the text and the execution of the exercises. 

## **H.1 Areas of Bidimensional Regions** 

Let _A_ be a region of the plane (Fig. H.1). The area of _A_ is given by 

**==> picture [95 x 24] intentionally omitted <==**

This is analogous to the one-dimensional case, where the length of a segment [ _a, b_ ] is given by 

**==> picture [83 x 26] intentionally omitted <==**

## **H.2 Integrals of Functions of Two Variables** 

Let _f_ : R[2] → R and put _z_ = _f (x, y)_ . A function in two variables describes a surface in R[3] of coordinates _(x, y, f (x, y))_ . We want to calculate the volume between the surface described by the function and the plane _xy_ . This volume is given by the double integral 

**==> picture [89 x 23] intentionally omitted <==**

235 

© Springer International Publishing Switzerland 2016 

F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

236 

Appendix H: Bidimensional Integrals 

**Fig. H.1** A region of the plane 

**==> picture [159 x 157] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>O x<br>**----- End of picture text -----**<br>


if _f_ is sufficiently regular (for example, if _f_ is continuous). We can compute a double integral as two nested one-dimensional integrals, i.e. 

**==> picture [283 x 24] intentionally omitted <==**

This result holds for sufficiently regular functions _f_ (for example, if _f_ is continuous) and is known as _Fubini-Tonelli theorem_ . We refer to [11] for further details. 

_Example H.2.1_ Let _A_ = {1 _< x <_ 2 _,_ 3 _< y <_ 4}. We compute the following integral on _A_ . 

**==> picture [176 x 156] intentionally omitted <==**

Appendix H: Bidimensional Integrals 

237 

**Fig. H.2** The region _B_ 

**==> picture [185 x 185] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>B<br>O x<br>**----- End of picture text -----**<br>


_Example H.2.2_ Let _B_ = {0 _< x <_ 1 _, x_ − 1 _< y < x_ + 1}, see Fig. H.2. We calculate the following integral on _B_ . 

**==> picture [188 x 128] intentionally omitted <==**

_Example H.2.3_ To perform a double integral, it is convenient to divide the domain of integration in a suitable way. Consider the example of Fig. H.3, where _D_ = {0 _< y <_ 1 _, y_ − 1 _< x <_ − _y_ + 1}. 

We compute the integral of a function _f (x, y)_ , which is assumed to be sufficiently regular, on _D_ : 

**==> picture [317 x 55] intentionally omitted <==**

Appendix H: Bidimensional Integrals 

238 

**Fig. H.3** 

**==> picture [214 x 149] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>1<br>−1 O 1 x<br>y=x+1 y=−x+1<br>**----- End of picture text -----**<br>


In the first passage the extremes of integration can be found by drawing the parallels to the _x_ -axis and finding the intersections with the border of the domain _D_ . In the second step the integral has been split in two parts and the extremes have been found by drawing the parallels to the _y_ -axis. 

## **H.3 Partial Derivatives with Respect to a Single Variable** 

Let _f_ : R[2] → R, _z_ = _f (x, y)_ . We call _partial derivative_ of _f_ with respect to the variable _x_ and write _[∂] ∂x[f]_[the derivative of] _[f]_[obtained by considering the function as] depending only by the variable _x_ and considering the other variables as parameters. Analogously we can define the partial derivatives of a function with respect to the other variables. 

_Example H.3.1 (Partial derivatives)_ 

**==> picture [228 x 81] intentionally omitted <==**

## **H.4 Change of Variables** 

Let _Ψ_ : R[2] → R[2] , _(x, y)_ = _(Ψ_ 1 _(x, y), Ψ_ 2 _(x, y))_ . We call _Jacobian Jψ_ of the function _ψ_ the matrix 

Appendix H: Bidimensional Integrals 

239 

**==> picture [84 x 43] intentionally omitted <==**

A change of coordinates in R[2] is given by a function 

**==> picture [56 x 10] intentionally omitted <==**

**==> picture [71 x 10] intentionally omitted <==**

with particular regularity properties (diffeomorphismus). To change the variables in an integral, we use then the following rule: 

**==> picture [244 x 25] intentionally omitted <==**

with the help of the following diagram: 

**==> picture [76 x 52] intentionally omitted <==**

_Example H.4.1_ In this example we consider the computation of the normalization constant for the standard normal distribution in 2 dimension. To this purpose we need 

**Fig. H.4** Extremes of integration as _x_ varies 

**==> picture [153 x 137] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>O x<br>**----- End of picture text -----**<br>


Appendix H: Bidimensional Integrals 

240 

**==> picture [323 x 146] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fig. H.5 Extremes of<br>integration as y varies y<br>VW<br>O x<br>**----- End of picture text -----**<br>


to use a change of variable (Figs. H.4 and H.5). Consider 

**==> picture [80 x 20] intentionally omitted <==**

To compute this integral, we use the _polar coordinates_ : 

**==> picture [151 x 37] intentionally omitted <==**

The Jacobian of this transformation is given by 

**==> picture [237 x 41] intentionally omitted <==**

The Jacobian determinant is then 

det _JΨ_ = − _ρ (_ sin[2] _θ_ + cos[2] _θ)_ = − _ρ,_ 

i.e. 

**==> picture [61 x 10] intentionally omitted <==**

Appendix H: Bidimensional Integrals 

241 

It follows that 

**==> picture [207 x 103] intentionally omitted <==**

Hence 

**==> picture [213 x 54] intentionally omitted <==**

Finally 

**==> picture [97 x 25] intentionally omitted <==**

## **References** 

1. de Finetti, B.: Theory of Probability. A Critical Introduction Treatment, vol. 1, 2. Wiley, New York (1974, 1975) 

2. Feller, W.: An Introduction to Probability Theory and Its Applications, vol. 1. Wiley, New York (1957) 

3. Foatà, D., Fuchs, A.: Calcul des probabilités, 2nd edn. Dunod, Paris (1998) 

4. Gnedenko, B.: The Theory of Probability. Gordon and Breach Science Publishers, Amsterdam (1997) 

5. Hogg, R.V., Tanis, E.A.: Probability and Statistical Inference. Prentice Hall, New York (2001) 

6. Jacod, J., Protter, P.: Probability Essentials. Springer, Berlin (2003) 

7. Kleinrock, L.: Queueing Systems 1. Wiley, New York (1975) 

8. Kleinrock, L., Gail, R.: Queueing Systems: Problems and Solutions. Wiley, New York (1996) 

9. Lee, P.M.: Bayesian Statistics: An Introduction. Edward Arnold, London (1994) 

10. Lindley, D.V.: Introduction to Probability and Statistics, vol. 1, 2. Cambridge University Press, New York (1965) 

11. Munkres, J.R.: Analysis On Manifolds. Advanced Books Classics. Westview Press, Boulder (1997) 

12. Ross, S.M.: Introduction to Probability Models. Elsevier, New York (2010) 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

243 

## **Index** 

## **A** 

a posteriori, 106 conditional, 104 joint probability, 58 marginal probability, 59 Derivative, 234 Discrete distribution, 27 Dispositions, 213 simple, 214 Distribution a priori, 106 beta, 62 Cauchy, 55 _χ_[2] , 54 exponential, 48 gamma, 52 Gaussian _n_ -dimensional, 66 initial, 81 normal, 50 stationary, 96 Student, 63 Double integral, 235 

Absolutely continuous distribution, 44 Absorbing boundary conditions, 82 Area, 235 

## **B** 

Bayes’ formula, 16 Bernoulli scheme, 27 Bet, 8 Binomial distribution, 28 Bounded, 3 

## **C** 

Change of variables, 239 Client, 89 Coefficient binomial, 213 multinomial, 215 Coherence, 8 Combinations, 215 Complementary, 5 Conditional probability, 14 Confidence intervals, 111 region, 111 Constituent, 6 Continuity, 233 Convergence for sequences of cumulative distribution functions, 73 Covariance, 22 Cumulative distribution function, 43 

## **E** 

Equations Chapman-Kolmogorov, 91 Kolmogorov forward, 91 Event, 5 Exhaustivity, 6 Expectation, 8 

## **F** 

Formula of composite expectation, 15 Stirling’s, 225 Function 245 

## **D** 

Density 

© Springer International Publishing Switzerland 2016 F. Biagini and M. Campanino, _Elements of Probability and Statistics_ , UNITEXT - La Matematica per il 3+2 98, DOI 10.1007/978-3-319-07254-8 

246 

Index 

joint cumulative distribution, 57 marginal cumulative distribution, 58 

## **G** 

Generating function, 39 Geometric distribution, 29 

## **H** 

Homogeneous Markov chain, 81 Hypergeometric distribution, 31 

## **I** 

## **P** 

Partial derivatives, 238 Partition, 6 Penalty, 8 Permutations, 214 Pluri-events, 33 Poisson distribution, 30 Polar coordinates, 240 Positively correlated, 22 Possible values, 3 Precision, 108 Process Poisson, 91 stochastic, 89 

Incompatibility, 6 

## **J** 

**Q** Queueing system, 89 

Jacobian, 238 Joint distribution, 35 

## **R** 

## **L** 

Law of large numbers, 25 Likelihood factor, 108 Limit, 231 Linearity, 8 Little’s formula, 101 Logical product, 5 sum, 5 Logically dependent event, 7 independent event, 7 semidependent event, 7 Lower bounded, 3 

Random number, 3 vector, 35 walk, 82 

## **S** 

Series, 233 Server, 89 Service times, 89 Simple combinations, 214 State space, 81 Stationary regime, 100 Statistical induction, 104 inference, 104 Successes, 28 

## **M** 

Marginal distribution, 35 Memoryless, 30 Monotonicity, 8 Multinomial distribution, 33 

## **T** 

Theorem De Moivre-Laplace, 77 Transition probability matrix, 81 

## **N** 

Negatively correlated, 22 Non-correlated, 22 

## **U** 

Uniform distribution, 46 Upper bounded, 3 

