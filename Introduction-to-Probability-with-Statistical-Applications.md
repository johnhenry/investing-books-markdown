g 

## Geza Schay 

Introduction to Probability with Statistical Applications A il Ny 

Lee) Be) A < ~~>~~ Cc op) m BS) 

## G´eza Schay 

Introduction to Probability with Statistical Applications 

Birkh¨auser Boston _[•]_ Basel _[•]_ Berlin 

G´eza Schay University of Massachusetts Boston Department of Mathematics Boston, MA 02125 U.S.A. gs@math.umb.edu 

Cover design by Mary Burgess. 

Mathematics Subject Classification (2000): 60-01, 62-01 

**Library of Congress Control Number:** 2007930422 

ISBN-13: 978-0-8176-4497-0 e-ISBN-13: 978-0-8176-4591-5 

Printed on acid-free paper. 

_⃝_ c 2007, Birkh¨auser Boston 

All rights reserved. This work may not be translated or copied in whole or in part without the written permission of the publisher (Birkh¨auser Boston, c/o Springer Science+Business Media LLC, 233 Spring Street, New York, NY 10013, USA), except for brief excerpts in connection with reviews or scholarly analysis. Use in connection with any form of information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed is forbidden. 

The use in this publication of trade names, trademarks, service marks and similar terms, even if they are not identified as such, is not to be taken as an expression of opinion as to whether or not they are subject to proprietary rights. 

9 8 7 6 5 4 3 2 1 

_www.birkhauser.com_ 

(TXQ/EB) 

## **Preface** 

This book provides a calculus-based introduction to probability and statistics. It contains enough material for two semesters but, with judicious selection, it can be used as a textbook for a one-semester course, either in probability and statistics or in probability alone. 

Each section contains many examples and exercises and, in the statistical sections, examples taken from current research journals. 

The discussion is rigorous, with carefully motivated definitions, theorems and proofs, but aimed for an audience, such as computer science students, whose mathematical background is not very strong and who do not need the detail and mathematical depth of similar books written for mathematics or statistics majors. 

The use of linear algebra is avoided and the use of multivariable calculus is minimized as much as possible. The few concepts from the latter, like double integrals, that were unavoidable, are explained in an informal manner, but triple or higher integrals are not used. The reader may find a few brief references to other more advanced concepts, but they can safely be ignored. 

## **Some distinctive features** 

In Chapter 1, events are defined (following Kemeny and Snell, _Finite Mathematics_ ) as truth-sets of statements. Venn diagrams are presented with numbered rather than shaded regions, making references to those regions much easier. 

In Chapter 2, combinatorial principles involving all four arithmetic operations are mentioned, not just multiplication as in most books. Tree diagrams are emphasized. The oft-repeated mistake of presenting a limited version of the multiplication principle, in which the selections are from the same set in every stage, and which makes it unsuitable for counting permutations, is avoided. 

In Chapter 3, the axioms of probabilities are motivated by a brief discussion of relative frequency and, in the interest of correctness, measure-theoretical concepts are mentioned, though not explained. 

In the combinatorial calculation of probabilities, evaluations with both ordered and unordered selections are given where possible. 

vi Preface 

de M´er´e’s first paradox is carefully explained (in contrast to many books where it is mishandled). 

Independence is defined before conditioning and is returned to in the context of conditional probabilities. Both concepts are illustrated by simple examples before stating the general definitions and more elaborate and interesting applications. Among the latter are a simple version of the gambler’s ruin problem and Laplace’s rule of succession as he applied it to computing the chances of the sun’s rising the next day. 

In Chapter 4, random variables are defined as functions on a sample space, and first, discrete ones are discussed through several examples, including the basic, named varieties. 

The relationship between probability functions and distribution functions is stressed, and the properties of the latter are stated in a theorem, whose proof is relegated though to exercises with hints. 

Histograms for probability functions are introduced as a vehicle for transitioning to density functions in the continuous case. The uniform and the exponential distribution are introduced next. 

A section is then devoted to obtaining the distributions of functions of random variables, with several theorems of increasing complexity and nine detailed examples. 

The next section deals with joint distributions, especially in two dimensions. The uniform distribution on various regions is explored and some simple double integrals are explained and evaluated. The notation _f (x, y)_ is used for the joint p.f. or density and _f X (x)_ and _fY (y)_ for the marginals. This notation may be somewhat clumsy, but is much easier to remember than using different letters for the three functions, as is done in many books. 

Section 4.5 deals with independence of random variables, mainly in two dimensions. Several theorems are given and some geometric examples are discussed. 

In the last section of the chapter, conditional distributions are treated, both for discrete and continuous random variables. Again, the notation _f X_ | _Y (x, y)_ is preferred over others that are widely used but less transparent. 

In Chapter 5, expectation and its ramifications are discussed. The St. Petersburg paradox is explained in more detail than in most books, and the gambler’s ruin problem is revisited using generating functions. 

In the section on covariance and correlation, following the basic material, the Schwarz inequality is proved and the regression line in scatter plots is discussed. 

In the last section of the chapter, medians and quantiles are discussed. 

In Chapter 6, the first section deals with the Poisson distribution and the Poisson process. The latter is not deduced from basic principles, because that would not be of interest to the intended audience, but is defined just by the distribution formula. Its various properties are derived though. 

In Section 6.2, the normal distribution is discussed in detail, with proofs for its basic properties. 

In the next section, the deMoivre–Laplace limit theorem is proved, and then used to prove the continuity correction to the normal approximation of the binomial, fol- 

Preface vii 

lowed by two examples, one of them in a statistical setting. An outline of Lindeberg’s proof of the central limit theorem is given, followed by a couple of statistical examples of its use. 

In Section 6.4, the negative binomial, the gamma and beta random variables are introduced in a standard manner. 

The last section of the chapter treats the bivariate normal distribution in a novel manner, which is rigorous, yet simple and avoids complicated integrals and linear algebra. Multivariate normal distributions are just briefly described. 

Chapter 7 deals with basic statistical issues. Section 7.1 begins with the method of maximum likelihood, which is then used to derive estimators in various settings. The method of moments for constructing estimators is also discussed. Confidence intervals for means of normal distributions are also introduced here. 

Section 7.2 introduces the concepts of hypothesis testing, and is then continued in the next section with a discussion of the power function. 

In Section 7.4, the special statistical methods for normal populations are treated. The proof of the independence of the sample mean and variance, and of the distribution of the sample variance is in part original. It was devised to avoid methods of linear algebra. Sections 7.5, 7.6 and 7.7 describe chi-square tests, two-sample tests and Kolmogorov–Smirnov tests. 

G´eza Schay University of Massachusetts, Boston May 2007 

## **Contents** 

|**Preface**.|**Preface**.|. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|v|
|---|---|---|---|
|**Introduction** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|||1|
|**1**|**The**|**Algebra of Events** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|3|
||1.1|Sample Spaces, Statements, Events . . . . . . . . . . . . . . . . . . . . . . . . . . . .|3|
||1.2|Operations with Sets . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|7|
||1.3|Relationships between Compound Statements and Events . . . . . . . . .|11|
|**2**|**Combinatorial Problems**. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||15|
||2.1|The Addition Principle . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|15|
||2.2|Tree Diagrams and the Multiplication Principle . . . . . . . . . . . . . . . . .|18|
||2.3|Permutations and Combinations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|23|
||2.4|Some Properties of Binomial Coeffcients and the Binomial Theorem|27|
||2.5|Permutations with Repetitions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|32|
|**3**|**Probabilities**. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||37|
||3.1|Relative Frequency and the Axioms of Probabilities . . . . . . . . . . . . . .|37|
||3.2|Probability Assignments by Combinatorial Methods . . . . . . . . . . . . .|42|
||3.3|Independence . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|48|
||3.4|Conditional Probabilities . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|54|
||3.5|The Theorem of Total Probability and the Theorem of Bayes . . . . . .|60|
|**4**|**Random Variables** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||71|
||4.1|Probability Functions and Distribution Functions . . . . . . . . . . . . . . . .|71|
||4.2|Continuous Random Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|80|
||4.3|Functions of Random Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|87|
||4.4|Joint Distributions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|96|
||4.5|Independence of Random Variables . . . . . . . . . . . . . . . . . . . . . . . . . . .|106|
||4.6|Conditional Distributions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|117|



|x|Contents|Contents|
|---|---|---|
|**5**|**Expectation, Variance, Moments**. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 127||
||5.1|Expected Value . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 127|
||5.2|Variance and Standard Deviation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140|
||5.3|Moments and Generating Functions . . . . . . . . . . . . . . . . . . . . . . . . . . . 149|
||5.4|Covariance and Correlation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 156|
||5.5|Conditional Expectation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 163|
||5.6|Median and Quantiles . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 169|
|**6**|**Some Special Distributions** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 177||
||6.1|Poisson Random Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 177|
||6.2|Normal Random Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 185|
||6.3|The Central Limit Theorem . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 193|
||6.4|Negative Binomial, Gamma and Beta Random Variables . . . . . . . . . . 201|
||6.5|Multivariate Normal Random Variables . . . . . . . . . . . . . . . . . . . . . . . . 211|
|**7**|**The Elements of Mathematical Statistics**. . . . . . . . . . . . . . . . . . . . . . . . . . 221||
||7.1|Estimation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 221|
||7.2|Testing Hypotheses . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 231|
||7.3|The Power Function of a Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 239|
||7.4|Sampling from Normally Distributed Populations. . . . . . . . . . . . . . . . 244|
||7.5|Chi-Square Tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 253|
||7.6|Two-Sample Tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 263|
||7.7|Kolmogorov–Smirnov Tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 271|
|**Appendix**||**I: Tables** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 277|
|**Appendix**||**II: Answers and Hints for Selected Odd-Numbered Exercises** . . 283|
|**References**. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 307|||
|**Index** . . .||. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 309|



## **Introduction** 

Probability theory is a branch of mathematics that deals with repetitive events whose occurrence or nonoccurrence is subject to chance variation. Statistics is a related scientific discipline concerned with the gathering, representation and interpretation of data, and with methods for drawing inferences from them. 

While the preceding statements are necessarily quite vague at this point, their meaning will be made precise and elaborated in the text. Here we shed some light on them by a few examples. 

Suppose we toss a coin, and observe whether it lands head ( _H_ ) or tail ( _T_ ) up. While the outcome may or may not be completely determined by the laws of physics and the conditions of the toss (such as the initial position of the coin in the tosser’s hand, the kind of flick given to the coin, the wind, the properties of the surface on which the coin lands, etc.), and since these conditions are usually not known anyway, we cannot be sure on which side the coin will fall. We usually assign the number 1/2 as the probability of either result. This can be interpreted and justified in several ways. First, it is a convention that we take the numbers from 0 to 1 as probability values, and the total probability for all the outcomes of an experiment to be 1. (We could use any other scale instead. For instance, when probabilities are expressed as percentages, we use the numbers from 0 to 100, and when we speak of odds we use a scale from 0 to infinity.) Hence, the essential part of the probability assignment 1/2 to both _H_ and _T_ is the equality of the probabilities of the two outcomes. Some people have explained this equality by a “principle of insufficient reason,” that is, that the two probabilities should be equal because we have no reason to favor one outcome over the other, especially in view of the symmetrical shape of the coin. This reasoning does not stand up well in more complicated experiments. For instance in the eighteenth century several eminent mathematicians believed that in the tossing of two coins there are three equally likely outcomes, _HH_ , _HT_ , and _TT_ , each of which should have probability 1/3. It was only through experimentation that people observed that when one coin shows _H_ and the other _T_ , then it makes a difference which coin shows which outcome, that is, that the four outcomes, _HH_ , _HT_ , _TH_ , and _T T_ , each show up about one fourth of the time, and so each should be assigned probability 1/4. It is interesting to note, however, that in modern physics, for elementary particles exactly 

2 Introduction 

the opposite situation holds, that is, they are very strangely indistinguishable from each other. Also, the laws of quantum theory directly give _probabilities_ for the outcomes of measurements of various physical quantities, unlike the laws of classical physics, which predict the outcomes themselves. 

The coin tossing examples above illustrate the generally accepted form of the frequency interpretation of probabilities: we assign probability values to the possible outcomes of an experiment so as to reflect the _proportions_ of the occurrence of each outcome in a large number of repetitions of the experiment. Due to this frequency interpretation, probability assignments and computations must follow certain simple rules, which are taken as axioms of the theory. The commonly used form of probability theory, which we present here, is based on this axiomatic approach. (There exist other approaches and interpretations of probability, but we will not discuss these here. They are mostly incomplete and unsettled.) In this theory we are not concerned with the justification of probability assignments. We make them in some manner that corresponds to our experience, and we use probability theory only to compute other probabilities and related quantities. On the other hand, in the theory of statistics we are very much concerned, among other things, with the determination of probabilities from repetitions of experiments. 

An example of the kind of problem probability theory can answer is the following: Suppose we have a fair coin, that is, one that has probability 1/2 for showing _H_ and 1/2 for _T_ , and we toss it many times. I have 10 dollars and bet one dollar on each toss, playing against an infinitely rich adversary. What is the probability that I would lose all of my money within, say, 20 tosses? (About 0 _._ 026.) Or, to ask for a quantity that is not a probability: For how many tosses can I expect my $10 to last? (Infinitely many.) Similarly: How long can we expect a waiting line to grow, whether it involves people in a store or data in a computer? How long can a typical customer expect to wait? 

Examples of the kinds of problems that statistical theory can answer are the following: Suppose I am playing the above game with a coin supplied by my opponent, and I suspect that he has doctored it, that is, the probabilities of _H_ and _T_ are not equal. How many times do we have to toss to find out with reasonable certainty whether the coin is fair or unfair? What are reasonable assignments of the probabilities of _H_ and _T_ ? Or in a different context: How many people need to be sampled in a preelection poll to predict the outcome with a certain degree of confidence? (Surprisingly, a sample of a few hundred people is usually enough, even though the election may involve millions.) How much confidence can we have in the effectiveness of a drug tested on a certain number of people? How do we conduct such tests? 

Probability theory originated in the sixteenth century in problems of gambling, and even today most people encounter it, if at all, only in that context. In this book we too shall frequently use gambling problems as illustrations, because of their rich history and because they can generally be described more simply than most other types of problems. Nevertheless we shall not lose sight of the fact that probability and statistics are used in many fields, such as insurance, public opinion polls, medical experiments, computer science, etc., and we shall present a wide-ranging set of real life applications as well. 

**1** 

## **The Algebra of Events** 

## **1.1 Sample Spaces, Statements, Events** 

Before discussing probabilities, we must discuss the kinds of events whose probabilities we want to consider, make their meaning precise, and study various operations with them. 

The events to be considered can be described by such statements as “a toss of a given coin results in head,” “a card drawn at random from a regular 52 card deck is an Ace,” or “this book is green.” 

What are the common characteristics of these examples? 

First, associated with each statement there is a set _S_ of possibilities, or possible outcomes. 

_Example 1.1.1 (Tossing a Coin)._ For a coin toss, _S_ may be taken to consist of two possible outcomes, which we may abbreviate as _H_ and _T_ for head and tail. We say that _H_ and _T_ are the members, elements or points of _S_ , and write[1] _S_ = { _H, T_ }. Another choice might be _S_ = { _HH, HT, TH, TT_ }, where we toss two coins, but ignore one of them. In this case, for instance, the outcome “the first coin shows _H_ ” is represented by the set { _HH, HT_ }, that is, this statement is true if we obtain _HH_ or _HT_ and false if we obtain _TH_ or _TT_ . 

_Example 1.1.2 (Drawing a Card)._ For the drawing of a card from a 52 card deck, we can see a wide range of choices for _S_ , depending on how much detail we want for the description of the possible outcomes. Thus, we may take _S_ to be the set { _A, A_ }, where _A_ stands for Ace and _A_ for non-Ace. Or we may take _S_ to be a set of 52 elements, each corresponding to the choice of a different card. Another choice might be _S_ = { _S, H, D, C_ }, where the letters stand for the suit of the card: spade, heart, diamond, club. _Not every statement about drawing a card can be represented in every one of these sample spaces_ . For example, the statement “an Ace is drawn” cannot be 

> 1 Recall that the usual notation for a set is a list of its members between braces, with the members separated by commas. More about this in the next section. 

4 1 The Algebra of Events 

represented in the last sample space, but it corresponds to the simple set { _A_ } in the sample space { _A, A_ }. 

_Example 1.1.3 (Color of a Book)._ In this example _S_ may be taken as the set { _G, G_ }, where _G_ stands for green, and _G_ for not green. Or _S_ may be the set { _G, R, B, O_ }, where the letters stand for green, red, blue, and other. Another choice for _S_ may be { _LG, DG_ , _G_ }, where the letters stand for light green, dark green, and not green. 

_Example 1.1.4 (Tossing a Coin Until an H is Obtained)._ If we toss a coin until an _H_ is obtained, we cannot say in advance how many tosses will be required, and so the the natural sample space is _S_ = { _H, TH, TTH, TTTH, . . ._ }, an infinite set. We can use, of course, many other sample spaces as well, for instance, we may be interested only in whether we had to toss the coin more than twice or not, in which case _S_ = {1 or 2, more than 2} is adequate. 

_Example 1.1.5 (Selecting a Number from an Interval)._ Sometimes, we need an uncountable set for a sample space. For instance, if the experiment consists of choosing a random number between 0 and 1, we may use _S_ = { _x_ : 0 _< x <_ 1}. 

As can be seen from these examples, many choices for _S_ are possible in each case. In fact, infinitely many. This may seem confusing, but we must put every statement into some context, and while we have a choice over the context, we must make it definite; that is, we must specify a single set _S_ whenever we want to assign probabilities. It would be very difficult to speak of the probability of an event if we did not know the alternatives. 

The set _S_ that consists of all the possible outcomes of an experiment is called the _universal set_ or the _sample space_ of the experiment. (The word “universal” refers to the fact that _S_ is the largest set we want to consider in connection with the experiment; “sample” refers to the fact that in many applications the outcomes are statistical samples; and the word “space” is used in mathematics for certain types of sets.) The members of _S_ are called the _possible outcomes_ of the experiment or the ( _sample_ ) _points_ or _elements_ of _S_ . 

The second common characteristic of the examples is that the statements are expressed as declarative sentences, which are true _(t)_ for some of the possible outcomes and false _( f )_ for the others. For any given sample space we do not want to consider statements whose truth or falsehood cannot be determined for each possible outcome, or conversely, once a statement is given, we must choose our sample space so that the statement will be _t_ or _f_ for each point. 

For instance, the statement _p_ = “an Ace is drawn” is _t_ for _A_ and _f_ for _A_ , if the first sample space of Example 1.1.2 is used. If we choose the more detailed sample space of 52 elements, then _p_ is _t_ for the four sample points _AS, AH, AD_ , and _AC_ (these stand for the drawings of the Ace of spades, hearts, diamonds, and clubs, respectively), and _p_ is _f_ for the other 48 possible outcomes. On the other hand, the sample space {black, red} is not suitable if we want to consider this statement, since we cannot determine whether _p_ is true or false if all we know is whether the card drawn is black or red. 

5 

1.1 Sample Spaces, Statements, Events 

All this can be summarized as follows: 

We consider experiments that are described by 

1. The sample space, i.e., the set of possible outcomes, 

2. A statement or several statements, which are true for certain outcomes in _S_ and false for others. Such a statement is in effect a function from the set _S_ to the two-element set { _t, f_ }, that is, an assignment of _t_ to the outcomes for which the given statement is true and _f_ to the outcomes for which the statement is false. 

Any performance of such an experiment results in one and only one point of _S_ . Once the experiment has been performed, we can determine whether any given statements are _t_ or _f_ for this point. Thus, given _S_ , the experiment we consider consists of selecting one point of the set _S_ , and _we perform it only once_ . If we want to model repetitions, then we make a single selection from a new sample space whose points represent the possible outcomes of the repetitions. For example, to model two tosses of a coin, we may use the sample space _S_ = { _HH, HT, TH, TT_ } where the experiment consists of selecting exactly one of the four points _HH_ , _HT_ , _TH_ , or _TT_ , and we do this selection only once. 

The set of sample points for which a statement _p_ is _t_ is called the _truth-set_ of _p_ , or the _event_ described by, or corresponding to, _p_ . For example, the event corresponding to the statement _p_ = “an Ace is drawn” is the set _P_ = { _AS, AH, AD, AC_ } if the 52 element sample space is used. Thus, we use the word “event” to describe a subset[2] of the sample space. Actually, if _S_ is a finite set, then we consider every subset of _S_ to be an event. (If _S_ is infinite, some subsets may have to be excluded.) For example, if _S_ = { _LG, DG, G_ } is the sample space for the color of a book, then the event _P_ = { _LG, DG_ } corresponds to the statement _p_ = “the book is green,” and the event _Q_ = { _DG, G_ } corresponds to _q_ = “the book is dark green or not green” = “the book is not light green.” Incidentally, this example also shows that a statement can usually be phrased in several equivalent forms. 

We say that an event _P_ occurs, if in a performance of the experiment the statement _p_ corresponding to _P_ turns out to be true. 

**Warning:** As can be seen from the preceding discussion, when we make a statement such as _p_ = “a card drawn is an Ace,” we do not imply that this is necessarily true, as is generally meant for statements in ordinary usage. Also, we must carefully distinguish the statement _p_ from the statement _q_ = “ _p_ is true.” In fact, even the latter statement may be false. Furthermore, we could have an infinite hierarchy of different “ “ statements based on this _p_ . The next two would be: _r_ = _q_ is true” and _s_ = _r_ is true.” 

In closing this section, let us mention that the events that consist of a single sample point are called _elementary events_ or _simple events_ . For instance { _LG_ } _,_ { _DG_ } _,_ { _G_ } are the elementary events in the sample space { _LG, DG, G_ }. (The point _LG_ and the set { _LG_ } are conceptually distinct, somewhat as the person who is the president is conceptually different from his role as president. More on this in the next section.) 

> 2 Recall that a set _A_ is said to be a subset of a set _B_ if every element of _A_ is also an element of _B_ . 

6 1 The Algebra of Events 

## **Exercises** 

**Exercise 1.1.1.** A coin is tossed twice. A sample space _S_ can be described in an obvious manner as { _HH, HT, TH, TT_ }. 

- (a) What are the sample points and the elementary events of this _S_ ? 

- (b) What is the event that corresponds to the statement “at least one tail is obtained”? 

- (c) What event corresponds to “at most one tail is obtained”? 

**Exercise 1.1.2.** A coin is tossed three times. Consider the sample space _S_ = { _HHH_ , _HHT_ , _HTH_ , _HTT_ , _THH_ , _THT_ , _TTH_ , _TTT_ } for this experiment. 

- (a) Is this _S_ suitable to describe two tosses of a coin instead of the _S_ in Exercise 1.1.1? Explain! 

- (b) What events correspond in this _S_ to the statements 

   - _x_ = “at least one head is obtained,” 

   - _y_ = “at least one head is obtained in the first two tosses,” 

   - _z_ = “exactly one head is obtained”? 

- **Exercise 1.1.3.** (a) List four different sample spaces to describe three tosses of a coin. 

- (b) For each of your sample spaces in part (a) give the event corresponding to the statement “at most one tail is obtained,” if possible. 

- (c) Is it possible to find an event corresponding to the above statement in every conceivable sample space for the tossing of three coins? Explain! 

**Exercise 1.1.4.** Describe three different sample spaces for the drawing of a card from a 52-card deck other than the ones mentioned in the text. 

**Exercise 1.1.5.** In the 52-element sample space for the drawing of a card 

- (a) Give the events corresponding to the statements _p_ = “an Ace or a red King is drawn,” and _q_ = “the card drawn is neither red, nor odd, nor a face card;”[3] 

- (b) Give statements corresponding to the events 

**==> picture [103 x 9] intentionally omitted <==**

and 

**==> picture [202 x 9] intentionally omitted <==**

(In each symbol the first letter or number denotes the rank of the card, and the last letter its suit.) 

**Exercise 1.1.6.** Three people are asked on a news show before an election whether they prefer candidate _A_ or _B_ , or have no preference. Give two sample spaces for the possible answers. 

**Exercise 1.1.7.** The birth dates of a class of 20 students are recorded. Describe three sample spaces for the possible birthday of one of these students chosen at random. 

- 3 The face cards are J, Q, K. 

1.2 Operations with Sets 

7 

## **1.2 Operations with Sets** 

Before turning to a further examination of the relationships between statements and events, let us review the fundamentals of the algebra of sets. 

As mentioned before, a common way of describing a set is by listing its members between braces. For example { _a, b, c_ } is the set consisting of the three letters _a, b_ , and _c_ . The order in which the members are listed is immaterial, and so is any possible repetition in the list. Thus { _a, b, c_ }, { _b, c, a_ } and { _a, b, b, c, a_ } each represent the same set. Two sets are said to be equal if they have exactly the same members. Thus { _a, b, c_ } = { _a, b, b, c, a_ }. 

Sometimes we just give a name to a set, and refer to it by name. For example, we may call the above set _A_ . 

We use the symbol ∈ to denote membership in a set. Thus _a_ ∈ _A_ means that _a_ is an element of _A_ or _a_ belongs to _A_ . Similarly _d_ ∈ _/ A_ means that _d_ is not a member of _A_ . 

Another common method of describing a set is that of using a descriptive statement, as in the following examples: Say _S_ is the 52-element set that describes the drawing of a card. Then the set { _AS, AH, AD, AC_ } can also be written as { _x_ | _x_ ∈ _S, x_ is an Ace} or as { _x_ : _x_ ∈ _S, x_ is an Ace}. We read these expressions as “the set of _x_ ’s such that _x_ belongs to _S_ and _x_ is an Ace.” Also, if the context is clear, we just write this set as { _x_ is an Ace}. 

Similarly, { _x_ | 2 _< x <_ 3} = { _x_ : 2 _< x <_ 3} = {2 _< x <_ 3} each denote the set of all real numbers strictly between 2 and 3. (This example also shows the real necessity of such a notation, since it would be impossible to list the infinitely many numbers between 2 and 3.) 

We say that a set _A_ is a _subset_ of a set _B_ if every element of _A_ is also an element of _B_ , and denote this relation by _A_ ⊂ _B_ . For instance, { _a, b_ } ⊂{ _a, b, c_ }. We may also read _A_ ⊂ _B_ as “ _A_ is _contained_ in _B_ .” Notice, that by this definition every set is a subset of itself, too. Thus { _a, b, c_ } ⊂{ _a, b, c_ }. While this usage may seem strange, it is just a convention, which one often finds useful in avoiding a discussion of “proper” subsets and the whole of a set, separately. The notation _A_ ⊂ _B_ can also be turned around and written as _B_ ⊃ _A_ , and read as “ _B_ is a _superset_ of _A_ .” 

Given two sets _A_ and _B_ , a new set, called the _intersection_ of _A_ and _B_ , is defined as the set consisting of all the members common to both _A_ and _B_ , and is denoted by _A_ ∩ _B_ or by _AB_ . The name “intersection” comes from the case in which _A_ and _B_ are sets of points in the plane. In Figure 1.1, for instance, _A_ and _B_ are the sets of points inside the two circles, and _AB_ is the set of points of the region labeled I. 

Another example: { _a, b, c, d_ } ∩{ _b, c, e_ } = { _b, c_ }. See Figure 1.2. 

For any two sets _A_ and _B_ , another useful set, called the _union_ of _A_ and _B_ , is defined as the set whose members are all the members of _A_ and _B_ taken together, and is denoted by _A_ ∪ _B_ . Thus, in Figure 1.1 the regions I, II, and III together make up _A_ ∪ _B_ . 

Also, { _a, b, c, d_ }∪{ _b, c, e_ } = { _a, b, c, d, e_ }. A diagram can illustrate this relation too, as shown in Figure 1.2. Here the circles and other regions do not represent sets 

1 The Algebra of Events 

8 

**==> picture [151 x 92] intentionally omitted <==**

**Fig. 1.1.** 

of points of the plane, but the sets of letters inscribed into them. Such diagrams are called _Venn diagrams_ . 

A third important operation is _subtraction_ of sets: _A_ − _B_ denotes the set of those points of _A_ that do not belong to _B_ . Thus in Figure 1.1, _A_ − _B_ is region II, and _B_ − _A_ is region III. 

If we subtract a set _A_ from the universal set _S_ , that is, consider _S_ − _A_ , the result is called the _complement_ of _A_ , and we denote it by _A_ . (There is no standard notation for this operation, some books use ∼ _A, A_[˜] _, A_[′] or _A[c]_ instead.) In Figure 1.1, _A_ consists of the regions III and IV, and _B_ of II and IV. 

Using both intersection and complement, we can represent each of the regions in Figure 1.1 in a very nice symmetrical manner as 

**==> picture [230 x 10] intentionally omitted <==**

Also, we see that _A_ − _B_ = _A_ ∩ _B_ and _B_ − _A_ = _B_ ∩ _A_ . 

Here we end the list of set-operations but, in order to make these operations possible for all sets, we need to introduce a new set, the so-called _empty set_ . The role of this set is similar to that of the number zero in operations with numbers: Instead of saying that we cannot subtract a number from itself, we say that the result of such a subtraction is zero. Similarly, if we form _A_ − _A_ for any set _A_ , we say that the result is the set with no elements, which we call the empty set, and denote by ∅. We obtain 

**==> picture [151 x 102] intentionally omitted <==**

**----- Start of picture text -----**<br>
S<br>A B<br>a b<br>e<br>d c<br>**----- End of picture text -----**<br>


**Fig. 1.2.** 

1.2 Operations with Sets 

9 

**==> picture [152 x 100] intentionally omitted <==**

**Fig. 1.3.** 

∅ in some other cases too: If _A_ is contained in _B_ , that is, _A_ ⊂ _B_ , then _A_ − _B_ = ∅. Also, if _A_ and _B_ have no common element, then _A_ ∩ _B_ = ∅. In view of this relation, ∅ is said to be a subset of any set _A_ , that is, we extend the definition of ⊂ to include ∅⊂ _A_ , for any _A_ . 

**Warning:** the empty set must not be confused with the number zero. While ∅ is a _set_ , 0 is a number, and they are conceptually distinct from each other. (The empty set can also be used to illuminate the mentioned distinction between a one-member set and its single member: {∅} is a set with one element; and the one element is ∅, a set with no element.) 

## **Exercises** 

**Exercise 1.2.1.** Use alternative notations to describe the following sets: 

- (a) The set of odd numbers between 0 and 10, 

- (b) {2, 4, 6, 8, 10}, 

- (c) the set of black face cards in a regular deck, 

- (d) { _x_ : −3 ≤ _x_ ≤ 3 and _x_[2] = 1 _,_ 4, or 9}, 

- (e) the set of all real numbers strictly between −1 and +1. 

**Exercise 1.2.2.** Referring to the Venn diagram in Figure 1.3, identify, by numbers, the regions corresponding to 

- (a) _(A_ ∪ _B)_ ∩ _C_ , 

- (b) _A_ ∩ _(B_ ∩ _C)_ , 

- (c) _A_ ∩ _(B_ ∩ _C)_ , (The complement of the set in (b).) 

- (d) _(A_ ∪ _B)_ ∪ _C_ , 

- (e) _A_ ∩ _(B_ ∩ _C)_ , 

- (f) _(A_ ∩ _B)_ ∩ _C_ , 

- (g) _A_ − _(B_ ∩ _C)_ . 

**Exercise 1.2.3.** List all the subsets of { _a, b, c_ }. (There are eight.) 

10 1 The Algebra of Events 

**Exercise 1.2.4.** Referring to Figure 1.1, show, by listing the regions corresponding to both sides of the equations, that 

(a) _A_ ∪ _B_ = _A_ ∩ _B_ , and 

(b) _A_ ∩ _B_ = _A_ ∪ _B_ , 

(These are called deMorgan’s Laws.) 

**Exercise 1.2.5.** The intersection of several sets _A, B, C, . . . , Z_ is defined as the set of points that belong to each, and is denoted by _A_ ∩ _B_ ∩ _C_ ∩· · · ∩ _Z_ . Show using Figure 1.3 that _A_ ∩ _B_ ∩ _C_ = _(A_ ∩ _B)_ ∩ _C_ = _A_ ∩ _(B_ ∩ _C)_ = _B_ ∩ _(A_ ∩ _C)_ , and so the parentheses are superfluous in such expressions. 

**Exercise 1.2.6.** (a) How would you define the union of several sets? 

(b) Show using Figure 1.3 that 

_A_ ∪ _B_ ∪ _C_ = _A_ ∪ _(B_ ∪ _C)_ = _(A_ ∪ _B)_ ∪ _C_ = _(A_ ∪ _C)_ ∪ _B._ 

**Exercise 1.2.7.** Show using Figure 1.3 that in general 

(a) _A_ ∩ _(B_ ∪ _C)_ ̸= _(A_ ∩ _B)_ ∪ _C_ , but 

(b) _A_ ∩ _(B_ ∪ _C)_ = _(A_ ∩ _B)_ ∪ _(A_ ∩ _C)_ , and 

(c) _(A_ ∩ _B)_ ∪ _C_ = _(A_ ∪ _C)_ ∩ _(B_ ∪ _C)_ . 

**Exercise 1.2.8.** Referring to Figure 1.3, express the following regions by using _A, B, C_ and unions, intersections and complements: 

(a) {8}, 

(b) {3}, 

- (c) {1, 4, 5}, 

(d) {1, 4, 5, 8}, 

(e) {2, 6}, 

(f) {2, 6, 7}. 

**Exercise 1.2.9.** If _A_ ∩ _B_ = ∅, what are _A_ ∩ _B_ and _A_ ∪ _B_ ? Illustrate by a Venn diagram. 

**Exercise 1.2.10.** We have _A_ = _B_ if and only if _A_ ⊂ _B_ and _B_ ⊂ _A_ . Use this equivalence to prove deMorgan’s laws (see Exercise 1.2.4). 

**Exercise 1.2.11.** Prove that _A_ ⊂ _B_ if and only if _A_ ∪ _B_ = _B_ . 

**Exercise 1.2.12.** Prove that _A_ ⊂ _B_ if and only if _A_ ∩ _B_ = _A_ . 

1.3 Relationships between Compound Statements and Events 

11 

## **1.3 Relationships between Compound Statements and Events** 

When dealing with statements, we often consider two or more at a time connected by words such as “and” and “or.” This is also true when we want to discuss probabilities. For instance, we may want to know the probability that a card drawn is an Ace and red, or that it is an Ace or a King. Often we are also interested in the negation of a statement, as in “the card drawn is not an Ace.” We want to examine how these operations with statements are reflected in the corresponding events. 

_Example 1.3.1 (Drawing a Card)._ Consider the statements _p_ = “the card drawn is an Ace” and _q_ = “the card drawn is red.” The corresponding sets are _P_ = { _AS, AH, AD, AC_ } and _Q_ = {2 _H,_ 2 _D,_ 3 _H,_ 3 _D, . . . , AH, AD_ }. Now the statement “ _p_ and _q_ ” can be abbreviated to “the card drawn is an Ace and red” (which is short for “the card drawn is an Ace and the card drawn is red”). This is obviously true for exactly those outcomes of the drawing for which _p_ and _q_ are both true, that is, for those sample points that belong to both _P_ and _Q_ . The set of these sample points “ is exactly _P_ ∩ _Q_ = { _AH, AD_ }. Thus, the truth-set of _p_ and _q_ ,” that is, the event corresponding to this compound statement, is _P_ ∩ _Q_ . 

Similarly, “ _p_ or _q_ ” is true for those outcomes for which _p_ is true or _q_ is true, that is, for the points of _P_ and of _Q_ put together.[4] This is by definition the union of the two sets. Thus the truth-set of “ _p_ or _q_ ” is _P_ ∪ _Q_ . In our case “ _p_ or _q_ ” = “the card drawn is an Ace or red” has the 28-element truth-set _P_ ∪ _Q_ = { _AS, AC,_ 2 _H,_ 2 _D,_ 3 _H,_ 3 _D, . . . , AH, AD_ }. 

Furthermore, the statement “not _p_ ” = “the card drawn is not an Ace” is obviously true whenever any of the 48 cards other than one of the Aces is drawn. The set consisting of the 48 outcomes not in _P_ is by definition the complement of _P_ . Thus the event corresponding to “not _p_ ” is _P_ . 

The arguments used in the above example obviously apply to arbitrary statements, too, not just to these specific ones. Thus we can state the following general result: 

**Theorem 1.3.1 (Correspondence between Logical Connectives and Set Operations).** _If P and Q are the events that correspond to any given statements p and q, then the events that correspond to “p and q,” “p or q” and “not p” are P_ ∩ _Q, P_ ∪ _Q and P, respectively._ 

Some other, less important connectives for statements will be mentioned in the next example and in the exercises. 

_Example 1.3.2 (Choosing a Letter)._ Let _S_ = { _a, b, c, d, e_ }, _A_ = { _a, b, c, d_ }, and _B_ = { _b, c, e_ }. (See Figure 1.2.) Thus _S_ corresponds to our choosing one of these five letters. Let us name the statements corresponding to _A_ and _B_ , _p_ and _q_ . In other words, let _p_ = “ _a, b, c_ , or _d_ is chosen,” and _q_ = “ _b, c_ , or _e_ is chosen.” Then _A_ − _B_ = 

> 4 In mathematics, we use “or” in the inclusive sense, that is, including tacitly the possibility “or both.” 

1 The Algebra of Events 

12 

**==> picture [132 x 134] intentionally omitted <==**

**Fig. 1.4.** Throwing two dice. 

{ _a, d_ } obviously corresponds to the statement “ _p_ but not _q_ ” = “ _a, b, c_ or _d_ , but not _b, c_ , or _e_ is chosen.” (As we know, we can also write _A_ ∩ _B_ for _A_ − _B_ .) Similarly _B_ − _A_ = { _e_ } corresponds to “ _q_ but not _p_ ,” and _(A_ − _B)_ ∪ _(B_ − _A)_ = { _a, d, e_ } corresponds to “either _p_ or _q_ (but not both).” (The set _(A_ − _B)_ ∪ _(B_ − _A)_ is called the _symmetric difference_ of _A_ and _B_ , and the “or” used here is called the “ _exclusive or_ .”) 

_Example 1.3.3 (Two Dice)._ Two dice are thrown, say, a black one, and a white one. Let _b_ stand for the number obtained on the black die and _w_ for the number on the white die. A convenient diagram for _S_ is shown in Figure 1.4. The possible outcomes are pairs of numbers such as (2, 3) or (6, 6). (We write such pairs within _parentheses_ , rather than braces, and call them ordered pairs, because, unlike in sets, the order of the numbers is significant: the first number stands for the result of the throw of one die, say the black one, and the second number for the white die.) The set _S_ can be written as _S_ = { _(b, w)_ : _b_ = 1 _,_ 2 _, . . . ,_ 6 and _w_ = 1 _,_ 2 _, . . . ,_ 6}. 

Let _p_ = “ _b_ + _w_ = 7,” that is, _p_ = “the sum of the numbers thrown is 7,” and _q_ = “ _w_ ≤ 3.” The corresponding truth sets _P_ = { _(b, w)_ : _b_ + _w_ = 7} and _Q_ = { _(b, w)_ : _w_ ≤ 3} are shown shaded in Figure 1.4. The event corresponding to “ _p_ and ” _q_ = “the sum of the numbers thrown is 7 and the white die shows no more than 3” is the doubly shaded set _P_ ∩ _Q_ = { _(_ 4 _,_ 3 _), (_ 5 _,_ 2 _), (_ 6 _,_ 1 _)_ }. The event corresponding to “ _p_ or _q_ ” is represented by the 18 + 3 = 21 shaded squares in Figure 1.4; it is _P_ ∪ _Q_ = { _(b, w)_ : _b_ + _w_ = 7 or _w_ ≤ 3}. The 15 unshaded squares represent the event _P_ ∩ _Q_ , which corresponds to “neither _p_ nor _q_ .” 

## **Exercises** 

**Exercise 1.3.1.** Consider the throw of two dice as in Example 1.3.3. Let _S_ , _p_ and _q_ “ be the same as there, and let _r_ = _b_ is 4 or 5.” Describe and illustrate as in Figure 1.4 the events corresponding to the statements 

1.3 Relationships between Compound Statements and Events 

13 

(a) _r_ , 

- (b) _q_ or _r_ , 

- (c) _r_ but not _q_ , 

(d) _p_ and _q_ and _r_ , 

- (e) _q_ and _r_ , but not _p_ . 

**Exercise 1.3.2.** Let _a, b, c_ be statements with truth-sets _A_ , _B_ and _C_ respectively. Consider the following statements: 

_p_ 1 = “exactly one of _a, b, c_ occurs,” 

_p_ 2 = “at least one of _a, b, c_ occurs,” 

_p_ 3 = “at most one of _a, b, c_ occurs,” 

In Figure 1.3 identify the corresponding truth sets _P_ 1 _, P_ 2 _, P_ 3 by the numbers of the regions and express them using unions, intersections and complements of _A, B_ , and _C_ . 

**Exercise 1.3.3.** Again, let _a, b, c_ be statements with truth-sets _A_ , _B_ and _C_ respectively. Consider the following statements: 

_p_ 4 = “exactly two of _a, b, c_ occur,” 

_p_ 5 = “at most two of _a, b, c_ occur,” 

_p_ 6 = “at least two of _a, b, c_ occur.” 

In Figure 1.3 identify the corresponding truth sets _P_ 4 _, P_ 5 _, P_ 6 by the numbers of the regions and express them using unions, intersections and complements of _A, B_ , and _C_ . 

**Exercise 1.3.4.** Let _a_ = “an Ace is drawn” and _b_ = “a red card is drawn,” let _S_ be our usual 52-point sample space for the drawing of a card and _A_ and _B_ the events corresponding to _a_ and _b_ . 

- (i) What logical relations correspond to deMorgan’s Laws (Exercise 1.2.4) for these statements? 

- (ii) To what statement does _S_ correspond? 

**Exercise 1.3.5.** Suppose _A_ and _B_ are two subsets of a sample space _S_ such that _A_ ∪ _B_ = _S_ . If _A_ and _B_ correspond to some statements _a_ and _b_ , what can you say about the latter? 

**Exercise 1.3.6.** Again, let _A_ and _B_ be events corresponding to statements _a_ and _b_ . How are _a_ and _b_ related if _A_ ∩ _B_ = ∅? 

**2** 

## **Combinatorial Problems** 

## **2.1 The Addition Principle** 

As mentioned in the Introduction, if we assume that the elementary events of an experiment with finitely many possible outcomes are equally likely, then the assignment of probabilities is quite simple and straightforward.[1] For example, if we want the probability of drawing an Ace when the experiment consists of the drawing of a card under the assumption that any card is as likely to be drawn as any other, then we can say that 1 _/_ 52 is the probability of drawing any of the 52 cards, and 4 _/_ 52 = 1 _/_ 13 is the probability of drawing an Ace, since there are 4 Aces in the deck. We obtain the probability by taking the number of outcomes making up the event that an Ace is drawn, and dividing it by the total number of outcomes in the sample space. Thus the assignment of probabilities is based on the counting of numbers of outcomes, if these are equally likely. The counting was very simple in the above example, but in many others it can become quite involved. For example, the probability of drawing two Aces if we draw two cards at random (this means “with equal probabilities for all possible outcomes”) from our deck is _(_ 4 · 3 _)/(_ 52 · 51 _)_ = 0 _._ 0045, since, as we shall see in the next section, 4 · 3 = 12 is the number of ways in which two Aces can be drawn, and 52 · 51 = 2652 is the total number of possible outcomes, that is, of possible pairs of cards. 

Since the counting of cases can become quite complicated, we are going to present a systematic discussion of the methods required for the most important counting problems that occur in the applications of the theory. Such counting problems are called combinatorial problems, because we count the numbers of ways in which different possible outcomes can be combined. 

The first question we ask is: What do our basic set operations do to the numbers of elements of the sets involved? In other words if we let _n(X )_ denote the number of elements of the set _X_ for any _X_ , then how are _n(A)_ , _n(B)_ , _n(AB)_ , _n(A_ ∪ _B)_ , _n(A)_ , _n(A_ − _B)_ , etc., related to each other? 

We can obtain several relations from the following obvious special case: 

- 1 In this chapter every set will be assumed to be finite. 

16 2 Combinatorial Problems 

**Addition Principle.** 

**==> picture [262 x 10] intentionally omitted <==**

We can restate this as: If _A_ and _B_ do not overlap, then the number of elements in their union equals the sum of the number of elements of _A_ and of _B_ . Basically this is nothing else but the definition of addition: The sum of two natural numbers has been defined by putting two piles together. 

When two sets do not overlap, that is, _A_ ∩ _B_ = ∅, then we call them _disjoint_ or _mutually exclusive_ . Similarly, we call any number of sets disjoint or mutually exclusive if no two of them have a point in common. For three sets, _A, B, C_ , for instance, we require that _A_ ∩ _B_ = ∅, _A_ ∩ _C_ = ∅ and _B_ ∩ _C_ = ∅, if we want them to be disjoint. Notice that it is not enough to require _A_ ∩ _B_ ∩ _C_ = ∅. While the latter follows from the former equations, we do not have it the other way around, and obviously we need the first three conditions if we want to extend the addition principle to _A, B_ , and _C_ . By repeated application of the addition principle we can generalize it to any finite number of sets: 

**Theorem 2.1.1.** _If A_ 1 _, A_ 2 _, . . . , Ak are k disjoint sets, then_ 

**==> picture [283 x 9] intentionally omitted <==**

We leave the proof as an exercise. 

If the sets involved in a union are not necessarily disjoint, then the addition principle leads to 

**Theorem 2.1.2.** _For any two sets A and B,_ 

**==> picture [247 x 10] intentionally omitted <==**

_Proof._ We have _A_ = _(A_ ∩ _B)_ ∪ _(A_ ∩ _B)_ and _B_ = _(A_ ∩ _B)_ ∪ _(A_ ∩ _B)_ , with _A_ ∩ _B, A_ ∩ _B_ and _A_ ∩ _B_ disjoint (see Figure 2.1). 

Thus 

**==> picture [312 x 9] intentionally omitted <==**

**==> picture [151 x 92] intentionally omitted <==**

**Fig. 2.1.** 

2.1 The Addition Principle 17 

Adding, we get 

**==> picture [308 x 9] intentionally omitted <==**

On the other hand, _A_ ∪ _B_ is the union of the disjoint sets _A_ ∩ _B_ , _A_ ∩ _B_ , and _A_ ∩ _B_ . So, by Theorem 2.1.1, 

**==> picture [266 x 10] intentionally omitted <==**

The right-hand side of this equation is the same as the sum of the first three terms on the right of Equation 2.5. Thus 

**==> picture [321 x 28] intentionally omitted <==**

_Example 2.1.1 (Survey of Drinkers and Smokers)._ In a survey, 100 people are asked whether they drink or smoke or do both or neither. The results are: 60 drink, 30 smoke, 20 do both, and 30 do neither. Are these numbers compatible with each other? 

If we let _A_ denote the set of drinkers, _B_ the set of smokers, _N_ the set of those who do neither, and _S_ the set of all those surveyed, then the data translate to _n(A)_ = 60 _, n(B)_ = 30 _, n(A_ ∩ _B)_ = 20 _, n(N )_ = 30 _, n(S)_ = 100. Also, _A_ ∪ _B_ ∪ _N_ = _S_ , and _A_ ∪ _B_ and _N_ are disjoint. So we must have _n(A_ ∪ _B)_ + _n(N )_ = _n(S)_ , that is _n(A_ ∪ _B)_ + 30 = 100. By Theorem 2.1.2, _n(A_ ∪ _B)_ = _n(A)_ + _n(B)_ − _n(A_ ∩ _B)_ . Therefore in our case _n(A_ ∪ _B)_ = 60 + 30 − 20 = 70 and _n(A_ ∪ _B)_ + 30 = 70 + 30 is indeed 100, which shows that the data are compatible. ♦ 

Let us mention that we could have argued less formally that Theorem 2.1.2 must be true because, if we form _n(A)_ + _n(B)_ , we count all the points of _A_ ∪ _B_ , but those in _A_ ∩ _B_ are then counted twice (once as part of _n(A)_ and once as part of _n(B)_ ). So, in forming _n(A)_ + _n(B)_ − _n(A_ ∩ _B)_ , the subtraction undoes the double-counting and each point in _A_ ∪ _B_ is counted exactly once. 

Theorem 2.1.2 can be generalized to unions of three or more sets. For example, 

**==> picture [323 x 24] intentionally omitted <==**

We leave the proof of this equation as an exercise. This result and the analogous formulas for more sets are much less important in applications than the case of two sets given in Theorem 2.1.2, and we shall not discuss them further. 

From the addition principle, it is easy to see that in general 

**==> picture [231 x 9] intentionally omitted <==**

and 

**==> picture [265 x 10] intentionally omitted <==**

(This relation is sometimes called the _subtraction principle._ ) Substituting _S_ for _B_ , we get 

**==> picture [212 x 10] intentionally omitted <==**

18 2 Combinatorial Problems 

## **Exercises** 

**Exercise 2.1.1.** If in a survey of 100 people, 65 people drink, 28 smoke, and 30 do neither, then how many do both? 

**Exercise 2.1.2.** Give an example of three pairwise nondisjoint sets _A, B_ and _C_ such that _A_ ∩ _B_ ∩ _C_ = ∅. 

**Exercise 2.1.3.** Prove that any one of the conditions _A_ ∩ _B_ = ∅ _, A_ ∩ _C_ = ∅, or _B_ ∩ _C_ = ∅ implies _A_ ∩ _B_ ∩ _C_ = ∅. 

**Exercise 2.1.4.** Prove Theorem 2.1.1 

- (a) for _k_ = 3, 

- (b) for arbitrary _k_ . 

**Exercise 2.1.5.** Prove the formula given in Equation 2.8 for _n(A_ ∪ _B_ ∪ _C)_ by using the Venn diagram of Figure 1.3 on page 9. 

**Exercise 2.1.6.** How many cards are there in a deck of 52 that are 

- (a) Aces or spades, 

- (b) neither Aces nor spades, 

- (c) neither Aces nor spades nor face cards _(J, Q, K )_ ? 

## **2.2 Tree Diagrams and the Multiplication Principle** 

In the previous section we worked with fixed sample spaces and counted the number of points in single events. Here we are going to consider the construction of new sample spaces and events from previously given ones, and count the number of possibilities in the new sets. For example, we throw a die three times, and want to relate the number of elements of a sample space for this experiment to the three six-element sample spaces for the individual throws. Or we draw two cards from a deck, and want to find the number of ways in which the two drawings both result in Aces, by reasoning from the separate counts in the two drawings. 

The best way to approach such multistep problems, is by drawing a so-called tree diagram. In such diagrams we first list the possible outcomes of the first step, and then draw lines from each of those to the elements in a list of the possible outcomes that can occur in the second step depending on the outcome in the first step. We continue likewise for the subsequent steps, if any. 

The above description may be unclear at this point; let us clarify it by some examples. 

_Example 2.2.1 (Drawing Two Aces)._ Let us illustrate the possible ways of successively drawing two Aces from a deck of cards (we do not replace the first one before drawing the second). In the first step, we can obtain _AS, AH, AD, AC_ , but in the second step we can only draw an Ace that has not been drawn before. This is shown in Figure 2.2. 

2.2 Tree Diagrams and the Multiplication Principle 

19 

**==> picture [296 x 64] intentionally omitted <==**

**Fig. 2.2.** 

As we see, for each choice in the first step, there are three possible choices in the second step; thus altogether there are 4 · 3 = 12 choices for two Aces. In the figure, for the sake of completeness, we included a harmless extra point on the top, labeled “Start,” so that the four choices in the first step do not hang loose. We could turn the diagram upside down (or sideways, too), and then it would resemble a tree: this is the reason for the name. The number 12 shows up two ways in the diagram: first, it is the number of branches from the Start to the bottom, and second, it is the number of branch tips, that is, entries in the bottom row, whether they are distinct or not. 

_Example 2.2.2 (Primary Elections)._ Before primary elections, voters are polled about their preferences in a certain state. There are two Republican candidates _R_ 1 and _R_ 2, and three Democratic candidates _D_ 1 _, D_ 2 _, D_ 3. The voters are first asked whether they are registered Republicans _(R)_ , Democrats _(D)_ or Independents _(I )_ , and second, which candidate they prefer. The Independents are allowed to vote in either primary, so in effect they can choose any of the five candidates. The possible responses are shown in the tree of Figure 2.3. 

Notice that the total number of branches in the second step is 10, which can be obtained by using the addition principle: we add the three branches through _D_ , the two through _R_ , and the five through _I_ . The branches correspond to mutually exclusive events in the 10-element compound sample space { _DD_ 1 _, DD_ 2 _, DD_ 3 _, RR_ 1 _, RR_ 2 _, ID_ 1 _, ID_ 2 _, ID_ 3 _, IR_ 1 _, IR_ 2}. This is the new sample space built up in a complicated manner from the simpler ones { _D, R, I_ }, { _D_ 1 _, D_ 2 _, D_ 3} and { _R_ 1 _, R_ 2}. 

_Example 2.2.3 (Tennis Match)._ In a tennis match two players, _A_ and _B_ , play several sets until one of them wins three sets. (The rules allow no ties.) The possible sequence of winners is shown in Figure 2.4. 

**==> picture [233 x 71] intentionally omitted <==**

**Fig. 2.3.** 

20 2 Combinatorial Problems 

**==> picture [268 x 179] intentionally omitted <==**

**Fig. 2.4.** 

The circled letters indicate the ends of the 20 possible sequences. As can be seen, the branches have different lengths, and this makes the counting more difficult than in the previous examples. Here, by repeated use of the sample space { _A, B_ }, we built up the 20-element sample space { _AAA, AAB A, AABB A, AABBB, AB AA, AB AB A_ , _AB ABB, . . . , BBB_ }. 

Notice that if we look upon these strings of _A_ ’s and _B_ ’s as words, then they are arranged in alphabetical order (e.g., _AAA_ before _AAB A_ ). _Arranging selections in alphabetical or numerical order is often very helpful in making counts accurate, since it helps 1) to avoid unwanted repetitions, and 2) to ensure that everything is listed._ ♦ 

We discussed in Example 2.2.2 how the addition principle was applicable there. Now, it is easy to see that it is applicable in Example 2.2.1 and Example 2.2.3 as well. The latter was intended to illustrate branches of various lengths, and we cannot extract any important regularity from it. In Example 2.2.1, however, we see the operation of multiplication showing up for the first time. The four choices in the first step fan out into three branches each, and so, by the addition principle, we obtain the total number of branches for the second step if we add 3 to itself four times. This operation, however, is the same as multiplication of 3 by 4. In general, since multiplication by a natural number is repeated addition, if we have _n_ 1 choices in the first step of an experiment, and each of those gives rise to _n_ 2 choices in the second step, then the number of possible outcomes for both steps together, that is, the number of paths from top to bottom of the corresponding two-step tree is _n_ 1 _n_ 2. 

We can easily generalize this statement to experiments with several steps, and call it a new principle: 

2.2 Tree Diagrams and the Multiplication Principle 

21 

**The Multiplication Principle.** _If an experiment is performed in m steps, and there are n_ 1 _choices in the first step, and for each of those there are n_ 2 _choices in the second step, and so on, with nm choices in the last step for each of the previous choices, then the number of possible outcomes, for all the steps together, is given by the product n_ 1 _n_ 2 _n_ 3 · · · _nm._ 

_Example 2.2.4 (Three Coin Tosses)._ Toss a coin three times. Then the number of steps is _m_ = 3, and in each step we have two possibilities _H_ or _T_ , hence _n_ 1 = _n_ 2 = _n_ 3 = 2. Thus the total number of possible outcomes, that is, of different triples of _H_ ’s and _T_ ’s, is 2 · 2 · 2 = 2[3] = 8. Similarly in _m_ tosses we have 2 _[m]_ possible sequences of _H_ ’s and _T_ ’s. 

_Example 2.2.5 (Number of Subsets)._ The number of subsets of a set of _m_ elements is 2 _[m]_ . This can be seen by considering any subset as being built up in _m_ steps: We take in turn each of the _m_ elements of the given set, and decide whether it belongs to the desired subset or not. Thus we have _m_ steps, and in each step two choices, namely yes or no to the question of whether the element belongs to the desired subset. The 2 _[m]_ subsets include ∅ and the whole set. (Why?) 

_Example 2.2.6 (Drawing Three Cards)._ The number of ways three cards can be drawn one after the other from a regular deck is 52[3] if we replace each card before the next one is drawn, and 52 · 51 · 50 ways if we do not replace them. Since, obviously, we have three steps in both cases, i.e., _m_ = 3; and with replacement we can pick any of the 52 cards in each step, that is, _n_ 1 = _n_ 2 = _n_ 3 = 52; and without replacement we can pick any of the _n_ 1 = 52 cards in the first step, but for the second step only _n_ 2 = 51 cards remain to be drawn from, and for the third step only _n_ 3 = 50. 

_Example 2.2.7 (Seating People)._ There are four seats and three people in a car, but only two can drive. In how many ways can they be seated if one is to drive? 

For the driver’s seat we have 2 choices, and for the next seat 3, because either of the remaining two people can sit there or it can remain empty. For the third seat we have two possibilities in each case: if the second seat was left empty, then either of the remaining two people can be placed there, and if the second seat was occupied, then the third one can either be occupied by the remaining person, or be left empty. The use of the fourth seat is uniquely determined by the use of the others. Consequently, the solution is 2 · 3 · 2 · 1 = 12. 

Alternatively, once the driver has been selected in 2 possible ways, the second person can take any one of 3 seats and the third person one of the remaining 2 seats. Naturally, we get the same result: 2 · 3 · 2 = 12. 

Notice, that in this problem we had to start our counting with the driver, but then had a choice whether to assign people to seats or seats to people. Such considerations are typical in counting problems, and often the nature of the problem favors one choice over another. 

_Example 2.2.8 (Counting Numbers with Odd Digits)._ How many natural numbers are there under 1000 whose digits are odd? 

22 2 Combinatorial Problems 

Since all such numbers have either one, two, or three digits, we count those cases separately, and add up the three results. First, there are 5 single-digit odd numbers. Second, there are 5[2] numbers with two odd digits, since each of the two digits can be chosen five ways. Third, we can form 5[3] three-digit numbers with odd digits only. Thus the solution is 5 + 5[2] + 5[3] = 155. 

## **Exercises** 

**Exercise 2.2.1.** (a) What sample space does Figure 2.2 illustrate? 

- (b) What are the four mutually exclusive events in this sample space that correspond to the drawing of _AS, AH, AD, AC_ , respectively, in the first step? 

- (c) What is the event corresponding to the statement “one of the two cards drawn is _AH_ ”? 

**Exercise 2.2.2.** In a survey, voters are classified according to sex ( _M_ or _F_ ), party affiliation ( _D, R_ , or _I_ ), and educational level (say _A, B_ , or _C_ ). Illustrate the possible classifications by a tree diagram! How many are there? 

**Exercise 2.2.3.** In an urn there are two black and four white balls. (It is traditional to call the containers urns in such problems.) Two players alternate drawing a ball until one of them has two white ones. Draw a tree to show the possible sequences of drawings. 

**Exercise 2.2.4.** In a restaurant, a complete dinner is offered for a fixed price in which a choice of one of three appetizers, one of three entrees, and one of two desserts is given. Draw a tree for the possible complete dinners. How many are there? 

**Exercise 2.2.5.** Three different prizes are simultaneously given to students from a class of 30 students. In how many ways can the prizes be awarded 

(a) if no student can receive more than one prize, 

(b) if more than one prize can go to a student? 

**Exercise 2.2.6.** How many positive integers are there under 5000 that 

(a) are odd, 

- (b) end in 3 or 4, 

- (c) consist of only 3’s and/or 4’s, 

- (d) do not contain 3’s or 4’s? 

( _Hint:_ In some of these cases it is best to write these numbers with four digits, for instance, 15 as 0015, to choose the four digits separately and use the multiplication and addition principles.) 

**Exercise 2.2.7.** In the Morse code, characters are represented by code words made up of dashes and dots. 

(a) How many characters can be represented with three or fewer dashes and/or dots? 

2.3 Permutations and Combinations 

23 

## (b) With four or fewer? 

**Exercise 2.2.8.** A car has six seats including the driver’s, which must be occupied by a driver. In how many ways is it possible to seat 

- (a) six people if only two can drive, 

- (b) five people if only two can drive, 

- (c) four people if each can drive? 

## **2.3 Permutations and Combinations** 

Certain counting problems recur so frequently in applications that we have special names and symbols associated with them. These will now be discussed. 

Any arrangement of things in a row is called a permutation of those things. We denote the number of permutations of _r_ different things out of _n_ different ones by _n[P] r_[. This number can be obtained by the multiplication principle. For example] 8 _[P]_ 3[=] 8 · 7 · 6 = 336, because we have _r_ = 3 places to fill in a row, out of _n_ = 8 objects. The first place can be filled 8 ways; the second place 7 ways, since one object has been used up; and for the third place 6 objects remain. Because all these selections are performed one after the other, 8 _P_ 3 is the product of the three numbers 8, 7, and 6. 

In general, _n Pr_ can be obtained by counting backwards _r_ numbers starting with _n_ , and multiplying these _r_ factors together. If we want to write a formula for _n Pr_ (which we need not use, we may just follow the above procedure instead), we must give some thought to what the expression for the last factor will be: In place 1 we can put _n_ objects, which we can write as _n_ −1+1; in place 2 we can put _n_ −1 = _n_ −2+1 objects; and so on. Thus the _r_ th factor will be _n_ − _r_ + 1, and so, for any[2] positive integers _n_ and _r_ ≤ _n_ , 

**==> picture [248 x 10] intentionally omitted <==**

We can check that for our example, in which _n_ = 8 and _r_ = 3, we obtain _n_ − _r_ + 1 = 8 − 3 + 1 = 6, which was indeed the last factor in 8 _P_ 3. 

For the product that gives _n Pn_ we have a special name and a symbol. We call it _n_ - _factorial_ , and write it as _n_ !. Thus, for any positive integer _n_ , 

**==> picture [236 x 10] intentionally omitted <==**

> 2 Note that the product on the right-hand side of Equation 2.12 does not have to be taken literally as containing at least four factors. This expression is the usual way of indicating that the factors should start with _n_ and go down in steps of 1 to _n_ − _r_ + 1. For instance, if _r_ = 1, then _n_ − _r_ + 1 = _n_ , and the product should start and end with _n_ , that is, _n P_ 1 = _n_ . The obvious analog of this convention is generally used for any sums or products in which a pattern is indicated, for example in Equation 2.13 as well. 

24 2 Combinatorial Problems 

The symbol _n_ ! is just a convenient abbreviation for the above product, that is, for the product of all natural numbers from 1 to _n_ (the order does not really matter). For example, 1! = 1, 2! = 2 · 1 = 2, 3! = 3 · 2 · 1 = 6, 4! = 4 · 3 · 2 · 1 = 24. 

As we have said, the number of permutations of _n_ things out of _n_ is _n Pn_ = _n_ !. 

From the definitions of _n_ !, _(n_ − _r )_ ! and _n Pr_ we can obtain the following relation: _n_ ! = [ _n(n_ − 1 _)(n_ − 2 _)_ · · · _(n_ − _r_ + 1 _)_ ][ _(n_ − _r )(n_ − _r_ − 1 _)_ · · · 2 · 1] = _n Pr_ · _(n_ − _r )_ !, and so 

**==> picture [202 x 23] intentionally omitted <==**

Formulas 2.12 and 2.13 defined _n Pr_ and _n_ ! for all positive integer values of _n_ and _r_ ≤ _n_ . The above formula, however, becomes meaningless for _r_ = _n_ , since then _n_ − _r_ = 0, and we have not defined 0!. To preserve the validity of this formula for the case of _r_ = _n_ , we define 0! = 1. Then, for _r_ = _n_ , Formula 2.14 becomes 

**==> picture [202 x 22] intentionally omitted <==**

as it should. We shall see later that, by this definition, many other formulas also become meaningful whenever 0! appears. We can also extend the definition of _n Pr_ to the case of _r_ = 0, by setting 

**==> picture [188 x 10] intentionally omitted <==**

as required by Equation 2.14, and we can further extend the definition to _n_ = 0, by defining 0 _P_ 0 = 1 as well. 

_Example 2.3.1 (Dealing Three Cards)._ In how many ways can three cards be dealt from a regular deck of 52 cards? 

The answer is 52 _P_ 3 = 52·51·50 = 132 _,_ 600. Notice that in this answer, the order in which the cards are dealt is taken into consideration, not only the result of the deal. Thus a deal of _AS, AH, K H_ is counted as a case different from _AH, K H, AS_ . ♦ 

In many problems, as in the above example, it is unnatural to concern ourselves with the order in which things are selected, and we want to only count the number of different possible selections without regard to order. The number of possible _unordered_ selections of _r_ different things out of _n_ different ones is denoted by _nCr_ , and each such selection is called a _combination_ of the given things. 

To obtain a formula for _nCr_ we can argue the following way. If we select _r_ things out of _n_ without regard to order, then, as we have just said, this can be done in _nCr_ ways. In each case we have _r_ things which can be ordered _r_ ! ways. Thus, by the multiplication principle, the number of ordered selections is _nCr_ · _r_ !. On the other hand, this number is, by definition, _n Pr_ . Therefore _nCr_ · _r_ ! = _n Pr_ , and so 

**==> picture [221 x 24] intentionally omitted <==**

2.3 Permutations and Combinations 25 

The quantity on the right-hand side is usually abbreviated as � _nr_ �, and is called a _binomial coefficient_ , for reasons that will be explained in the next section. We have, for example, 

**==> picture [288 x 25] intentionally omitted <==**

In the latter example the 4! could be cancelled, and we could similarly cancel _(n_ − _r )_ ! in the general formula, as we did for _n Pr_ . Thus, for any positive integer _n_ and _r_ = 1 _,_ 2 _, . . . , n_ , 

**==> picture [265 x 25] intentionally omitted <==**

For _r_ = 0 the cancellation, together with 0! = 1, gives 

**==> picture [233 x 25] intentionally omitted <==**

and we can extend the validity of this formula to _n_ = 0 as well. The formula 

**==> picture [206 x 25] intentionally omitted <==**

remains unchanged if we replace _r_ by _n_ − _r_ , and so 

**==> picture [204 x 25] intentionally omitted <==**

This formula says that the number of combinations of _n_ − _r_ things out of _n_ equals the number of combinations of _r_ things out of _n_ . We can easily see that this must be true, since whenever we make a particular selection of _n_ − _r_ things out of _n_ , we are also selecting the _r_ things that remain unselected, that is, we are splitting the _n_ things into two sets of _n_ − _r_ and _r_ things simultaneously. 

_Example 2.3.2 (Selecting Letters)._ Let us illustrate the relationship between permutations and combinations, that is, between ordered and unordered selections, by a simple example, in which all cases can easily be enumerated. Say we have four letters _A, B, C, D_ , and want to select two. If order counts, then the possible selections are 

_AB, AC, AD, BC, BD, C D_ , _B A, C A, DA, C B, DB, DC_ . 

Their number is 4 _P_ 2 = 4 · 3 = 12. If we want to disregard the order in which the letters are selected, then _AB_ and _B A_ stand for the same combination, also _AC_ and _C A_ for another single combination, and so on. Thus the number of selections written 4 in the first row above, that is, 6, gives us 4 _C_ 2. Indeed, �2� = _(_ 4 · 3 _)/(_ 2 · 1 _)_ = 6. In this case, the argument we used for obtaining _nCr_ amounts to saying that each unordered 

26 2 Combinatorial Problems 

selection gives rise to two ordered selections, and there are 12 of the latter, hence 2·4 _C_ 2 = 12, and so 4 _C_ 2 = 12 _/_ 2 = 6. 

We can also look at this slightly differently: We have 12 permutations. To make them into combinations we must identify pairs such as _AB_ and _B A_ with each other. Thus, the number of combinations is the number of unordered pairs into which a set of 12 objects can be partitioned, and this is, by the definition of division, 12 _/_ 2. ♦ 

The argument above can be generalized as follows. 

**Division Principle.** _If we have m things and k is a divisor_[3] _of m, then we can divide the set of m elements into m/k subsets of k elements each._ 

Applied to permutations and combinations, this principle says that _m_ = _n Pr_ permutations can be grouped into subsets with _k_ = _r_ ! elements, with those permutations that have the same letters making up each subset, and the number of these subsets is _n Pr /r_ !. Since these subsets represent all the combinations, their number is, on the other hand, _nCr_ . Thus, the division principle can directly give us the previously obtained relationship _nCr_ = _n Pr /r_ !. 

_Example 2.3.3 (Three Card Hands)._ The number of different three-card hands from a deck of 52 cards is 

**==> picture [161 x 24] intentionally omitted <==**

_Example 2.3.4 (Committee Selection)._ In a class there are 30 men and 20 women. In how many ways can a committee of 2 men and 2 women be chosen? 

We have to choose 2 men out of 30, and 2 women out of 20. These choices can be done in �302 � and �202 � ways, respectively. By the multiplication principle, the whole committee can be selected in �302 � · �202 � = _(_ 30 · 29 _)/(_ 2 · 1 _)_ · _(_ 20 · 19 _)/(_ 2 · 1 _)_ = 15 · 29 · 10 · 19 = 82 _,_ 650 ways. 

## **Exercises** 

**Exercise 2.3.1.** Evaluate 5 _P_ 2, 6 _P_ 3, 8 _P_ 1, 5 _P_ 0, 6 _P_ 6. 

**Exercise 2.3.2.** How many three-letter “words” can be formed, without repetition of any letter, from the letters of the word “symbol”? (We call any permutation of letters a word.) 

**Exercise 2.3.3.** Prove that _n_ ! = _n_ · _(n_ − 1 _)_ !. 

**Exercise 2.3.4.** Evaluate 5 _C_ 2, 6 _C_ 3, 8 _C_ 1, 5 _C_ 0, 6 _C_ 6. 

- 3 This means that _m/k_ is a whole number. 

2.4 Some Properties of Binomial Coefficients and the Binomial Theorem 

27 

**Exercise 2.3.5.** List all permutations of 3 letters taken at a time from the letters _A, B, C, D_ . Mark the groups whose members must be identified to obtain the _combinations_ of three letters out of the given four; and explain how the division principle gives the number of combinations in this case. 

**Exercise 2.3.6.** In how many ways can a committee of 4 be formed from 10 men and 12 women if it is to have 

- (a) 2 men and 2 women, 

- (b) 1 man and 3 women, 

- (c) 4 men, 

- (d) 4 people regardless of sex? 

**Exercise 2.3.7.** A salesman must visit any four of the cities _A, B, C, D, E, F_ , starting and ending in his home city, which is other than these six. In how many ways can he schedule his trip? 

**Exercise 2.3.8.** A die is thrown until a 6 comes up, but only five times if no 6 comes up in 5 throws. How many possible sequences of numbers can come up? 

**Exercise 2.3.9.** In how many ways can 5 people be seated on 5 chairs around a round table if 

- (a) only their positions relative to each other count (that is, the arrangements obtained from each other by rotation of all people are considered to be the same), and, 

- (b) only who sits next to whom counts, but not on which side (rotations and reflections do not change the arrangement)? 

**Exercise 2.3.10.** Answer the same questions as in Exercise 2.3.9, but for 5 people and 7 chairs. 

**Exercise 2.3.11.** How many positive integers are there under 5000 that are 

- (a) multiples of 3, 

- (b) multiples of 4, 

- (c) multiples of both 3 and 4, 

- (d) not multiples of either 3 or 4? 

- ( _Hint:_ Use the division principle adjusted for divisions with remainder!) 

## **2.4 Some Properties of Binomial Coefficients and the Binomial Theorem** 

The binomial coefficients have many interesting properties, and some of these will be useful to us later, so we describe them now. 

28 2 Combinatorial Problems 

If we write the binomial coefficients in a triangular array, so that �00� goes into the first row, �10� and �11� into the second row, �20�, �21� and �22� into the third row, and so on, then we obtain the following table, called Pascal’s triangle: 

**==> picture [233 x 79] intentionally omitted <==**

It is easy to see that each entry other than 1 is the sum of the two nearest entries in the row immediately above it; for example the 6 in the fifth row is the sum of the two threes in the fourth row. In general, we have the following theorem. 

**Theorem 2.4.1 (Sums of Adjacent Binomial Coefficients).** _For any positive integers r and n > r,_ 

**==> picture [228 x 25] intentionally omitted <==**

_Proof._ We give two proofs. To prove this formula algebraically, we only have to substitute the expressions for the binomial coefficients, and simplify. For _r_ = 1 the left-hand side becomes 

**==> picture [269 x 25] intentionally omitted <==**

and for _r >_ 1 

**==> picture [312 x 128] intentionally omitted <==**

An alternative, so-called combinatorial proof of Equation 2.22 is as follows: � _nr_ � equals the number of ways of choosing _r_ objects out of _n_ . Let _x_ denote one of the _n_ objects. (It does not matter which one.) Then, the selected _r_ objects will either contain _x_ or will not. The number of ways of selecting _r_ objects with _x_ is � _nr_ −−11� · 1, since there are _n_ − 1 objects other than _x_ , and we must choose _r_ − 1 of those in 

2.4 Some Properties of Binomial Coefficients and the Binomial Theorem 

29 

addition to _x_ , which we can choose in just one way. On the other hand, the number of ways of selecting _r_ objects without _x_ is � _n_ − _r_ 1�, because there are _n_ − 1 objects other than _x_ and we must choose _r_ of those. Using the addition principle for these two ways of choosing _r_ objects out of _n_ completes the proof. ■ 

The next topic we want to discuss is the binomial theorem. 

An expression that consists of two terms is called a binomial, and the binomial theorem gives a formula for the powers of such expressions. The binomial coefficients are the coefficients in that formula, and this circumstance explains their name. Let us first see how they show up in some simple cases. 

We know that 

**==> picture [222 x 12] intentionally omitted <==**

and 

**==> picture [241 x 12] intentionally omitted <==**

The coefficients on the right-hand sides are 1, 2, 1 and 1, 3, 3, 1, and these are the numbers in the rows for _n_ = 2 and 3 in Pascal’s triangle. In general we have 

**Theorem 2.4.2 (The Binomial Theorem).** _For any natural number_[4] _n, and any numbers a, b_ 

**==> picture [258 x 57] intentionally omitted <==**

_Proof._ Let us first illustrate the proof for _n_ = 3. Then 

**==> picture [240 x 12] intentionally omitted <==**

and we can perform the multiplication in one fell swoop instead of obtaining _(a_ + _b)_[2] first and then multiplying that by _(a_ + _b)_ . When we do both multiplications simultaneously, we then have to multiply each letter in each pair of parentheses by each letter in the other pairs of parentheses, and add up all such products of three factors. Thus the products we add up are obtained by multiplying one letter from each expression in parentheses in every possible way. Since we choose from two letters three times, we have 2[3] = 8 products such as _aaa, aab_ , etc., to add up. Now, some of these products are equal to each other, for example, _aab_ = _aba_ = _baa_ = _a_[2] _b_ . The number of ways in which we can choose the three _a_ ’s from the three _(a_ + _b)_ ’s is 3 one. Thus, we have one _a_[3] in the result. The number of _a_[2] _b_ terms is �1� = 3, since 

> 4 In fact, the theorem can be extended to arbitrary real exponents as discussed in calculus courses, but then the combinatorial meaning shown in the present proof, which is what we need, is lost. 

30 2 Combinatorial Problems 

3 we can choose the one _(a_ + _b)_ from which the factor _b_ comes in �1� ways. Similarly, 3 the number of _ab_[2] terms is �2� = 3, since we can choose the two _(a_ + _b)_ ’s from which the two _b_ ’s come in �32� ways. Finally, we have just one _b_[3] term. Thus, 

**==> picture [255 x 25] intentionally omitted <==**

To make each term conform to the general pattern, we can write the first and last terms as �30� _a_[3] _b_[0] and �33� _a_[0] _b_[3] , and write _b_[1] for _b_ and _a_[1] for _a_ in the second and third 3 terms. Then, for instance, �0� _b_[0] = 1 means that there is only one way to select zero _b_ ’s, and the product with no _b_ is the same as the one multiplied by _b_[0] . In the general case of _(a_ + _b)[n]_ , the result will have all possible kinds of terms, in which a total of _n a_ ’s and _b_ ’s are multiplied together: one letter from each of the _n_ factors _(a_ + _b)_ . If the number of _a_ ’s chosen is _k_ , then the number of _b_ ’s must be _n_ − _k_ , since a total of _n_ letters must be multiplied for each term of the result. Furthermore, _n_ the coefficient of _a[k] b[n]_[−] _[k]_ must be � _k_ �, since we can select the _k_ factors _(a_ + _b)_ from which we take the _a_ ’s in exactly that many ways. Thus the expansion of _(a_ + _b)[n] n_ must consist of terms of the form � _k_ � _a[k] b[n]_[−] _[k]_ , with _k_ taking all possible values from 0 to _n_ . ■ 

We can of course use the binomial theorem for the expansion of binomials with all kinds of expressions in place of _a_ and _b_ , as in the next example. 

_Example 2.4.1 (A Binomial Expansion)._ 

**==> picture [336 x 73] intentionally omitted <==**

_Example 2.4.2 (Counting Subsets)._ If we put _a_ = _b_ = 1 in the binomial theorem, then it gives 

**==> picture [273 x 24] intentionally omitted <==**

This can also be seen directly from the combinatorial interpretations of the quan- _n_ tities involved: If we have a set of _n_ elements, then �0� is the number of its 0-element subsets, � _n_ 1� is the number of its 1-element subsets, and so on; and the sum of these is the total number of subsets of the set of _n_ elements, which is 2 _[n]_ , as we know from Example 2.2.5. 

_Example 2.4.3 (Alternating Sum of Binomial Coefficients)._ Putting _a_ = 1 and _b_ = − 1 in the binomial theorem, we obtain 

2.4 Some Properties of Binomial Coefficients and the Binomial Theorem 31 

**==> picture [271 x 25] intentionally omitted <==**

This would be more difficult to interpret combinatorially; we do not do it here (but see Exercise 2.4.6.) ♦ 

There is one other property of binomial coefficients that is important for us; we approach it by an example. 

_Example 2.4.4 (Counting Ways for a Committee)._ In Exercise 2.3.6 we asked a question about forming a committee of four people out of 10 men and 12 women. Such a committee can have either 0 men and 4 women, or 1 man and 3 women, or 2 men and 2 women, or 3 men and 1 woman, or 4 men and 0 women. Since these are the disjoint possibilities that make up the possible choices for the committee, regardless of sex, we can count their number on the one hand by using the addition and multiplication principles, and on the other hand, directly, without considering the split by sex. Thus 

**==> picture [330 x 56] intentionally omitted <==**

We can generalize this example as follows: If we have _n_ 1 objects of one kind and _n_ 2 objects of another kind, and take a sample of _r_ objects from these, with _r_ ≤ _n_ 1 and _r_ ≤ _n_ 2, then the number of choices can be evaluated in two ways, and we get 

**==> picture [311 x 25] intentionally omitted <==**

## **Exercises** 

**Exercise 2.4.1.** Write down Pascal’s triangle to the row with _n_ = 10. 

**Exercise 2.4.2.** Use Pascal’s triangle and the binomial theorem to expand _(a_ + _b)_[6] . **Exercise 2.4.3.** Expand _(_ 1 + _x)_[5] . 

**Exercise 2.4.4.** Expand _(_ 2 _x_ − 3 _)_[5] . 

**Exercise 2.4.5.** What would be the coefficient of _x_[8] in the expansion of _(_ 1 + _x)_[10] ? 

**Exercise 2.4.6.** Explain the formula �30� − �31� + �32� − �33� = 0 by using the expansion of _n(A_ ∪ _B_ ∪ _C)_ from Equation 2.8. 

**Exercise 2.4.7.** Use the binomial theorem to evaluate 

(a)[�] _[n] k_ =0 � _nk_ �4 _[k]_ , 

32 2 Combinatorial Problems 

**==> picture [124 x 13] intentionally omitted <==**

**Exercise 2.4.8.** In how many ways can a committee of 4 be formed from 10 men (including Bob) and 12 women (including Alice and Claire) if it is to have 2 men and 2 women but, 

- (a) Alice refuses to serve with Bob, 

- (b) Alice refuses to serve with Claire, 

- (c) Alice will serve only if Claire does, too, 

- (d) Alice will serve only if Bob does, too? 

**Exercise 2.4.9.** How many subsets does a set of _n >_ 4 elements have that contain 

- (a) at least two elements, 

- (b) at most four elements? 

**Exercise 2.4.10.** Generalize Theorem 2.4.1 by considering two special objects _x_ and _y_ instead of the single object _x_ in the combinatorial proof. 

## **2.5 Permutations with Repetitions** 

Until now, we have discussed permutations of objects different from each other, except for some special cases to which we will return below. In this section, we consider permutations of objects, some of which may be identical or, which amounts to the same thing: different objects that may be repeated in the permutations. 

The special cases we have already encountered are the following: First, the number of possible permutations of length _n_ out of _r_ different objects with an arbitrary number of repetitions, that is, with any one of the _r_ things in any one of the _n_ places is _r[n]_ . (For example the number of two letter “words” made up of _a, b_ , or _c_ is 3[2] : _aa, ab, ac, ba, bb, bc, ca, cb, cc_ .) 

The second case we have seen in a disguise is that of the permutations of length _n_ of two objects, with _r_ of the first object and _n_ − _r_ of the second objects chosen. The number of such permutations is obviously _nCr_ , since to obtain any one of them we may just select the _r_ places out of _n_ for the first object. 

In general, if we have _k_ different objects and we consider permutations of length _n_ , with the first object occurring _n_ 1 times, the second _n_ 2 times, and so on, with the _k_ th object occurring _nk_ times, then we must have _n_ 1 + _n_ 2 + · · · + _nk_ = _n_ , and the number of such permutations is 

**==> picture [197 x 23] intentionally omitted <==**

This follows at once from our previous counts for permutations and the division principle. Since, if all the _n_ objects were different, then the number of their permutations would be _n_ !. When, however, we identify the _n_ 1 objects of the first kind with each other, then we are grouping the permutations into sets with _n_ 1! members in 

2.5 Permutations with Repetitions 

33 

each; and so we must divide the _n_ ! by _n_ 1! to account for the indistinguishability of the objects of the first kind. Similarly, we must divide the count by _n_ 2! to reflect the indistinguishability of the _n_ 2 objects of the second kind, and so on. 

The quantity above is called a _multinomial coefficient_ , and is sometimes denoted by the symbol 

**==> picture [207 x 25] intentionally omitted <==**

Note that for _k_ = 2 the multinomial coefficient equals the corresponding binomial coefficient, that is, 

**==> picture [226 x 25] intentionally omitted <==**

The reason for this relation is that when we have _n_ 1 objects of one kind and _n_ 2 objects of another kind, then the number of ways of arranging them in a row is the same as the number of ways of selecting the _n_ 1 spaces for the first type from the total of _n_ 1 + _n_ 2 = _n_ spaces, or the number of ways of selecting the _n_ 2 spaces for the second type from the same total. 

_Example 2.5.1 (Number of Words)._ How many seven letter words can be made up of two _a_ ’s, two _b_ ’s, and three _c_ ’s? 

Here _n_ = 7 _, k_ = 3 _, n_ 1 = 2 _, n_ 2 = 2, and _n_ 3 = _nk_ = 3. Thus the answer is 

**==> picture [233 x 44] intentionally omitted <==**

The reason for calling the quantities above multinomial coefficients is that they occur as coefficients in a formula giving the _n_ th power of expressions of several terms, called multinomials: 

**Theorem 2.5.1 (Multinomial Theorem).** _For any real numbers x_ 1 _, x_ 2 _, . . . , xk, and any natural number n,_ 

**==> picture [310 x 25] intentionally omitted <==**

_with the sum taken over all nonnegative integer values n_ 1 _, n_ 2 _, . . . , nk such that n_ 1 + _n_ 2 + · · · + _nk_ = _n._ 

The proof of this theorem is omitted; it would resemble the proof of the binomial theorem. 

34 2 Combinatorial Problems 

_Example 2.5.2 (A Multinomial Expansion)._ 

**==> picture [324 x 29] intentionally omitted <==**

since 

**==> picture [311 x 53] intentionally omitted <==**

and permuting the numbers in the lower row in any multinomial coefficient leaves the latter unchanged. ♦ 

In closing this section, let us consider a problem that can be reduced to one of counting permutations with two kinds of indistinguishable objects: 

_Example 2.5.3 (Placing Indistinguishable Balls Into Distinguishable Boxes)._ In how many ways can _k_ indistinguishable[5] balls be distributed into _n_ different boxes? 

If there are _k_ = 2 balls and _n_ = 3 boxes, then the possible distributions can be listed as ordered triples of nonnegative whole numbers that add up to two, and which give the numbers of balls in the boxes. They are (2, 0, 0), (0, 2, 0), (0, 0, 2), (1, 1, 0), (1, 0, 1), and (0, 1, 1); thus in this case the answer is 6. 

In the general case the problem can be solved by the following trick: 

Each distribution can be represented by a sequence of circles and bars, with the circles representing the balls, and the bars the walls of the boxes (we put only one bar as a wall between two boxes). For instance, Figure 2.5 shows the distribution (0, 3, 1, 2, 0, 2) of 8 balls into 6 boxes arranged in a row. 

Now, if there are 6 boxes, then we have 7 bars. Two of those must be fixed at the ends, and the remaining 5 can have various positions among the balls. 

In general, if we have _n_ boxes, then we can choose the positions of _n_ − 1 bars freely. Thus, the problem becomes that of counting the number of permutations of _n_ −1 bars and _k_ circles. We know that the number of such permutations is � _nn_ −−11+ _, kk_ � = � _n_ − _k_ 1+ _k_ � = � _n_ − _n_ −1+1 _k_ �. This expression is the answer to our question. If _k_ = 2 and _n_ = 3, then it becomes �3−12+2� = 6, as we have seen above by a direct enumeration. 

## **Fig. 2.5.** 

> 5 Actually, the balls may be distinguishable, but we may not want to distinguish them. In some applications, for instance involving distribution of money to people, all we care about is how many dollars someone gets, not which dollar bills. 

2.5 Permutations with Repetitions 

35 

## **Exercises** 

**Exercise 2.5.1.** In how many ways can we form six-letter words 

- (a) from _a_ ’s and/or _b_ ’s, 

- (b) from two _a_ ’s and four _b_ ’s, 

- (c) from two _a_ ’s, one _b_ and three _c_ ’s, 

- (d) from two _a_ ’s and four letters each of which may be _b_ or _c_ ? 

**Exercise 2.5.2.** On how many paths can a rook move from the lower left corner of a chessboard to the diagonally opposite corner by moving only up or to the right at each step? 

- **Exercise 2.5.3.** (a) How many permutations are there of the letters of the word “success”? 

- (b) How many of the above have exactly three _s_ ’s together ( _Hint:_ Consider sss as if it were a single letter.) 

- (c) How many have two or three _s_ ’s together? ( _Hint:_ Regard ss as a single letter.) 

- (d) How many have exactly two _s_ ’s together? 

**Exercise 2.5.4.** Prove, both algebraically and combinatorially, (that is, in terms of selections) that if _n_ 1 + _n_ 2 + _n_ 3 = _n_ , then � _n_ 1 _, nn_ 2 _, n_ 3� = � _nn_ 1�� _n_ − _n_ 2 _n_ 1�. 

**Exercise 2.5.5.** 

- (a) _a_[2] _b_[3] _c_[2] in the expansion of _(a_ + _b_ + _c_ + _d)_[7] , 

- (b) _a_[2] _b_[3] _c_[2] in the expansion of _(_ 2 _a_ − 3 _b_ + _c_ − _d)_[7] ? 

**Exercise 2.5.6.** Expand _(_ 2 + 3 + 1 _)_[4] by the multinomial theorem, and show that the terms add up to 6[4] = 1 _,_ 296. 

- **Exercise 2.5.7.** (a) In how many ways can 10 cents be distributed among 3 children? (All that matters is how much each child gets, not which coins, that is, cents are considered indistinguishable.) 

- (b) In how many ways if each child is to get at least one cent? ( _Hint:_ From the spaces between circles choose some for bars, or first give 1 cent to each and then distribute the remaining 7 cents.) 

**Exercise 2.5.8.** In how many ways can _k_ indistinguishable balls be distributed into _n_ ≤ _k_ different boxes if each box is to get at least one ball? ( _Hint:_ From the spaces between circles choose some for bars.) 

**Exercise 2.5.9.** In how many ways can _k_ indistinguishable balls be distributed into _n_ ≥ _k_ different boxes if no box is to get more than one ball? 

**Exercise 2.5.10.** How many distinct terms are there in the multinomial expansions of 

- (a) _(a_ + _b_ + _c)_[6] , 

- (b) _(a_ + _b_ + _c_ + _d)_[5] ? 

Explain! ( _Hint:_ Use Example 2.5.3.) 

**3** 

## **Probabilities** 

## **3.1 Relative Frequency and the Axioms of Probabilities** 

We begin our discussion of probabilities with the definition of relative frequency, since this notion is very concrete and probabilities are, in a sense, idealizations of relative frequencies. 

**Definition 3.1.1 (Relative Frequency).** If we perform an experiment _n_ times (each performance is called a trial) and the event _A_ occurs in _n A_ trials, then the ratio _n A/n_ is called the _relative frequency_ of _A_ in the _n_ trials, and will be denoted by _f A_ . 

For example if we toss a coin _n_ = 100 times, and observe heads _n H_ = 46 times, then the relative frequency of heads in those trials is _f H_ = _n H /n_ = 46 _/_ 100 = 0 _._ 46. 

For two mutually exclusive events _A_ and _B_ , the relative frequency of _A_ ∪ _B_ in _n_ trials turns out to be the sum of the relative frequencies of _A_ and _B_ , because _n A_ ∪ _B_ = _n A_ + _n B_ by the addition principle, and so _f A_ ∪ _B_ = _f A_ + _f B_ . 

As mentioned in the Introduction, we assign probabilities to events in such a way that the relative frequency of an event in a large number of trials should approximate the probability of that event. We can expect this to happen only if we define probabilities so that they have the same basic properties as relative frequencies. Thus we state the following definition. 

**Definition 3.1.2 (Probabilities).** Given a sample space _S_ and a certain collection _F_ of its subsets, called events,[1] an assignment P of a number P( _A_ ) to each event _A_ in _F_ is called a probability measure, and P( _A_ ) _the probability of A_ , if P has the following properties: 

1. P _(A)_ ≥ 0 for every _A_ , 

2. P _(S)_ = 1, and 

3. P _(A_ 1 ∪ _A_ 2 ∪· · · _)_ = P _(A_ 1 _)_ + P _(A_ 2 _)_ + · · · for any finite or countably infinite set of mutually exclusive events _A_ 1 _, A_ 2 _, . . ._ . 

- 1 If _S_ is a finite set, then the collection _F_ of events is taken to be the collection of all subsets of _S_ . If _S_ is infinite, then _F_ must be a so-called sigma-field, which we do not discuss here. 

38 3 Probabilities 

## The sample space _S_ together with _F_ and P is called a _probability space_ . 

The properties of P in the definition are also called the _axioms_ of the theory. Furthermore, if Axiom 3 were stated for only two sets, then from that form it could be proved for an arbitrary finite number of sets (finite additivity) by mathematical induction, but not for an infinite number (countable additivity), which we also need. 

From this definition, several other important properties of probabilities follow rather easily, which we give as theorems. In each of these theorems an underlying arbitrary probability space will be tacitly understood. 

**Theorem 3.1.1 (The Probability of the Empty Set Is 0).** _In any probability space,_ P _(_ ∅ _)_ = 0 _._ 

_Proof._ Consider an event _A_ . Then _A_ ∪∅= _A_ , and _A_ and ∅ are mutually exclusive, since _A_ ∩∅= ∅. Hence P _(A_ ∪∅ _)_ = P _(A)_ on the one hand, and on the other, by Property 3 applied to _A_ 1 = _A_ and _A_ 2 = ∅, P _(A_ ∪∅ _)_ = P _(A)_ + P _(_ ∅ _)_ . Thus P _(A)_ = P _(A)_ + P _(_ ∅ _)_ , and so P _(_ ∅ _)_ = 0. ■ 

Note, however, that the empty set need not be the only set with zero probability, that is, in some probability spaces we have events _A_ ̸= ∅ for which P( _A_ ) = 0. There is nothing in the axioms that would prevent such an occurrence. In fact, such events need not be impossible. For instance, if the experiment consists of picking a point at random from the interval [0 _,_ 1] of real numbers, then each number must have zero probability, otherwise Axiom 3 would imply that the sum of the probabilities of an infinite sequence of such numbers is infinite, in contradiction to Axiom 2. (Why?) To make useful probability statements in this case, we assign probabilities to subintervals of nonzero length of [0 _,_ 1], rather than to single numbers. Details will be discussed in Chapter 4 and thereafter. 

**Theorem 3.1.2 (The Probability of the Union of Two Events).** _For any two events A and B,_ 

**==> picture [249 x 9] intentionally omitted <==**

We leave the proof as an exercise; it follows the proof of the analogous property of _n(A_ ∪ _B)_ (Theorem 2.1.2). 

**Theorem 3.1.3 (The Probability of the Union of Three Events).** _For any three events,_ 

_P(A_ ∪ _B_ ∪ _C)_ = _P(A)_ + _P(B)_ + _P(C)_ − _P(AB)_ − _P(AC)_ − _P(BC)_ + _P(ABC). Proof._ We apply Theorem 3.1.2 three times: 

- P _(A_ ∪ _B_ ∪ _C)_ = P _(A_ ∪ _(B_ ∪ _C))_ = P _(A)_ + P _(B_ ∪ _C)_ − P _(A(B_ ∪ _C))_ 

   - = P _(A)_ + P _(B)_ + P _(C)_ − P _(BC)_ − P _(AB_ ∪ _AC)_ 

= P _(A)_ + P _(B)_ + P _(C)_ − P _(BC)_ − [P _(AB)_ + P _(AC)_ − P _(AB AC)_ ] 

- = P _(A)_ + P _(B)_ + P _(C)_ − P _(AB)_ − P _(AC)_ − P _(BC)_ + _P(ABC)._ 

■ 

3.1 Relative Frequency and the Axioms of Probabilities 

39 

## **Theorem 3.1.4 (Probability of Complements).** _For any event A,_ 

**==> picture [76 x 10] intentionally omitted <==**

_Proof. A_ ∩ _A_ = ∅ and _A_ ∪ _A_ = _S_ by the definition of _A_ . Thus, by Axiom 3, P _(S)_ = P _(A_ ∪ _A)_ = P _(A)_ + P _(A)_ . Now, Axiom 2 says that P _(S)_ = 1, and so, comparing these two values of P _(S)_ , we obtain P _(A)_ + P _(A)_ = 1. ■ 

## **Theorem 3.1.5 (Probability of Subsets).** _If A_ ⊂ _B, then_ P _(A)_ ≤ P _(B)._ 

_Proof._ If _A_ ⊂ _B_ , then _B_ = _A_ ∪ _(B_ ∩ _A)_ , with _A_ and _B_ ∩ _A_ being disjoint. Thus, by Axiom 3, P _(B)_ = P _(A)_ + P _(B_ ∩ _A)_ , and by Axiom 1, P _(B_ ∩ _A)_ ≥ 0. Therefore P _(B)_ is P _(A)_ plus a nonnegative quantity, and so is greater than or equal to P _(A)_ . ■ 

## **Corollary 3.1.1.** P _(A)_ ≤ 1 _for all events A._ 

_Proof._ In Theorem 3.1.5 take _B_ = _S_ . Since _A_ ⊂ _S_ for every event _A_ and P _(S)_ = 1 by Axiom 2, Theorem 3.1.5 gives P _(A)_ ≤ 1. ■ 

_Example 3.1.1 (Drawing a Card)._ For drawing a card at random from a deck of 52 cards, we consider the sample space _S_ made up of the 52 elementary events corresponding to the 52 possible choices of drawing any one of the cards. We assign 1 _/_ 52 as the probability of each of the elementary events, and for any compound event _A_ we define its probability P _(A_ ) as the number _n(A)_ of the elementary events that make up _A_ times 1 _/_ 52, that is, as 

**==> picture [206 x 21] intentionally omitted <==**

For example, the probability of drawing a spade is 13 · _(_ 1 _/_ 52 _)_ = 1 _/_ 4, since there are 13 spades and the drawing of each spade is an elementary event, the 13 of which make up the event _A_ = {a spade is drawn}. 

It is easy to verify our axioms for this case: 

1. Obviously, the assignment, Equation 3.2, makes every P _(A)_ nonnegative. 

2. P _(S)_ = 1, since _S_ is made up of all the 52 elementary events, and so P _(S)_ = 52 · _(_ 1 _/_ 52 _)_ = 1. 

3. By Theorem 2.1.1, for _k_ pairwise disjoint sets _A_ 1 _, A_ 2 _, . . . , Ak_ , Equation 2.2 gives 

**==> picture [277 x 22] intentionally omitted <==**

and, by Equation 3.2, Equation 3.3 becomes 

**==> picture [275 x 24] intentionally omitted <==**

40 3 Probabilities 

As we did in the special case of the above example, we can prove 

**Theorem 3.1.6 (Assignment of Probabilities in a Finite Sample Space).** _In a finite sample space we obtain a probability measure by assigning nonnegative numbers whose sum is 1 as probabilities of the elementary events and, for general A, by taking the sum of the probabilities of the elementary events that make up A as_ P _(A)._ 

_Example 3.1.2 (An Assignment of Unequal Probabilities)._ Let _S_ = { _s_ 1 _, s_ 2 _, s_ 3 _, s_ 4} and assign probabilities to the elementary events[2] as P _(s_ 1 _)_ = 1 _/_ 2, P _(s_ 2 _)_ = 1 _/_ 3, P _(s_ 3 _)_ = 1 _/_ 6, P _(s_ 4 _)_ = 0, and, for general _A_ , take as P _(A)_ the sum of the probabilities of the elementary events that make up _A_ . For instance, if _A_ = { _s_ 1 _, s_ 2}, then take P _(A)_ = 1 _/_ 2 + 1 _/_ 3 = 5 _/_ 6. We could easily verify the axioms for this assignment. 

How could we realize an experiment that corresponds to this probability space? One way of doing this would be to consider picking a number at random from the interval [0 _,_ 1] of real numbers (as random number generators do on computers, more or less) and letting _s_ 1 = [0 _,_ 1 _/_ 2 _)_ , _s_ 2 = [1 _/_ 2 _,_ 5 _/_ 6 _)_ , _s_ 3 = [5 _/_ 6 _,_ 1 _)_ , _s_ 4 = {1}. 

Theorem 3.1.6 has a very important special case, which we state as a corollary: 

**Corollary 3.1.2.** _If a sample space consists of n elementary events of equal probability, then this common probability is_ 1 _/n and, if an event A is the union of k elementary events, then_ P _(A)_ = _k/n._ 

It is customary to call the _k_ outcomes that make up _A_ the outcomes _favorable_ to _A_ , and to call _n_ the _total_ number of possible outcomes. Thus, for equiprobable elementary events, the assignment can be summarized as 

**==> picture [77 x 22] intentionally omitted <==**

For a long time this formula was considered to be the definition of P( _A_ ), and is still called the classical definition of probabilities. Example 3.1.1 provided an illustration of this: The probability of drawing a spade from a deck of 52 cards, if one card is drawn at random (i.e., with equal probability for each card), is 13 _/_ 52, since _k_ = 13 and _n_ = 52. 

Note, however, that the probability of drawing a spade is not 13 _/_ 52 under all conditions. Corollary 3.1.2 ensures this value only if all cards have the same probability of being drawn, which will not be true if the deck is not well shuffled or if we use some special method of drawing. In fact, there is no way of proving that all cards must have the same probability of being drawn, no matter how we do the shuffling and drawing. The equal probabilities in this case are assignments based on our experience. In every case, some probabilities must somehow be assigned, and the theory is only intended to show how to calculate certain probabilities and related quantities from others (also see the Introduction). For instance, Theorem 3.1.6 and its corollary 

> 2 It is customary to omit the braces in writing the probabilities of the elementary events, such as writing P _(s_ 1 _)_ instead of the correct, but clumsy, P _(_ { _s_ 1} _)_ . 

3.1 Relative Frequency and the Axioms of Probabilities 

41 

tell us how to calculate the probabilities of compound events from those of the elementary events. Thus, the so-called classical definition of probabilities is not really a definition by present-day standards, but a very useful formula for the calculation of probabilities in many cases. 

## **Exercises** 

**Exercise 3.1.1.** We draw a card at random from a deck of 52. Let _A_ = {the card drawn is a spade}, _B_ = {the card drawn is a face card}, _C_ = {the card drawn is a King}. Find: 

(a) P( _A_ ), 

(b) P( _B_ ), 

(c) P( _C_ ), 

- (d) P( _A_ ∩ _B_ ), 

- (e) P( _A_ ∪ _B_ ), 

- (f) P( _B_ ∩ _C_ ), 

- (g) P( _B_ ∩ _C_ ), 

- (h) P _(B_ ∪ _C)_ . 

**Exercise 3.1.2.** We throw two dice as in Example 1.3.3, a black one and a white one. If _b_ denotes the result of the throw of the black die, and _w_ that of the white die, then let _A_ = { _b_ + _w_ = 7} _, B_ = { _b_ ≤ 3} _, C_ = { _w >_ 4}. Find the eight probabilities listed in Exercise 3.1.1 above, but using this assignment of _A, B_ and _C_ . 

**Exercise 3.1.3.** Prove Theorem 3.1.2 using the axioms. 

**Exercise 3.1.4.** Prove that, for any two events _A_ and _B_ , P _(AB)_ ≥ P _(A)_ + P _(B)_ − 1. 

**Exercise 3.1.5.** When is P _(A_ − _B)_ = P _(A)_ − P _(B)_ ? Prove your answer, paying attention to events with zero probability (see also Example 3.1.2) other than ∅. 

**Exercise 3.1.6.** For any two events _A_ and _B_ , the expression _AB_ ∪ _AB_ is called their _symmetric difference_ and corresponds to the “exclusive or” of the corresponding statements, that is, to “one or the other but not both.” Find an expression for P _(AB_ ∪ _AB)_ in terms of P _(A)_ , P _(B)_ and P( _AB_ ) and prove it. 

**Exercise 3.1.7.** Prove, for arbitrary events and any integer _n >_ 1, 

- (a) P _(A_ ∪ _B)_ ≤ P _(A)_ + P _(B)_ , 

- (b) P _(A_ ∪ _B_ ∪ _C)_ ≤ P _(A)_ + P _(B)_ + P _(C)_ , (c) P _(_[�] _i[n]_ =1 _[A][i][)]_[ ≤][�] _i[n]_ =1[P] _[(][A][i][)]_[.] 

**Exercise 3.1.8.** Consider the sample space _S_ = { _a, b, c, d_ } and assign probabilities to the elementary events as P _(_ { _a_ } _)_ = 1 _/_ 7, P _(_ { _b_ } _)_ = 2 _/_ 7, P _(_ { _c_ } _)_ = 4 _/_ 7, P _(_ { _d_ } _)_ = 0. 

- (a) Compute the probabilities of all compound events, as described in Theorem 3.1.6. 

- (b) Find two sets _A_ and _B_ such that _AB_ ̸= _B_ , but P _(AB)_ = P _(B)_ . 

42 3 Probabilities 

## **3.2 Probability Assignments by Combinatorial Methods** 

In this section, we consider several examples of probability assignments to complex events, under the assumption that the elementary events are equiprobable. Thus, we use the classical definition and, because of the complexity of the problems, the combinatorial methods developed in Chapter 2. 

_Example 3.2.1 (Probability of Drawing two Given Cards)._ We draw two cards from a deck of 52 without replacement. What is the probability of drawing a King and an Ace without regard to order? 

We solve this problem in two ways. 

First, the total number of ways of drawing two cards with regard to order is 52·51 and there are 4[2] ways of drawing a King first and an Ace second, and another 4[2] ways of drawing an Ace first and a King second. Thus 

**==> picture [215 x 24] intentionally omitted <==**

The other way to solve this problem is to start by disregarding the order. Then the total number of possible outcomes is �522 �, which are again equally likely, and the number of ways of choosing one King out of four is �41� and of one Ace out of four also �41�. Thus, 

**==> picture [282 x 52] intentionally omitted <==**

the same as before. 

_Example 3.2.2 (Probability of Head and Tail)._ We toss two coins. What is the probability of obtaining one Head and one Tail? 

If we denote the outcome of the toss of the first coin by _H_ 1 and _T_ 1, and of the second by _H_ 2 and _T_ 2, then the possible outcomes of the toss of both are the sets { _H_ 1 _, H_ 2}, { _H_ 1 _, T_ 2}, { _T_ 1 _, H_ 2}, { _T_ 1 _, T_ 2}. These outcomes are equally probable, and the second and third ones are the favorable ones. Thus P(one _H_ and one _T )_ = 2 _/_ 4 = 1 _/_ 2. 

For two successive tosses of a single coin instead of simultaneous tosses of two coins, the possible outcomes could be listed exactly the same way, with _H_ 1 and _T_ 1 denoting the result of the first toss, and _H_ 2 and _T_ 2 that of the second toss, or more simply as _H H, HT, T H_ , and _T T_ , and so the probabilities remain the same. 

Notice, that we cannot solve this problem by the alternate method of combining the ordered pairs into unordered ones, as in Example 3.2.1, since { _HH_ }, { _HT, TH_ }, and { _TT_ } are not equally likely. Their probabilities are 1 _/_ 4, 1 _/_ 2 and 1 _/_ 4, respectively. By ignoring the inequality of the probabilities of the elementary events we would get P(one _H_ and one _T )_ = 1 _/_ 3, which is incorrect. 

3.2 Probability Assignments by Combinatorial Methods 

43 

_Example 3.2.3 (Six Throws of a Die)._ A die is thrown six times. What is the probability of obtaining at least one six? (In such problems, with coins, cards and dice, it is always assumed that all elementary outcomes are equally likely.) 

It is easiest to calculate this probability by using Theorem 3.1.4, that is, from P(at least one six) = 1 − P(no six). Now the total number of possible (ordered) outcomes is 6[6] , and since on each throw there are 5 ways of obtaining something other than six, in six throws we can get numbers other than six in 5[6] ways. Thus, P(at least one six _)_ = 1 − 5[6] _/_ 6[6] ≈ 0 _._ 665. 

Notice, that in this problem, as in the previous one, we must use ordered outcomes, because the unordered ones would not be equally likely, which is a prerequisite for computing probabilities by the classical definition. 

_Example 3.2.4 (Sampling Good and Bad Items without Replacement)._ In a batch of _N_ manufactured items there are _N_ 1 good ones and _N_ 2 defective ones, with _N_ 1+ _N_ 2 = _N_ . We choose a random sample of _n_ items _without replacement_ , that is, once an item is chosen, we take it out of the pool from which the next items are picked. Here _n_ is called the _size of the sample_ . We ask: What is the probability of the sample having _n_ 1 good items and _n_ 2 bad ones, where _n_ 1 + _n_ 2 = _n_ ? 

We solve this problem with unordered selections. (It could be done with ordered selections as well, see Exercise 3.2.18.) The total number of equally probable ways _N_ of choosing _n_ items out of _N_ different ones is � _n_ �, the number of ways of choosing _n_ 1 good ones out of _N_ 1 is � _Nn_ 11�, and that of _n_ 2 defectives out of _N_ 2 is � _Nn_ 22�. Thus, the required probability is given by 

**==> picture [235 x 52] intentionally omitted <==**

We have used the notation _p(n_ 1; _n, N_ 1 _, N_ 2 _)_ for this probability, since it is the probability of the sample containing _n_ 1 good items under the given experimental data of sample size _n_ , and _N_ 1 and _N_ 2 good and bad items in the total population ( _n_ 2 is given by _n_ − _n_ 1). The variable _n_ 1 can take on any nonnegative integer value satisfying _n_ 1 ≤ _n_ , _n_ 1 ≤ _N_ 1 and _n_ − _n_ 1 ≤ _N_ 2, that is, max _(_ 0 _, n_ − _N_ 2 _)_ ≤ _n_ 1 ≤ min _(n, N_ 1 _)_ . (See Exercise 3.2.19.) Since the events described by the different values of _n_ 1 are mutually exclusive and their union is the sure event, the above probabilities sum to 1 as _n_ 1 varies from max _(_ 0 _, n_ − _N_ 2 _)_ to min _(n, N_ 1 _)_ , for any fixed values of _n_ , _N_ 1 and _N_ 2. (Also see Equation 2.33.) Thus, the above formula describes how the total probability 1 is distributed over the events corresponding to the various values of _n_ 1. 

Whenever we give the probabilities of disjoint events whose union is the whole sample space, we call such an assignment of probabilities a _probability distribution_ . The distribution just given is called the _hypergeometric distribution_ with parameters _n_ , _N_ 1 and _N_ 2. 

_Example 3.2.5 (Sampling with Replacement)._ Let us modify the previous problem by asking what the probability of obtaining _n_ 1 good items is if we choose a random 

44 3 Probabilities 

sample of _n_ items _with replacement_ from _N_ 1 good items and _N_ 2 bad ones, that is, we choose one item at a time, note whether it is good or bad, and replace it in the population before choosing the next one. 

Since in each of the _n_ steps of the sampling we have _N_ = _N_ 1+ _N_ 2 items to choose from, the total number of equally probable elementary events is _N[n]_ . Next, we must count how many of these are favorable, that is, how many elementary events have _n_ 1 good items and _n_ 2 bad ones. Now, at each of the _n_ steps of the sampling, we can choose either a good or a bad item, but in _n_ 1 of them, we must choose a good one. _n_ We can choose these _n_ 1 steps in � _n_ 1� ways. Then at each of these _n_ 1 steps we have a choice of _N_ 1 items, and at each of the remaining _n_ 2 = _n_ − _n_ 1 steps a choice of _N_ 2 items, for a total of _N_ 1 _[n]_[1][·] _[ N][ n]_ 2[2][choices. Thus the required probability is] 

**==> picture [238 x 36] intentionally omitted <==**

If we write _N[n]_ = _N[n]_[1][+] _[n]_[2] = _N[n]_[1] _N[n]_[2] , and replace _n_ 2 by _n_ − _n_ 1, then we can write the above formula as 

**==> picture [259 x 25] intentionally omitted <==**

Here _N_ 1 _/N_ is the probability of choosing a good item at any given step, and _N_ 2 _/N_ is that of choosing a bad item. It is customary to denote these probabilities by _p_ and _q_ (with _p_ + _q_ = 1), and then the required probability of obtaining _n_ 1 good items can be written as 

**==> picture [228 x 25] intentionally omitted <==**

Since these probabilities are the terms of the expansion of _( p_ + _q)[n]_ by the binomial theorem, and they are the probabilities of disjoint events (the different values of _n_ 1) whose union is the sure event, they are said to describe the so-called _binomial distribution_ with parameters _n_ and _p_ . 

It is easy to check that, indeed, 

**==> picture [244 x 28] intentionally omitted <==**

_Example 3.2.6 (The Birthday Problem)._ What is the probability that at least two people, out of a given set of _n_ persons, for 2 ≤ _n_ ≤ 365, have the same birthday? Disregard February 29, and assume that the 365 _[n]_ possible birthday combinations are equally likely. 

If all the _n_ persons had different birthdays, then there would be 365 choices for the birthday of the first person, 364 for that of the second, and so on. Thus, 

**==> picture [199 x 21] intentionally omitted <==**

45 

3.2 Probability Assignments by Combinatorial Methods 

It is interesting and very surprising that this probability is about 0.5 for as few as 23 people, and about 0.99 for 60 people. 

_Example 3.2.7 (Seating Men and Women). m_ men and _n_ women are seated at random in a row on _m_ + _n_ chairs, with _m_ ≤ _n_ . What is the probability that no men sit next to each other? 

The total number of possible arrangements is _(m_ + _n)_ ! and the number of favorable arrangements can be obtained as follows. 

Consider any arrangement of the _n_ women in a row. Then there are _n_ + 1 spaces between or around them, from which we must choose _m_ for the men. Thus, we have � _nm_ +1� choices for the seats of the men once the women’s order is set. For any of the just counted choices, the men can be ordered in _m_ ! ways and the women in _n_ ! ways, _n_ +1 and so the number of favorable arrangements is � _m_ � _m_ ! _n_ !. Hence 

**==> picture [263 x 27] intentionally omitted <==**

_Example 3.2.8 (Four of a Kind in Poker)._ In a variant of the game of poker, players bet on the value of a five-card hand dealt to them from a standard 52-card deck. The value of the hand is determined by the type of combination of cards. In playing the game, it is helpful to know the probabilities of various combinations. In “four of a kind,” the player’s hand consists of all four cards of a certain kind, say all four Aces, plus one other card. The probability of being dealt four of a kind can be computed with both ordered and unordered selection, because the unordered selections are equiprobable, each consisting of 5! ordered selections. 

With ordered selection, the total number of possible hands is 52 _P_ 5 and the number of favorable hands is 13 · 48 · 5!, since the four like cards can be chosen 13 ways, the odd card can be any one of the remaining 48 cards, and any one of the 5! orders of dealing the same cards results in the same hand. Thus, 

**==> picture [256 x 24] intentionally omitted <==**

With unordered selection, the total number of possible hands is �525 � (these hands are now equally likely), and the number of favorable hands is 13 · 48, since the four like cards can be chosen 13 ways and the odd card can be any one of the remaining 48 cards. (Now we do not multiply by 5! because the order does not matter.) Thus 

**==> picture [225 x 38] intentionally omitted <==**

_Example 3.2.9 (Two Pairs in Poker Dice)._ The game of poker dice is similar to poker, but uses dice instead of cards. We want to find the probability of obtaining two pairs with five dice, that is, a combination of the type _x, x, y, y, z_ in any order, with _x, y, z_ being distinct numbers from 1 to 6. 

46 3 Probabilities 

Now the total number of possible outcomes is 6[5] . (For this problem, we must use ordered outcomes, because the unordered ones would not be equally likely.) For 6 the favorable cases, the numbers _x_ and _y_ can be chosen �2� = 15 ways, and the number _z_ four ways. Furthermore, the number of ways _x, x, y, y, z_ can be ordered is 5 �2 _,_ 2 _,_ 1� = 30. Thus, 

**==> picture [238 x 22] intentionally omitted <==**

## **Exercises** 

**Exercise 3.2.1.** From a deck of cards use only _AS, AH, K S, K H_ and choose two of these cards without replacement. 

- (a) List all possible ordered pair outcomes. 

- (b) Using the above, find the probability of obtaining an Ace and a King in either order. 

- (c) Find the same probability by using unordered pairs. 

- (d) Explain why the unordered pairs have equal probabilities unlike those in Example 3.2.2. 

**Exercise 3.2.2.** If in Exercise 3.2.1 the drawing is done with replacement, find the probability of obtaining an Ace and a King. Can you find this probability by counting unordered pairs? Explain. 

**Exercise 3.2.3.** Explain why in Example 3.2.3 we did not get P(at least one six) = 1, in spite of the fact that on each throw the probability of getting a six is 1 _/_ 6, and 6 times 1 _/_ 6 is 1. 

**Exercise 3.2.4.** What is the probability that a 13-card hand dealt from a deck of 52 cards will contain 

- (a) the Queen of spades, 

- (b) five spades and 8 cards from other suits, 

- (c) five spades, five hearts, two diamonds and the Ace of clubs? 

**Exercise 3.2.5.** Three dice are rolled. What is the probability that they show different numbers? 

**Exercise 3.2.6.** _m_ men and _n_ women are seated at random in a row on _m_ + _n_ chairs. What is the probability that all the men sit next to each other? 

**Exercise 3.2.7.** _m_ men and _n_ women are seated at random around a round table on _m_ + _n_ chairs. What is the probability that all the men sit next to each other? 

**Exercise 3.2.8.** An elevator in a building starts with 6 people and stops at 8 floors. Assuming that all permutations of the passengers getting off at various floors are equally likely, find the probability that at least two of them get off on the same floor. 

3.2 Probability Assignments by Combinatorial Methods 

47 

**Exercise 3.2.9.** In the Massachusetts Megabucks game, a player selects 6 distinct numbers from 1 to 42 on a ticket, and the Lottery Commission draws 6 distinct numbers at random from 1 to 42. If all the player’s numbers match the drawn ones, then s/he wins the jackpot and, if 5 numbers match, then a smaller prize is won. Find the probability of each event. 

**Exercise 3.2.10.** A random sample of size 10 is chosen from a population of 100 without replacement. If _A_ and _B_ are two individuals among the 100, what is the probability that the sample will contain 

- (a) both, 

- (b) neither, 

- (c) _A_ , 

- (d) either _A_ or _B_ , but not both? 

Simplify the answers. 

**Exercise 3.2.11.** Three integer digits _(_ 0 _,_ 1 _, . . . ,_ 9 _)_ are chosen at random with repetitions allowed. What is the probability that 

- (a) exactly one digit will be even, 

- (b) exactly one digit will be less than 3, 

- (c) exactly two digits will be divisible by 3? 

**Exercise 3.2.12.** Two cards are dealt from _n_ decks of 52 cards mixed together. (Mixing several decks is common in the game of twenty-one in casinos.) Find the probability of getting a pair, that is, two cards of the same denomination, for _n_ = 1 _,_ 2 _,_ 4 _,_ 6 _,_ 8. 

**Exercise 3.2.13.** Compute the probability that a poker hand (five cards) dealt from a deck of 52 cards contains five different denominations (that is, no more than one of each kind: no more than one ace, one 2, etc.). 

**Exercise 3.2.14.** Compute the probability that a poker hand dealt from a deck of 52 cards contains two pairs. 

**Exercise 3.2.15.** Compute the probability that a poker hand dealt from a deck of 52 cards is a full house, that is, contains a pair and a triple (that is, _x, x, y, y, y_ ). 

**Exercise 3.2.16.** Compute the probability that in poker dice we get four of a kind. 

**Exercise 3.2.17.** Compute the probability that in poker dice we get a full house. 

**Exercise 3.2.18.** Show combinatorially that the probability in Example 3.2.4 can be obtained by using ordered selections as 

**==> picture [257 x 37] intentionally omitted <==**

and show algebraically that this quantity equals the one obtained in Equation 3.7. 

48 3 Probabilities 

**Exercise 3.2.19.** Prove that the four inequalities 0 ≤ _n_ 1 ≤ _n_ , _n_ 1 ≤ _N_ 1 and _n_ − _n_ 1 ≤ _N_ 2, together, are equivalent to the double inequality max _(_ 0 _, n_ − _N_ 2 _)_ ≤ _n_ 1 ≤ min _(n, N_ 1 _)_ . 

**Exercise 3.2.20.** A 13-card hand is dealt from a standard deck of 52 cards. What is the probability that 

(a) it contains exactly 3 spades and all four Aces, 

(b) at least 3 of each suit? 

## **3.3 Independence** 

The calculation of certain probabilities is greatly facilitated by the knowledge of any relationships, or lack thereof, between the events under consideration. In this section we want to examine the latter case, that is, the case in which the occurrence of one event has no influence on the probability of the other’s occurrence. We want to call such events independent of each other, and want to see how this is reflected in the probabilities. We begin with two examples. 

_Example 3.3.1 (Repeated Tosses of Two Coins)._ Suppose we toss two coins repeatedly. We describe this experiment by the sample space _S_ = { _HH, HT, TH, TT_ }, and want to estimate the relative frequency of _HH_ . Of course, we know that it should be about 1 _/_ 4, but we want to look at this in a novel way. We can argue that the first coin shows _H_ in about 1 _/_ 2 of the trials, and since the outcome of the first coin’s toss does not influence that of the second, the second coin shows _H_ in not only about 1 _/_ 2 of all trials, but also among those in which the first coin turned up _H_ . Thus, _HH_ occurs in about of 1 _/_ 2 of 1 _/_ 2, that is, in about 1 _/_ 4 of the trials. So P _(HH)_ = P(the first coin shows up _H_ ) · P(the second coin shows up _H_ ), that is, the probability of both events occurring equals the product of the probabilities of the separate events. If we denote the event {the first coins shows _H_ } = { _HH, HT_ } by _A_ , and the event {the second coin shows _H_ } = { _HH, TH_ } by _B_ , then { _HH_ } = _A_ ∩ _B_ , and the above result can be written as P( _AB_ ) = P( _A_ )·P( _B_ ). 

_Example 3.3.2 (Two Dice)._ We throw two dice, a black and a white one. The probability of neither of them showing a six is 5[2] _/_ 6[2] , which can be written as _(_ 5 _/_ 6 _)_ · _(_ 5 _/_ 6 _)_ . Now P( _b_ ̸= 6 _)_ = 5 _/_ 6, P( _w_ ̸= 6 _)_ = 5 _/_ 6, and so P( _b_ ̸= 6 and _w_ ̸= 6) = P( _b_ ̸= 6)·P( _w_ ̸= 6). 

Again, the probability of both one event and the other occurring equals the product of the probabilities of the two events. This relation is illustrated by the diagram of Figure 3.1 in which the one shading represents { _b_ ̸= 6}, the other { _w_ ̸= 6}, and the doubly shaded 5 × 5 square represents { _b_ ̸= 6 and _w_ ̸= 6} = { _b_ ̸= 6} ∩{ _w_ ̸= 6}. If we consider the length of each side of the big square to be one unit, then the length of the segment corresponding to _b_ ̸= 6 is 5 _/_ 6, which is also the area of the corresponding vertical strip of 5 · 6 = 30 small squares. Thus, both this length and area have the same measure as the probability of { _b_ ̸= 6}. (The length can be thought of as 

3.3 Independence 49 

**==> picture [132 x 134] intentionally omitted <==**

**Fig. 3.1.** 

representing the probability of { _b_ ̸= 6} in the 6-point sample space for _b_ alone, and the area as representing P( _b_ ̸= 6) in the 36-point sample space for _b_ and _w_ together.) Similarly P( _w_ ̸= 6) shows up as a vertical length of 5 _/_ 6 units, and also as the area of the corresponding horizontal 6 × 5 strip. P( _b_ ̸= 6 and _w_ ̸= 6) shows up only as an area, namely that of the corresponding 5 × 5 square. 

From these examples, we abstract the following definition: 

**Definition 3.3.1 (Independence of Two Events).** Two events _A_ and _B_ are said to be (statistically) independent[3] if 

**==> picture [214 x 9] intentionally omitted <==**

The main use of this definition is in the assignment of probabilities to the joint occurrence of pairs of events that we know are independent in the every-day sense of the word. Using this definition, we make them statistically independent, too, as in the following example. 

_Example 3.3.3 (Distribution of Voters)._ Assume that the distribution of voters in a certain city is as described in the two tables below. 

|Party affliation:|Party affliation:|Republican|Republican|Democrat|Democrat|Independent|
|---|---|---|---|---|---|---|
|% of all voters:||25||40||35|
||Age group:<br>Under 30<br>30 to 50<br>Over 50<br>% of all voters:<br>30<br>40<br>30||||||
||Age group:||Under 30||30 to 50|Over 50|
||% of all voters:||30||40|30|



> 3 Note that, terminology notwithstanding, it is the events with their probabilities that are defined to be independent here, not just the events themselves. 

50 3 Probabilities 

The probability of a randomly picked voter belonging to a given group is the decimal fraction corresponding to the group’s percentage in the table, and the two tables each describe a probability distribution on the sample spaces _S_ 1 = {Republican, Democrat, Independent} and _S_ 2 = {Under 30, 30 to 50, Over 50}, respectively. 

Assuming that party affiliation is independent of age, we can find each of the nine probabilities of a randomly picked voter belonging to a given possible classification according to party _and_ age. These probabilities can be obtained according to Definition 3.3.1 by multiplying the probabilities (that were given as percentages) of the previous tables. The products are listed in the next table, describing a probability distribution on the sample space _S_ = _S_ 1 × _S_ 2. 

|Age\Party|Republican|Democrat|Independent|Anyaffliation|
|---|---|---|---|---|
|Under 30|0.075|0.12|0.105|0.30|
|30 to 50|0.10|0.16|0.14|0.40|
|Over 50|0.075|0.12|0.105|0.30|
|Any age|0.25|0.40|0.35|1|



The probabilities in this table are called the _joint probabilities_ of party affiliation and age group, and the probabilities given in the first two tables are called the _marginal probabilities_ of the two-way classification, because they are equal to the probabilities in the margins of the last table. For instance, P(any age ∩ Republican) = 0.25 in the nine-element sample space _S_ = _S_ 1 × _S_ 2, equals P(Republican) = 0.25 in the three-element sample space _S_ 1. Notice that the marginal probabilities are the row and column sums of the joint probabilities of the nine elementary events, and all add up to 1, of course. 

The notion of independence can easily be extended to more than two events: 

**Definition 3.3.2 (Independence of Several Events).** Let _A_ 1 _, A_ 2 _, . . ._ be any events. We say that they are independent (of each other), if for all possible sets of two or more of them, the probability of the intersection of the events in the set equals the product of the probabilities of the individual events in the set, that is, 

**==> picture [264 x 24] intentionally omitted <==**

**==> picture [4 x 10] intentionally omitted <==**

Note that it is not enough to require the product formula just for the intersections of all pairs of events or just for the intersection of all the events under consideration, but we must require it for the intersections of all possible combinations. (See Exercises 3.3.3 and 3.3.4.) 

A frequent misconception is to think that independence is a property of individual events. _No_ : it is a relation among the members of a set of at least two events. 

3.3 Independence 51 

We can use this definition to derive the formula of the binomial distribution anew in a very general setting: 

_Example 3.3.4 (Binomial Distribution)._ Consider an experiment that consists of _n_ trials. In each trial we have 

1. two possible outcomes, which we call success and failure, 

2. the trials are independent of each other and, 

3. the probability of success is the same number _p_ in each trial, while the probability of failure is _q_ = 1 − _p_ . 

Such trials are called Bernoulli trials.[4] We ask for the probability _b(k_ ; _n, p)_ of obtaining exactly _k_ successes in the _n_ trials. Now, by the assumed independence, the probability of having _k_ successes and _n_ − _k_ failures in any fixed order is _p[k] q[n]_[−] _[k]_ , _n_ and since the _k_ successes and _n_ − _k_ failures can be ordered in � _k_ � mutually exclusive ways, 

**==> picture [221 x 25] intentionally omitted <==**

Thus we have obtained the same binomial distribution as in Example 3.2.5, but in a more general setting. 

The great importance of this distribution stems from the many possible applications of its scheme. Success and failure can mean Head or Tail in coin tossing, winning or losing in any game, curing a patient or not in a medical experiment, people answering yes or no to some question in a poll, people with life insurance surviving or dying, etc. 

_Example 3.3.5 (de M´er´e’s Paradox)._ In the seventeenth century a French nobleman, the Chevalier de M´er´e, posed the following question to the famous mathematician Blaise Pascal: If you throw a die four times, he said, gamblers know from experience that the probability of obtaining at least one six is a little more than 1 _/_ 2, and if you throw two dice twenty-four times, the probability of getting at least one double-six is a little less than 1 _/_ 2. How is it possible that you do not get the same probability in both cases, in view of the fact that P(double-six for a pair of dice _)_ = 1 _/_ 36 = _(_ 1 _/_ 6 _)_ ·P(a six for a single die), but you compensate for the factor of 1 _/_ 6 by throwing not 4 but 6 · 4 = 24 times when using two dice? 

Well, the facts do not lie, and so there must be a mistake in the argument. Indeed, there is one in the last step: If we multiply the number of throws by 6, the probability of getting at least one double-six is not 6 times what it is in 4 throws or 24 times what it is in one throw.[5] 

- 4 Named after one of the founders of the theory of probability, Jacob Bernoulli (1654–1705), the most prominent member of a Swiss family of at least six famous mathematicians. 

> 5 Note, however, that such a multiplication rule does hold for expected values. In this case, the expected number of double-sixes in _n_ throws is _n_ times the expected number in one throw, as we shall see in Section 5.1. 

52 3 Probabilities 

Applying de M´er´e’s argument to throws of a single die, we can see at once that such multiplication must be wrong: If we throw one die six times, then his reasoning would give for the probability of getting at least one six 6 · _(_ 1 _/_ 6 _)_ = 1, and if we throw seven times, the probability of at least one six would be 7 · _(_ 1 _/_ 6 _) >_ 1; clearly impossible. The source of the error lies in the inappropriate use of the additivity axiom, since the events _Ai_ = “the _i_ th throw yields six,” for _i_ = 1 _,_ 2 _,_ 3 _,_ 4, are not mutually exclusive, and so P(at least one six in four throws of a single die) = P( _A_ 1 ∪ _A_ 2 ∪ _A_ 3 ∪ _A_ 4) is not equal to P( _A_ 1 _)_ + P( _A_ 2 _)_ + P( _A_ 3 _)_ + P( _A_ 4 _)_ = 4 · _(_ 1 _/_ 6 _)_ . 

Similarly, the events _Bi_ = “the _i_ th throw yields a double-six for a pair of dice,” for _i_ = 1 _,_ 2 _, . . . ,_ 24, are not mutually exclusive, and so P(at least one double-six in 24 throws of a pair of dice) = P( _B_ 1 ∪ _B_ 2 ∪· · · ∪ _B_ 24 _)_ ̸= 24 · _(_ 1 _/_ 36 _)_ = 2 _/_ 3. 

We could write correct formulas for P( _A_ 1∪ _A_ 2∪ _A_ 3∪ _A_ 4) and P( _B_ 1∪ _B_ 2∪· · ·∪ _B_ 24 _)_ along the lines of Theorem 3.1.3, but it is easier to compute the required probabilities by complementation: P(at least one six in four throws of a single die _)_ = 1− P(no six in four throws of a single die _)_ = 1 − _(_ 5 _/_ 6 _)_[4] ≈ 0 _._ 5177. Similarly, P(at least one double-six in twenty-four throws of a pair of dice _)_ = 1− P(no double-six in twenty-four throws of a pair of dice _)_ = 1 − _(_ 35 _/_ 36 _)_[24] ≈ 0 _._ 4914. ♦ 

In closing this section, let us mention that the marginal probabilities do not determine the joint probabilities without some assumption like independence, that is, it is possible to have different joint probabilities with the same marginals. For instance, the joint probability distribution in the following example has the same marginals as the one in Example 3.3.3. 

_Example 3.3.6 (Another Distribution of Voters)._ Let the joint distribution of voters in a certain city be described by the table below. 

|Age\Party|Republican|Democrat|Independent|Any affliation|
|---|---|---|---|---|
|Under 30|0.05|0.095|0.155|0.30|
|30 to 50|0.075|0.21|0.115|0.40|
|Over 50|0.125|0.095|0.08|0.30|
|Any age|0.25|0.40|0.35|1|



It is easy to check that the various ages and party affiliations are not independent of each other. For instance, P(Under 30)P(Republican) = 0 _._ 30 · 0 _._ 25 = 0 _._ 075, while P(Under 30 and Republican _)_ = 0 _._ 05. 

## **Exercises** 

**Exercise 3.3.1.** Three dice are thrown. Show that the events _A_ = {the first die shows an even number} and _B_ = {the sum of the numbers on the second and third dice is even} are independent. 

53 

3.3 Independence 

**Exercise 3.3.2.** If _b_ and _w_ stand for the results of a throw of two dice, show that the events _A_ = { _b_ + _w <_ 8} and _B_ = { _b_ = 3 or 4} are statistically independent (although it is difficult to see why they should be in the usual sense of the word). 

**Exercise 3.3.3.** Toss two dice. Let _A_ = { _b <_ 4} _, B_ = { _b_ = 3 _,_ 4, or 5} and _C_ = { _b_ + _w_ = 9}. Show that these events are not independent pairwise, but P _(A_ ∩ _B_ ∩ _C)_ = P(A _)_ P( _B_ )P( _C_ ). 

**Exercise 3.3.4.** Toss two coins. Let _A_ = { _HH, HT_ }, _B_ = { _TH, HH_ } and _C_ = { _HT, TH_ }. Show that these events are independent pairwise, but P( _A_ ∩ _B_ ∩ _C)_ ̸= P( _A_ )P( _B_ )P( _C_ ). 

**Exercise 3.3.5.** Let _A_ and _B_ be independent events. Show that 

- (a) _A_ and _B_ are also independent, and so are 

- (b) _A_ and _B_ . 

- **Exercise 3.3.6.** (a) Can two independent events with nonzero probabilities be mutually exclusive? 

- (b) Can two mutually exclusive events with nonzero probabilities be independent? (Prove your answers.) 

**Exercise 3.3.7.** A coin is tossed five times. Find the probabilities of obtaining exactly 0 _,_ 1 _,_ 2 _,_ 3 _,_ 4, and 5 heads, and plot them in a coordinate system. 

**Exercise 3.3.8.** A die is thrown six times. Find the probabilities of obtaining 

- (a) exactly 4 sixes, 

- (b) exactly 5 sixes, 

- (c) exactly 6 sixes, 

- (d) at least 4 sixes, 

- (e) at most 3 sixes. 

**Exercise 3.3.9.** An urn contains 5 red, 5 white, and 5 blue balls. We draw six balls independently, one after the other, with replacement. What is the probability of obtaining 2 of each color? 

**Exercise 3.3.10.** Let _A, B_ , and _C_ be independent events for which _A_ ∪ _B_ ∪ _C_ = _S_ . What are the possible values of P( _A_ ), P( _B_ ), and P( _C_ )? 

**Exercise 3.3.11.** Let _A, B_ , and _C_ be pairwise independent events and _A_ be independent of _B_ ∪ _C_ . Prove that _A, B_ , and _C_ are totally independent. 

**Exercise 3.3.12.** Let _A, B_ , and _C_ be pairwise independent events and _A_ be independent of _BC_ . Prove that _A, B_ , and _C_ are totally independent. 

54 3 Probabilities 

## **3.4 Conditional Probabilities** 

In this section, we discuss probabilities if certain events are known to have occurred. We start by considering two examples. 

_Example 3.4.1 (Relative Frequencies in Repeated Tossings of Two Coins)._ Suppose we toss two coins _n_ = 10 times, and observe the following outcomes: _HT_ , _TT_ , _HT_ , _HH_ , _TT_ , _HH_ , _HH_ , _HT_ , _TH_ , _HT_ . 

If we denote the event that the first coin shows _H_ by _A_ , and the event that the second coin shows _H_ by _B_ , then _A_ occurs _n A_ = 7 times, _B_ occurs _n B_ = 4 times, and _A_ ∩ _B_ occurs _n AB_ = 3 times. The relative frequencies of these events are _f A_ = 7 _/_ 10, _f B_ = 4 _/_ 10, and _f AB_ = 3 _/_ 10. 

Let us now ask the question: What is the relative frequency of _A_ among the outcomes in which _B_ has occurred? Then we must relate the number _n AB_ of occurrences of _A_ among these outcomes to the total number _n B_ of outcomes in which _B_ has occurred. Thus, if we denote this relative frequency by _f A_ | _B_ , then we have 

**==> picture [204 x 24] intentionally omitted <==**

We call _f A_ | _B_ the conditional relative frequency of _A_ , given _B_ (or, under the condition _B_ ). It is very simply related to the old “unconditional” relative frequencies: 

**==> picture [233 x 24] intentionally omitted <==**

According to this example, we would want to define conditional probabilities in an analogous manner by P( _A_ | _B)_ = P _(AB)/_ P _(B)_ , for any events _A_ and _B_ with P( _B)_ ̸= 0. Indeed, this is what we shall do, but let us see another example first. 

_Example 3.4.2 (Conditional Probabilities for Randomly Picked Points)._ Assume that we pick a point at random from those shown in Figure 3.2. If P( _A_ ), P( _B_ ) and P( _AB_ ) denote the probabilities of picking the point from _A_ , _B_ and _A_ ∩ _B_ respectively, then P( _A)_ = 5 _/_ 10, P( _B)_ = 4 _/_ 10, P _(AB)_ = 3 _/_ 10. If we restrict our attention to only those trials in which _B_ has occurred, that is, if we know that the point has been picked from 

**==> picture [145 x 90] intentionally omitted <==**

**Fig. 3.2.** 

55 

3.4 Conditional Probabilities 

_B_ , then obviously we want to define the conditional probability P( _A_ | _B_ ) of _A_ given _B_ as 3 _/_ 4, that is, as P _(A_ | _B)_ = P _(AB)/_ P _(B)_ again. 

These examples lead us to 

**Definition 3.4.1 (Conditional Probability).** Let _A_ and _B_ be arbitrary events in a given sample space, with P _(B)_ ̸= 0. Then we define the conditional probability of _A_ , given _B_ , as 

**==> picture [207 x 24] intentionally omitted <==**

Notice that actually every probability may be regarded as a conditional probability, with the condition _S_ , since 

**==> picture [240 x 24] intentionally omitted <==**

Conversely, every conditional probability P( _A_ | _B_ ) may be regarded as an unconditional probability in a new, reduced sample space, namely in _B_ , in place of _S_ . (This fact is clearly true in sample spaces with equally likely outcomes, as in Example 3.4.2 but, in general, it needs to be proved from Definition 3.4.1. It will be the subject of Theorem 3.4.1 below.) 

Let us see some further examples. 

_Example 3.4.3 (Two Dice)._ Two dice are thrown. What is the probability that the sum of the numbers that come up is 2 or 3, given that at least one die shows a 1? 

Let us call these events _A_ and _B_ , that is, let _A_ = { _(_ 1 _,_ 1 _), (_ 1 _,_ 2 _), (_ 2 _,_ 1 _)_ } and _B_ = { _(_ 1 _,_ 1 _), (_ 1 _,_ 2 _), (_ 1 _,_ 3 _), (_ 1 _,_ 4 _), (_ 1 _,_ 5 _), (_ 1 _,_ 6 _), (_ 2 _,_ 1 _), (_ 3 _,_ 1 _), (_ 4 _,_ 1 _), (_ 5 _,_ 1 _), (_ 6 _,_ 1 _)_ }. Then _AB_ = _A_ , and so P( _AB)_ = 3 _/_ 36, P( _B)_ = 11 _/_ 36 and, by the definition of conditional probabilities, P _(A_ | _B)_ = _(_ 3 _/_ 36 _)/(_ 11 _/_ 36 _)_ = 3 _/_ 11. 

We could also have obtained this result directly, as the unconditional probability of the three-point event _A_ in the eleven-point sample space _B_ . 

**Warning:** We must be careful not to confuse the probability P( _AB_ ) of _A_ and _B_ occurring jointly (or as we say, their joint probability) with the conditional probability P( _A_ | _B_ ). In the above example, for instance, it would be incorrect to assume that the probability of the sum being 2 or 3, if one die shows a 1, is 3 _/_ 36 since, under that condition, the 3 favorable cases must be related to a total of 11 cases, rather than to all 36. 

_Example 3.4.4 (Sex of Children in Randomly Selected Family)._ From all families with three children, we select one family at random. What is the probability that the children are all boys, if we know that a) the first one is a boy, and b) at least one is a boy? (Assume that each child is a boy or a girl with probability 1/2, independently of each other.) 

The sample space is _S_ = { _bbb_ , _bbg_ , _bgb_ , _bgg_ , _gbb_ , _gbg_ , _ggb_ , _ggg_ } with 8 equally likely outcomes. The sample points are the possible types of families, with 

56 3 Probabilities 

the children listed in the order of their births; for instance, _bgg_ stands for a family in which the first child is a boy and the other two are girls. 

The reduced sample space for Part a) is { _bbb_ , _bbg_ , _bgb_ , _bgg_ }, and so P(all are boys | the first one is a boy _)_ = 1 _/_ 4. Similarly, the reduced sample space for Part b) is { _bbb_ , _bbg_ , _bgb_ , _bgg_ , _gbb_ , _gbg_ , _ggb_ }, and so P(all are boys | at least one is a boy _)_ = 1 _/_ 7. 

It may seem paradoxical that the two answers are different. After all, if we know that one child is a boy, what does it matter whether it is the first one we know this about or about any one of the three? But in the first case we know more: we know not just that one child is a boy, but also that it is the first one who is a boy. Thus, in the first case the reduced sample space is smaller than in the second case, and consequently the denominator of the conditional probability is smaller, while the numerator is the same. 

_Example 3.4.5 (The Sex of a Sibling of a Randomly Selected Child)._ From all families with two children, we select one child at random. If the selected child is a boy, what is the probability that he comes from a family with two boys? (Assume that each child is a boy or a girl with probability 1/2, independently of each other.) 

The main difference between this example and the preceding one is that there we selected a family and here we select a child. Thus, here the sample points must be children, not families. We denote the child to be selected by **b** or **g** , but we also want to indicate the type of family he or she comes from. So, denoting the other child by _b_ or _g_ , we write, for instance, **b** _b_ for a boy with a younger brother, _g_ **b** for a boy with an older sister, etc. Thus, we use the sample space _S_ = { **b** _b,_ **b** _g,_ **g** _b,_ **g** _g, b_ **b** _, g_ **b** _, b_ **g** _, g_ **g** } with 8 equally likely outcomes, which denote the eight different types of child that can be selected. The reduced sample space for which the selected child is a boy is { **b** _b,_ **b** _g, b_ **b** _, g_ **b** }, and so P(both children of the family are boys | the selected child is a boy _)_ = 2 _/_ 4 = 1 _/_ 2. 

We may also solve this problem by ignoring the birth order. Then _S_ = { **b** _b,_ **b** _g,_ **g** _b,_ **g** _g_ }, where **b** _b_ stands for a boy with a brother, **b** _g_ for a boy with a sister, etc. Now the reduced sample space is { **b** _b,_ **b** _g_ }. Hence P(both children of the family are boys | the selected child is a boy _)_ = 1 _/_ 2 again. ♦ 

The definition of conditional probability is often used in the multiplicative form 

**==> picture [214 x 10] intentionally omitted <==**

for the assignment of probabilities to joint events, much as we used the definition of independence for that purpose. Let us show this use in some examples. 

_Example 3.4.6 (Dealing two Aces)._ Two cards are dealt without replacement from a regular deck of 52 cards. Find the probability of getting two Aces. 

Letting _A_ = {the second card is an Ace} and _B_ = {the first card is an Ace}, we have P _(B)_ = 4 _/_ 52 and P( _A_ | _B)_ = 3 _/_ 51, because, after having dealt the first card, there are 3 aces and a total of 51 cards left. Hence P(both cards are Aces _)_ = P( _AB)_ = P( _A_ | _B)P(B)_ = _(_ 4 _/_ 52 _)_ · _(_ 3 _/_ 51 _)_ . ♦ 

57 

3.4 Conditional Probabilities 

In several of the preceding examples, we saw that conditional probabilities behave like unconditional probabilities on a reduced sample space. The following theorem shows that indeed they satisfy the three axioms of probabilities.[6] 

**Theorem 3.4.1 (For a Fixed Condition, Conditional Probabilities Satisfy the Axioms of Probabilities).** _Let B be an event with nonzero probability in a sample space S. The conditional probabilities under the condition B have the following properties:_ 

_1. P(A_ | _B)_ ≥ 0 _for every event A,_ 

_2. P(S_ | _B)_ = 1 _,_ 

_3. P(A_ 1 ∪ _A_ 2 ∪· · · | _B)_ = _P(A_ 1| _B)_ + _P(A_ 2| _B)_ + · · · _for any finite or countably infinite number of mutually exclusive events A_ 1 _, A_ 2 _, . . . ._ 

- _Proof._ 1. In the definition of P( _A_ | _B_ ) the numerator is nonnegative by Axiom 1, and the denominator is positive by assumption. Thus, the fraction is nonnegative. 

- 2. Taking _A_ = _S_ in the definition of P( _A_ | _B_ ), we get 

**==> picture [230 x 23] intentionally omitted <==**

**==> picture [333 x 91] intentionally omitted <==**

where the next to last equality followed from Axiom 3 and Definition 3.4.1.[7] ■ 

**Corollary 3.4.1.** _If the events A and A_ 1 _, A_ 2 _, . . . . are subsets of B, then for fixed B the function P(_ ·| _B) is a probability measure on the reduced sample space B in place of S._ 

The definition of conditional probabilities leads to an important test for independence of two events: 

- 6 This theorem does not quite make P _(A_ | _B)_ for fixed _B_ into a probability measure on _B_ in place of _S_ though, because in Definition 3.1.2, P _(A)_ was defined for events _A_ ⊂ _S_ , but in P _(A_ | _B)_ we do not need to have _A_ ⊂ _B_ . See the Corollary, however. 

- 7 Because of this theorem, some authors use the notation P _B (A)_ for P _(A_ | _B)_ to emphasize the fact that P _B_ is a probability measure on _S_ and in P _(A_ | _B)_ we do not have a function of a conditional event _A_ | _B_ but a function of _A_ . In other words, P _(A_ | _B)_ = (the probability of _A_ ) given _B_ , and not the probability of ( _A_ given _B_ ). Conditional events have been defined but have not gained popularity. 

58 3 Probabilities 

**Theorem 3.4.2 (A Condition for Independence).** _Two events A and B, with P(B)_ ̸= 0 _, are independent, if and only if_ 

**==> picture [202 x 9] intentionally omitted <==**

_Proof._ By Definition 3.3.1 two events are independent, if and only if 

**==> picture [211 x 9] intentionally omitted <==**

Substituting into the left-hand side of this equation from Equation 3.23, we equivalently have that, when P _(B)_ ̸= 0 (the conditional probability P _(A_ | _B)_ is defined only if P _(B)_ ̸= 0 _)_ , 

**==> picture [221 x 10] intentionally omitted <==**

or, by cancelling P _(B)_ , 

**==> picture [202 x 9] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

Note that the condition in 3.4.2 is asymmetric in _A_ and _B_ , but if P _(A)_ ̸= 0, then we could similarly prove that _A_ and _B_ are independent, if and only if 

**==> picture [202 x 9] intentionally omitted <==**

## **Exercises** 

**Exercise 3.4.1.** Suppose the following sequence of tosses of two coins is observed: _H H_ , _T T_ , _HT_ , _TT_ , _TH_ , _HT_ , _HT_ , _HT_ , _TH_ , _TT_ , _TH_ , _HT_ , _TT_ , _TH_ , _HH_ , _TH_ , _TT_ , _HH_ , _HT_ , _TH_ . 

Let _A_ = {the first coin shows _H_ } and _B_ = {the second coin shows _T_ }. 

- (a) Find the relative frequencies _f A_ , _f B_ , _f AB_ , _f A_ | _B_ and _f B_ | _A_ . 

- (b) Find the corresponding probabilities P( _A_ ), P( _B_ ), P( _AB_ ), P( _A_ | _B_ ), P( _B_ | _A_ ). Assume that the coins are fair and the tosses independent. 

**Exercise 3.4.2.** Two dice are thrown, with _b_ and _w_ denoting their outcomes. (See Figure 1.4 on page 12.) Find P( _w_ ≤ 3 and _b_ + _w_ = 7), P( _w_ ≤ 3| _b_ + _w_ = 7) and P( _b_ + _w_ = 7| _w_ ≤ 3). 

**Exercise 3.4.3.** A card is drawn at random from a deck of 52 cards. What is the probability that it is a King or a 2, given that it is a face card _(J, Q, K )_ ? 

**Exercise 3.4.4.** In Example 3.3.6 voters of a certain district are classified according to age and party registration (for example, the .05 in the under 30 and Republican category means that 5% of the total is under 30 and Republican, that is P({under 30} ∩{Republican} _)_ = 0 _._ 05) for a randomly selected voter. Find the probabilities of a voter being 

59 

3.4 Conditional Probabilities 

- (a) Republican, 

- (b) under 30, 

- (c) Republican if under 30, 

- (d) under 30 if Republican, 

- (e) Democrat, 

- (f) Democrat if under 30, 

- (g) Independent, 

- (h) Independent if under 30. 

**Exercise 3.4.5.** In the previous problem, the sum of the answers to (c), (f), and (h) should be 1. Why? 

**Exercise 3.4.6.** Consider two events _A_ and _B_ with P _(A)_ = 8 _/_ 10 and P _(B)_ = 9 _/_ 10. Prove that P _(A_ | _B)_ ≥ 7 _/_ 9. 

**Exercise 3.4.7.** From a family of three children, a child is selected at random and is found to be a girl. What is the probability that she came from a family with two girls and one boy? (Assume that each child is a boy or a girl with probability 1/2, independently of one another.) 

**Exercise 3.4.8.** Three dice were rolled. What is the probability that exactly one six came up if it is known that at least one six came up. 

**Exercise 3.4.9.** Two cards are drawn at random from a deck of 52 cards without replacement. What is the probability that they are both Kings, given that they are both face cards _(J, Q, K )_ ? 

**Exercise 3.4.10.** Prove that any two events _A_ and _B_ , with P _(B)_ ̸= 0 and P _(B)_ ̸= 0, are independent of each other if and only if P _(A_ | _B)_ = P _(A_ | _B)_ . 

**Exercise 3.4.11.** Two cards are drawn at random from a deck of 52 cards without replacement. What is the probability that exactly one is a King, given that at most one is a King? 

**Exercise 3.4.12.** Two cards are drawn at random from a deck of 52 cards with replacement. What is the probability that exactly one is a King, given that at most one is a King? 

**Exercise 3.4.13.** A 13-card hand is dealt from a standard deck of 52 cards. What is the probability that 

- (a) it contains no spades if it contains exactly 5 hearts, 

- (b) it contains at least one spade if it contains exactly 5 hearts? 

60 3 Probabilities 

## **3.5 The Theorem of Total Probability and the Theorem of Bayes** 

In many applications, we need to combine the definition of conditional probabilities with the additivity property, as in the following examples. 

_Example 3.5.1 (Picking Balls from Urns.)._ Suppose we have two urns, with the first one containing 2 white and 6 black balls, and the second one containing 2 white and 2 black balls. We pick an urn at random, and then pick a ball from the chosen urn at random. What is the probability of picking a white ball? 

Let us denote the events that we choose urn 1 by _U_ 1 and urn 2 by _U_ 2, and that we pick a white ball by W and a black ball by B. We are given the probabilities P _(U_ 1 _)_ = P _(U_ 2 _)_ = 1 _/_ 2, since this is what it means that an urn is picked at random; and, given that urn 1 is chosen, the random choice of a ball gives us the conditional probability P _(W_ | _U_ 1 _)_ = 2 _/_ 8, and similarly P _(W_ | _U_ 2 _)_ = 2 _/_ 4. Then, by Formula 3.23, 

**==> picture [259 x 22] intentionally omitted <==**

and 

**==> picture [258 x 22] intentionally omitted <==**

Now, obviously, _W_ is the union of the disjoint events _W_ ∩ _U_ 1 and _W_ ∩ _U_ 2, and so by the additivity of probabilities 

**==> picture [270 x 22] intentionally omitted <==**

Note that this result is not the same as that which we would get if we were to put all 12 balls into one urn and pick one at random. Then we would get 4 _/_ 12 = 1 _/_ 3 for the probability of picking a white ball. 

In problems such as this one, it is generally very helpful to draw a tree diagram, with the given conditional probabilities on the branches, as indicated in Figure 3.3. 

The unconditional probabilities of each path from top to bottom are obtained by multiplying the conditional probabilities along the path. For example the probability 

**==> picture [197 x 98] intentionally omitted <==**

**==> picture [32 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fig. 3.3.<br>**----- End of picture text -----**<br>


3.5 The Theorem of Total Probability and the Theorem of Bayes 

61 

of the path through _U_ 1 and _B_ is P _(U_ 1 ∩ _B)_ = _(_ 1 _/_ 2 _)_ · _(_ 6 _/_ 8 _)_ = 3 _/_ 8, and similarly, P _(U_ 2 ∩ _B)_ = _(_ 1 _/_ 2 _)_ · _(_ 2 _/_ 4 _)_ = 1 _/_ 4. 

The probability of obtaining a given end-result, regardless of the path, is the sum of the probabilities of all paths ending in that result. Thus P _(B)_ = 3 _/_ 8 + 1 _/_ 4 = 5 _/_ 8. 

The method just shown can be used in situations involving any number of alternatives and stages, whenever the conditional probabilities are known and we want to find the unconditional probabilities. 

_Example 3.5.2 (Dealing Three Cards)._ From a deck of 52 cards three are drawn without replacement. What is the probability of the event _E_ of getting two Aces and one King in any order? 

If we denote the relevant outcomes by _A, K_ and _O_ (for “other”), then we can illustrate the experiment by the tree in Figure 3.4. 

The event _E_ is the union of the three elementary events _AAK , AK A_ , and _K AA_ . The relevant conditional probabilities have been indicated on the corresponding paths. (The rest of the diagram is actually superfluous for answering this particular question.) Now 

**==> picture [237 x 47] intentionally omitted <==**

and 

**==> picture [237 x 21] intentionally omitted <==**

Thus 

**==> picture [284 x 22] intentionally omitted <==**

Let us explain the reasons for these calculations: P(Ace first _)_ = 4 _/_ 52, since there are 4 Aces and 52 cards at the beginning. P(Ace second | Ace first _)_ = 3 _/_ 51, since 

**==> picture [331 x 99] intentionally omitted <==**

**==> picture [32 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fig. 3.4.<br>**----- End of picture text -----**<br>


62 3 Probabilities 

after drawing an Ace first, we are left with 3 Aces and 51 cards. Then, from the definition of conditional probabilities, 

**==> picture [270 x 10] intentionally omitted <==**

**==> picture [187 x 22] intentionally omitted <==**

After drawing two Aces we have 4 Kings and 50 cards left, hence P(King third | Ace first and Ace second) = 4 _/_ 50. Then, again from the definition of conditional probabilities, 

**==> picture [220 x 10] intentionally omitted <==**

**==> picture [293 x 36] intentionally omitted <==**

which is the same as our previous value for P( _AAK_ ). Now P( _AKA_ ) and P( _KAA_ ) can be obtained in a similar manner and, since these are the probabilities of mutually exclusive events whose union is _E_ , we obtain P( _E_ ) as their sum. ♦ 

The previous examples illustrate two general theorems: 

**Theorem 3.5.1 (Joint Probability of Three Events).** _For any three events A, B and C with nonzero probabilities we have_ 

**==> picture [237 x 9] intentionally omitted <==**

We leave the proof to the reader. 

**Theorem 3.5.2 (The Theorem of Total Probability).** _If B_ 1 _, B_ 2 _, . . . , Bn are mutually exclusive events with nonzero probabilities, whose union is B, and A is any event, then_ 

**==> picture [315 x 9] intentionally omitted <==**

_Proof._ Applying Equation 3.23 to each term on the right above, we get 

**==> picture [280 x 24] intentionally omitted <==**

The last sum equals P( _AB_ ), since 

**==> picture [305 x 9] intentionally omitted <==**

and the _ABi_ ’s are mutually exclusive since the _Bi_ ’s are, that is, 

**==> picture [239 x 10] intentionally omitted <==**

for any pair _Bi , B j_ with _i_ ̸= _j_ . ■ 

3.5 The Theorem of Total Probability and the Theorem of Bayes 

63 

If _B_ = _S_ or _B_ ⊃ _A_ , then _AB_ = _A_ and the theorem reduces to the following special case: 

**Corollary 3.5.1.** _If A is any event and B_ 1 _, B_ 2 _, . . . , Bn are mutually exclusive events with nonzero probabilities, whose union is S or contains A, then_ 

**==> picture [312 x 9] intentionally omitted <==**

_Example 3.5.3 (Second Card in a Deal)._ From a well-shuffled deck of 52 cards we deal out two cards. What is the probability that the second card is a spade? 

We present two solutions. 

First, letting _S_ 1 denote the event that the first card is a spade, and _S_ 2 the event that the second one is a spade, Corollary 3.5.1 gives 

**==> picture [319 x 22] intentionally omitted <==**

On the other hand, we could have argued simply that the second card in the deck has just as much chance of being a spade as the first card, if we do not know whether the first card is a spade or not. Similarly, the probability that the _n_ th card is a spade is also 1/4 for any _n_ from 1 to 52, since we may cut the deck above the _n_ th card, and start dealing from there. 

_Example 3.5.4 (Suit of Cards Under Various Conditions)._ From a deck of cards two are dealt without replacement. Find the probabilities that 

- (a) both are clubs, given that the first one is a club, 

- (b) both are clubs, given that one is a club, 

- (c) both are clubs, given that one is the Ace of clubs, 

- (d) one is the Ace of clubs, given that both are clubs. 

(a) Clearly, P(both are clubs | the first one is a club) = P(second card is a club | the first one is a club) = 12 _/_ 51 = 4 _/_ 17. 

(b) In this case the possible outcomes are { _CC, CC, CC, CC_ }, with _C_ denoting a club and _C_ a non-club, and the first letter indicating the first card and the second letter the second card. The condition that one card is a club means that we know that one of the two cards is a club but the other can be anything or, in other words, that at least one of the two cards is a club. Thus, P(one is a club) = P _(CC, CC, CC)_ = _(_ 1 _/_ 4 _)_ · _(_ 12 _/_ 51 _)_ + _(_ 1 _/_ 4 _)_ · _(_ 39 _/_ 51 _)_ + _(_ 3 _/_ 4 _)_ · _(_ 13 _/_ 51 _)_ ,[8] and so 

P(both are _C_ | one is _C)_ = P _(CC_ | _CC_ ∪ _CC_ ∪ _CC)_ 

**==> picture [204 x 46] intentionally omitted <==**

- 8 We usually omit the braces or union signs around compound events when there are already parentheses there, and separate the components with commas. Thus we write P _(CC, CC, CC)_ rather than P _(_ { _CC, CC, CC_ } _)_ or P _(CC_ ∪ _CC_ ∪ _CC)_ . 

64 3 Probabilities 

Another way of computing this probability is by using a reduced sample space: There are 13 · 51 + 39 · 13 ordered ways of dealing at least one club, because the first card can be a club 13 ways and then the second card can be any one of the remaining 51 cards, or the first card can be anything other than a club in 39 ways, but then the second card must be one of the 13 clubs. Also, there are 13 · 12 ways of dealing two clubs and {both are _C_ } ∩{one is _C_ } = {both are _C_ }. Thus, 

**==> picture [273 x 22] intentionally omitted <==**

## as before. 

It may seem surprising that the answers to parts (a) and (b) are not the same. After all, why should it make a difference whether we know that the first card is a club, or just that one of the cards is a club? The answer is that the conditions are different: in case (a) we computed P _(CC_ | _CC_ ∪ _CC)_ = [ _(_ 1 _/_ 4 _)_ · _(_ 12 _/_ 51 _)_ ] _/_ [ _(_ 1 _/_ 4 _)_ · _(_ 12 _/_ 51 _)_ + _(_ 1 _/_ 4 _)_ · _(_ 39 _/_ 51 _)_ ] = 4 _/_ 17, whereas in case (b) we computed P _(CC_ | _CC_ ∪ _CC_ ∪ _CC)_ . 

(c) Again, at first glance it may seem paradoxical that it makes a difference whether we know that one of the cards is the Ace of clubs, or just any club but, as we shall see, we are talking here of a different event under a different condition. 

Computing with the reduced sample space, we have 1 · 51 + 51 · 1 ordered ways of dealing the Ace of clubs, because the first card can be the Ace of clubs in just 1 way and then the second card can be any one of the remaining 51 cards, or the first card can be other than the Ace of clubs in 51 ways but then the second card must be the Ace of clubs. Similarly, there are 1 · 12 + 12 · 1 ways of dealing two clubs, one of which is the Ace, and so 

**==> picture [278 x 22] intentionally omitted <==**

## (d) In this case, 

> _[AC]_[ and both are] _[ C][)]_ P(one is the _AC_ | both are _C)_ =[P(one is the] 

**==> picture [179 x 59] intentionally omitted <==**

_Example 3.5.5 (The Gambler’s Ruin)._ A gambler who has _m >_ 0 dollars, bets 1 dollar each time on _H_ in successive tosses of a coin, that is, he wins or loses 1 dollar each time, until he ends up with _n_ dollars, for some _n > m_ , or runs out of money. Find the probability of the gambler’s ruin, assuming that his opponent cannot be ruined. 

Let _Am_ denote the event that the gambler with initial capital _m_ is ruined. Then, if he wins the first toss, he has _m_ + 1 dollars, and the event of ruin in that case is denoted by _Am_ +1. That is, P _(Am_ | _H )_ = P _(Am_ +1 _)_ , where _H_ denotes the outcome of the first toss. Similarly, P _(Am_ | _T )_ = P _(Am_ −1 _)_ . 

3.5 The Theorem of Total Probability and the Theorem of Bayes 

65 

On the other hand, by the corollary, 

**==> picture [307 x 10] intentionally omitted <==**

which can then also be written as 

**==> picture [286 x 22] intentionally omitted <==**

If we regard P _(Am)_ as an unknown function _f (m)_ , then this type of equation is called a difference equation, and is known to have the general solution _f (m)_ = _a_ + _bm_ , where _a_ and _b_ are arbitrary constants. (We shall deduce this fact in Section 5.3, but we need many other facts first.) For a particular solution, these constants can be determined by initial or boundary conditions. In the present case, obviously P _(A_ 0 _)_ = 1 and P _(An)_ = 0. Hence _a_ + _b_ 0 = 1 and _a_ + _bn_ = 0, which give _a_ = 1 and _b_ = −1 _/n_ . Thus, the probability of the gambler’s ruin is 

**==> picture [203 x 20] intentionally omitted <==**

This formula is indeed very reasonable. It shows, for instance, that if _n_ = 2 _m_ , that is, that the gambler wants to double his money, then both the probability of ruin and the probability of success are 1/2. Similarly, if the gambler wants to triple his money, that is, _n_ = 3 _m_ , then the probability of ruin is 2/3. Generally, the greedier he is, the larger the probability of ruin. 

_Example 3.5.6 (Laplace’s Rule of Succession)._ The great eighteenth century French mathematician Laplace used the following very interesting argument to estimate the chances of the sun’s rising tomorrow. 

Let sunrises be independent random events with an unknown probability _p_ of occurrence. Let _N_ be a large positive integer, _Bi_ = “the probability _p_ is _i/N_ ,” for _i_ = 0 _,_ 1 _,_ 2 _, . . . , N_ , and _A_ = “the sun has risen every day for _n_ days,” where Laplace took _n_ to be 1,826,213 days, which is 5,000 years. He assumed, since we have no advance knowledge of the value of _p_ , that the possible values are equally likely and so P _(Bi )_ = 1 _/(N_ + 1 _)_ for each _i_ . By the assumed independence, 

**==> picture [208 x 25] intentionally omitted <==**

Hence, by the theorem of total probability, 

**==> picture [225 x 29] intentionally omitted <==**

Similarly, if _B_ = “the sun has risen for _n_ days and will rise tomorrow,” then 

**==> picture [229 x 29] intentionally omitted <==**

66 3 Probabilities 

Consequently, 

**==> picture [225 x 24] intentionally omitted <==**

For large values of _N_ , the sums can be simplified by noting that[�] _i[N]_ =0 _[(]_[1] _[/][N][)(][i][/][N][)][n]_ 1 is a Riemann sum for the integral �0 _[x][n][dx]_[=][ 1] _[/(][n]_[ +][ 1] _[)]_[. Therefore] 

**==> picture [218 x 23] intentionally omitted <==**

and 

**==> picture [217 x 23] intentionally omitted <==**

Thus, the probability that the sun will rise tomorrow, if it has risen every day for _n_ days is 

**==> picture [204 x 23] intentionally omitted <==**

For _n_ = 1 _,_ 826 _,_ 213 this result is indeed very close to 1. Unfortunately, however, the argument is on shaky grounds. First, it is difficult to see sunrises as random events. Second, why would sunrises on different days be independent of each other? Third, just because we do not know a probability, we cannot assume that it has a random value equally likely to be any number from 0 to 1. In the eighteenth century, however, probability theory was in its infancy, and its foundations were murky. Setting aside the application to the sun, we can easily build a model with urns and balls for which the probabilities above provide an accurate description. ♦ 

The next theorem is a straightforward formula based on the definition of conditional probabilities and the theorem of total probability. It is important because it provides a scheme for many applications. Before discussing the general formula, however, we start with a simple example. 

_Example 3.5.7 (Which Urn Did a Ball Come From?)._ We consider the same experiment as in Example 3.5.1, but ask a different question: We have two urns, with the first one containing 2 white and 6 black balls, and the second one containing 2 white and 2 black balls. We pick an urn at random, and then pick a ball from the chosen urn at random. We observe that the ball is white and ask: What is the probability that it came from Urn 1, i.e., that in the first step we picked Urn 1? 

With the notation of Example 3.5.1, we are asking for the conditional probability P _(U_ 1| _W )_ . This probability can be computed as follows: 

**==> picture [322 x 46] intentionally omitted <==**

3.5 The Theorem of Total Probability and the Theorem of Bayes 

67 

The general scheme that this example illustrates is this: we have several possible outcomes of an experiment, like _U_ 1 and _U_ 2 of the first stage above, and we observe the occurrence of some other event like _W_ . We ask then the question: What are the new probabilities of the original outcomes in light of this observation? The answer for the general case is given by 

**Theorem 3.5.3 (Bayes’ Theorem).** _If A is any event and B_ 1 _, B_ 2 _, . . . , Bn are mutually exclusive events with nonzero probabilities, whose union is S or contains A, then_ 

**==> picture [318 x 24] intentionally omitted <==**

_for i_ = 1 _,_ 2 _, . . . , n._ 

_Example 3.5.8 (A Blood Test)._ A blood test, when given to a person with a certain disease, shows the presence of the disease with probability .99, and fails to show it with probability .01. It also produces a false positive result for healthy persons, with probability .02. We also know that _._ 1% of the population has the disease. What is the probability that a person really has the disease if the test says so? 

We use Bayes’ theorem for a randomly selected person, with _B_ 1 = “the person has the disease,” _B_ 2 = “the person does not have the disease,” and _A_ = “the test gives a positive result.” Then we are looking for P _(B_ 1| _A)_ , and we know that P _(A_ | _B_ 1 _)_ = 0 _._ 99, P _(B_ 1 _)_ = 0 _._ 001, P _(A_ | _B_ 2 _)_ = 0 _._ 02, and P _(B_ 2 _)_ = 0 _._ 999. Hence, 

**==> picture [307 x 23] intentionally omitted <==**

Thus, the probability that a person really has the disease if the test says so turns out to be less than 5%. This number is unbelievably low. After all, the test is 99 or 98 percent accurate, so how can this be true? The explanation is this: The positive test result can arise two ways. Either it is a _true_ positive result, that is, the patient has the disease and the test shows it correctly, or it is a _false_ positive result, that is, the test has mistakenly diagnosed a healthy person as diseased. Now, because the disease is very rare (only one person in a thousand has it), the number of healthy persons is relatively large, and so the 2% of them who are falsely diagnosed as diseased still far outnumber, 1998 to 99, the correctly diagnosed, diseased people. Thus, the fraction of correct positive test results to all positive ones is small. 

The moral of the example is that for a rare disease we need a much more accurate test. The probability of a false positive result must be of a lower order of magnitude than the fraction of people with the disease. On the other hand, the probability of a false negative result does not have to be so low; it just depends on how many diseased persons we can afford to miss, regardless of the rarity of the disease. ♦ 

Bayes’ theorem is sometimes described as a formula for the probabilities of “causes.” In the above example, for instance, _B_ 1 and _B_ 2 may be considered the two possible causes of the positive test result. The probabilities P( _B_ 1) and P( _B_ 2) are 

68 3 Probabilities 

called the _prior probabilities_ of these causes, and P( _B_ 1| _A_ ) and P( _B_ 2| _A_ ) their _posterior probabilities_ , because they represent the probabilities of _B_ 1 and _B_ 2 before and after the consideration of the occurrence of _A_ . The terminology of “causes” is, however, misleading in many applications where no causal relationship exists between _A_ and the _Bi_ . 

Although Bayes’ theorem is certainly true and quite useful, it has been controversial because of philosophical problems with the assignment of prior probabilities in some applications. 

## **Exercises** 

**Exercise 3.5.1.** In an urn there are 1 white and 3 black balls, and in a second urn 3 white and 2 black balls. One of the urns is chosen at random and then a ball is picked from it at random. 

- (a) Illustrate the possibilities by a tree diagram. 

- (b) Find the branch probabilities. 

- (c) Find the probability of picking a white ball. 

**Exercise 3.5.2.** Given two urns with balls as in the previous problem, we choose an urn at random and then we pick two balls from it without replacement. 

- (a) Illustrate the possibilities with a tree diagram. 

- (b) Find the branch probabilities. 

- (c) Find the probability of picking a white and a black ball (in any order). 

**Exercise 3.5.3.** From a deck of cards, two are drawn without replacement. Find the probabilities that 

- (a) both are Aces, given that one is an Ace, 

- (b) both are Aces, given that one is a red Ace, 

- (c) both are Aces, given that one is the Ace of spades, 

- (d) one is the Ace of spades, given that both are Aces. 

**Exercise 3.5.4.** Modify the Gambler’s Ruin problem as follows: Suppose there are two players, Alice and Bob, who bet on successive flips of a coin until one of them wins all the money of the other. Alice has _m_ dollars and bets one dollar each time on _H_ , while Bob has _n_ dollars and bets one dollar each time on _T_ . In each play the winner takes the dollar of the loser. Find the probability of ruin for each player. 

**Exercise 3.5.5.** Modify the Gambler’s Ruin problem by changing the probability of winning from 1/2 to _p_ in each trial. ( _Hint:_ Modify Equation 3.5.22, and try to find constants _λ_ such that P _(Am)_ = _λ[m]_ for 0 _< m < n_ . The general solution should be of the form P _(Am)_ = _aλ[m]_ 1[+] _[ b][λ][m]_ 2[, and the constants] _[ a]_[ and] _[ b]_[ are to be determined from] the boundary conditions.) 

3.5 The Theorem of Total Probability and the Theorem of Bayes 

69 

**Exercise 3.5.6.** In a mythical kingdom, a prisoner is given two urns and 50 black and 50 white marbles. The king says that the prisoner must place all the marbles in the urns with neither urn remaining empty, and he will return later and pick an urn and then a marble from it at random. If the marble is white, the prisoner will be released, but if it is black, he will remain in jail. How should the prisoner distribute the marbles? Prove that your answer indeed maximizes the prisoner’s chances of going free. 

**Exercise 3.5.7.** In an urn there are 1 white and 3 black balls, and in a second urn 3 white and 2 black balls as in Exercise 3.5.1. One of the urns is chosen at random and then a ball is picked from it at random and turns out to be white. What is the probability that it came from Urn 1? 

**Exercise 3.5.8.** Given two urns with balls as in the previous problem, we choose an urn at random and then we pick two balls from it without replacement. (Also see Exercise 3.5.2.) What is the probability that the two balls came from Urn 1 if they have different colors? 

**Exercise 3.5.9.** From all families with two children, one family is selected at random and then a child is selected from it at random and is found to be a girl. What is the probability that she came from a family with two girls? (Assume that each child is a boy or a girl with probability 1/2, independently of one another.) Use Bayes’ theorem. 

**Exercise 3.5.10.** From all families with three children, one family is selected at random and then a child is selected from it at random and is found to be a girl. What is the probability that she came from a family with two girls and one boy? (Assume that each child is a boy or a girl with probability 1/2, independently of one another.) Use Bayes’ theorem. 

**Exercise 3.5.11.** Given two urns with balls as in Exercise 3.5.1, we choose a ball from each urn. If one ball is white and the other black, what is the probability that the white ball came from Urn 1? 

**Exercise 3.5.12.** On a multiple-choice question with five choices, a certain student either knows the answer and then marks the correct choice, or does not know the answer and then marks one of the choices at random. What is the probability that he knew the answer if he marked the correct choice? Assume that the prior probability that he knew the answer is 3 _/_ 4. 

**Exercise 3.5.13.** Keith Devlin attributes this problem to Amos Tversky:[9] Imagine you are a member of a jury judging a hit-and-run case. A taxi hit a pedestrian one night and fled the scene. The entire case against the taxi company rests on the evidence of one witness, an elderly man, who saw the accident from his window some 

> 9 “Tversky’s Legacy Revisited,” by Keith Devlin, www.maa.org/devlin/devlin ~~j~~ uly.html, 1996. 

70 3 Probabilities 

distance away. He says that he saw the pedestrian struck by a blue taxi. In trying to establish her case, the lawyer for the injured pedestrian establishes the following facts: 

1. There are only two taxi companies in town, ‘Blue Cabs’ and ‘Black Cabs.’ On the night in question 85% of all taxies on the road were black and 15% were blue. 

2. The witness has undergone an extensive vision test under conditions similar to those on the night in question, and has demonstrated that he can successfully distinguish a blue taxi from a black taxi 80% of the time. 

If you were on the jury, how would you decide? 

**4** 

## **Random Variables** 

## **4.1 Probability Functions and Distribution Functions** 

In many applications, the outcomes of probabilistic experiments are numbers or have some numbers associated with them, which we can use to obtain important information, beyond what we have seen so far. We can, for instance, describe in various ways how large or small these numbers are likely to be and compute likely averages and measures of spread. For example, in 3 tosses of a coin, the number of heads obtained can range from 0 to 3, and there is one of these numbers associated with each possible outcome. Informally, the quantity “number of heads” is called a random variable, and the numbers 0 to 3 its possible values. In general, such an association of numbers with each member of a set is called a function. For most functions whose domain is a sample space, we have a new name: 

**Definition 4.1.1 (Random Variable).** A random variable (abbreviated r.v.) is a realvalued function on a sample space. 

Random variables are usually denoted by capital letters from the end of the alphabet, such as _X, Y, Z_ , and related sets like { _s_ : _X (s)_ = _x_ }, { _s_ : _X (s)_ ≤ _x_ }, and { _s_ : _X (s)_ ∈ _I_ }, for any number _x_ and any interval _I_ , are events[1] in _S_ . They are usually abbreviated as { _X_ = _x_ }, { _X_ ≤ _x_ }, and { _X_ ∈ _I_ } and have probabilities associated with them. The assignment of probabilities to all such events, for a given random variable _X_ , is called the _probability distribution of X_ . Furthermore, in the notation for such probabilities, it is customary to drop the braces, that is, to write P _(X_ = _x)_ , rather than P _(_ { _X_ = _x_ } _)_ , etc. 

Hence, the preceding example can be formalized as: 

_Example 4.1.1 (Three tosses of a coin)._ Let _S_ = { _HHH, HHT, HTH, HTT, THH, THT, TTH, TTT_ } describe three tosses of a coin, and let _X_ denote the number of 

> 1 Actually, in infinite sample spaces there exist complicated functions for which not all such sets are events, and so we define a r.v. as not just any real-valued function _X_ , but as a socalled measurable function, that is, one for which all such sets _are_ events. We shall ignore this issue; it is explored in more advanced books. 

72 4 Random Variables 

heads obtained. Then the values of _X_ , for each outcome _s_ in _S_ , are given in the following table: 

|_s_:|_HHH_|_HHT_|_HTH_|_HTT_|_THH_|_THT_|_TTH_|_TTT_|
|---|---|---|---|---|---|---|---|---|
|_X(s)_:|3|2|2|1|2|1|1|0|



Thus, in the case of three independent tosses of a fair coin, P _(X_ = 0 _)_ = 1 _/_ 8, P _(X_ = 1 _)_ = 3 _/_ 8, P _(X_ = 2 _)_ = 3 _/_ 8, and P _(X_ = 3 _)_ = 1 _/_ 8. 

The following functions are generally used to describe the probability distribution of a random variable: 

**Definition 4.1.2 (Probability Function).** For any probability space and any random variable _X_ on it, the function _f (x)_ = P _(X_ = _x)_ , defined for all possible values[2] _x_ of _X_ , is called the probability function (abbreviated p.f.) of _X_ . 

**Definition 4.1.3 (Distribution Function).** For any probability space and any random variable _X_ on it, the function _F(x)_ = P _(X_ ≤ _x)_ , defined for all real numbers _x_ , is called the distribution function (abbreviated d.f.) of _X_ . 

_Example 4.1.2 (Three tosses of a coin, continued)._ Let _X_ be the number of heads obtained in three independent tosses of a fair coin, as in the previous example. Then the p.f. of _X_ is given by 

**==> picture [217 x 54] intentionally omitted <==**

and the d.f. of _X_ is given by 

**==> picture [228 x 73] intentionally omitted <==**

The graphs of these functions are shown in Figures 4.1 and 4.2 below. 

It is also customary to picture the probability function by a histogram, which is a bar-chart with the probabilities represented by areas. For the _X_ above, this is shown in Figure 4.3. (In this case, the bars all have width one, and so their heights and areas are equal.) 

> 2 Sometimes _f (x)_ is considered to be a function on all of R, with _f (x)_ = 0 if _x_ is not a possible value of _X_ . This is a minor distinction, and it should be clear from the context which definition is meant. If 0 values are allowed for _f_ , then the set { _x_ : _f (x) >_ 0} is called the _support_ of _f_ . 

4.1 Probability Functions and Distribution Functions 

73 

**==> picture [143 x 61] intentionally omitted <==**

**Fig. 4.1.** Graph of the p.f. _f_ of a binomial random variable with parameters _n_ = 3 and _p_ = 1 _/_ 2. 

**==> picture [152 x 130] intentionally omitted <==**

**Fig. 4.2.** Graph of the d.f. _F_ of a binomial random variable with parameters _n_ = 3 and _p_ = 1 _/_ 2. 

**==> picture [169 x 124] intentionally omitted <==**

**Fig. 4.3.** Histogram of the p.f. of a binomial random variable with parameters _n_ = 3 and _p_ = 1 _/_ 2. 

74 4 Random Variables 

Certain frequently occurring random variables and their distributions have special names. Two of these are generalizations of the number of heads in the above example. The first one is for a single toss, but with a not necessarily fair coin, and the second one for an arbitrary number of tosses. 

**Definition 4.1.4 (Bernoulli Random Variables).** A random variable _X_ is called a Bernoulli random variable with parameter _p_ , if it has two possible values, 0 and 1, with P _(X_ = 1 _)_ = _p_ and P _(X_ = 0 _)_ = 1 − _p_ = _q_ , where _p_ is any number from the interval [0 _,_ 1]. An experiment whose outcome is a Bernoulli random variable is called a Bernoulli trial. 

**Definition 4.1.5 (Binomial Random Variables).** A random variable _X_ is called a binomial random variable with parameters _n_ and _p_ , if it has the binomial distribution (see Example 3.3.4) with probability function 

**==> picture [261 x 25] intentionally omitted <==**

The distribution function of a binomial random variable is given by 

**==> picture [253 x 60] intentionally omitted <==**

Here ⌊ _x_ ⌋ denotes the floor or greatest integer function, that is, ⌊ _x_ ⌋= the greatest integer ≤ _x_ . 

_Example 4.1.3 (Sum of two dice)._ Let us again consider the tossing of two dice, with 36 equiprobable elementary events, and let _X_ be the sum of the points obtained. Then _f (x)_ and _F(x)_ are given by the following tables. (Count the appropriate squares in Figure 1.4 on p. 12.) 

|_x_:|2|2|3|3|4|4|5|6|7|7|8|8|9|10|11|12|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|_f (x)_:|1_/_36||2_/_36||3_/_36||4_/_36|5_/_36|6_/_36||5_/_36||4_/_36|3_/_36|2_/_36|1_/_36|
|||_x_ ∈<br>_(_−∞_,_2_)_<br>[2_,_3_)_<br>[3_,_4_)_<br>[4_,_5_)_<br>[5_,_6_)_<br>[6_,_7_)_<br>_F(x)_:<br>0<br>1_/_36<br>3_/_36<br>6_/_36<br>10_/_36<br>15_/_36<br>_x_ ∈<br>[7_,_8_)_<br>[8_,_9_)_<br>[9_,_10_)_<br>[10_,_11_)_<br>[11_,_12_)_<br>[12_,_∞_)_<br>_F(x)_:<br>21_/_36<br>26_/_36<br>30_/_36<br>33_/_36<br>35_/_36<br>1|||||||||||||||
|||_x_ ∈||[7_,_8_)_||[8_,_9_)_||[9_,_10_)_||[10_,_11_)_||[11_,_12_)_||[12_,_∞_)_|||
|||_F(x)_:||21_/_36||26_/_36||30_/_36||33_/_36||35_/_36||1|||



75 

4.1 Probability Functions and Distribution Functions 

**==> picture [197 x 140] intentionally omitted <==**

**Fig. 4.4.** Histogram of the p.f. of the sum thrown with two dice. The _y_ -scale shows multiples of 1/36. 

The histogram of _f (x)_ and the graph of _F(x)_ are given by the Figures 4.4 and 4.5. 

A random variable is said to be _discrete_ if it has only a finite or a countably infinite number of possible values. The random variables we have seen so far are discrete. In the next section, we shall discuss the most important class of nondiscrete random variables: continuous ones. 

Another important type of discrete variable is named in the following definition: 

**==> picture [170 x 147] intentionally omitted <==**

**Fig. 4.5.** Graph of the d.f. of the sum thrown with two dice. 

76 4 Random Variables 

**Definition 4.1.6 (Discrete Uniform Random Variables).** A random variable _X_ is called discrete uniform if it has a finite number of possible values, say _x_ 1 _, x_ 2 _, . . . , xn_ , and P _(X_ = _xi )_ = 1 _/n_ for all _i_ . 

Random variables with a countably infinite number of possible values occur in many applications, as in the next example. 

_Example 4.1.4 (Throwing a die until a six comes up)._ Suppose we throw a fair die repeatedly, with the throws independent of each other, until a six comes up. Let _X_ be the number of throws. Clearly, _X_ can take on any positive integer value since it is possible (though unlikely) that we do not get a six in 100 throws, or 1000 throws, or in any large number of throws. 

The probability function of _X_ can be computed easily as follows: 

**==> picture [203 x 22] intentionally omitted <==**

**==> picture [325 x 68] intentionally omitted <==**

and so on. 

Thus 

**==> picture [278 x 28] intentionally omitted <==**

The above example is a special case of another named family of random variables: 

**Definition 4.1.7 (Geometric Random Variables).** Suppose we perform independent Bernoulli trials with parameter _p_ , with 0 _< p <_ 1, until we obtain a success. The number _X_ of trials is called a geometric random variable with parameter _p_ . It has the probability function 

**==> picture [267 x 12] intentionally omitted <==**

The name “geometric” comes from the fact that the _f (k)_ values are the terms of a geometric series. Using the formula for the sum of a geometric series, we can confirm that they form a probability distribution: 

**==> picture [243 x 27] intentionally omitted <==**

From the preceding examples we can glean some general observations about the probability and distribution functions of discrete random variables: 

4.1 Probability Functions and Distribution Functions 

77 

If _x_ 1 _, x_ 2 _, . . ._ are the possible values of a discrete random variable _X_ , then _p(xi )_ ≥ 0 for all these values and _p(x)_ = 0 otherwise. Furthermore,[�] _p(xi )_ = 1, because this sum equals the probability that _X_ takes on any of its possible values, which is certain. Hence the total area of all the bars in the histogram of _p(x)_ is 1. Also, we can easily read off the histogram the probability of _X_ falling in any given interval _I_ , as the total area of those bars that cover the _xi_ values in _I_ . For instance, for the _X_ of Example 4.1.3, P _(_ 3 _< X_ ≤ 6 _)_ = P _(X_ = 4 _)_ + P _(X_ = 5 _)_ + P _(X_ = 6 _)_ = 3 _/_ 36 + 4 _/_ 36 + 5 _/_ 36 = 1 _/_ 3, which is the total area of the bars over 4, 5 and 6. 

The above observations, when applied to infinite intervals of the type _(_ −∞ _, x_ ], lead to the equation _F(x)_ = P _(X_ ∈ _(_ −∞ _, x_ ] _)_ =[�] _xi_ ≤ _x_[P] _[(][X]_[=] _[x][i][)]_[=][sum][of][the] areas of the bars over each _xi_ ≤ _x_ , and to the following properties of the distribution function: 

**Theorem 4.1.1 (Properties of Distribution Functions).** _The distribution function F of any random variable X has the following properties:_ 

1. _F(_ −∞ _)_ = lim _x_ →−∞ _F(x)_ = 0 _, since as x_ →−∞ _, the interval (_ −∞ _, x_ ] →∅ _._ 

2. _F(_ ∞ _)_ = lim _x_ →∞ _F(x)_ = 1 _, since as x_ →∞ _, the interval (_ −∞ _, x_ ] → R _._ 

3. _F is a nondecreasing function, since if x < y, then_ 

**==> picture [252 x 10] intentionally omitted <==**

**==> picture [262 x 10] intentionally omitted <==**

   - _and so, F(y) being the sum of F(x) and a nonnegative term, we have F(y)_ ≥ _F(x)._ 

4. _F is continuous from the right at every point x._ 

These four properties of _F_ hold not just for discrete random variables but for all types. Their proofs are outlined in Exercise 4.1.13 and those following it. Also, in more advanced courses it is proved that any function with these four properties is the distribution function of some random variable. 

While the distribution function can be used for any random variable, the probability function is useful only for discrete ones. To describe continuous random variables, we need another function, the so-called density function, instead, as will be seen in the next section. 

The next theorem shows that the distribution function of a random variable _X_ completely determines the distribution of _X_ , that is, the probabilities P{ _X_ ∈ _I_ } for all intervals _I_ . 

**Theorem 4.1.2 (Probabilities of a Random Variable Falling in Various Intervals).** _For any random variable X and any real numbers x and y,_ 

1. P _(X_ ∈ _(x, y_ ] _)_ = _F(y)_ − _F(x),_ 

2. P _(X_ ∈ _(x, y))_ = lim _t_ → _y_ − _F(t)_ − _F(x),_ 

3. P _(X_ ∈ [ _x, y_ ] _)_ = _F(y)_ − lim _t_ → _x_ − _F(t),_ 

4. P _(X_ ∈ [ _x, y))_ = lim _t_ → _y_ − _F(t)_ − lim _t_ → _x_ − _F(t)._ 

78 4 Random Variables 

For discrete random variables the probability function and the distribution function determine each other: Let _xi_ , for _i_ = 1 _,_ 2 _, . . . ,_ denote the possible values of _X_ . Then clearly, for any _x_ , 

**==> picture [205 x 22] intentionally omitted <==**

and 

**==> picture [221 x 15] intentionally omitted <==**

The first of these equations shows that _F(x)_ is constant between successive _xi_ values, and the latter equation shows that _f (xi )_ equals the value of the jump of _F_ at _x_ = _xi_ . 

## **Exercises** 

**Exercise 4.1.1.** Let _X_ be the number of hearts in a randomly dealt poker hand of five cards. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.2.** Let _X_ be the number of heads obtained in five independent tosses of a fair coin. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.3.** Let _X_ be the number of heads minus the number of tails obtained in four independent tosses of a fair coin. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.4.** Let _X_ be the absolute value of the difference between the number of heads and the number of tails obtained in four independent tosses of a fair coin. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.5.** Let _X_ be the larger of the number of heads and the number of tails obtained in five independent tosses of a fair coin. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.6.** Let _X_ be the number of heads minus the number of tails obtained in _n_ independent tosses of a fair coin. Find a formula for its probability function and one for its distribution function. 

**Exercise 4.1.7.** Suppose we perform independent Bernoulli trials with parameter _p_ , until we obtain two consecutive successes or two consecutive failures. Draw a tree diagram and find the probability function of the number of trials. 

4.1 Probability Functions and Distribution Functions 

79 

**Exercise 4.1.8.** Suppose two players, _A_ and _B_ , play a game consisting of independent trials, each of which can result in a win for _A_ or for _B_ , or in a draw _D_ , until one player wins a trial. In each trial, P _(A_ wins _)_ = _p_ 1, P _(B_ wins _)_ = _p_ 2, and P _(D)_ = _q_ = 1 − _( p_ 1 + _p_ 2 _)_ . Let _X_ = _n_ if _A_ wins the game in the _n_ th trial, and _X_ = 0 if _A_ does not win the game ever. Draw a tree diagram and find the probability function of _X_ . Also find the probability that _A_ wins (in any number of trials) and the probability that _B_ wins. Also show that the probability of an endless sequence of draws is 0. 

**Exercise 4.1.9.** Let _X_ be the number obtained in a single roll of a fair die. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.10.** We roll two fair dice, a blue and a red one, independently of each other. Let _X_ be the number obtained on the blue die minus the number obtained on the red die. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.11.** We roll two fair dice independently of each other. Let _X_ be the absolute value of the difference of the numbers obtained on them. Draw a histogram for its probability function and a graph for its distribution function. 

**Exercise 4.1.12.** Let the distribution function of a random variable _X_ be given by 

**==> picture [234 x 55] intentionally omitted <==**

Find the probability function of _X_ and graph both _F_ and _f_ . 

**Exercise 4.1.13.** Let _A_ 1 _, A_ 2 _, . . ._ be a nondecreasing sequence of events on a sample space _S_ , that is, let _An_ ⊂ _An_ +1 for _n_ = 1 _,_ 2 _, . . ._ , and let _A_ = ∪[∞] _k_ =1 _[A][k]_[. Prove that] P _(A)_ = lim _n_ →∞P _(An)_ . _Hint:_ Write _A_ as the disjoint union _A_ 1 ∪ [∪[∞] _k_ =2 _[(][A][k]_[ −] _[A][k]_[−][1] _[)]_[]] and apply the axiom of countable additivity. 

**Exercise 4.1.14.** Let _A_ 1 _, A_ 2 _, . . ._ be a nonincreasing sequence of events on a sample space _S_ , that is, let _An_ ⊃ _An_ +1 for _n_ = 1 _,_ 2 _, . . ._ , and let _A_ = ∩[∞] _k_ =1 _[A][k]_[. Prove that] P _(A)_ = lim _n_ →∞P _(An)_ . _Hint:_ Apply deMorgan’s laws to the result of the preceding exercise. 

**Exercise 4.1.15.** Prove that for the distribution function of any random variable, lim _x_ →−∞ _F(x)_ = 0. _Hint:_ Use the result of the preceding exercise and the theorem from real analysis that if lim _n_ →∞ _F(xn)_ = _L_ for every sequence ⟨ _xn_ ⟩ decreasing to −∞, then lim _x_ →−∞ _F(x)_ = _L_ . 

**Exercise 4.1.16.** Prove that for the distribution function of any random variable, lim _x_ →∞ _F(x)_ = 1. _Hint:_ Use the result of Exercise 4.1.13 and the theorem from real analysis that if lim _n_ →∞ _F(xn)_ = _L_ for every sequence ⟨ _xn_ ⟩ increasing to ∞, then lim _x_ →∞ _F(x)_ = _L_ . 

80 4 Random Variables 

**Exercise 4.1.17.** Prove that the distribution function _F_ of any random variable is continuous from the right at every _x_ . _Hint:_ Use a modified version of the hints of the preceding exercises. 

## **4.2 Continuous Random Variables** 

In this section, we consider random variables _X_ whose possible values constitute a finite or infinite interval and whose distribution function is not a step function, but a continuous function. Such random variables are called _continuous_ random variables. 

The continuity of _F_ implies that in Equation 4.10 lim _t_ → _x_ − _F(t)_ = lim _t_ → _x F(t)_ = _F(x)_ , for every _x_ , and so _f (x)_ = 0, for every _x_ . Thus, the probability function does not describe the distribution of such random variables because, in this case, the probability of _X_ taking on any single value is zero. The latter statement can also be seen directly in the case of choosing a number at random from an interval, say from [0 _,_ 1]: If the probability of every value _x_ were some positive _c_ , then the total probability for obtaining any _x_ ∈ [0 _,_ 1] would be ∞· _c_ = ∞, in contradiction to the axiom requiring the total to be 1. On the other hand, we have no problem with _f (x)_ = 0 for every _x_ , since ∞· 0 is indeterminate. 

However, even if the probability of _X_ taking on any single value is zero, the probability of _X_ taking on any value in an _interval_ need not be zero. Now, for a discrete random variable, the histogram of _f (x)_ readily displayed the probabilities of _X_ falling in an interval _I_ as the sum of the areas of the rectangles over _I_ . Hence, a very natural generalization of such histograms suggests itself for continuous random variables: Just consider a continuous curve instead of the jagged top of the rectangles, and let the probability of _X_ falling in _I_ be the area under the curve over _I_ . Thus we make the following formal definition: 

**Definition 4.2.1 (Probability Density).** Let _X_ be a continuous random variable. If there exists a nonnegative function _f_ that is integrable over R and for which _x_ �−∞ _[f][ (][t][)][dt]_[=] _[F][(][x][)]_[,][for][all] _[x]_[,][then] _[f]_[is][called][the][probability][density][function] (or briefly, the density or p.d.f.) of _X_ , and _X_ is called absolutely continuous. 

Thus, if _X_ has a density function, then 

**==> picture [260 x 24] intentionally omitted <==**

and the probability remains the same whether we include or exclude one or both endpoints _x_ and _y_ of the interval. 

While the density function is not a probability, it is often used with differential notation to write the probability of _X_ falling in an infinitesimal interval as[3] 

**==> picture [267 x 26] intentionally omitted <==**

> 3 The symbol ∼ means that the ratio of the expressions on either side of it tends to 1 as _dx_ tends to 0, or equivalently, that the limits of each side divided by _dx_ are equal. 

4.2 Continuous Random Variables 

81 

_Example 4.2.1 (Uniform Random Variable)._ Consider a finite interval [ _a, b_ ], with _a < b_ , and pick a point[4] _X_ at random from it, that is, let the possible values of _X_ be the numbers of [ _a, b_ ], and let _X_ fall in each subinterval [ _c, d_ ] of [ _a, b_ ] with a probability that is proportional to the length of [ _c, d_ ] but that does not depend on the location of [ _c, d_ ] within [ _a, b_ ]. This distribution is achieved by the density function[5] 

**==> picture [242 x 37] intentionally omitted <==**

See Figure 4.6. Then, for _a_ ≤ _c_ ≤ _d_ ≤ _b_ , 

**==> picture [246 x 26] intentionally omitted <==**

which is indeed proportional to the length _d_ − _c_ and does not depend on _c_ and _d_ in any other way. 

The corresponding distribution function is given by 

**==> picture [233 x 48] intentionally omitted <==**

See Figure 4.7. 

**Definition 4.2.2 (Uniform Random Variable).** A random variable _X_ with the above density is called uniform over [ _a, b_ ], or uniformly distributed over [ _a, b_ ], its distribution the uniform distribution over [ _a, b_ ], and its density and distribution functions the uniform density and distribution functions over [ _a, b_ ]. 

By the fundamental theorem of calculus, the definition of the density function shows that for random variables with density _f_ 

**==> picture [196 x 12] intentionally omitted <==**

wherever _f_ is continuous, and so at such points _F_ is differentiable. There exist, however, continuous random variables whose _F_ is everywhere continuous but not differentiable, and which therefore do not have a density function. Such random variables occur only very rarely in applications, and we do not discuss them in this book. In fact, we shall use the term continuous random variable—as most introductory books 

> 4 We frequently use the words “point” and “number” interchangeably, ignoring the distinction between a number and its representation on the number line, just as the word “interval” is commonly used for both numbers and points. 

> 5 _f_ is not unique: its values can be changed at a countable number of points, as at _a_ and _b_ , for instance, without affecting the probabilities, which are integrals of _f_ . 

82 4 Random Variables 

**==> picture [177 x 67] intentionally omitted <==**

**Fig. 4.6.** The Uniform Density Function Over [ _a, b_ ]. 

do—to denote random variables that possess a density function, instead of the precise term “absolutely continuous.” 

Often we know only the general shape of the density function and we need to find the value of an unknown constant in its equation. Such constants can be determined ∞ by the requirement that _f_ satisfy �−∞ _[f][ (][t][)][dt]_[=][1, because the integral here equals] the probability that _X_ takes on any value whatsoever. The next example is of this type. 

_Example 4.2.2 (Exponential Waiting Time)._ Assume that the time _T_ in minutes you have to wait on a certain summer night to see a shooting star has a probability density of the form 

**==> picture [225 x 31] intentionally omitted <==**

Find the value of _C_ and the distribution function of _T_ and compute the probability that you have to wait more than 10 minutes. Now, 

**==> picture [308 x 24] intentionally omitted <==**

**==> picture [176 x 81] intentionally omitted <==**

**Fig. 4.7.** The Uniform Distribution Function Over [ _a, b_ ]. 

4.2 Continuous Random Variables 

83 

and so _C_ = 1 _/_ 10. Thus 

**==> picture [233 x 31] intentionally omitted <==**

and, for _t >_ 0, 

**==> picture [273 x 24] intentionally omitted <==**

Consequently, 

**==> picture [251 x 32] intentionally omitted <==**

The distribution of the example above is typical of many waiting time distributions occurring in real life, at least approximately. For instance, the time between the decay of atoms in a radioactive sample, the time one has to wait for the phone to ring in an office, and the time between customers showing up at some store are of this type; the constants just differ. (The reasons for the prevalence of this distribution will be discussed later under the heading “Poisson process.”) 

**Definition 4.2.3 (Exponential Random Variable).** A random variable _T_ is called exponential with parameter _λ >_ 0 if it has density 

**==> picture [219 x 31] intentionally omitted <==**

and distribution function 

**==> picture [227 x 31] intentionally omitted <==**

There exist random variables that are neither discrete nor continuous; they are said to be of _mixed type_ . Here is an example: 

_Example 4.2.3 (A Mixed Random Variable)._ Suppose we toss a fair coin and if it comes up _H_ , then _X_ = 1, and if it comes up _T_ , then _X_ is determined by spinning a pointer and noting its final position on a scale from 0 to 2, that is, _X_ is then uniformly distributed over the interval [0 _,_ 2]. 

The distribution function _F_ is then given by 

**==> picture [237 x 72] intentionally omitted <==**

4 Random Variables 

84 

**==> picture [133 x 114] intentionally omitted <==**

**Fig. 4.8.** A Mixed Type Distribution Function. 

and its graph is given by Figure 4.8. Note that 

**==> picture [241 x 61] intentionally omitted <==**

exists everywhere except at _x_ = 0, 1 and 2, but because of the jump of _F_ at 1, it is not a true density function. Indeed, 

**==> picture [247 x 53] intentionally omitted <==**

and so _F(x)_ ̸= �−∞ _x[f][ (][t][)][dt]_[for all] _[x]_[, as required by the definition of density func-] tions. 

## **Exercises** 

**Exercise 4.2.1.** A continuous random variable _X_ has a density of the form 

**==> picture [235 x 31] intentionally omitted <==**

1. Find _C_ . 

2. Sketch the density function of _X_ . 

4.2 Continuous Random Variables 85 

3. Find the distribution function of _X_ and sketch its graph. 

4. Find the probability P _(X <_ 1 _)_ . 

5. Find the probability P _(_ 2 _< X )_ . 

**Exercise 4.2.2.** A continuous random variable _X_ has a density of the form _f (x)_ = _Ce_[−|] _[x]_[|] , defined on all of R. 

1. Find _C_ . 

2. Sketch the density function of _X_ . 

3. Find the distribution function of _X_ and sketch its graph. 

4. Find the probability P _(_ −2 _< X <_ 1 _)_ . 

5. Find the probability P _(_ 2 _<_ | _X_ | _)_ . 

**Exercise 4.2.3.** A continuous random variable _X_ has a density of the form 

**==> picture [97 x 36] intentionally omitted <==**

1. Find _C_ . 

2. Sketch the density function of _X_ . 

3. Find the distribution function of _X_ and sketch its graph. 

4. Find the probability P _(X <_ 2 _)_ . 

5. Find the probability P _(_ 2 _<_ | _X_ | _)_ . 

**Exercise 4.2.4.** A continuous random variable _X_ has a density of the form 

**==> picture [103 x 37] intentionally omitted <==**

1. Find _C_ . 

2. Sketch the density function of _X_ . 

3. Find the distribution function of _X_ and sketch its graph. 

4. Find the probability P _(X <_ 2 _)_ . 

5. Find the probability P _(_ 2 _<_ | _X_ | _)_ . 

**Exercise 4.2.5.** Let _X_ be a mixed random variable with distribution function 

**==> picture [116 x 73] intentionally omitted <==**

1. Devise an experiment whose outcome is this _X_ . 

2. Find the probability P _(X <_ 1 _/_ 2 _)_ . 

86 4 Random Variables 

3. Find the probability P _(X <_ 3 _/_ 2 _)_ . 

4. Find the probability P _(_ 1 _/_ 2 _< X <_ 2 _)_ . 

5. Find the probability P _(X_ = 1 _)_ . 

6. Find the probability P _(X >_ 1 _)_ . 

7. Find the probability P _(X_ = 2 _)_ . 

**Exercise 4.2.6.** Let _X_ be a mixed random variable with distribution function 

**==> picture [135 x 73] intentionally omitted <==**

1. Devise an experiment whose outcome is this _X_ . 

2. Find the probability P _(X <_ 1 _/_ 2 _)_ . 

3. Find the probability P _(X <_ 3 _/_ 2 _)_ . 

4. Find the probability P _(_ 1 _/_ 2 _< X <_ 2 _)_ . 

5. Find the probability P _(X_ = 1 _)_ . 

6. Find the probability P _(X >_ 1 _)_ . 

7. Find the probability P _(X_ = 3 _/_ 2 _)_ . 

**Exercise 4.2.7.** Let _X_ be a mixed random variable with distribution function _F_ given by the graph in Figure 4.9. 

1. Find a formula for _F(x)_ . 

2. Find the probability P _(X <_ 1 _/_ 2 _)_ . 

3. Find the probability P _(X <_ 3 _/_ 2 _)_ . 

**==> picture [156 x 134] intentionally omitted <==**

**Fig. 4.9.** 

4.3 Functions of Random Variables 87 

**==> picture [156 x 133] intentionally omitted <==**

**Fig. 4.10.** 

4. Find the probability P _(_ 1 _/_ 2 _< X <_ 2 _)_ . 

5. Find the probability P _(X_ = 1 _)_ . 

6. Find the probability P _(X >_ 1 _)_ . 

7. Find the probability P _(X_ = 2 _)_ . 

**Exercise 4.2.8.** Let _X_ be a mixed random variable with distribution function _F_ given by the graph in Figure 4.10. 

1. Find a formula for _F(x)_ . 

2. Find the probability P _(X <_ 1 _/_ 2 _)_ . 

3. Find the probability P _(X <_ 3 _/_ 2 _)_ . 

4. Find the probability P _(_ 1 _/_ 2 _< X <_ 2 _)_ . 

5. Find the probability P _(X_ = 1 _)_ . 

6. Find the probability P _(X >_ 1 _)_ . 

7. Find the probability P _(X_ = 2 _)_ . 

## **4.3 Functions of Random Variables** 

In many applications we need to find the distribution of a function of a random variable. For instance, we may know from measurements the distribution of the radius of stars, and we may want to know the distribution of their volumes. (Probabilities come in—as in several examples of Chapter 1—from a random choice of a single star.) Or, we may know the income distributions in different countries, and want to change scales to be able to compare them. We shall encounter many more examples in the rest of the book. We start off with the change of scale example in a general setting. 

88 4 Random Variables 

_Example 4.3.1 (Linear Functions of Random Variables)._ Let _X_ be a random variable with a known distribution function _FX_ and define a new random variable as _Y_ = _aX_ + _b_ , where _a_ ̸= 0 and _b_ are given constants. 

If _X_ is discrete, then we can obtain the probability function _fY_ of _Y_ very easily by solving the equation in its definition for _X_ : 

**==> picture [317 x 36] intentionally omitted <==**

Equivalently, if _x_ is a possible value of _X_ , that is, _f X (x)_ ̸= 0, then _fY (y)_ = _f X (x)_ for _y_ = _ax_ + _b_ , which is the corresponding possible value of _Y_ . 

If _X_ is continuous, then we cannot imitate the above procedure, because the density function is not a probability. We can, however, obtain the distribution function _FY_ of _Y_ similarly, by solving the inequality in its definition for _X_ : For _a >_ 0, 

**==> picture [328 x 100] intentionally omitted <==**

and for _a <_ 0, 

If _X_ is continuous with density _f X_ , then _FX_ is differentiable and _f X_ = _FX_[′][.] As Equations 4.30 and 4.31 show, then _FY_ is also differentiable. Hence _Y_ too is continuous, with density function 

**==> picture [323 x 36] intentionally omitted <==**

_Example 4.3.2 (Shifting and Stretching a Discrete Uniform Variable)._ Let _X_ denote the number obtained in the roll of a die and let _Y_ = 2 _X_ + 10. Then the p.f. of _X_ is 

**==> picture [238 x 30] intentionally omitted <==**

Thus, using Equation 4.29 with this _f X_ and with _a_ = 2 and _b_ = 10, we get the p.f. of _Y_ as 

**==> picture [281 x 31] intentionally omitted <==**

We can obtain the same result more simply, by tabulating the possible _x_ and _y_ = 2 _x_ + 10 values and the corresponding probabilities: 

4.3 Functions of Random Variables 

89 

|_x_|1|2|3|4|5|6|
|---|---|---|---|---|---|---|
|_y_|12|14|16|18|20|22|
|_fX(x)_= _fY (y)_|1_/_6|1_/_6|1_/_6|1_/_6|1_/_6|1_/_6|



_Example 4.3.3 (Shifting and Stretching a Uniform Variable)._ Let _X_ be uniform on the interval [−1 _,_ 1] and let _Y_ = 2 _X_ + 10. Then the p.d.f. of _X_ is 

**==> picture [230 x 31] intentionally omitted <==**

If _X_ = −1, then _Y_ = 2 _(_ −1 _)_ + 10 = 8, and if _X_ = 1, then _Y_ = 2 · 1 + 10 = 12. Thus, the interval [−1 _,_ 1] gets changed into [8 _,_ 12], and so Equation 4.32, with the present _f X_ and with _a_ = 2 and _b_ = 10, yields 

**==> picture [267 x 31] intentionally omitted <==**

Notice that here the support of the p.d.f. got shifted and stretched in much the same way as the support of the p.f. in the preceding example, but there the values of the p.f. remained 1 _/_ 6, while here the values of the p.d.f. became halved. The reason for this difference is clear: In the discrete case, the number of possible values has not changed (both _X_ and _Y_ had six), but in the continuous case the interval of support got stretched by a factor of 2 (from length 2 to length 4) and so, to compensate for that, in order to have a total area of 1, we had to halve the density. 

We are going to generalize the previous examples in two steps: First, we consider the case in which _Y_ is an invertible function of _X_ , and then the case in which it is not. 

**Theorem 4.3.1 (Distribution of a One-to-one Function of a Random Variable).** _Let X be a random variable with a known distribution function FX and define a new random variable as Y_ = _g(X ), where g is a one-to-one function on_ R _, and write g_[−][1] _for the inverse of g._ 

_If X is discrete, then the probability function fY of Y is obtained from the probability function f X of X by_[6] 

**==> picture [304 x 31] intentionally omitted <==**

_If X is of any type and g is strictly increasing, then the distribution function FY of Y is obtained from the distribution function FX of X by_ 

> 6 Remember that _X_ is a function on the sample space, and so Range _(X )_ = set of all possible values of _X_ . 

90 4 Random Variables 

**==> picture [306 x 43] intentionally omitted <==**

_If X is of any type and g is strictly decreasing, then the distribution function FY of Y is obtained from the distribution function FX of X by_ 

**==> picture [320 x 54] intentionally omitted <==**

_If X is continuous and has density function f X , and g is differentiable, in addition to being one-to-one, then Y has a density function fY given by_ 

**==> picture [321 x 51] intentionally omitted <==**

The proof of this theorem is very much like Example 4.3.1, and is left as an exercise. 

_Example 4.3.4 (Squaring a Binomial)._ Let _X_ be binomial with parameters _n_ = 3 and _p_ = 1 _/_ 2 and let _Y_ = _X_[2] . Then we can obtain _fY_ by tabulating the possible _X_ and _Y_ = _X_[2] values and the corresponding probabilities: 

|_x_|0|1|2|3|
|---|---|---|---|---|
|_y_|0|1|4|9|
|_fX(x)_= _fY (y)_|1_/_8|3_/_8|3_/_8|1_/_8|



_Example 4.3.5 (Squaring a Positive Uniform Random Variable)._ Let _X_ be uniform on the interval [1 _,_ 3] and let _Y_ = _X_[2] . Then the p.d.f. of _X_ is 

**==> picture [226 x 31] intentionally omitted <==**

Now, _g(X )_ = _X_[2] is one-to-one for the possible values of _X_ , which are positive, and so 

**==> picture [304 x 13] intentionally omitted <==**

and, by the chain rule, 

4.3 Functions of Random Variables 91 

**==> picture [313 x 39] intentionally omitted <==**

This result could also be obtained by substituting the present _f X_ into Equation 4.40. 

We can check that this _fY_ is indeed a density function: 

**==> picture [258 x 28] intentionally omitted <==**

_Example 4.3.6 (Random Number Generation)._ An important application of Theorem 4.3.1 is to the computer simulation of physical systems with random inputs. Most mathematical and statistical software packages produce so-called random numbers (or more precisely: pseudo-random numbers) that are uniformly distributed on the interval [0 _,_ 1]. (Though such numbers are generated by deterministic algorithms, they are for most practical purposes a good substitute for samples of independent, uniform random variables on the interval [0 _,_ 1].) Often, however, we need random numbers with a different distribution, and want to transform the uniform random numbers to new numbers that have the desired distribution. 

Suppose we need random numbers that have the continuous distribution function _F_ , such that _F_ is strictly increasing where it is not 0 or 1. (The restrictions on _F_ can be removed, but we do not want to get into this.) Then _F_ has a strictly increasing inverse _F_[−][1] over [0 _,_ 1], which we can use as the function _g_ in Theorem 4.3.1. Thus, letting _Y_ = _F_[−][1] _(X )_ , with _X_ being uniform on [0 _,_ 1], we have 

**==> picture [311 x 12] intentionally omitted <==**

where the last step follows from the fact that P _(X_ ≤ _x)_ = _x_ on [0 _,_ 1] for an _X_ that is uniform on [0 _,_ 1]. (See Equation 4.16.) 

Thus, if _x_ 1, _x_ 2, _. . ._ are random numbers uniform on [0 _,_ 1] produced by the generator, then the numbers _y_ 1 = _F_[−][1] _(x_ 1 _)_ , _y_ 2 = _F_[−][1] _(x_ 2 _)_ , _. . ._ are random numbers with the distribution function _F_ . ♦ 

If _g_ is not one-to-one, we can still follow the procedures of Example 4.3.1 but, for some _y_ , we have more than one solution of the equation _y_ = _g(x)_ or of the corresponding inequality, and we must consider all of those solutions, as in the following example. 

_Example 4.3.7 (The X_[2] _Function)._ Let _X_ be a random variable with a known distribution function _FX_ and define a new random variable as _Y_ = _X_[2] . 

If _X_ is discrete, then we can obtain the probability function _fY_ of _Y_ as 

**==> picture [323 x 55] intentionally omitted <==**

92 4 Random Variables 

For continuous _X_ , the distribution function _FY_ of _Y_ is given by 

**==> picture [82 x 12] intentionally omitted <==**

**==> picture [296 x 31] intentionally omitted <==**

and for discrete _X_ , we have 

**==> picture [337 x 42] intentionally omitted <==**

If _X_ is continuous and has density function _f X_ , then differentiating Equation 4.47 we get 

**==> picture [305 x 38] intentionally omitted <==**

_Example 4.3.8 (Distribution of (X_ − 2 _)_[2] _for a Binomial)._ Let _X_ be binomial with parameters _n_ = 3 and _p_ = 1 _/_ 2, and let _Y_ = _(X_ − 2 _)_[2] . Rather than developing a formula like Equation 4.46, the best way to proceed is to tabulate the possible values of _X_ and _Y_ and the corresponding probabilities, as in Example 4.3.4: 

|_x_|0|1|2|3|
|---|---|---|---|---|
|_y_|4|1|0|1|
|_fX(x)_|1_/_8|3_/_8|3_/_8|1_/_8|



Now, _Y_ = 1 occurs when _X_ = 1 or 3. Since these cases are mutually exclusive, P _(Y_ = 1 _)_ = P _(X_ = 1 _)_ + P _(X_ = 3 _)_ = 3 _/_ 8 + 1 _/_ 8 = 1 _/_ 2. Hence, the table of _fY_ is 

|_y_|0|1|4|
|---|---|---|---|
|_fY (y)_|3_/_8|1_/_2|1_/_8|



_Example 4.3.9 (Distribution of X_[2] _for a Uniform X)._ Let _X_ be uniform on the interval [−1 _,_ 1] and let _Y_ = _X_[2] . Then, by Formula 4.16, 

**==> picture [241 x 49] intentionally omitted <==**

Substituting this _FX_ into Equation 4.47, and observing that 

**==> picture [227 x 41] intentionally omitted <==**

we get 

**==> picture [229 x 43] intentionally omitted <==**

We can obtain the density of _Y_ by differentiating _FY_ , as 

**==> picture [231 x 53] intentionally omitted <==**

The methods of the above examples can be generalized to other functions as well, and lead to the following theorem: 

**Theorem 4.3.2 (Distribution of an Arbitrary Function of a Random Variable).** _Let X be a random variable with a known distribution function FX and define a new random variable as Y_ = _g(X ), where g is any function on_ R _. Let g_[−][1] _(A) denote the inverse image of any set A of real numbers under the mapping g, that is, let g_[−][1] _(A)_ = { _x_ : _g(x)_ ∈ _A_ } _._ 

_If X is discrete, then the probability function fY of Y is obtained from the probability function f X of X by_ 

**==> picture [311 x 38] intentionally omitted <==**

_If X is continuous and has density function f and I is any interval in_ R _, then, for g such that_ { _X_ ∈ _g_[−][1] _(I )_ } _is an event,_[7] 

**==> picture [279 x 25] intentionally omitted <==**

_If X is of any type, then the distribution function FY of Y is obtained from the distribution of X by_ 

**==> picture [233 x 12] intentionally omitted <==**

_provided g is such that g_[−][1] _((_ −∞ _, y_ ] _) is an event._ 

> 7 Functions that satisfy this condition are called measurable and are discussed in more advanced books. Most functions encountered in practice, such as continuous or monotone functions are measurable. 

4 Random Variables 

94 

_If X is continuous and has density function f X and g is differentiable and, for all y_ ∈ R _, g_[−][1] _(_ { _y_ } _) is finite or countably infinite with g_[′] _(x)_ ̸= 0 _on g_[−][1] _(_ { _y_ } _), then Y has a density function fY given by_ 

**==> picture [313 x 44] intentionally omitted <==**

We omit the proof. Also often, in particular cases, instead of substituting into the formulas of Theorem 4.3.2, it is easier to develop them from scratch as we did, for example, for Equation 4.47. 

_Example 4.3.10 (Coordinates of a Uniform Random Variable on a Circle)._ Suppose that a point is moving around a circle of radius _r_ centered at the origin of the _xy_ coordinate system with constant speed, and we observe it at a random instant. What is the distribution of each of the point’s coordinates at that time? 

Since the point is observed at a random instant, its position is uniformly distributed on the circle. Thus its polar angle _�_ is a uniform random variable on the interval [0 _,_ 2 _π_ ], with constant density _f�(θ)_ = 1 _/(_ 2 _π)_ there and 0 elsewhere. We _X_ = _r_ cos _�_ and _Y_ = _r_ sin _�_ . 

Now, for a given _x_ = _r_ cos _θ_ , there are two solutions modulo 2 _π_ : _θ_ 1 = arccos _(x/r )_ and _θ_ 2 = 2 _π_ − arccos _(x/r )_ . So if _X_ ≤ _x_ , then _�_ falls in the angle on the left between these two values. Thus 

**==> picture [321 x 49] intentionally omitted <==**

Hence 

**==> picture [271 x 37] intentionally omitted <==**

Alternatively we can obtain the density of _X_ by direct substitution into Equation 4.57: The _y_ there is our _x_ now and the _x_ there is _θ_ , while _y_ = _g(x)_ becomes _x_ = _g(θ)_ = _r_ cos _θ_ . Then | _g_[′] _(θ)_ | = | − _r_ sin _θ_ | = _r_ √1 − cos[2] _θ_ = _r_ ~~�~~ 1 − _(x/r )_[2] = √ _r_[2] − _x_[2] . Furthermore, for | _x_ | _< r_ , _g_[−][1] _(_ { _x_ } _)_ = { _θ_ 1 _, θ_ 2} and so _fY (y)_ =[�] _x_ ∈ _g_[−][1] _(_ { _y_ } _)[f][X][(][x][)/]_[|] _[g]_[′] _[(][x][)]_[|][becomes] _[f][X][(][x][)]_[=][�] _θ_ ∈{ _θ_ 1 _,θ_ 2}[[1] _[/(]_[2] _[π)]_[]][·] 1 _/_ ~~√~~ _r_[2] − _x_[2] = 1 _/(π_ √ _r_[2] − _x_[2] _)_ , since there are two equal terms in the sum. This result is, of course, the same as before. The distribution function can now be obtained from _f X_ by integration. 

The density of _X_ can also be obtained directly from Figure 4.11 by using Equation 4.13. For _x >_ 0 and _dx >_ 0, the variable _X_ falls into the interval [ _x, x_ + _dx_ ] if and only if _�_ falls into either of the intervals of size _dθ_ at _θ_ 1 and _θ_ 2. (For negative 

4.3 Functions of Random Variables 95 

**==> picture [144 x 149] intentionally omitted <==**

**Fig. 4.11.** Density of the _x_ -coordinate of a random point on a circle. 

_x_ or _dx_ , we need obvious modifications.) Thus, _f X (x)dx_ = 2 · [1 _/(_ 2 _π )_ ] _dθ_ , and so _f X (x)_ = _(_ 1 _/π)_ · [ _(dθ)/(dx)_ ] = _(_ 1 _/π)_ · 1 _/_ [ _(dx)/(dθ)_ ] = 1 _/(π_ ~~√~~ _r_[2] − _x_[2] _)_ as before. We leave the analogous computation for the distribution of the _y_ -coordinate as an exercise. 

## **Exercises** 

**Exercise 4.3.1.** Let _X_ be a discrete uniform random variable with possible values −5 _,_ −4 _, . . . ,_ 4 _,_ 5. Find the probability function and the distribution function of _Y_ = _X_[2] − 3 _X_ . 

**Exercise 4.3.2.** Let _X_ be a binomial random variable with parameters _p_ = 1 _/_ 2 and _n_ = 6. Find the probability function and the distribution function of _Y_ = _X_[2] − 2 _X_ . 

**Exercise 4.3.3.** Let _X_ be a Bernoulli random variable with _p_ = 1 _/_ 2, and _Y_ = arctan _X_ . Find the probability function and the distribution function of _Y_ . 

**Exercise 4.3.4.** Let _X_ be a discrete random variable with probability function _f X_ . Find formulas for the probability function and the distribution function of _Y_ = _(X_ − _a)_[2] , where _a_ is an arbitrary constant. 

**Exercise 4.3.5.** Let _X_ be a random variable uniformly distributed on the interval [0 _,_ 1], and _Y_ = ln _X_ . Find the density function and the distribution function of _Y_ . 

**Exercise 4.3.6.** Let _X_ be a random variable uniformly distributed on the interval [−1 _,_ 1], and _Y_ = | _X_ |. Find the density function and the distribution function of _Y_ . 

**Exercise 4.3.7.** Let _X_ be a continuous random variable with density function _f X_ . Find formulas for the density function and the distribution function of _Y_ = | _X_ |. 

96 4 Random Variables 

**Exercise 4.3.8.** Assume that the distribution of the radius _R_ of stars has a density function _f R_ . Find formulas for the density and the distribution function of their volume _V_ = _(_ 4 _/_ 3 _)R_[3] _π_ . 

**Exercise 4.3.9.** Find the density and the distribution function of _Y_ in Example 4.3.10. 

**Exercise 4.3.10.** Let _X_ be a continuous random variable with density _f X_ . Find formulas for the density and the distribution function of _Y_ = _(X_ − _a)_[2] , where _a_ is an arbitrary constant. 

**Exercise 4.3.11.** Let _X_ be a continuous random variable with a continuous distribution function _F_ that is strictly increasing where it is not 0 or 1. Show that the random variable _Y_ = _F(X )_ is uniformly distributed on the interval [0 _,_ 1]. 

**Exercise 4.3.12.** Let _X_ be a random variable uniformly distributed on the interval [−2 _,_ 2], and _Y_ = _(X_ − 1 _)_[2] . 

- (a) Find the density function and the distribution function of _X_ . 

- (b) Find the distribution function and the density function of _Y_ . 

## **4.4 Joint Distributions** 

In many applications, we need to consider two or more random variables simultaneously. For instance, the two-way classification of voters in Example 3.3.3 can be regarded to involve two random variables, if we assign numbers to the various age groups and party affiliations. 

In general, we want to consider joint probabilities of events defined by two or more random variables on the same sample space. The probabilities of all such events constitute _the joint distribution_ or the _bivariate_ (for two variables) or _multivariate_ (for more than two variables) _distribution_ of the given random variables and can be described by their joint p.f., d.f., or p.d.f., much as for single random variables. 

**Definition 4.4.1 (Joint Probability Function).** Let _X_ and _Y_ be two discrete random variables on the same sample space. The function of two variables defined by _f (x, y)_ = P _(X_ = _x, Y_ = _y)_ ,[8] for all possible values[9] _x_ of _X_ and _y_ of _Y_ , is called the joint or bivariate probability function of _X_ and _Y_ or of the pair _(X, Y )_ . 

Similarly, for a set of _n_ random variables on the same sample space, with _n_ a positive integer greater than 2, we define the joint or multivariate probability function of _(X_ 1 _, X_ 2 _, . . . , Xn)_ as the function given by 

**==> picture [234 x 10] intentionally omitted <==**

for all possible values _xi_ of each _Xi_ , or for all _(x_ 1 _, x_ 2 _, . . . , xn)_ ∈ R _[n]_ . 

> 8 P _(X_ = _x, Y_ = _y)_ stands for P _(X_ = _x_ and _Y_ = _y)_ = P _(_ { _X_ = _x_ } ∩{ _Y_ = _y_ } _)_ . 

> 9 Sometimes _f (x, y)_ is defined for all real numbers _x, y_ , with _f (x, y)_ = 0 if P _(X_ = _x)_ = 0 or P _(Y_ = _y)_ = 0. 

4.4 Joint Distributions 97 

If for two random variables we sum _f (x, y)_ over all possible values _y_ of _Y_ , then we get the ( _marginal_ )[10] probability function _f X_ (or _f_ 1) of _X_ . Indeed, 

**==> picture [312 x 46] intentionally omitted <==**

Similarly, if we sum _f (x, y)_ over all possible values _x_ of _X_ , then we get the probability function _fY_ (or _f_ 2) of _Y_ , and if we sum _f (x, y)_ over all possible values _x_ of _X_ and _y_ of _Y_ both, in either order, then, of course, we get 1. 

For _n_ random variables, if we sum _f (x_ 1 _, x_ 2 _, . . . , xn)_ over all possible values _xi_ of any _Xi_ , then we get the joint (marginal) probability function of the _n_ − 1 random variables _X j_ with _j_ ̸= _i_ , and if we sum over all possible values of any _k_ of them, then we get the joint (marginal) probability function of the remaining _n_ − _k_ random variables. 

**Definition 4.4.2 (Joint Distribution Function).** Let _X_ and _Y_ be two arbitrary random variables on the same sample space. The function of two variables defined by _F(x, y)_ = P _(X_ ≤ _x, Y_ ≤ _y)_ , for all real _x_ and _y_ , is called the joint or bivariate distribution function of _X_ and _Y_ or of the pair _(X, Y )_ . 

The functions[11] _FX (x)_ = _F(x,_ ∞ _)_ and _FY (y)_ = _F(_ ∞ _, y)_ are called the (marginal) distribution functions of _X_ and _Y_ . 

Similarly, for a set of _n_ random variables on the same sample space, with _n_ a positive integer greater than 2, we define the joint or multivariate distribution function of _(X_ 1 _, X_ 2 _, . . . , Xn)_ as the function given by _F(x_ 1 _, x_ 2 _, . . . , xn)_ P _(X_ 1 ≤ _x_ 1 _, X_ 2 ≤ _x_ 2 _, . . . , Xn_ ≤ _xn)_ , for all real numbers _x_ 1 _, x_ 2 _, . . . , xn_ . 

If we substitute ∞ for any of the arguments of _F(x_ 1 _, x_ 2 _, . . . , xn)_ , we get the marginal d.f.’s of the random variables that correspond to the remaining arguments. 

For joint distributions, we have the following obvious theorem: 

## **Theorem 4.4.1 (Joint Distribution of Two Functions of Two Discrete Random** 

**Variables).** _If X and Y are two discrete random variables with joint probability function f X,Y (x, y) and U_ = _g(X, Y ) and V_ = _h(X, Y ) any two functions, then the joint probability function of U and V is given by_ 

**==> picture [260 x 23] intentionally omitted <==**

_Example 4.4.1 (Sum and Absolute Difference of Two Dice)._ Roll two fair dice as in Example 1.3.3, and let _X_ and _Y_ denote the numbers obtained with them. Find the joint probability function of _U_ = _X_ + _Y_ and _V_ = | _X_ − _Y_ |. 

First, we construct a table of the values of _U_ and _V_ , for all possible outcomes _x_ and _y_ (see Table 4.1): 

> 10 The adjective “marginal” is really unnecessary; we just use it occasionally to emphasize the relation to the joint distribution. 

> 11 _F(x,_ ∞ _)_ is shorthand for lim _y_ →∞ _F(x, y)_ , etc. 

98 4 Random Variables 

**Table 4.1.** The values of _U_ = _X_ + _Y_ and _V_ = | _X_ − _Y_ | for the numbers _X_ and _Y_ showing on two dice. 

|_y_\_x_|1|2|3|4|5|6|
|---|---|---|---|---|---|---|
|1|2,0|3,1|4,2|5,3|6,4|7,5|
|2|3,1|4,0|5,1|6,2|7,3|8,4|
|3|4,2|5,1|6,0|7,1|8,2|9,3|
|4|5,3|6,2|7,1|8,0|9,1|10,2|
|5|6,4|7,3|8,2|9,1|10,0|11,1|
|6|7,5|8,4|9,3|10,2|11,1|12,0|



By assumption, each pair of _x_ and _y_ values has probability 1 _/_ 36, and so each pair _(u, v)_ of _U_ and _V_ values has as its probability 1 _/_ 36 times the number of boxes in which it appears. Hence, for instance, _fU,V (_ 3 _,_ 1 _)_ = P _(U_ = 3 _, V_ = 1 _)_ = P _(X_ = 1 _, Y_ = 2 _)_ + P _(X_ = 2 _, Y_ = 1 _)_ = 2 _/_ 36. Thus, the joint probability function _fU,V (u, v)_ of _U_ and _V_ is given by Table 4.2, with the marginal probability function _fU (u)_ shown as the row sums on the right margin and the marginal probability function _fV (v)_ shown as the column sums on the bottom margin. 

**Table 4.2.** The joint and marginal probability functions of _U_ = _X_ + _Y_ and _V_ = | _X_ − _Y_ | for the numbers _X_ and _Y_ showing on two dice. 

|_u_\_v_|0|1|2|3|4|5|_fU (u)_|
|---|---|---|---|---|---|---|---|
|2|1_/_36|0|0|0|0|0|1_/_36|
|3|0|2_/_36|0|0|0|0|2_/_36|
|4|1_/_36|0|2_/_36|0|0|0|3_/_36|
|5|0|2_/_36|0|2_/_36|0|0|4_/_36|
|6|1_/_36|0|2_/_36|0|2_/_36|0|5_/_36|
|7|0|2_/_36|0|2_/_36|0|2_/_36|6_/_36|
|8|1_/_36|0|2_/_36|0|2_/_36|0|5_/_36|
|9|0|2_/_36|0|2_/_36|0|0|4_/_36|
|10|1_/_36|0|2_/_36|0|0|0|3_/_36|
|11|0|2_/_36|0|0|0|0|2_/_36|
|12|1_/_36|0|0|0|0|0|1_/_36|
|_fV (v)_|6_/_36|10_/_36|8_/_36|6_/_36|4_/_36|2_/_36|1|



4.4 Joint Distributions 

99 

**Table 4.3.** The values of _X_ = max _(X_ 1 _, X_ 2 _, X_ 3 _)_ and _Y_ = min _(X_ 1 _, X_ 2 _, X_ 3 _)_ . 

|_X_1|1|1|1|1|1|1|2|2|2|2|2|2|3|3|3|3|3|3|4|4|4|4|4|4|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|_X_2|2|2|3|3|4|4|1|1|3|3|4|4|1|1|2|2|4|4|1|1|2|2|3|3|
|_X_3|3|4|2|4|2|3|3|4|1|4|1|3|2|4|1|4|1|2|2|3|1|3|1|2|
|_X_|3|4|3|4|4|4|3|4|3|4|4|4|3|4|3|4|4|4|4|4|4|4|4|4|
|_Y_|1|1|1|1|1|1|1|1|1|2|1|2|1|1|1|2|1|2|1|1|1|2|1|2|



_Example 4.4.2 (Maximum and Minimum of Three Integers)._ Choose three numbers _X_ 1 _, X_ 2 _, X_ 3 without replacement and with equal probabilities from the set {1 _,_ 2 _,_ 3 _,_ 4}, and let _X_ = max{ _X_ 1 _, X_ 2 _, X_ 3} and _Y_ = min{ _X_ 1 _, X_ 2 _, X_ 3}. Find the joint probability function of _X_ and _Y_ . 

First, In Table 4.3 we list the set of all 24 possible outcomes, together with the values of _X_ and _Y_ : 

Now, each possible outcome has probability 1 _/_ 24, and so we just have to count the number of times each pair of _X, Y_ values occurs and multiply it by 1 _/_ 24 to get the probability function _f (x, y)_ of _(X, Y )_ . This p.f. is given in Table 4.4, together with the marginal probabilities _fY (y)_ on the right and _f X (x)_ at the bottom. 

**Table 4.4.** The joint p.f. and marginals of _X_ = max _(X_ 1 _, X_ 2 _, X_ 3 _)_ and _Y_ = min _(X_ 1 _, X_ 2 _, X_ 3 _)_ . 

|_y_\_x_|3|4|Any_x_|
|---|---|---|---|
|1|1/4|1/2|3/4|
|2|0|1/4|1/4|
|Any _y_|1/4|3/4|1|



_Example 4.4.3 (Multinomial Distribution)._ Suppose we have _k_ types of objects and we perform _n_ independent trials of choosing one of these objects, with probabilities _p_ 1 _, p_ 2 _, . . . , pk_ for the different types in each of the trials, where _p_ 1+ _p_ 2+· · ·+ _pk_ = 1. Let _N_ 1 _, N_ 2 _, . . . , Nk_ denote the numbers of objects obtained in each category. Then clearly, the joint probability function of _N_ 1 _, N_ 2 _, . . . , Nk_ is given by 

**==> picture [283 x 39] intentionally omitted <==**

for every choice of nonnegative integers _n_ 1 _, n_ 2 _, . . . , nk_ with _n_ 1 + _n_ 2 +· · ·+ _nk_ = _n_ , and _f (n_ 1 _, n_ 2 _, . . . , nk)_ = 0 otherwise. ♦ 

Next, we consider the joint distributions of continuous random variables. 

100 4 Random Variables 

**Definition 4.4.3 (Joint Density Function).** Let _X_ and _Y_ be two continuous random variables on the same probability space. If there exists an integrable nonnegative function _f (x, y)_ on R[2] such that 

**==> picture [271 x 26] intentionally omitted <==**

for all real numbers _a, b, c, d_ , then _f_ is called the joint or bivariate probability density function of _X_ and _Y_ or of the pair _(X, Y )_ , and _X_ and _Y_ are said to be jointly continuous. 

Similarly, for a set of _n_ continuous random variables on the same probability space, with _n_ a positive integer greater than 2, if there exists an integrable nonnegative function _f (x_ 1 _, x_ 2 _, . . . , xn)_ on R _[n]_ such that, for any coordinate rectangle[12] _R_ of R _[n]_ , 

**==> picture [322 x 23] intentionally omitted <==**

then _f_ is called the joint or multivariate probability density function of _X_ 1 _, X_ 2 _, . . . , Xn_ or of the point or vector _(X_ 1 _, X_ 2 _, . . . , Xn)_ , and _X_ 1 _, X_ 2 _, . . . , Xn_ are said to be jointly continuous. 

Similarly as for discrete variables, in the continuous bivariate case �−∞∞ _[f][ (][x][,][ y][)][dx]_ ∞ = _fY (y)_ is the (marginal) density of _Y_ , and �−∞ _[f][ (][x][,][ y][)][dy]_[=] _f X (x)_ is the (marginal) density of _X_ . In the multivariate case, integrating the joint density over any _k_ of its arguments from −∞ to ∞, we get the (marginal) joint density of the remaining _n_ − _k_ random variables. 

The relationship between the p.d.f. and the d.f. is analogous to the one for a single random variable: For a continuous bivariate distribution 

**==> picture [279 x 24] intentionally omitted <==**

and 

**==> picture [212 x 26] intentionally omitted <==**

wherever the derivative on the right-hand side exists and is continuous. Similar relations exist for multivariate distributions. 

An important class of joint distributions is obtained by generalizing the notion of a uniform distribution on an interval to higher dimensions: 

**Definition 4.4.4 (Uniform Distribution on Various Regions).** Let _D_ be a region of R _[n]_ , with _n_ -dimensional volume _V_ . Then the point _(X_ 1 _, X_ 2 _, . . . , Xn)_ is said to be 

12 That is, a Cartesian product of _n_ intervals; one from each coordinate axis. 

4.4 Joint Distributions 101 

**==> picture [100 x 100] intentionally omitted <==**

**Fig. 4.12.** _D_ is the shaded area. 

chosen at random or uniformly distributed on _D_ , if its distribution is given by the density function[13] 

**==> picture [275 x 31] intentionally omitted <==**

_Example 4.4.4 (Uniform Distribution on the Unit Square)._ Let _D_ be the closed unit square of R[2] , that is, _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ 1 _,_ 0 ≤ _y_ ≤ 1}. Then the random point _(X, Y )_ is uniformly distributed on _D_ , if its distribution is given by the density function 

**==> picture [227 x 31] intentionally omitted <==**

Clearly, the marginal densities are the uniform densities on the [0 _,_ 1] intervals of the _x_ and _y_ axes, respectively. 

_Example 4.4.5 (Uniform Distribution on Part of the Unit Square)._ Let _D_ be the union of the lower-left quarter and of the upper-right quarter of the unit square of R[2] , that is, _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ 1 _/_ 2 _,_ 0 ≤ _y_ ≤ 1 _/_ 2}∪{ _(x, y)_ : 1 _/_ 2 ≤ _x_ ≤ 1 _,_ 1 _/_ 2 ≤ _y_ ≤ 1} as shown in Figure 4.12. 

Then, clearly, the area of _D_ is 1/2, and so the density function of a random point _(X, Y )_ , uniformly distributed on _D_ is given by 

**==> picture [227 x 31] intentionally omitted <==**

> 13 Note that it makes no difference for this assignment of probabilities whether we consider the region _D_ open or closed or, more generally, whether we include or omit any set of points of dimension less than _n_ . 

102 4 Random Variables 

The surprising thing about this distribution is that the marginal densities are again the uniform densities on the [0 _,_ 1] intervals of the _x_ - and _y_ -axes, just as in the previous example, although the joint density is very different and not even continuous on the unit square. 

_Example 4.4.6 (Uniform Distribution on a Diagonal of the Unit Square)._ Let _D_ again be the unit square of R[2] , that is, _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ 1 _,_ 0 ≤ _y_ ≤ 1}, and let the random point _(X, Y )_ be uniformly distributed on the diagonal _y_ = _x_ between the vertices _(_ 0 _,_ 0 _)_ and _(_ 1 _,_ 1 _)_ , that is, on the line-segment _L_ = { _(x, y)_ : _y_ = _x,_ 0 ≤ _x_ ≤ 1}. In other words, assign probabilities to regions _A_ in the plane by 

**==> picture [236 x 24] intentionally omitted <==**

Clearly, again, the marginal densities are the uniform densities on the [0 _,_ 1] intervals of the _x_ - and _y_ -axes, respectively. Note, however, that _X_ and _Y_ are not jointly continuous (nor discrete) and do not have a joint density function, in spite of _X_ and _Y_ being continuous separately. 

_Example 4.4.7 (Uniform Distribution on the Unit Disc)._ Let _D_ be the unit disc of R[2] , that is, _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1}. Then the random point _(X, Y )_ is uniformly distributed on _D_ , if its distribution is given by the density function 

**==> picture [232 x 31] intentionally omitted <==**

The marginal density of _X_ is obtained from its definition _f X (x)_ = �−∞∞ _[f][ (][x][,][ y][)][dy]_[.] Now, for any fixed _x_ ∈ _(_ −1 _,_ 1 _)_ , _f (x, y)_ ̸= 0 if and only if − ~~√~~ 1 − _x_[2] _< y <_ ~~√~~ 1 − _x_[2] and so, for such _x_ 

**==> picture [266 x 30] intentionally omitted <==**

Thus, 

**==> picture [253 x 31] intentionally omitted <==**

By symmetry, the marginal density of _Y_ is the same, just with _x_ replaced by _y_ : 

**==> picture [252 x 48] intentionally omitted <==**

Frequently, as for single random variables, we know the general form of a joint distribution except for an unknown coefficient, which we determine from the requirement that the total probability must be 1. 

4.4 Joint Distributions 103 

**==> picture [42 x 76] intentionally omitted <==**

**Fig. 4.13.** The range of _x_ for a given _y_ . 

_Example 4.4.8 (A Distribution on a Triangle)._ Let _D_ be the triangle in R[2] given by _D_ = { _(x, y)_ : 0 _< x,_ 0 _< y, x_ + _y <_ 1}, and let _(X, Y )_ have the density function 

**==> picture [235 x 31] intentionally omitted <==**

Find the value of _C_ and compute the probability P _(X < Y )_ . Then, by Figure 4.13, 

**==> picture [309 x 83] intentionally omitted <==**

Thus _C_ = 60. 

To compute the probability P _(X < Y )_ we have to integrate _f_ over those values _(x, y)_ of _(X, Y )_ for which _x < y_ holds, that is, for the half of the triangle _D_ above the _y_ = _x_ line. (See Fig. 4.14.) Thus 

**==> picture [335 x 96] intentionally omitted <==**

104 4 Random Variables 

**==> picture [54 x 82] intentionally omitted <==**

**Fig. 4.14.** The integration limits for P _(X < Y )_ . 

The second part of the above example is an instance of the following general principle: If _(X, Y )_ is continuous with joint p.d.f. _f_ , and _A_ is any set[14] in R[2] , then 

**==> picture [244 x 24] intentionally omitted <==**

In particular, if the set _A_ is defined by a function _g_ so that _A_ = { _(x, y)_ : _g(x, y)_ ≤ _a_ }, for some constant _a_ , then 

**==> picture [262 x 25] intentionally omitted <==**

Relations similar to Equations 4.78 and 4.79 hold for discrete random variables as well, we just have to replace the integrals by sums. 

Equation 4.79 shows how to obtain the d.f. of a new random variable _Z_ = _g(X, Y )_ . This is illustrated in the following example. 

_Example 4.4.9 (Distribution of the Sum of the Coordinates of a Point)._ Let the random point _(X, Y )_ be uniformly distributed on the unit square _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ 1, 0 ≤ _y_ ≤ 1}, as in Example 4.4.4. Find the d.f. of _Z_ = _X_ + _Y_ . 

By Equation 4.79, (see Fig. 4.15) 

**==> picture [303 x 26] intentionally omitted <==**

**==> picture [153 x 10] intentionally omitted <==**

**==> picture [293 x 55] intentionally omitted <==**

> 14 More precisely, _A_ is any set in R2 such that { _s_ : _(X (s), Y (s))_ ∈ _A_ } is an event. 

4.4 Joint Distributions 105 

and so the p.d.f. of _Z_ is 

**==> picture [249 x 55] intentionally omitted <==**

**==> picture [311 x 128] intentionally omitted <==**

**Fig. 4.15.** The region { _x_ + _y_ ≤ _z_ } ∩ _D_ , depending on the value of _z_ . 

## **Exercises** 

**Exercise 4.4.1.** Roll two dice as in Example 4.4.1. Find the joint probability function of _U_ = _X_ + _Y_ and _V_ = _X_ − _Y_ . 

**Exercise 4.4.2.** Roll two dice as in Example 4.4.1. Find the joint probability function of _U_ = max _(X, Y )_ and _V_ = min _(X, Y )_ . 

**Exercise 4.4.3.** Roll six dice. Find the probabilities of obtaining 

1. each of the six possible numbers once, 

2. one 1, two 2’s, and three 3’s. 

**Exercise 4.4.4.** Let the random point _(X, Y )_ be uniformly distributed on the triangle _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ _y_ ≤ 1}. Find the marginal densities of _X_ and _Y_ and plot their graphs. 

**Exercise 4.4.5.** Let the random point _(X, Y )_ be uniformly distributed on the unit disc _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1}. Find the d.f. and the p.d.f. of the point’s distance _Z_ = √ _X_[2] + _Y_[2] from the origin. 

106 4 Random Variables 

**Exercise 4.4.6.** Let _(X, Y )_ be continuous with density _f (x, y)_ = _Ce_[−] _[x]_[−][2] _[y]_ for _x_ ≥ 0 _, y_ ≥ 0 and 0 otherwise. Find 

1. the value of the constant _C_ , 

2. the marginal densities of _X_ and _Y_ , 

3. the joint d.f. _F(x, y)_ , 

4. P _(X < Y )_ . 

**Exercise 4.4.7.** Let _(X, Y )_ be continuous with density _f (x, y)_ = _Cxy_[2] on the triangle _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ _y_ ≤ 1} and 0 otherwise. Find 

1. the value of the constant _C_ , 

2. the marginal densities of _X_ and _Y_ , 

3. the joint d.f. _F(x, y)_ , 

4. P _(X > Y_[2] _)_ . 

**Exercise 4.4.8.** Let the random point _(X, Y )_ be uniformly distributed on the square _D_ = { _(x, y)_ : −1 ≤ _x_ ≤ 1 _,_ −1 ≤ _y_ ≤ 1}. Find the d.f. and the p.d.f. of _Z_ = _X_ + _Y_ . 

**Exercise 4.4.9.** Show that, for any random variables _X_ and _Y_ and any real numbers _x_ 1 _< x_ 2 and _y_ 1 _< y_ 2, 

P _(x_ 1 _< X_ ≤ _x_ 2 _, y_ 1 _< Y_ ≤ _y_ 2 _)_ = _F(x_ 2 _, y_ 2 _)_ − _F(x_ 1 _, y_ 2 _)_ + _F(x_ 1 _, y_ 1 _)_ − _F(x_ 2 _, y_ 1 _)._ 

## **4.5 Independence of Random Variables** 

The notion of the independence of events can easily be extended to random variables, by applying the product rule to their joint disributions. 

**Definition 4.5.1 (Independence of Two Random Variables).** Two random variables _X_ and _Y_ are said to be independent of each other if, for all intervals _A_ and _B_ , 

**==> picture [252 x 10] intentionally omitted <==**

Equivalently, we can reformulate the defining condition in terms of _F_ or _f_ : 

**Theorem 4.5.1 (Alternative Conditions for Independence of Two Random Variables).** _Two random variables X and Y are independent of each other if and only if their joint d.f. is the product of their marginal d.f.’s:_ 

**==> picture [248 x 10] intentionally omitted <==**

_Two discrete or absolutely continuous random variables X and Y are independent of each other if and only if their joint p.f. or p.d.f. is the product of their marginal p.f.’s or p.d.f.’s:_ 

**==> picture [246 x 10] intentionally omitted <==**

4.5 Independence of Random Variables 107 

**Table 4.5.** The joint p.f. and marginals of two discrete dependent random variables. 

|_y_\_x_<br>1<br>2<br>Any _y_|3|4|Any_x_|
|---|---|---|---|
||1/4|1/2|3/4|
||0|1/4|1/4|
||1/4|3/4|1|



_Proof._ If in Definition 4.5.1 we choose _A_ = _(_ −∞ _, x_ ] and _B_ = _(_ −∞ _, y_ ], then we get Equation 4.83. Conversely, if Equation 4.83 holds, then Equation 4.82 follows for any intervals from Theorem 4.1.2. 

For discrete variables, Equation 4.84 follows from Definition 4.5.1 by substituting the one point intervals _A_ = [ _x, x_ ] and _B_ = [ _y, y_ ], and for continuous variables by differentiating Equation 4.83. Conversely, we can obtain Equation 4.83 from Equation 4.84 by summation or integration. ■ 

_Example 4.5.1 (Two Discrete Examples)._ In Example 4.4.2 we obtained Table 4.5 for the joint p.f. _f_ and the marginals of two discrete random variables _X_ and _Y_ . 

These variables are _not independent_ , since _f (x, y)_ ̸= _f X (x) fY (y)_ for all _x, y_ . For instance, _f (_ 3 _,_ 1 _)_ = 1 _/_ 4 but _f X (_ 3 _) fY (_ 1 _)_ = _(_ 1 _/_ 4 _)_ · _(_ 3 _/_ 4 _)_ = 3 _/_ 16. (Note that we need to establish only one instance of _f (x, y)_ ̸= _f X (x) fY (y)_ to _disprove_ independence, but to _prove_ independence we need to show _f (x, y)_ = _f X (x) fY (y)_ for all _x, y_ .) 

We can easily construct a table for the _f_ , with the same _x, y_ values and the same marginals, that represents the distribution of _independent X_ and _Y_ . All we have to do is to make each entry _f (x, y)_ equal to the product of the corresponding numbers in the margins. (See Table 4.6.) ♦ 

These examples show that there are usually many possible joint distributions for the given marginals, but only one of those represents independent random variables. 

_Example 4.5.2 (Independent Uniform Random Variables)._ Let the random point _(X, Y )_ be uniformly distributed on the rectangle _D_ = { _(x, y)_ : _a_ ≤ _x_ ≤ _b, c_ ≤ _y_ ≤ _d_ }. Then 

**Table 4.6.** The joint p.f. and marginals of two discrete independent random variables. 

|_y_\_x_|3|4|Any_x_|
|---|---|---|---|
|1|3/16|9/16|3/4|
|2|1/16|3/16|1/4|
|Any _y_|1/4|3/4|1|



108 4 Random Variables 

**==> picture [262 x 31] intentionally omitted <==**

and the marginal densities are obtained by integration as 

**==> picture [321 x 54] intentionally omitted <==**

and 

**==> picture [321 x 54] intentionally omitted <==**

Hence _X_ and _Y_ are uniformly distributed on their respective intervals and are independent, since _f (x, y)_ = _f X (x) fY (y)_ for all _x, y_ , as the preceding formulas show. 

Clearly, the converse of our result is also true: If _X_ and _Y_ are uniformly distributed on their respective intervals and are independent, then _f X (x) fY (y)_ yields the p.d.f. 4.85 of a point _(X, Y )_ uniformly distributed on the corresponding rectangle. 

_Example 4.5.3 (Uniform (X, Y ) on the Unit Disc)._ Let the random point _(X, Y )_ be uniformly distributed on the unit disc _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1}. In Example 4.4.7 we obtained 

and 

**==> picture [256 x 109] intentionally omitted <==**

Now, clearly, _f (x, y)_ = _f X (x) fY (y)_ does not hold for all _x, y_ , and so _X_ and _Y_ are not independent. 

Note that this result is in agreement with the nontechnical meaning of dependence: From the shape of the disc, it follows that some values of _X_ more or less determine the corresponding values of _Y_ (and vice versa). For instance, if _X_ is close to ±1, then _Y_ must be close to 0, and so _X_ and _Y_ are not expected to be independent of each other. 

4.5 Independence of Random Variables 109 

**==> picture [100 x 101] intentionally omitted <==**

**Fig. 4.16.** 

_Example 4.5.4 (Constructing a Triangle)._ Suppose we pick two random points _X_ and _Y_ independently and uniformly on the interval [0 _,_ 1]. What is the probability that we can construct a triangle from the resulting three segments as its sides? 

A triangle can be constructed if and only if the sum of any two sides is longer than the third side. In our case, this condition means that each side must be shorter than 1 _/_ 2. (Prove this!) Thus _X_ and _Y_ must satisfy either 

**==> picture [265 x 22] intentionally omitted <==**

or 

**==> picture [264 x 22] intentionally omitted <==**

By Example 4.5.2 the given selection of the two points _X_ and _Y_ on a line is equivalent to the selection of the single point _(X, Y )_ with a uniform distribution on the unit square of the plane. Now, the two sets of inequalities describe the two triangles at the center, shown in Fig. 4.16, and the required probability is their area: 1 _/_ 4. 

Next, we present some theorems about independence of random variables. 

**Theorem 4.5.2 (A Constant is Independent of Any Random Variable).** _Let X_ = _c, where c is any constant, and let Y be any r.v. Then X and Y are independent._ 

_Proof._ Let _X_ = _c_ , and let _Y_ be any r.v. Then Equation 4.83 becomes 

**==> picture [248 x 9] intentionally omitted <==**

and this equation is true because for _x_ ≥ _c_ and any _y_ it reduces to P _(Y_ ≤ _y)_ = P _(Y_ ≤ _y)_ , and for _x < c_ it reduces to 0 = 0. ■ 

**Theorem 4.5.3 (No Nonconstant Random Variable is Independent of Itself).** _Let X be any nonconstant random variable and let Y_ = _X. Then X and Y are dependent._ 

110 4 Random Variables 

_Proof._ Let _A_ and _B_ be two disjoint intervals for which P _(X_ ∈ _A) >_ 0 and P _(X_ ∈ _B) >_ 0 hold. Since _X_ is not constant, such intervals clearly exist. If _Y_ = _X_ , then P _(X_ ∈ _A, Y_ ∈ _B)_ = 0, but P _(X_ ∈ _A)_ P _(Y_ ∈ _B) >_ 0, and so Equation 4.82 does not hold for all intervals _A_ and _B_ . ■ 

**Theorem 4.5.4 (Independence of Functions of Random Variables).** _Let X and Y be independent random variables, and let g and h be any real-valued measurable functions (see the footnote on page 93) on Range(X ) and Range(Y ), respectively. Then g(X ) and h(Y ) are independent._ 

_Proof._ We give the proof for discrete _X_ and _Y_ only. Let _A_ and _B_ be arbitrary intervals. Then 

**==> picture [302 x 94] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

We can extend the definition of independence to several random variables as well, but we need to distinguish different types of independence, depending on the number of variables involved: 

**Definition 4.5.2 (Independence of Several Random Variables).** Let _X_ 1 _, X_ 2 _, . . . , Xn_ , for _n_ = 2 _,_ 3 _, . . . ,_ be arbitrary random variables. 

They are (totally) independent, if 

**==> picture [330 x 21] intentionally omitted <==**

**==> picture [147 x 22] intentionally omitted <==**

**==> picture [266 x 11] intentionally omitted <==**

for all _i_ ̸= _j_ and all intervals _Ai , A j_ . 

Note that in the case of total independence, it is not necessary to require the product rule for all subsets of the _n_ random variables (as we had to for general events), because the product rule for any number less than _n_ follows from Equation 4.95 by setting _Ai_ = R for all values of _i_ that we want to omit. On the other hand, pairwise independence is a weaker requirement than total independence: Equation 4.96 does not imply Equation 4.95. Also, we could have defined various types of independence between total and pairwise, but such types generally do not occur in practice. 

We have the following theorems for several random variables, analogous to Theorem 4.5.1 and Theorem 4.5.4, which we state without proof. 

4.5 Independence of Random Variables 111 

**Theorem 4.5.5 (Alternative Conditions for Independence of Several Random Variables).** _Any random variables X_ 1 _, X_ 2 _, . . . , Xn, for n_ = 2 _,_ 3 _, . . . are independent of each other if and only if their joint d.f. is the product of their marginal d.f.’s:_ 

**==> picture [325 x 10] intentionally omitted <==**

_Also, any discrete or absolutely continuous random variables X_ 1 _, X_ 2 _, . . . , Xn, for n_ = 2 _,_ 3 _, . . . are independent of each other if and only if their joint p.f. or p.d.f. is the product of their marginal p.f.’s or p.d.f.’s:_ 

**==> picture [322 x 10] intentionally omitted <==**

**Theorem 4.5.6 (Independence of Functions of Random Variables).** _Let X_ 1 _, X_ 2 _, . . . , Xn, for n_ = 2 _,_ 3 _, . . . be independent random variables, and let the gi be real-valued measurable functions on Range(Xi ) for i_ = 1 _,_ 2 _, . . . , n. Then g_ 1 _(X_ 1 _), g_ 2 _(X_ 2 _), . . . , gn(Xn) are independent._ 

Theorem 4.5.6 could be further generalized in an obvious way by taking the _gi_ to be functions of several, nonoverlapping variables. For example, in the case of three random variables, we have the following theorem: 

**Theorem 4.5.7 (Independence of** _**g(X, Y )**_ **and** _**Z**_ **).** _If Z is independent of (X, Y ), then Z is independent of g(X, Y ), too, for any measurable function g._ 

_Proof._ We give the proof for jointly continuous _X, Y_ and _Z_ only. For arbitrary _t_ and _z_ , 

**==> picture [311 x 97] intentionally omitted <==**

By Theorem 4.5.1, Equation 4.99 proves the independence of _g (X, Y )_ and _Z_ . 

**==> picture [9 x 7] intentionally omitted <==**

In some applications, we need to find the distribution of the maximum or the minimum of several independent random variables. This can be done as follows: 

**Theorem 4.5.8 (Distribution of Maximum and Minimum of Several Random Variables).** _Let X_ 1 _, X_ 2 _, . . . , Xn, for n_ = 2 _,_ 3 _, . . . , be independent, identically distributed (abbreviated i.i.d.) random variables with common d.f. FX and let Y_ = max{ _X_ 1 _, X_ 2 _, . . . , Xn_ } _and Z_ = min{ _X_ 1 _, X_ 2 _, . . . , Xn_ } _._[15] _Then the distribution functions of Y and Z are given by_ 

> 15 Note that the max and the min must be taken pointwise, that is, for each sample point _s_ we must consider the max and the min of { _X_ 1 _(s), X_ 2 _(s), . . . , Xn(s)_ }, and so _Y_ and _Z_ will in general be different from each of the _Xi_ . 

112 4 Random Variables 

**==> picture [241 x 10] intentionally omitted <==**

_and_ 

**==> picture [258 x 11] intentionally omitted <==**

_Proof._ For any _y_ ∈ R, _Y_ = max{ _X_ 1 _, X_ 2 _, . . . , Xn_ } ≤ _y_ holds if and only if, for every _i_ , _Xi_ ≤ _y_ . Thus, we have 

**==> picture [301 x 25] intentionally omitted <==**

Similarly, 

**==> picture [267 x 73] intentionally omitted <==**

_Example 4.5.5 (Maximum of Two Independent Uniformly Distributed Points)._ Let _X_ 1 and _X_ 2 be independent, uniform random variables on the interval [0 _,_ 1]. Find the d.f. and the p.d.f. of _Y_ = max{ _X_ 1 _, X_ 2}. 

By Equation 4.16, 

**==> picture [226 x 43] intentionally omitted <==**

and so, by Theorem 4.5.8 

**==> picture [227 x 43] intentionally omitted <==**

Hence the p.d.f. of _Y_ is given by 

**==> picture [236 x 31] intentionally omitted <==**

which shows that the probability of _Y_ = max{ _X_ 1 _, X_ 2} falling in a subinterval of length _dy_ is no longer constant over [0 _,_ 1], as for _X_ 1 or _X_ 2, but increases linearly. 

The two functions above can also be seen in Figure 4.17 below. The sample space is the set of points _s_ = _(x_ 1 _, x_ 2 _)_ of the unit square and, for any sample point _s_ , _X_ 1 _(s)_ = _x_ 1 and _X_ 2 _(s)_ = _x_ 2. The sample points are uniformly distributed on the unit 

4.5 Independence of Random Variables 113 

**==> picture [104 x 105] intentionally omitted <==**

**Fig. 4.17.** The d.f and the p.d.f. of _Y_ = max{ _X_ 1 _, X_ 2} for two i.i.d. uniform r.v.’s on [0 _,_ 1]. 

square, and so the areas of subsets give the corresponding probabilities. Since for any sample point _s_ above the diagonal _x_ 1 _< x_ 2 holds, _Y (s)_ = _x_ 2 there and, similarly, below the diagonal _Y (s)_ = _x_ 1. Thus, the set { _s_ : _Y (s)_ ≤ _y_ } is the shaded square of area _y_[2] , and the thin strip of width _dy_ , to the right and above the square, has area ≈ 2 _ydy_ . ♦ 

Another, very important function of two independent random variables is their sum. We have the following theorem for its distribution: 

**Theorem 4.5.9 (Sum of Two Independent Random Variables).** _Let X and Y be independent random variables and Z_ = _X_ + _Y. If X and Y are discrete, then the p.f. of Z is given by_ 

**==> picture [272 x 23] intentionally omitted <==**

_where, for a given z, the summation is extended over all possible values of X and Y for which x_ + _y_ = _z, if such values exist. Otherwise f Z (z) is taken to be_ 0 _. The expression on the right-hand side is called the convolution of f X and fY ._ 

_If X and Y are continuous with densities f X and fY , then the density of Z_ = _X_ + _Y is given by_ 

**==> picture [236 x 24] intentionally omitted <==**

_where the integral is again called the convolution of f X and fY ._ 

_Proof._ In the discrete case, Equation 4.107 is obvious. 

In the continuous case, _Z_ falls between _z_ and _z_ + _dz_ if and only if the point _(X, Y )_ falls in the oblique strip between the lines _x_ + _y_ = _z_ and _x_ + _y_ = _z_ + _dz_ , shown in Figure 4.18. The area of the shaded parallelogram is _dxdz_ and the probability of 

114 4 Random Variables 

**==> picture [163 x 153] intentionally omitted <==**

**Fig. 4.18.** The probability of _(X, Y )_ falling in the oblique strip is _dz_ times the convolution. 

_(X, Y )_ falling into it is[16] 

**==> picture [329 x 21] intentionally omitted <==**

Hence the probability of the strip is obtained by integrating over all _x_ as 

**==> picture [277 x 25] intentionally omitted <==**

and, since P _(z_ ≤ _Z < z_ + _dz)_ ∼ _f Z (z)dz_ , Equation 4.110 implies Equation 4.108. ■ 

The convolution formulas for two special classes of random variables are worth mentioning separately: 

**Corollary 4.5.1.** _If the possible values of X and Y are the natural numbers i, j_ = 0 _,_ 1 _,_ 2 _, . . . , then the p.f. of Z_ = _X_ + _Y is given by_ 

**==> picture [275 x 29] intentionally omitted <==**

_and if X and Y are continuous nonnegative random variables, then the p.d.f. of Z_ = _X_ + _Y is given by_ 

**==> picture [232 x 24] intentionally omitted <==**

> 16 Recall that the symbol ∼ means that the ratio of the expressions on either side of it tends to 1 as _dx_ and _dz_ tend to 0. 

4.5 Independence of Random Variables 115 

_Example 4.5.6 (Sum of Two Binomial Random Variables)._ Let _X_ and _Y_ be independent, binomial r.v.’s with parameters _n_ 1 _, p_ and _n_ 2 _, p_ , respectively. Then _Z_ = _X_ + _Y_ is binomial with parameters _n_ 1 + _n_ 2 _, p_ since, by Equation 4.111 and Equation 2.33, 

**==> picture [314 x 93] intentionally omitted <==**

This result should be obvious even without any computation, since _X_ counts the number of successes in _n_ 1 independent trials and _Y_ the number of successes in _n_ 2 trials, independent of each other and of the first _n_ 1 trials, and so _Z_ = _X_ + _Y_ counts the number of successes in _n_ 1 + _n_ 2 independent trials, all with the same probability _p_ . 

On the other hand, for sampling without replacement, the trials are not independent, and the analogous sum of two independent hypergeometric random variables does not turn out to be hypergeometric. 

## **Exercises** 

**Exercise 4.5.1.** Two cards are dealt from a regular deck of 52 cards without replacement. Let _X_ denote the number of spades and _Y_ the number of hearts obtained. Are _X_ and _Y_ independent? 

**Exercise 4.5.2.** We roll two dice once. Let _X_ denote the number of 1’s and _Y_ the number of 6’s obtained. Are _X_ and _Y_ independent? 

**Exercise 4.5.3.** Let the random point _(X, Y )_ be uniformly distributed on _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ 1 _/_ 2 _,_ 0 ≤ _y_ ≤ 1 _/_ 2} ∪{ _(x, y)_ : 1 _/_ 2 ≤ _x_ ≤ 1 _,_ 1 _/_ 2 ≤ _y_ ≤ 1} as in Example 4.4.5. Are _X_ and _Y_ independent? 

**Exercise 4.5.4.** Let _X_ and _Y_ be continuous random variables with density 

**==> picture [249 x 31] intentionally omitted <==**

Are _X_ and _Y_ independent? 

**Exercise 4.5.5.** The _indicator random variable_[17] _I A_ of an event _A_ in any sample space _S_ is defined by 

> 17 In other branches of mathematics, _I A_ is called the characteristic function of _A_ , but in probability theory, that name is reserved for a different function. 

116 4 Random Variables 

**==> picture [215 x 31] intentionally omitted <==**

1. Prove that _I AB_ = _I A IB_ . 

2. Prove that _I A_ ∪ _B_ = _I A_ + _IB_ − _I AB_ . 

3. Prove that _A_ and _B_ are independent events if and only if _I A_ and _IB_ are independent random variables. 

**Exercise 4.5.6.** Let the random point _(X, Y )_ be uniformly distributed on the unit disc as in Example 4.4.7. Show that the polar coordinates _R_ ∈ [0 _,_ 1] and _�_ ∈ [0 _,_ 2 _π_ ] of the point are independent. 

**Exercise 4.5.7.** Alice and Bob visit the school library, each at a random time uniformly distributed between 2PM and 6PM independently of each other, and stay there for an hour. What is the probability that they meet? 

**Exercise 4.5.8.** A point _X_ is chosen at random on the interval [0 _,_ 1] and independently another point _Y_ is chosen on the [1 _,_ 2] interval. What is the probability that we can construct a triangle from the resulting three segments [0 _, X_ ] _,_ [ _X, Y_ ] _,_ [ _Y,_ 2] as sides? 

**Exercise 4.5.9.** We choose a point at random on the perimeter of a circle and then, independently another point at random in the interior of the circle. What is the probability that the two points will be nearer to each other than the radius of the circle? 

**Exercise 4.5.10.** Let _X_ be a discrete uniform r.v. on the set {000 _,_ 011 _,_ 101 _,_ 110} of four binary integers, and let _Xi_ denote the _i_ th digit of _X_ , for _i_ = 1 _,_ 2 _,_ 3. Show that _X_ 1 _, X_ 2 _, X_ 3 are independent pairwise, but not totally independent. 

- Can you generalize this example to more than three random variables? 

**Exercise 4.5.11.** Let _X_ and _Y_ be independent continuous, positive random variables with given densities _f X_ and _fY_ , with _f X (x)_ = 0 for _x <_ 0 and _fY (y)_ = 0 for _y <_ 0. 

1. Find formulas for the joint distribution function and density function of _Z_ = _XY_ . 

2. Find formulas for the joint distribution function and density function of _Z_ = _X/Y_ . 

3. Find the joint density of _Z_ = _XY_ if _X_ and _Y_ are both uniform on [0 _,_ 1]. 

**Exercise 4.5.12.** What is the probability that in ten independent tosses of a fair coin we get two heads in the first four tosses and five heads altogether? 

**Exercise 4.5.13.** Consider lightbulbs with independent, exponentially distributed lifetimes with parameter _λ_ = 1 _/(_ 100 days _)_ . 

1. Find the probability that such a bulb survives up to 200 days. 

2. Find the probability that such a bulb dies before 40 days. 

4.6 Conditional Distributions 117 

3. Find the probability that the bulb with the longest lifetime in a batch of 10 survives to 200 days. 

4. Find the probability that the bulb with the shortest lifetime in a batch of 10 dies before 40 days. 

**Exercise 4.5.14.** Let _X_ 1 _, X_ 2 _, . . . , Xn_ , for _n_ = 2 _,_ 3 _, . . ._ , be i.i.d. random variables with common d.f. _FX_ . Find a formula for the joint d.f. _FY,Z_ of _Y_ = max{ _X_ 1 _, X_ 2 _, . . . , Xn_ } and _Z_ = min{ _X_ 1 _, X_ 2 _, . . . , Xn_ } in terms of _FX_ . 

**Exercise 4.5.15.** Show that the p.d.f. of the sum _S_ = _T_ 1 + _T_ 2 of two i.i.d. exponential r.v.’s with parameter _λ_ is given by 

**==> picture [227 x 31] intentionally omitted <==**

## **4.6 Conditional Distributions** 

In many applications, we need to consider the distribution of a random variable under certain conditions. For conditions with nonzero probabilities, we can simply apply the definition of conditional probabilities to events associated with random variables. Thus, we make the following definition: 

**Definition 4.6.1 (Conditional Distributions for Conditions with Nonzero Probabilities).** Let _A_ be any event with P _(A)_ ̸= 0 and _X_ any random variable. Then we define the conditional distribution function of _X_ under the condition _A_ by 

**==> picture [253 x 10] intentionally omitted <==**

If _X_ is a discrete random variable, then we define the conditional probability function of _X_ under the condition _A_ by 

**==> picture [251 x 10] intentionally omitted <==**

If _X_ is a continuous random variable and there exists a nonnegative function _f X_ | _A_ that is integrable over R and for which 

**==> picture [253 x 24] intentionally omitted <==**

then _f X_ | _A_ is called the conditional density function of _X_ under the condition _A_ . If _Y_ is a discrete random variable and _A_ = { _Y_ = _y_ }, then we write 

**==> picture [328 x 21] intentionally omitted <==**

and call _FX_ | _Y_ the conditional distribution function of _X_ given _Y_ . 

118 4 Random Variables 

If both _X_ and _Y_ are discrete, then the conditional probability function of _X_ given _Y_ is defined by 

_f X_ | _Y (x, y)_ = P _(X_ = _x_ | _Y_ = _y)_ for all possible values _x_ and _y_ of _X_ and _Y._ (4.121) 

If _X_ is continuous, _Y_ is discrete, _A_ = { _Y_ = _y_ }, and _f X_ | _A_ in Equation 4.119 exists, then _f X_ | _A_ is called the conditional density function of _X_ given _Y_ = _y_ and is denoted by _f X_ | _Y (x, y)_ for all _x_ ∈ R and all possible values _y_ of _Y_ . 

If _X_ is a continuous random variable with density function _f X_ | _A_ , then, by the fundamental theorem of calculus, Equation 4.119 gives that 

**==> picture [208 x 14] intentionally omitted <==**

wherever _f X_ | _A_ is continuous. At such points, we also have 

**==> picture [318 x 23] intentionally omitted <==**

By the definitions of conditional probabilities and joint distributions, Equation 4.121, for discrete _X_ and _Y_ , can also be written as 

**==> picture [321 x 24] intentionally omitted <==**

where _f (x, y)_ is the joint p.f. of _X_ and _Y_ and _fY (y)_ the marginal p.f. of _Y_ . 

_Example 4.6.1 (Sum and Absolute Difference of Two Dice)._ In Example 4.4.1 we considered the random variables _U_ = _X_ + _Y_ and _V_ = | _X_ − _Y_ |, where _X_ and _Y_ were the numbers obtained by rolling two dice. Now, we want to find the values of the conditional probability functions _fU_ | _V_ and _fV_ | _U_ . For easier reference, we first reproduce the table of the joint probability function _f (u, v)_ and the marginals (see Table 4.7). 

According to Equation 4.124, Table 4.8 of the conditional probability function _fU_ | _V (u, v)_ was obtained from Table 4.7 by dividing each _f (u, v)_ value by the marginal probability below it and, similarly, the table of the conditional probability function _fV_ | _U (u, v)_ was obtained by dividing each _f (u, v)_ value by the marginal probability to the right of it (see Table 4.9). 

The conditional probabilities in these tables make good sense. For instance, if _V_ = | _X_ − _Y_ | = 1, then _U_ = _X_ + _Y_ can be only 3 = 1 + 2 = 2 + 1 _,_ 5 = 2 + 3 = 3 + 2 _,_ 7 = 3 + 4 = 4 + 3 _,_ 9 = 4 + 5 = 5 + 4, or 11 = 5 + 6 = 6 + 5. Since each of these five possible _U_ values can occur under the condition _V_ = 1 in exactly two ways, their conditional probabilities must be 1/5 each, as shown in the second column of Table 4.8. 

Similarly, if _U_ = _X_ + _Y_ = 3, then we must have _(X, Y )_ = _(_ 1 _,_ 2 _)_ or _(X, Y )_ = _(_ 2 _,_ 1 _)_ and, in either case _V_ = | _X_ − _Y_ | = 1. Thus, _fV_ | _U (_ 3 _,_ 1 _)_ = 1 as shown for _(u, v)_ = _(_ 3 _,_ 1 _)_ in Table 4.9. ♦ 

4.6 Conditional Distributions 

119 

For a continuous random variable _Y_ , P _(A_ | _Y_ = _y)_ and the conditional density _f X_ | _Y (x,y)_ are undefined since P _(Y_ = _y)_ = 0. Nevertheless we can define P _(A_ | _Y_ = _y)_ as a limit with _Y_ falling in an infinitesimal interval at _y_ , rather than being equal to _y_ . For _f X_ | _Y (x, y)_ we can use Equation 4.124 as a model, with _f_ and _fY_ reinterpreted as densities. 

**Definition 4.6.2 (Conditional Probabilities and Densities for Given Values of a Continuous Random Variable).** For a continuous random variable _Y_ and any event _A_ , we define 

**==> picture [256 x 15] intentionally omitted <==**

if the limit exists. In particular, if _A_ = { _X_ ≤ _x_ }, for any random variable _X_ and any real _x_ , then the conditional d.f. of _X_ , given _Y_ = _y_ is defined as 

**==> picture [262 x 15] intentionally omitted <==**

if the limit exists, and, if _X_ is discrete, then the conditional p.f. of _X_ , given _Y_ = _y_ is 

**==> picture [261 x 16] intentionally omitted <==**

if the limit exists. 

**Table 4.7.** The joint and marginal probability functions of _U_ = _X_ + _Y_ and _V_ = | _X_ − _Y_ |, for the numbers _X_ and _Y_ showing on two dice. 

|_u_\_v_|0|1|2|3|4|5|_fU (u)_|
|---|---|---|---|---|---|---|---|
|2|1_/_36|0|0|0|0|0|1_/_36|
|3|0|2_/_36|0|0|0|0|2_/_36|
|4|1_/_36|0|2_/_36|0|0|0|3_/_36|
|5|0|2_/_36|0|2_/_36|0|0|4_/_36|
|6|1_/_36|0|2_/_36|0|2_/_36|0|5_/_36|
|7|0|2_/_36|0|2_/_36|0|2_/_36|6_/_36|
|8|1_/_36|0|2_/_36|0|2_/_36|0|5_/_36|
|9|0|2_/_36|0|2_/_36|0|0|4_/_36|
|10|1_/_36|0|2_/_36|0|0|0|3_/_36|
|11|0|2_/_36|0|0|0|0|2_/_36|
|12|1_/_36|0|0|0|0|0|1_/_36|
|_fV (v)_|6_/_36|10_/_36|8_/_36|6_/_36|4_/_36|2_/_36|1|



120 4 Random Variables 

**Table 4.8.** The conditional probability function _fU_ | _V (u, v)_ of _U_ = _X_ + _Y_ given _V_ = | _X_ − _Y_ |, for the numbers _X_ and _Y_ showing on two dice. 

|_u_\_v_|0|1|2|3|4|5|
|---|---|---|---|---|---|---|
|2|1_/_6|0|0|0|0|0|
|3|0|1_/_5|0|0|0|0|
|4|1_/_6|0|1_/_4|0|0|0|
|5|0|1_/_5|0|1_/_3|0|0|
|6|1_/_6|0|1_/_4|0|1_/_2|0|
|7|0|1_/_5|0|1_/_3|0|1|
|8|1_/_6|0|1_/_4|0|1_/_2|0|
|9|0|1_/_5|0|1_/_3|0|0|
|10|1_/_6|0|1_/_4|0|0|0|
|11|0|1_/_5|0|0|0|0|
|12|1_/_6|0|0|0|0|0|



Furthermore, for continuous random variables _X_ and _Y_ with joint density _f (x, y)_ , and _Y_ having marginal density _fY (y)_ , we define the conditional density _f X_ | _Y_ by 

**Table 4.9.** The conditional probability function _fV_ | _U (u, v)_ of _V_ = | _X_ − _Y_ | given _U_ = _X_ + _Y_ , for the numbers _X_ and _Y_ showing on two dice. 

|_u_\_v_|0|1|2|3|4|5|
|---|---|---|---|---|---|---|
|2|1|0|0|0|0|0|
|3|0|1|0|0|0|0|
|4|1_/_3|0|2_/_3|0|0|0|
|5|0|1_/_2|0|1_/_2|0|0|
|6|1_/_5|0|2_/_5|0|2_/_5|0|
|7|0|1_/_3|0|1_/_3|0|1_/_3|
|8|1_/_5|0|2_/_5|0|2_/_5|0|
|9|0|1_/_2|0|1_/_2|0|0|
|10|1_/_3|0|2_/_3|0|0|0|
|11|0|1|0|0|0|0|
|12|1|0|0|0|0|0|



4.6 Conditional Distributions 121 

**==> picture [247 x 39] intentionally omitted <==**

for all real _x_ and _y_ . 

_Example 4.6.2 (Conditional Density for (X, Y ) Uniform on Unit Disc)._ Let _(X, Y )_ be uniform on the unit disc _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1} as in 4.4.7. Hence 

**==> picture [275 x 38] intentionally omitted <==**

For a fixed _y_ ∈ _(_ −1 _,_ 1 _)_ this expression is constant over the _x_ -interval _(_ − ~~�~~ 1 − _y_[2] , �1 − _y_[2] _)_ , and therefore, not unexpectedly, it is the density of the uniform distribution over that interval. ♦ 

Note that _f X_ | _Y_ can also be interpreted as a limit. Indeed, 

**==> picture [300 x 71] intentionally omitted <==**

wherever _f (x, y)_ and _fY (y)_ exist and are continuous and _fY (y)_ ̸= 0. Conversely, P _(A_ | _Y_ = _y)_ can also be interpreted _without_ a limit as 

**==> picture [229 x 24] intentionally omitted <==**

wherever _fY_ | _A(y)_ and _fY (y)_ exist and are continuous and _fY (y)_ ̸= 0, because then 

**==> picture [321 x 78] intentionally omitted <==**

Equation 4.131 is valid also when _fY_ | _A(y)_ and _fY (y)_ exist and are continuous and _fY (y)_ ̸= 0, but P _(A)_ = 0, since in this case, _A_ ∩{ _y_ ≤ _Y < y_ + _h_ } ⊂ _A_ , and so P _(A_ ∩{ _y_ ≤ _Y < y_ + _h_ } _)_ = 0, which implies P _(A_ | _y_ ≤ _Y < y_ + _h)_ = 0 and P _(A_ | _Y_ = _y)_ = 0 as well. Thus, Equation 4.131 reduces to 0 = 0. 

Equation 4.131 can be written in multiplicative form as 

122 4 Random Variables 

**==> picture [239 x 10] intentionally omitted <==**

This equation is valid also when _fY (y)_ = 0, because in that case _fY_ | _A(y)_ = 0 as well. This fact follows from Equation 4.123 with _Y_ in place of _X_ : 

**==> picture [271 x 50] intentionally omitted <==**

Similarly, Equation 6.143 too can be written in multiplicative form as 

**==> picture [223 x 10] intentionally omitted <==**

This equation is valid when _fY (y)_ = 0, as well, since _fY (y)_ = 0 implies _f (x, y)_ = 0. Interchanging _x_ and _y_ , we also have 

**==> picture [223 x 11] intentionally omitted <==**

Returning to _f X_ | _Y_ , we can see that, for any fixed _y_ such that _fY (y)_ ̸= 0, it is a density as a function of _x_ . Consequently, it can be used to define conditional probabilities for _X_ , given _Y_ = _y_ , as 

**==> picture [318 x 26] intentionally omitted <==**

and, in particular, the _conditional distribution function of X, given Y_ = _y_ , as 

**==> picture [298 x 24] intentionally omitted <==**

Using Definition 4.6.2, we can generalize the theorem of total probability (Theorem 3.5.2) as follows: 

**Theorem 4.6.1 (Theorem of Total Probability, Continuous Versions).** _For a continuous random variable Y and any event A, if fY_ | _A and fY exist for all y, then_ 

**==> picture [238 x 24] intentionally omitted <==**

_and, if X and Y are jointly continuous and f X_ | _Y and fY exist for all x, y, then_ 

**==> picture [236 x 24] intentionally omitted <==**

_Proof._ Integrating both sides of Equation 4.133 from −∞ to ∞, we obtain Equation ∞ 4.139, since �−∞ _[f][Y]_[|] _[A][(][y][)][dy]_[=][ 1 from Equation 4.119.] Similarly, integrating both sides of Equation 4.135 with respect to _y_ from −∞ to ∞, we obtain Equation 4.140. ■ 

4.6 Conditional Distributions 

123 

We have new versions of Bayes’ theorem as well: 

**Theorem 4.6.2 (Bayes’ Theorem, Continuous Versions).** _For a continuous random variable Y and any event A with nonzero probability, if P(A_ | _Y_ = _y) and fY exist for all y, then_ 

**==> picture [243 x 26] intentionally omitted <==**

_Here fY is called the prior density of Y, and fY_ | _A its posterior density, referring to the fact that these are the densities of Y before and after the observation of A._ 

_Furthermore, if X and Y are both continuous, f X_ | _Y and fY exist for all x, y, and f X (x)_ ̸= 0 _, then_ 

**==> picture [246 x 26] intentionally omitted <==**

_Again, fY is called the prior density of Y, and fY_ | _X its posterior density._ 

_Proof._ From Equation 4.133 we get, when P _(A)_ ̸= 0, 

**==> picture [228 x 24] intentionally omitted <==**

Substituting the expression for P _(A)_ here from Equation 4.139, we obtain Equation 4.141. 

Similarly, from Equations 4.135 and 4.136 we obtain, when _f X (x)_ ̸= 0, 

**==> picture [231 x 24] intentionally omitted <==**

and substituting the expression for _f X (x)_ here from Equation 4.140, we obtain Equation 4.142. ■ 

_Example 4.6.3 (Bayes Estimate of a Bernoulli Parameter)._ Suppose that _X_ is a Bernoulli random variable with an unknown parameter _P_ that is uniformly distributed on the interval [0 _,_ 1]. In other words, let[18] 

**==> picture [257 x 13] intentionally omitted <==**

and 

**==> picture [225 x 31] intentionally omitted <==**

We make an observation of _X_ and want to find the posterior density _f P_ | _X ( p, x)_ of _P_ . (This problem is a very simple example of the so-called Bayesian method of 

> 18 We assume 00 = 1 where necessary. 

124 4 Random Variables 

statistical estimation. It will be generalized to several observations instead of just one in Example 6.4.4.) 

By Equation 4.142, 

**==> picture [315 x 44] intentionally omitted <==**

1 1 For _x_ = 1 we have �0 _[p][x][(]_[1][ −] _[p][)]_[1][−] _[x][dp]_[=] �0 _[pdp]_[=][1] _[/]_[2, and for] _[ x]_[=][0, similarly,] 1 1 �0 _[p][x][(]_[1][ −] _[p][)]_[1][−] _[x][dp]_[=] �0 _[(]_[1][ −] _[p][)][dp]_[=][ 1] _[/]_[2. Hence,] 

**==> picture [272 x 43] intentionally omitted <==**

Thus, the observation changes the uniform prior density into a triangular posterior density that gives more weight to _p_ -values near the observed value of _X_ . 

Before closing this section, we want to present one more theorem, which follows 

**Theorem 4.6.3 (Conditions for Independence of Random Variables).** _If A is any event with P(A)_ ̸= 0 _and X any random variable, then A and X are independent of each other if and only if_ 

**==> picture [241 x 11] intentionally omitted <==**

_If X and Y are any random variables, then they are independent of each other if and only if_ 

**==> picture [209 x 11] intentionally omitted <==**

_for all x_ ∈ R _and, for discrete Y, at all possible values y of Y and, for continuous Y, at all y values where f X_ | _Y (x, y) exists._ 

_If A is any event with P(A)_ ̸= 0 _and X any discrete random variable, then A and X are independent of each other if and only if_ 

**==> picture [239 x 10] intentionally omitted <==**

_If X and Y are any random variables, both discrete or both absolutely continuous, then they are independent of each other if and only if_ 

**==> picture [207 x 11] intentionally omitted <==**

_for all x_ ∈ R _and all y values where fY (y)_ ̸= 0 _._ 

In closing this section, let us mention that all the conditional functions considered above can easily be generalized to more than two random variables, as will be seen in some exercises and later chapters. 

125 

4.6 Conditional Distributions 

## **Exercises** 

**Exercise 4.6.1.** Roll four dice. Let _X_ denote the number of 1’s and _Y_ the number of 6’s obtained. Find the values of the p.f. _f X_ | _Y (x, y)_ and display them in a 5 × 5 table. 

**Exercise 4.6.2.** Roll two dice. Let _X_ and _Y_ denote the numbers obtained and let _Z_ = _X_ + _Y_ . 

1. Find the values of the p.f. _f X_ | _Z (x, z)_ and display them in a 6 × 11 table. 

2. Find the values of the conditional joint p.f. _f(X,Y )_ | _Z (x, y, z)_ for _z_ = 2 and show that _X_ and _Y_ are independent under this condition. 

3. Find the values of the conditional joint p.f. _f(X,Y )_ | _Z (x, y, z)_ for _z_ = 3 and show that _X_ and _Y_ are not independent under this condition. 

**Exercise 4.6.3.** As in Example 4.5.4, pick two random points _X_ and _Y_ independently and uniformly on the interval [0 _,_ 1] and let _A_ denote the event that we can construct a triangle from the resulting three segments as its sides. Find the probability P _(A_ | _X_ = _x)_ as a function of _x_ and the conditional density function _f X_ | _A(x)_ . 

**Exercise 4.6.4.** As in Example 4.6.3 let _X_ be a Bernoulli random variable with an unknown parameter _P_ , which is uniformly distributed on the interval _(_ 0 _,_ 1 _)_ . Suppose we make two independent observations _X_ 1 and _X_ 2 of _X_ , so that 

**==> picture [318 x 13] intentionally omitted <==**

Find and graph _f P_ | _(X_ 1 _,X_ 2 _)( p, x_ 1 _, x_ 2 _)_ for all four possible values of _(x_ 1 _, x_ 2 _)_ . 

**Exercise 4.6.5.** Let _(X, Y )_ be uniform on the triangle _D_ = { _(x, y)_ : 0 _< x,_ 0 _< y, x_ + _y <_ 1}. Find the conditional densities _f X_ | _Y (x, y)_ and _fY_ | _X (x, y)_ . 

**Exercise 4.6.6.** Let _D_ = { _(x, y)_ : 0 _< x,_ 0 _< y, x_ + _y <_ 1} and _(X, Y )_ have density 

**==> picture [237 x 31] intentionally omitted <==**

(See Example 4.4.8.) Find the conditional densities _f X_ | _Y (x, y)_ and _fY_ | _X (x, y)_ . 

**Exercise 4.6.7.** Let _(X, Y )_ be uniform on the open unit square _D_ = { _(x, y)_ : 0 _< x <_ 1 _,_ 0 _< y <_ 1} and _Z_ = _X_ + _Y_ . (See Example 4.4.9.) 

1. Find the conditional distribution functions _FX_ | _Z (x, z)_ and _FY_ | _Z (y, z)_ and the conditional densities _f X_ | _Z (x, z)_ and _fY_ | _Z (y, z)_ . 

2. Let _A_ be the event { _Z <_ 1}. Find _FX_ | _A(x)_ and _f X_ | _A(x)_ . 

**5** 

## **Expectation, Variance, Moments** 

## **5.1 Expected Value** 

Just as probabilities are idealized relative frequencies, so are expected values analogous idealizations of averages of random variables. Before presenting the formal definition, let us consider an example. 

_Example 5.1.1 (Average of Dice Rolls)._ Suppose that we roll a die _n_ = 18 times, and observe the following outcomes: 2, 4, 2, 1, 5, 5, 4, 3, 4, 2, 6, 6, 3, 4, 1, 2, 5, 6. The average of these numbers can be computed as 

**==> picture [295 x 80] intentionally omitted <==**

where _fi_ stands for the relative frequency of the outcome _i_ . 

Now ideally, since for a fair die the six outcomes are equally likely, we should have obtained each number 3 times, but that is not what usually happens. For large _n_ , however, the relative frequencies are approximately equal to the corresponding probabilities _pi_ = 1 _/_ 6 and the average becomes close to 

**==> picture [258 x 29] intentionally omitted <==**

We use the first sum in Equation 5.2 as the paradigm for our general idealized average: 

**Definition 5.1.1 (Expected Value).** For any discrete random variable _X_ , writing _pi_ = P _(X_ = _xi )_ , we define the expected value, mean or expectation of _X_ as 

128 5 Expectation, Variance, Moments 

**==> picture [205 x 15] intentionally omitted <==**

provided, in case of an infinite sum, that the sum is absolutely convergent.[1] The summation runs over all _i_ for which _xi_ is a possible value of _X_ . 

For any continuous random variable _X_ with density _f (x)_ we define the expected value or expectation of _X_ as 

**==> picture [217 x 24] intentionally omitted <==**

provided that the improper integral is absolutely convergent. 

## **Remarks.** 

1. We did not give the definition for general random variables; that is a topic taken up in graduate courses. We shall assume, without further mention, that the random variables we discuss are either discrete or absolutely continuous. 

2. Because of the occurrence of infinite sums and integrals, _E(X )_ does not exist for some random variables, as will be illustrated shortly. These cases are rare, however, in real-life applications. 

3. The expected value of a random variable _X_ , is not necessarily a possible value of _X_ , despite its name; see, for instance, Example 5.1.1, but in many cases it can be used to predict, before the experiment is performed, that a value of _X_ close to _E(X )_ can be expected. 

4. The expected value of a random variable _X_ depends only on the distribution of _X_ and not on any other properties of _X_ . Thus, if two different random variables have the same distribution, then they have the same expectation as well. For instance, if _X_ is the number of _H_ ’s in _n_ tosses of a fair coin and _Y_ is the number of _T_ ’s, then _E(X )_ = _E(Y )_ . 

5. In the discrete case _E(X )_ can also be written as 

**==> picture [208 x 23] intentionally omitted <==**

where _f_ is the p.f. of _X_ . 

6. _E(X )_ is often abbreviated as _µ_ or _µX_ . 

_Example 5.1.2 (Bernoulli Random Variable)._ Recall that _X_ is a Bernoulli random variable with parameter _p_ (see Definition 4.1.4), if it has two possible values: 1 and 0, and P _(X_ = 1 _)_ = _p_ and P _(X_ = 0 _)_ = _q_ = 1 − _p_ . 

Hence, _E(X )_ = 1 _p_ + 0 _q_ = _p_ . 

> 1 Requiring absolute convergence is necessary, because if the sum were merely conditionally convergent, then the value of _E(X )_ would depend on the order of the terms. Similarly, in the continuous case, if the integral were merely conditionally convergent, then _E(X )_ would depend on the manner in which the limits of the integral tend to ±∞. 

5.1 Expected Value 129 

_Example 5.1.3 (Expected Value of Uniform Random Variables)._ Let _X_ be uniform over an interval [ _a, b_ ], that is, let it have p.d.f. 

**==> picture [242 x 37] intentionally omitted <==**

Then its expected value is given by 

**==> picture [307 x 34] intentionally omitted <==**

_Example 5.1.4 (Expected Value of Exponential Random Variables)._ Let _T_ be an exponential r.v. with parameter _λ_ . (See Definition 4.2.3.) Then its p.d.f. is _f (t)_ = _λe_[−] _[λ][t]_ for _t_ ≥ 0, and so 

**==> picture [248 x 24] intentionally omitted <==**

Integrating by parts with _u_ = _t_ and _dv_ = _λe_[−] _[λ][t] dt_ , we get 

**==> picture [278 x 27] intentionally omitted <==**

♦ 

In Examples 5.1.3 and 5.1.1, _E(X )_ was at the center of the distribution. This property of _E(X )_ is true in general, as explained in the following observation and subsequent theorem. 

_The expected value is a measure of the center of a probability distribution_ , because the defining formulas are exactly the same as the corresponding ones for the center of mass in mechanics for masses on the _x_ -axis (or, more generally, for the _x_ -coordinates of masses in space), with _pi_ as the mass of a point at _xi_ and _f (x)_ as the mass density for a smeared out mass distribution. Thus, if we were to cut out the graph of the p.f. or p.d.f. of a r.v. _X_ from cardboard, then it would be balanced if supported under the point _x_ = _E(X )_ . In a similar vein, the following theorem confirms that _E(X )_ yields the obvious center for a symmetric distribution. 

**Theorem 5.1.1 (The Center of Symmetry Equals** _**E(X )**_ **).** _If the distribution of a random variable is symmetric about a point α, that is, the p.f. or the p.d.f. satisfies f (α_ − _x)_ = _f (α_ + _x) for all x, and E(X ) exists, then E(X )_ = _α._ 

_Proof._ We give the proof for continuous _X_ only; for discrete _X_ the proof is similar and is left as an exercise. 

We can write 

130 5 Expectation, Variance, Moments 

**==> picture [271 x 52] intentionally omitted <==**

where the first integral on the right-hand side will be shown to be 0, and so 

**==> picture [262 x 25] intentionally omitted <==**

The integral of _(x_ − _α) f (x)_ may be evaluated as follows: 

**==> picture [318 x 24] intentionally omitted <==**

where in the first integral on the right-hand side we substitute _u_ = _α_ − _x_ and in the second integral _u_ = _x_ − _α_ . Hence 

**==> picture [305 x 53] intentionally omitted <==**

where the last step follows from the symmetry assumption. ■ 

If a random variable is bounded from below, say by 0, and we know its expected value, then only a small fraction of its values can fall far out on the right, that is, the expected value yields a bound for the right tail of the distribution: 

**Theorem 5.1.2 (Markov’s Inequality).** _If X is a nonnegative random variable with expected value µ and a is any positive number, then_ 

**==> picture [201 x 20] intentionally omitted <==**

_Proof._ We prove the statement only for continuous _X_ with density _f_ . Then 

**==> picture [274 x 66] intentionally omitted <==**

from which Equation 5.14 follows at once. 

The main use of Theorem 5.1.2 is in proving another inequality, for not necessarily positive random variables, in the next section, which, in turn, will be used for a proof of the so-called law of large numbers. 

In addition to providing a measure of the center of a probability distribution, the expected value has many other uses, as will be discussed later. For now, we just describe its occurrence in gambling games. 

5.1 Expected Value 131 

_Example 5.1.5 (Total Gain in Dice Rolls)._ Consider the same game as in Example 5.1.1 with the same outcomes and assume that whenever the die shows the number _i_ , we win _i_ dollars. In that case our total gain will be $65, which can be written as 18× _average_ . Similarly, in the ideal situation the total gain would be 18×3 _._ 5 = $63. 

♦ 

Thus, in general games, our ideal gain is _nE(X )_ , where _n_ is the number of times we play. (Mathematically, this result follows from Theorem 5.1.5 below.) Hence, _E(X )_ is a measure of the fairness of a game, and a game is called _fair_ if _E(X )_ = 0. 

The dice game described above is very unfair, and we may ask the question how much should we be required to bet each time to make the game fair. Clearly, the answer is $3.50, that is, if we lose this bet each time and win _i_ dollars with probability 1 _/_ 6 for _i_ = 1 _,_ 2 _, . . . ,_ 6, then 

**==> picture [245 x 29] intentionally omitted <==**

and the game is turned into a fair one. 

In general, if we have an unfair game with _E(X ) >_ 0, then paying an entrance fee of _E(X )_ dollars each time will turn the game into a fair one. (This follows from Corollary 5.1.1 below.) 

_Example 5.1.6 (Roulette)._ In Nevada roulette, a wheel with 38 numbered pockets is spun around and a ball is rolled around its rim in the opposite direction until it falls at random into one of the pockets. On a table, the numbers of the pockets are laid out and the players can bet on various combinations to come up, with predetermined payouts. 18 of the numbers are black and 18 are red, while two are green. One of the possible betting combinations is that of betting on red with a $1 payout for every $1 bet (that is, if red comes up, you keep your bet and get another dollar, and if black or green comes up, you lose your bet). Compute the expected gain from such a bet. 

If we denote the amount won or lost in a single play of $1 by _X_ , then P _(X_ = 1 _)_ = 18 _/_ 38 and P _(X_ = −1 _)_ = 20 _/_ 38. Thus, 

**==> picture [278 x 22] intentionally omitted <==**

This result means that in the long run the players will lose about 5.26 cents on every dollar bet. 

The house advantage is set up to be about 5% for the other possible betting combinations as well. 

_Example 5.1.7 (The Saint Petersburg Paradox)._ Some gamblers in Saint Petersburg, Russia in the 18th century devised a betting scheme for even money bets, such as betting on red in roulette. First you bet 1 unit and if you win you quit. If you lose, you bet 2 units on the next game. If you win this game, then you are ahead by 1 unit, because you have lost 1 and won 2, and you quit. If you lose again, then you bet 4 on the third game. If you win this time, then you are again ahead by 1, since you have 

132 5 Expectation, Variance, Moments 

lost 1 + 2, but have won 4. If you lose, you bet 8, and so on. Thus, the claim was that, following this scheme, you are assured of winning 1 unit. 

The expected gain is also 1 unit: If _X_ denotes the net gain and _n_ the number of plays till you win and stop, then, according to the above discussion, _X_ = 1 for any _n_ . If _p <_ 1 denotes the probability of winning in any trial and _q_ = 1 − _p_ is the probability of losing, then P(first win occurs on the _n_ th play _)_ = _q[n]_[−][1] _p_ . Hence, by the sum formula for a geometric series, 

**==> picture [243 x 28] intentionally omitted <==**

On the other hand, roulette is an unfavorable game, so how can it be possible to beat it? The answer is simple: it cannot be beaten. In this game you need an infinite amount of money to be assured of winning, since it is quite possible that you may need to bet 2 _[n]_ units, with _n_ arbitrarily large. 

If the bet size is capped, however, either by the house or by the player’s capital, then the scheme has no advantage over any other scheme. Indeed, if the maximum bet size is 2 _[N]_ , then 

**==> picture [274 x 60] intentionally omitted <==**

This result is exactly what we would expect, since 1 is the expected value for an overall win and 2 _[N]_ is the last bet in the case of a string of losses, which has probability _q[N]_ , and so 2 _[N] q[N]_ is the expected loss. Notice that in the case of a fair game, _q_ = 1 _/_ 2 and _E(X )_ = 1 − 2 _[N] (_ 1 _/_ 2 _)[N]_ = 0, that is, a fair game remains fair under this doubling scheme as well. 

Another variant of the Saint Petersburg scheme provides an example of a random variable with infinite expectation. For the sake of simplicity we assume that we are betting on _H_ in independent tosses of a fair coin. Again, we play until the first _H_ comes up, but this time we bet even more: _(n_ + 1 _)_ 2 _[n]_[−][1] units on the _n_ th toss if the first _n_ − 1 tosses resulted in _T_ , for _n_ = 1 _,_ 2 _, . . . ._ If the first _H_ occurs on the _n_ th toss, which has probability 1 _/_ 2 _[n]_ , then the gain is (see Exercise 5.1.5) 

**==> picture [241 x 29] intentionally omitted <==**

and so 

**==> picture [238 x 48] intentionally omitted <==**

5.1 Expected Value 133 

Next, we present a surprising, but very useful, theorem, which enables us to compute the expectation of a function _Y_ = _g(X )_ of a r.v. _X_ without going through the laborious process of first finding the distribution of _Y_ . 

**Theorem 5.1.3 (Expectation of a Function of a Random Variable).** _Let X be any random variable, and define a new random variable as Y_ = _g(X ), where g is any_[2] _function on the range of X._ 

_If X is discrete, then writing pi_ = _P(X_ = _xi ), we have_ 

**==> picture [211 x 15] intentionally omitted <==**

_provided that the sum is absolutely convergent. (The summation runs over all i for which xi is a possible value of X.)_ 

_If X is continuous with p.d.f. f X , then_ 

**==> picture [226 x 24] intentionally omitted <==**

_provided the integral is absolutely convergent._ 

Before giving the proof, let us compare the evaluation of _E(Y )_ by the theorem with its evaluation from the definition, on a simple example. 

_Example 5.1.8 (Expectation of g(X )_ = | _X_ | _for a Discrete X)._ Let the p.f. of _X_ be given by 

**==> picture [223 x 54] intentionally omitted <==**

and let _Y_ = | _X_ |. Then 

**==> picture [220 x 43] intentionally omitted <==**

Hence, by Definition 5.1.1, 

**==> picture [239 x 22] intentionally omitted <==**

On the other hand, by Theorem 5.1.3, 

**==> picture [272 x 21] intentionally omitted <==**

> 2 Actually, _g_ must be a so-called measurable function. This restriction is discussed in more advanced texts; all functions encountered in elementary calculus courses are of this type. 

134 5 Expectation, Variance, Moments 

Thus, we see that the difference between the two evaluations is that the two terms in Equation 5.27 that contain |−1| and |1| are combined into a single term in Equation 5.26. This is the sort of thing that happens in the general discrete case as well. In the evaluation of _fY_ we combine the probabilities of various _x_ -values (see the proof below), which we treat separately when using the theorem. In more complicated cases, it can be difficult to find the _x_ -values that need to be combined, but treating them separately is very straightforward. 

_Proof (of Theorem 5.1.3)._ In the discrete case, we evaluate[�] _pi g(xi )_ in two stages: first, we sum over all _xi_ for which _g(xi )_ is a fixed value _yk_ of _Y_ , and then sum over all _k_ for which _yk_ is a possible value of of _Y_ . Thus, assuming absolute convergence, 

**==> picture [289 x 57] intentionally omitted <==**

For continuous _X_ , the general proof is beyond the scope of this book and is therefore omitted.[3] However, if _g_ is one-to-one and differentiable, then the proof is simple, and goes like this: By Definition 5.1.1, 

**==> picture [218 x 24] intentionally omitted <==**

where _fY (y)_ is given by Theorem 4.3.1 as 

**==> picture [319 x 57] intentionally omitted <==**

Thus, changing variables in Equation 5.29 from _y_ = _g(x)_ to _x_ = _g_[−][1] _(y)_ , we get 

**==> picture [284 x 43] intentionally omitted <==**

as stated in Equation 5.23. 

_Example 5.1.9 (Average Area of Circles)._ Assume that we draw a circle with a random radius _R_ , uniformly distributed between 0 and some constant _a_ . What is the expected value of the area _Y_ = _π R_[2] of such a circle? 

Now, 

> 3 The proof would require taking limits of approximations of the given continuous r.v. by 

5.1 Expected Value 135 

**==> picture [225 x 31] intentionally omitted <==**

and _g(r )_ = _πr_[2] . Thus, substituting into Equation 5.23 gives 

**==> picture [248 x 32] intentionally omitted <==**

It is quite surprising that, though the mean radius is half of the maximal radius, the mean area is one third of the maximal area. ♦ 

Theorem 5.1.3 has a frequently used application to linear functions: 

**Corollary 5.1.1 (Expectation of a Linear Function).** _For any random variable X such that E(X ) exists and for any constants a and b,_ 

**==> picture [221 x 9] intentionally omitted <==**

_Proof._ We give the proof for continuous _X_ only; for discrete _X_ the proof is similar and is left as an exercise. 

In Equation 5.23, let _g(x)_ = _ax_ + _b_ . Then 

**==> picture [315 x 59] intentionally omitted <==**

_Example 5.1.10 (Average Temperature)._ Assume that at noon on April 15th at a certain place, the temperature _C_ is a random variable (that is, it varies randomly from year to year) with an unknown distribution but with known mean _E(C)_ = 15[◦] Celsius. If _F_ = 1 _._ 8 _C_ + 32 is the corresponding temperature in Fahrenheit degrees, then, by Corollary 5.1.1, 

**==> picture [252 x 10] intentionally omitted <==**

Thus, the expected temperature transforms in the same way as the individual values do. 

_Example 5.1.11 (Expected Value of a Geometric Random Variable)._ Let _X_ be geometric with parameter _p_ . (See Definition 4.1.7.) We can obtain _E(X )_ by computing _E(X_ − 1 _)_ in two ways: 

By Theorem 5.1.3, 

**==> picture [321 x 29] intentionally omitted <==**

136 5 Expectation, Variance, Moments 

and, by Corollary 5.1.1, 

**==> picture [216 x 9] intentionally omitted <==**

Thus, 

**==> picture [212 x 10] intentionally omitted <==**

**==> picture [207 x 10] intentionally omitted <==**

and so 

**==> picture [192 x 24] intentionally omitted <==**

**==> picture [8 x 10] intentionally omitted <==**

A theorem analogous to Theorem 5.1.3 holds for functions of several variables as well: 

**Theorem 5.1.4 (Expectation of a Function of Several Random Variables).** _Let X_ 1 _, X_ 2 _, . . . , Xn be any random variables, and define a new random variable as Y_ = _g(X_ 1 _, X_ 2 _, . . . , Xn), where g is any function on R[n] . If f denotes the joint p.f. or p.d.f. of X_ 1 _, X_ 2 _, . . . , Xn, then in the discrete case_ 

**==> picture [282 x 15] intentionally omitted <==**

_where the summations run over all x_ 1 _, x_ 2 _, . . . , xn such that P(Xi_ = _xi )_ ̸= 0 _for i_ = 1 _,_ 2 _, . . . , n, and in the continuous case_ 

**==> picture [325 x 24] intentionally omitted <==**

_provided that the sum and the integral are absolutely convergent._ 

We omit the proof. (In the discrete case it would be similar to the proof of Theorem 5.1.3 and in the continuous case it would present the same difficulties.) 

_Example 5.1.12 (Expectation of the Distance of a Random Point from the Center of a Circle)._ 

Let the random point _(X, Y )_ be uniformly distributed on _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1}. (See Example 4.4.7.) Let _R_ = ~~√~~ _X_[2] + _Y_[2] and find _E(R)_ . Then 

**==> picture [236 x 24] intentionally omitted <==**

Changing to polar coordinates, we get 

**==> picture [265 x 33] intentionally omitted <==**

5.1 Expected Value 137 

Theorem 5.1.4 has the following very important consequence: 

**Theorem 5.1.5 (Expectation of a Sum of Two Random Variables).** _For any two random variables X and Y whose expectations exist,_ 

**==> picture [225 x 10] intentionally omitted <==**

_Proof._ We give the proof for continuous _(X, Y )_ only; for discrete _(X, Y )_ the proof is similar and is left as an exercise. 

By Theorem 5.1.4, with _X_ 1 = _X_ , _X_ 2 = _Y_ and _g(X_ + _Y )_ = _X_ + _Y_ , we have 

**==> picture [319 x 80] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

Repeated application of Theorem 5.1.5 and Equation 5.34 leads to 

**Corollary 5.1.2 (Expectation of a Linear Function of Several Random Variables).** _For any positive integer n and any random variables X_ 1 _, X_ 2 _, . . . , Xn with finite expectations, and constants a_ 1 _, a_ 2 _, . . . , an,_ 

**==> picture [230 x 31] intentionally omitted <==**

_Example 5.1.13 (Expectation of Binomial Random Variables)._ Recall that a random variable _X_ is called binomial with parameters _n_ and _p_ , (see Definition 4.1.5) if it has p.f. 

**==> picture [270 x 25] intentionally omitted <==**

Now, _X_ counts the number of successes in _n_ trials (or the number of good items selected in sampling _with_ replacement). It can be written as a sum of _n_ identical (and independent; but that is irrelevant here) Bernoulli random variables _Xi_ with parameter _p_ . Indeed, let _Xi_ = 1 if the _i_ th trial results in success and 0 otherwise. Then _X_ =[�] _i[n]_ =1 _[X][i]_[, because the number of 1’s in the sum is exactly the number of] successes and the rest of the terms equal 0. Hence 

**==> picture [269 x 31] intentionally omitted <==**

138 5 Expectation, Variance, Moments 

This result can, of course, be obtained directly from the definitions as well (see Exercise 5.1.15), but the present method is much simpler and explains the reason behind the formula. 

_Example 5.1.14 (Hypergeometric Random Variable)._ A hypergeometric random variable _X_ counts the number of successes, that is, the number of good items picked, if we select a sample of size _n without_ replacement from a mixture of _N_ good and bad items. (See Example 3.2.4.) If _p_ stands for the fraction of good items in the lot and _q_ = 1 − _p_ the fraction of bad items, then the p.f. of _X_ is 

**==> picture [326 x 31] intentionally omitted <==**

A direct evaluation of _E(X )_ would be quite difficult from here, but we can do the same thing that we did in the binomial case. Again, if _Xi_ is a Bernoulli random variable for each _i_ , such that _Xi_ = 1 if the _i_ th trial (that is, the _i_ th choice) results in success and _Xi_ = 0 otherwise, then _X_ =[�] _i[n]_ =1 _[X][i]_[. Now P] _[(][X][i]_[=][ 1] _[)]_[ =] _[p]_[ for every] _[ i]_[,] because if we do not know the outcomes of the previous choices, then the probability of success on the _i_ th trial is the same as for the first trial. Thus Equation 5.50 also applies now and gives the same result: _E(X )_ = _np_ . 

**Theorem 5.1.6 (Expectation of the Product of Two Independent Random Variables).** _For any two independent random variables X and Y whose expectations exist,_ 

**==> picture [213 x 9] intentionally omitted <==**

_Proof._ We give the proof for continuous _(X, Y )_ only; for discrete _(X, Y )_ we would just have to replace the integrals by sums. 

By the assumed independence, _f (x, y)_ = _f X (x) fY (y)_ . By Theorem 5.1.4, with _X_ 1 = _X_ , _X_ 2 = _Y_ and _g(XY )_ = _XY_ , we have 

**==> picture [310 x 66] intentionally omitted <==**

Note that in the preceding proof, the assumption of independence was crucial. For dependent random variables Equation 5.52 usually does not hold. 

A similar proof leads to the analogous theorem for more than two random variables. 

**Theorem 5.1.7 (Expectation of the Product of Several Independent Random Variables).** _For any positive integer n and any independent random variables X_ 1 _, X_ 2 _, . . . , Xn whose expectations exist,_ 

**==> picture [220 x 31] intentionally omitted <==**

5.1 Expected Value 139 

## **Exercises** 

**Exercise 5.1.1.** From a regular deck of 52 playing cards we pick one at random. Let the r.v. _X_ equal the number on the card if it is a numbered one (ace counts as 1) and 10 if it is a face card. Find _E(X )_ . 

**Exercise 5.1.2.** 4 indistinguishable balls are distributed randomly into 3 distinguishable boxes. (See Example 2.5.3.) Let _X_ denote the number of balls that end up in the first box. Find _E(X )_ . 

**Exercise 5.1.3.** Find _E(T )_ for a r.v. _T_ with density 

**==> picture [224 x 31] intentionally omitted <==**

(This is the density of the sum of two independent exponential r.v.’s with parameter _λ >_ 0.) 

**Exercise 5.1.4.** In the game of roulette (Example 5.1.6) a winning bet on any single number pays 35:1. Find _E(X )_ , where _X_ denotes the gain from a bet of $1 on a single number. 

**Exercise 5.1.5.** Prove Equation 5.20. _Hint:_ Let _g(x)_ =[�] _i[n]_ =[−] 1[1] _[x][i]_[=] _[ (][x][n]_[−] _[x][)/(][x]_[−][1] _[)]_[.] First, compute _g_[′] _(x)_ from both expressions for _g(x)_ and set _x_ = 2. 

**Exercise 5.1.6.** A random variable _X_ with p.d.f. _f (x)_ = _(_ 1 _/π)_ [1 _/(_ 1 + _x_[2] _)_ ] for any real _x_ , is called a _Cauchy r.v._ Show that 

1. this _f_ is indeed a p.d.f., 

2. _E(X )_ does not exist, because the integral of _x f (x)_ is not absolutely convergent. 

**Exercise 5.1.7.** Prove Theorem 5.1.1 for discrete _X_ . 

**Exercise 5.1.8.** Toss a fair coin repeatedly until _H H_ or _T T_ comes up. Let _X_ be the number of tosses required. Find _E(X )_ . (See Exercise 4.1.7 and Example 5.1.11.) 

**Exercise 5.1.9.** Let _X_ be an exponential r.v. with parameter _λ_ . (See Definition 4.2.3.) Find _E(X_[2] _)_ . 

**Exercise 5.1.10.** Let _X_ be uniform over the interval _(_ 0 _,_ 1 _)_ . Find _E(_ | _X_ − _(_ 1 _/_ 2 _)_ | _)_ . 

**Exercise 5.1.11.** Let _X_ be uniform over the interval _(_ 0 _,_ 1 _)_ . Show that _E(_ 1 _/ X )_ does not exist. 

**Exercise 5.1.12.** Prove Equation 5.34 for discrete _X_ . 

**Exercise 5.1.13.** Prove Equation 5.34, for continuous _X_ and _a_ ̸= 0, directly from Example 4.3.1 without using Theorem 5.1.3. 

140 5 Expectation, Variance, Moments 

**Exercise 5.1.14.** Prove Theorem 5.1.5 for discrete _X_ . 

**Exercise 5.1.15.** Prove _E(X )_ = _np_ for a binomial r.v. directly from Equation 5.49 

**Exercise 5.1.16.** Let the random point _(X, Y )_ be uniformly distributed on _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1} and let _Z_ = _X_[2] + _Y_[2] . Find _E(Z )_ . 

**Exercise 5.1.17.** Let the random point _(X, Y )_ be uniformly distributed on _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1}. Does Equation 5.52 hold in this case? 

**Exercise 5.1.18.** Let _X_ be a discrete uniform r.v. on the set {−1 _,_ 0 _,_ 1}, and let _Y_ = _X_[2] . Show that _X_ and _Y_ are not independent but _E(XY )_ = _E(X )E(Y )_ nevertheless. 

**Exercise 5.1.19.** Let the random point _(X, Y )_ be uniformly distributed on the unit square _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ 1 _,_ 0 ≤ _y_ ≤ 1}, as in Example 4.4.4, and let _Z_ = _X_[2] + _Y_[2] . Find _E(Z )_ . 

**Exercise 5.1.20.** Let the random point _(X, Y )_ be uniformly distributed on the unit square _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ 1 _,_ 0 ≤ _y_ ≤ 1}, as in Example 4.4.4, and let _Z_ = _X_ + _Y_ . Find _E(Z )_ . 

**Exercise 5.1.21.** Give an alternative proof for the expectation of a geometric r.v. _X_ (Example 5.1.11), based on the observation that _E(X )_ =[�][∞] _k_ =0 _[kpq][k]_[−][1][=] _p dq[d]_ �∞ _k_ =0 _[q][k]_[for 0] _[ <][ q][<]_[ 1.] 

**Exercise 5.1.22.** Let _X_ be a hypergeometric random variable (the number of good items in a sample, see Example 5.1.14), and let _Y_ = _n_ − _X_ be the number of bad items in the same sample. Find _E(X_ − _Y )_ . 

## **5.2 Variance and Standard Deviation** 

As we have seen, the expected value gives some information about a distribution by providing a measure of its center. Another characteristic of a distribution is the standard deviation, which gives a measure of its average width. 

The first idea most people have for an average width of the distribution of a random variable _X_ , is the mean of the deviations _X_ − _µ_ from the mean _µ_ = _E(X )_ , that is, the quantity _E(X_ − _µ)_ . Unfortunately, however, _E(X_ − _µ)_ = _E(X )_ − _µ_ = 0 for every r.v. that has an expectation, and so this is a useless definition. We must do something to avoid the cancellations of the positive and negative deviations. 

So next, one could try _E(_ | _X_ − _µ_ | _)_ . Though this definition does provide a good measure of the average width, it is generally difficult to compute and does not have the extremely useful properties and the amazingly fruitful applications that our next 

5.2 Variance and Standard Deviation 141 

**Definition 5.2.1 (Variance and Standard Deviation).** Let _X_ be any random variable with mean _µ_ = _E(X )_ . We define its variance and standard deviation as 

**==> picture [216 x 12] intentionally omitted <==**

and 

**==> picture [210 x 13] intentionally omitted <==**

provided that _E((X_ − _µ)_[2] _)_ exists as a finite quantity. 

Note that _(X_ − _µ)_[2] ≥ 0, and so here the cancellations implicit in _E(X_ − _µ)_ are avoided. Moreover, squaring _X_ − _µ_ introduces a change of units and the square root in _SD(X )_ undoes this. For instance, if _X_ is a length, then Var _(X )_ is area, but _SD(X )_ is length again. 

_SD(X )_ is often abbreviated as _σ_ or _σX_ . 

_Example 5.2.1 (Roll of a Die)._ Let _X_ denote the number obtained in a roll of a die, that is, P _(X_ = _i)_ = 1 _/_ 6 for _i_ = 1 _,_ 2 _, . . . ,_ 6. Then _µ_ = 3 _._ 5, and 

**==> picture [335 x 72] intentionally omitted <==**

and 

**==> picture [204 x 10] intentionally omitted <==**

In Figure 5.1 we see the graph of the p.f. with _µ_ and _µ_ ± _σ_ marked on the _x_ -axis. As can be seen, the distance between _µ_ − _σ_ and _µ_ + _σ_ is indeed a reasonable measure of the average width of the graph. 

**Fig. 5.1.** Graph of the probability function of a discrete uniform random variable over {1 _,_ 2 _, . . . ,_ 6} with _µ_ and _µ_ ± _σ_ indicated. 

142 5 Expectation, Variance, Moments 

**Fig. 5.2.** Graph of the p.d.f. of a uniform random variable over [0 _,_ 1] with _µ_ and _µ_ ± _σ_ indicated. 

_Example 5.2.2 (Variance and Standard Deviation of a Uniform Random Variable)._ Let _X_ be uniform over the interval [ _a, b_ ], that is, have p.d.f. 

**==> picture [242 x 37] intentionally omitted <==**

Then _µ_ = _(a_ + _b)/_ 2 and 

**==> picture [259 x 26] intentionally omitted <==**

and 

**==> picture [203 x 24] intentionally omitted <==**

In Figure 5.2 we show the graph of the uniform p.d.f. over the [0 _,_ 1] interval, with _µ_ and _µ_ ± _σ_ marked on the _x_ -axis. ♦ 

Next, we present several useful theorems. 

**Theorem 5.2.1 (Zero Variance).** _For any random variable X such that_ Var _(X ) exists,_ Var _(X )_ = 0 _if and only if_ P _(X_ = _c)_ = 1 _for some constant c._ 

_Proof._ We give the proof for discrete _X_ only. 

If P _(X_ = _c)_ = 1 for some constant _c_ , then _f (x)_ = 0 for all _x_ ̸= _c_ , and so 

**==> picture [251 x 23] intentionally omitted <==**

Similarly, 

5.2 Variance and Standard Deviation 143 

**==> picture [279 x 26] intentionally omitted <==**

Conversely, assume that _Var (X )_ = 0. Then every term on the left-hand side of 

**==> picture [221 x 24] intentionally omitted <==**

is nonnegative and must therefore be 0. So, if _f (x) >_ 0, then we must have _x_ − _µ_ = 0, that is, _x_ = _µ_ . For _x_ ̸= _µ_ , _(x_ − _µ)_[2] ̸= 0, and so _f (x)_ = 0 must hold. Since � _x_ : _f (x)>_ 0 _[f][ (][x][)]_[ =][ 1, and the only possible nonzero] _[f][ (][x][)]_[ is] _[f][ (µ)]_[, we get] _[f][ (µ)]_[ =][ 1,] or, in other words, P _(X_ = _µ)_ = 1. ■ 

**Theorem 5.2.2 (Variance and Standard Deviation of a Linear Function of a Random Variable).** _If X is a random variable such that_ Var _(X ) exists, then, for any constants a and b,_ 

**==> picture [220 x 12] intentionally omitted <==**

_and_ 

**==> picture [222 x 10] intentionally omitted <==**

_Proof._ By Equation 5.34, _E(aX_ + _b)_ = _aµ_ + _b_ , and so 

**==> picture [293 x 41] intentionally omitted <==**

Equation 5.67 follows from here by taking square roots. 

**==> picture [9 x 8] intentionally omitted <==**

_Example 5.2.3 (Standardization)._ In some applications, we transform random variables to a standard scale in which all random variables are centered at 0 and have standard deviations equal to 1. For any given r.v. _X_ , for which _µ_ and _σ_ exist, we 

**==> picture [194 x 21] intentionally omitted <==**

Then indeed, by Equation 5.34, 

**==> picture [255 x 25] intentionally omitted <==**

and, by Equation 5.67, 

**==> picture [223 x 25] intentionally omitted <==**

144 5 Expectation, Variance, Moments 

**Theorem 5.2.3 (An Alternative Formula for Computing the Variance).** _If X is a random variable such that_ Var _(X ) exists, then_ 

**==> picture [216 x 12] intentionally omitted <==**

_Proof._ 

**==> picture [272 x 54] intentionally omitted <==**

_Example 5.2.4 (Variance and Standard Deviation of an Exponential Random Variable)._ Let _T_ be an exponential r.v. with parameter _λ_ . We use Equation 5.72 to compute the variance. Then 

**==> picture [254 x 24] intentionally omitted <==**

Integrating by parts twice as in Example 5.1.4, we obtain 

**==> picture [195 x 22] intentionally omitted <==**

Hence, 

**==> picture [220 x 22] intentionally omitted <==**

and so 

**==> picture [194 x 22] intentionally omitted <==**

**Theorem 5.2.4 (Variance of the Sum of Two Independent Random Variables).** _For any two independent random variables X and Y whose variances exist,_ 

**==> picture [235 x 9] intentionally omitted <==**

_Proof._ Writing _E(X )_ = _µX_ and _E(Y )_ = _µY_ , we have _E(X_ + _Y )_ = _µX_ + _µY_ , and so 

**==> picture [327 x 77] intentionally omitted <==**

5.2 Variance and Standard Deviation 145 

The reason the middle term is 0 is due to the independence of _X_ and _Y_ and, consequently, the independence of _X_ − _µX_ and _Y_ − _µY_ , which implies 

**==> picture [300 x 25] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

Theorem 5.2.4 can easily be generalized to more than two random variables: 

**Theorem 5.2.5 (Variance of Sums of Pairwise Independent Random Variables).** _For any positive integer n and any pairwise independent random variables X_ 1 _, X_ 2 _, . . . , Xn whose variances exist,_ 

**==> picture [228 x 31] intentionally omitted <==**

We omit the proof. It would be similar to that of Theorem 5.2.4, and because each mixed term involves the product of only two factors, we do not need to assume total independence, pairwise independence is enough. 

It is this additivity of the variance that makes it, together with the SD, such a useful quantity; a property that other measures of the spread of a distribution, such as _E(_ | _X_ − _µ_ | _)_ , lack. 

The preceding results have a corollary that is very important in statistical sampling: 

**Corollary 5.2.1 (Square Root Law).** _For any positive integer n, consider n pairwise independent, identically distributed random variables X_ 1 _, X_ 2 _, . . . , Xn with mean µ and standard deviation σ . Let Sn denote their sum and X n their average, that is, let_ 

**==> picture [193 x 27] intentionally omitted <==**

_and_ 

**==> picture [201 x 27] intentionally omitted <==**

_Then_ 

_and_ 

**==> picture [245 x 62] intentionally omitted <==**

146 5 Expectation, Variance, Moments 

_Example 5.2.5 (Variance and SD of a Bernoulli Random Variable)._ If _X_ is a Bernoulli random variable with parameter _p_ , then _E(X )_ = _p_ and 

**==> picture [323 x 30] intentionally omitted <==**

and 

**==> picture [201 x 11] intentionally omitted <==**

_Example 5.2.6 (Variance and SD of a Binomial Random Variable)._ Again, as in Example 5.1.13 we write the binomial r.v. _X_ with parameters _n_ and _p_ as a sum of _n_ identical and pairwise independent (this time, the independence is crucial) Bernoulli random variables _Xi_ with parameter _p_ . Then _X_ = _Sn_ =[�] _i[n]_ =1 _[X][i]_[,][and][so,][by][the] square root law, 

**==> picture [226 x 10] intentionally omitted <==**

**==> picture [204 x 11] intentionally omitted <==**

and 

**==> picture [204 x 38] intentionally omitted <==**

There is another important general relation that we should mention here. It gives bounds for the probability of the tails of a distribution expressed in terms of multiples of the standard deviation. That such a relation exists should not be surprising, because both quantities—standard deviation and tail probability—are measures of the width of a distribution. 

**Theorem 5.2.6 (Chebyshev’s Inequality).** _For any random variable X with mean µ and variance σ_[2] _and any positive number k,_ 

**==> picture [217 x 22] intentionally omitted <==**

## _Proof._ Clearly, 

**==> picture [253 x 12] intentionally omitted <==**

and, applying Markov’s inequality (Theorem 5.1.2) to the nonnegative random variable _(X_ − _µ)_[2] with _a_ = _k_[2] _σ_[2] , we get 

**==> picture [270 x 40] intentionally omitted <==**

5.2 Variance and Standard Deviation 147 

Theorem 5.2.6 should be used to estimate tail probabilities only if we do not know anything about a distribution. If we know the d.f., then we should use that to find a precise value for P _(_ | _X_ − _µ_ | ≥ _kσ)_ , which is usually much smaller than 1 _/k_[2] . (See the example below.) 

_Example 5.2.7 (Tail Probabilities of an Exponential Random Variable)._ Let _T_ be an exponential r.v. with parameter _λ_ = 1. Then _µ_ = _σ_ = 1 and _F(t)_ = 1 − _e_[−] _[t]_ for _t_ ≥ 0. Also, 

**==> picture [329 x 12] intentionally omitted <==**

Thus 

**==> picture [243 x 42] intentionally omitted <==**

while Chebyshev’s inequality gives 

**==> picture [242 x 58] intentionally omitted <==**

The most important use of Chebyshev’s inequality is in the proof of a limit theorem, known as the law of large numbers:[4] 

**Theorem 5.2.7 (Law of Large Numbers).** _For any positive integer n, let X_ 1 _, X_ 2 _, . . . , Xn be i.i.d. random variables with mean µ and standard deviation σ . Then, for any ε >_ 0 _, their mean X n satisfies the relation_ 

**==> picture [224 x 14] intentionally omitted <==**

_Proof._ By Corollary 5.2.1, for any i.i.d. _X_ 1 _, X_ 2 _, . . . , Xn_ with mean _µ_ and standard deviation _σ_ , their average _X n_ has _E(X n)_ = _µ_ and _SD(X n)_ = _σ/_[√] _n_ . Thus, applying Chebyshev’s inequality to _X n_ with _ε_ = _k(σ/_[√] _n)_ , we obtain P _(_ | _X n_ − _µ_ | _> ε)_ = P _(_ | _X n_ − _µ_ | _> k(σ/_ ~~[√]~~ _n))_ ≤ 1 _/k_[2] = _σ_[2] _/(nε_[2] _)_ . Since _σ_[2] _/(nε_[2] _)_ → 0 as _n_ →∞, the left-hand side is squeezed to 0 as _n_ →∞. ■ 

## **Remarks.** 

1. The relation 5.97 is true even if _σ_ does not exist for the _Xi_ . 

> 4 In fact, there is a stronger version of this law: P _(_ lim _n_ →∞ _X n_ = _µ)_ = 1 under appropriate conditions, but we do not prove this strong law of large numbers here. Actually, the precise name of Theorem 5.2.7 is the weak law of large numbers. 

148 5 Expectation, Variance, Moments 

2. In the special case of the _Xi_ being Bernoulli random variables with parameter _p_ , the mean _X n_ is the relative frequency of successes in _n_ trials and _µ_ = _p_ . In that case, the law of large numbers says that, as _n_ →∞, the relative frequency of successes will be arbitrarily close to the probability of success with probability 1. (Note that this is only a probability statement about _p_ . We cannot use this theorem as a definition of probability, that is, we cannot say that the relative frequency becomes the probability _p_ ; we can only make statements about the _probability_ of this event, even in the stronger version in the footnote.) 

3. The SD’s of _Sn_ and _X n_ are sometimes called their _standard errors_ (SE). 

## **Exercises** 

**Exercise 5.2.1.** Find two random variables _X_ and _Y_ whose variances do not exist but the variance of their sum does. 

- **Exercise 5.2.2.** 1. Let _X_ and _Y_ be two independent random variables whose variances exist. Show that Var _(X_ − _Y )_ = Var _(X_ + _Y )_ in this case. 

2. Is the above relation necessarily true if _X_ and _Y_ are not independent? 

**Exercise 5.2.3.** Let _X_ and _Y_ be two independent random variables whose variances exist. For any constants _a, b, c_ , express Var _(aX_ + _bY_ + _c)_ in terms of Var _(X )_ and Var _(Y )_ . 

**Exercise 5.2.4.** Show that the converse of Theorem 5.2.4 is false: For _X_ and _Y_ as in Exercise 5.1.18 the relation Var _(X_ + _Y )_ = Var _(X )_ + Var _(Y )_ holds, although _X_ and _Y_ are not independent. 

**Exercise 5.2.5.** Prove that if for a r.v. _X_ , both _E(X )_ = _µ_ and _SD(X )_ = _σ_ exist and if _c_ is any constant, then 

1. _E((X_ − _c)_[2] _)_ = _σ_[2] + _(µ_ − _c)_[2] and, 

2. min _c E((X_ − _c)_[2] _)_ = Var _(X )_ , that is, the mean of squared deviations is minimum if the deviations are taken from the mean. 

**Exercise 5.2.6.** Let _X_ and _Y_ be two independent random variables, both with density _f (x)_ = 3 _x_[2] for _x_ ∈ [0 _,_ 1] and 0 otherwise. Find the expected value and the variance of 

1. _X_ , 

2. _X_ − _Y_ , 

3. _XY_ , 

4. _X_[2] , 

5. _(X_ + _Y )_[2] . 

**Exercise 5.2.7.** Let _X_ and _Y_ be two independent exponential random variables, both with parameter _λ_ . Find the expected value and the variance of 

5.3 Moments and Generating Functions 

149 

1. _X_ + 2 _Y_ , 

2. _X_ − 2 _Y_ , 

3. _XY_ , 

4. _X_[2] , 

5. _(X_ + _Y )_[2] . 

**Exercise 5.2.8.** Let _X_ be a binomial random variable with _E(X )_ = 5. Find the least upper bound of _SD(X )_ as a function of _n_ . 

**Exercise 5.2.9.** Toss a fair coin _n_ times, and let _X_ denote the number of _H_ ’s and _Y_ the number of _T_ ’s obtained. Does _E(XY )_ = _E(X )E(Y )_ hold in this case? ( _Hint:_ Compute _E(XY )_ by computing _E((X_ + _Y )_[2] _)_ in two ways.) 

## **5.3 Moments and Generating Functions** 

The notions of expected value and variance of a r.v. _X_ can be generalized to higher powers of _X_ : 

**Definition 5.3.1 (Moments).** For any positive integer _k_ , we call _E(X[k] )_ the _k_ th moment of _X_ and _E((X_ − _µ)[k] )_ the _k_ th central moment of _X_ , if they exist. (The name “moment” is borrowed from physics.) 

Thus, _E(X )_ is the first moment and Var _(X )_ is the second central moment of _X_ . Other than these two, only the third and fourth central moments have some probabilistic significance: they can be used to measure the skewness and the flatness of a distribution. 

The use of moments is analogous to the use of higher derivatives in calculus. There, higher derivatives have no independent geometrical meaning, but are needed in Taylor expansions. Similarly, higher moments are significant only in the Taylor expansions of certain functions obtained from probability distributions: the moment generating function, the probability generating function, and the characteristic function. 

The moment generating function is closely related to the Laplace transform, which may be familiar from differential equations courses, and has similar properties. Its main use is the simplification it brings in finding the distributions of sums of i.i.d. random variables, which would, in most cases, be hopeless with the convolution formula when the number of terms gets large. 

**Definition 5.3.2 (Moment Generating Function).** The moment generating function (m.g.f.) _ψ_ or _ψX_ of any random variable _X_ is defined by 

**==> picture [200 x 12] intentionally omitted <==**

Clearly, the m.g.f. may not exist for certain random variables or for certain values of _t_ . For most distributions that we are interested in, _ψ(t)_ will exist for all real _t_ or on some interval. 

150 5 Expectation, Variance, Moments 

Also, note that the m.g.f., being an expectation, depends only on the distribution of _X_ , and not on any other property of _X_ . That is, if two r.v.’s have the same distribution, then they have the same m.g.f. as well. For this reason, it is correct to speak of the _m.g.f. of a distribution_ rather than that of the corresponding r.v. 

_Example 5.3.1 (Binomial Distribution)._ If _X_ is binomial with parameters _n_ and _p_ , then 

**==> picture [259 x 60] intentionally omitted <==**

In particular, if _n_ = 1, then _X_ is Bernoulli and its m.g.f. is 

**==> picture [202 x 11] intentionally omitted <==**

_Example 5.3.2 (Geometric Distribution)._ If _X_ is geometric with parameter _p_ , then 

**==> picture [243 x 60] intentionally omitted <==**

_Example 5.3.3 (Uniform Distribution)._ If _X_ is uniform on [ _a, b_ ], then 

**==> picture [267 x 28] intentionally omitted <==**

_Example 5.3.4 (Exponential Distribution)._ If _X_ is exponential with parameter _λ >_ 0, then 

**==> picture [258 x 72] intentionally omitted <==**

Clearly, _ψ(t)_ does not exist for _t_ ≥ _λ_ . 

Let us see now how the m.g.f. and the moments are connected. 

**Theorem 5.3.1 (** _**ψ**_ **Generates Moments).** _If the m.g.f. ψ of a random variable X exists for all t in a neighborhood of_ 0 _, then all the moments of X exist, and_ 

**==> picture [214 x 28] intentionally omitted <==**

5.3 Moments and Generating Functions 151 

_that is, the moments are the coefficients of the Maclaurin series of ψ._ 

_Also, the function ψ is then infinitely differentiable at_ 0 _and_ 

**==> picture [254 x 12] intentionally omitted <==**

_Proof._ We omit the technical details and just outline the proof. Since the Maclaurin series of _e[t X]_ is 

**==> picture [205 x 28] intentionally omitted <==**

which is convergent for all real _t_ , we have 

**==> picture [252 x 63] intentionally omitted <==**

Equation 5.105 follows from Equation 5.104 by differentiating both sides _k_ times and setting _t_ = 0. ■ 

_Example 5.3.5 (Mean and Variance of Exponential X)._ If _X_ is exponential with parameter _λ >_ 0, then expanding the m.g.f. from Example 5.3.4 into a geometric series we obtain 

**==> picture [259 x 28] intentionally omitted <==**

Comparing the coefficients of _t_ and _t_[2] in the sum here with those of Equation 5.104 results in 

**==> picture [190 x 22] intentionally omitted <==**

and 

**==> picture [196 x 24] intentionally omitted <==**

Hence 

**==> picture [266 x 22] intentionally omitted <==**

just as in Chapter 4. 

We could, of course, also have obtained these results by using Equation 5.105 rather than Equation 5.104. ♦ 

152 5 Expectation, Variance, Moments 

The most important properties of the m.g.f. are stated in the next three theorems. 

**Theorem 5.3.2 (The Multiplicative Property of Moment Generating Functions).** _For any positive integer n, let X_ 1 _, X_ 2 _, . . . , Xn be independent random variables with m.g.f. ψ_ 1 _, ψ_ 2 _, . . . , ψn, respectively and let Y_ =[�] _i[n]_ =1 _[X][i][. Then][ ψ][Y][ (][t][)][ exists for all] t for which each ψi (t) exists, and_ 

**==> picture [206 x 27] intentionally omitted <==**

_Proof._ 

**==> picture [266 x 80] intentionally omitted <==**

The next two theorems will be stated without proof. Their proofs can be found in more advanced texts. 

**Theorem 5.3.3 (Uniqueness of the Moment Generating Function).** _If the moment generating functions of two random variables are equal on a neighborhood of_ 0 _, then their distributions are also equal._ 

**Theorem 5.3.4 (Limits of Sequences of Moment Generating Functions).** _Let X_ 1 _, X_ 2 _, . . . be a sequence of random variables with m.g.f.’s ψ_ 1 _, ψ_ 2 _, . . . and d.f.’s F_ 1 _, F_ 2 _, . . . . If_ lim _i_ →∞ _ψi (t)_ = _ψ(t) for all t in a neighborhood of_ 0 _, then_ 

**==> picture [78 x 14] intentionally omitted <==**

_exists for all x and ψ(t) is the m.g.f. of a r.v. whose d.f. is F._ 

_Example 5.3.6 (Sum of Binomial Random Variables)._ We rederive the result of Example 4.5.6, using m.g.f.’s. 

Let _X_ and _Y_ be independent, binomial r.v.’s with parameters _n_ 1 _, p_ and _n_ 2 _, p_ , respectively. Then _Z_ = _X_ + _Y_ is binomial with parameters _n_ 1 + _n_ 2 _, p_ . By Example 5.3.1 

**==> picture [265 x 11] intentionally omitted <==**

Hence, by Theorem 5.3.2, the m.g.f. of _Z_ = _X_ + _Y_ is given by 

**==> picture [219 x 12] intentionally omitted <==**

This function is the m.g.f. of a binomial r.v. with parameters _n_ 1 + _n_ 2 _, p_ , and so, by the uniqueness theorem, _Z_ = _X_ + _Y_ is binomial with parameters _n_ 1 + _n_ 2 _, p_ . ♦ 

5.3 Moments and Generating Functions 153 

Equation 5.104 is a particular case of the _generating function of a sequence_ . In general, for any sequence _a_ 0 _, a_ 1 _, . . ._ , we call _G(s)_ =[�][∞] _k_ =0 _[a][k][s][k]_[its][generating] function. (As known from calculus, the infinite sum here is convergent on a finite or infinite interval centered at 0, or just at the point 0 itself.) Thus the m.g.f. is the generating function of the sequence ⟨ _E(X[k] )/k_ !⟩ and not of the sequence of moments, despite its name. 

For a discrete random variable, the probability function provides another sequence, in addition to the moments. The corresponding generating function for nonnegative, integer-valued random variables plays an important role in many applications. 

**Definition 5.3.3 (Probability Generating Function).** The probability generating function ( _p.g.f._ ) _G_ or _G X_ of any nonnegative integer-valued random variable _X_ is defined by 

**==> picture [229 x 28] intentionally omitted <==**

where _f_ is the p.f. of _X_ . 

If we put _s_ = 1 in Equation 5.116, then the sum on the right-hand side becomes the sum of the probabilities, and so we obtain 

**==> picture [189 x 10] intentionally omitted <==**

Hence, the power series in Equation 5.116 is convergent for all | _s_ | ≤ 1. 

If we know the generating function _G_ , then we can obtain the probability function _f_ from Equation 5.116, either by expanding _G (s)_ into a power series and extracting the coefficients, or by using the formula 

**==> picture [244 x 24] intentionally omitted <==**

The p.g.f. is closely related to the m.g.f. If we let _s_ = _e[t]_ in Equation 5.116, then we obtain 

**==> picture [198 x 11] intentionally omitted <==**

Thus, the p.g.f. has properties similar to those of the m.g.f. and, specifically, _it has the corresponding multiplicative and uniqueness properties._ The p.g.f. is, however, defined only for nonnegative integer-valued random variables, whereas the m.g.f. exists for all random variables whose moments exist. The p.g.f. is used to derive certain specific distributions, mainly in problems involving difference equations, such as the gambler’s ruin problem (Example 3.5.5), which we shall revisit below, and the m.g.f. is used to derive general theorems like the CLT in Section 6.3. 

154 5 Expectation, Variance, Moments 

_Example 5.3.7 (The Gambler’s Ruin)._ In Example 3.5.5 we asserted that the difference equation 

**==> picture [245 x 21] intentionally omitted <==**

is known to have the general solution P _(Am)_ = _a_ + _bm_ , where _a_ and _b_ are arbitrary constants. While it is easy to see by direct substitution that P _(Am)_ = _a_ + _bm_ is a solution, it is not obvious that there are no other solutions. We now use the p.g.f. to prove this fact. 

Multiplying both sides of Equation 5.120 by _s[m]_ and summing over _m_ from 1 to ∞, we get 

**==> picture [310 x 28] intentionally omitted <==**

With the notations _pm_ = P _(Am)_ and _G(s)_ =[�][∞] _m_ =0[P] _[(][A][m][)][s][m]_[,][the][above][equation] can be written as 

**==> picture [262 x 22] intentionally omitted <==**

and, solving for _G(s)_ , we obtain 

**==> picture [224 x 24] intentionally omitted <==**

As known from calculus, the expression on the right-hand side can be decomposed into partial fractions as 

**==> picture [223 x 24] intentionally omitted <==**

with appropriate constants _a_ and _b_ . These partial fractions are well-known sums of a geometric series and of one derived from a geometric series,[5] and so 

**==> picture [269 x 27] intentionally omitted <==**

Comparing this result with the definition of _G(s)_ , we can see that _pm_ = _a_ + _bm_ must hold for all _m_ . In particular, _p_ 0 = _a_ and _p_ 1 = _a_ + _b_ , and so _a_ = _p_ 0 and _b_ = _p_ 1 − _p_ 0. ♦ 

> 5 The second sum can be derived by differentiation from the geometric sum: 

**==> picture [251 x 26] intentionally omitted <==**

5.3 Moments and Generating Functions 

155 

The moments can also be obtained directly from the p.g.f. For instance, 

**==> picture [219 x 27] intentionally omitted <==**

and so[6] 

**==> picture [227 x 28] intentionally omitted <==**

Similarly, 

**==> picture [235 x 28] intentionally omitted <==**

and 

**==> picture [262 x 27] intentionally omitted <==**

Hence 

**==> picture [221 x 12] intentionally omitted <==**

and 

**==> picture [241 x 12] intentionally omitted <==**

As mentioned at the beginning of this section, there is yet another widely used function related to the generating functions described above: 

**Definition 5.3.4 (Characteristic Function).** The characteristic function _φ_ or _φX_ of any random variable _X_ is defined by 

**==> picture [201 x 12] intentionally omitted <==**

This function has properties similar to those of the m.g.f., and has the advantage that, unlike the m.g.f., it exists for every random variable _X_ since _e[it X]_ is a bounded function. On the other hand, its use requires complex analysis, and therefore we shall not discuss it further. 

> 6 ′ Since the power series of _G(s)_ may not be convergent for _s >_ 1 _,_ we consider _G (_ 1 _)_ and _G_[′′] _(_ 1 _)_ to be left derivatives. 

156 5 Expectation, Variance, Moments 

## **Exercises** 

**Exercise 5.3.1.** Show that, for independent random variables, the third central moments are additive. That is, writing _m_ 3 _(X )_ = _E((X_ − _µX )_[3] _)_ , we have, for independent _X_ and _Y_ , _m_ 3 _(X_ + _Y )_ = _m_ 3 _(X )_ + _m_ 3 _(Y )_ . 

**Exercise 5.3.2.** Show that, for independent random variables, the fourth central moments are not additive. That is, writing _m_ 4 _(X )_ = _E((X_ − _µX )_[4] _)_ , for independent _X_ and _Y_ , _m_ 4 _(X_ + _Y )_ ̸= _m_ 4 _(X )_ + _m_ 4 _(Y )_ in general. 

**Exercise 5.3.3.** Express the m.g.f. _ψY_ of _Y_ = _aX_ + _b_ in terms of _ψX_ . 

**Exercise 5.3.4.** Use the m.g.f. from Example 5.3.2 to show that for a geometric r.v. Var _(X )_ = _q/ p_[2] . 

**Exercise 5.3.5.** For any random variable _X_ , the function _ψX_ − _µ_ is called the _central moment generating function_ of _X_ . Find _ψX_ − _µ_ for an _X_ having the binomial _n, p_ distribution, and use _ψX_ − _µ_ to find Var _(X )_ . 

**Exercise 5.3.6.** Find the m.g.f. and the p.g.f. of a discrete uniform r.v. with possible values 1 _,_ 2 _, . . . , n_ . Simplify your answers. 

**Exercise 5.3.7.** Let _X_ and _Y_ be i.i.d. random variables with m.g.f. _ψ_ . Express the m.g.f. _ψZ_ of _Z_ = _Y_ − _X_ in terms of _ψ_ . 

**Exercise 5.3.8.** Let _X_ be a continuous r.v. with density _f (x)_ = _(_ 1 _/_ 2 _)e_[−|] _[x]_[|] for −∞ _< x <_ ∞. 

1 1. Show that _ψ(t)_ = 1− _t_[2][.] 

2. Use this _ψ_ to find a formula for the moments of _X_ . 

**Exercise 5.3.9.** Find the p.g.f. of a binomial _n, p_ random variable. 

**Exercise 5.3.10.** Find the p.g.f. of a geometric random variable with parameter _p_ . 

**Exercise 5.3.11.** We roll three dice. Use the p.g.f. to find the probability _pk_ that the sum of the points showing is _k_ for _k_ = 3 _,_ 4, and 5. ( _Hint:_ Cf. Exercise 5.3.6.) 

## **5.4 Covariance and Correlation** 

The expected value and the variance provided useful summary information about single random variables. The new notions of covariance and correlation, to be introduced in this section, provide information about the relationship between two random variables. 

**Definition 5.4.1 (Covariance).** Given random variables _X_ and _Y_ with expected values _µX_ and _µY_ , their covariance is defined as 

**==> picture [247 x 10] intentionally omitted <==**

whenever the expected value on the right-hand side exists. 

5.4 Covariance and Correlation 157 

_Example 5.4.1 (Covariance of (X, Y ) Uniform on a Triangle)._ Let _(X, Y )_ be uniform on the triangle _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ _y_ ≤ 1}. Then _f (x, y)_ = 2 on _D_ , and 

**==> picture [255 x 54] intentionally omitted <==**

and 

**==> picture [269 x 55] intentionally omitted <==**

**==> picture [8 x 10] intentionally omitted <==**

We can see from the definition that the covariance is positive if _(X_ − _µX )_ and _(Y_ − _µY )_ tend to have the same sign, as in the example above, and it is negative if they tend to have opposite signs. If the sign combinations are equally balanced, then Cov _(X, Y )_ = 0. The latter happens, in particular, whenever _X_ and _Y_ are independent, but it can happen in other cases, too. 

**Theorem 5.4.1 (An Alternative Formula for the Covariance).** _If X and Y are random variables such that E(X ), E(Y ), and E(XY ) exist, then_ 

**==> picture [242 x 10] intentionally omitted <==**

_Proof._ From Definition 5.4.1, 

**==> picture [278 x 56] intentionally omitted <==**

**Theorem 5.4.2 (Independence Implies Zero Covariance).** _For independent random variables X and Y whose expectations exist,_ Cov _(X, Y )_ = 0 _._ 

_Proof._ By Theorem 5.1.6 the two terms on the right-hand side of Equation 5.137 are equal in this case. ■ 

As mentioned above, the converse is not true; the covariance may be zero for dependent random variables as well, as shown by the next example. 

_Example 5.4.2 (Covariance of (X, Y ) Uniform on a Disc)._ Let _(X, Y )_ be uniform on the unit disc _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1}. Then, clearly, _µX_ = _µY_ = 0 and 

**==> picture [316 x 47] intentionally omitted <==**

158 5 Expectation, Variance, Moments 

In order to shed more light on what the covariance measures, it is useful to standardize the variables, so that the magnitude of the variables should not influence the 

**Definition 5.4.2 (Correlation Coefficient).** We define the correlation coefficient of any random variables _X_ and _Y_ with nonzero variances and existing covariance as 

**==> picture [244 x 25] intentionally omitted <==**

We have the following obvious theorem: 

**Theorem 5.4.3 (Alternative Formulas for the Correlation Coefficient).** _If ρ(X, Y ) exists, then_ 

**==> picture [327 x 36] intentionally omitted <==**

We are going to show that _ρ(X, Y )_ falls between −1 and +1, with _ρ_ taking on the values ±1, if and only if there is a linear relation _Y_ = _aX_ + _b_ between _X_ and _Y_ with probability 1. ( _ρ_ is +1 if _a_ is positive and −1 if _a_ is negative.) Thus, | _ρ_ | measures how close the points _(X, Y )_ fall to a straight line in the plane. If _ρ_ is 0, then _X_ and _Y_ are said to be _uncorrelated_ , which means that there is no association around a line between _X_ and _Y_ . We say that _ρ(X, Y ) measures the strength of the linear association between X and Y_ . 

To prove the previous statements, we first present a general theorem about expectations. 

**Theorem 5.4.4 (Schwarz Inequality).** _For any random variables X and Y such that the expectations below exist,_ 

**==> picture [223 x 12] intentionally omitted <==**

_Furthermore, the two sides are equal if and only if P(aX_ + _bY_ = 0 _)_ = 1 _for some constants a and b, not both_ 0 _._ 

_Proof._ First assume that _E(Y_[2] _) >_ 0. Then, for any real number _λ_ , 

**==> picture [295 x 12] intentionally omitted <==**

and the right-hand side is a quadratic function of _λ_ whose graph is a parabola facing upwards. The minimum occurs at 

**==> picture [194 x 24] intentionally omitted <==**

and at that point the inequality 5.143 becomes 

5.4 Covariance and Correlation 159 

**==> picture [275 x 56] intentionally omitted <==**

which is equivalent to the inequality 5.142. 

In the case _E(Y_[2] _)_ = 0, by Theorem 5.2.1, P _(Y_ = 0 _)_ = 1, and then we also have that P _(XY_ = 0 _)_ = 1 and _E(XY )_ = 0. Thus, inequality 5.142 is valid with both sides equal to 0. 

To prove the second statement of the theorem, first assume that P _(aX_ + _bY_ = 0 _)_ = 1 for some constants _a_ and _b_ , not both 0. If _a_ = 0, then this condition reduces to P _(Y_ = 0 _)_ = 1, which we have just discussed. If _a_ ̸= 0, then, by Theorem 5.2.1, _E((aX_ + _bY )_[2] _)_ = 0, and so 

**==> picture [251 x 12] intentionally omitted <==**

or, equivalently, 

**==> picture [253 x 27] intentionally omitted <==**

Now, this is a quadratic equation for _b/a_ and we know that it has a single solution. (If it had two solutions, then both _X_ and _Y_ would have to be 0 with probability 1: a trivial case.) Thus its discriminant must be zero, that is, we must have 

**==> picture [239 x 12] intentionally omitted <==**

which reduces to 

**==> picture [224 x 12] intentionally omitted <==**

If we assume Equation 5.149, then the last argument can be traced backwards and we can conclude that P _(aX_ + _bY_ = 0 _)_ = 1 must hold for some constants _a_ and _b_ , not both 0. ■ 

If we apply Theorem 5.4.4 to _(X_ − _µX )/σX_ and _(Y_ − _µY )/σY_ in place of _X_ and _Y_ , we obtain the following relation for the correlation coefficient: 

**Corollary 5.4.1.** _For any random variables X and Y such that ρ(X, Y ) exists,_ 

**==> picture [208 x 10] intentionally omitted <==**

_Furthermore, ρ(X, Y )_ = ±1 _if and only if P(Y_ = _aX_ + _b)_ = 1 _for some constants a_ ̸= 0 _and b, with_ sign _(ρ(X, Y ))_ = sign _(a)._ 

Thus, the correlation coefficient gives a numerical value for the strength of the _linear association_ between _X_ and _Y_ , that is, the closer _ρ_ is to ±1, the closer the random points _(X, Y )_ bunch around a straight line, and vice versa. Note that the 

160 5 Expectation, Variance, Moments 

line cannot be vertical or horizontal, because then _ρ_ would not exist. The correlation coefficient conveys no useful information if the points bunch around any curve other than a straight line. For example, if _(X, Y )_ is uniform on a circle, then _ρ_ is zero, even though the points are on a curve. 

**Table 5.1.** 

|Student|_X_|_Y_|_X_2|_Y_ 2|_XY_|
|---|---|---|---|---|---|
|_A_|40|50|1600|2500|2000|
|_B_|60|55|3600|3025|3300|
|_C_|80|75|6400|5625|6000|
|_D_|90|80|8100|6400|7200|
|_E_|80|90|6400|8100|7200|
|Ave.|70|70|5220|5130|5140|



_Example 5.4.3 (Correlation Between Two Exams)._ Suppose five students take two exams. Let _X_ and _Y_ denote the grades of a randomly selected student, as given in the _X_ and _Y_ columns of Table 5.1. The rest of the table is included for the computation of _ρ_ . 

Hence _µX_ = _µY_ = 70, _σX_ = √5220 − 70[2] ≈ 17 _._ 889, _σY_ = ~~√~~ 5130 − 70[2] ≈ 15 _._ 166, and _ρ_ ≈ [ _(_ 5140 − 70[2] _)/(_ 17 _._ 889 · 15 _._ 166 _)_ ] ≈ 0 _._ 88. 

The grades of each student are shown below as points in a so-called _scatter plot_ , together with the line of best fit in the least squares sense, or briefly, _the least squares line_ or _regression line_ , given by _y_ = 70 + _(_ 3 _/_ 4 _)(x_ − 70 _)_ . (The general formula will be given below in Theorem 5.4.5, and regression will be discussed in a later chapter.) It should not be surprising that the points bunch around a straight line, because we would expect good students to do well on both exams, bad students to do poorly, and mediocre students to be in the middle, both times. On the other hand, the points do not need to fall exactly on a line, since there is usually some randomness in the scores; people do not always perform at the same level. Furthermore, the slope of the line does not have to be 1, because the two exams may differ in difficulty. 

The value 0.88 for _ρ_ shows that the points are fairly close to a line (see Fig. 5.3). If _ρ_ were 1, then they would all fall on a line, and if _ρ_ were 0, then the points would seem to bunch the same way around any line through their center of gravity, with no preferred direction. 

_Example 5.4.4 (Correlation of (X, Y ) Uniform on a Triangle)._ Let _(X, Y )_ be uniform on the triangle _D_ = { _(x, y)_ : 0 ≤ _x_ ≤ _y_ ≤ 1} as in Example 5.4.1. Then 

**==> picture [264 x 25] intentionally omitted <==**

**==> picture [263 x 25] intentionally omitted <==**

5.4 Covariance and Correlation 161 

**==> picture [145 x 142] intentionally omitted <==**

**Fig. 5.3.** Scatter plot for the exam scores with the least squares line superimposed. 

**==> picture [299 x 27] intentionally omitted <==**

Thus, 

**==> picture [244 x 24] intentionally omitted <==**

This result shows that the points of the triangle _D_ are rather loosely grouped around a line, as can also be seen in Figure 5.4. However, this line is not unique: the line joining the origin and the centroid would do just as well as the one shown. ♦ 

In addition to being a measure of the linear association between two random variables, the correlation coefficient is also a determining factor in the slope of the 

**==> picture [139 x 131] intentionally omitted <==**

**Fig. 5.4.** The triangle _D_ with the least squares line and the point of averages drawn in. 

162 5 Expectation, Variance, Moments 

least squares line (which we give here for the special case of a finite number of equiprobable points): 

**Theorem 5.4.5 (Least Squares Line).** _Let (X, Y ) be a random point with m possible values (xi , yi ), each having probability_ 1 _/m. The line y_ = _ax_ + _b, such that the sum of the squared vertical distances_ 

**==> picture [226 x 27] intentionally omitted <==**

_from the points to it is minimum, is given by the equation_ 

**==> picture [221 x 21] intentionally omitted <==**

_or, equivalently, in standardized form by_ 

**==> picture [211 x 21] intentionally omitted <==**

The proof is left as Exercise 5.4.6. 

## **Exercises** 

**Exercise 5.4.1.** Prove that 

**==> picture [264 x 10] intentionally omitted <==**

whenever each term exists. 

**Exercise 5.4.2.** Let _(X, Y )_ be uniform on the triangle _D_ = { _(x, y)_ : 0 _< x,_ 0 _< y, x_ + _y <_ 1}. Compute Cov _(X, Y )_ and _ρ(X, Y )_ . 

**Exercise 5.4.3.** Let _X_ and _Y_ have the same distribution and let _U_ = _X_ + _Y_ and _V_ = _X_ − _Y_ . 

1. Show that Cov _(U, V )_ = 0, assuming that each variance and covariance exists. 

2. Show that if _X_ and _Y_ denote the outcomes of throwing two dice, then _U_ and _V_ are not independent, although Cov _(U, V )_ = 0 by Part 1. 

**Exercise 5.4.4.** Let _(X, Y )_ be uniform on the half disc _D_ = { _(x, y)_ : 0 _< y, x_[2] + _y_[2] _<_ 1}. Compute Cov _(X, Y )_ and _ρ(X, Y )_ . 

**Exercise 5.4.5.** Let _X_ and _Y_ be discrete random variables with joint probabilities P _(X_ = _xi , Y_ = _y j )_ = _pi j_ for _i_ = 1 _,_ 2 _, . . . , m_ and _j_ = 1 _,_ 2 _, . . . , n_ . Also using _pi_ for P _(X_ = _xi )_ and _q j_ for P _(Y_ = _y j )_ , write a formula for 

1. Cov _(X, Y )_ and, 

2. _ρ(X, Y )_ . 

5.5 Conditional Expectation 163 

**Exercise 5.4.6.** Prove Theorem 5.4.5. ( _Hint:_ Set the partial derivatives of _f (a, b)_ in Equation 5.155 equal to zero and solve for _a_ and _b_ .) 

**Exercise 5.4.7.** Let _X_ and _Y_ be random variables such that _ρ(X, Y )_ exists and let _U_ = _aX_ + _b_ and _V_ = _cY_ + _d_ with _a_ ̸= 0 _, b, c_ ̸= 0 _, d_ constants. Show that _ρ(U, V )_ = sign _(ac)ρ(X, Y )_ . 

**Exercise 5.4.8.** Let _X_ and _Y_ be random variables such that Var _(X )_ , Var _(Y )_ and Cov _(X, Y )_ exist, and let _U_ = _aX_ + _bY_ and _V_ = _cX_ + _dY_ with _a, b, c, d_ constants. Find an expression for Cov _(U, V )_ in terms of _a, b, c, d_ , Var _(X )_ , _Var (Y )_ and Cov _(X, Y )_ . 

**Exercise 5.4.9.** Let _X_ and _Y_ be random variables such that Var _(X )_ = 4, Var _(Y )_ = 1 and _ρ(X, Y )_ = 1 _/_ 2. Find Var _(X_ − 3 _Y )_ . 

**Exercise 5.4.10.** Suppose in Example 5.4.3 the first exam score of student _E_ is changed from 80 to 90. 

1. Recompute _ρ(X, Y )_ with this change. 

2. Find the equation of the new least squares line. 

3. Draw the scatter plot, together with the new line. 

## **5.5 Conditional Expectation** 

In many applications, we need to consider expected values under given conditions. We define such expected values much as we defined unconditional ones; we just replace the unconditional distributions in the earlier definitions with conditional distributions: 

**Definition 5.5.1 (Conditional Expectation).** Let _A_ be any event with P _(A)_ ̸= 0 and _X_ any discrete random variable. Then we define the conditional expectation of _X_ under the condition _A_ by 

**==> picture [230 x 24] intentionally omitted <==**

Let _A_ be any event with P _(A)_ ̸= 0 and _X_ any continuous random variable such that _f X_ | _A_ exists. Then we define the conditional expectation of _X_ under the condition _A_ by 

**==> picture [225 x 25] intentionally omitted <==**

If _X_ is discrete and _Y_ any random variable such that _f X_ | _Y_ exists, then the conditional expectation of _X_ given _Y_ = _y_ is defined by 

**==> picture [238 x 24] intentionally omitted <==**

164 5 Expectation, Variance, Moments 

If _X_ is continuous and _Y_ any random variable such that _f X_ | _Y_ exists, then the conditional expectation of _X_ given _Y_ = _y_ is defined by 

**==> picture [229 x 24] intentionally omitted <==**

All the theorems for unconditional expectations remain valid for conditional expectations as well, because the definitions are essentially the same, just that the unconditional _f_ ’s are replaced by conditional ones. The latter are still probability functions or densities and so this change does not affect the proofs. In particular, conditional expectations of functions _g(X )_ can be computed for discrete _X_ as 

**==> picture [252 x 24] intentionally omitted <==**

and for continuous _X_ as 

**==> picture [243 x 24] intentionally omitted <==**

Also, 

**==> picture [224 x 11] intentionally omitted <==**

and 

**==> picture [241 x 11] intentionally omitted <==**

Note that, whether _X_ is discrete or continuous, _E y(X )_ is a function of _y_ , say _g(y)_ . If we replace _y_ here by the random variable _Y_ , we get a new random variable _g(Y )_ = _EY (X )_ . The next theorem says that the expected value of this new random variable is _E(X )_ . In other words, we can obtain the expected value of _X_ in two steps: first, averaging _X_ under some given conditions, and then averaging over the conditions with the appropriate weights. This procedure is analogous to the one in the theorem of total probability, in which we computed the probability (rather than the average) of an event _A_ under certain conditions and then averaged over the conditions with the appropriate weights. 

**Theorem 5.5.1 (Theorem of Total Expectation).** _If all expectations below exist, then_ 

**==> picture [209 x 10] intentionally omitted <==**

_Proof._ We give the proof for the continuous case only. By Definition 5.5.1, 

**==> picture [271 x 24] intentionally omitted <==**

5.5 Conditional Expectation 

165 

Also, by Theorem 5.1.3, 

**==> picture [239 x 25] intentionally omitted <==**

Thus, 

**==> picture [267 x 99] intentionally omitted <==**

_Example 5.5.1 (Sum and Absolute Difference of Two Dice)._ In Table 4.8 we displayed _fU_ | _V (u, v)_ for the random variables _U_ = _X_ + _Y_ and _V_ = | _X_ − _Y_ |, where _X_ and _Y_ were the numbers obtained with rolling two dice. Hence, for _v_ = 0 we get 

**==> picture [307 x 22] intentionally omitted <==**

Similarly, _Ev(U )_ = 7 for all other values of _v_ as well, and so, using the marginal probabilities _fV (v)_ , we obtain 

**==> picture [329 x 33] intentionally omitted <==**

This is indeed the same value that we would obtain directly from the marginal probabilities _fU (u)_ or from _E(U )_ = _E(X )_ + _E(Y )_ = 2 · 3 _._ 5. 

Going the other way, from Table 4.9, we have, for instance, for _u_ = 4 

**==> picture [225 x 22] intentionally omitted <==**

The whole function _Eu(V )_ is given by Table 5.2. 

**Table 5.2.** 

|_u_|2|3|4|5|6|7|8|9|10|11|12|
|---|---|---|---|---|---|---|---|---|---|---|---|
|_Eu(V )_|0|1|4/3|2|12/5|3|12/5|2|4/3|1|0|



166 5 Expectation, Variance, Moments 

Thus 

**==> picture [81 x 10] intentionally omitted <==**

**==> picture [304 x 47] intentionally omitted <==**

As required by the theorem, the direct computation of _E(V )_ from _fV (v)_ gives the same result: 

**==> picture [319 x 22] intentionally omitted <==**

_Example 5.5.2 (Conditional Expectation for (X, Y ) Uniform on Unit Disc)._ Let _(X, Y )_ be uniform on the unit disc _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1} as in Example 4.6.2. Then 

**==> picture [305 x 59] intentionally omitted <==**

just as we would expect by symmetry. 

**==> picture [8 x 9] intentionally omitted <==**

Let us modify the last example in order to avoid the trivial outcome: 

_Example 5.5.3 (Conditional Expectation for (X, Y ) Uniform on Half Disc)._ Let _(X, Y )_ be uniform on the right-half disc _D_ = { _(x, y)_ : _x_[2] + _y_[2] _<_ 1 _,_ 0 _< x_ }. Then 

**==> picture [318 x 59] intentionally omitted <==**

and 

**==> picture [256 x 98] intentionally omitted <==**

5.5 Conditional Expectation 167 

Before we state the next theorem, we present a lemma: 

**Lemma 5.5.1.** _For any random variables X and Y and any functions g(X ) and h(Y ) such that EY (g(X )) exists,_ 

**==> picture [237 x 10] intentionally omitted <==**

_Proof._ We give the proof for the continuous case only. By definition, 

**==> picture [313 x 52] intentionally omitted <==**

If we replace _y_ by _Y_ , we get the statement of the lemma. ■ 

The next theorem answers the following question: Suppose that, for given random variables _X_ and _Y_ , we want to find a function _p(Y )_ that is as close as possible to _X_ . If we observe _Y_ = _y_ , then _p(y)_ may be considered to be a prediction of the corresponding value _x_ of _X_ . Thus we ask: What is the best prediction _p(Y )_ of _X,_ given _Y_ ? “Best” is defined in the least squares sense, that is, in terms of minimizing the expected value of the squared difference of _X_ and _p(Y )_ . The answer is a generalization of the result of Theorem 5.2.5, that the mean of squared deviations is minimum if the deviations are taken from the mean, i.e., that _E(X )_ is the best prediction in the least squares sense for _X_ . (For example, if we toss a coin a hundred times, the best prediction for the number of heads is fifty. On the other hand, if we toss only once, then _E(X )_ = 1 _/_ 2 is not much of a prediction but, still, that is the best we can do.) 

**Theorem 5.5.2 (Best Prediction of** _X_ **, Given** _Y_ **).** _For given random variables X and Y and all functions p(Y ), the mean squared difference E(_ [ _X_ − _p(Y )_ ][2] _), if it exists, is minimized by the function p(Y )_ = _EY (X )._ 

_Proof._ 

**==> picture [301 x 44] intentionally omitted <==**

By 5.5.1, the last term can be reformulated as 

**==> picture [330 x 22] intentionally omitted <==**

On the right-hand side, we can apply the lemma, with _X_ − _EY (X )_ = _g(X )_ and _EY (X )_ − _p(Y )_ = _h(Y )_ . Thus, 

168 5 Expectation, Variance, Moments 

**==> picture [145 x 10] intentionally omitted <==**

**==> picture [156 x 10] intentionally omitted <==**

**==> picture [272 x 10] intentionally omitted <==**

since _EY (EY (X ))_ = _EY (X )_ . (The proof of this identity is left as Exercise 5.5.8.) Hence, 

**==> picture [312 x 13] intentionally omitted <==**

and, since both terms are nonnegative, the sum on the right-hand side is minimum if _p(Y )_ = _EY (X )_ . ■ 

The notion of conditional expectation can be used to define conditional variance: 

**Definition 5.5.2 (Conditional Variance).** _For given random variables X and Y, the conditional variance Vary(X ) is defined as_ 

**==> picture [232 x 13] intentionally omitted <==**

Clearly, Var _y(X )_ is a function of _y_ and so Var _Y (X )_ is a function of the random variable _Y_ and, as such, it is another random variable. However, the theorem of total expectation does not extend to conditional variances. (We leave the explanation as Exercise 5.5.13.) 

## **Exercises** 

**Exercise 5.5.1.** Prove Theorem 5.5.1 for discrete _X_ and _Y_ . 

**Exercise 5.5.2.** Roll two dice as in Example 5.5.1. Let _U_ = max _(X, Y )_ and _V_ = min _(X, Y )_ . Find _Ev(U )_ and _Eu(V )_ for each possible value of _v_ and _u,_ and verify the relations _E(EV (U ))_ = _E(U )_ and _E(EU (V ))_ = _E(V )_ . 

**Exercise 5.5.3.** Define a random variable _X_ as follows: Toss a coin and if we get _H_ , then let _X_ be uniform on the interval [0 _,_ 2], and if we get _T_ , then throw a die and let _X_ be the number obtained. Find _E(X )_ . 

**Exercise 5.5.4.** Suppose a plant has _X_ offspring in a year with P _(X_ = _x)_ = 1 _/_ 4 for _X_ = 1 _,_ 2 _,_ 3 _,_ 4 and, independently, each offspring has from one to four offspring in the next year with the same discrete uniform distribution. Let _Y_ denote the total number of offspring in the second generation. Find the values of _E X (Y )_ and compute _E(E X (Y ))_ . 

**Exercise 5.5.5.** Let _(X, Y )_ be uniform on the triangle _D_ = { _(x, y)_ : 0 _< x,_ 0 _< y, x_ + _y <_ 1}. Compute _Ex (Y ), E y(X ), E(X )_ and _E(Y )_ . 

**Exercise 5.5.6.** Let _(X, Y )_ be uniform on the triangle _D_ = { _(x, y)_ : 0 _< x < y <_ 1}. Compute _Ex (Y ), E y(X ), E(X )_ and _E(Y )_ . 

5.6 Median and Quantiles 

169 

**Exercise 5.5.7.** Let _(X, Y )_ be uniform on the open unit square _D_ = { _(x, y)_ : 0 _< x <_ 1 _,_ 0 _< y <_ 1} and _Z_ = _X_ + _Y_ as in Exercise 4.6.7. Find _Ez(X )_ and _Ex (Z )_ . 

**Exercise 5.5.8.** Prove that _EY (EY (X ))_ = _EY (X )_ if _EY (X )_ exists. 

**Exercise 5.5.9.** Let _X_ and _Y_ be continuous random variables with joint density _f (x, y)_ and let _g(x, y)_ be any integrable function. Prove that _E(EY (g(X, Y )))_ = _E(g(X, Y ))_ if _E(EY (g(X, Y )))_ exists. 

**Exercise 5.5.10.** Show that for arbitrary _X_ and _Y_ with nonzero variances, if _E y(X )_ = _c_ for all _y_ , where _c_ is a constant, then _X_ and _Y_ are uncorrelated. 

**Exercise 5.5.11.** Show that for continuous _X_ and _Y_ , if _E y(X )_ = _c_ for all _y_ , where _c_ is a constant, then _E(X )_ = _c_ and Var _(X )_ = _E(_ Var _Y (X ))_ if all quantities exist. 

**Exercise 5.5.12.** Let _X_ and _Y_ be as in Exercise 5.5.4. Find the values of Var _X (Y )_ and compute _E(_ Var _X (Y ))_ and Var _(Y )_ . 

**Exercise 5.5.13.** Explain why Var _(X )_ ̸= _E(_ Var _Y (X ))_ in general. 

**Exercise 5.5.14.** Show that for continuous _X_ and _Y_ , Var _(X )_ = _E(_ Var _Y (X ))_ + Var _(EY (X ))_ if all quantities exist. 

## **5.6 Median and Quantiles** 

The expected value of a random variable was introduced to provide a numerical value for the center of its distribution. For some random variables, however, it is preferable to use another quantity for this purpose, either because _E(X )_ does not exist or because the distribution of _X_ is very skewed and _E(X )_ does not represent the center very well. The latter case occurs, for instance, when _X_ stands for the income of a randomly selected person from a set of ten people, with nine earning twenty thousand dollars and one of them earning twenty million dollars. Saying that the average income is _E(X )_ = _(_ 1 _/_ 10 _)(_ 9 · 20 _,_ 000 + 20 _,_ 000 _,_ 000 _)_ ≈ 2 _,_ 000 _,_ 000 dollars is worthless and misleading. In such cases we use the _median_ to represent the center. Also, for some random variables _E(X )_ does not exist, but a median always does. 

We want to define the median so that half of the probability is below it and half above it. This aim, however, cannot always be achieved, and even if it can, the median may not be unique, as will be seen below. Thus, we relax the requirements somewhat and make the following definition: 

**Definition 5.6.1 (Median).** For any random variable _X_ , a median of _X_ , or of its distribution, is a number _m_ such that P _(X < m)_ ≤ 1 _/_ 2 and P _(X > m)_ ≤ 1 _/_ 2. 

Note that P _(X < m)_ or P _(X > m)_ can be less than 1 _/_ 2 only if P _(X_ = _m)_ ̸= 0 or, in other words, we have the following theorem: 

170 5 Expectation, Variance, Moments 

**Theorem 5.6.1 (A Condition for P** _**(X < m)**_ **= 1** _**/**_ **2 ).** _For m a median of a random variable X, P(X_ = _m)_ = 0 _implies that P(X < m)_ = 1 _/_ 2 _and P(X > m)_ = 1 _/_ 2 _._ 

_Proof._ Since _m_ is a median, 

**==> picture [200 x 22] intentionally omitted <==**

and 

**==> picture [201 x 22] intentionally omitted <==**

Also, since P _(X_ = _m)_ = 0, we have 

**==> picture [228 x 10] intentionally omitted <==**

Now, if we had P _(X < m) <_ 1 _/_ 2, then adding corresponding sides of this inequality and inequality 5.187 we would get P _(X < m)_ + P _(X > m) <_ 1, in contradiction to Equation 5.188. Thus, we must have P _(X < m)_ = 1 _/_ 2 and then also P _(X > m)_ = 1 _/_ 2. ■ 

Observe that for continuous random variables the condition P _(X_ = _m)_ = 0 is always true, and so is therefore the conclusion of Theorem 5.6.1, also. 

Before considering specific examples, we show that for the large class of symmetric distributions the center of symmetry is a median as well as _E(X )_ (see Theorem 5.1.1). 

**Theorem 5.6.2 (The Center of Symmetry is a Median).** _If the distribution of a random variable is symmetric about a point α, that is, the p.f. or the p.d.f. satisfies f (α_ − _x)_ = _f (α_ + _x) for all x, then α is a median of X._ 

_Proof._ We give the proof for continuous _X_ only; for discrete _X_ the proof is similar and is left as an exercise. 

If the density of _X_ satisfies _f (α_ − _x)_ = _f (α_ + _x)_ for all _x_ , then, by obvious changes of variables, 

**==> picture [271 x 81] intentionally omitted <==**

Since, for continuous _X_ , also 

**==> picture [226 x 10] intentionally omitted <==**

we obtain 

**==> picture [336 x 35] intentionally omitted <==**

5.6 Median and Quantiles 171 

_Example 5.6.1 (Median of Uniform Distributions)._ If _X_ is uniform on the interval [ _a, b_ ], then, by Theorem 5.6.2, the center _m_ = _(a_ + _b)/_ 2 is a median. Furthermore, this median is unique, because, if _c < m_ is another point, then P _(X > c) >_ 1 _/_ 2 and, if _c > m_ , then P _(X < c) >_ 1 _/_ 2. Thus, _c_ is not a median in either case according to Definition 5.6.1. ♦ 

The next example shows that even if the distribution is symmetric, the median does not need to be unique. 

_Example 5.6.2 (Median of a Distribution Uniform on Two Intervals)._ Let _X_ be uniform on the union [0 _,_ 1] ∪ [2 _,_ 3] of two intervals, that is, let 

**==> picture [115 x 43] intentionally omitted <==**

Then _f (x)_ is symmetric about _α_ = 3 _/_ 2, and so, by Theorem 5.6.2, 3 _/_ 2 is a median, but, clearly, any _m_ in [1 _,_ 2] is also a median. ♦ 

In the next example, P _(X < m)_ ̸= 1 _/_ 2. 

_Example 5.6.3 (Median of a Binomial)._ Let _X_ be binomial with parameters _n_ = 4 and _p_ = 1 _/_ 2. Then, by symmetry, _m_ = 2 is a median. But, since P _(X_ = 2 _)_ = 4 �2� _(_ 1 _/_ 2 _)_[4] = 3 _/_ 8, we have P _(X <_ 2 _)_ = P _(X >_ 2 _)_ = _(_ 1 _/_ 2 _)(_ 1 − _(_ 3 _/_ 8 _))_ = 5 _/_ 16, and so, 2 is the only median. 

_Example 5.6.4 (Median of the Exponential Distribution)._ Let _T_ be exponential with parameter _λ_ . Then P _(T < t)_ = _F(t)_ is continuous and strictly increasing on _(_ 0 _,_ ∞ _)_ , and so we can solve _F(m)_ = 1 _/_ 2, that is, by Definition 4.2.3, solve 

**==> picture [199 x 22] intentionally omitted <==**

Hence, 

**==> picture [187 x 22] intentionally omitted <==**

is the unique median. 

In physics, such a _T_ is used to represent the lifetime of a radioactive particle. In that case, _m_ is called (somewhat misleadingly) _the half-life_ of the particle, since it is the length of time in which the particle decays with probability 1 _/_ 2 or, equivalently, the length of time in which half of a very large number of such particles decay. ♦ 

An interesting property of medians is that they minimize the “mean absolute deviations” just as the expected value minimizes mean squared deviations (Exercise 5.2.5 and Theorem 5.5.2): 

172 5 Expectation, Variance, Moments 

**Theorem 5.6.3 (Medians Minimize Mean Absolute Deviations).** _For any random variable X such that the expected values below exist,_ 

**==> picture [231 x 14] intentionally omitted <==**

_for any median m of X._ 

_Proof._ We give the proof only for continuous _X_ with density _f (x)_ . 

Let _m_ be any median of _X_ and _c_ any number such that _c > m_ . (For _c < m_ the proof would require minor modifications.) Then 

**==> picture [321 x 149] intentionally omitted <==**

Now, between _m_ and _c_ we have 2 _x_ ≤ 2 _c_ and −2 _x_ ≥−2 _c_ . Adding _c_ + _m_ to both sides, we get _c_ + _m_ − 2 _x_ ≥ _c_ + _m_ − 2 _c_ = _m_ − _c_ . Thus, 

**==> picture [320 x 95] intentionally omitted <==**

Hence 

**==> picture [224 x 10] intentionally omitted <==**

for any _c_ , which shows that the minimum of _E(_ | _X_ − _c_ | _)_ occurs for _c_ = _m_ . ■ 

A useful generalization of the notion of a median is obtained by prescribing an arbitrary number _p_ ∈ _(_ 0 _,_ 1 _)_ and asking for a number _x p_ such that _F(x p)_ = P _(X_ ≤ _x p)_ = _p_ , instead of 1 _/_ 2. Unfortunately, for some distributions and certain values of _p_ this equation cannot be solved or the solution is not unique, and for those the definition below is somewhat more complicated. 

5.6 Median and Quantiles 

173 

**Definition 5.6.2 (Quantiles).** Let _X_ be a continuous random variable with _F(x)_ continuous and strictly increasing from 0 to 1 on some finite or infinite interval _I_ . Then, for any _p_ ∈ _(_ 0 _,_ 1 _)_ , the solution _x p_ of _F(x p)_ = _p_ or, in other words, _x p_ = _F_[−][1] _( p)_ is called the _p_ quantile or the 100 _p_ percentile and the function _F_[−][1] the quantile function of _X_ or of the distribution of _X_ . For general _X_ the _p_ quantile is defined as _x p_ = min{ _x_ : _F(x)_ ≥ _p_ } and we define the quantile function _F_[−][1] by _F_[−][1] _( p)_ = _x p_ for all _p_ ∈ _(_ 0 _,_ 1 _)_ . 

Quantiles or percentiles are often used to describe statistical data such as exam scores, home prices, incomes, etc. For example, a student’s score of, say, 650 on the math SAT is much better understood if it is also stated that this number is at the 78th percentile, meaning that 78% of the students who took the test scored 650 or less, or in other words, a randomly selected student’s score is 650 or less with probability 0.78. Also, some distributions in statistics, as will be seen later, are usually described in terms of their quantile function _F_[−][1] rather than in terms of _F_ or _f_ . 

Clearly, the 50th percentile is also a median. Furthermore, the 25th percentile is also called the _first quartile_ , the 50th percentile the _second quartile_ , and the 75th percentile _the third quartile_ . 

_Example 5.6.5 (Quantiles of the Uniform Distribution)._ If _X_ is uniform on the interval [ _a, b_ ], then 

**==> picture [233 x 55] intentionally omitted <==**

is continuous and strictly increasing from 0 to 1 on _(a, b)_ , and so we can solve _F(x p)_ = _p_ for any _p_ ∈ _(_ 0 _,_ 1 _)_ , i.e., solve 

**==> picture [194 x 19] intentionally omitted <==**

Hence, 

**==> picture [207 x 11] intentionally omitted <==**

is the _p_ quantile for any _p_ ∈ _(_ 0 _,_ 1 _)_ . 

_Example 5.6.6 (Quantiles of the Exponential Distribution)._ Let _T_ be exponential with parameter _λ_ . Then P _(T < t)_ = _F(t)_ is continuous and strictly increasing from 0 to 1 on _(_ 0 _,_ ∞ _)_ , and so we can solve _F(x p)_ = _p_ for any _p_ ∈ _(_ 0 _,_ 1 _)_ , i.e., solve 

**==> picture [200 x 12] intentionally omitted <==**

Hence, 

**==> picture [204 x 22] intentionally omitted <==**

is the _p_ quantile for any _p_ ∈ _(_ 0 _,_ 1 _)_ . 

174 5 Expectation, Variance, Moments 

_Example 5.6.7 (Quantiles of a Binomial)._ Let _X_ be binomial with parameters _n_ = 3 and _p_ = 1 _/_ 2. Then 

**==> picture [228 x 73] intentionally omitted <==**

In this case we must use the formula _x p_ = min{ _x_ : _F(x)_ ≥ _p_ } to find the quantiles. For example, if _p_ = 1 _/_ 4, then the 1 _/_ 4 quantile _x_ 0 _._ 25 is the lowest _x_ -value such that _F(x)_ ≥ 1 _/_ 4. As seen from Equation 5.203 _x_ 0 _._ 25 = 1, since _F(_ 1 _)_ = 1 _/_ 2, and for _x <_ 1 we have _F(x)_ = 0 or 1 _/_ 8. So _x_ = 1 is the lowest value where _F(x)_ jumps above 1 _/_ 4. Similarly, _x p_ = 1 for any _p_ ∈ _(_ 1 _/_ 8 _,_ 1 _/_ 2], and computing the _x p_ values for all _p_ ∈ _(_ 0 _,_ 1], we obtain 

**==> picture [250 x 55] intentionally omitted <==**

## **Exercises** 

**Exercise 5.6.1.** Find all medians of the discrete uniform _X_ on the set of increasingly numbered values _x_ 1 _, x_ 2 _, . . . , xn_ 

1. for odd _n_ , 

2. for even _n_ . 

**Exercise 5.6.2.** Prove Theorem 5.6.2 for discrete _X_ . 

**Exercise 5.6.3.** Is the converse of Theorem 5.6.1 true? Prove your answer. 

**Exercise 5.6.4.** Prove that, for any _X_ , a number _m_ is a median if and only if P _(X_ ≥ _m)_ ≥ 1 _/_ 2 and P _(X_ ≤ _m)_ ≥ 1 _/_ 2. 

**Exercise 5.6.5.** Prove by differentiation that, for continuous _X_ with continuous density _f (x) >_ 0 such that the expected values below exist, with _m_ the median and _c_ not a median, _E(_ | _X_ − _c_ | _) > E(_ | _X_ − _m_ | _)_ , that is, min _c E(_ | _X_ − _c_ | _)_ occurs only at the median. 

**Exercise 5.6.6.** Let _X_ be uniform on the interval _(_ 0 _,_ 1 _)_ . Find the median of 1 _/ X_ . 

**Exercise 5.6.7.** Prove that for any _X_ the 50th percentile is a median. 

5.6 Median and Quantiles 175 

**Exercise 5.6.8.** Find the quartiles of the first and second grades _X_ and _Y_ of a randomly selected student in Example 5.4.3. 

**Exercise 5.6.9.** Find and plot the quantile function for an _X_ with density 

**==> picture [237 x 37] intentionally omitted <==**

**Exercise 5.6.10.** Find and plot the quantile function for an _X_ uniform on the union [0 _,_ 1] ∪ [2 _,_ 3] as in Example 5.6.2. 

**Exercise 5.6.11.** Find and plot the quantile function for the _X_ of Example 4.2.3. 

**Exercise 5.6.12.** Find and plot the quantile function for a binomial _X_ with _n_ = 4 and _p_ = 0 _._ 3. 

**6** 

## **Some Special Distributions** 

## **6.1 Poisson Random Variables** 

Poisson random variables[1] are used to model the number of occurrences of certain events that come from a large number of independent sources, such as the number of calls to an office telephone during business hours, the number of atoms decaying in a sample of some radioactive substance, the number of visits to a web site, or the number of customers entering a store. 

**Definition 6.1.1 (Poisson Distribution).** A random variable _X_ is Poisson with parameter _λ >_ 0, if it is discrete with p.f. given by 

**==> picture [253 x 24] intentionally omitted <==**

The distribution of such an _X_ is called the Poisson distribution with parameter _λ_ . 

We can easily check that the probabilities in Equation 6.1 form a distribution: 

**==> picture [248 x 28] intentionally omitted <==**

The histogram of a typical Poisson p.f. is shown in Figure 6.1. 

Now from where does the Formula 6.1 come? It arises as the limit of the binomial distribution as _n_ →∞, while _λ_ = _np_ is kept constant, as will be shown below. This fact is the reason why the Poisson distribution is a good model for the kind of phenomena mentioned above. For instance, the number of people who may call an office, say between 1 and 2 PM, is generally a very large number _n_ , but each person calls with only a very small probability _p_ . If we assume that the calls are independent of each other, the probability that there will be _k_ calls is then given by the binomial 

> 1 Named after their discoverer Simeon D. Poisson (1781–1840), who in 1837 first introduced them to model the votes of jurors. 

178 6 Some Special Distributions 

**Fig. 6.1.** Poisson p.f. for _λ_ = 4. 

distribution. However, we generally do not know _n_ and _p_ , but we can establish the mean number _np_ of calls by observing the phone over several days. (We assume that there is no change in the calling habits of the customers.) Now, when _n_ is large ( _>_ 100), _p_ is small ( _<_ 0.01), and _λ_ = _np_ is known, then the binomial probabilities will be very close to their limit as _n_ →∞, the Poisson distribution. So, here is the theorem: 

**Theorem 6.1.1 (The Poisson Distribution as the Limit of the Binomial).** _If n_ → ∞ _and p_ → 0 _such that np_ = _λ is constant, then_ 

**==> picture [273 x 26] intentionally omitted <==**

_Proof._ 

**==> picture [327 x 147] intentionally omitted <==**

Since _np_ is the expected value of the binomial distribution, we expect _λ_ to be the expected value of the Poisson distribution. Similarly, since the variance of the binomial distribution is _npq_ = _np(_ 1 − _p)_ = _np_ − _np_[2] = _λ_ − _λp_ , and _p_ → 0 in the proof above, we expect _λ_ to equal the variance of the Poisson distribution, also. Indeed: 

6.1 Poisson Random Variables 179 

**Theorem 6.1.2 (Expectation and Variance of the Poisson Distribution).** _If X is Poisson with parameter λ, then_ 

**==> picture [211 x 10] intentionally omitted <==**

_Proof._ 

**==> picture [248 x 28] intentionally omitted <==**

If we change from the variable _k_ to _i_ = _k_ − 1, then the expression on the right becomes 

**==> picture [237 x 28] intentionally omitted <==**

To obtain the variance, we first compute _E(X (X_ − 1 _))_ : 

**==> picture [326 x 41] intentionally omitted <==**

Hence 

**==> picture [276 x 12] intentionally omitted <==**

and so 

**==> picture [203 x 12] intentionally omitted <==**

Thus 

**==> picture [269 x 12] intentionally omitted <==**

**==> picture [9 x 7] intentionally omitted <==**

**Theorem 6.1.3 (Moment Generating Function of the Poisson Distribution).** _If X is Poisson with parameter λ, then_ 

**==> picture [216 x 11] intentionally omitted <==**

_Proof._ 

**==> picture [303 x 47] intentionally omitted <==**

180 6 Some Special Distributions 

_Example 6.1.1 (Misprints on a Page)._ Suppose a page of a book contains _n_ = 1000 characters, each of which is misprinted, independently of the others, with a probability _p_ = 10[−][4] . Find the probabilities of having (a) no misprint, (b) exactly one, and (c) at least one misprint on the page, both by the binomial formula, exactly and, by the Poisson formula, approximately. 

Let _X_ denote the number of misprints. Then 

(a) by the binomial formula, 

**==> picture [303 x 25] intentionally omitted <==**

and by the Poisson approximation with _λ_ = 1000 · 10[−][4] = 0 _._ 1, 

**==> picture [242 x 23] intentionally omitted <==**

(b) By the binomial formula, 

**==> picture [306 x 25] intentionally omitted <==**

and by the Poisson approximation, 

**==> picture [245 x 23] intentionally omitted <==**

(c) By the binomial formula, 

**==> picture [286 x 10] intentionally omitted <==**

and by the Poisson approximation, 

**==> picture [285 x 9] intentionally omitted <==**

While the above approximations are interesting, they are not really necessary. Actually, even the binomial model is only an approximation, because misprints sometimes occur in clumps and may not be quite independent and their probabilities may vary. Also, not all pages have exactly 1000 characters and it is difficult to measure the probability of a character being misprinted, but relatively easy to establish the mean number of misprints per page. If we do not know _n_ and _p_ separately, but only the mean _λ_ = _np_ , then we cannot use the binomial distribution, but the Poisson distribution is still applicable. 

_Example 6.1.2 (Diners at a Restaurant)._ Suppose that a restaurant has on the average 50 diners per night. What is the probability that on a certain night 40 or fewer will show up? 

Suppose that the diners come from a large pool of potential customers, who show up independently with the same small probability for each. Then their number _X_ may be taken to be Poisson, and so 

6.1 Poisson Random Variables 181 

**==> picture [242 x 29] intentionally omitted <==**

On the other hand, if we assume that the customers come in independent pairs rather than individually, and denote the number of pairs by _Y_ , then the corresponding probability is 

**==> picture [241 x 29] intentionally omitted <==**

These numbers show that, in order to estimate the probability of a slow night, it is not enough to know how many people show up on average, but we need to know the sizes of the groups that decide, independently from one another, whether to come or not. ♦ 

An important property of Poisson r.v.’s is contained in the following theorem: 

**Theorem 6.1.4 (The Sum of Independent Poisson Variables is Poisson).** _If X_ 1 _and X_ 2 _are independent Poisson r.v.’s with parameters λ_ 1 _and λ_ 2 _, respectively, then X_ 1 + _X_ 2 _is Poisson with parameter λ_ 1 + _λ_ 2 _._ 

_Proof._ The joint distribution of _X_ 1 and _X_ 2 is given by 

**==> picture [317 x 24] intentionally omitted <==**

and so 

**==> picture [328 x 107] intentionally omitted <==**

In most applications, we are interested not just in one Poisson r.v. but in a whole family of Poisson r.v.’s. For instance, in the previous examples we may ask for the probabilities of the number of misprints on several pages and for the probabilities of the number of diners in a week or a month. 

In general, a family of random variables _X (t)_ depending on a parameter _t_ is called a _stochastic_ or _random process_ . The parameter _t_ is time in most applications, but not always, as in the generalization of Example 6.1.1 it would stand for the number of pages. Here we are concerned with the particular stochastic process called the Poisson process: 

182 6 Some Special Distributions 

**Definition 6.1.2 (Poisson Process).** A family of random variables _X (t)_ depending on a parameter _t_ is called a Poisson process with rate _λ_ , for any _λ >_ 0, if _X (t)_ , the number of occurrences of some kind in any interval of length _t_ , has a Poisson distribution with parameter _λt_ for any _t >_ 0, that is, 

**==> picture [308 x 24] intentionally omitted <==**

and the numbers of occurrences in nonoverlapping time intervals are independent of each other. 

_Example 6.1.3 (Misprints on Several Pages)._ Suppose the pages of a book contain misprinted characters, independently of each other, with a rate of _λ_ = 0 _._ 1 misprints per page. Assume that the numbers _X (t)_ of misprints on any _t_ pages constitute a Poisson process. Find the probabilities of having (a) no misprint on the first three pages, (b) at least two misprints on the first two pages, and (c) at least two misprints on the first two pages, if we know that there is at least one misprint on the first page. 

(a) In this case _t_ = 3 and _λt_ = 0 _._ 3. Thus, 

**==> picture [238 x 24] intentionally omitted <==**

(b) Now _t_ = 2 and _λt_ = 0 _._ 2, and so 

**==> picture [284 x 45] intentionally omitted <==**

(c) Let _X_ 1 denote the number of misprints on the first page and _X_ 2 the number of misprints on the second page. Then _X_ 1 and _X_ 2 are both independent and Poisson with parameter 0.1, and _X (_ 2 _)_ = _X_ 1 + _X_ 2. Hence, 

**==> picture [321 x 77] intentionally omitted <==**

**==> picture [8 x 9] intentionally omitted <==**

Poisson processes have three important properties given in the theorems below. The first of these is an immediate consequence of Definition 6.1.2 and Theorem 6.1.4, and says that the number of occurrences in an interval depends only on the length of the interval, and not on where the interval begins. This property is called stationarity. 

6.1 Poisson Random Variables 183 

**Theorem 6.1.5 (Poisson Processes are Stationary).** _For any s, t >_ 0 _,_ 

**==> picture [219 x 10] intentionally omitted <==**

The next theorem expresses the independence assumption of Definition 6.1.2 with conditional probabilities. It says that the process is “memoryless,” that is, the probability of _k_ occurrences in an interval is the same regardless of how many went before. 

**Theorem 6.1.6 (Poisson Processes are Memoryless).** _For any s, t >_ 0 _and i, k_ = 0 _,_ 1 _, . . . ,_ 

**==> picture [264 x 10] intentionally omitted <==**

_Proof._ For any _s, t >_ 0 and _i, k_ = 0 _,_ 1 _, . . ._ , 

**==> picture [308 x 133] intentionally omitted <==**

The next theorem shows that in a Poisson process, the “waiting time” for an occurrence and the “interarrival time,” (the time between any two consecutive occurrences) both have the same exponential distribution with parameter _λ_ . (In this context, it is customary to regard the parameter _t_ to be time and the occurrences to be arrivals.) 

## **Theorem 6.1.7 (Waiting Time and Interarrival Time in Poisson Processes).** 

1. _Let s_ ≥ 0 _be any instant and let T >_ 0 _denote the length of time we have to wait for the the first arrival after s, that is, let this arrival occur at the instant s_ + _T . Then T is an exponential random variable with parameter λ._ 

2. _Assume that an arrival occurs at an instant s_ ≥ 0 _and let T_ ≥ 0 _denote the time between this arrival and the next one, that is, let the next arrival occur at the instant s_ + _T . Then T is an exponential random variable with parameter λ._ 

- _Proof._ 1. Clearly, for any _t >_ 0, the waiting time _T_ is ≤ _t_ , if and only if there is at least one arrival in the time interval _(s, s_ + _t_ ]. Thus, 

   - P _(T_ ≤ _t)_ = P _(X (s_ + _t)_ − _X (s) >_ 0 _)_ = P _(X (t) >_ 0 _)_ = 1 − _e_[−] _[λ][t] ,_ (6.30) 

184 6 Some Special Distributions 

which, together with P _(T_ ≤ _t)_ = 0 for _t_ ≤ 0, shows that _T_ has the distribution function of an exponential random variable with parameter _λ_ . 

2. Instead of assuming that an arrival occurs at the instant _s_ , we assume that it occurs in the time interval [ _s_ − _�s, s_ ] and let _�s_ → 0. Then, similarly to the first part, for any _t >_ 0, 

**==> picture [305 x 31] intentionally omitted <==**

and P _(T_ ≤ _t)_ = 0 for _t_ ≤ 0. Thus _T_ , too, has the distribution function of an exponential random variable with parameter _λ_ . ■ 

Theorem 6.1.7 has, by Example 5.1.4, the following corollary: 

**Corollary 6.1.1.** _If in a Poisson process the arrival rate, that is, the mean number of arrivals per unit time, is λ, then the mean interarrival time is_ 1 _/λ._ 

The converse of Theorem 6.1.7 is also true, that is, if we have a stream of random arrivals such that the waiting time for the first one and the successive interarrival times are independent exponential random variables with parameter _λ_ , then the number of arrivals _X (t)_ , during time intervals of length _t_ , form a Poisson process with rate _λ_ . We omit the proof. 

## **Exercises** 

In all the exercises below, assume a Poisson model. 

**Exercise 6.1.1.** Customers enter a store at a mean rate of 1 per minute. Find the probabilities that: 

1. more than one will enter in the first minute, 

2. more than two will enter in the first two minutes, 

3. more than one will enter in each of the first two minutes, 

4. two will enter in the first minute and two in the second minute if four have 

**Exercise 6.1.2.** A textile plant turns out cloth that has 1 defect per 20 square yards. Assume that 2 square yards of this material are in a pair of pants and 3 square yards in a coat. 

1. About what percentage of the pants will be defective? 

2. About what percentage of the coats will be defective? 

3. Explain the cause of the difference between the two preceding results. 

6.2 Normal Random Variables 185 

**Exercise 6.1.3.** In each gram of a certain radioactive substance two atoms will decay on average per minute. Find the probabilities that: 

1. in one gram more than two atoms will decay in one minute, 

2. in two grams more than four atoms will decay in one minute, 

3. in one gram more than four atoms will decay in one minute, 

4. in one gram the time between two consecutive decays is more than a minute, 

5. in two grams the time between two consecutive decays is more than half a minute. 

**Exercise 6.1.4.** In a certain city there are 12 murders on average per year. Assume that they are equally likely at any time and independent of each other, and approximate the length of each month as 1/12 of a year. Find the probabilities that: 

1. there will be no murders in January and February, 

2. there will be none in exactly two, not necessarily consecutive, months of the year, 

3. there will be none in at most two, not necessarily consecutive, months of the year, 

4. there will be none in February if there was none in January. 

**Exercise 6.1.5.** Show that in a Poisson process with rate _λ_ , the probability of an even number of arrivals in any interval of length _t_ is _(_ 1 + _e_[−][2] _[λ][t] )/_ 2 and of an odd number of arrivals is _(_ 1 − _e_[−][2] _[λ][t] )/_ 2. _Hint:_ First find P(even _)_ − P(odd). 

**Exercise 6.1.6.** Suppose that a Poisson stream _X (t)_ of arrivals with rate _λ_ is split into two streams _A_ and _B_ , so that each arrival goes to stream _A_ with probability _p_ and to stream _B_ with probability _q_ = 1− _p_ , independently of one another. Prove that the new streams are also Poisson processes, with rates _pλ_ and _qλ_ , respectively. _Hint:_ First find a formula for the joint probability P _(X A(t)_ = _m, X B(t)_ = _n)_ in terms of the original Poisson process _X (t)_ and the binomial p.f. 

**Exercise 6.1.7.** Show that in a Poisson process, any two distinct interarrival times are independent of each other. 

**Exercise 6.1.8.** Show that for a Poisson r.v. _X_ with parameter _λ_ , max _k_ P _(X_ = _k)_ occurs exactly at _λ_ − 1 and at _λ_ if _λ_ is an integer, and only at [ _λ_ ] otherwise. (Here [ _λ_ ] denotes the greatest integer ≤ _λ_ .) _Hint:_ First show that P _(X_ = _k)_ = _(λ/k)_ P _(X_ = _k_ − 1 _)_ for any _k >_ 0. 

## **6.2 Normal Random Variables** 

**Definition 6.2.1 (Normal Distribution).** A random variable _X_ is normal or normally distributed with parameters _µ_ and _σ_[2] , (abbreviated _N (µ, σ_[2] _)_ ), if it is continuous with p.d.f. 

186 6 Some Special Distributions 

**==> picture [274 x 25] intentionally omitted <==**

The distribution of such an _X_ is called the normal distribution with parameters _µ_ and _σ_[2] and the above p.d.f. is called the normal density function with parameters _µ_ and _σ_[2] . 

The graph of such a function, for arbitrarily fixed _µ_ and _σ_[2] , is shown in Figure 6.2. It is symmetric about _x_ = _µ_ , and its inflection points are at _x_ = _µ_ ± _σ_ . 

**==> picture [232 x 111] intentionally omitted <==**

**Fig. 6.2.** The p.d.f. of a typical normal distribution. 

This distribution was discovered by Abraham de Moivre around 1730 as the limiting distribution of the (suitably scaled) binomial distribution as _n_ →∞. Nevertheless it used to be referred to as the Gaussian distribution, because many people learned about it from the much later works of Gauss. The name “normal” comes from the fact that it occurs in so many applications that, with some exaggeration, it may seem abnormal if we encounter any other distribution. The reason for its frequent occurrence is the so-called central limit theorem (Section 6.3), which says, roughly speaking, that under very general conditions, the sum and the average of _n_ arbitrary independent random variables are asymptotically normal for large _n_ . Thus, any physical quantity that arises as the sum of a large number of independent random influences will have an approximately normal distribution. For instance the height and the weight of a more or less homogeneous population are approximately normally distributed. Other examples of normal random variables are: the _x_ -coordinates of shots aimed at a target, the repeated measurements of almost any kind of laboratory data, the blood pressure and the temperature of people, the scores on the SAT, and so on. 

We will list several properties of the normal distribution as theorems, beginning with one that shows that Definition 6.2.1 does indeed define a probability density. 

## **Theorem 6.2.1.** 

**==> picture [234 x 24] intentionally omitted <==**

6.2 Normal Random Variables 187 

_Proof._ This p.d.f. is one of those functions whose indefinite integral cannot be expressed in terms of common elementary functions, but the definite integral above can be evaluated by a special trick: First, we substitute _x_ = _(t_ − _µ) /σ_ . Then the integral becomes 

**==> picture [220 x 25] intentionally omitted <==**

Now, we write _y_ as the variable of integration and multiply the two forms of _I_ , obtaining 

**==> picture [333 x 36] intentionally omitted <==**

Changing to polar coordinates, we get 

**==> picture [333 x 37] intentionally omitted <==**

Substituting _u_ = _r_[2] _/_ 2, _du_ = _rdr_ yields 

**==> picture [237 x 40] intentionally omitted <==**

and so, since _I_ is nonnegative (why?), _I_ = 1. 

**Theorem 6.2.2.** _If X is N (µ, σ_[2] _), then_ 

**==> picture [191 x 9] intentionally omitted <==**

_Proof._ The p.d.f. in Definition 6.2.1 is symmetric about _x_ = _µ_ , and so Theorem 5.1.1 yields Equation 6.38. ■ 

**Theorem 6.2.3.** _If X is N (µ, σ_[2] _), then_ 

**==> picture [196 x 12] intentionally omitted <==**

_Proof._ By definition, 

**==> picture [310 x 25] intentionally omitted <==**

Substituting _u_ = _(x_ − _µ)/σ_ and integrating by parts, we get 

**==> picture [333 x 71] intentionally omitted <==**

188 6 Some Special Distributions 

**Theorem 6.2.4 (A Linear Function of a Normal Random Variable is Normal).** _If X is N (µ, σ_[2] _), then, for any constants a_ ̸= 0 _and b, Y_ = _aX_ + _b is normal with E(Y )_ = _aµ_ + _b and_ Var _(Y )_ = _(aσ)_[2] _._ 

_Proof._ Assume _a >_ 0. (The proof of the opposite case is left as an exercise.) Then the d.f. of _Y_ can be computed as 

**==> picture [286 x 55] intentionally omitted <==**

and so the chain rule and the fundamental theorem of calculus give its p.d.f. as 

**==> picture [291 x 53] intentionally omitted <==**

A comparison with Definition 6.2.1 shows that this function is the p.d.f. of a normal r.v. with _aµ_ + _b_ in place of _µ_ and _(aσ)_[2] in place of _σ_[2] . 

**Corollary 6.2.1.** _If X is N (µ, σ_[2] _), then Z_ = _(X_ − _µ)/σ is N (_ 0 _,_ 1 _)._ 

_Proof._ Apply Theorem 6.2.4 with _a_ = 1 _/σ_ and _b_ = − _µ/σ_ . ■ 

**Definition 6.2.2.** The distribution _N (_ 0 _,_ 1 _)_ is called the standard normal distribution, and its p.d.f. and d.f. are denoted by _ϕ_ and _�_ , respectively, that is, 

**==> picture [259 x 25] intentionally omitted <==**

and 

**==> picture [275 x 24] intentionally omitted <==**

**Corollary 6.2.2.** _If X is N (µ, σ_[2] _), then FX (x)_ = _�((x_ − _µ)/σ). Proof._ 

**==> picture [334 x 42] intentionally omitted <==**

6.2 Normal Random Variables 189 

**==> picture [284 x 123] intentionally omitted <==**

**Fig. 6.3.** The area of any left tail of _ϕ_ equals the area of the corresponding right tail, that is, _�(_ − _z)_ = 1 − _�(z)_ . 

As mentioned before, the p.d.f. of a normal r.v. cannot be integrated in terms of the common elementary functions, and therefore the probabilities of _X_ falling in various intervals are obtained from tables or by computer. Now, it would be overwhelming to construct tables for all _µ_ and _σ_ values required in applications, but Corollary 6.2.1 makes this unnecessary. It enables us to compute the probabilities for any _N (µ, σ_[2] _)_ r.v. _X_ from the single table of the standard normal distribution function, which is given (with minor variations) in most probability or statistics books, including this one. The next examples illustrate the procedure. 

_Example 6.2.1 (Height Distribution of Men)._ Assume that the height _X_ , in inches, of a randomly selected man in a certain population is normally distributed[2] with _µ_ = 69 and _σ_ = 2 _._ 6. Find 

1. P _(X <_ 72 _)_ , 2. P _(X >_ 72 _)_ , 3. P _(X <_ 66 _)_ , 4. P _(_ | _X_ − _µ_ | _<_ 3 _)_ . 

In each case, we transform the inequalities so that _X_ will be standardized and use the _�_ -table to find the required probabilities. However, the table gives _�(z)_ only for _z_ ≥ 0, and for _z <_ 0 we need to make use of the symmetry of the normal distribution. This implies that, for any _z_ , P _(Z <_ − _z)_ = _P(Z > z)_ . (See Figure 6.3.) Thus, 

1. P _(X <_ 72 _)_ = P _((X_ − _µ)/σ < (_ 72 − 69 _)/_ 2 _._ 6 _)_ ≈ P _(Z <_ 1 _._ 15 _)_ = _�(_ 1 _._ 15 _)_ ≈ 0 _._ 875. 

> 2 Any such assumption is always just an approximation that is usually valid within only three or four standard deviations from the mean. But that is the range where almost all of the probability of the normal distribution falls, and although theoretically the tails of the normal distribution are infinite, _ϕ(z)_ is so small for | _z_ | _>_ 4, that as a practical matter we can ignore the fact that it gives nonzero probabilities to impossible events such as people having negative heights or heights over ten feet. 

190 6 Some Special Distributions 

2. P _(X >_ 72 _)_ = P _((X_ − _µ)/σ > (_ 72 − 69 _)/_ 2 _._ 6 _)_ ≈ P _(Z >_ 1 _._ 15 _)_ = 1− P _(Z_ ≤ 1 _._ 15 _)_ = 1 − _�(_ 1 _._ 15 _)_ ≈ 1 − 0 _._ 875 = 0 _._ 125. 

3. P _(X <_ 66 _)_ = P _((X_ − _µ)/σ < (_ 66 − 69 _)/_ 2 _._ 6 _)_ ≈ P _(Z <_ −1 _._ 15 _)_ = P _(Z >_ 1 _._ 15 _)_ = 0 _._ 125. 

4. P _(_ | _X_ − _µ_ | _<_ 3 _)_ = P _(_ | _(X_ − _µ)/σ_ | _<_ 3 _/_ 2 _._ 6 _)_ ≈ P _(_ | _Z_ | _<_ 1 _._ 15 _)_ = 1 − [P _(Z <_ −1 _._ 15 _)_ + P _(Z >_ 1 _._ 15 _)_ ] = 2 _�(_ 1 _._ 15 _)_ − 1 ≈ 0 _._ 75. 

_Example 6.2.2 (Percentiles of Normal Test Scores)._ Assume that the math scores on the SAT at a certain school were normally distributed with _µ_ = 560 and _σ_ = 50. Find the quartiles and the 90th percentile of this distribution. 

For the third quartile, we have to find the score _x_ for which P _(X < x)_ = 0 _._ 75 or, equivalently, P _((X_ − _µ)/σ < (x_ − 560 _)/_ 50 _)_ = 0 _._ 75. The quantity _z_ = _(x_ − 560 _)/_ 50 is called the _z-score_ or the value of _x in standard units_ , and, by Corollary 6.2.1, we thus first need to find the _z_ -score for which _�(z)_ = 0 _._ 75, or _z_ = _�_[−][1] _(_ 0 _._ 75 _)_ . In the body of the _�_ -table, look for 0.75 and for the corresponding _z_ -value find 0.675. Solving _z_ = _(x_ − 560 _)/_ 50 for _x_ , we obtain _x_ = 50 _z_ + 560 = 50 · 0 _._ 675 + 560 ≈ 594. Hence 75% of the SAT scores were under 594. 

For the first quartile, we have to find the score _x_ for which P _(X < x)_ = 0 _._ 25 or, equivalently, _�(z)_ = 0 _._ 25. However, no _p_ = _�(z)_ value less than 0.5 is listed in the table. The corresponding _z_ would be negative, and instead of finding _z_ we use the symmetry of _ϕ_ to find | _z_ | for the corresponding right tail that has area 0.25. Thus _�(z)_ = 0 _._ 25 is equivalent to 1 − _�(_ | _z_ | _)_ = 0 _._ 25 or _�(_ | _z_ | _)_ = 0 _._ 75, and the table gives | _z_ | = 0 _._ 675. Hence _z_ = −0 _._ 675 and _x_ = 50 _z_ + 560 = 50 · _(_ −0 _._ 675 _)_ + 560 ≈ 526. 

The 90th percentile can be computed from P _(X < x)_ = 0 _._ 90 or, equivalently, from _�(z)_ = 0 _._ 90. The table shows _z_ ≈ 1 _._ 282, and so _x_ = 50 _z_ + 560 = 50 · 1 _._ 282 + 560 ≈ 624. 

**Theorem 6.2.5 (The Moment Generating Function of the Normal Distribution).** _If X is N (µ, σ_[2] _), then_ 

**==> picture [255 x 14] intentionally omitted <==**

_Proof._ First compute the moment generating function of a standard normal r.v. _Z_ . By definition, 

**==> picture [322 x 53] intentionally omitted <==**

Now _X_ = _σ Z_ + _µ_ is _N (µ, σ_[2] _)_ , and 

**==> picture [271 x 51] intentionally omitted <==**

6.2 Normal Random Variables 191 

**Theorem 6.2.6 (Any Nonzero Linear Combination of Independent Normal Random Variables is Normal).** _Let Xi be independent and N (µi , σi_[2] _[)][ random variables] for i_ = 1 _, . . . , n, and let X_ =[�] _ai Xi with the ai arbitrary constants, not all zero. Then X is N (µ, σ_[2] _), with µ_ =[�] _ai µi , and σ_[2] =[�] _(ai σi )_[2] _._ 

_Proof._ Let _ψi_ denote the moment generating function of _Xi_ . Then, by Theorem 5.3.2 and Equation 6.46, 

**==> picture [299 x 33] intentionally omitted <==**

Comparing this expression with Equation 6.46 and using the uniqueness of the m.g.f., we obtain the result of the theorem. ■ 

**Definition 6.2.3 (Random Sample and Sample Mean).** _n_ independent and identically distributed (abbreviated: i.i.d.) random variables _X_ 1 _, . . . , Xn_ are said to form a random sample of size _n_ , from their common distribution, and _X n_ = _(_ 1 _/n)_[�] _Xi_ is called the sample mean. 

**Corollary 6.2.3.** _Let Xi be i.i.d. N (µ, σ_[2] _) random variables for i_ = 1 _, . . . , n. Then the sample mean is N (µ, σ_[2] _/n)._ 

_Proof._ Set _ai_ = 1 _/n_ , _µi_ = _µ_ and _σi_ = _σ_ in Theorem 6.2.6 for all _i_ . ■ 

_Example 6.2.3 (Heights of Men and Women)._ Assume that the height _X_ , in inches, of a randomly selected woman in a certain population is normally distributed with _µX_ = 66 and _σX_ = 2 _._ 6 and the height _Y_ , in inches, of a randomly selected man is normally distributed with _µY_ = 69 and _σY_ = 2 _._ 6. Find the probability that a randomly selected woman is taller than an independently randomly selected man. 

The probability we want to find is P _(Y_ − _X <_ 0 _)_ . By Theorem 6.2.6, _Y_ − _X_ is _N (_ 3 _,_ 2 · 2 _._ 6[2] _)_ = _N (_ 3 _,_ 13 _._ 52 _)_ . Thus 

**==> picture [327 x 40] intentionally omitted <==**

## **Exercises** 

**Exercise 6.2.1.** For a standard normal r.v. _Z_ , find 

1. P _(Z <_ 2 _)_ , 2. P _(Z >_ 2 _)_ , 3. P _(Z_ = 2 _)_ , 4. P _(Z <_ −2 _)_ , 5. P _(_ −2 _< Z <_ 2 _)_ , 

192 6 Some Special Distributions 

6. P _(_ | _Z_ | _>_ 2 _)_ , 

7. P _(_ −2 _< Z <_ 1 _)_ , 

8. _z_ such that P _(z < Z )_ = 0 _._ 05, 

9. _z_ such that P _(_ − _z < Z < z)_ = 0 _._ 9, 

10. _z_ such that P _(_ − _z < Z < z)_ = 0 _._ 8. 

**Exercise 6.2.2.** Let _X_ be a normal r.v. with with _µ_ = 10 and _σ_ = 2. Find 

1. P _(X <_ 11 _)_ , 

2. P _(X >_ 11 _)_ , 3. P _(X <_ 9 _)_ , 

4. P _(_ 9 _< X <_ 11 _)_ , 

5. P _(_ 9 _< X <_ 12 _)_ , 

6. _x_ such that P _(x < X )_ = 0 _._ 05, 

7. _x_ such that P _(_ 10 − _x < X <_ 10 + _x)_ = 0 _._ 9, 

8. _x_ such that P _(_ 10 − _x < X <_ 10 + _x)_ = 0 _._ 8. 

**Exercise 6.2.3.** 1. Prove that the standard normal density _ϕ_ has inflection points at _z_ = ±1. 

2. Prove that the general normal density given in Definition 6.2.1 has inflection points at _x_ = _µ_ ± _σ_ . 

**Exercise 6.2.4.** Assume that the height _X_ , in inches, of a randomly selected woman in a certain adult population is normally distributed with _µX_ = 66 and _σX_ = 2 _._ 6 and the height _Y_ , in inches, of a randomly selected man is normally distributed with _µY_ = 69 and _σY_ = 2 _._ 6 and half the adult population is male and half is female. 

1. Find the probability density of the height _H_ of a randomly selected adult from this population and sketch its graph. 

2. Find _E(H )_ and _SD(H )_ . 

3. Find P _(_ 66 _< H <_ 69 _)_ . 

**Exercise 6.2.5.** Prove Theorem 6.2.4 for _a <_ 0 

1. by modifying the proof given for _a >_ 0, 

2. by using the moment generating function. 

**Exercise 6.2.6.** Assume that the math scores on the SAT at a certain school were normally distributed with unknown _µ_ and _σ_ and two students got their reports back with the following results: 750 (95th percentile) and 500 (46th percentile). Find _µ_ and _σ_ . ( _Hint:_ Obtain and solve two simultaneous equations for the two unknowns _µ_ and _σ.)_ 

**Exercise 6.2.7.** The p.d.f. of a certain distribution is determined to be of the form _ce_[−] _[(][x]_[+][2] _[)]_[2] _[/]_[24] . Find _µ_ , _σ_ and _c_ . 

**Exercise 6.2.8.** The p.d.f. of a certain distribution is determined to be of the form _ce_[−] _[x]_[2][−][4] _[x]_ . Find _µ_ , _σ_ and _c_ . 

6.3 The Central Limit Theorem 

193 

**Exercise 6.2.9.** Assume that the weight _X_ , in ounces, of a randomly selected can of coffee of a certain brand is normally distributed with _µ_ = 16 and _σ_ = 0 _._ 32. Find the probability that the weights of two independently selected cans from this brand differ by more than 1/2 oz. 

**Exercise 6.2.10.** Let _Zn_ denote the sample mean for a random sample of size _n_ from the standard normal distribution. For _n_ = 1 _,_ 4 and 16 

1. sketch the p.d.f. of each _Zn_ in the same coordinate system, 

2. compute the quartiles of each _Zn_ . 

**Exercise 6.2.11.** Prove that _�_[−][1] _(_ 1 − _p)_ = − _�_[−][1] _( p)_ for 0 _< p <_ 1. 

**Exercise 6.2.12.** Prove that if _X_ is _N (µ, σ_[2] _)_ , then _FX_[−][1] _[(][p][)]_[=] _[µ]_[+] _[σ�]_[−][1] _[(][p][)]_[for] 0 _< p <_ 1. 

## **6.3 The Central Limit Theorem** 

Earlier, we saw that the binomial distribution becomes Poisson if _n_ →∞ while _p_ → 0 such that _np_ = _λ_ remains constant. About a hundred years before Poisson, de Moivre noticed a different approximation to the binomial distribution. He observed and proved that if _n_ is large with _p fixed_ , then the binomial probabilities are approximately on a normal curve. An illustration of this fact can be seen in Figure 6.4 and is stated more precisely in the subsequent theorem.[3] 

**==> picture [189 x 122] intentionally omitted <==**

**Fig. 6.4.** Histogram of the binomial p.f. for _n_ = 60 and _p_ = 1 _/_ 2, with the approximating normal p.d.f. superimposed. 

- 3 de Moivre discovered the normal curve and proved this theorem only for _p_ = 1 _/_ 2. For _p_ ̸= 1 _/_ 2 he only sketched the result. It was Pierre-Simon de Laplace who around 1812 gave the details for arbitrary _p_ , and outlined a further generalization, the central limit theorem. 

194 6 Some Special Distributions 

**Theorem 6.3.1 (De Moivre–Laplace Limit Theorem).** _The binomial probabilities n pk_ = � _k_ � _p[k] q[n]_[−] _[k] can be approximated by the corresponding values of the N (µ, σ_[2] _) distribution with matching parameters, that is, with µ_ = _np and σ_[2] = _npq. More precisely,_ 

**==> picture [223 x 25] intentionally omitted <==**

_where the symbol_ ∼ _means that the ratio of the two sides tends to 1 as n_ →∞ _._ 

_Proof._ We just give an outline, with various technical details omitted. 

The proof rests on the linearization ln _(_ 1 + _x)_ ∼ _x_ as _x_ → 0, known from calculus. 

We want to express _pk_ for _k_ -values near the mean _np_ . Thus, writing _m_ = [ _np_ ] we have, for _k > m_ (for _k < m_ the argument would be similar; we omit it), 

**==> picture [303 x 60] intentionally omitted <==**

Next, we take logarithms and replace _i_ with _j_ = _i_ − _m_ . Then[4] 

**==> picture [312 x 205] intentionally omitted <==**

Hence 

**==> picture [216 x 14] intentionally omitted <==**

> 4 If _n_ →∞ with _p_ and _k_ fixed, then _n_ − _i_ + 1 ∼ _n_ − _i_ for all _i_ ≤ _k_ and _np_ ∼ [ _np_ ], as well. 

6.3 The Central Limit Theorem 195 

The sum of the probabilities _pk_ over all _k_ -values equals 1. Now, on the right-hand side we can approximate the sum by an integral (again, if _n_ →∞), and then from 

**==> picture [195 x 25] intentionally omitted <==**

with _σ_ =[√] _npq_ , and 

**==> picture [229 x 24] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

If _Sn_ is a binomial r.v. with parameters _n_ and _p_ , then, for integers _a_ and _b_ with _a_ ≤ _b_ , 

**==> picture [220 x 29] intentionally omitted <==**

Now the sum on the right-hand side equals the sum of the areas of the rectangles of the histogram of the _pk_ values. It can be approximated by the area under the corresponding normal curve, that is, by the integral of the p.d.f. on the right of Equation 6.56, from the beginning _a_ − 1 _/_ 2 of the first rectangle to the end _b_ + 1 _/_ 2 of the last rectangle: 

**==> picture [271 x 28] intentionally omitted <==**

where _µ_ = _np_ and _σ_ =[√] _npq_ . Changing variables from _x_ to _z_ = _(x_ − _µ)/σ_ , we can write the expression on the right-hand side in terms of the standard normal d.f. and we obtain 

**Corollary 6.3.1 (Normal Approximation with Continuity Correction).** _For large values of n_ 

**==> picture [283 x 30] intentionally omitted <==**

## **Remarks.** 

1. The term 1 _/_ 2 in the arguments on the right-hand side is called the correction for continuity. It may be ignored for large values of _σ_ , say, for _σ_ ≥ 10, unless _b_ − _a_ is small, say, _b_ − _a_ ≤ 10. 

2. The closer _p_ is to 1 _/_ 2, the better the approximation. For _p_ between 0 _._ 4 and 0 _._ 6, it can be used for _n_ ≥ 25, but for _p_ ≈ 0 _._ 1 or 0 _._ 9 it is good for _n_ ≥ 50 only. 

196 6 Some Special Distributions 

_Example 6.3.1 (Coin Tossing)._ We toss a fair coin _n_ = 100 times. Letting _Sn_ denote the number of heads obtained, find the normal approximation to P _(_ 45 ≤ _Sn_ ≤ 55 _)_ . Here _p_ = 1 _/_ 2, _µ_ = _np_ = 50 and _σ_ = ~~[√]~~ _npq_ = 5. By Equation 6.59, 

**==> picture [315 x 45] intentionally omitted <==**

This result is an excellent approximation to the exact value 

**==> picture [242 x 29] intentionally omitted <==**

It is also interesting to compare the approximation of Equation 6.56 with the binomial value. For instance, for _k_ = 50 we have 

**==> picture [240 x 27] intentionally omitted <==**

and from Formula 6.56 we get 

**==> picture [235 x 24] intentionally omitted <==**

We can also use Formula 6.59 with _a_ = _b_ = 50 to approximate _p_ 50. This method yields 

**==> picture [284 x 45] intentionally omitted <==**

a slightly better approximation then the preceding one. 

**==> picture [8 x 10] intentionally omitted <==**

_Example 6.3.2 (Difference of Two Polls)._ Suppose that two polling organizations each take a random sample of 200 voters in a state and ask about their preference for a certain candidate, with a yes or no answer. Find an approximate upper bound for the probability that the proportions of yes answers in the two polls differ by more than 4%. 

Denoting the proportions of yes answers in the two polls by _X_ and _Y,_ we are interested in the probability P _(_ | _X_ − _Y_ | _>_ 0 _._ 04 _)_ , which can be written as P _(_ |200 _X_ − 200 _Y_ | _>_ 8 _)_ , where 200 _X_ and 200 _Y_ are i.i.d. binomial random variables with parameters _n_ = 200 and an unknown _p_ . The mean of the difference is 0 and the variance is 400 _p(_ 1 − _p)_ . Thus, we can standardize the desired probability and apply Theorem 6.3.1:[5] 

> 5 By Theorem 6.3.1, 200 _X_ and 200 _Y_ are both approximately normal, and they are also independent, hence their difference is also approximately normal. 

6.3 The Central Limit Theorem 197 

**==> picture [294 x 59] intentionally omitted <==**

Now, it is easy to show that _p(_ 1− _p)_ is maximum when _p_ = 1 _/_ 2. So 2 _/(_ 5 ~~[√]~~ _p(_ 1 − _p))_ is minimum and then 2 _/(_ 5 ~~[√]~~ _p(_ 1 − _p))_ = 4 _/_ 5. Hence 

**==> picture [305 x 25] intentionally omitted <==**

Thus, there is a rather substantial chance that the two polls will differ by more than 4 percentage points. ♦ 

As mentioned in Footnote 3 on page 193, Laplace discovered a very important generalization of Theorem 6.3.1, the first version of which, however, was proved only in 1901 by A. Liapounov. This generalization is based on the decomposition of a binomial random variable into a sum of i.i.d. Bernoulli random variables as _Sn_ =[�] _i[n]_ =1 _[X][i]_[where] _[X][i]_[=][1][if][the] _[i]_[th][trial][results][in][a][success][and][0][otherwise.] Now, when we standardize _Sn_ , we divide by ~~[√]~~ _npq_ and so, as _n_ →∞, we have an increasing number of smaller and smaller terms. What Laplace noticed was that the limiting distribution is still normal in many cases even if the _Xi_ are other than Bernoulli random variables. This fact has been proved under various conditions on the _Xi_ (they do not even have to be i.i.d.) and is known as the central limit theorem (CLT). We present a version from 1922, due to J. W. Lindeberg. **Theorem 6.3.2 (The Central Limit Theorem).** _For any positive integer n, let X_ 1 _, X_ 2 _, . . . , Xn be i.i.d. random variables with mean µ and standard deviation σ and let Sn_[∗] _[denote the standardization of their sum, that is, let]_ 

**==> picture [227 x 31] intentionally omitted <==**

_Then, for any real x,_ 

**==> picture [219 x 15] intentionally omitted <==**

_Proof._ Again, we just give an outline of the proof and omit some difficult technical details. 

We are going to use moment generating functions to deal with the distribution of the sum in the theorem because, as we know, the m.g.f. of a sum of independent r.v.’s is simply the product of the m.g.f.’s of the terms. Now the assumption of the existence of _µ_ and _σ_ does not guarantee the existence of the m.g.f. of _Xi_ and, in general, this problem is handled by truncating the _Xi_ , but we skip this step and assume the existence of the m.g.f. of _Xi_ or, equivalently, the existence of the m.g.f. _ψ_ of the standardization _Xi_[∗][=] _[ (][X]_[−] _[µ)/σ]_[.] 

198 6 Some Special Distributions 

Then 

**==> picture [250 x 28] intentionally omitted <==**

and so the m.g.f. _ψn_ of _Sn_[∗][is given by] 

**==> picture [216 x 26] intentionally omitted <==**

Now, _ψ(_ 0 _)_ = 1, _ψ_[′] _(_ 0 _)_ = _E(Xi_[∗] _[)]_[=][0][and] _[ψ]_[′′] _[(]_[0] _[)]_[=] _[E][((][X] i_[∗] _[)]_[2] _[)]_[=][1.][Hence] Taylor’s formula gives 

**==> picture [228 x 23] intentionally omitted <==**

where _c_ is some number between 0 and _t_ . From here, 

**==> picture [254 x 31] intentionally omitted <==**

and with some calculus it can be shown that 

**==> picture [208 x 18] intentionally omitted <==**

The expression on the right-hand side is the m.g.f. of the standard normal distribution, and so the limiting distribution of _Sn_[∗][,][as] _[n]_[→∞][,][is][the][standard][normal] distribution. ■ 

In statistical applications, it is often the mean of a random sample (see Definition 6.2.3) rather than the sum that we need and, fortunately, the distribution of the sample mean also approaches a normal distribution: 

**Corollary 6.3.2.** _Let X_ 1 _, X_ 2 _, . . . , Xn be as in the theorem above, let X n_ = _(_ 1 _/n)_ · � _in_ =1 _[X][i][denote their average and let]_ 

**==> picture [198 x 24] intentionally omitted <==**

_be the standardization of X n. Then, for any real x,_ 

**==> picture [220 x 16] intentionally omitted <==**

_Proof._ 

**==> picture [286 x 47] intentionally omitted <==**

6.3 The Central Limit Theorem 199 

_Example 6.3.3 (Total Weight of People in a Sample)._ Assume that the weight of the adults in a population has mean _µ_ = 150 pounds and s.d. _σ_ = 30 pounds. Find (approximately) the probability that the total weight of a random sample of 36 such people exceeds 5700 pounds. 

The weight of any individual is not a normal r.v. but a mixture (that is, the p.d.f. is a weighted average) of two, approximately normal, random variables: one for the women and one for the men. This fact is, however, immaterial because by the CLT, the total weight _W_ is approximately normal with mean _nµ_ = 36 · 150 = 5400 and _SD_ =[√] _nσ_ = √36 · 30 = 180. Thus, 

**==> picture [285 x 24] intentionally omitted <==**

**==> picture [226 x 10] intentionally omitted <==**

**==> picture [8 x 9] intentionally omitted <==**

The law of large numbers is a straightforward consequence of the CLT whenever the latter holds: 

**Corollary 6.3.3 (Law of Large Numbers).** _For any positive integer n, let X_ 1 _, X_ 2 _, . . . , Xn be i.i.d. random variables with mean µ and standard deviation σ . Then, for any ε >_ 0 _, their mean X n satisfies the relation_ 

**==> picture [224 x 14] intentionally omitted <==**

_Proof._ By Equation 6.74 

**==> picture [208 x 22] intentionally omitted <==**

and so 

**==> picture [287 x 87] intentionally omitted <==**

_Example 6.3.4 (Determining Sample Size)._ Suppose that in a public opinion poll the proportion _p_ of voters who favor a certain proposition is to be determined. In other words, we want to estimate the unknown probability _p_ of a randomly selected voter being in favor of the proposition. We take a random sample, with the responses being i.i.d. Bernoulli random variables _Xi_ with parameter _p_ and use _X n_ to estimate _p_ . Approximately how large a random sample must be taken to ensure that 

**==> picture [224 x 10] intentionally omitted <==**

200 6 Some Special Distributions 

By the CLT 

**==> picture [291 x 87] intentionally omitted <==**

Now, this quantity is ≥ 0 _._ 95 if 

**==> picture [227 x 25] intentionally omitted <==**

or, equivalently, if 

**==> picture [243 x 24] intentionally omitted <==**

or 

**==> picture [215 x 22] intentionally omitted <==**

or 

**==> picture [213 x 11] intentionally omitted <==**

Here _p(_ 1 − _p)_ has its maximum at _p_ = 1 _/_ 2, and then _p(_ 1 − _p)_ = 1 _/_ 4. Thus 

**==> picture [183 x 11] intentionally omitted <==**

ensures that P _(_ | _X n_ − _p_ | _<_ 0 _._ 1 _)_ ≥ 0 _._ 95 for any value of _p_ . 

The lower bound for _n_ obtained by the normal approximation above is actually the same as the precise value given by the binomial distribution. Indeed, for _n_ = 97 and _p_ = 1 _/_ 2 a computer evaluation gives P _(_ | _X n_ − _p_ | _<_ 0 _._ 1 _)_ = 0 _._ 958 _. . ._ and for _n_ = 96 and _p_ = 1 _/_ 2 it gives P _(_ | _X n_ − _p_ | _<_ 0 _._ 1 _)_ = 0 _._ 948 _. . . ._ 

If we know an approximate value in advance for _p_ that is far from 1/2, then Formula 6.87 can be used to obtain a lower value for the required sample size. 

## **Exercises** 

**Exercise 6.3.1.** A die is rolled 20 times. Find the probability of obtaining 3 sixes, both by the binomial p.f. and by the normal approximation with continuity correction (Equation 6.59). 

6.4 Negative Binomial, Gamma and Beta Random Variables 

201 

**Exercise 6.3.2.** A die is rolled 20 times. Find the probability of obtaining 3, 4, or 5 sixes, both by the binomial p.f. and by the normal approximation with continuity correction (Equation 6.59). 

**Exercise 6.3.3.** Choose 100 independent random numbers, uniformly distributed on the interval [0 _,_ 1]. What is the approximate probability of their average falling in the interval [0 _._ 49 _,_ 0 _._ 51]? 

**Exercise 6.3.4.** The height of 100 persons is measured to the nearest inch. What is the approximate probability that the average of these rounded numbers differs from the true average by less than 1%? 

**Exercise 6.3.5.** A scale is calibrated by repeatedly measuring a standard weight of 10 grams and taking the average _X_ of these measurements. Due to unpredictable causes, such as changes in temperature, air pressure and friction, the individual measurements vary slightly. They are taken to be independent random variables with _σ_ = 6 _µg_ each.[6] 

1. How many weighings are needed to make ~~_σ_~~ _X_[≤][0] _[.]_[5] _[µ][g]_[?] 

2. How many weighings are needed to make P _(_ | _X_ − 10 _g_ | _<_ 0 _._ 5 _µg)_ ≥ 0 _._ 9? 

**Exercise 6.3.6.** In Example 6.1.2 we obtained the exact answer to the question of finding the probability that on a certain night 40 or fewer diners will show up at a restaurant if the number of diners is Poisson with _λ_ = 50. Answer the same question approximately, by using the CLT and the fact that a Poisson r.v. with _λ_ = 50 is the sum of 50 independent Poisson r.v.’s with _λ_ = 1. 

## **6.4 Negative Binomial, Gamma and Beta Random Variables** 

In this section, we shall discuss three other named families of random variables that occur in various applications. 

The negative binomial distribution is a generalization of the geometric distribution: In a sequence of i.i.d. Bernoulli trials we wait for the _r_ th success, rather than just the first one. The probability that the _r_ th success occurs on the _k_ th trial equals the probability that in the first _k_ − 1 trials we have exactly _r_ − 1 successes and the _k_ −1 _r_ th trial is a success, that is, � _r_ −1� _p[r]_[−][1] _q[(][k]_[−][1] _[)]_[−] _[(][r]_[−][1] _[)]_ times _p_ . Thus, we make the following definition: 

**Definition 6.4.1 (Negative Binomial Random Variables).** Suppose we perform i.i.d. Bernoulli trials with parameter _p_ , until we obtain _r_ successes, for a fixed positive integer _r_ . The number _Xr_ of such trials up to and including the _r_ th success is called a negative binomial random variable[7] with parameters _p_ and _r_ . It has the probability function 

> 6 1 _µg_ = 1 microgram = 10−6 _g_ . 

> 7 Some authors define a negative binomial r.v. as the number of _failures_ before the _r_ th success, rather than the total number of trials. 

202 6 Some Special Distributions 

**==> picture [322 x 25] intentionally omitted <==**

The distribution of _Xr_ is called negative binomial, too. 

The reason for the name “negative binomial” is that _f (k)_ can be written as 

**==> picture [302 x 25] intentionally omitted <==**

with the definition of binomial coefficients extended for negative numbers on top as 

**==> picture [308 x 24] intentionally omitted <==**

for nonnegative integers _r_ and _i_ , and the binomial theorem can also be extended[8] for negative exponents as 

**==> picture [222 x 28] intentionally omitted <==**

From Equations 6.90 and 6.92, 

**==> picture [318 x 28] intentionally omitted <==**

and so the probabilities _f (k)_ do, indeed, add up to 1 and are _p[r]_ times the terms of a series for a binomial expression with a negative exponent. 

Clearly, the geometric distribution is a special case of the negative binomial, with _r_ = 1. Also, _Xr_ is the sum of _r_ i.i.d. geometric random variables _Z_ 1 _, Z_ 2 _, . . . , Zr_ with parameter _p_ , because to get _r_ successes, we first have to wait _Z_ 1 trials for the first success, then _Z_ 2 trials for the second success, independently of what happened before, and so on. Thus, we can easily compute _E(Xr )_ and Var _(Xr )_ as _r_ times _E(Zr )_ and Var _(Zr )_ , and so, by Example 5.1.11 and Exercise 5.3.4, 

**==> picture [192 x 22] intentionally omitted <==**

and 

**==> picture [199 x 21] intentionally omitted <==**

Similarly, from Example 5.3.2, the m.g.f. of _Xr_ is the _r_ th power of the m.g.f. of _Zi_ : 

**==> picture [212 x 26] intentionally omitted <==**

> 8 Expand _(_ 1 + _x)_ − _r_ in a Taylor series. 

6.4 Negative Binomial, Gamma and Beta Random Variables 

203 

_Example 6.4.1 (Number of Children)._ A couple wants to have two boys. Find the distribution of the number of children they must have to achieve this goal. Assume that the children are boys or girls independently of each other and P _(_ boy _)_ = 1 _/_ 2. 

Clearly, the number of children is a negative binomial random variable with parameters _p_ = 1 _/_ 2 and _r_ = 2. Thus, with _f (k)_ denoting the probability of needing _k_ children, we have 

**==> picture [261 x 28] intentionally omitted <==**

Furthermore, the expected number of children they need in order to have two boys is _r/ p_ = 4. ♦ 

The next type of random variable we want to consider is called a gamma random variable because its density contains the so-called _gamma function_ , 

**==> picture [246 x 24] intentionally omitted <==**

This integral cannot be evaluated in terms of elementary functions, but only by approximate methods, except for some specific values of _t_ , which include the positive integers. 

Integration by parts yields the reduction formula 

**==> picture [234 x 10] intentionally omitted <==**

and from here, using the straightforward evaluation _�(_ 1 _)_ = 1, we obtain 

**==> picture [250 x 10] intentionally omitted <==**

Thus, the gamma function is a generalization of the factorial function from integer arguments to positive real arguments. 

**Definition 6.4.2 (Gamma Random Variables).** A continuous random variable with density function 

**==> picture [250 x 31] intentionally omitted <==**

is called a gamma random variable and _f (x)_ the gamma density with parameters _α_ and _λ_ , for any real _α >_ 0 and _λ >_ 0. 

The essential part of this definition is the fact that _f (x)_ is proportional to _x[α]_[−][1] _e_[−] _[λ][x]_ for _x >_ 0, and the coefficient _λ[α] /�(α)_ just normalizes this expression. Indeed, with the change of variable _u_ = _λx,_ we get 

204 6 Some Special Distributions 

**==> picture [279 x 51] intentionally omitted <==**

Clearly, for _α_ = 1 the gamma density becomes the exponential density with parameter _λ_ . More generally, for _α_ = _n_ a positive integer, the gamma density turns out to be the density of the sum of _n_ i.i.d. exponential r.v.’s with parameter _λ_ , as shown below. Hence, for _α_ = _n_ , a gamma r.v. is a continuous analog of the negative binomial: It is the waiting time for the occurrence of the _n_ th arrival in a Poisson process with parameter _λ_ . 

**Theorem 6.4.1 (Gamma as the Sum of Exponentials).** _For any positive integer n, let T_ 1 _, T_ 2 _, . . . , Tn be i.i.d. exponential random variables with density_ 

**==> picture [220 x 31] intentionally omitted <==**

_Then Sn_ = _T_ 1 + _T_ 2 + · · · + _Tn is a gamma random variable with parameters α_ = _n and λ, that is, its density is_ 

**==> picture [255 x 31] intentionally omitted <==**

_Proof._ We use induction. 

For _n_ = 1 Equation 6.104 reduces to Equation 6.103, which is the density of _S_ 1 = _T_ 1, and so the statement is true in this case. 

Now, assume that Equation 6.104 is true for arbitrary _n_ . Then the convolution formula (Equation 4.112) gives 

**==> picture [309 x 54] intentionally omitted <==**

The expression on the right-hand side is the same as the one in Equation 6.104 with _n_ + 1 in place of _n_ . Thus, if Equation 6.104 gives the density of _Sn_ , for any _n_ , then it gives the density of _Sn_ +1, with _n_ + 1 in place of _n_ , too, and thus gives the density of _Sn_ for every _n_ . ■ 

The preceding theorem implies that the sum of two independent gamma random variables, with integer _α_ values, say _m_ and _n_ , and a common _λ_ , is gamma with _α_ = _m_ + _n_ and the same _λ_ , because it is the sum of _m_ + _n_ i.i.d. exponential random variables with parameter _λ_ . The sum is still gamma even if the parameters are not integers. 

205 

6.4 Negative Binomial, Gamma and Beta Random Variables 

**Theorem 6.4.2 (Sum of Independent Gamma Variables).** _For any r, s >_ 0 _, let R and S be two independent gamma random variables with parameters α_ = _r and α_ = _s, respectively, and a common λ. Then T_ = _R_ + _S is gamma with parameters r_ + _s and λ._ 

_Proof._ By the convolution formula (Equation 4.112), for _t >_ 0, 

**==> picture [327 x 53] intentionally omitted <==**

In the last integral we change the variable _x_ to _u_ by substituting _x_ = _tu_ and _dx_ = _tdu_ . Then we get 

**==> picture [307 x 55] intentionally omitted <==**

Here the function [ _λ[r]_[+] _[s] /�(r_ + _s)_ ] _t[r]_[+] _[s]_[−][1] _e_[−] _[λ][t]_ is the gamma density with parameters _r_ + _s_ and _λ_ . Since the whole expression on the right-hand side is a density as well, we must have 

**==> picture [242 x 26] intentionally omitted <==**

and 

**==> picture [227 x 43] intentionally omitted <==**

We have an important by-product of the above proof: **Corollary 6.4.1.** 

**==> picture [241 x 26] intentionally omitted <==**

This integral is called the _beta integral_ and its value 

**==> picture [208 x 24] intentionally omitted <==**

is the _beta function_ of _r_ and _s_ . It will show up again shortly in the density of beta random variables. 

206 6 Some Special Distributions 

_Example 6.4.2 (Expectation and Variance of Gamma Variables)._ For the _Xi_ in Example 6.4.1, _E(Xi )_ = 1 _/λ_ and Var _(Xi )_ = 1 _/λ_[2] , so if _T_ is gamma with parameters _α_ = _n_ and arbitrary _λ_ , then _E(T )_ = _n/λ_ and Var _(T )_ = _n/λ_[2] . These expressions remain valid for arbitrary _α_ in place of _n_ . For a gamma random variable _T_ with arbitrary _α_ and _λ_ , we have, with the change of variable _u_ = _λx_ , 

**==> picture [286 x 51] intentionally omitted <==**

Similarly, 

**==> picture [197 x 19] intentionally omitted <==**

(The proof is left as an exercise.) 

Another important case in which we obtain a gamma random variable is described in the following theorem. 

**Theorem 6.4.3 (Square of a Normal Random Variable).** _Let X be an N (_ 0 _, σ_[2] _) random variable. Then Y_ = _X_[2] _is gamma with α_ = 1 _/_ 2 _and λ_ = 1 _/(_ 2 _σ_[2] _)._ 

_Proof._ By Equation 4.49 

**==> picture [295 x 31] intentionally omitted <==**

In the present case, 

**==> picture [269 x 24] intentionally omitted <==**

and so 

**==> picture [256 x 31] intentionally omitted <==**

For _y >_ 0, this density is proportional to _y_[−][1] _[/]_[2] _e_[−] _[y][/]_[2] _[σ]_[ 2] and is therefore gamma with _α_ = 1 _/_ 2 and _λ_ = 1 _/(_ 2 _σ_[2] _)_ . ■ 

Since the coefficient in Definition 6.4.2 with _α_ = 1 _/_ 2 and _λ_ = 1 _/(_ 2 _σ_[2] _)_ and the coefficient in Equation 6.116 normalize the same function, they must be equal, that is, 

**==> picture [207 x 26] intentionally omitted <==**

6.4 Negative Binomial, Gamma and Beta Random Variables 

207 

must hold. Hence, we must have 

**==> picture [199 x 25] intentionally omitted <==**

Using Equation 6.118 and the reduction formula, Equation 6.99, we obtain (Exercise 6.4.11) the values of the gamma function for positive half-integer arguments: 

**==> picture [270 x 25] intentionally omitted <==**

In various statistical applications, we encounter the sum of the squares of independent standard normal random variables. As a consequence of Theorems 6.4.3 and 6.4.2, such sums have gamma distributions, but we have a special name associated with them and their densities are specially tabulated. Thus, we have the following 

**Definition 6.4.3 (Chi-Square Random Variables).** For independent standard normal random variables _Z_ 1 _, Z_ 2 _, . . . , Zn_ , the sum _χn_[2][=] _[Z]_ 1[2][+] _[Z]_ 2[2][+] _[ . . .]_[ +] _[Z] n_[2][is called] a chi-square random variable with _n_ degrees of freedom. 

**Theorem 6.4.4 (Chi-Square is Gamma).** _The distribution of χn_[2] _[is gamma with pa-] rameters α_ = _n/_ 2 _and λ_ = 1 _/_ 2 _, and its density is_ 

**==> picture [294 x 31] intentionally omitted <==**

_Proof._ By Theorem 6.4.3, _Zi_[2][is gamma with parameters] _[ α]_[=][1] _[/]_[2 and] _[ λ]_[=][1] _[/]_[2, for] all _i_ , and so, by repeated application of the result of Theorem 6.4.2, the statement follows. ■ 

**Corollary 6.4.2 (Expectation and Variance of Chi-Square).** _E(χn_[2] _[)]_[=] _[n][and]_ Var _(χn_[2] _[)]_[ =][ 2] _[n.]_ 

_Proof._ These values follow at once from Example 6.4.2 and Equation 6.120. ■ **Corollary 6.4.3 (Density of** _**χn**_ **).** _The density of χn_ = � _χn_[2] _is_ 

**==> picture [271 x 31] intentionally omitted <==**

We leave the proof as Exercise 6.4.10. 

_Example 6.4.3 (Moment Generating Function of Chi-Square)._ For independent standard normal random variables _Z_ 1 _, Z_ 2 _, . . . , Zn_ , the m.g.f. of _χn_[2][=] _[Z]_ 1[2][+] _[Z]_ 2[2][+· · ·+] _[Z] n_[2] is given by 

**==> picture [249 x 27] intentionally omitted <==**

208 6 Some Special Distributions 

Here 

**==> picture [330 x 36] intentionally omitted <==**

Making the change of variable _u_ = _z_ ~~√~~ 1 − 2 _t_ , we get 

**==> picture [321 x 25] intentionally omitted <==**

Thus, 

**==> picture [324 x 27] intentionally omitted <==**

♦ 

Gamma random variables, with values of the parameter _α_ not just integers or halfintegers, are often used to model continuous random variables with an unknown or approximately known distribution on _(_ 0 _,_ ∞ _)_ . Similarly, continuous random variables with unknown distribution on [0 _,_ 1] are often modelled by beta random variables, to be defined below. This is especially true in some statistical applications of Bayes’ theorem, in which the prior probability _P_ of an event is taken to be a random variable with such a distribution on [0 _,_ 1], and then the posterior distribution turns out to be beta, too. (See Example 6.4.4 below.) 

**Definition 6.4.4 (Beta Random Variables).** A continuous random variable with density function[9] 

**==> picture [272 x 30] intentionally omitted <==**

is called a beta random variable and _f (x)_ the beta density with parameters _r_ and _s_ , for any real _r >_ 0 and _s >_ 0. Here 

**==> picture [209 x 24] intentionally omitted <==**

Notice that the beta distribution with _r_ = _s_ = 1 is the uniform distribution on [0 _,_ 1]. 

_Example 6.4.4 (Updating Unknown Probabilities by Bayes’ Theorem)._ Suppose the probability _P_ of an event _A_ is unknown and is taken to be a uniform random variable on [0 _,_ 1], which is a (somewhat controversial) way of expressing the fact that we 

> 9 We assume 00 = 1 where necessary. 

6.4 Negative Binomial, Gamma and Beta Random Variables 

209 

have no idea what the value of _P_ is. Assume that we conduct _n_ ≥ 1 independent performances of the same experiment, and obtain _k_ successes, that is, obtain _A_ exactly _k_ times. How should we revise the distribution of _P_ in light of this result? 

We have already treated this problem for _n_ = 1 in Example 4.6.3. The computation for general _n >_ 1 is similar; we just use a binomial distribution for the number _X_ of successes instead of the Bernoulli distribution used there. Thus, 

**==> picture [295 x 25] intentionally omitted <==**

and 

**==> picture [225 x 31] intentionally omitted <==**

By Equation 4.142, (the � _nk_ � in the numerator and denominator cancel) 

**==> picture [315 x 55] intentionally omitted <==**

Thus the posterior density of _P_ is beta with parameters _r_ = _k_ + 1 and _s_ = _n_ − _k_ + 1. 

_Example 6.4.5 (Expectation and Variance of Beta Variables)._ The expected value is very easy to compute, because the relevant integral produces another beta function. Thus, if _X_ is beta with parameters _r_ and _s_ , then 

**==> picture [284 x 52] intentionally omitted <==**

Similarly, 

**==> picture [232 x 22] intentionally omitted <==**

We leave the proof of this formula as Exercise 6.4.18. 

## **Exercises** 

**Exercise 6.4.1.** Find the probability of obtaining, in i.i.d., parameter _p_ Bernoulli trials, _r_ successes before _s_ failures. 

210 6 Some Special Distributions 

**Exercise 6.4.2.** Let _Nr_ be the number of i.i.d., parameter _p_ Bernoulli trials needed to produce either _r_ successes or _r_ failures, whichever occurs first. Find the p.f. of _Nr_ . 

**Exercise 6.4.3.** Let _Yr_ be the number of failures in i.i.d., parameter _p_ Bernoulli trials before the _r_ th success. Find the p.f. of _Yr_ . 

## **Exercise 6.4.4.** 

1. A die is rolled until 6 shows up for the second time. What is the probability that no more than eight rolls are needed? 

2. How many rolls are needed to make the probability of getting the second 6 on or before the last roll exceed 1/2? 

**Exercise 6.4.5.** For any positive integers _r_ and _s_ , let _Xr_ be the number of i.i.d. Bernoulli trials with parameter _p_ up to and including the _r_ th success and _Xr_ + _s_ their number up to and including the _(r_ + _s)_ th success. Find the joint p.f. of _Xr_ and _Xr_ + _s_ . 

**Exercise 6.4.6.** Let _Sm_ denote the number of successes in the first _m_ of _m_ + _n_ i.i.d. parameter _p_ Bernoulli trials for any positive integers _m_ and _n_ . Find the p.f. of _Sm_ under the condition that the _r_ th success, for any positive _r_ ≤ _m_ + _n_ , occurs on the _(m_ + _n)_ th trial. 

**Exercise 6.4.7.** Show that, for _α_ ≥ 1 the mode of the gamma density (that is the _x_ -value where _f (x)_ takes on its maximum) is _(α_ − 1 _)/λ_ . 

**Exercise 6.4.8.** Sketch the gamma density for the following _(α, λ)_ pairs: _(_ 1 _,_ 1 _)_ , _(_ 1 _,_ 2 _)_ , _(_ 2 _,_ 1 _)_ , _(_ 1 _,_ 1 _/_ 2 _)_ , _(_ 1 _/_ 2 _,_ 1 _)_ , _(_ 1 _/_ 2 _,_ 2 _)_ , _(_ 4 _,_ 4 _)_ . 

**Exercise 6.4.9.** For a gamma random variable _T_ with arbitrary _α_ and _λ_ , prove that 

1. _E(T[k] )_ = [ _α(α_ + 1 _)_ · · · _(α_ + _k_ − 1 _)_ ] _/λ[k]_ for any positive integer _k_ . 

2. Var _(T )_ = _α/λ_[2] . 

3. The m.g.f. of _T_ is _ψ(t)_ = [ _λ/(λ_ − _t)_ ] _[α]_ for _t < λ_ . 

**Exercise 6.4.10.** Prove Corollary 6.4.3. 

**Exercise 6.4.11.** Prove Equation 6.119. 

**Exercise 6.4.12.** Choose a point at random in the plane, with its coordinates _X_ and _Y_ independent standard normal random variables. What is the probability that the point is inside the unit circle? 

**Exercise 6.4.13.** Let _X_ and _Y_ be i.i.d. _N (_ 0 _, σ_[2] _)_ normal random variables. Find the density of _U_ = _X_[2] + _Y_[2] . 

**Exercise 6.4.14.** Let _X_ 1 _, X_ 2 _, . . . , Xn_ , be i.i.d. _N (_ 0 _, σ_[2] _)_ normal random variables. Find the density of _V_ =[�] _i[n]_ =1 _[X] i_[2][.] 

**Exercise 6.4.15.** Let _X_ 1 _, X_ 2 _, . . . , Xn_ , be i.i.d. uniform random variables on [0 _,_ 1]. Show that _Y_ = max _(X_ 1 _, X_ 2 _, . . . , Xn)_ and _Z_ = min _(X_ 1 _, X_ 2 _, . . . , Xn)_ are beta and find their parameters _r_ and _s_ . 

6.5 Multivariate Normal Random Variables 

211 

**Exercise 6.4.16.** Show that the mode of the distribution given by Equation 6.130 (that is, the _p_ -value where _f P_ | _X ( p, k)_ takes on its maximum) is the relative frequency _k/n_ . (You need to treat the cases _k_ = 0 and _k_ = _n_ separately from the others!) 

**Exercise 6.4.17.** Sketch the beta density for the following _(r, s)_ pairs: _(_ 1 _,_ 2 _)_ , _(_ 2 _,_ 1 _)_ , _(_ 2 _,_ 2 _)_ , _(_ 1 _,_ 3 _)_ , _(_ 1 _/_ 2 _,_ 1 _)_ , _(_ 11 _,_ 21 _)_ . 

**Exercise 6.4.18.** For a beta random variable _X_ with arbitrary _r_ and _s_ , prove that 

1. _E(X[k] )_ = [ _r (r_ + 1 _)_ · · · _(r_ + _k_ − 1 _)_ ] _/_ [ _(r_ + _s)(r_ + _s_ + 1 _)_ · · · _(r_ + _s_ + _k_ − 1 _)_ ] for any positive integer _k_ . 

2. Var _(X )_ = _rs/_ [ _(r_ + _s)_[2] _(r_ + _s_ + 1 _)_ ]. 

**Exercise 6.4.19.** Modify Example 6.4.4 by taking the prior distribution to be beta with arbitrary, known values _r_ and _s_ . Find the posterior distribution of the event _A_ if in _n_ ≥ 1 independent performances of the same experiment we obtain _k_ ≤ _n_ successes. 

## **6.5 Multivariate Normal Random Variables** 

In many applications, we have to deal simultaneously with two or more normal random variables whose joint distribution is a direct generalization of the normal distribution. For example, the height and weight of a randomly selected person is such a pair, and so are the test scores of a student on two exams in a math course, and the heights of a randomly selected father-son pair. Also, in statistical samples from a normally distributed population the joint observations follow a multivariate normal distribution. 

We take a somewhat indirect, but mathematically convenient, approach to defining bivariate normal random variables. We start with two independent standard normal random variables and transform them linearly. 

**Definition 6.5.1 (Bivariate Normal Random Variables).** Let _Z_ 1 and _Z_ 2 be independent standard normal random variables and _a_ 11 _, a_ 12 _, a_ 21 _, a_ 22 _, b_ 1 and _b_ 2 any constants satisfying _a_ 11[2][+] _[ a]_ 12[2][̸=][ 0,] _[ a]_ 21[2][+] _[ a]_ 22[2][̸=][ 0 and] _[ a]_[11] _[a]_[22][ −] _[a]_[12] _[a]_[21][̸=][ 0. Then] 

and 

**==> picture [221 x 40] intentionally omitted <==**

are said to form a bivariate normal pair. 

By Theorems 6.2.4 and 6.2.6, the marginals _X_ 1 and _X_ 2 are (univariate) normal with means _µ_ 1 = _b_ 1 and _µ_ 2 = _b_ 2 and variances _σ_ 1[2][=] _[ a]_ 11[2][+] _[a]_ 12[2][and] _[ σ]_ 2[ 2][=] _[ a]_ 21[2][+] _[a]_ 22[2][,] respectively. Furthermore, _σ_ 1 _,_ 2 = Cov _(X_ 1 _, X_ 2 _)_ = _a_ 11 _a_ 21 + _a_ 12 _a_ 22, by the definition of _Z_ 1 and _Z_ 2 as independent standard normal random variables, and the correlation 

212 6 Some Special Distributions 

coefficient of _X_ 1 and _X_ 2 is _ρ_ = _(a_ 11 _a_ 21 + _a_ 12 _a_ 22 _)/σ_ 1 _σ_ 2. Note that _ρ_ ̸= ±1 by Corollary 5.4.1 and the requirement that _a_ 11 _a_ 22 − _a_ 12 _a_ 21 ̸= 0. 

In Theorem 5.4.2 we saw that for independent random variables _X_ and _Y_ whose expectations exist, Cov _(X, Y )_ = 0. One of the most important properties of bivariate normal random variables is that the converse of this fact holds for them: 

**Theorem 6.5.1 (For Bivariate Normal Random Variables, Zero Covariance Implies Independence).** _If X_ 1 _and X_ 2 _are bivariate normal, then_ Cov _(X_ 1 _, X_ 2 _)_ = 0 _implies their independence._ 

_Proof._ We are going to use the bivariate moment generating function 

**==> picture [218 x 19] intentionally omitted <==**

to prove this theorem. 

By Theorem 6.2.6, _Y_ = _sX_ 1 + _t X_ 2 is normal, because it is a linear combination of the original, independent, random variables _Z_ 1 and _Z_ 2. Clearly, it has mean _µY_ = _sµ_ 1 + _tµ_ 2 and variance _σY_[2][=] _[s]_[2] _[σ]_ 1[ 2][+] _[t]_[2] _[σ]_[ 2] 2[+][2] _[st][σ]_[1] _[,]_[2][.][(Here][we][wrote] _[σ]_[1] _[,]_[2][for] Cov _(X_ 1 _, X_ 2 _)_ .) Thus, by the definition of the m.g.f. of _Y_ as _ψY (t)_ = _E(e[tY] )_ and by Equation 6.46, 

**==> picture [269 x 14] intentionally omitted <==**

Hence, if _σ_ 1 _,_ 2 = 0, then _ψ(s, t)_ factors as 

**==> picture [237 x 14] intentionally omitted <==**

which is the product of the moment generating functions of _X_ 1 and _X_ 2. 

Now, if _X_ 1 and _X_ 2 are independent, then, clearly, 

**==> picture [297 x 36] intentionally omitted <==**

the same function as the one we obtained above from the assumption _σ_ 1 _,_ 2 = 0. By the uniqueness of moment generating functions, which holds in the two-dimensional case as well, _X_ 1 and _X_ 2 must therefore be independent if _σ_ 1 _,_ 2 = 0. ■ 

Note that this theorem does not say that if _X_ 1 and _X_ 2 are only separately, rather than jointly, normal, then Cov _(X_ 1 _, X_ 2 _)_ = 0 implies their independence. That statement is not true in general, as Exercise 6.5.4 shows. 

and 

**==> picture [303 x 61] intentionally omitted <==**

6.5 Multivariate Normal Random Variables 213 

One can check by some straightforward calculations (Exercise 6.5.1) that _Y_ 1 and _Y_ 2 are indeed standard normal and Cov _(Y_ 1 _, Y_ 2 _)_ = 0. Thus, by Theorem 6.5.1, _Y_ 1 and _Y_ 2 are independent. Furthermore, we can write _X_ 1 and _X_ 2 in terms of _Y_ 1 and _Y_ 2 as 

**==> picture [71 x 10] intentionally omitted <==**

and 

**==> picture [242 x 25] intentionally omitted <==**

From here we can easily obtain the conditional expectation, variance and density of _X_ 2 given _X_ 1 = _x_ 1, because if _X_ 1 = _x_ 1, then _Y_ 1 = _(x_ 1 − _µ_ 1 _)/σ_ 1 and 

**==> picture [255 x 25] intentionally omitted <==**

Thus, since _Y_ 2 is independent of _Y_ 1, it is unaffected by the condition _X_ 1 = _x_ 1, and so, under this condition, _X_ 2 is normal with mean 

and variance 

**==> picture [243 x 61] intentionally omitted <==**

## Hence 

**==> picture [315 x 37] intentionally omitted <==**

Observe that _E(X_ 2| _X_ 1 = _x_ 1 _)_ is a linear function of _x_ 1. The graph of this function in the _x_ 1 _x_ 2-plane is called the _regression line of X_ 2 _on X_ 1, and its equation can also be written in the form 

**==> picture [214 x 21] intentionally omitted <==**

or as 

**==> picture [189 x 10] intentionally omitted <==**

where we write _z_ 1 and _z_ 2 as the standardizations of _x_ 1 and _x_ 2. 

Thus, the regression line goes through “the point of averages” _(µ_ 1 _, µ_ 2 _)_ and has, in standard units, slope _ρ_ . 

Note, furthermore, that the conditional variance Var _(X_ 2| _X_ 1 = _x_ 1 _)_ is the same for every value of _x_ 1. Statisticians call this property of the bivariate normal distribution _homoscedasticity_ (Greek for “same scatter”). Other bivariate distributions generally do not have this property; such distributions, for which Var _(X_ 2| _X_ 1 = _x_ 1 _)_ is a nonconstant function of _x_ 1, are called _heteroscedastic_ . 

214 6 Some Special Distributions 

Multiplying the conditional density in Equation 6.143 by the marginal density 

**==> picture [243 x 28] intentionally omitted <==**

we obtain the joint density of _X_ 1 and _X_ 2. Thus, we have proved the following theorem: 

**Theorem 6.5.2 (Bivariate Normal Density).** _If X_ 1 _and X_ 2 _form a bivariate normal pair with variances σ_ 1 _, σ_ 2 _and correlation coefficient ρ_ ̸= ±1 _, then their joint density is given by_ 

**==> picture [321 x 87] intentionally omitted <==**

Clearly, if _X_ 1 and _X_ 2 have a joint density like this one, then we can write them as in Equations 6.139 in terms of standard normal _Y_ 1 and _Y_ 2, which shows that _X_ 1 and _X_ 2 are a bivariate normal pair. In fact, many books define bivariate normal pairs as random variables that have a joint density of this form. 

Notice the symmetry of _f (x_ 1 _, x_ 2 _)_ with respect to interchanging the subscripts 1 and 2. Consequently, the conditional expectation, variance and density of _X_ 1 given _X_ 2 = _x_ 2 can be obtained from the previous conditional expressions simply by interchanging the subscripts 1 and 2. 

_Example 6.5.1 (Two Exams)._ The scores on two successive exams taken by the students of the same large class usually approximate a bivariate normal distribution. Assume that _X_ 1 and _X_ 2, the scores of a randomly selected student on two exams, are bivariate normal with _µ_ 1 = _µ_ 2 = 70, _σ_ 1 = _σ_ 2 = 12 and _ρ_ = 0 _._ 70. Suppose a student scored 90 on the first exam, what is his expected score on the second exam and what is the probability that he will score 90 or more on the second exam? 

The conditional expected score on the second exam is given by Equation 6.141: 

**==> picture [269 x 22] intentionally omitted <==**

Notice that the high score of 90 on the first exam gives a mean prediction of only 84 on the second exam. This phenomenon is universal for bivariate normal variables: given an “extreme” value of one of the variables (as measured in standard units), the expected value of the other variable will be less extreme. Hence the name “regression.” 

The conditional variance of _X_ 2 is given by Equation 6.142: 

**==> picture [260 x 12] intentionally omitted <==**

6.5 Multivariate Normal Random Variables 215 

Thus, under the condition _X_ 1 = 90, _X_ 2 is normal with _µ_ = 84 and _σ_ = ~~√~~ 73 _._ 44 ≈ 8 _._ 57. Therefore 

**==> picture [275 x 25] intentionally omitted <==**

_Example 6.5.2 (Heights of Husbands and Wives)._ In a statistical study, the heights of husbands and their wives were measured and found to have a bivariate normal distribution. Let _X_ 1 denote the height of a randomly selected husband and _X_ 2 the height of his wife, with _µ_ 1 = 68[′′] , _µ_ 2 = 64[′′] , _σ_ 1 = 4[′′] , _σ_ 2 = 3 _._ 6[′′] , _ρ_ = 0 _._ 25. (The slight positive correlation can be attributed to the fact that, to some extent, taller people tend to marry taller ones, and shorter people shorter ones.) 

Given these data, 

- (a) what is the expected height of a man whose wife is 61[′′] tall; 

- (b) what is the probability of the wife being taller than her husband, if the husband is of average height; 

- (c) what is the probability of the wife being taller than the third quartile of all the wives’ heights, if her husband’s height is at the third quartile of all the husbands’ heights? 

(a) The conditional expected height of a man whose wife is 61[′′] tall is given by Equation 6.141, with the subscripts switched: 

**==> picture [273 x 22] intentionally omitted <==**

(b) The conditional variance of _X_ 2, if the husband is of average height, is given by Equation 6.142: 

**==> picture [260 x 12] intentionally omitted <==**

Thus, under the condition _X_ 1 = 68, _X_ 2 is normal with _µ_ = 64 and _σ_ = ~~√~~ 12 _._ 15 ≈ 3 _._ 49. Therefore 

**==> picture [275 x 25] intentionally omitted <==**

(c) The _z_ -value for the third quartile is, from P _(Z < z)_ = 0 _._ 75, _z_ 0 _._ 75 ≈ 0 _._ 6745. Thus, the third quartile of all the wives’ heights is _x_ 2 _,_ 0 _._ 75 = _µ_ 2 + _σ_ 2 _z_ 0 _._ 75 ≈ 64 + 3 _._ 6 · 0 _._ 6745 ≈ 66 _._ 428[′′] and the third quartile of all the husbands’ heights is _x_ 1 _,_ 0 _._ 75 = _µ_ 1 + _σ_ 1 _z_ 0 _._ 75 ≈ 68 + 4 · 0 _._ 6745 ≈ 70 _._ 698[′′] . Hence, under the condition _X_ 1 = 70 _._ 698, _X_ 2 is normal with _µ_ ≈ 64 + 0 _._ 25 · 3 _._ 6 · [ _(_ 70 _._ 698 − 68 _)/_ 4] ≈ 64 _._ 607 and _σ_ = � _(_ 1 − 0 _._ 25[2] _)_ 3 _._ 6[2] ≈ 3 _._ 4857. Therefore 

**==> picture [311 x 39] intentionally omitted <==**

216 6 Some Special Distributions 

Note that if we write _X_ 1 and _X_ 2 in standard units as _Z_ 1 and _Z_ 2, then the condition _X_ 1 = 70 _._ 698 corresponds to _Z_ 1 = 0 _._ 6745 and under this condition, by Equation 6.144, _Z_ 2 is normal with _µ_ = _ρz_ 1 ≈ 0 _._ 25 · 0 _._ 6745 ≈ 0 _._ 1686 and _σ_ = � _(_ 1 − 0 _._ 25[2] _)_ ≈ 0 _._ 96825. Thus, 

**==> picture [289 x 53] intentionally omitted <==**

as before. As this calculation in standard units shows, the result does not depend on _µ_ 1 _, µ_ 2 _, σ_ 1 _, σ_ 2, but only on _ρ_ . 

_Example 6.5.3 (Density with a Homogeneous Quadratic Exponent)._ Let _X_ 1 and _X_ 2 have a joint density of the form 

**==> picture [264 x 25] intentionally omitted <==**

where _C_ is an appropriate constant. Show that _(X_ 1 _, X_ 2 _)_ is a bivariate normal pair and find its parameters and _C_ . 

This problem could be solved by integration, but it is much easier to just compare the exponents in Equations 6.147 and 6.156, which is what we shall do. 

First, clearly, _µ_ 1 = _µ_ 2 = 0, and the equality of the exponents requires that we solve 

**==> picture [321 x 42] intentionally omitted <==**

for the unknowns _σ_ 1, _σ_ 2 and _ρ_ , with _a_ = _b_ = 1 and _c_ = 4. Hence 

**==> picture [302 x 25] intentionally omitted <==**

and so 

**==> picture [252 x 24] intentionally omitted <==**

and 

**==> picture [317 x 35] intentionally omitted <==**

Also since _σ_ 1 _>_ 0, _σ_ 2 _>_ 0 and sign _(ρ)_ = sign _(b)_ , we obtain _σ_ 1 = 2 _/_ √3, _σ_ 2 = 1 _/_ ~~√~~ 3, _ρ_ = 1 _/_ 2 and _C_ = 1 _/(_ 2 _π_ ~~�~~ _(_ 1 − _ρ_[2] _)σ_ 1 _σ_ 2 _)_ = √3 _/(_ 2 _π)_ . Thus, we have found the values of the parameters that make the density given by Equation 6.156 correspond to a bivariate normal density, thereby also showing that _(X_ 1 _, X_ 2 _)_ is a bivariate normal pair. 

6.5 Multivariate Normal Random Variables 217 

The method of the previous example yields the following generalization: 

**Theorem 6.5.3 (Bivariate Normal Density with General Quadratic Exponent).** _A pair of random variables (X_ 1 _, X_ 2 _) is bivariate normal if and only if its density is of the form_ 

**==> picture [337 x 36] intentionally omitted <==**

_for any constants a, b, c, satisfying_[10] _a >_ 0 _, ac_ − _b_[2] _>_ 0 _, and C_ = ~~√~~ _ac_ − _b_[2] _/(_ 2 _π). Example 6.5.4 (Density with an Inhomogeneous Quadratic Exponent)._ Let _X_ 1 and _X_ 2 have a joint density of the form 

**==> picture [308 x 25] intentionally omitted <==**

where _A_ is an appropriate constant. Show that _(X_ 1 _, X_ 2 _)_ is a bivariate normal pair and find its parameters and _A_ . 

First, we want to put _f (x_ 1 _, x_ 2 _)_ in the form of Equation 6.161. We expand the terms in Equation 6.161 and compare the result with Equation 6.162. Since variances and covariances do not depend on the values of _µ_ 1 and _µ_ 2 we can set _µ_ 1 = _µ_ 2 = 0 in Equation 6.161. Thus we find that _σ_ 1, _σ_ 2 and _ρ_ depend only on the quadratic terms, and therefore, together with _a_ = _b_ = 1 and _c_ = 4, are the same as in Example 6.5.3. To find _µ_ 1 and _µ_ 2, we may compare the first degree terms of the exponents in Equations 6.161 and 6.162. So, we must have that 

**==> picture [316 x 9] intentionally omitted <==**

that is, 

**==> picture [250 x 10] intentionally omitted <==**

**==> picture [129 x 10] intentionally omitted <==**

**==> picture [317 x 36] intentionally omitted <==**

where _C_ = √3 _/(_ 2 _π)_ as in Example 6.5.3, and _A_ is _C_ times the exponential of the constant term in the quadratic expression above, i.e., 

**==> picture [277 x 26] intentionally omitted <==**

Thus, by putting _f (x_ 1 _, x_ 2 _)_ in the form of Equation 6.161, we have shown that _(X_ 1 _, X_ 2 _)_ is a bivariate normal pair and we have found all parameters. ♦ 

> 10 A quadratic form (that is, a polynomial with quadratic terms only) whose coefficients satisfy these conditions is called _positive definite_ , because its values are then positive for any choice of _x_ 1 and _x_ 2. (See any linear algebra text.) 

218 6 Some Special Distributions 

We have another straightforward consequence of Definition 6.5.1: 

**Theorem 6.5.4 (Linear Combinations of Bivariate Normals are Bivariate Normal).** _If X_ 1 _and X_ 2 _form a bivariate normal pair and, for any constants c_ 11 _, c_ 12 _, c_ 21 _, c_ 22 _, d_ 1 _and d_ 2 _satisfying c_ 11[2][+] _[ c]_ 12[2][̸=][ 0] _[,][ c]_ 21[2][+] _[ c]_ 22[2][̸=][ 0] _[ and c]_[11] _[c]_[22][ −] _[c]_[12] _[c]_[21][̸=][ 0] _[, and]_ 

_and_ 

**==> picture [224 x 40] intentionally omitted <==**

_then T_ 1 _and T_ 2 _are a bivariate normal pair, too._ 

_Proof._ Substituting _X_ 1 and _X_ 2 from Equations 6.133 into the definition of _T_ 1 and _T_ 2, we get the latter as linear functions of _Z_ 1 and _Z_ 2, which shows that they are a bivariate normal pair, too. ■ 

**Corollary 6.5.1 (Existence of Independent Linear Combinations).** _If X_ 1 _and X_ 2 _form a bivariate normal pair, then there exist constants c_ 11 _, c_ 12 _, c_ 21 _, c_ 22 _, satisfying c_ 11[2][+] _[ c]_ 12[2][̸=][ 0] _[, c]_ 21[2][+] _[ c]_ 22[2][̸=][ 0] _[ and c]_[11] _[c]_[22][ −] _[c]_[12] _[c]_[21][̸=][ 0] _[, such that]_ 

**==> picture [84 x 9] intentionally omitted <==**

_and_ 

**==> picture [210 x 9] intentionally omitted <==**

_are independent normal random variables._ 

_Proof._ Suppose _X_ 1 and _X_ 2 are given in terms of their parameters _σ_ 1 _>_ 0, _σ_ 2 _>_ 0, _ρ_ , _µ_ 1, _µ_ 2. If _ρ_ = 0, then _X_ 1 and _X_ 2 are themselves independent, and so assume that _ρ_ ̸= 0. Clearly, 

**==> picture [330 x 27] intentionally omitted <==**

If we set, for instance, _c_ 21 = 0, _c_ 11 = _c_ 22 = 1 and _c_ 12 = − _ρσ_ 1 _/σ_ 2, then Cov _(T_ 1 _, T_ 2 _)_ = 0 and the inequalities required of the _ci j_ ’s are also satisfied, and so _T_ 1 and _T_ 2 are independent. There exist infinitely many other solutions as well. One, a rotation, given in Exercise 6.5.5 is especially interesting. ■ 

Definition 6.5.1 can easily be generalized to more than two variables: 

**Definition 6.5.2 (Multivariate Normal Random Variables).** For any integers _m_ , _n_ ≥ 2, let _Z_ 1 _, Z_ 2 _, . . . , Zn_ be independent standard normal random variables and let _ai j_ and _bi_ , for all _i_ = 1 _,_ 2 _, . . . , m_ , _j_ = 1 _,_ 2 _, . . . , n_ , be any constants satisfying _n_ � _j_ =1 _[a] i j_[2][̸=][ 0 for all] _[ i]_[. Then the random variables] 

**==> picture [259 x 29] intentionally omitted <==**

are said to form a multivariate normal _m_ -tuple. 

6.5 Multivariate Normal Random Variables 

219 

Note that the joint distribution of the _Xi_ may be less than _n_ -dimensional. (It is _n_ -dimensional if and only if the matrix _(ai j )_ has rank _n_ .) 

Next, we state some theorems about multivariate normal random variables without proof. 

**Theorem 6.5.5 (Two Linearly Independent Linear Combinations of Independent Normals Are Bivariate Normal).** _Any two of the Xi defined above, say Xi and Xk, form a bivariate normal pair, provided that neither Xi_ − _bi nor Xk_ − _bk is a scalar multiple of the other._ 

**Theorem 6.5.6 (For Multivariate Normal Random Variables Zero Covariances Imply Independence).** _If X_ 1 _, X_ 2 _, . . . , Xm form a multivariate normal m-tuple and_ Cov _(Xi , Xk)_ = 0 _for all i, k, then X_ 1 _, X_ 2 _, . . . , Xm are totally independent._ 

**Theorem 6.5.7 (Density Function of Multivariate Normal Random Variables).** _X_ 1 _, X_ 2 _, . . . , Xm form a multivariate normal m-tuple if and only if their joint density is of the form_ 

**==> picture [315 x 31] intentionally omitted <==**

_where the µi and µk are any constants and the cik are such that the quadratic form_ � _im_ =1 � _mk_ =1 _[c][ik][(][x][i]_[−] _[µ][i][)(][x][k]_[ −] _[µ][k][)][ is positive semidefinite]_[11] _[ and C][is a normalizing] constant._ 

The last theorem could be sharpened by giving an explicit formula for _C_ and relating the _cik_ to the covariances (the _µi_ are the expected values), but even to state these relations would require concepts from linear algebra and the proof would require multivariable calculus. We leave such matters to more advanced books. 

## **Exercises** 

**Exercise 6.5.1.** Show that _Y_ 1 and _Y_ 2 defined by Equations 6.138 are standard normal and Cov _(Y_ 1 _, Y_ 2 _)_ = 0. 

**Exercise 6.5.2.** Let _(X_ 1 _, X_ 2 _)_ be a bivariate normal pair with parameters _µ_ 1 = 2, _µ_ 2 = −1, _σ_ 1 = 3, _σ_ 2 = 2 and _ρ_ = 0 _._ 8. Find 

1. _f (x_ 1 _, x_ 2 _)_ , 

2. _E(X_ 2| _X_ 1 = _x_ 1 _)_ and _E(X_ 1| _X_ 2 = _x_ 2 _)_ , 

3. Var _(X_ 2| _X_ 1 = _x_ 1 _)_ and Var _(X_ 1| _X_ 2 = _x_ 2 _)_ , 

4. _f X_ 2| _X_ 1 _(x_ 2| _x_ 1 _)_ and _f X_ 1| _X_ 2 _(x_ 1| _x_ 2 _)_ , 

5. _f X_ 1 _(x_ 1 _)_ and _f X_ 2 _(x_ 2 _)_ . 

- 11 A quadratic form is positive semidefinite if its value is ≥ 0 for all arguments. For instance, in two dimensions _(x_ + _y)_[2] is positive semidefinite. 

220 6 Some Special Distributions 

**Exercise 6.5.3.** Let _X_ 1 and _X_ 2 have a joint density of the form 

**==> picture [296 x 22] intentionally omitted <==**

where _A_ is an appropriate constant. Show that _(X_ 1 _, X_ 2 _)_ is a bivariate normal pair and find its parameters and _A_ . 

**Exercise 6.5.4.** Show that if _(X, Y )_ has the joint density 

**==> picture [326 x 22] intentionally omitted <==**

which is not bivariate normal, then _X_ and _Y_ have standard normal marginal densities and their covariance is zero, but they are not independent. 

**Exercise 6.5.5.** Let _(X_ 1 _, X_ 2 _)_ be a bivariate normal pair with Cov _(X_ 1 _, X_ 2 _)_ ̸= 0. Show that the rotation 

**==> picture [219 x 25] intentionally omitted <==**

by the angle _θ_ results in independent normal _T_ 1 and _T_ 2 if and only if 

**==> picture [229 x 23] intentionally omitted <==**

**Exercise 6.5.6.** What is the probability that the average score of a randomly selected student in the two exams of Example 6.5.1 will be over 80? 

**Exercise 6.5.7.** What is the 90th percentile score in the second exam of Example 

**Exercise 6.5.8.** The heights and weights of a large number of men were found to have a bivariate normal distribution with _ρ_ = 0 _._ 7. If a randomly selected man’s height from this population is at the third quartile, then what is the percentile rank of the expected value of his weight under this condition? 

**Exercise 6.5.9.** Prove that a pair _(X_ 1 _, X_ 2 _)_ of random variables is bivariate normal if and only if _Y_ = _aX_ 1 + _bX_ 2 is normal for every choice of constants _a_ and _b_ , not both zero. 

**Exercise 6.5.10.** What is the probability of the wife being taller than her husband for a randomly selected couple from the population described in Example 6.5.2 (without any restriction on the husband’s height)? 

**Exercise 6.5.11.** Let _(X_ 1 _, X_ 2 _)_ be a bivariate normal pair with parameters _µ_ 1 = 2, _µ_ 2 = −1, _σ_ 1 = 3, _σ_ 2 = 2 and _ρ_ = 0 _._ 8. Find the parameters and the joint density of _U_ 1 = _X_ 1 + 2 _X_ 2 and _U_ 2 = _X_ 1 − 2 _X_ 2 + 1. 

**7** 

## **The Elements of Mathematical Statistics** 

## **7.1 Estimation** 

In studying probability theory, we always assumed that we knew some probabilities and we computed other probabilities or related quantities from those. On the other hand, in mathematical statistics, we use observed data to compute probabilities or related quantities, or to make decisions or predictions. 

The problems of mathematical statistics are classified as _parametric_ or _nonparametric_ , depending on how much we know or assume about the distribution of the data. In parametric problems, we assume that the distribution belongs to a given family; for instance, that the data are observations of values of a normal random variable, and we want to determine a parameter or parameters, such as _µ_ or _σ_ . In nonparametric problems we make no assumption about the distribution and want to determine either single quantities like _E(X )_ or the whole distribution, i.e., _F(x)_ or _f (x)_ , or use the data for decisions or predictions. 

We begin with some essential terminology. First, we restate and somewhat expand Definition 6.2.3: 

**Definition 7.1.1 (Random Sample, Statistic and Sample Mean).** _n_ independent and identically distributed (abbreviated: i.i.d.) random variables _X_ 1 _, . . . , Xn_ are said to form a random sample of size _n_ from their common distribution. Any function _g(X_ 1 _, . . . , Xn)_ of the sample variables is called a statistic and the particular statistic _X n_ = _(_ 1 _/n)_[�] _Xi_ is called the sample mean. The probability distribution of a statistic is sometimes called a sampling distribution. 

Suppose that the common p.f. or p.d.f. of the _Xi_ is _f (x)_ or, if we want to indicate the dependence on a parameter, _f (x_ ; _θ)_ . We shall denote the joint p.f. or p.d.f. of _(X_ 1 _, . . . , Xn)_ by _fn(_ **x** _)_ or _fn(_ **x** ; _θ)_ , where we use the vector abbreviations **x** = _(x_ 1 _, . . . , xn)_ for the possible values of **X** = _(X_ 1 _, . . . , Xn)_ . We shall use the general notation _θ_ for vector-valued parameters too, for example, for _(µ, σ)_ in the case of normal _Xi_ . 

222 7 The Elements of Mathematical Statistics 

**Definition 7.1.2 (Estimator and Estimate).** Given a random sample **X** whose distribution depends on an unknown parameter _θ_ , a statistic _g(_ **X** _)_ is called an estimator of _θ_ if, for any observed value **x** of **X** , _g(_ **x** _)_ is considered to be an estimate of _θ_ . The estimator _g(_ **X** _)_ is a random variable and, to emphasize its connection to _θ_ , we sometimes denote it by _�_[�] . The observed value _g(_ **x** _)_ is a number (or a vector), which we also denote by[�] _θ_ . 

The most commonly used method for obtaining estimators and estimates is the following. 

**Definition 7.1.3 (Method of Maximum Likelihood).** Consider a random sample **X** whose distribution depends on an unknown parameter _θ_ . For any fixed **x** , the function _fn(_ **x** ; _θ)_ regarded as a function _L(θ)_ of _θ_ , is called the likelihood function of _θ_ . A value[�] _θ_ of _θ_ that maximizes _L(θ)_ is called a maximum likelihood estimate of _θ_ . In many important applications,[�] _θ_ exists, is unique and is a function of **x** . For[�] _θ_ = _g(_ **x** _)_ , we call the random variable _�_[�] = _g(_ **X** _)_ the maximum likelihood estimator of _θ_ . We abbreviate both the maximum likelihood estimate and maximum likelihood estimator as MLE. 

The reasoning behind this method is that among the various possible values of _θ_ the most likely value should be one that makes the probability (or probability density) of the observed **x** as high as possible. For example, consider a sample of just one observation _x_ from a normal distribution with unknown mean _µ_ (the general parameter _θ_ is now _µ_ ) and known _σ_ . If we observe _x_ = 2, then among the p.d.f. curves shown in Figure 7.1, the right-most one, with _µ_ = 2, is the most likely to have generated this _x_ , and so we choose � _µ_ = 2, because that choice gives the highest probability to _X_ being near the observed _x_ = 2. 

Next, we present several examples using the method. 

_Example 7.1.1 (Estimating the Probability of an Event)._ Consider any event _A_ in any probability space and let _p_ denote its unknown probability. Let _X_ be a Bernoulli 

**==> picture [290 x 122] intentionally omitted <==**

**Fig. 7.1.** 

7.1 Estimation 223 

r.v. with parameter _θ_ = _p_ so that _X_ = 1 if _A_ occurs and 0 otherwise. (Such an _X_ is called the _indicator function_ of _A_ .) To estimate _p_ , we perform the underlying experiment _n_ times and observe the corresponding i.i.d. Bernoulli random variables _X_ 1 _, . . . , Xn_ . The p.f. of _Xi_ can be written as 

**==> picture [257 x 13] intentionally omitted <==**

Hence the likelihood function of _p_ is 

**==> picture [294 x 28] intentionally omitted <==**

To find the maximum of _L( p)_ , we may differentiate ln _(L( p))_ : 

**==> picture [269 x 18] intentionally omitted <==**

and 

**==> picture [263 x 24] intentionally omitted <==**

Setting this expression equal to 0, dividing by _n_ and writing _x n_ = _(_ 1 _/n)_[�] _xi_ , we get 

**==> picture [226 x 24] intentionally omitted <==**

This equation gives the critical value _p_ = _x n_ . The second derivative shows that _L_ has a maximum there, as required. Thus, our maximum likelihood estimate of _p_ is � _p_ = _x n_ and the corresponding maximum likelihood estimator is _P_[�] = _X n_ . This estimator has two very desirable properties: 

1. It is _unbiased_ , that is, its expected value is the true (though unknown) value of the parameter: _E(X n)_ = _p_ , by Equation 5.85. 

2. It is _consistent_ , meaning that it converges to _p_ in probability as _n_ →∞, that is, lim _n_ →∞ P _(_ | _X n_ − _p_ | _< ε)_ = 1, by the law of large numbers, Theorem 5.2.7. 

_Example 7.1.2 (Estimating the Mean of a Normal Distribution with Known Variance)._ For a random sample from an _N (µ, σ_[2] _)_ distribution with known _σ_ and unknown _µ_ , the likelihood function of _µ_ is 

**==> picture [322 x 40] intentionally omitted <==**

Clearly, this function takes on its maximum when 

**==> picture [221 x 27] intentionally omitted <==**

224 7 The Elements of Mathematical Statistics 

is minimum. Differentiating and setting _g_[′] _(µ)_ to zero, we get 

**==> picture [239 x 27] intentionally omitted <==**

from which 

**==> picture [203 x 28] intentionally omitted <==**

Hence _µ_ = _(_ 1 _/n)_[�] _xi_ = _x n_ is the critical value of _µ_ . Since _g_[′′] _(µ)_ = _n/σ_[2] _>_ 0, the function _g_ has a minimum and the function _L_ , a maximum at � _µ_ = _x n_ . 

Thus, again, the maximum likelihood estimate is _x n_ and the maximum likelihood estimator is _M_[�] = _X n_ , with the same two properties that were mentioned at the end of the preceding example. 

_Example 7.1.3 (Estimating the Mean and Variance of a Normal Distribution)._ For a random sample from an _N (µ, σ_[2] _)_ distribution with unknown _µ_ and _σ_ , the likelihood function is a function of two variables, or, in other words, the parameter _θ_ may be regarded as the two-dimensional vector _(µ, σ_[2] _)_ or as _(µ, σ)_ . Thus 

**==> picture [336 x 39] intentionally omitted <==**

Now, we need to set the two partial derivatives of _L_ equal to zero, and solve the resulting two equations simultaneously. The solution of _∂ L/∂µ_ = 0 turns out to be independent of _σ_ and exactly the same as in the previous example. So, we get � _µ_ = _x n_ again. 

To solve _∂ L/∂σ_ = 0, we use logarithmic differentiation: 

**==> picture [279 x 27] intentionally omitted <==**

and 

**==> picture [263 x 27] intentionally omitted <==**

which yields 

**==> picture [225 x 33] intentionally omitted <==**

Using the second derivative test for functions of two variables, we could show that _L_ has a maximum at these values of _µ_ and _σ_ . 

7.1 Estimation 225 

Hence the MLE of the standard deviation is 

**==> picture [228 x 33] intentionally omitted <==**

We leave it as an exercise to show that the MLE _σ_[�][2] of the variance equals � _σ_[2] . Next, we are going to show that the corresponding estimator 

**==> picture [219 x 28] intentionally omitted <==**

of the variance is biased. ( _�_[�][2] is called _the sample variance_ and _�_[�] _the sample standard deviation._ ) 

Let us first reformulate the sum in the above expression: 

**==> picture [266 x 28] intentionally omitted <==**

Substituting[�] _i[n]_ =1 _[X][i]_[=] _[ n] X n_ in the middle term on the right-hand side, we get 

**==> picture [237 x 28] intentionally omitted <==**

Hence 

**==> picture [276 x 31] intentionally omitted <==**

Using Equations 5.72 and 5.85, we obtain 

**==> picture [317 x 63] intentionally omitted <==**

As the above formula shows, we can define an unbiased estimator of the variance by 

**==> picture [252 x 28] intentionally omitted <==**

and this is the estimator used by most statisticians, together with the corresponding estimate � _v_ instead of � _σ_[2] . In fact, many books call this _V_[�] the sample variance, and most statistical calculators have keys for both � _v_ and � _σ_[2] . For large _n_ , the two estimates 

226 7 The Elements of Mathematical Statistics 

differ by very little, and the choice is really arbitrary anyway. In principle, however, � _σ_[2] seems more natural and, although _V_[�] is an unbiased estimator of the variance, � _V_ � is not an unbiased estimator of the standard deviation.[1] 

_Example 7.1.4 (Estimating the Upper Bound of a Uniform Distribution)._ Let _X_ be uniform on the interval [0 _, θ_ ], with the value of the parameter _θ_ unknown. Then the p.f. of _X_ is given by 

**==> picture [231 x 30] intentionally omitted <==**

and so the likelihood function is given by 

**==> picture [265 x 31] intentionally omitted <==**

Since 1 _/θ[n]_ is a decreasing function of _θ_ , its maximum occurs at the smallest value of _θ_ that the inequalities _xi_ ≤ _θ_ allow. (Recall from calculus that the maximum of a continuous function on a closed interval may occur at an endpoint of the interval, rather than at a critical point.) Thus the MLE estimate of _θ_ must be the largest observed value _xi_ , that is, 

**==> picture [214 x 13] intentionally omitted <==**

Note, however, the curious fact that if _X_ were defined to be uniform on the open interval _(_ 0 _, θ)_ rather than on the closed interval, then the MLE would not exist, because then we would have to maximize _L(θ)_ subject to the conditions 0 _< xi < θ_ and so max{ _x_ 1 _, . . . , xn_ } would not be a possible value for _θ_ . ♦ 

For all its many successes and popularity, the method of maximum likelihood does not always work. In some cases the maximum does not exist or is not unique. 

Often another method, the _method of moments_ is used to find estimators. This method consists of expressing a parameter as a function of the moments of the r.v. and using the same function of the sample moments as an estimator of the parameter. 

_Example 7.1.5 (Estimating the Parameter of an Exponential Distribution)._ Consider an exponential r.v. _X_ with parameter _λ_ . Then, by Example 5.1.4, _λ_ = 1 _/E(X )_ . Hence, according to the method of moments, we estimate _λ_ by _�_[�] = 1 _/X n_ . On the other hand, by Equation 5.77, _λ_ = 1 _/SD(X )_ as well, and so we could estimate _λ_ by 1 _/�_[�] also. 

_Example 7.1.6 (Estimating the Parameter of a Poisson Distribution)._ Consider a Poisson r.v. _X_ with parameter _λ_ . Then, by Theorem 6.1.2 _λ_ = _E(X )_ = Var _(X )_ . Thus, the method of moments suggests the estimator _�_[�] = _X n_ or _�_[�] = _�_[�][2] . ♦ 

> 1 The requirement that an estimator be unbiased can lead to absurd results. See M. Hardy, An illuminating counterexample, _Am. Math. Monthly_ **110** (2003) 234–238. 

7.1 Estimation 227 

Another popular method for obtaining estimators is based on Bayes’ theorem, but we shall not discuss it here. 

On the other hand, even the best estimator can be off the mark. For instance, if we toss a fair coin, say, ten times, we may easily get six heads, and so by Example 7.1.1 we would estimate _p_ as 0.6. Consequently, we want to know how much confidence we can have in such an estimate. This question is usually answered by constructing intervals around the estimate so that these intervals cover the true value of the parameter with a given high probability. In other words, we construct interval estimates instead of point estimates. 

_Example 7.1.7 (Interval Estimates of the Mean of a Normal Distribution with Known Variance)._ Let _Xi_ be i.i.d. _N (µ, σ_[2] _)_ random variables for _i_ = 1 _, . . . , n_ . Then, by Corollary 6.2.3, the sample mean _X n_ is _N (µ, σ_[2] _/n)_ , and so 

**==> picture [236 x 31] intentionally omitted <==**

for any _c >_ 0, or, equivalently, 

**==> picture [270 x 25] intentionally omitted <==**

If we assume that _σ_ is known and _µ_ is unknown, then Equation 7.25 can be interpreted as saying that the random interval _(X n_ − _c(σ/_[√] _n), X n_ + _c(σ/_ ~~[√]~~ _n))_ contains the unknown, but fixed, parameter _µ_ with probability 2 _�(c)_ −1. We must emphasize that this statement is different from our usual probability statements in which we are concerned with a random variable falling in a fixed interval. Here the _µ_ is fixed and the endpoints of the interval are random variables, because _X n_ is a statistic computed from a random sample. 

Now, if we observe a value _x n_ of _X n_ , then the fixed, and no longer random, interval 

**==> picture [222 x 25] intentionally omitted <==**

is called a _confidence interval_ for _µ_ with _confidence coefficient_ or _level γ_ = 2 _�(c)_ − 1, or a 100 _γ percent confidence interval_ . We cannot say that _µ_ falls in this interval with _probability γ_ , because neither _µ_ nor the interval is random; this is why we use the word “confidence” rather than “probability.” The corresponding probability statement, Equation 7.25 implies that if we observe many such confidence intervals from different samples, that is, with different observed values for _x n_ , then approximately 100 _γ_ percent of them will contain _µ_ . Whether a single such interval will contain _µ_ or not, we usually cannot say. What we can always say is that, by its definition, our interval is a member of a large set of similar potential intervals, 100 _γ_ percent of which do contain _µ_ . 

It was natural for us to start our discussion of confidence intervals with an arbitrary value for _c_ , but, in applications, it is more common to start with given confidence coefficients _γ_ . Then _c_ can be computed as 

228 7 The Elements of Mathematical Statistics 

**==> picture [209 x 25] intentionally omitted <==**

Thus, for instance, if we want a 95% confidence interval for _µ_ , then _γ_ = 0 _._ 95 yields _c_ = _�_[−][1] _(_ 1 _._ 95 _/_ 2 _)_ = _�_[−][1] _(_ 0 _._ 975 _)_ ≈ 1 _._ 96, that is, _c_ will be the 97.5th percentile of the standard normal distribution, which is approximately 1.96. Hence, for an observed sample mean _x n_ , the interval _(x n_ − 1 _._ 96 _(σ/_[√] _n), x n_ + 1 _._ 96 _(σ_ ~~[√]~~ _n))_ is a 95% confidence interval for _µ_ . ♦ 

We generalize the concepts introduced in the above example as follows: 

**Definition 7.1.4 (Confidence Intervals).** Consider a random sample **X** whose distribution depends on an unknown parameter _θ_ and two statistics _A_ = _g_ 1 _(_ **X** _)_ and _B_ = _g_ 2 _(_ **X** _)_ with _A < B_ . If _a_ and _b_ are any observed values of _A_ and _B_ and P _(A < θ < B)_ = _γ_ , then _(a, b)_ is called a 100 _γ_ percent confidence interval for _γ_ and _γ_ the confidence coefficient or level of the interval _(a, b)_ .[2] If _A_ = −∞ or _B_ = ∞, then _(_ −∞ _, b)_ and _(a,_ ∞ _)_ are called one-sided confidence intervals. 

The construction in Example 7.1.7 of confidence intervals for the mean of a normal distribution can be used for the mean of other distributions, or with unknown _σ_ , in the case of _large samples_ , when the CLT is applicable. In the case _σ_ is unknown, we just use � _σ_ from Equation 7.14 in Equation 7.25. 

_Example 7.1.8 (Confidence Intervals for the Probability of an Event)._ As in Example 7.1.1, consider any event _A_ in any probability space and let _p_ denote its unknown probability. Let _X_ be a Bernoulli r.v. with parameter _p_ so that _X_ = 1 if _A_ occurs and 0 otherwise. To estimate _p_ , we perform the underlying experiment _n_ times and observe the corresponding i.i.d. Bernoulli random variables _X_ 1 _, . . . , Xn_ . As in Example 7.1.1, let _P_[�] = _X n_ and � _p_ = _x n_ . We use the sample variance (Equation 7.15) as the estimator of the variance of _X_ . In the present case,[�] _i[n]_ =1 _[X] i_[2][=][ �] _i[n]_ =1 _[X][i]_[because] each _Xi_ is 0 or 1, and so 

**==> picture [265 x 60] intentionally omitted <==**

Having observed the values _x_ 1 _, . . . , xn_ , we use the corresponding estimate 

**==> picture [200 x 13] intentionally omitted <==**

of _σ_[2] . Notice that this estimate is the same as that which we would get by replacing _p_ in Equation 5.86 by � _p_ . 

> 2 Some people use a slightly different terminology. They call the random interval _(A, B)_ a confidence interval and _(a, b)_ its observed value. 

7.1 Estimation 229 

� Now, if _n_ is large, then, by the deMoivre–Laplace theorem, the distribution of _P_ = _X n_ is approximately normal, and so, for any _c >_ 0, the interval 

**==> picture [252 x 31] intentionally omitted <==**

from Example 7.1.7 is an approximate confidence interval for _p_ with confidence level _γ_ = 2 _�(c)_ − 1, provided both endpoints lie between 0 and 1. 

If one of the endpoints lies outside [0 _,_ 1], then, since _p_ is a probability, we use � � � a one-sided confidence interval. For instance, if _p_ + _c_[√] [ _p(_ 1 − _p)/n_ ] _>_ 1, then the interval 

**==> picture [219 x 31] intentionally omitted <==**

is an approximate confidence interval for _p_ with confidence level _γ_ = 1 − _�(_ − _c)_ = _�(c)_ , because 

**==> picture [316 x 58] intentionally omitted <==**

As can be seen from the general definition, a confidence interval does not have to be symmetric about the estimate. In the examples above, however, the symmetric confidence interval was the shortest one. On the other hand, in some applications, we are interested in one-sided confidence intervals, as in the example below. 

_Example 7.1.9 (Voter Poll)._ Suppose a politician obtains a poll that shows that 52% of 400 likely voters, randomly selected from a much larger population, would vote for him. What confidence can he have that he would win the election, assuming that there are no changes in voter sentiment until election day? 

We need the same setup as in Example 7.1.8. We know the sample size _n_ and the � proportion _p_ of favorable voters in the sample and want to find the confidence level of the winning interval[3] _(_ 0 _._ 50 _,_ ∞ _)_ for the proportion _p_ of favorable voters in the voting population. 

The normal approximation gives 

**==> picture [224 x 31] intentionally omitted <==**

for any _c >_ 0, or, equivalently, 

> 3 Of course, a probability cannot be greater than 1, and so the upper limit of the interval should be 1 rather than ∞, but the normal approximation gives only a minuscule probability to the _(_ 1 _,_ ∞ _)_ interval, and we may therefore ignore this issue. 

230 7 The Elements of Mathematical Statistics 

**==> picture [229 x 25] intentionally omitted <==**

� � � � � � Thus, with _p_ = _x n_ and � _σ_[2] = _p(_ 1 − _p)_ , the interval _( p_ − _c_ ~~[√]~~ _p(_ 1 − _p)/n,_ ∞ _)_ is a _γ_ = _�(c)_ level confidence interval for _p_ . 

From the given data, � _p_ = 0 _._ 52 and _n_ = 400 and so 

**==> picture [274 x 31] intentionally omitted <==**

The politician wants to know the confidence level of the _(_ 0 _._ 50 _,_ ∞ _)_ interval. Thus, we need to solve 0 _._ 52 − 0 _._ 02498 _c_ = 0 _._ 50, which results in _c_ = 0 _._ 80 and _γ_ = _�(_ 0 _._ 80 _)_ = 0 _._ 788. Thus, by this poll, he can have approximately 78.8% confidence in winning the election. 

## **Exercises** 

**Exercise 7.1.1.** In Equation 7.10 replace _σ_[2] by _v_ and differentiate with respect to _v_ to show that the MLE _σ_[�][2] = � _v_ of the variance equals � _σ_[2] . 

**Exercise 7.1.2.** Find the MLE for the parameter _λ_ of an exponential r.v. 

**Exercise 7.1.3.** Show that � _σ_[2] , as given by Equation 7.14 for a normal r.v. _X_ and _n_ distinct values _x_ 1 _, . . . , xn_ , equals the variance of a discrete r.v. _X_[∗] with _n_ distinct, equally likely possible values _x_ 1 _, . . . , xn_ . 

**Exercise 7.1.4.** Find the MLE[�] _λ_ for the parameter _λ_ of a Poisson r.v. (Note that this MLE does not exist if all observed values equal 0.) 

**Exercise 7.1.5.** Let _X_ be a continuous r.v. whose p.d.f., for _λ >_ 0, is given by 

**==> picture [236 x 30] intentionally omitted <==**

(a) Find the MLE for the parameter _λ_ . 

(b) Find an estimator for _λ_ by the method of moments. ( _Hint:_ First compute _E(X ).)_ 

**Exercise 7.1.6.** Let _X_ be uniform on the interval [ _θ_ 1 _, θ_ 2]. Find the MLE’s of _θ_ 1 and _θ_ 2. ( _Hint:_ The extrema occur at the endpoints of an interval.) 

**Exercise 7.1.7.** Let _X_ be uniform on the interval _(_ 0 _, θ)_ . Show that 

**==> picture [146 x 10] intentionally omitted <==**

is an unbiased estimator of _θ_ . 

7.2 Testing Hypotheses 

231 

**Exercise 7.1.8.** A random sample of 50 cigarettes of a certain brand is tested for nicotine content. The measurements result in a sample mean � _µ_ = 20mg and sample � SD _σ_ = 4mg. Find 90, 95 and 99% confidence intervals for the unknown mean nicotine content _µ_ of this brand, using the normal approximation. 

**Exercise 7.1.9.** A random sample of 500 likely voters in a city is polled and 285 are found to be Democrats. Find 90, 95 and 99% approximate confidence intervals for the percentage of Democrats in the city. 

**Exercise 7.1.10.** In a certain city, the mathematics SAT scores of a random sample of 100 students are found to have mean � _µ_ 1 = 520 in 2002, and of another random � � sample of 100 students, _µ_ 2 = 533 in 2003, with the same SD � _σ_ 1 = _σ_ 2 = 60 in both years. The question is whether there is a real increase in the average score _for the whole city_ , or is the increase due only to chance fluctuation in the samples. Find the confidence level of the one-sided confidence interval _(_ 0 _,_ ∞ _)_ for the difference _µ_ = _µ_ 2 − _µ_ 1. Use the normal approximation and � _σ_[2] = � _σ_ 1[2][+][ �] _[σ]_ 2[ 2][. What conclusions] can you draw from the result? 

## **7.2 Testing Hypotheses** 

In many applications, we do not need to estimate the value of a parameter _θ_ , we just need to decide in which of two nonoverlapping sets, _�_ 0 or _�A_ it is likely to lie. The assumption that it falls in _�_ 0 is called the _null hypothesis H_ 0 and the assumption that it falls in _�A_ , the _alternative hypothesis HA_ . 

Often, we want to test some treatment of the population under study, and then the null hypothesis corresponds to the assumption that the treatment has no effect on the value of the parameter, while the alternative hypothesis corresponds to the assumption that the treatment has an effect. In other cases, we may compare two groups and then the null hypothesis corresponds to the assumption that there is no difference between certain parameters for the two groups, while the alternative hypothesis corresponds to the assumption that there is a difference. Based on a test statistic _Y_ from sample data, we wish to accept one of these hypotheses for the population(s), and reject the other. In this section, we consider only one-point sets for _H_ 0 of the form _�_ 0 = { _θ_ 0}. Such a hypothesis is called _simple_ . Any hypothesis that corresponds to more than one _θ_ value is called _composite_ . _HA_ is mostly considered to be composite, with _�A_ of the form { _θ_ | _θ < θ_ 0}, { _θ_ | _θ > θ_ 0} or { _θ_ | _θ_ ̸= _θ_ 0}. The distribution of a test statistic _Y_ under the assumption _H_ 0 is called its _null-distribution_ . 

_Example 7.2.1 (Cold Remedy)._ Suppose a drug company wants to test the effectiveness of a proposed new drug for reducing the duration of the common cold. The drug is given to _n_ = 100 randomly selected patients at the onset of their symptoms. Suppose that the length of the illness in untreated patients has mean _µ_ 0 = 7 days and SD _σ_ = 1 _._ 5 days. Let _X_ denote the average length of the cold in a sample of 100 treated patients and, say, we observe _X_ = 5 _._ 2 in the actual sample. This example fits in the general scheme by the identifications _θ_ = _µ_ and _Y_ = _X_ . 

232 7 The Elements of Mathematical Statistics 

The question is: Is this reduction just chance variation due to randomness in the sample, or is it real, that is, due to the drug? In other words, we want to decide whether the result _X_ = 5 _._ 2 is more likely to indicate that the sample comes from a _population_ with mean _µ_ = 7, or one with reduced mean _µ <_ 7. (One may think of this population as the millions of possible users of this drug. Would they see a reduced duration on average?) More precisely, assuming that _X_ is normally distributed (by the CLT, even if the individual durations are not) with SD _σ/_[√] _n_ , but with an unknown mean _µ_ , we want to decide, based on the observed value of the estimator _X_ of _µ_ , which of the hypotheses _µ_ = _µ_ 0 or _µ < µ_ 0 to accept. The first of these conditions is _H_ 0 and the second one is _HA_ . (To be continued.) 

_Example 7.2.2 (Weight Reduction)._ We want to test the effectiveness of a new drug for weight reduction and administer it, say, to a random sample of 36 adult women for a month. Let _X_ denote the average weight loss (as a positive value) of these women from the beginning to the end of the month and _�_[�] the sample SD of the weight losses. Suppose we observe _X_ = 1 _._ 5 lbs. and _�_[�] = 4 lbs. By the CLT we assume that _X_ , the average weight loss of women in samples of size 36, is normally distributed and we estimate _σ_ by the observed value of � _σ_ = 4 lbs. The mean weight loss _µ_ (of a hypothetical population, from which the sample is drawn) is unknown and we want to decide whether the observed _X_ value supports the null hypothesis _µ_ = 0, that is, whether the observed average weight reduction is just chance variation due to randomness in the sample, or it supports the alternative hypothesis _µ >_ 0, that the reduction is real, i.e., caused by the drug. (To be continued.) ♦ 

Now, how do we decide which hypothesis to accept and which to reject? We use a test statistic _Y_ , like _X_ in the examples above, which is an estimator of the unknown parameter _θ_ , and designate a set _C_ such that we reject _H_ 0 and accept _HA_ when the observed value of _Y_ falls in _C_ , and accept _H_ 0 and reject _HA_ otherwise. We allow no third choice. This procedure is called a _(statistical) test_ and the set _C_ is called the _rejection region_ (we reject _H_ 0) _or the critical region of the test._[4] 

The set _C_ is usually taken to be an interval of the type [ _c,_ ∞ _)_ or _(_ −∞ _, c_ ] or the union of two such intervals. Which of these types of sets is used as _C_ , is determined by the alternative hypothesis. If _HA_ is of the form _µ < µ_ 0, as in Example 7.2.1, then _HA_ is supported by small values of _X_ , and so we take _C_ to be of the form _(_ −∞ _, c_ ]. On the other hand, as in Example 7.2.2, if _HA_ is of the form _µ > µ_ 0, then _HA_ is supported by large values of _X_ , and so we take _C_ to be of the form [ _c,_ ∞ _)_ . Finally, if _HA_ is of the form _µ_ ̸= _µ_ 0, then we take _C_ = [ _µ_ 0 + _c,_ ∞ _)_ ∪ _(_ −∞ _, µ_ 0 − _c_ ]. (In this section we assume that _H_ 0 is of the form _µ_ = _µ_ 0.) 

To complete the description of a test, we still need to determine the value of the constant _c_ in the definition of the critical region. We determine _c_ from the probability of making the wrong decision. 

There are two types of wrong decisions that we can make: Rejecting _H_ 0, when it is actually true, which is called an _error of type 1_ , and accepting _H_ 0 when _HA_ is true, 

> 4 In some books the rejection region is defined to be the set in the _n_ -dimensional space of sample data that corresponds to _C_ . 

7.2 Testing Hypotheses 

233 

which is called an _error of type 2_ . In the examples above, a type 1 error would mean that we accept an ineffective drug, while a type 2 error would mean that we reject a good drug. The usual procedure is to prescribe a small value _α_ for the probability of an error of type 1 and devise a test, that is, a rejection region _C_ , such that the probability of _Y_ falling in _C_ is _α_ , if _H_ 0 is true. The probability _α_ of a type 1 error is called the _level of significance_ of our test. Thus 

**==> picture [244 x 13] intentionally omitted <==**

_α_ is traditionally set to be 5% or 1%, and then, knowing the distribution of _X_ when _H_ 0 is true, we use Equation 7.36 to determine the set _C_ . 

For _α_ = 5%, we call the observed value of _Y_ , if it does fall in _C_ , _statistically significant_ , and if _α_ is set at 1% and _Y_ is observed to fall in _C_ , then we call the result (that is, the observed value of _Y_ , supporting _HA) highly significant_ . 

In most cases, statistical tests are based on consideration of type 1 errors alone, as described above. The reason for this is, that we usually want to prove that a new procedure or drug is effective and we publish or use it only if the statistical test rejects _H_ 0. But in that case we can commit only a type 1 error, i.e., we reject _H_ 0 wrongly. In fact, most medical or psychological journals will accept only statistically significant results. 

Nevertheless in some situations we want or have to accept _H_ 0 and then type 2 errors may arise. We shall discuss them in the next section. 

We are now ready to set up the tests for our earlier examples. 

_Example 7.2.3 (Cold Remedy, Continued)._ Our test statistic is _X_ , which we take to be a normal r.v., since _n_ is sufficiently large for the CLT to apply. Because of this use of the CLT, a test of this kind is called a _large-sample Z-test_ . 

We are interested in the probability of a type 1 error, that is, of wrongly rejecting _H_ 0 : _µ_ = 7, that the drug is worthless, when it actually _is_ worthless. So, we assume that _H_ 0 is true and take the parameters of the distribution of _X_ to be _µ_ 0 and _σ/_[√] _n_ , which in this case are 7 and 1 _._ 5 _/_ ~~√~~ 100 = 0 _._ 15, respectively. Since _HA_ is of the form _µ < µ_ 0, we take the rejection region to be of the form _(_ −∞ _, c_ ], that is, we reject _H_ 0 if _X_ ≤ _c_ . We determine _c_ from the requirement 

**==> picture [207 x 13] intentionally omitted <==**

Setting _α_ = 1%, we have 

**==> picture [284 x 31] intentionally omitted <==**

Hence 

**==> picture [228 x 22] intentionally omitted <==**

and 

234 7 The Elements of Mathematical Statistics 

**==> picture [224 x 9] intentionally omitted <==**

Thus, the observed value _X_ = 5 _._ 2 is ≤ _c_ , and this result is highly significant. In other words, the null hypothesis, that the result is due to chance, is rejected, and the drug is declared effective. (Whether the reduction of the mean length of the illness from 7 to 5.2 days is important or not, is a different matter, for which statistical theory has nothing to say. We must not mistake statistical significance for importance. The terminology is misleading: A highly significant result may be quite unimportant; its statistical significance just means that the effect is very likely real and not just due to chance.) 

_Example 7.2.4 (Weight Reduction, Continued)._ Our test statistic is again _X_ , which we assume to be normal with mean _µ_ 0 = 0 and SD � _σ/_ ~~[√]~~ _n_ = 4 _/_ 6. Since _HA_ is of the form _µ > µ_ 0, we take the rejection region to be of the form [ _c,_ ∞ _)_ , that is, we reject _H_ 0 if _X_ ≥ _c_ . We determine _c_ from the requirement 

**==> picture [198 x 10] intentionally omitted <==**

Setting _α_ = 1%, we have 

**==> picture [304 x 31] intentionally omitted <==**

Hence 

**==> picture [223 x 20] intentionally omitted <==**

and 

**==> picture [218 x 9] intentionally omitted <==**

Thus, the observed value _X_ = 1 _._ 5 is _< c_ , and this result is not highly significant. At this 1% level, we accept _H_ 0. 

On the other hand, setting _α_ = 5%, we determine _c_ from 

**==> picture [306 x 31] intentionally omitted <==**

and we get 

**==> picture [226 x 20] intentionally omitted <==**

and 

**==> picture [220 x 10] intentionally omitted <==**

Thus, the observed value _X_ = 1 _._ 5 is ≥ _c_ , and so this result is significant, though, as we have seen above, not highly significant. 

In other words, the null hypothesis, that the result is due to chance, is rejected at the _α_ = 5% level but accepted at the _α_ = 1% level. The drug may be declared probably effective, but perhaps more testing, i.e., a larger sample is required. ♦ 

7.2 Testing Hypotheses 235 

Presenting the result of a test only as the rejection or acceptance of the null hypothesis at a certain level of significance, does not make full use of the information available from the observed value of the test statistic. For instance, in this example, the observed value _X_ = 1 _._ 5 was very close to the _c_ = 1 _._ 55 value required for a highly significant result, but this information is lost if we merely report what happens at the 1% and 5% levels. In order to convey the maximum amount of information available from an observation, we usually report the lowest significance level at which the observation would lead to a rejection of _H_ 0. Thus, we report P _(X_ ≥ _c_ | _H_ 0 _)_ for the observed value _c_ of _X_ . This probability is called the _observed significance level_ or _P-value of the result_ . In this case, it is 

**==> picture [323 x 31] intentionally omitted <==**

In general, we make the following definition: 

**Definition 7.2.1 (P-Value).** The observed significance level or P-value of a result involving a test statistic _Y_ is defined as P _(Y_ ∈ _C_ | _H_ 0 _)_ with the critical region _C_ being determined by the observed value _c_ of _Y_ . 

In Example 7.2.1, for instance, with _c_ = 5 _._ 2, the P-value is 

**==> picture [302 x 31] intentionally omitted <==**

which calls for the rejection of _H_ 0 with virtual certainty, in contrast to the relatively anemic 1% obtained above in the weight reduction example. 

We summarize the _Z_ -test in the following definition: 

**Definition 7.2.2 (** _**Z**_ **-Test).** We use this test for the unknown mean _µ_ of a population if we have (a) a random sample of any size from a normal distribution with known _σ_ or (b) a large random sample from any distribution so that _X_ is nearly normal by the CLT. The null hypothesis is _H_ 0: _µ_ = _µ_ 0, where _µ_ 0 is the _µ_ -value we want to test against one of the alternative hypotheses _HA_ : _µ > µ_ 0, _µ < µ_ 0, or _µ_ ̸= _µ_ 0. The test statistic is 

**==> picture [195 x 24] intentionally omitted <==**

in case (a), and 

**==> picture [195 x 24] intentionally omitted <==**

in case (b), where � _σ_ is given by Equation 7.14. Let _z_ denote the observed value of _Z_ , i.e., the value computed from the actual sample as _z_ = _(x_ − _µ_ 0 _)/(σ/_ ~~[√]~~ _n)_ or � _z_ = _(x_ − _µ_ 0 _)/(σ/_ ~~[√]~~ _n)_ , where _x_ is the observed value of the random variable _X_ . 

236 7 The Elements of Mathematical Statistics 

Then, for _HA_ : _µ < µ_ 0 the P-value is _�(z)_ , for _HA_ : _µ > µ_ 0 the P-value is 1 − _�(z)_ , and for _HA_ : _µ_ ̸= _µ_ 0 the P-value is 2 _(_ 1 − _�(_ | _z_ | _))_ . We reject _H_ 0 if the P-value is small and accept it otherwise. 

_Example 7.2.5 (Testing Fairness of a Coin; a Two-Tailed Test)._ Suppose we want to test whether a certain coin is fair or not. We toss it _n_ = 100 times and use the relative frequency _X_ of heads obtained as our test statistic. We want to find the rejection region that results in a level of significance _α_ = 0 _._ 05. 

_X_ is binomial, but by the CLT we can approximate its distribution with a normal distribution having parameters _µ_ = _p_ = P _(H )_ and _σ_ = ~~[√]~~ _pq/_ 100. The hypotheses we want to test are _H_ 0 : _p_ = 0 _._ 5 and _HA_ : _p_ ̸= 0 _._ 5. Thus, for _H_ 0, _σ_ = ~~[√]~~ _(_ 1 _/_ 2 _)_ · _(_ 1 _/_ 2 _)_ · _(_ 1 _/_ 100 _)_ = 0 _._ 05. The rejection region should be of the form _C_ = _(_ −∞ _,_ 0 _._ 5 − _c_ ] ∪ [0 _._ 5 + _c,_ ∞ _)_ = _(_ 0 _._ 5 − _c,_ 0 _._ 5 + _c)_ . The requirement _α_ = 0 _._ 05 translates into finding _c_ such that 

**==> picture [288 x 47] intentionally omitted <==**

or 

**==> picture [208 x 20] intentionally omitted <==**

Hence _c/_ 0 _._ 05 ≈ 1 _._ 96 and _c_ ≈ 0 _._ 098. So, we accept _H_ 0, that is, declare the coin fair, if _X_ falls in the interval _(_ 0 _._ 402 _,_ 0 _._ 598 _)_ , and reject _H_ 0 otherwise. ♦ 

In many statistical tests, we have to use distributions other than the normal, as in the next example. 

_Example 7.2.6 (Sex Bias in a Jury)._ Suppose the 12 members of a jury are randomly selected from a large pool of potential jurors consisting of an equal number of men and women, and the jury ends up with 3 women and 9 men. We wish to test the hypothesis _H_ 0 that the probability _p_ of selecting a woman is _p_ 0 = 1 _/_ 2, versus the alternative _HA_ that _p <_ 1 _/_ 2. Note that _H_ 0 means that the jury is randomly selected from the general population, about half of which consists of women, and _HA_ means that the selection is done from a subpopulation from which some women are excluded. 

The test statistic we use is the number _X_ of women in the jury. This _X_ is binomial and, under the assumption _H_ 0, it has parameters _n_ = 12 and _p_ 0 = 1 _/_ 2. The rejection region is of the form { _x_ ≤ _c_ } and, to obtain the P-value for the actual jury, we must use _c_ = 3. Thus, the P-value is 

**==> picture [256 x 30] intentionally omitted <==**

So, although the probability is low, it is possible that there was no sex bias in this jury selection and we accept the null hypothesis. To be more certain, one way or the other, we would have to examine more juries selected by the same process. ♦ 

7.2 Testing Hypotheses 

237 

In cases where the sample is small, the distribution is unknown and the evidence seems to point very strongly against the null hypothesis, we may use Chebyshev’s inequality to estimate the P-value, as in the next example. 

_Example 7.2.7 (Age of First Marriage in Ancient Rome)._ Lelis, Percy and Verstraete[5] studied the ages of Roman historical figures at the time of their first marriage. They did this to refute earlier improbably high age estimates that were based on funerary inscriptions. Others had found that for women, the epitaphs were written by their fathers up to an average age of 19 and after that by their husbands, and jumped to the conclusion that women first married at an average age of 19. (A similar estimate of 26 was obtained for men.) 

From the historical record, the ages at first marriage of 26 women were 11, 12, 12, 12, 12, 13, 13, 13, 13, 13, 14, 14, 14, 14, 14, 14, 15, 15, 15, 15, 15, 15, 16, 16, 17, 17. 

The mean of these numbers is 14 _._ 0 and the standard deviation is 1 _._ 57. 

A random sample of size 26, is just barely large enough to assume that the average is normally distributed with standard deviation 1 _._ 57 _/_ ~~√~~ 26 ≈ 0 _._ 31, nevertheless, we first assume this, but then obtain another estimate without this assumption as well. 

This sample, however, is a sample of convenience. We may assume though that it is close to a random sample, at least from the population of upper class women. We also assume that marriage customs remained steady during the centuries covered. (For this reason, we omitted three women for whom records were available from the Christian era.) 

We take the null hypothesis to be that the average is 19, and the alternative hypothesis to be that it is less. With the above assumptions, we can compute the P-value, that is, the probability that the mean in the sample turns out to be 14 or less if the population mean is 19, as 

**==> picture [298 x 31] intentionally omitted <==**

Thus, the null hypothesis must be rejected with practical certainty, unless the assumptions can be shown to be invalid. 

The ridiculously low number we obtained, depends heavily on the validity of the normal approximation, which is questionable. We can avoid it and compute an estimate for the P-value by using Chebyshev’s inequality (see Theorem 5.2.6) instead, which is valid for any distribution. Using the latter, we have P _(_ | _X n_ − _µ_ | _> ε)_ = P _(_ | _X n_ − 19| _>_ 5 _)_ ≤ _σ_[2] _/nε_[2] ≈ 1 _._ 57[2] _/_ 26 · 5[2] ≈ 3 _._ 8 × 10[−][3] . This estimate, though very crude (in the sense that the true P-value is probably much lower), is much more reliable than the one above, and it is still sufficiently small to enable us to conclude that the null hypothesis, of an average age 19 at first marriage, is untenable. 

> 5 A. A. Lelis, W. A. Percy and B. C. Verstraete, _The Age of Marriage in Ancient Rome_ (The Edwin Mellen Press, 2003) 

238 7 The Elements of Mathematical Statistics 

So, how can one explain the evidence of the tombstones? Apparently, people were commemorated by their fathers if possible, whether they were married or not at the time of their deaths, and only after the death of the father (who often died fairly young) did this duty fall to the spouse. ♦ 

In many applications we analyze the difference of paired observations. For instance, the difference in the blood pressure of people before and after administering a drug can be used to test the effectiveness of the drug. Similarly, differences in twins (both people and animals) are often used to investigate effects of drugs, when one twin is treated and the other is not. The genetic similarity of the twins ensures that the observed effect is primarily due to the drug and not to other factors. 

_Example 7.2.8 (Smoking and Bone Density)._ The effect of smoking on bone density was investigated by studying pairs of twin women.[6] A reduction in bone density is an indicator of osteoporosis, a serious disease mainly of elderly women, which frequently results in bone fractures. Among other results, the bone density of the lumbar spine of 41 twin pairs was measured, the twins of each pair differing by 5 or more pack-years of smoking. (Pack-years of smoking was defined as the lifetime tobacco use, calculated by the number of years smoked times the average number of cigarettes smoked per day, divided by 20.) The following mean bone densities were obtained (SE means the SD of the mean): 

||Lighter smoker<br>(g/cm2)|Heavier smoker<br>(g/cm2)|Difference|
|---|---|---|---|
|Mean±SE|0.795±0.020|0.759±0.021|0.036±0.014|



The null hypothesis was that the mean bone densities _µ_ 2 and _µ_ 1 of the two _populations_ , the heavier and the lighter smokers, are equal, that is, that _µ_ = _µ_ 1 − _µ_ 2 = 0, and the alternative that _µ >_ 0. The test statistic is the mean difference in the sample, which is large enough for the normal approximation to apply. Thus, the observed _z_ -value is _z_ = 0 _._ 036 _/_ 0 _._ 014 ≈ 2 _._ 57, and so the P-value is P _(X_ 2 − _X_ 1 _>_ 2 _._ 57 _)_ ≈ 1 − _�(_ 2 _._ 57 _)_ ≈ 0 _._ 005, a highly significant result. Apparently, smoking does cause osteoporosis. ♦ 

We shall return to hypothesis testing with different parameters and distributions in later sections. 

## **Exercises** 

In all questions below, formulate a null and an alternative hypothesis for a population parameter, set up a test statistic and a rejection region, compute the P-value, and draw a conclusion whether to accept or reject the null hypothesis. Use the normal approximation in each case. 

> 6 J. L. Hopper and E. Seeman, _The Bone Density of Female Twins Discordant for Tobacco Use_ . NEJM, Feb. 14, 1994. 

7.3 The Power Function of a Test 

239 

**Exercise 7.2.1.** At a certain school there are many sections of calculus classes. On the common final exam, the average grade is 66 and the SD is 24. In a section of 32 students (who were randomly assigned to this section), the average turns out to be only 53. Is this explainable by chance or does this class likely come from a population with a lower mean, due to some real effect, like bad teaching, illness or drug use? 

**Exercise 7.2.2.** On a large farm the cows weigh on the average 520 kilograms. A special diet is tried for 50 randomly selected cows and their weight is observed to have an average of 528 kilograms and an SD of 25 kilograms. Is the diet effective? 

**Exercise 7.2.3.** Assume that a special diet is tried for 50 randomly selected cows and their weight is observed to increase an average of 10 kilograms with an SD of 20 kilograms. Is the diet effective? 

**Exercise 7.2.4.** In a certain large town 10% of the population is black and 90% is white. A jury pool of 50, supposedly randomly selected people, turns out to be all white. Is there evidence of racial discrimination here? 

## **7.3 The Power Function of a Test** 

In the preceding section we discussed type 1 errors, that is, errors committed when _H_ 0 is true but is erroneously rejected. Here we are going to consider errors of type 2, that is, errors committed when _H_ 0 is erroneously accepted although _HA_ is true. Whenever we accept _H_ 0, we should consider the possibility of a type 2 error. 

Since _HA_ is usually composite, that is, it corresponds to more than just a single value of the parameter, we cannot compute the probability of a type 2 error without specifying for which value of _θ_ in _�A_ this probability _β(θ)_ is computed. Thus, with _Y_ denoting the test statistic and _C_ its critical region (where we reject _H_ 0 _)_ , 

**==> picture [282 x 10] intentionally omitted <==**

_β(θ)_ is sometimes called the _size_ of a type 2 error for the given value _θ_ . 

**Definition 7.3.1 (Power Function).** The power function of a test is the function given by 

**==> picture [247 x 10] intentionally omitted <==**

and the function given by 1 − _π(θ)_ , the operating characteristic function of the test. 

The reason for the name “power function” is that for _θ_ ∈ _�A_ the value of the function measures how likely it is that we reject _H_ 0 when it should indeed be rejected, i.e., how powerful the test is for such _θ_ . 

The name “operating characteristic function” comes from applying such tests to acceptance sampling, that is, to deciding whether to accept a lot of certain manufactured items, by counting the number _x_ of nondefectives in the sample (see Examples 

240 7 The Elements of Mathematical Statistics 

5.1.14 and 5.1.13), and accepting the lot if _x_ is greater than some prescribed value, and rejecting it otherwise. Accepting the lot corresponds to accepting _H_ 0 that the manufacturing process operates well enough, and 1 − _π(θ)_ = P _(Y_ ∈ _C_ | _θ)_ is its probability. For _θ_ ∈ _�A_ , 1 − _π(θ)_ = _β(θ)_ . 

Clearly, if _H_ 0 is simple, that is, _�_ 0 = { _θ_ 0}, then 

**==> picture [234 x 31] intentionally omitted <==**

_Example 7.3.1 (Cold Remedy, Continued)._ Let us determine the power function for the test discussed in Examples 7.2.1 and 7.2.3. In these examples _n_ = 100, _θ_ 0 = _µ_ 0 = 7, and _Y_ = _X_ , which is approximately normally distributed with parameters _θ_ = _µ_ , and _SD_ = 0 _._ 15. For _α_ = 0 _._ 01, we obtained the rejection region _C_ = { _x_ : _x_ ≤ 6 _._ 65}. Thus, 

**==> picture [320 x 45] intentionally omitted <==**

and the graph of this power function is given by Figure 7.2. 

Let us examine a few values of _π(µ)_ as shown in the graph. 

For _µ_ = 7, _π(_ 7 _)_ ≈ 0 _._ 01 = _α_ = P(type 1 error) = probability of accepting a worthless drug as effective. 

At _µ_ = 6 _._ 65, the boundary of the rejection region, _π(_ 6 _._ 65 _)_ = 0 _._ 5, which is reasonable, since a slightly higher _µ_ would lead to an incorrect acceptance of _H_ 0, and a slightly lower _µ_ to a correct rejection of _H_ 0. Thus, at _µ_ = 6 _._ 65 we are just as likely to make a correct decision as an incorrect one. 

For _µ_ -values between 6 _._ 65 and 7 the probability of (an incorrect) rejection of _H_ 0 decreases as it should, because _µ_ is getting closer to _µ_ 0 = 7. 

**==> picture [144 x 118] intentionally omitted <==**

**Fig. 7.2.** Graph of _y_ = _π(µ)_ . 

7.3 The Power Function of a Test 241 

For _µ_ ≤ 6 _._ 2, _π(µ)_ is almost 1. Apparently, 6.2 is sufficiently far from _µ_ 0 = 7, so that the test (correctly) rejects _H_ 0 with virtual certainty. 

For _µ_ -values between 6 _._ 2 and 6 _._ 65 the probability of (a correct) rejection of _H_ 0 decreases from 1 to 0.5, because the closer the true value of _µ_ is to 6.65, the less likely it becomes that the test will reject _H_ 0. 

Note that we could extend _π(µ)_ to _µ_ -values greater than 7, but doing so would make sense only if we changed _H_ 0 from _µ_ = 7 to _µ_ ≥ 7. For this changed _H_ 0 we would have _π(µ) <_ 0 _._ 01 = _α_ for _µ >_ 7. ♦ 

Notice that the rejection region _C_ and the power function _π(θ)_ do not depend on the exact form of _H_ 0 and _HA_ . For example, the same _C_ and _π(θ)_ that we had in the example above could describe a test for deciding between _H_ 0: 6 _._ 9 ≤ _µ_ ≤ 7 and _HA_ : _µ_ ≤ 6 _._ 9 as well. 

In general, whether _H_ 0 is composite or not, we define the _size of the test_ to be 

**==> picture [243 x 18] intentionally omitted <==**

In the case of a simple _H_ 0, that is, for _H_ 0: _θ_ = _θ_ 0, this definition reduces to _α_ = _π(θ_ 0 _)_ . 

_Example 7.3.2 (Testing Fairness of a Coin, Continued)._ Here we continue Example 7.2.5. We test whether a certain coin is fair or not. We toss it _n_ = 100 times and use the relative frequency _X_ of heads obtained as our test statistic with the normal approximation, to test the value of the parameter _θ_ = _p_ = P _(H )_ . We obtained _C_ = _(_ 0 _._ 402 _,_ 0 _._ 598 _)_ as the rejection region for _α_ = 0 _._ 05. Now we want to find the power function for this test. 

By definition _π( p)_ = P _(X_ ∈ _C_ | _p)_ , and so 

**==> picture [179 x 9] intentionally omitted <==**

**==> picture [282 x 93] intentionally omitted <==**

As can be seen in Figure 7.3, _π( p)_ has its minimum _α_ = 0 _._ 05 at _p_ = 1 _/_ 2 and equals 0.5 at the boundary points _p_ = 0 _._ 402 and _p_ = 0 _._ 598 of the rejection region. For _p_ ≤ 0 _._ 3 and _p_ ≥ 0 _._ 7 a correct rejection of _H_ 0 occurs with probability practically 1, that is, the probability _β( p)_ = 1 − _π( p)_ of a type 2 error is near zero there. ♦ 

When we design a test, we want to make the probabilities of both types of errors small, that is, we want a power function that is small on _�_ 0 and large on _�A_ . Generally, we have a choice of the values of two variables: the sample size _n_ and 

242 7 The Elements of Mathematical Statistics 

**==> picture [107 x 134] intentionally omitted <==**

**Fig. 7.3.** Graph of _y_ = _π( p)_ . 

the boundary value _c_ of the rejection region, and so, if we do not fix _n_ in advance as in the preceding examples, then we can prescribe the size _β(θ)_ of the type 2 error at some point in the rejection region in addition to prescribing _α_ . This procedure is illustrated in the next example. 

_Example 7.3.3 (Cold Remedy, Again)._ As in Example 7.3.1, we assume _θ_ 0 = _µ_ 0 = 7, and an approximately normal _Y_ = _X_ with mean _θ_ = _µ_ but _SD_ = 1 _._ 5 _/_[√] _n_ . With the rejection region of the form _C_ = _(_ −∞ _, c)_ , we want to determine _c_ and _n_ such that _α_ = 0 _._ 01 and _β(_ 6 _)_ = 0 _._ 01 as well. These conditions amount to 

**==> picture [328 x 42] intentionally omitted <==**

and 

**==> picture [337 x 42] intentionally omitted <==**

Hence 

**==> picture [237 x 24] intentionally omitted <==**

and 

**==> picture [234 x 25] intentionally omitted <==**

These two equations are solved (approximately) by _c_ = 6 _._ 5 and _n_ = 49, which yield the power function 

7.3 The Power Function of a Test 243 

**==> picture [185 x 117] intentionally omitted <==**

**Fig. 7.4.** Graph of _y_ = _π(µ)_ . 

**==> picture [315 x 46] intentionally omitted <==**

whose graph is shown in Figure 7.4. 

This graph is much flatter than Figure 7.2, because here we are satisfied with less accuracy than in Example 7.3.1. Here we required _β(_ 6 _)_ = 0 _._ 01, but in Example 7.3.1 we had _β(_ 6 _)_ ≈ 10[−][5] . On the other hand, in the present case we can get away with a smaller sample, which is often a useful advantage. 

## **Exercises** 

**Exercise 7.3.1.** (a) In Example 7.3.1 what is the meaning of a type 2 error? 

   - (b) What is the probability that we accept the drug as effective if _µ_ = 6 _._ 5? 

- **Exercise 7.3.2.** (a) In Example 7.3.2 what is the meaning of a type 2 error? (b) What is the probability that we accept the coin as fair if _p_ = 0 _._ 55? 

**Exercise 7.3.3.** As in Exercise 7.2.1, consider a large school where there are many sections of calculus classes and on the common final exam, the average grade is 66, the SD is 24 and a certain section has 32 students. We want to test whether the given section comes from the same population or one with a lower average but with the same SD, that is, test _H_ 0: _µ_ = 66 against _HA_ : _µ <_ 66. 

- (a) Find the rejection region that results in a level of significance _α_ = 0 _._ 05. 

- (b) Find and plot the power function for this test. 

**Exercise 7.3.4.** As in Exercise 7.2.2, consider a special diet for _n_ cows randomly selected from a population of cows weighing on average 500 kilograms with an SD of 25 kilograms. Find the critical region and the sample size _n_ for a test, in terms 

244 7 The Elements of Mathematical Statistics 

of the average weight _X_ of the cows in the sample, to measure the effectiveness of the diet, by deciding between _H_ 0: _µ_ = 500 against _HA_ : _µ >_ 500, with a level of significance _α_ = 0 _._ 05 and _β(_ 515 _)_ = 0 _._ 05. Find and plot the power function for this test, using the normal approximation. 

**Exercise 7.3.5.** Suppose a customer wants to buy a large lot of computer memory chips and tests a random sample of _n_ = 12 of them. He rejects the lot if there is more than one defective chip in the sample, and accepts it otherwise. Use the binomial distribution to find and plot the operating characteristic function of this test as a function of the probability _p_ of a chip being nondefective. 

## **7.4 Sampling from Normally Distributed Populations** 

As mentioned before, in real life many populations have a normal or close to normal distribution. Consequently, statistical methods devised for such populations are very important in applications. 

In Corollary 6.2.3 we saw that the sample mean of a normal population is normally distributed and in Example 7.1.7 we gave confidence intervals based on _X_ for an unknown _µ_ when _σ_ was known. 

Here we shall discuss sampling when both _µ_ and _σ_ are unknown. In this case, we use the M.L.E. estimators _X_ and _�_[�][2] for _µ_ and _σ_[2] (see Example 7.1.3) and first want to prove that, surprisingly, they are independent of each other, in spite of the fact that they are both functions of the same r.v.’s _Xi_ . 

Before proving this theorem, we present two lemmas. 

**Lemma 7.4.1.** _For a random sample from an N (µ, σ_[2] _) distribution, Xi_ − _X and X are uncorrelated._ 

_Proof._ From Corollary 6.2.3 we know that _E(X )_ = _µ_ , and so _E(Xi_ − _X )_ = _µ_ − _µ_ = 0. Let us change over to the new variables _Yi_ = _Xi_ − _µ_ . Then _Y_ = _(_ 1 _/n)_[�] _[n] j_ =1 _[Y][ j]_[=] _X_ − _µ_ and 

**==> picture [295 x 35] intentionally omitted <==**

**==> picture [275 x 13] intentionally omitted <==**

**==> picture [261 x 30] intentionally omitted <==**

Also, from Corollary 6.2.3 

**==> picture [220 x 24] intentionally omitted <==**

245 

7.4 Sampling from Normally Distributed Populations 

and therefore 

**==> picture [214 x 13] intentionally omitted <==**

**Lemma 7.4.2.** _If, for any integer n >_ 1 _, (X_ 1 _, X_ 2 _, . . . , Xn) form a multivariate normal n-tuple and Cov(Xi , Xn)_ = 0 _for all i_ ̸= _n, then Xn is independent of (X_ 1 _, X_ 2 _, . . . , Xn_ −1 _)._ 

_Proof._ The proof will be similar to that of Theorem 6.5.1. We are going to use the multivariate moment generating function 

**==> picture [269 x 31] intentionally omitted <==**

By Theorem 6.2.6, _Y_ =[�] _i[n]_ =1 _[s][i][ X][i]_[is normal, because it is a linear combination] of the original, independent, random variables _Zi_ . Clearly, it has mean 

**==> picture [198 x 28] intentionally omitted <==**

and variance 

**==> picture [336 x 71] intentionally omitted <==**

Here _σi j_ = Cov _(Xi , X j )_ if _i_ ̸= _j_ , and _σii_ = Var _(Xi )_ . Thus, by the definition of the m.g.f. of _Y_ as _ψY (t)_ = _E(e[tY] )_ and by Equation 6.46, 

**==> picture [329 x 31] intentionally omitted <==**

Now, separating the terms with a subscript _n_ from the others, we get 

**==> picture [337 x 43] intentionally omitted <==**

because we assumed _σin_ = _σni_ = 0. Hence _ψ_ 1 _,_ 2 _,... ,n(s_ 1 _, s_ 2 _, . . . , sn)_ factors as 

246 7 The Elements of Mathematical Statistics 

**==> picture [287 x 48] intentionally omitted <==**

which is the product of the moment generating functions of _(X_ 1 _, X_ 2 _, . . . , Xn_ −1 _)_ and _Xn_ . 

Now, if _(X_ 1 _, X_ 2 _, . . . , Xn_ −1 _)_ and _Xn_ are independent, then their joint m.g.f. factors into precisely the same product. So, by the uniqueness of moment generating functions, which holds in the _n_ -dimensional case as well, _(X_ 1 _, X_ 2 _, . . . , Xn_ −1 _)_ and _Xn_ must be independent if _σin_ = 0 for all _i_ . ■ 

We are now ready to prove the promised theorem. 

**Theorem 7.4.1 (Independence of the Sample Mean and Variance).** _For a random sample from an N (µ, σ_[2] _) distribution, the sample mean X_ = _(_ 1 _/n)_[�] _i[n]_ =1 _[X][i][and] the sample variance �_[�][2] = _(_ 1 _/n)_[�] _i[n]_ =1 _[(][X][i]_[−] _X )_[2] _are independent._ 

_Proof. X_ and each _Xi_ − _X_ can be written as linear combinations of the standardizations of the i.i.d. normal _Xi_ variables and have therefore a multivariate normal distribution. By Lemma 7.4.1, Cov _(Xi_ − _X , X )_ = 0 for all _i_ and, by Lemma 7.4.2 applied to the _n_ + 1 variables _Xi_ − _X_ and _X_ , we obtain that _(X_ 1 − _X , X_ 2 − _X , . . . , Xn_ − _X )_ and _X_ are independent. Hence, by an obvious extension of Theorem 4.5.7 to _n_ + 1 variables, _X_ is independent of _�_[�][2] = _(_ 1 _/n)_[�] _i[n]_ =1 _[(][X][i]_[−] _X )_[2] . ■ 

Next, we turn to finding the distribution of _�_[�][2] . 

First, note that the sum[�] _i[n]_ =1 _[(][X][i]_[ −] _[µ)]_[2] _[/σ]_[ 2][ is a chi-square random variable with] _n_ degrees of freedom. (See Definition 6.4.3.) Interestingly, the use of _X_ in place of _µ_ in the definition of _�_[�][2] just reduces the number of degrees of freedom by 1 and leaves the distribution chi-square: 

**Theorem 7.4.2 (Distribution of the Sample Variance).** _For a random sample from an N (µ, σ_[2] _) distribution, the scaled sample variance_ 

**==> picture [105 x 29] intentionally omitted <==**

_is a chi-square random variable with n_ − 1 _degrees of freedom._ 

_Proof._ We can write 

**==> picture [309 x 60] intentionally omitted <==**

7.4 Sampling from Normally Distributed Populations 247 

and simplifying on the right-hand side, we get 

**==> picture [241 x 28] intentionally omitted <==**

Multiplying both sides by _n/σ_[2] and rearranging result in 

**==> picture [249 x 33] intentionally omitted <==**

The terms under the summation sign are the squares of independent standard normal random variables, and so their sum is chi-square with _n_ degrees of freedom. The two terms on the left-hand side are independent and the second term is chi-square with 1 degree of freedom. If we denote the m.g.f. of _(n�_[�][2] _)/(σ_[2] _)_ by _ψ(t)_ , then, by Theorem 5.3.2 and Example 6.4.3, 

**==> picture [266 x 22] intentionally omitted <==**

Hence 

**==> picture [249 x 22] intentionally omitted <==**

which is the m.g.f. of a chi-square random variable with _n_ − 1 degrees of freedom. 

**==> picture [9 x 8] intentionally omitted <==**

_Example 7.4.1 (Confidence Interval for the SD of Weights of Packages)._ For manufacturers of various packages it is important to know the variability of the weight around the nominal value. For example, assume that the weight of a 1 lb. package of sugar is normally distributed with unknown _σ_ . (It does not matter whether we know _µ_ or not.) We take a random sample of _n_ = 20 such packages and observe the value � _σ_ = 1 _._ 2 oz. for the sample SD _�_[�] . Find 90% confidence limits for _σ_ . 

By Theorem 7.4.2, _(_ 20 _�_[�][2] _)/σ_[2] has a chi-square distribution with 19 degrees of freedom. To find 90% confidence limits for _σ_ , we may obtain, from a table or by computer, the fifth and the 95th percentiles of the chi-square distribution with 19 degrees of freedom, that is, look up the numbers _χ_ 0[2] _._ 05[and] _[ χ]_ 0[2] _._ 95[such that] 

**==> picture [214 x 14] intentionally omitted <==**

and 

**==> picture [215 x 13] intentionally omitted <==**

We find _χ_ 0[2] _._ 05[≈][10] _[.]_[12 and] _[ χ]_ 0[2] _._ 95[≈][30] _[.]_[14. Therefore,] 

**==> picture [244 x 31] intentionally omitted <==**

248 7 The Elements of Mathematical Statistics 

For _�_[�] = 1 _._ 2 the double inequality becomes 

**==> picture [225 x 23] intentionally omitted <==**

which can be solved for _σ_ to give, approximately, 

**==> picture [204 x 10] intentionally omitted <==**

**==> picture [8 x 9] intentionally omitted <==**

As we have seen, the distribution of the statistic _(n�_[�][2] _)/σ_[2] , used to estimate the variance, does not depend on _µ_ . On the other hand, the distribution of the estimator _X_ for _µ_ depends on both _µ_ and _σ_ , and so, it is not suitable for constructing confidence intervals or tests for _µ_ if _σ_ is not known. 

William S. Gosset, writing under the pseudonym Student (because his employer, the Guinness brewing company did not want the competition to learn that such methods were useful in the brewery business) in 1908 introduced the statistic 

**==> picture [204 x 25] intentionally omitted <==**

(named _Student’s T with n_ − 1 _degrees of freedom_ ) which is analogous to the _Z_ = _(X_ − _µ)/(σ/_[√] _n)_ statistic, but does not depend on _σ_ . It is widely used for constructing confidence intervals or tests for _µ_ from small samples (approximately, _n_ ≤ 30 _)_ from a normal or nearly normal population with unknown _σ_ . For larger samples, the central limit theorem applies and we can use _Z_ with � _σ_ in place of _σ_ , as in Examples 7.1.7 and 7.2.3. In fact, the density of _T_ approaches the density of _Z_ as _n_ →∞. 

Next, we are going to derive the density of _T_ in several steps. 

**Theorem 7.4.3 (Density of a Ratio).** _If X and Y are independent continuous random variables with density functions f X and fY , respectively, and fY (y)_ = 0 _for y_ ≤ 0 _, then the density of U_ = _X/Y is given by_ 

**==> picture [231 x 24] intentionally omitted <==**

_Proof._ We have 

**==> picture [274 x 54] intentionally omitted <==**

Hence, by differentiating under the first integral sign on the right-hand side, and using the chain rule and the first part of the fundamental theorem of calculus, we obtain 

7.4 Sampling from Normally Distributed Populations 249 

**==> picture [297 x 53] intentionally omitted <==**

**Theorem 7.4.4 (Density of** ~~**[√]**~~ _**nZ /χn**_ **for Independent** _**Z**_ **and** _**χn**_ **).** _If Z is standard normal and χn is chi with n degrees of freedom, and they are independent of each other, then_ 

**==> picture [191 x 24] intentionally omitted <==**

_has density_ 

**==> picture [311 x 36] intentionally omitted <==**

_Proof._ Apply Theorem 7.4.3 to _U_ = _(_ ~~[√]~~ _n Z )/χn_ . The density of _X_ =[√] _n Z_ is 

**==> picture [264 x 25] intentionally omitted <==**

and, by Corollary 6.4.3, the density of _Y_ = _χn_ is 

**==> picture [274 x 23] intentionally omitted <==**

Thus, 

**==> picture [285 x 53] intentionally omitted <==**

Substituting _t_ = _(y_[2] _/_ 2 _)_ [1 + _(u_[2] _/n)_ ] in the last integral, we get 

**==> picture [261 x 36] intentionally omitted <==**

Here, by the definition of the _�_ -function (page 203), the integral equals _�((n_ + 1 _)/_ 2 _)_ , yielding the desired result. 

**Theorem 7.4.5 (Distribution of** _**T**_ **).** _For a random sample of size n from an N (µ, σ_[2] _) distribution, Student’s statistic_ 

**==> picture [202 x 24] intentionally omitted <==**

250 7 The Elements of Mathematical Statistics 

_with n_ − 1 _degrees of freedom, has the same distribution as the random variable U_ = ~~√~~ _n_ − 1 _Z /χn_ −1 _for independent Z and χn_ −1 _, and its density is_ 

**==> picture [326 x 38] intentionally omitted <==**

_Proof._ By Corollary 6.2.3, _Z_ = _(X_ − _µ)_ ~~[√]~~ _n/σ_ is standard normal and, by Theorem 7.4.2, _χn_ −1 = _�_[�] ~~[√]~~ _n/σ_ is chi with _n_ − 1 degrees of freedom. Also, they are independent, by Theorem 7.4.1. Thus, Theorem 7.4.4 applied to these variables, with _n_ − 1 in place of _n_ , yields the statement of the theorem. ■ 

The density given by Equation 7.97 is called _Student’s t-density with n_ − 1 _degrees of freedom_ . The values of the corresponding distribution function are usually obtained from tables or by computer from statistical software. 

Note that _E(T )_ does not exist for _n_ = 1 degree of freedom (it is the Cauchy distribution) and, by symmetry, _E(T )_ = 0 for _n >_ 1 degrees of freedom. 

Also note that this density does not depend on _µ_ and _σ_ , and so it is suitable for constructing confidence intervals or tests for _µ_ if _σ_ is not known. 

As mentioned at the end of Example 7.1.3, most statisticians use 

**==> picture [250 x 27] intentionally omitted <==**

as an estimator of the unknown variance of a normal population, instead of _�_[�][2] . Using the corresponding estimator 

**==> picture [268 x 34] intentionally omitted <==**

for the standard deviation, we can write Student’s _T_ as 

**==> picture [197 x 24] intentionally omitted <==**

This way of writing _T_ brings it into closer analogy with the statistic 

**==> picture [195 x 24] intentionally omitted <==**

used for estimating _µ_ when _σ_ is known. 

_Example 7.4.2 (Confidence Interval for the Mean Weight of Packages)._ As in Example 7.4.1, assume that the weight of a 1 lb. package of sugar is normally distributed with unknown _σ_ and consider a random sample of _n_ = 20 such packages and observe the values _x_ = 16 _._ 1 oz. and � _σ_ = 1 _._ 2 oz. for the sample mean _X_ and SD _�_[�] . Find 90% confidence limits for _µ_ . 

7.4 Sampling from Normally Distributed Populations 251 

By Theorem 7.4.5, _T_ = _(X_ − _µ)_ ~~√~~ _n_ − 1 _/�_[�] has the _t_ -distribution with 19 degrees of freedom in this case. Thus, we need to determine two numbers _t_ 1 and _t_ 2 such that P _(t_ 1 _< T < t_ 2 _)_ = 0 _._ 90 for this distribution. It is customary to choose _t_ 1 = − _t_ 2 = − _t_ . Then, by the left-right symmetry of the _t_ -distributions, we want to find _t_ such that P _(T <_ − _t)_ = 0 _._ 05. From a _t_ -table we obtain _t_ ≈ 1 _._ 7291, and so 

**==> picture [295 x 80] intentionally omitted <==**

or, equivalently, 

Substituting the observed values _x_ = 16 _._ 1 and � _σ_ = 1 _._ 2 for _X_ and _�_[�] , we get 

15 _._ 624 _< µ <_ 16 _._ 576 (7.104) 

as a 90% confidence interval for _µ_ . 

_Example 7.4.3 (Small Sample Test for Weight Reduction)._ As in Example 7.2.2, we want to test the effectiveness of a new drug for weight reduction and administer it, this time, to a random sample of just 10 adult women for a month. We assume that the weight loss (as a positive value), from the beginning to the end of the month, of each of these women is i.i.d. normal. Let _X_ denote the average weight loss and _�_[�] the sample SD of the weight losses. Suppose we observe _x_ = 1 _._ 5 lbs. and � _σ_ = 4 lbs. We estimate _σ_ by the observed value of � _σ_ = 4 lbs. The mean weight loss _µ_ is unknown and we want to find the extent to which the observed _X_ value supports the null hypothesis _µ_ = 0, that is, to find the P-value of the observed average weight reduction. 

Since the sample is small, _σ_ is unknown, and the population is normal, we may use the _T_ -statistic with mean _µ_ 0 = 0 and with 9 degrees of freedom for our test. Since _HA_ is of the form _µ > µ_ 0 _,_ we take the rejection region to be of the form [1 _._ 5 _,_ ∞ _)_ , that is, we reject _H_ 0 if _X_ ≥ 1 _._ 5 or, equivalently, if _T_ ≥ _t_ , where 

**==> picture [241 x 25] intentionally omitted <==**

From a _t_ -table, 

**==> picture [216 x 10] intentionally omitted <==**

This P-value is fairly high, which means that the probability of an erroneous rejection of the null hypothesis would be high or, in other words, our observed result can well be explained by the null-hypothesis: the weight reduction is not statistically significant. ♦ 

The test of the preceding example is called the _t-test_ or _Student’s t-test_ and is used for hypotheses involving the mean _µ_ of a normal population when the sample is small _(n_ ≤ 30 _)_ and the SD is unknown and is estimated from the sample. 

252 7 The Elements of Mathematical Statistics 

## **Exercises** 

**Exercise 7.4.1.** The lifetimes of five light bulbs of a certain type are measured and are found to be 850, 920, 945, 1008 and 1022 hours, respectively. Assuming that the lifetimes are normally distributed, find 95% confidence intervals for _µ_ and _σ_ . 

**Exercise 7.4.2.** In high precision measurements, repeated results usually vary due to uncontrollable and unknown factors. Scientists generally adopt the Gauss model for such measurements, according to which the measured data are like samples from a normally distributed population. Suppose a grain of salt is measured three times and is found to weigh 254, 276, 229 micrograms, respectively. Assuming the Gauss model, with _µ_ being the true weight and _σ_ unknown, find a 95% confidence interval for _µ_ , centered at _x_ . 

**Exercise 7.4.3.** At the service counter of a department store a sign says that the average service time is 2.5 minutes. To test this claim, 5 customers were observed and their service times turned out to be 140, 166, 177, 132, and 189 seconds, respectively. Assuming a normal distribution for the service times, test _H_ 0: _µ_ = 150 sec. against _HA_ : _µ >_ 150 sec. Find the P-value and draw a conclusion whether the store’s claim is acceptable or not. 

**Exercise 7.4.4.** A new car model is claimed to run at 40 miles/gallon on the highway. Five such cars were tested and the following fuel efficiencies were found: 42, 36, 39, 41, 37 miles/gallon. Assuming a normal distribution for the fuel efficiencies, test _H_ 0: _µ_ = 40 against _HA_ : _µ <_ 40. Find the P-value and draw a conclusion whether the claim is acceptable or not. 

**Exercise 7.4.5.** Prove that the density _fT (t)_ of _T_ , given by Equation 7.97, tends to the standard normal density _ϕ(t)_ as _n_ →∞. 

**Exercise 7.4.6.** In Example 7.2.8, we cited a study of twins (Footnote 6), in which the following mean bone densities of the lumbar spine of 20 twin pairs were also measured for twins of each pair differing by 20 or more pack-years of smoking (rather than just 5 pack-years, as discussed earlier): 

||Lighter smoker<br>(g/cm2)|Heavier smoker<br>(g/cm2)|Difference|
|---|---|---|---|
|Mean±SE|0.794±0.032|0.726±0.032|0.068±0.020|



Assuming normally distributed data, do a _t_ -test for the effect of smoking on bone density. 

**Exercise 7.4.7.** Prove that for _T_ with _n >_ 2 degrees of freedom Var _(T )_ = _n/(n_ − 2 _)_ . _Hint:_ Use the fact that the _U_ = _(_[√] _n Z )/χn_ in Theorem 7.4.4 has a _t_ -distribution with _n_ degrees of freedom and _Z_ and _χn_ are independent. 

7.5 Chi-Square Tests 253 

## **7.5 Chi-Square Tests** 

In various applications, where a statistical experiment may result in several, not just two, possible outcomes, chi-square distributions provide tests for proving or disproving an underlying theoretical prediction of the observations. 

_Example 7.5.1 (Pea Color)._ In 1865, an Austrian monk, Gregor Mendel, published a revolutionary scientific article in which he proposed a theory for the inheritance of certain characteristics of pea plants, on the basis of what we now call genes and he called entities. This was truly remarkable, because he arrived at his theory by cross-breeding experiments, without ever being able to see genes under a microscope. Among other things, he found that when he crossed purebred yellow-seeded with purebred green-seeded plants, then all the hybrid seeds turned out yellow, but when he crossed these hybrids with each other, then about 75% of the seeds turned out yellow and 25% green. 

He explained this observation as follows: there are two variants (alleles) of a gene that determine seed color: say, _g_ and _y_ . Each seed contains two of these variants, and the seeds containing _gy_ , _yg_ and _yy_ are yellow and those containing _gg_ are green. (We call _y_ dominant and _g_ recessive.) Every ordinary cell of a plant contains the same pair as the seed from which it grew, but the sex cells (sperm and egg) get only one of these genes, by splitting the pair of ordinary cells. The purebred parents have gene-pairs _gg_ and _yy_ , and so their sex cells have _g_ and _y_ , respectively. (Purebred plants with only yellow seeds can be produced by crossing yellows with each other over several generations, until no greens are produced.) Thus, the first generation hybrids all get a _g_ from one parent and a _y_ from the other, resulting in type _gy_ or _yg_ . (Actually, these two types are the same; we just need to distinguish them from each other for the purpose of computing probabilities, as we did for two coins.) The seeds of these hybrids all look yellow. 

In the next generation, when crossing first generation hybrids with each other, each parent may contribute a _g_ or a _y_ to each sex cell with equal probability, and when those mate at random, we get all four possible pairs with equal probability. Since three pairs _gy_ , _yg_ and _yy_ look yellow and only one, _gg_ , looks green, _p_ = P(yellow) = 3 _/_ 4 = _p_ 0 and _q_ = P(green) = 1 _/_ 4 = _q_ 0. 

Suppose that to test the theory, we grow _n_ = 1000 second generation hybrid seeds and obtain _n_ 1 = 775 yellow and _n_ 2 = 225 green seeds. We take _H_ 0: _p_ = _p_ 0 and _q_ = _q_ 0, and _HA_ : _p_ ̸= _p_ 0 and _q_ ̸= _q_ 0. Karl Pearson in 1900 suggested using the following statistic for such problems: 

**==> picture [242 x 26] intentionally omitted <==**

where _N_ 1 and _N_ 2 are the random variables whose observed values are _n_ 1 and _n_ 2. The reason for choosing this form is that _(N_ 1 − _np_ 0 _)_[2] and _(N_ 2 − _nq_ 0 _)_[2] measure the magnitude of the deviations of the actual from the expected values, and we should consider only their sizes _relative_ to the expected values. A large value of _(N_ 1 − _np_ 0 _)_[2] indicates a relatively bigger discrepancy from the expectation when _np_ 0 is small, 

254 7 The Elements of Mathematical Statistics 

than when it is large. The fractions take care of this consideration. (The fact that the numerators are squared but the denominators are not, may seem strange, but it makes the mathematics come out right.) 

This statistic is especially useful when there are more than two possible outcomes. In the present case, we could just use the _Z_ -test for _p_ (assuming large _n_ ), since _q_ is determined by _p_ . (See Exercise 7.5.1.) We may, however, use _K_[2] , as well. Substituting _q_ 0 = 1 − _p_ 0 and _N_ 2 = _n_ − _N_ 1 in Equation 7.107, we obtain 

**==> picture [238 x 25] intentionally omitted <==**

or, equivalently, 

**==> picture [209 x 26] intentionally omitted <==**

By the CLT, the distribution of _(N_ 1 − _np_ 0 _)/_ ~~[√]~~ _np_ 0 _q_ 0 tends to the standard normal as _n_ →∞, and so the distribution of _K_[2] tends to the chi-square distribution with one degree of freedom. Thus, using the chi-square table and the given values of _n, n_ 1 _, p_ 0 _, q_ 0, we get the large-sample approximation of the P-value of the test as 

**==> picture [276 x 67] intentionally omitted <==**

Hence, the null hypothesis can be accepted. 

Observe that, because of the relation _N_ 1 + _N_ 2 = _n_ together with _p_ 0 + _q_ 0 = 1, the sum of two dependent square terms in Equation 7.107 reduces to just one such term in Equation 7.109. In other words, only one of _N_ 1 or _N_ 2 is free to vary. Similarly, if there are _k >_ 2 possible outcomes, the relation expressing the fact that the sample size is _n_ , and correspondingly the sum of the probabilities is 1, produces _k_ − 1 _independent_ square terms in the generalization of Equation 7.107. In fact, if we also use the data to estimate _r_ parameters of the given distribution _p_ 01 _, p_ 02 _, . . . , p_ 0 _k_ (examples of this will follow), then the number of independent terms turns out to be _k_ − 1 − _r_ , which is also the number of degrees of freedom for the limiting chisquare random variable. Thus, the number of degrees of freedom equals the number of independent random variables _Ni_ that are free to vary. Hence the name “degrees of freedom.” 

We summarize all this as follows: 

## **Definition 7.5.1 (Chi-Square Test for a Finite Distribution).** 

Suppose we consider an experiment with _k_ ≥ 2 possible outcomes, with unknown probabilities _p_ 1 _, p_ 2 _, . . . , pk_ , and we want to decide between two hypotheses _H_ 0: _pi_ = _p_ 0 _i_ for all _i_ = 1 _,_ 2 _, . . . , k_ and _HA_ : _pi_ ̸= _p_ 0 _i_ for some _i_ = 1 _,_ 2 _, . . . , k_ , where _p_ 01 _, p_ 02 _, . . . , p_ 0 _k_ are given. 

7.5 Chi-Square Tests 255 

We consider _n_ independent repetitions of the experiment with the random variables _Ni_ denoting the number of times the _i_ th outcome occurs, for _i_ = 1 _,_ 2 _, . . . , k_ , where[�] _i[k]_ =1 _[N][i]_[=] _[ n]_[. We use the test statistic] 

**==> picture [217 x 29] intentionally omitted <==**

It can be proved that the distribution of _K_[2] tends to the chi-square distribution with _k_ − 1 degrees of freedom. Furthermore, if we also use the data to estimate _r_ parameters of the given distribution _p_ 01 _, p_ 02 _, . . . , p_ 0 _k_ , then the distribution of _K_[2] tends to the chi-square distribution with _k_ − 1 − _r_ degrees of freedom. Thus, we obtain the P-value of the test approximately,[7] for large _n_ , by using the chi-square table for P = P _(χ_[2] ≥ˆ _χ_[2] _)_ , where 

**==> picture [215 x 29] intentionally omitted <==**

is the observed value of _K_[2] . If P is less than 0.05, we say that _HA_ is significant and if it is less than 0.01, highly significant and accept _HA_ , otherwise we accept _H_ 0. In particular, a small value of _χ_ ˆ[2] that leads to a large P-value is strong evidence in favor of _H_ 0 (provided that the data are really from a random sample). ■ 

It may be helpful to remember Formula 7.112 in words as 

**==> picture [309 x 30] intentionally omitted <==**

where the expected frequencies are based on _H_ 0. 

_Example 7.5.2 (Are Murders Poisson Distributed?)._ In a certain state, the following table shows the number _ni_ of weeks in three years with _i_ murders. Can we model these numbers with a Poisson distribution? 

|_i_|0|1|2|3|4|5|6|7|8|
|---|---|---|---|---|---|---|---|---|---|
|_ni_|4|12|23|34|33|23|16|8|3|



First, we have to determine the parameter of the Poisson distribution with the best fit to these data. Since for a Poisson random variable _λ_ = _E(X )_ , we should use _x_ , that is, the average number of murders per week, as the estimate of _λ_ . Thus we choose 

> 7 A rough rule of thumb is that _n_ should be large enough so that _np_ 0 _i_ ≥ 10 for each _i_ , although some authors go as low as 5 instead of 10 and, for large _k_ , even allow a few _np_ 0 _i_ to be close to 1. 

256 7 The Elements of Mathematical Statistics 

**==> picture [331 x 69] intentionally omitted <==**

and so, 

**==> picture [262 x 24] intentionally omitted <==**

Some of the numbers _np_ 0 _i_ are less than 10, and so, to safely use the chi-square approximation, we lump those together into two categories and tabulate the expected frequencies as follows: 

|_i_|0_,_1|2|3|4|5|6|7_,_8_, . . ._|
|---|---|---|---|---|---|---|---|
|_np_0_i_|17_._603|25_._95|32_._327|30_._203|22_._575|14_._061|13_._279|



Since we now have _k_ = 7 categories and _r_ = 1 estimated parameter, we use chi-square with 5 degrees of freedom. Thus, 

**==> picture [324 x 65] intentionally omitted <==**

and from a table, the corresponding P-value is P _(χ_ 5[2][≥ˆ] _[χ]_[2] _[)]_[≈][0] _[.]_[91. Thus, we have] very strong evidence for accepting _H_ 0, that is, that the data came from a Poisson distribution with _λ_ = 3 _._ 7372, except that there may be some distortion within the lumped categories. ♦ 

In the example above, we tested whether the data represented a random sample from a Poisson distributed population. In general, a test for deciding whether the distribution of a population is a specified one, is called a _test for goodness of fit_ . For discrete distributions and large _n_ , the chi-square test can be used for this purpose as above. For continuous distributions, we can reduce the problem to a discrete one by partitioning the domain into a finite number of intervals and approximating the continuous distribution by the discrete distribution given by the probabilities of the intervals. Although this approximation may mask some features of the original distribution, it is still widely used in many applications as in the following example. 

_Example 7.5.3 (Grades)._ The grades assigned by a certain professor in several calculus classes were distributed according to the following table: 

7.5 Chi-Square Tests 257 

|Points|(85,100]|(70,85]|(55,70]|(40,55]|[0,40]|
|---|---|---|---|---|---|
|Grade|A|B|C|D|F|
|Frequency|45|56|157|83|52|



Do these grades represent a random sample from an underlying normal distribution? 

To answer this question, first we have to estimate _µ_ and _σ_ of the best fitting normal distribution, and then we may use a chi-square test as follows. First, _n_ = 393, and we estimate _µ_ and _σ_ , by using the midpoints of the class-intervals, as 

**==> picture [304 x 22] intentionally omitted <==**

**==> picture [30 x 9] intentionally omitted <==**

and 

**==> picture [330 x 54] intentionally omitted <==**

Using the normal distribution with these parameters, we get the probabilities _p_ 0 _i_ for the class-intervals as 

**==> picture [311 x 136] intentionally omitted <==**

and the expected numbers _np_ 0 _i_ as 

**==> picture [248 x 34] intentionally omitted <==**

Thus, 

**==> picture [330 x 38] intentionally omitted <==**

258 7 The Elements of Mathematical Statistics 

The number of degrees of freedom is 5 − 1 − 2 = 2, since we had five categories and estimated two parameters from the data. Hence, a chi-square probability computation gives the P-value P _(χ_ 2[2][≥ˆ] _[χ]_[2] _[)]_[≈][10][−][6][. Thus, we reject the null hypothesis, that the] distribution is normal, with a very high degree of confidence. ♦ 

The chi-square test can also be used for testing independence of two distributions. We illustrate how by an example, first. 

_Example 7.5.4 (Age and Party of Voters)._ We take a random sample of 500 voters in a certain town and want to determine whether the age and party affiliation categories, as discussed in Examples 3.3.3 and 3.3.6, are independent of each other in the population. Thus, we take _H_ 0 to be the hypothesis that each age category is independent of each party category, and _HA_ that they are not independent. We shall give a quantitative formulation of these hypotheses below. 

Suppose the sample yields the following observed frequency table for this twoway classification, also called a _contingency table_ : 

|Age\Party|Republican|Democrat|Independent|Any affliation|
|---|---|---|---|---|
|Under 30|41|52|60|153|
|30 to 50|55|64|60|179|
|Over 50|48|53|67|168|
|Any age|144|169|187|500|



First, we convert this table to a table of relative frequencies, by dividing each entry by 500: 

|Age\Party|Republican|Democrat|Independent|Any affliation|
|---|---|---|---|---|
|Under 30|0_._082|0_._104|0_._120|0_._306|
|30 to 50|0_._110|0_._128|0_._120|0_._358|
|Over 50|0_._096|0_._106|0_._134|0_._336|
|Any age|0_._288|0_._338|0_._374|1_._000|



These numbers represent the probabilities that, given the sample, a randomly chosen one of the 500 persons would fall in the appropriate category. Now, under the assumption of independence, the joint probabilities would be the products of the marginal probabilities. For instance, we would have P(Under 30 ∩ Republican) = 0 _._ 306 · 0 _._ 288 = 0 _._ 088128. We show these products in the next table: 

7.5 Chi-Square Tests 259 

|Age\Party|Republican|Democrat|Independent|Any affliation|
|---|---|---|---|---|
|Under 30|0_._088128|0_._103428|0_._114444|0_._306|
|30 to 50|0_._103104|0_._121004|0_._133892|0_._358|
|Over 50|0_._096768|0_._113 568|0_._125664|0_._336|
|Any age|0_._288|0_._338|0_._374|1_._000|



Thus, the promised quantitative expression of _H_ 0 is the assumption that the joint probabilities in the population (not in the sample) of the cross classification are the nine joint probabilities in the table above. 

Hence, the expected frequencies under _H_ 0 are 500 times these probabilities, as given below: 

|Age\Party|Republican|Democrat|Independent|Any affliation|
|---|---|---|---|---|
|Under 30|44_._064|51_._714|57_._222|153|
|30 to 50|51_._552|60_._502|66_._946|179|
|Over 50|48_._384|56_._784|62_._832|168|
|Any age|144|169|187|500|



Consequently, 

**==> picture [324 x 89] intentionally omitted <==**

The number of degrees of freedom is 9−4−1 = 4, because the number of terms is _k_ = 9, and the marginal probabilities may be regarded as parameters estimated from the data and _r_ = 4 of them determine all six (any two of the row-sums determine the third one, and the same is true for the column-sums). Hence, a chi-square probability computation gives the P-value P _(χ_ 4[2][≥ˆ] _[χ]_[2] _[)]_[≈][0] _[.]_[73, which suggests the acceptance] of the independence hypothesis.[8] ♦ 

The method of the example above can be generalized to arbitrary two-way clas- 

> 8 The result could be explained by nonindependent distributions as well, but a computation of type 2 errors would be hopeless because of the various ways nonindependence can occur. 

260 7 The Elements of Mathematical Statistics 

**Theorem 7.5.1 (Chi-Square Test for Independence from Contingency Tables).** _Suppose we want to test the independence of two kinds of categories in a population, with a categories of the first kind and b of the second. We take a random sample of size n and construct a size a_ × _b contingency table from the observed k_ = _ab joint frequencies ni j . We convert this table to a table of relative frequencies ri j_ = _ni j /n and compute the row and column sums ri_ =[�] _[b] j_ =1 _[r][i j][and][s][ j]_[=][�] _i[a]_ =1 _[r][i j][.][We] define the k joint probabilities p_ 0 _,i j_ = _ri s j and take H_ 0 _to be the hypothesis that the joint probabilities in the population satisfy pi j_ = _p_ 0 _,i j for all i_ = 1 _,_ 2 _, . . . , a and j_ = 1 _,_ 2 _, . . . , b._ 

_We define_ 

**==> picture [231 x 29] intentionally omitted <==**

_where the Ni j are the random variables whose observed values are the ni j . The ri and s j are parameters estimated from the data, but since_[�] _ri_ = 1 _and_[�] _s j_ = 1 _, we need to estimate only r_ = _a_ + _b_ −2 _parameters. Thus, the distribution of K_[2] _tends to the chi-square distribution with k_ − 1 − _r_ = _(a_ − 1 _)(b_ − 1 _) degrees of freedom. We obtain the P-value of the test approximately, for large n, by using a chi-square table for P_ = _P(χ_[2] ≥ˆ _χ_[2] _), where_ 

**==> picture [227 x 29] intentionally omitted <==**

## _is the observed value of K_[2] _._ 

There exists still another use of chi-square, which is very similar to the one above: testing contingency tables for _homogeneity_ . In such problems, we have several subpopulations and a sample of prescribed size from each, and we want to test whether the probability distribution over a set of categories is the same in each subpopulation. If it is, then we call the population _homogeneous_ over the subpopulations with respect to the distribution over the given categories. For example, we could modify Example 7.5.4 by taking the three age-groups as the subpopulations, deciding how many we wish to sample from each group, and testing whether the distribution of party affiliation is the same in each age group, that is, whether the population is homogeneous over age with respect to party affiliation. We do such a modification of Example 7.5.4 next: 

_Example 7.5.5 (Testing Homogeneity of Party Distribution Over Age Groups)._ Suppose we decide to sample 150 voters under 30, 200 voters between 30 and 50, and 250 voters over 50, and want to test whether the distribution of party affiliation is the same in each age group of the population. We observe the following sample data: 

7.5 Chi-Square Tests 261 

|Age\Party|Republican|Democrat|Independent|Any affliation|
|---|---|---|---|---|
|Under 30|41|55|54|150|
|30 to 50|52|66|82|200|
|Over 50|61|83|106|250|
|Any age|154|204|242|600|



Under _H_ 0, which is the assumption of homogeneity, the most likely probability distribution of party affiliation can be obtained by dividing each column sum by 600, and then the expected frequencies can be computed by multiplying these fractions by each row sum. Thus, for instance, P _(_ Republican _)_ = 154 _/_ 600 and _E_ ( _n(_ Under 30 ∩ Republican)) = _(_ 154 _/_ 600 _)_ ·150 = 38 _._ 5. As this calculation shows, under the present _H_ 0, the expected frequencies are computed exactly as in the test for independence, 

|Age\Party|Republican|Democrat|Independent|Any affliation|
|---|---|---|---|---|
|Under 30|38_._50|51_._00|60_._50|150|
|30 to 50|51_._33|68_._00|80_._67|200|
|Over 50|64_._17|85_._00|100_._83|250|
|Any age|154|204|242|600|



Thus, 

**==> picture [310 x 78] intentionally omitted <==**

The number of independent data is _k_ = 6, because in each row the three frequencies must add up to the given row-sum and so only two are free to vary. We estimated _r_ = 2 independent column sums as parameters. Thus, the number of degrees of freedom is _k_ − _r_ = 4, the same as in Example 7.5.4. (We do not need to subtract 1, because of the fact that the sum of the joint frequencies is 600 has already been used in eliminating a column-sum.) Hence, a chi-square probability computation gives the P-value P _(χ_ 4[2][≥ˆ] _[χ]_[2] _[)]_[ ≈][0] _[.]_[78. This is strong evidence for accepting the hypothesis of] homogeneity. ♦ 

We can generalize Example 7.5.5: 

**Theorem 7.5.2 (Chi-Square Test for Homogeneity).** _If a population is made up of several subpopulations and we want to test whether the distribution over certain_ 

262 7 The Elements of Mathematical Statistics 

_categories is the same in each subpopulation, then we take a sample of prescribed size from each subpopulation and construct a contingency table from the observed frequencies for each category in each subpopulation. We compute chi-square and the number of degrees of freedom exactly as in the test for independence and draw conclusions in the same way._ 

## **Exercises** 

**Exercise 7.5.1.** Use the _Z_ -test for _p_ in Example 7.5.1 (assuming large _n_ ) instead of the chi-square test, and show that it leads to the same P-value. 

**Exercise 7.5.2.** The grades assigned by a certain professor in several calculus classes to _n_ = 420 students were distributed according to the following table: 

|Points|(85,100]|(70,85]|(55,70]|(40,55]|[0,40]|
|---|---|---|---|---|---|
|Grade|A|B|C|D|F|
|Freq.|40|96|138|99|47|



Over the years, the calculus grades in the department have been normally distributed with _µ_ = 63 and _σ_ = 18. Use a chi-square test to determine whether the professor’s grades may be considered to be a random sample from the same population. 

**Exercise 7.5.3.** Explain why in the chi-square test for homogeneity, just as in the chisquare test for independence, the number of degrees of freedom is _(a_ − 1 _)(b_ − 1 _)_ , where now _a_ is the number of subpopulations and _b_ the number of categories. 

**Exercise 7.5.4.** Assume the same data as in Example 7.5.5 and set up a chi-square test to test the homogeneity of age distribution over party affiliation, that is, test whether this sample indicates the same age distribution in each party. What general conclusion can you draw from this example? 

**Exercise 7.5.5.** My calculator produced the following list of twenty random numbers: 0.366, 0.428, 0.852, 0.602, 0.852, 0.598, 0.766, 0.627, 0.432, 0.939, 0.618, 0.217, 0.002, 0.060, 0.391, 0.004, 0.099, 0.288, 0.630, 0.499. 

Does this sample support the hypothesis that the calculator generates random numbers from the uniform distribution (apart from rounding) over the interval [0 _,_ 1]? 

**Exercise 7.5.6.** In an office, the numbers of incoming phone calls in thirty ten-minute periods were observed to be 3, 2, 1, 0, 0, 1, 4, 0, 0, 1, 1, 1, 2, 3, 2, 0, 0, 1, 2, 1, 1, 1, 2, 2, 3, 3, 2, 1, 4, 1. 

Does this sample support the hypothesis that the number of calls follows a Poisson distribution? 

7.6 Two-Sample Tests 

263 

**Exercise 7.5.7.** The following table shows the numbers of students distributed according to grade and sex in some of my recent elementary statistics classes: 

|Sex\Grade|A|B|C|D|F|P|
|---|---|---|---|---|---|---|
|M|5|6|4|4|7|5|
|F|9|11|9|11|9|8|



Does this sample support the hypothesis that in such classes grades are independent of sex? 

## **7.6 Two-Sample Tests** 

In many situations, we want to compare statistics gathered from two samples. For example, in testing medications, patients are assigned at random to two groups whenever possible: the treatment group, in which patients get the new drug to be tested, and the control group, in which patients get no treatment. To avoid bias, the assignment is usually double blind, that is, neither the patients, nor the physicians know who is in which group. To ensure this blindness, the patients in the control group are given something like a sugar pill (called a placebo), that has no effect, and both the patient and the administering physician are kept in the dark by an administrator who keeps a secret record of who received a real pill and who received a fake one. 

Other two-sample situations involve comparisons between analogous results, such as exam scores, incomes, prices, various health statistics, etc. in different years, or between different groups, such as men and women or Republicans and Democrats, and so on. 

Comparing the means of two independent normal or two arbitrary, large samples is very easy: 

**Definition 7.6.1 (Two-Sample** _**Z**_ **-Test).** In this test we compare the unknown means _µ_ 1 and _µ_ 2 of two populations, using two independent samples either (a) of arbitrary sizes _n_ 1 and _n_ 2 from two normal distributions with known _σ_ 1 and _σ_ 2 or (b) of large sizes _n_ 1 and _n_ 2 from any distributions so that _X_ 1 and _X_ 2 are nearly normal by the CLT. The null hypothesis is _H_ 0: _µ_ 1 = _µ_ 2, or equivalently, _µ_ = _µ_ 1 − _µ_ 2 = 0 and we want to test against one of the alternative hypotheses _HA_ : _µ >_ 0, _µ <_ 0, or _µ_ ̸= 0. Thus, in these two cases, _X_ 1 − _X_ 2 is normal or may be taken as normal. Hence, writing � _σ_ 1[2][and][ �] _[σ]_ 2[ 2][for the observed sample variances, we use the test] statistics, standard normal under _H_ 0, 

**==> picture [197 x 25] intentionally omitted <==**

in case (a), and 

**==> picture [197 x 24] intentionally omitted <==**

264 7 The Elements of Mathematical Statistics 

in case (b), where 

**==> picture [204 x 30] intentionally omitted <==**

and 

**==> picture [206 x 31] intentionally omitted <==**

From this point on, we proceed exactly as in the one-sample _Z_ -test. 

**==> picture [8 x 9] intentionally omitted <==**

We can verify that the distribution of the _Z_ above is standard normal in case (a) and nearly so in case (b): 

Under _H_ 0, in case (a), _X_ 1 and _X_ 2 are independent sample means of samples of sizes _n_ 1 and _n_ 2 from two normal populations with common mean _µ_ and standard deviations _σ_ 1 and _σ_ 2. Thus, the means of _X_ 1 and _X_ 2 are both the same _µ_ and their variances are _σ_[2] _/n_ 1 and _σ_[2] _/n_ 2. Hence, _X_ 1 − _X_ 2 is normal with mean 0 and standard deviation _σX_[=] � _(σ_ 1[2] _[/][n]_[1] _[)]_[ +] _[ (σ]_ 2[ 2] _[/][n]_[2] _[)]_[, and so] _[Z]_[=] _[(] X_ 1 − _X_ 2 _)/σX_[is standard] normal. In case (b), we just need to replace _σ_ 1 and _σ_ 2 by their estimates from the samples. 

_Example 7.6.1 (Exam Scores of Men and Women)._ On a calculus test at a certain large school, a random sample of 25 women had a mean score of 64 and SD of 14 and a random sample of 25 men had a mean score of 60 and SD of 12. Can we conclude that the women at this school do better in calculus? 

We use a large-sample _Z_ -test for the difference _µ_ = _µ_ 1 − _µ_ 2 of the two mean scores, with _µ_ 1 denoting the women’s mean score in the population and _µ_ 2 that of the men. We take _H_ 0: _µ_ = 0 and _HA_ : _µ >_ 0. The test statistic is _X_ 1 − _X_ 2, with _X_ 1 denoting the women’s mean score in the sample and _X_ 2 that of the men. The rejection region is ~~{~~ _x_ 1 − _x_ 2 ≥ 64 − 60}. We may assume that, under _H_ 0, _X_ 1 − _X_ 2 is approximately normal with SD ~~�~~ _(_ 14[2] + 12[2] _)/_ 25 ≈ 3 _._ 7. Thus, we obtain the P- value as P _(X_ − _Y_ ≥ 4| _H_ 0 _)_ = P _((X_ − _Y )/_ 3 _._ 7 ≥ 4 _/_ 3 _._ 7 _)_ ≈ 1 − _�(_ 4 _/_ 3 _._ 7 _)_ ≈ 0 _._ 14. Consequently, we accept the null hypothesis that the men and women have the same average score in the _population_ ; the discrepancy in the samples is probably just due to chance caused by the random selection process. 

_Example 7.6.2 (Osteoarthritis Treatment)._ D. O. Clegg et al.[9] have studied the effects of the popular supplements glucosamine, chondroitin sulfate, and the two in combination for painful knee osteoarthritis. Among many other results, they found that 188 of 313 randomly selected patients on placebo obtained at least 20% decrease in their WOMAC pain scores and 211 of 317 randomly selected patients on the combined supplements obtained a similar decrease. Do these results show a significant effect of the supplements versus the placebo? 

- 9 D. O. Clegg et al. Glucosamine, Chondroitin Sulfate, and the Two in Combination for Painful Knee Osteoarthritis. NEJM. Feb. 2006. 

7.6 Two-Sample Tests 265 

Now, the sample proportions _P_[�] 1 and _P_[�] 2 of successful decreases are binomial � � (divided by _n_ ) with expected values _p_ 1 = 188 _/_ 313 ≈ 0 _._ 601 and _p_ 2 = 211 _/_ 317 ≈ 0 _._ 666. We take _H_ 0: _p_ 2 = _p_ 1 and _HA_ : _p_ 2 _> p_ 1. For the computation of � _σ_ we use � the pooled samples with _p_ = 399 _/_ 630. Thus, under _H_ 0, _P_[�] 2 − _P_[�] 1 is approximately normal with mean _µ_ = 0 and 

**==> picture [227 x 66] intentionally omitted <==**

Hence, P _(P_[�] 2 − _P_[�] 1 _>_ 0 _._ 065 _)_ ≈ 1 − _�(_ 0 _._ 065 _/_ 0 _._ 0384 _)_ ≈ 1 − _�(_ 1 _._ 693 _)_ ≈ 0 _._ 045. The effect seems to be just barely significant. 

Note, however, that the authors reported an unexplained P-value of 0.09 and drew the conclusion that the result was not significant. The discrepancy is probably due to their use of a two-tailed test, but that seems to be unwarranted, since we want to test the efficacy of the supplements, and not their absolute difference from the placebo. Among their other results, however, they reported a much more significant response to the combined therapy for patients with moderate-to-severe pain at baseline, than the numbers above for all patients. (See Exercise 7.6.4.) 

The very high placebo effect can probably be explained by the patients’ use of acetaminophen in addition to the experiment. ♦ 

The _t_ -test can also be generalized for two independent samples: 

**Definition 7.6.2 (Two-Sample** _**t**_ **-Test).** In this test we compare the unknown means _µ_ 1 and _µ_ 2 of two normal populations with unknown common _σ_ = _σ_ 1 = _σ_ 2, using independent, small samples of sizes _n_ 1 and _n_ 2, respectively, from the two normal distributions. Again, the test hypotheses are _H_ 0: _µ_ 1 = _µ_ 2, or equivalently, _µ_ = _µ_ 1 − _µ_ 2 = 0, and one of the alternatives _HA_ : _µ >_ 0 _, µ <_ 0, or _µ_ ̸= 0. Under _H_ 0, with 

the test statistic 

**==> picture [242 x 87] intentionally omitted <==**

has a _t_ -distribution with _n_ 1 + _n_ 2 − 2 degrees of freedom. 

We consider this test only under the assumption _σ_ 1 = _σ_ 2, which is very reasonable in many applications. For instance, if the two samples are taken from a treatment group and a control group, then the assumption underlying _H_ 0, that the treatment has 

266 7 The Elements of Mathematical Statistics 

no effect, would imply that the two populations have the same characteristics, and so not only their means but also their variances are equal. The case _σ_ 1 ̸= _σ_ 2 is discussed in more advanced texts. 

We can verify the distribution of the _T_ above as follows: 

Under _H_ 0, _X_ 1 and _X_ 2 are sample means of samples of sizes _n_ 1 and _n_ 2 from a normal population with mean _µ_ and standard deviation _σ_ . Thus, their means are the same _µ_ and their variances are _σ_[2] _/n_ 1 and _σ_[2] _/n_ 2. Hence, _X_ 1 − _X_ 2 is normal with standard deviation ~~_σ_~~ _X_[=] ~~�~~ _(σ_[2] _/n_ 1 _)_ + _(σ_[2] _/n_ 2 _)_ , and _Z_ = _(X_ 1 − _X_ 2 _)/_ ~~_σ_~~ _X_[is standard] normal. 

By Theorem 7.4.2, 

**==> picture [309 x 28] intentionally omitted <==**

are chi-square random variables with _n_ 1 − 1 and _n_ 2 − 1 degrees of freedom, respectively. Thus, 

**==> picture [198 x 25] intentionally omitted <==**

is chi-square with _n_ 1 + _n_ 2 − 2 degrees of freedom. 

Hence, by Theorem 7.4.5, 

**==> picture [213 x 25] intentionally omitted <==**

has a _t_ -distribution with _n_ 1 + _n_ 2 − 2 degrees of freedom. Now, we show that this _U_ is the same as the _T_ in Equation 7.134. 

Indeed, _�_[�] 1[2][=] _[S]_ 1[2] _[/][n]_[1][and][ �] _[�]_ 2[2][=] _[S]_ 2[2] _[/][n]_[2][, and so,] 

**==> picture [211 x 26] intentionally omitted <==**

Thus, 

**==> picture [312 x 131] intentionally omitted <==**

as was to be shown. 

7.6 Two-Sample Tests 267 

_Example 7.6.3 (Cure for Stuttering in Children)._ Mark Jones et al.[10] conducted an experiment in which they compared a treatment, called the Lidcombe Programme, with “no treatment” as control. Here we describe a much abbreviated version of the experiment and the results. 

“The children allocated to the Lidcombe programme arm received the treatment according to the programme manual. Throughout the programme, parents provide verbal contingencies for periods of stutter free speech and for moments of stuttering. This occurs in conversational exchanges with the child in the child’s natural environment. The contingencies for stutter free speech are acknowledgment (“that was smooth”), praise (“that was good talking”), and request for self evaluation (“were there any bumpy words then?”). The contingencies for unambiguous stuttering are acknowledgment (“that was a bit bumpy”) and request for self correction (“can you say that again?”). The programme is conducted under the guidance of a speech pathologist. During the first stage of the programme, a parent conducts the treatment for prescribed periods each day, and parent and child visit the speech pathologist once a week. The second stage starts when stuttering has been maintained at a frequency of less than 1.0% of syllables stuttered over three consecutive weeks inside and outside the clinic and is designed to maintain those low levels.” 

The authors measured the severity of stuttering (% of syllables stuttered) before randomization (that is, the random assignment of children to the two groups) and after nine months. They assumed that the hypothetical populations corresponding to the two groups were normal and independent, and consequently, they used a two-sample _t_ -test. They obtained the following means and SD’s (the latter in parentheses): 

||Treatment|Control|
|---|---|---|
|_n_|27|20|
|Before|6.4 (4.3)|6.8 (4.9)|
|At nine months|1.5 (1.4)|3.9 (3.5)|



At nine months, from Equation 7.132, � ~~_σ_~~ _X_ 2− _X_ 1[=] ~~�~~ _(_ 1 _._ 4[2] _/_ 27 _)_ + _(_ 3 _._ 5[2] _/_ 20 _)_ ≈ 0 _._ 8. Thus, a 95% confidence interval for the difference _δ_ = _µ_ 2 − _µ_ 1 between the two populations in average % of syllables stuttered at nine months is approximately 2 _._ 4 ± 1 _._ 6. 

Apparently, the authors made no use of the “before randomization” figures. They should have compared the _improvements_ of the two groups: 6 _._ 4 − 1 _._ 5 = 4 _._ 9 to 6 _._ 8 − 3 _._ 9 = 2 _._ 9, rather than just the end results. We cannot do this comparison from the data presented, because we have no way of knowing the SD’s of these differences. The “before” and “after” figures are not independent, since they refer to the same children, and so we cannot use Equation 7.132 to compute the SD’s of the improvements. The only way these SD’s could have been obtained, would have been to note the improvement of each child, and to compute the SD’s from those. 

- 10 Randomised controlled trial of the Lidcombe programme of early stuttering intervention. Mark Jones et al., BMJ Sep. 2005. 

268 7 The Elements of Mathematical Statistics 

To test the significance of the nine months results, the authors considered _H_ 0: _δ_ = 0 and _HA_ : _δ >_ 0. Under _H_ 0 the _t_ -value for the difference is about 2 _._ 4 _/_ [0 _._ 8 ·[√] _(_ 27 + 20 _)/(_ 27 + 20 − 2 _)_ ] ≈ 2 _._ 9 with _n_ 1 + _n_ 2 − 2 = 45 degrees of freedom. By statistical software, P _(T >_ 2 _._ 9 _)_ ≈ 0 _._ 003. This result is highly significant: the treatment is effective. ♦ 

Next, we present a test for comparing the _variances_ of two independent normal populations. Since the normalized sample variances from Equation 7.135 are chisquare, with _n_ 1 − 1 and _n_ 2 − 1 degrees of freedom, respectively, it is customary to compare the _unbiased_ sample variances 

and 

**==> picture [230 x 71] intentionally omitted <==**

to each other. For this comparison we use their _ratio_ , rather than their difference, because when _σ_ 1 = _σ_ 2 = _σ_ , the sampling distribution of the difference depends on _σ_ , but that of the ratio does not. 

Such a ratio has a special, somewhat unfortunately named distribution, because it conflicts with the notation for d.f.’s. It was so named in honor of its discoverer, Ronald A. Fisher. 

**Definition 7.6.3 (** _**F**_ **-Distributions).** Let _χm_[2][and] _[χ] n_[2][be][independent][chi-square][ran-] dom variables with _m_ and _n_ degrees of freedom, respectively. Then 

**==> picture [215 x 27] intentionally omitted <==**

is said to have an _F_ -distribution with _m_ and _n_ degrees of freedom. 

**Theorem 7.6.1 (Density of** _**F**_ **-Distributions).** _The density of the Fm,n above is given by_ 

**==> picture [248 x 44] intentionally omitted <==**

_where_ 

**==> picture [218 x 29] intentionally omitted <==**

_Proof._ Theorem 6.120 gives the density of a chi-square variable as 

7.6 Two-Sample Tests 269 

**==> picture [267 x 44] intentionally omitted <==**

Hence, by Example 4.3.1, the density of _χn_[2] _[/][n]_[ is] 

**==> picture [297 x 43] intentionally omitted <==**

Now, we apply Theorem 7.4.3 to the ratio of the two scaled chi-square random variables in Definition 7.6.3, with densities as given in Equation 7.145: For _x >_ 0, 

**==> picture [315 x 97] intentionally omitted <==**

If we change the variable _y_ to _u_ = [ _(mx_ + _n)y_ ] _/_ 2 in the last integral, then we get 

**==> picture [319 x 73] intentionally omitted <==**

Note that the explicit expression for the _F_ -density is not very useful. We obtain associated probabilities from tables or by computer. 

**Definition 7.6.4 (** _**F**_ **-Test).** We use this test for comparing the standard deviations _σ_ 1 and _σ_ 2 of two normal populations with unknown _σ_ 1 and _σ_ 2 and arbitrary _µ_ 1 and _µ_ 2. We take two independent samples of arbitrary sizes _n_ 1 and _n_ 2, respectively, from the two populations. The null hypothesis is _H_ 0: _σ_ 1 = _σ_ 2, and we test against one of the alternative hypotheses _HA_ : _σ_ 1 _< σ_ 2, _σ_ 1 _> σ_ 2, or _σ_ 1 ̸= _σ_ 2. We consider the test statistic _V_[�] 1 _/V_[�] 2 (see Equation 7.140), which has an _F_ -distribution with _n_ 1 and _n_ 2 degrees of freedom under _H_ 0. 

Let us mention that this test is very sensitive to deviations from normality, and if the populations are not very close to normal, then other tests must be used. 

270 7 The Elements of Mathematical Statistics 

_Example 7.6.4 (Oxygen in Wastewater)._ Miller and Miller[11] discuss the following example. A proposed method for the determination of the chemical oxygen demand of wastewater is compared with the accepted mercury salt method. The measurements are assumed to come from independent normal populations. The new method is considered to be better than the old one, if its SD is smaller than the SD of the old method. 

The following results were obtained: 

||�_µ_(mg/L)|�_V_ (mg/L)|_n_|
|---|---|---|---|
|1. Standard Method|72|10.96|6|
|2. Proposed Method|72|2.28|8|



Thus, we use the test statistic _F_ 5 _,_ 7, which now has the value 10 _._ 96 _/_ 2 _._ 28 ≈ 4 _._ 8. The null hypothesis is _H_ 0: _σ_ 1 = _σ_ 2, and the alternative is _HA_ : _σ_ 1 _> σ_ 2. Thus, the P-value is the probability of the right tail. Statistical software gives _P(F_ 5 _,_ 7 _>_ 4 _._ 8 _)_ ≈ 0 _._ 03. This result is significant, that is, we accept _HA_ that the new method is better. 

## **Exercises** 

**Exercise 7.6.1.** St. John’s wort extract (hypericum) is a popular herbal supplement for the treatment of depression. Researchers in Germany conducted an experiment, in which they showed that it compares favorably with a standard drug called paroxetine.[12] Among other results, they found the following mean decreases on the Montgomery– Asberg depression rating scale, from baseline to day 42:[˚] 

||Hypericum|Paroxetine|
|---|---|---|
|_n_|122|122|
|mean (SD)|16.4 (10.7)|12.6 (10.6)|



Find the P-value of a two-sample _z_ -test, to show that the superior efficacy of St. John’s wort extract is highly significant. 

**Exercise 7.6.2.** Show that a random variable _X_ has a _t_ distribution with _n_ degrees of freedom if and only if _X_[2] has an _F_ distribution with 1 and _n_ degrees of freedom. 

**Exercise 7.6.3.** Prove that _E(Fm,n)_ = _n/(n_ − 2 _)_ if _n >_ 2. _Hint:_ Use the independence of the chi-square variables in the definition of _Fm,n_ . 

> 11 Statistics for Analytical Chemistry, J.C. Miller and J. N. Miller. 

> 12 Acute treatment of moderate to severe depression with hypericum extract WS 5570 (St John’s wort): randomised controlled double blind non-inferiority trial versus paroxetine. A. Szegedi, R. Kohnen, A. Dienel, M. Kieser, BMJ, March 2005. 

7.7 Kolmogorov–Smirnov Tests 

271 

**Exercise 7.6.4.** D. O. Clegg et al. (Footnote 9, page 264) reported a highly significant response to the combined therapy with glucosamine and chondroitin sulfate for patients with moderate-to-severe pain at baseline. They found that 38 of 70 such, randomly selected patients on placebo obtained at least 20% decrease in their WOMAC pain scores and 57 of 72 such, randomly selected patients on the combined supplements obtained a similar decrease. Find the P-value of the effect of the supplements versus the placebo. 

## **7.7 Kolmogorov–Smirnov Tests** 

In the 1930s two Russian mathematicians A. N. Kolmogorov and N. V. Smirnov developed several goodness of fit tests, two of which we are going to describe here. The first of these tests is designed to determine whether sample data come from a given distribution, and the second test, whether data of two samples come from the same distribution or not. These are instances of nonparametric tests. 

These tests use a distribution function constructed from sample data: 

**Definition 7.7.1 (Empirical or Sample Distribution Function).** Let _x_ 1 _, x_ 2 _, . . . , xn_ be arbitrary real numbers, and assign probability 1 _/n_ to each of these numbers. The distribution function corresponding to this probability distribution is called the corresponding empirical or sample distribution function _Fn(x)_ . In other words, 

**==> picture [234 x 21] intentionally omitted <==**

Clearly, _Fn(x)_ is a step function, increasing from 0 to 1, and is continuous from the right. If the _xi_ values are distinct, then _Fn(x)_ has a jump of size 1 _/n_ at each of the _xi_ values. If the _xi_ are sample values from a population with continuous _F_ , then they should be distinct, although in practice they may not be, because of rounding. 

_Example 7.7.1 (An Empirical Distribution Function)._ The graph in Figure 7.5 shows the empirical distribution function for a sample of size _n_ = 4 with distinct _xi_ values. It has jumps of size 1 _/_ 4 at the sample values _x_ 1 _, x_ 2 _, x_ 3 _, x_ 4. ♦ 

The tests of Kolmogorov and Smirnov use the following quantity as a test statistic: 

**Definition 7.7.2 (Kolmogorov–Smirnov Distance).** The Kolmogorov–Smirnov (K– S) distance of two distribution functions _F_ and _G_ is defined as the quantity 

**==> picture [217 x 16] intentionally omitted <==**

(See Figure 7.6.) 

272 7 The Elements of Mathematical Statistics 

**==> picture [158 x 137] intentionally omitted <==**

**Fig. 7.5.** 

**Lemma 7.7.1 (Alternative Expression for a K–S Distance).** _If F is a continuous d.f. and Fn an empirical d.f. for distinct xi values, then the K–S distance of F and Fn is given by_ 

**==> picture [305 x 25] intentionally omitted <==**

_Proof._ Assume that the _xi_ values are in increasing order and let _x_ 0 = −∞. 

Clearly, sup _x_ | _F(x)_ − _Fn(x)_ | must be attained at one of the _xi_ values. For, on an interval [ _xi_ −1 _, xi )_ or _(_ −∞ _, x_ 1 _)_ , where _Fn(x)_ is constant, _F(x)_ − _Fn(x)_ is increasing (together with _F(x)_ ), and so its supremum is reached at the right 

**==> picture [146 x 126] intentionally omitted <==**

**Fig. 7.6.** 

7.7 Kolmogorov–Smirnov Tests 

273 

endpoint _xi_ of the interval, and its minimum at the left endpoint _xi_ −1 of the interval. Thus, sup _xi_ −1≤ _x<xi_ | _F(x)_ − _Fn(x)_ | is the larger of the vertical distances | _F(xi_ −1 _)_ − _Fn(xi_ −1 _)_ | and | _F(xi )_ − _Fn(xi )_ |, and so sup _x_ | _F(x)_ − _Fn(x)_ | is the largest of the 2 _n_ such distances. This maximum distance can also be found by first finding the larger of the two distances at each _xi_ , that is, the larger of the vertical distances from the graph of _F_ to the two corners of the graph of _Fn_ at _xi_ and then finding the maximum of those as _i_ varies from 1 to _n_ . This procedure can be done without absolute values as stated in the lemma. ■ 

**Definition 7.7.3 (One-Sample Kolmogorov–Smirnov Test).** Suppose we want to test whether a certain random variable _X_ has a given continuous d.f. _F_ (the null hypothesis) or not (the alternative hypothesis). 

Consider a random sample of _X_ with distinct observed values _x_ 1 _, x_ 2 _, . . . , xn_ . Construct the corresponding empirical d.f. _Fn_ and find the K–S distance _dn_ between _F_ and _Fn_ . Tables and software are available for the null distribution of the random variable 

**==> picture [311 x 25] intentionally omitted <==**

For small samples, use one of those to find the P-value P _(Dn_ ≥ _dn)_ . For large _n_ , use the formula 

**==> picture [252 x 30] intentionally omitted <==**

Reject the null hypothesis if P is small and accept it otherwise. 

## **Remarks.** 

1. The null distribution of _Dn_ does not depend on _F_ , that is, a single table works for any continuous _F_ . 

2. For discrete random variables, the P-values given in the table are only upper bounds, that is, the true P-value can be much smaller than the one obtained from the table. Thus, the K–S test can also be used for discrete random variables if it leads to the rejection of _H_ 0. 

3. _F_ must be fully specified. If parameters are estimated from the data, then the test is only approximate. Separate tables have been obtained by simulation for the most important parametric families of distributions to deal with this problem; we do not discuss them. 

4. The test is more sensitive to data at the center of the distribution than at the tails. Various modifications have been developed to correct for this problem; we do not discuss them. 

5. For small samples, the test has low power for type 2 errors, that is, it accepts the null hypothesis too easily when it should not. 

274 7 The Elements of Mathematical Statistics 

_Example 7.7.2 (Are Grades Normal?)._ In a small class, the grades on a calculus exam were 12, 19, 22, 43, 52, 56, 68, 76, 88, 95. Do they come from a normal distribution? First, we compute _µ_ and _σ_ of the data, and then we use a K–S test as follows: We find _µ_ ≈ 53 and _σ_ ≈ 29 and we take _F_ to be the normal d.f. with these parameters. Also, _n_ = 10, and so _Fn_ is a step function with jumps of size 1 _/_ 10. Below, we tabulate the values of _F(xi )_ , _Fn(xi )_ , _di_[+] = _Fn(xi )_ − _F(xi )_ , and _di_[−] = _F(xi )_ − _Fn(xi )_ + _(_ 1 _/n)_ = _(_ 1 _/n)_ − _di_[+][, for each grade] _[ x][i]_[:] 

|_xi_|12|19|22|43|52|56|68|76|88|95|
|---|---|---|---|---|---|---|---|---|---|---|
|_F(xi)_|0_._079|0_._121|0_._143|0_._365|0_._486|0_._541|0_._698|0_._786|0_._886|0_._926|
|_Fn(xi)_|0_._1|0_._2|0_._3|0_._4|0_._5|0_._6|0_._7|0_._8|0_._9|1|
|_d_+<br>_i_|0_._021|0_._079|0_._157|0_._035|0_._014|0_._059|0_._002|0_._014|0_._014|0_._074|
|_d_−<br>_i_|0_._079|0_._021|−_._057|0_._065|0_._086|0_._041|0_._098|0_._086|0_._086|0_._026|



Hence _dn_ ≈ 0 _._ 157. In the table, the entry for _n_ = 10 under P = 0 _._ 20 is 0.322. A smaller _dn_ supports _H_ 0 more strongly. Thus, 0.157 would fall under a P-value considerably higher than 0.20. So, we accept the null hypothesis: the grades may well come from a normal distribution. 

**Definition 7.7.4 (Two-Sample Kolmogorov–Smirnov Test).** Suppose we want to test whether two independent random samples of sizes _m_ and _n_ respectively, have the same continuous d.f. (the null hypothesis) or not (the alternative hypothesis). 

Let _Fm(x)_ and _Gn(x)_ denote the empirical distribution functions of the two samples. Compute their K–S distance 

**==> picture [227 x 16] intentionally omitted <==**

We have tables and software for the null-distribution of the corresponding test statistic _Dmn_ . For small samples, use one of those to find the P-value P _(Dmn_ ≥ _dmn)_ . For large samples, use the formula 

**==> picture [265 x 31] intentionally omitted <==**

Reject the null hypothesis if P is small and accept it otherwise. 

_Example 7.7.3 (Grades of Men and Women)._ Suppose that on an exam in a large statistics class, the grades of _m_ = 5 randomly selected men were 25, 36, 58, 79, 96 and the grades of _n_ = 6 randomly selected women were 32, 44, 51, 66, 89, 93. Use the two-sample K–S test to determine whether the two sets come from the same distribution. 

We want to use the result of Exercise 7.7.3 to compute _dmn_ . We list the necessary quantities in the following table: 

275 

7.7 Kolmogorov–Smirnov Tests 

||_zi_|_zi_|25|25|36|36|58|58|79|79|96|96|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
||_Fm(zi)_||1_/_5||2_/_5||3_/_5||4_/_5||1||
||_Gn(zi)_||0||1_/_6||3_/_6||4_/_6||1||
|||_Fm(zi)_−_Gn(zi)_|||6_/_30||7_/_30||3_/_30||4_/_30||0_/_30||
||_zi_|32||44||51||66||89||93|
||_Fm(zi)_|1_/_5||2_/_5||2_/_5||3_/_5||4_/_5||4_/_5|
||_Gn(zi)_|1_/_6||2_/_6||3_/_6||4_/_6||5_/_6||1|
||_Fm(zi)_−_Gn(zi)_|||1_/_30||2_/_30||3_/_30||2_/_30||1_/_30||6_/_30|



Hence, _dmn_ = 7 _/_ 30. The critical value at _m_ = 5 and _n_ = 6 in the two-sample K–S table for _α_ = 0 _._ 05 is 20 _/_ 30. Since _dmn_ is less than this, we accept the null hypothesis, that the men and women have the same grade distribution, at the 5% level. In fact, the P-value is apparently much higher than 0.05. (In general, a small _dmn_ value supports the null hypothesis, while a high one supports the alternative.) 

## **Exercises** 

**Exercise 7.7.1.** Use the one-sample K–S test to determine whether a sample of size _n_ = 300 comes from a population with a given continuous d.f. _F_ , if _dn_ = 0 _._ 06. 

**Exercise 7.7.2.** Suppose the grades in a class were 20, 70, 20, 40, 70, 50, 50, 70, 80, 80. Find and plot the empirical d.f. of this sample. 

**Exercise 7.7.3.** Let _x_ 1 _, x_ 2 _, . . . , xm_ and _y_ 1 _, y_ 2 _, . . . , yn_ be the observed values of two samples. Let { _z_ 1 _, z_ 2 _, . . . , zl_ } = { _x_ 1 _, x_ 2 _, . . . , xm_ } ∪{ _y_ 1 _, y_ 2 _, . . . , yn_ }. Prove that _dmn_ = max _i_ | _Fm(zi )_ − _Gn(zi )_ |. 

**Exercise 7.7.4.** In Exercise 7.5.5 twenty random numbers from a calculator were given and the chi-square test was used to decide whether the calculator generates random numbers from the uniform distribution (apart from rounding) over the interval [0 _,_ 1]. Answer the same question using the K–S test. 

**Exercise 7.7.5.** Suppose we have two samples of sizes _m_ = 200 and _n_ = 300, respectively, and we find _dmn_ = 0 _._ 08. Use the two-sample K–S test to decide whether to accept _H_ 0 that they come from the same population. 

**Exercise 7.7.6.** Suppose the grades in samples other than in Example 7.7.3 were found to be 25, 28, 39, 52, 75, 96 for the men and 38, 44, 51, 66, 89, 93, 98 for the women. Use the two-sample K–S test to determine whether the two sets come from the same distribution. 

# **Appendix I: Tables** 

278 Appendix I: Tables 

**Table 1.** Standard normal d.f. 

|**Table 1.** Standard normal d.f.|**Table 1.** Standard normal d.f.|
|---|---|
|_�(z)_=<br>�_z_<br>−∞<br>1<br>~~√~~<br>2_π_<br>_e_−_u_2_/_2 _du_ = _P(Z_ ≤_z)_||
|_z_|0<br>1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9|
|0.0<br>0.1<br>0.2<br>0.3<br>0.4<br>0.5<br>0.6<br>0.7<br>0.8<br>0.9<br>1.0<br>1.1<br>1.2<br>1.3<br>1.4<br>1.5<br>1.6<br>1.7<br>1.8<br>1.9<br>2.0<br>2.1<br>2.2<br>2.3<br>2.4<br>2.5<br>2.6<br>2.7<br>2.8<br>2.9<br>3.0|0.5000<br>0.5040<br>0.5080<br>0.5120<br>0.5160<br>0.5199<br>0.5239<br>0.5279<br>0.5319<br>0.5359<br>0.5398<br>0.5438<br>0.5478<br>0.5517<br>0.5557<br>0.5596<br>0.5636<br>0.5675<br>0.5714<br>0.5753<br>0.5793<br>0.5832<br>0.5871<br>0.5910<br>0.5948<br>0.5987<br>0.6026<br>0.6064<br>0.6103<br>0.6141<br>0.6179<br>0.6217<br>0.6255<br>0.6293<br>0.6331<br>0.6368<br>0.6406<br>0.6443<br>0.6480<br>0.6517<br>0.6554<br>0.6591<br>0.6628<br>0.6664<br>0.6700<br>0.6736<br>0.6772<br>0.6808<br>0.6844<br>0.6879<br>0.6915<br>0.6950<br>0.6985<br>0.7019<br>0.7054<br>0.7088<br>0.7123<br>0.7157<br>0.7190<br>0.7224<br>0.7257<br>0.7291<br>0.7324<br>0.7357<br>0.7389<br>0.7422<br>0.7454<br>0.7486<br>0.7517<br>0.7549<br>0.7580<br>0.7611<br>0.7642<br>0.7673<br>0.7703<br>0.7734<br>0.7764<br>0.7794<br>0.7823<br>0.7852<br>0.7881<br>0.7910<br>0.7939<br>0.7967<br>0.7995<br>0.8023<br>0.8051<br>0.8078<br>0.8106<br>0.8133<br>0.8159<br>0.8186<br>0.8212<br>0.8238<br>0.8264<br>0.8289<br>0.8315<br>0.8340<br>0.8365<br>0.8389<br>0.8413<br>0.8438<br>0.8461<br>0.8485<br>0.8508<br>0.8531<br>0.8554<br>0.8577<br>0.8599<br>0.8621<br>0.8643<br>0.8665<br>0.8686<br>0.8708<br>0.8729<br>0.8749<br>0.8770<br>0.8790<br>0.8810<br>0.8830<br>0.8849<br>0.8869<br>0.8888<br>0.8907<br>0.8925<br>0.8944<br>0.8962<br>0.8980<br>0.8997<br>0.9015<br>0.9032<br>0.9049<br>0.9066<br>0.9082<br>0.9099<br>0.9115<br>0.9131<br>0.9147<br>0.9162<br>0.9177<br>0.9192<br>0.9207<br>0.9222<br>0.9236<br>0.9251<br>0.9265<br>0.9278<br>0.9292<br>0.9306<br>0.9319<br>0.9332<br>0.9345<br>0.9357<br>0.9370<br>0.9382<br>0.9394<br>0.9406<br>0.9418<br>0.9430<br>0.9441<br>0.9452<br>0.9463<br>0.9474<br>0.9484<br>0.9495<br>0.9505<br>0.9515<br>0.9525<br>0.9535<br>0.9545<br>0.9554<br>0.9564<br>0.9573<br>0.9582<br>0.9591<br>0.9599<br>0.9608<br>0.9616<br>0.9625<br>0.9633<br>0.9641<br>0.9648<br>0.9656<br>0.9664<br>0.9671<br>0.9678<br>0.9686<br>0.9693<br>0.9700<br>0.9706<br>0.9713<br>0.9719<br>0.9726<br>0.9732<br>0.9738<br>0.9744<br>0.9750<br>0.9756<br>0.9762<br>0.9767<br>0.9772<br>0.9778<br>0.9783<br>0.9788<br>0.9793<br>0.9798<br>0.9803<br>0.9808<br>0.9812<br>0.9817<br>0.9821<br>0.9826<br>0.9830<br>0.9834<br>0.9838<br>0.9842<br>0.9846<br>0.9850<br>0.9854<br>0.9857<br>0.9861<br>0.9864<br>0.9868<br>0.9871<br>0.9874<br>0.9878<br>0.9881<br>0.9884<br>0.9887<br>0.9890<br>0.9893<br>0.9896<br>0.9898<br>0.9901<br>0.9904<br>0.9906<br>0.9909<br>0.9911<br>0.9913<br>0.9916<br>0.9918<br>0.9920<br>0.9922<br>0.9925<br>0.9927<br>0.9929<br>0.9931<br>0.9932<br>0.9934<br>0.9936<br>0.9938<br>0.9940<br>0.9941<br>0.9943<br>0.9945<br>0.9946<br>0.9948<br>0.9949<br>0.9951<br>0.9952<br>0.9953<br>0.9955<br>0.9956<br>0.9957<br>0.9959<br>0.9960<br>0.9961<br>0.9962<br>0.9963<br>0.9964<br>0.9965<br>0.9966<br>0.9967<br>0.9968<br>0.9969<br>0.9970<br>0.9971<br>0.9972<br>0.9973<br>0.9974<br>0.9974<br>0.9975<br>0.9976<br>0.9977<br>0.9977<br>0.9978<br>0.9979<br>0.9979<br>0.9980<br>0.9981<br>0.9981<br>0.9982<br>0.9982<br>0.9983<br>0.9984<br>0.9984<br>0.9985<br>0.9985<br>0.9986<br>0.9986<br>0.9987<br>0.9990<br>0.9993<br>0.9995<br>0.9997<br>0.9998<br>0.9998<br>0.9999<br>0.9999<br>1.0000|



Appendix I: Tables 279 

**Table 2.** Percentiles of the _t_ distribution 

**==> picture [152 x 44] intentionally omitted <==**

|_d f_|_t._60|_t._70|_t._80|_t._90|_t._95|_t._975|_t._99|_t._995|
|---|---|---|---|---|---|---|---|---|
|1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>40<br>60<br>120<br>∞|.325<br>.289<br>.277<br>.271<br>.267<br>.265<br>.263<br>.262<br>.261<br>.260<br>.260<br>.259<br>.259<br>.258<br>.258<br>.258<br>.257<br>.257<br>.257<br>.257<br>.257<br>.256<br>.256<br>.256<br>.256<br>.256<br>.256<br>.256<br>.256<br>.256<br>.255<br>.254<br>.254<br>.253|.727<br>.617<br>.584<br>.569<br>.559<br>.553<br>.549<br>.546<br>.543<br>.542<br>.540<br>.539<br>.538<br>.537<br>.536<br>.535<br>.534<br>.534<br>.533<br>.533<br>.532<br>.532<br>.532<br>.531<br>.531<br>.531<br>.531<br>.530<br>.530<br>.530<br>.529<br>.527<br>.526<br>.524|1.376<br>1.061<br>.978<br>.941<br>.920<br>.906<br>.896<br>.889<br>.883<br>.879<br>.876<br>.873<br>.870<br>.868<br>.866<br>.865<br>.863<br>.862<br>.861<br>.860<br>.859<br>.858<br>.858<br>.857<br>.856<br>.856<br>.855<br>.855<br>.854<br>.854<br>.851<br>.848<br>.845<br>.842|3.078<br>1.886<br>1.638<br>1.533<br>1.476<br>1.440<br>1.415<br>1.397<br>1.383<br>1.372<br>1.363<br>1.356<br>1.350<br>1.345<br>1.341<br>1.337<br>1.333<br>1.330<br>1.328<br>1.325<br>1.323<br>1.321<br>1.319<br>1.318<br>1.316<br>1.315<br>1.314<br>1.313<br>1.311<br>1.310<br>1.303<br>1.296<br>1.289<br>1.282|6.314<br>2.920<br>2.353<br>2.132<br>2.015<br>1.943<br>1.895<br>1.860<br>1.833<br>1.812<br>1.796<br>1.782<br>1.771<br>1.761<br>1.753<br>1.746<br>1.740<br>1.734<br>1.729<br>1.725<br>1.721<br>1.717<br>1.714<br>1.711<br>1.708<br>1.706<br>1.703<br>1.701<br>1.699<br>1.697<br>1.684<br>1.671<br>1.658<br>1.645|12.706<br>4.303<br>3.182<br>2.776<br>2.571<br>2.447<br>2.365<br>2.306<br>2.262<br>2.228<br>2.201<br>2.179<br>2.160<br>2.145<br>2.131<br>2.120<br>2.110<br>2.101<br>2.093<br>2.086<br>2.080<br>2.074<br>2.069<br>2.064<br>2.060<br>2.056<br>2.052<br>2.048<br>2.045<br>2.042<br>2.021<br>2.000<br>1.980<br>1.960|31.821<br>6.965<br>4.541<br>3.747<br>3.365<br>3.143<br>2.998<br>2.896<br>2.821<br>2.764<br>2.718<br>2.681<br>2.650<br>2.624<br>2.602<br>2.583<br>2.567<br>2.552<br>2.539<br>2.528<br>2.518<br>2.508<br>2.500<br>2.492<br>2.485<br>2.479<br>2.473<br>2.467<br>2.462<br>2.457<br>2.423<br>2.390<br>2.358<br>2.326|63.657<br>9.925<br>5.841<br>4.604<br>4.032<br>3.707<br>3.499<br>3.355<br>3.250<br>3.169<br>3.106<br>3.055<br>3.012<br>2.977<br>2.947<br>2.921<br>2.898<br>2.878<br>2.861<br>2.845<br>2.831<br>2.819<br>2.807<br>2.797<br>2.787<br>2.779<br>2.771<br>2.763<br>2.756<br>2.750<br>2.704<br>2.660<br>2.617<br>2.576|



280 Appendix I: Tables 

**Table 3.** Percentiles of the _χ_[2] distribution 

**==> picture [160 x 42] intentionally omitted <==**

|_d f_|_χ_2<br>_._005|_χ_2<br>_._01|_χ_2<br>_._025|_χ_2<br>_._05|_χ_2<br>_._10|_χ_2<br>_._90|_χ_2<br>_._95|_χ_2<br>_._975|_χ_2<br>_._99|_χ_2<br>_._995|
|---|---|---|---|---|---|---|---|---|---|---|
|1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>18<br>20<br>24<br>30<br>40<br>60<br>120|.000039<br>.0100<br>.0717<br>.207<br>.412<br>.676<br>.989<br>1.34<br>1.73<br>2.16<br>2.60<br>3.07<br>3.57<br>4.07<br>4.60<br>5.14<br>6.26<br>7.43<br>9.89<br>13.79<br>20.71<br>35.53<br>83.85|.00016<br>.0201<br>.115<br>.297<br>.554<br>.872<br>1.24<br>1.65<br>2.09<br>2.56<br>3.05<br>3.57<br>4.11<br>4.66<br>5.23<br>5.81<br>7.01<br>8.26<br>10.86<br>14.95<br>22.16<br>37.48<br>86.92|.00098<br>.0506<br>.216<br>.484<br>.831<br>1.24<br>1.69<br>2.18<br>2.70<br>3.25<br>3.82<br>4.40<br>5.01<br>5.63<br>6.26<br>6.91<br>8.23<br>9.59<br>12.40<br>16.79<br>24.43<br>40.48<br>91.58|.0039<br>.1026<br>.352<br>.711<br>1.15<br>1.64<br>2.17<br>2.73<br>3.33<br>3.94<br>4.57<br>5.23<br>5.89<br>6.57<br>7.26<br>7.96<br>9.39<br>10.85<br>13.85<br>18.49<br>26.51<br>43.19<br>95.70|.0158<br>.2107<br>.584<br>1.064<br>1.61<br>2.20<br>2.83<br>3.49<br>4.17<br>4.87<br>5.58<br>6.30<br>7.04<br>7.79<br>8.55<br>9.31<br>10.86<br>12.44<br>15.66<br>20.60<br>29.05<br>46.46<br>100.62|2.71<br>4.61<br>6.25<br>7.78<br>9.24<br>10.64<br>12.02<br>13.36<br>14.68<br>15.99<br>17.28<br>18.55<br>19.81<br>21.06<br>22.31<br>23.54<br>25.99<br>28.41<br>33.20<br>40.26<br>51.81<br>74.40<br>140.23|3.84<br>5.99<br>7.81<br>9.49<br>11.07<br>12.59<br>14.07<br>15.51<br>16.92<br>18.31<br>19.68<br>21.03<br>22.36<br>23.68<br>25.00<br>26.30<br>28.87<br>31.41<br>36.42<br>43.77<br>55.76<br>79.08<br>146.57|5.02<br>7.38<br>9.35<br>11.14<br>12.83<br>14.45<br>16.01<br>17.53<br>19.02<br>20.48<br>21.92<br>23.34<br>24.74<br>26.12<br>27.49<br>28.85<br>31.53<br>34.17<br>39.36<br>46.98<br>59.34<br>83.30<br>152.21|6.63<br>9.21<br>11.34<br>13.28<br>15.09<br>16.81<br>18.48<br>20.09<br>21.67<br>23.21<br>24.73<br>26.22<br>27.69<br>29.14<br>30.58<br>32.00<br>34.81<br>37.57<br>42.98<br>50.89<br>63.69<br>88.38<br>158.95|7.88<br>10.60<br>12.84<br>14.86<br>16.75<br>18.55<br>20.28<br>21.96<br>23.59<br>25.19<br>26.76<br>28.30<br>29.82<br>31.32<br>32.80<br>34.27<br>37.16<br>40.00<br>45.56<br>53.67<br>66.77<br>91.95<br>163.64|



For large degrees of freedom, 

**==> picture [152 x 20] intentionally omitted <==**

where _ν_ = degrees of freedom and _z P_ is given by Table 1. 

Appendix I: Tables 281 

**Table 4.** One-Sample Kolmogorov-Smirnov Test _(If calculated dn is greater than value shown, then reject the null hypothesis at the chosen level of significance)_ 

|Sample<br>Size<br>_n_|Level of Signifcance for_dn_|Level of Signifcance for_dn_|Level of Signifcance for_dn_|Level of Signifcance for_dn_|Level of Signifcance for_dn_|
|---|---|---|---|---|---|
||.20|.15|.10|.05|.01|
|1|.900|.925|.950|.975|.995|
|2|.684|.726|.776|.842|.929|
|3|.565|.597|.642|.708|.828|
|4|.494|.525|.564|.624|.733|
|5|.446|.474|.510|.565|.669|
|6|.410|.436|.470|.521|.618|
|7|.381|.405|.438|.486|.577|
|8|.358|.381|.411|.457|.543|
|9|.339|.360|.388|.432|.514|
|10|.322|.342|.368|.410|.490|
|11|.307|.326|.352|.391|.468|
|12|.295|.313|.338|.375|.450|
|13|.284|.302|.325|.361|.433|
|14|.274|.292|.314|.349|.418|
|15|.266|.283|.304|.338|.404|
|16|.258|.274|.295|.328|.392|
|17|.250|.266|.286|.318|.381|
|18|.244|.259|.278|.309|.371|
|19|.237|.252|.272|.301|.363|
|20|.231|.246|.264|.294|.356|
|25|.210|.220|.240|.270|.320|
|30|.190|.200|.220|.240|.290|
|35|.180|.190|.210|.230|.270|
|Over 35|1_._07<br>~~√~~<br>_n_|1_._14<br>~~√~~<br>_n_|1_._22<br>~~√~~<br>_n_|1_._36<br>~~√~~<br>_n_|1_._63<br>~~√~~<br>_n_|



282 Appendix I: Tables 

**Table 5.** Critical Values for the Two-Sample Kolmogorov–Smirnov Statistic 

|||||||||_Sample_|_size n_1|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||1|2|3|4|5|6|7|8|9|10|12|15|
||1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>12<br>15|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|
||||∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|∗<br>∗|7/8<br>∗|16/18<br>∗|9/10<br>∗|11/12<br>∗|26/30<br>∗|
|||||∗<br>∗|∗<br>∗|12/15<br>∗|5/6<br>∗|18/21<br>∗|18/24<br>∗|7/9<br>8/9|24/30<br>27/30|9/12<br>11/12|11/15<br>13/15|
||||||3/4<br>∗|16/20<br>∗|9/12<br>10/12|21/28<br>24/28|6/8<br>7/8|27/36<br>32/36|14/20<br>16/20|8/12<br>10/12|41/60<br>48/60|
|||||||4/5<br>4/5|20/30<br>25/30|25/35<br>30/35|27/40<br>32/40|31/45<br>36/45|7/10<br>8/10|40/60<br>48/60|10/15<br>11/15|
||||||||4/6<br>5/6|29/42<br>35/42|16/24<br>18/24|12/18<br>14/18|19/30<br>22/30|7/12<br>9/12|18/30<br>22/30|
|||||||||5/7<br>5/7|35/56<br>42/56|40/63<br>47/63|43/70<br>53/70|51/84<br>58/84|61/105<br>70/105|
||||||||||5/8<br>6/8|45/72<br>54/72|23/40<br>28/40|14/24<br>16/24|66/120<br>80/120|
|||||||||||5/9<br>6/9|52/90<br>62/90|20/36<br>24/36|24/45<br>29/45|
||||||||||||6/10<br>7/10|32/60<br>39/60|15/30<br>19/30|
|||||||||||||6/12<br>7/12|30/60<br>35/60|
||||||||||||||7/15<br>8/15|



Notes: 1. Reject _H_ 0 at the 5% or 1% level if _d_ = sup| _Fn_ 2 _(x)_ − _Fn_ 1 _(x)_ | equals or exceeds the tabulated value. The upper value corresponds to _α_ = _._ 05 and the lower to _α_ = _._ 01. 2. Where ∗ appears, do no reject _H_ 0 at the given level. 3. For large values of _n_ 1 and _n_ 2, the following approximate formulas may be used: 

**==> picture [95 x 63] intentionally omitted <==**

## **Appendix II: Answers and Hints for Selected Odd-Numbered Exercises** 

## **Exercise 1.1.1.** 

(a) The sample points are _HH, HT, TH, TT_ , and the elementary events are { _HH_ }, { _HT_ }, { _TH_ }, { _TT_ }. 

## **Exercise 1.1.3.** 

(a) Two possible sample spaces to describe three tosses of a coin are: 

_S_ 1 = {an even # of _H_ ’s, an odd # of _H_ ’s} _,_ 

_S_ 2 = { _HHHH, HHHT, HHTH, HHTT, HTHH, HTHT, HTTH, HTTT, THHH, THHT, THTH, THTT, TTHH, TTHT, TTTH, TTTT_ } _,_ 

where the fourth letter is to be ignored in each sample point. 

(c) It is not possible to find an event corresponding to the statement _p_ = “at most one tail is obtained in three tosses” in every conceivable sample space for the tossing of three coins, because some sample spaces are too coarse, that is, the sample points that contain this outcome also contain opposite outcomes. For instance, in _S_ 1 above, the sample point “an even # of _H_ ’s” contains the outcomes _HHT, HTH, THH_ for which our _p_ is true and it also contains the outcome _TTT_ , for which it is not true. Thus, _p_ has no truth-set in _S_ 1. 

## **Exercise 1.1.5.** 

In the 52-element sample space for the drawing of a card 

(a) the event corresponding to the statement _p_ = “An Ace or a red King is drawn” is _P_ = { _AS, AH, AD, AC, KH, KD_ }. 

(b) a statement corresponding to the event _U_ = { _AH, KH, QH, JH_ } is _u_ = “The Ace of hearts or a heart face card is drawn.” 

284 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 1.1.7.** 

One possible sample space is: _S_ = {January, February, _. . ._ , December}. 

## **Exercise 1.2.1.** 

- (a) {1 _,_ 3 _,_ 5 _,_ 7 _,_ 9} or { _k_ : _k_ = 2 _n_ + 1 _, n_ = 0 _,_ 1 _,_ 2 _,_ 3 _,_ 4}. 

## **Exercise 1.2.5.** 

_A_ ∩ _B_ ∩ _C_ = {1} _, (A_ ∩ _B)_ ∩ _C_ = {1 _,_ 4} ∩{1 _,_ 2 _,_ 3 _,_ 7} = {1}, etc. 

## **Exercise 1.2.7.** 

(a) _A_ ∩ _(B_ ∪ _C)_ = {1 _,_ 3 _,_ 4 _,_ 5} ∩{1 _,_ 2 _,_ 3 _,_ 4 _,_ 6 _,_ 7} = {1 _,_ 3 _,_ 4}, but _(A_ ∩ _B)_ ∪ _C_ = {1 _,_ 4} ∪{1 _,_ 2 _,_ 3 _,_ 7} = {1 _,_ 2 _,_ 3 _,_ 4 _,_ 7}. 

## **Exercise 1.2.9.** 

Draw a Venn diagram with nonoverlapping sets _A_ and _B_ and number the three regions. 

## **Exercise 1.2.11.** 

1. First, assume that _A_ ∪ _B_ = _B_ , that is, that { _x_ : _x_ ∈ _A_ or _x_ ∈ _B_ } = _B_ . Hence, if _x_ ∈ _A_ , then _x_ must also belong to _B_ , which means that _A_ ⊂ _B_ . 

Alternatively, by the definition of unions, _A_ ⊂ _A_ ∪ _B,_ and so, if _A_ ∪ _B_ = _B_ , then substituting _B_ for _A_ ∪ _B_ in the previous relation, we obtain that _A_ ∪ _B_ = _B_ implies _A_ ⊂ _B_ . 

2. Conversely, assume that _A_ ⊂ _B_ , and proceed similarly as above. 

## **Exercise 1.3.1.** 

“ (a) The event _R_ corresponding to _r_ = _b_ is 4 or 5” is the region consisting of the fourth and fifth columns in Figure 1.4, that is, _R_ = { _(b, w)_ : _b_ = 4 _,_ 5 and _w_ = 1 _,_ 2 _, . . . ,_ 6}. 

## **Exercise 1.3.3.** 

_P_ 4 = {2 _,_ 3 _,_ 4} = _ABC_ ∪ _ABC_ ∪ _ABC_ . 

## **Exercise 2.1.1.** 

Let _A_ = set of drinkers, and _B_ = set of smokers. Then _n(AB)_ = 23. 

285 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 2.1.5.** 

_n(A)_ + _n(B)_ + _n(C)_ − _n(A_ ∩ _B)_ − _n(A_ ∩ _C)_ − _n(B_ ∩ _C)_ + _n(A_ ∩ _B_ ∩ _C)_ = _n(_ 1 _,_ 3 _,_ 4 _,_ 5 _)_ + _n(_ 1 _,_ 2 _,_ 4 _,_ 6 _)_ + _n(_ 1 _,_ 2 _,_ 3 _,_ 7 _)_ − _n(_ 1 _,_ 4 _)_ − _n(_ 1 _,_ 3 _)_ − _n(_ 1 _,_ 2 _)_ + _n(_ 1 _)_ , etc. 

## **Exercise 2.2.1.** 

(a) _S_ = { _ASAH, ASAD, ASAC, AHAS, AHAD, AHAC, ADAS, ADAH, ADAC, ACAS, ACAH, ACAD_ }, 

## **Exercise 2.2.5.** 

(a) 24360, (b) 27000. 

## **Exercise 2.2.7.** 

(a) 14, (b) 30. 

## **Exercise 2.3.1.** 

20, 120, 8, 1, 1. 

**Exercise 2.3.5.** 

{ _ABC ACB BAC BCA CAB CBA_ }, etc. 

**Exercise 2.3.7.** 

360. 

## **Exercise 2.3.9.** 

(a) 24, (b) 12. 

**Exercise 2.3.11.** 

(a) 1666, (b) 1249, (c) 416, (d) 2500. 

**Exercise 2.4.1.** 

The tenth row is 1 10 45 120 210 252 210 120 45 10 1 

286 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

**Exercise 2.4.5.** 

45. 

## **Exercise 2.4.7.** 

(a) 5 _[n]_ . 

## **Exercise 2.4.9.** 

(a) 2 _[n]_ − 1 − _n_ . 

## **Exercise 2.5.1.** 

(a) 64, (b) 15, (c) 60, (d) 240. 

## **Exercise 2.5.3.** 

(a) 420, (b) 60, (c) 300, (d) 240. 

## **Exercise 2.5.5.** 

(a) 210, (b) −22 _,_ 680. 

## **Exercise 2.5.7.** 

(a) 66, (b) 36. 

## **Exercise 3.1.1.** 

(g) P( _B_ ∩ _C)_ = 0, (h) P _(B_ ∪ _C)_ = 48 _/_ 52. 

## **Exercise 3.1.3.** 

_A_ = _AB_ ∪ _AB_ and _AB_ ∩ _AB_ = ∅. Thus, by Axiom 3, P _(A)_ = P _(AB)_ + P _(AB)_ . Similarly, P _(B)_ = P( _AB)_ + P _(AB)_ . Add, use Axiom 3 again, and rearrange. 

## **Exercise 3.1.5.** 

The given relation is true if and only if P( _AB)_ = 0. 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

287 

## **Exercise 3.1.7.** 

(a) This result follows at once from Theorem 3.1.2 because we are subtracting the (by Axiom 1) nonnegative quantity P _(AB)_ from P _(A)_ + P _(B)_ on the right of Equation 3.1 to get P( _A_ ∪ _B_ ). 

(c) Use induction. 

## **Exercise 3.2.1.** 

(b) P( _A_ and _K )_ = 8 _/_ 12 = 2 _/_ 3. 

(d) Here, each unordered pair corresponds to two ordered pairs and therefore each one has probability 2 · 12[1][=][1] 6[. In Example 3.2.2, some unordered pairs correspond] to two ordered pairs and some to one. 

## **Exercise 3.2.3.** 

We did not get P(at least one six) = 1, in spite of the fact that on each throw the probability of getting a six is 1 _/_ 6, and 6 times 1 _/_ 6 is 1, for two reasons: First, we would be justified in taking the 1 _/_ 6 six times here only if the events of getting a six on the different throws were mutually exclusive; then the probability of getting a six on one of the throws could be computed by Axiom 3 as 6 · _(_ 1 _/_ 6 _)_ , but these are not mutually exclusive events. Second, the event of getting at least one six is not the same as the event of getting a six on the first throw, or on the second, or etc. 

## **Exercise 3.2.5.** 

5 _/_ 9. 

## **Exercise 3.2.7.** 

_m_ ! _n_ ! _/(m_ + _n_ − 1 _)_ !. 

## **Exercise 3.2.9.** 

P(jackpot _)_ = 1 _/_ 5 _,_ 245 _,_ 786 ≈ 2 · 10[−][7] and P(match 5 _)_ = 108 _/_ 2 _,_ 622 _,_ 893 ≈ 4 · 10[−][5] . 

## **Exercise 3.2.11.** 

(a) 3 _/_ 8, (b) 0 _._ 441, (c) 0 _._ 189. 

## **Exercise 3.2.13.** 

P _(_ all different _)_ ≈ 0 _._ 507. (Note that we have included “straights” and “flushes” in the count, that is, cards with five consecutive denominations or five cards of the same suit, which are very valuable hands, while the other cases of different denominations are poor hands.) 

288 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 3.2.15.** 

P _(_ full house in poker _)_ ≈ 0 _._ 0014. 

## **Exercise 3.2.17.** 

P _(_ full house in poker dice _)_ ≈ 0 _._ 0386. 

## **Exercise 3.2.19.** 

If 0 ≤ _n_ 1 ≤ _n_ , _n_ 1 ≤ _N_ 1 and _n_ − _n_ 1 ≤ _N_ 2, then the last inequality is equivalent to _n_ − _N_ 2 ≤ _n_ 1, which together with 0 ≤ _n_ 1 means that _n_ 1 is greater than or equal to both 0 and _n_ − _N_ 2, and so max _(_ 0 _, n_ − _N_ 2 _)_ ≤ _n_ 1. The middle two inequalities say that _n_ 1 is less than or equal to both _n_ and _N_ 1, and so _n_ 1 ≤ min _(n, N_ 1 _)_ . Thus, 0 ≤ _n_ 1 ≤ _n_ , _n_ 1 ≤ _N_ 1 and _n_ − _n_ 1 ≤ _N_ 2 imply max _(_ 0 _, n_ − _N_ 2 _)_ ≤ _n_ 1 ≤ min _(n, N_ 1 _)_ . 

Conversely, if max _(_ 0 _, n_ − _N_ 2 _)_ ≤ _n_ 1 ≤ min _(n, N_ 1 _)_ , then the first part implies that 0 ≤ _n_ 1 and _n_ − _N_ 2 ≤ _n_ 1, or _n_ − _n_ 1 ≤ _N_ 2, and the second part implies that _n_ 1 ≤ _n_ and _n_ 1 ≤ _N_ 1. Thus, max _(_ 0 _, n_ − _N_ 2 _)_ ≤ _n_ 1 ≤ min _(n, N_ 1 _)_ implies 0 ≤ _n_ 1 ≤ _n_ , _n_ 1 ≤ _N_ 1 and _n_ − _n_ 1 ≤ _N_ 2. 

## **Exercise 3.3.1.** 

Let _E_ = “even” and _O_ = “odd” and consider the sample space _S_ = { _EEE, EEO, EOE, EOO, OEE, OEO, OOE, OOO_ } for throwing three dice. Compute P _(A)_ , P _(B)_ and P _(AB)_ . 

## **Exercise 3.3.5.** 

(a) Let _A_ and _B_ be independent. Then P _(AB)_ = P _(A)_ − P _(AB)_ = P _(A)_ − P _(A)_ P _(B)_ = P _(A)_ [1 − P _(B)_ ] = P _(A)_ P _(B)_ . 

## **Exercise 3.3.7.** 

_p(_ 0 _)_ = _(_ 1 _/_ 2 _)_[5] , _p(_ 1 _)_ = 5 · _(_ 1 _/_ 2 _)_[5] , _p(_ 2 _)_ = 10 · _(_ 1 _/_ 2 _)_[5] , etc. 

## **Exercise 3.3.9.** 

P(two of each color _)_ ≈ 0 _._ 123. 

## **Exercise 3.3.11.** 

Expand both sides of P _(A(B_ ∪ _C))_ = P _(AB_ ∪ _AC)_ . 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

289 

## **Exercise 3.4.3.** 

If _A_ = { _K_ or 2} and _B_ = { _J, Q, K_ }, then P _(A_ | _B)_ = 1 _/_ 3. 

## **Exercise 3.4.5.** 

Apply Theorem 3.4.1, Part 3. 

## **Exercise 3.4.7.** 

P(two girls and one boy | one child is a girl _)_ = 1 _/_ 2. 

## **Exercise 3.4.9.** 

P(two Kings | two face cards _)_ = 1 _/_ 11. 

## **Exercise 3.4.11.** 

P(exactly one King | at most one King _)_ = 8 _/_ 55. 

## **Exercise 3.5.1.** 

(c) 17 _/_ 40. 

## **Exercise 3.5.3.** 

(a) 1 _/_ 33, (b) 5 _/_ 101, (c) 1 _/_ 17, (d) 1 _/_ 2. 

## **Exercise 3.5.5.** 

Equation 3.52 becomes P _(Am)_ = P _(Am_ +1 _)_ · _p_ + P _(Am_ −1 _)_ · _q_ for 0 _< m < n_ , where _q_ = 1 − _p_ and _Am_ denotes the event that the gambler with initial capital _m_ is ruined. Try to find constants _λ_ such that P _(Am)_ = _λ[m]_ for 0 _< m < n_ , just as in the analogous,but more familiar, case of linear homogeneous differential equations with constant coefficients. Solve the resulting quadratic equation _pλ_[2] − _λ_ + _q_ = 0. The general solution of the difference equation is then of the form P _(Am)_ = _aλ[m]_ 1[+] _[b][λ][m]_ 2[=] _a_ + _b(q/ p)[m]_ . As in Example 3.5.5, use the boundary conditions P _(A_ 0 _)_ = 1 and P _(An)_ = 0 to determine the constants _a_ and _b_ . Thus, the probability of the gambler’s ruin is P _(Am)_ = [ _(q/ p)[m]_ − _(q/ p)[n]_ ] _/_ [1 − _(q/ p)[n]_ ], if he starts with _m_ dollars and stops if he reaches _n_ dollars. If _q < p_ , that is, the game is favorable for our gambler, then lim _m_ →∞ _(q/ p)[n]_ = 0, and so the gambler may play forever without getting ruined and the probability that he does not get ruined is 1 − _(q/ p)[m]_ . 

290 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

**Exercise 3.5.7.** 

5 _/_ 17. 

## **Exercise 3.5.9.** 

**==> picture [39 x 10] intentionally omitted <==**

**==> picture [67 x 9] intentionally omitted <==**

**==> picture [303 x 38] intentionally omitted <==**

## **Exercise 3.5.11.** 

P _(WB_ | _BW_ ∪ _WB)_ = 4 _/_ 49. 

## **Exercise 3.5.13.** 

Let _A_ = “The witness says the hit-and-run taxi was blue,” _B_ 1 = “The hit-and-run taxi was blue,” and _B_ 2 = “The hit-and-run taxi was black.” Then P _(B_ 1| _A)_ ≈ 0 _._ 41. Thus, the evidence against the blue taxi company is very weak. 

## **Exercise 4.1.1.** 

13 39 52 The p.f. of _X_ is given by _f (x)_ = � _x_ ��5− _x_ � _/_ � 5 � _,_ for _x_ = 0 _,_ 1 _, . . . ,_ 5 _,_ and the d.f. of _X_ is given by 

**==> picture [120 x 97] intentionally omitted <==**

## **Exercise 4.1.3.** 

The possible values of _x_ are 0 _,_ ±2 _,_ ±4, and _f (_ 0 _)_ = 6 _/_ 16, _f (_ ±2 _)_ = 4 _/_ 16, and _f (_ 4 _)_ = 1 _/_ 16. The histogram is shown in Figure II.1. 

## **Exercise 4.1.5.** 

The possible values of _x_ are 3 _,_ 4 _,_ 5, and _f (_ 3 _)_ = 5 _/_ 8, _f (_ 4 _)_ = 5 _/_ 16, and _f (_ 5 _)_ = 1 _/_ 16. 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

291 

**Fig. II.1** 

## **Exercise 4.1.7.** 

The p.f. is given by _f (_ 2 _)_ = P _(X_ = 2 _)_ = _p_[2] + _q_[2] , _f (_ 3 _)_ = _pq_[2] + _qp_[2] = _pq(q_ + _p)_ = _pq_ , _f (_ 4 _)_ = _pq( p_[2] + _q_[2] _)_ , _f (_ 5 _)_ = _p_[2] _q_[3] + _q_[2] _p_[3] = _( pq)_[2] _(q_ + _p)_ = _( pq)_[2] . Thus, in general, _f (_ 2 _n)_ = _( pq)[n]_[−][1] _( p_[2] + _q_[2] _)_ and _f (_ 2 _n_ + 1 _)_ = _( pq)[n]_ for _n_ = 1 _,_ 2 _,_ 3 _, . . ._ . 

## **Exercise 4.1.9.** 

The d.f is 

**==> picture [126 x 42] intentionally omitted <==**

## **Exercise 4.1.11.** 

First, we display the possible values of _X_ in a table as a function of the outcomes on the two dice: 

|_w_\_b_|1|2|3|4|5|6|
|---|---|---|---|---|---|---|
|1|0|1|2|3|4|5|
|2|1|0|1|2|3|4|
|3|2|1|0|1|2|3|
|4|3|2|1|0|1|2|
|5|4|3|2|1|0|1|
|6|5|4|3|2|1|0|



292 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

Since each box has probability 1 _/_ 36, from here we can read off the values of the p.f. as 

**==> picture [110 x 84] intentionally omitted <==**

## **Exercise 4.1.13.** 

Since _A_ 1 _, A_ 2 _. . ._ is a nondecreasing sequence of events, _A_ = _A_ 1 ∪ [∪[∞] _k_ =2 _[(][A][k]_[−] _Ak_ −1 _)_ ] and the terms of the union are disjoint, Axiom 2 gives P _(A)_ = P _(A_ 1 _)_ + ∞ � _k_ =2[P] _[(][A][k]_[ −] _[A][k]_[−][1] _[)]_[. By the definition of infinite sums, the expression on the right is] the limit of the partial sums, that is, P _(A)_ = lim _n_ →∞[P _(A_ 1 _)_ +[�] _[n] k_ =2[P] _[(][A][k]_[ −] _[A][k]_[−][1] _[)]_[].] Apply Axiom 2 again. 

## **Exercise 4.1.15.** 

Let ⟨ _xn_ ⟩ be a sequence of real numbers decreasing to −∞, and let _An_ = { _s_ : _X (s)_ ≤ _xn_ } for every _n_ . Then _F(xn)_ = P _(An)_ and _An_ ⊃ _An_ +1 for _n_ = 1 _,_ 2 _, . . ._ . Furthermore, _A_ = ∩[∞] _k_ =1 _[A][k]_[=][∅][, because there is no] _[ s]_[∈] _[S]_[for which the real number] _[X][(][s][)]_ can be ≤ _xn_ for every _n_ , considering that _xn_ →−∞. Apply the result of Exercise 4.1.14 and the theorem from real analysis quoted in the hint. 

## **Exercise 4.2.1.** 

1. _C_ = 1 _/_ 8, 4. P _(X <_ 1 _)_ = 1 _/_ 16, 5. P _(_ 2 _< X )_ = 3 _/_ 4. 

## **Exercise 4.2.3.** 

**==> picture [224 x 10] intentionally omitted <==**

## **Exercise 4.2.5.** 

1. Roll a die. If the number six comes up, then also spin a needle that can point with uniform probability density to any point on a scale from 0 to 1 and let _X_ be the number the needle points to. If the die shows 1, then let _X_ = 1, and if the die shows any number other than 1 or 6, then let _X_ = 2. 

**==> picture [336 x 22] intentionally omitted <==**

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

293 

## **Exercise 4.2.7.** 

2. P _(X <_ 1 _/_ 2 _)_ = 1 _/_ 10. 3. P _(X <_ 3 _/_ 2 _)_ = 3 _/_ 5. 4. P _(_ 1 _/_ 2 _< X <_ 2 _)_ = 7 _/_ 10. 5. P _(X_ = 1 _)_ = 1 _/_ 5. 6. P _(X >_ 1 _)_ = 3 _/_ 5. 7. P _(X_ = 2 _)_ = 1 _/_ 5. 

## **Exercise 4.3.1.** 

First, make a table whose first row contains the possible values of _x_ , the second row the corresponding values of _f X (x)_ , and the third row the values of _y_ = _x_[2] − 3 _x_ . From this table extract a new table for the p.f. of _Y_ . 

## **Exercise 4.3.3.** 

**==> picture [114 x 30] intentionally omitted <==**

## **Exercise 4.3.5.** 

**==> picture [100 x 31] intentionally omitted <==**

## **Exercise 4.3.7.** 

**==> picture [144 x 31] intentionally omitted <==**

**Exercise 4.3.9.** 

**==> picture [233 x 55] intentionally omitted <==**

## **Exercise 4.4.1.** 

First, make a 6 × 6 table with the possible values of _X_ and _Y_ on the margins and the corresponding values of _U_ = _X_ + _Y_ and _V_ = _X_ − _Y_ in the body of the table. Next, make an 11 × 11 table with the possible values of _U_ and _V_ on the margins and the corresponding values of _fU,V (u, v)_ in the body of the table, which are obtained from the first table, considering that each box there has probability 1 _/_ 36. 

## **Exercise 4.4.3.** 

1. 5 _/_ 324, 2. 5 _/_ 3888. 

294 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

**Exercise 4.4.5.** 

**==> picture [114 x 42] intentionally omitted <==**

## **Exercise 4.4.7.** 

1. _C_ = 10. 

2. _f X (x)_ = 10 _(x_ − _x_[4] _)/_ 3 if 0 ≤ _x_ ≤ 1, and _f X (x)_ = 0 otherwise. Similarly, _fY (y)_ = 5 _y_[4] for 0 ≤ _y_ ≤ 1, and _fY (y)_ = 0 otherwise. 

3. If _(x, y)_ ∈ _D_ , then _F(x, y)_ = _(_ 5 _/_ 3 _)y_[3] _x_[2] − _(_ 2 _/_ 3 _)x_[5] . If 0 _< x <_ 1 and _y_ ≥ 1, then _F(x, y)_ = _F(x,_ 1 _)_ = _(_ 5 _/_ 3 _)x_[2] − _(_ 2 _/_ 3 _)x_[5] . If 0 _< y <_ 1 and _x_ ≥ _y_ , then _F(x, y)_ = _F(y, y)_ = _y_[5] . If _x_ ≥ 1 and _y_ ≥ 1, then _F(x, y)_ = 1, and _F(x, y)_ = 0 otherwise. 

4. P _(X > Y_[2] _)_ = 2 _/_ 7. 

## **Exercise 4.4.9.** 

In the _xy_ -plane, draw the four points _(x_ 1 _, y_ 1 _)_ , _(x_ 1 _, y_ 2 _)_ , _(x_ 2 _, y_ 1 _)_ , _(x_ 2 _, y_ 2 _)_ and the quarter planes to the left and below each of these points. Number the regions. The probabilities of the quarter planes are the values of _F_ in the given points. Use this fact and the additivity axiom for the numbered regions to prove the formula. 

## **Exercise 4.5.1.** 

Compute some joint and marginal probabilities and test whether the product rule for independence holds. 

For instance, _f (_ 0 _,_ 1 _)_ = P _(X_ = 0 _, Y_ = 1 _)_ = _[(]_[13] 0 _[)(] (_[13][52] 12 _[)(][)]_[26] 1 _[)]_ =[13] 51[.] 

## **Exercise 4.5.3.** 

Compare to Examples 4.4.5 and 4.5.2. 

## **Exercise 4.5.5.** 

1. By the definition of indicators, _I AB(s)_ = 1 ⇔ _s_ ∈ _AB_ . By the definition of intersection _, s_ ∈ _AB_ ⇔ _(s_ ∈ _A_ and _s_ ∈ _B)_ , and, by the definition of indicators, _(s_ ∈ _A_ and _s_ ∈ _B)_ ⇔ _(I A(s)_ = 1 and _IB(s)_ = 1 _)_ . Since 1·1 = 1 and 1·0 = 0·0 = 0, clearly, _(I A(s)_ = 1 and _IB(s)_ = 1 _)_ ⇔ _I A(s)IB(s)_ = 1. Now, by the transitivity of equivalence relations, _I AB(s)_ = 1 ⇔ _I A(s)IB(s)_ = 1, which is equivalent to _I AB_ = _I A IB_ . 

295 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 4.5.7.** 

7 _/_ 16. 

## **Exercise 4.5.9.** 

_(_ 2 _/_ 3 _)_ − _(_ √3 _/_ 2 _π)_ . 

## **Exercise 4.5.11.** 

1. _FZ (z)_ = �0∞ _fY (y)_ [�0 _z/y f X (x)dx_ ] _dy_ , and _f Z (z)_ = �0∞ _fY (y) f X (z/y)(_ 1 _/y)dy_ . 2. _FZ (z)_ = �0∞ _fY (y)_ [�0 _zy f X (x)dx_ ] _dy_ , and _f Z (z)_ = �0∞ _fY (y) f X (zy)ydy_ . 

3. _f Z (z)_ = − ln _z_ if 0 ≤ _z <_ 1, and _f Z (z)_ = 0 otherwise. 

## **Exercise 4.5.13.** 

1. P _(T >_ 200 _)_ ≈ 0 _._ 135. 

2. P _(T <_ 400 _)_ ≈ 0 _._ 330. 

3. P _(_ max _Ti <_ 200 _)_ ≈ 2 · 10[−][9] . 

4. P _(_ min _Ti <_ 40 _)_ ≈ 0 _._ 999985. 

## **Exercise 4.5.15.** 

Use Definition 4.2.3 and Corollary 4.5.1. 

## **Exercise 4.6.1.** 

The joint distribution of _X_ and _Y_ is trinomial (with the third possibility being that we4get any number other than 1 or 6) and so, _f X,Y (i, j)_ = P _(X_ = _i, Y_ = _j)_ = � _i j k_ � _(_ 1 _/_ 6 _)[i] (_ 1 _/_ 6 _)[j] (_ 4 _/_ 6 _)[k]_ for _i, j, k_ = 0 _,_ 1 _, . . . ,_ 4, _i_ + _j_ + _k_ = 4. Use this formula to compute the marginals and the conditional p.f., which is given by _f X_ | _Y (i_ | _j)_ = _f X,Y (i, j)/ fY ( j)_ . 

## **Exercise 4.6.3.** 

By Example 4.5.4, 

**==> picture [261 x 50] intentionally omitted <==**

and P _(A)_ = 1 _/_ 4, and, by Equation 4.141, _f X_ | _A(x)_ = [P _(A_ | _X_ = _x) f X (x)_ ] _/_ P _(A)_ . Substitute into the latter. 

296 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 4.6.5.** 

First, compute the marginal densities. By definition, 

**==> picture [117 x 31] intentionally omitted <==**

and so 

**==> picture [196 x 43] intentionally omitted <==**

and 

**==> picture [195 x 43] intentionally omitted <==**

Now use Equation 4.128 to obtain the required conditional densities. 

## **Exercise 4.6.7.** 

1. First, compute P _(Z_ ≤ _z_ | _X_ = _x)_ = _FZ_ | _X (z_ | _x)_ = P _(x_ + _Y_ ≤ _z)_ = P _(Y_ ≤ _z_ − _x)_ . Next, find _f Z_ | _X (z_ | _x)_ = _∂ FZ_ | _X (z_ | _x)/∂z_ . Then use Equation 4.144, to obtain _f X_ | _Z (x_ | _z)_ . 

2. Draw a diagram to show that 

**==> picture [213 x 67] intentionally omitted <==**

and so, that 

**==> picture [252 x 43] intentionally omitted <==**

Differentiate to obtain _f X_ | _A(x)_ . 

## **Exercise 5.1.1.** 

_E(X )_ = 85 _/_ 13 ≈ 6 _._ 54. 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

297 

## **Exercise 5.1.3.** 

∞ _E(T )_ = �0 _t_ · _λ_[2] _te_[−] _[λ][t] dt_ . Integrate by parts twice to obtain _E(T )_ = 2 _/λ_ . 

## **Exercise 5.1.7.** 

The distribution of a discrete _X_ is symmetric about a number _α_ if all possible values of _X_ are paired so that for each _xi < α_ there is a possible value _x j > α_ , and vice versa, such that _α_ − _xi_ = _x j_ − _α_ and _f (xi )_ = _f (x j )_ . For such _X_ , _E(X )_ = �all _i[x][i][f][ (][x][i][)]_[=][�] _xi <α[x][i][f][ (][x][i][)]_[ +] _[ α][f][ (α)]_[ +][ �] _x j >α[x][ j][f][ (][x][ j][)]_[.][(Here] _[f][ (α)]_[=][0,][if] _α_ is not a possible value of _X_ .) In the last term, apply the symmetry conditions and simplify. 

## **Exercise 5.1.9.** 

Use Theorem 5.1.3 and the integral from the solution of Exercise 5.1.3. 

## **Exercise 5.1.11.** 

Use Theorem 5.1.3. 

## **Exercise 5.1.13.** 

Example 4.3.1 gives, for continuous _X_ and _Y_ = _aX_ + _b_ , where _a_ ̸= 0, _fY (y)_ = _(_ 1 _/_ | _a_ | _) f X ((y_ − _b)/a)_ . Use this expression to compute _E(aX_ + _b)_ = _E(Y )_ and in the integral change the variable _y_ to _x_ = _(y_ − _b)/a_ separately when _a <_ 0 and when _a >_ 0. 

## **Exercise 5.1.15.** 

In the expression for _E(X )_ factor out _np_ and then use the binomial theorem. 

## **Exercise 5.1.17.** 

In this case, Theorem 5.1.6 does not apply, because _X_ and _Y_ are not independent. Nevertheless, Equation 5.1.52 is still true, and you have to check it directly. 

## **Exercise 5.1.19.** 

_E(Z )_ = 2 _/_ 3. 

## **Exercise 5.1.21.** 

Use the hint and the formula for the sum of a geometric series. 

298 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 5.2.1.** 

For instance, if _X_ is a continuous r.v. with density 

**==> picture [125 x 31] intentionally omitted <==**

and _Y_ = − _X_ , then show that _X_ and _Y_ are as required. 

## **Exercise 5.2.3.** 

Prove Var _(aX_ + _bY_ + _c)_ = _a_[2] Var _(X )_ + _b_[2] Var _(Y )_ . 

## **Exercise 5.2.7.** 

1. _E(X_ + 2 _Y )_ = 3 _/λ_ , and Var _(X_ + 2 _Y )_ = 5 _/λ_[2] . 

2. _E(X_ − 2 _Y )_ = −1 _/λ_ , and Var _(X_ − 2 _Y )_ = 5 _/λ_[2] . 

3. _E(XY )_ = 1 _/λ_[2] , and Var _(XY )_ = 3 _/λ_[4] . 

4. _E(X_[2] _)_ = 2 _/λ_[2] , and Var _(X_[2] _)_ = 20 _/λ_[4] . 

5. _E((X_ + _Y )_[2] _)_ = 6 _/λ_[2] , and Var _((X_ + _Y )_[2] _)_ = 84 _/λ_[4] . 

## **Exercise 5.2.9.** 

No: _E(X )_ = _E(Y )_ = _np_ = _n/_ 2 and _E(XY )_ = _(n_[2] − _n)/_ 4. 

## **Exercise 5.3.1.** 

Write[�] _X_ = _X_ − _µX_ and _Y_[�] = _Y_ − _µY_ . Then evaluate _m_ 3 _(X_ + _Y )_ = _E((_[�] _X_ + _Y_[�] _)_[3] _)_ using the independence of _X_ and _Y_ , from which the independence of[�] _X_ and _Y_[�] follows. 

## **Exercise 5.3.3.** 

_ψY (t)_ = _ψX (at)e[bt]_ . 

## **Exercise 5.3.5.** 

_ψX_ − _µ(t)_ = _E(e[t][(][X]_[−] _[µ)] )_ and so, by the result of Exercise 5.3.3, _ψX_ − _µ(t)_ = _ψX (t)e_[−] _[µ][t]_ = _( pe[t]_ + _q)[n] e_[−] _[npt]_ = _( pe[qt]_ + _qe_[−] _[pt] )[n]_ . Now, Var _(X )_ is the second moment of _X_ − _µ_ . Use the expression above and Theorem 5.3.1 to compute Var _(X )_ as _ψX_[′′] − _µ[(]_[0] _[)]_[.] 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

299 

## **Exercise 5.3.9.** 

Use the appropriate definitions and the binomial theorem. 

## **Exercise 5.3.11.** 

Let _X_ 1 _, X_ 2 _, X_ 3 denote the points showing on the three dice, respectively and let _S_ = _X_ 1+ _X_ 2+ _X_ 3. Find _G Xi (s)_ for any _i_ , and then _G S(s)_ = _G_[3] _Xi[(][s][)]_[. The coefficients] of _s[k]_ here are the required probabilities, and so, _p_ 3 = 1 _/_ 216, _p_ 4 = 3 _/_ 216 = 1 _/_ 72, and _p_ 5 = 6 _/_ 216 = 1 _/_ 36. 

## **Exercise 5.4.1.** 

Write Var _(X_ + _Y )_ as an expectation in terms of _X_ − _µX_ and _Y_ − _µY_ , and simplify. 

## **Exercise 5.4.3.** 

1. Write Cov _(U, V )_ in terms of[�] _X_ = _X_ − _µX_ and _Y_[�] = _Y_ − _µY_ , and simplify. 

2. Compute, for instance, P _(V_ = 0| _U_ = 2 _)_ and P _(V_ = 0 _)_ , and use Theorem 4.6.3. 

## **Exercise 5.4.5.** 

**==> picture [206 x 29] intentionally omitted <==**

## **Exercise 5.4.7.** 

First show that Cov _(U, V )_ = _ac_ Cov _(X, Y )_ , _σU_ = | _a_ | _σX_ , and _σV_ = | _c_ | _σY_ . 

## **Exercise 5.4.9.** 

Use the result of Exercise 5.4.1 and Theorem 5.2.2. 

## **Exercise 5.5.1.** 

Use Definition 5.5.1, for discrete _X_ and _Y_ , and Theorem 5.1.3 with _g(Y )_ = _EY (X )_ . 

## **Exercise 5.5.3.** 

_E(X )_ = 9 _/_ 4. 

300 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 5.5.5.** 

_E y(X )_ = _(_ 1 − _y)/_ 2 if 0 _< y <_ 1 and _E y(X )_ = 0 otherwise. _Ex (Y )_ = _(_ 1 − _x)/_ 2 if 0 _< x <_ 1 and _Ex (Y )_ = 0 otherwise. _E(X )_ = _E(Y )_ = 1 _/_ 3. 

## **Exercise 5.5.7.** 

**==> picture [284 x 37] intentionally omitted <==**

## **Exercise 5.5.9.** 

## **Exercise 5.5.11.** 

## **Exercise 5.5.13.** 

Show that for continuous _(X, Y )_ with density _f (x, y)_ , _E(_ Var _Y (X ))_ = �−∞∞ �−∞∞[[] _[x]_[−] _E y(X )_ ][2] _f (x, y)dxdy_ and Var _(X )_ = �−∞∞ �−∞∞[[] _[x]_[ −] _[E][(][X][)]_[]][2] _[ f][ (][x][,][ y][)][dxdy]_[, and since] _E y(X )_ ̸= _E(X )_ in general, also Var _(X )_ ̸= _E(_ Var _Y (X ))_ in general. 

## **Exercise 5.6.1.** 

1. Let _n_ = 2 _k_ + 1 for _k_ = 1 _,_ 2 _, . . ._ . Then the median is _m_ = _xk_ +1. 

2. Let _n_ = 2 _k_ for _k_ = 1 _,_ 2 _, . . ._ . Then any number _m_ such that _xk < m < xk_ +1 is a median. 

## **Exercise 5.6.3.** 

The converse of Theorem 5.6.1 says: For _m_ a median of a random variable _X_ , P _(X < m)_ = 1 _/_ 2 and P _(X > m)_ = 1 _/_ 2 imply P _(X_ = _m)_ = 0. Show that this statement is true. 

## **Exercise 5.6.5.** 

Write _E(_ | _X_ − _c_ | _)_ as two integrals without absolute values and differentiate with respect to _c_ using the Fundamental Theorem of Calculus. Thus show that _E(_ | _X_ − _c_ | _)_ has a critical point where 2 _F(c)_ − 1 = 0, or where _F(c)_ = 1 _/_ 2, that is, if _c_ is a median _m_ . Since we assumed that _f_ is continuous and _f (x) >_ 0, _m_ is unique. Use the second derivative test to show that _E(_ | _X_ − _c_ | _)_ has a minimum at _c_ = _m_ . 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

301 

## **Exercise 5.6.7.** 

For general _X_ the 50th percentile is defined as the number _x._ 5 = min{ _x_ : _F(x)_ ≥ 0 _._ 5}. Show that this _x._ 5 satisfies the two conditions in the definition of the median. 

## **Exercise 5.6.9.** 

The quantile function is _F_[−][1] _( p)_ = 2[√] _p_ − 1 for _p_ ∈ _(_ 0 _,_ 1 _)_ . 

## **Exercise 5.6.11.** 

Invert _p_ = _x/_ 4 and _p_ = _x/_ 4 + 1 _/_ 2 separately. The graph of _F_[−][1] _( p)_ is the reflection of the graph in Fig. 4.8 across the _y_ = _x_ line. 

## **Exercise 6.1.1.** 

1. P _(X (_ 1 _) >_ 1 _)_ ≈ 0 _._ 264. 

2. P _(X (_ 2 _) >_ 2 _)_ ≈ 0 _._ 323. 

3. P _(X_ 1 _(_ 1 _) >_ 1 and _X_ 2 _(_ 1 _) >_ 1 _)_ ≈ 0 _._ 0698. 

4. P _(X_ 1 _(_ 1 _)_ = 2 and _X_ 2 _(_ 1 _)_ = 2| _X (_ 2 _)_ = 4 _)_ ≈ 0 _._ 375. 

## **Exercise 6.1.3.** 

1. P _(X (_ 1 _) >_ 2 _)_ ≈ 0 _._ 323. 

2. P _(X (_ 2 _) >_ 4 _)_ ≈ 0 _._ 371. 

3. P _(X (_ 1 _) >_ 4 _)_ ≈ 0 _._ 053. 

4. P _(T_ 1 _>_ 1 _)_ ≈ 0 _._ 135. 

5. P _(T_ 2 _>_ 1 _/_ 2 _)_ ≈ 0 _._ 135. 

## **Exercise 6.1.5.** 

P _(_ even _)_ − P _(_ odd _)_ = _e_[−][2] _[λ][t]_ . Also, P _(_ even _)_ + P _(_ odd _)_ = 1. 

## **Exercise 6.1.7.** 

Consider the instants _s_ − _�s < s < t < t_ + _�t_ ≤ _s_[′] − _�s_[′] _< s_[′] _< t_[′] _< t_[′] + _�t_[′] and let _T_ 1 and _T_ 2 denote two distinct interarrival times. Compute _fT_ 1 _,T_ 2 _(t_ − _s, t_[′] − _s_[′] _)_ as a limit and, in the last step, use part 2 of Theorem 6.1.7. If _t_ = _s_[′] , the proof would be similar. 

302 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 6.2.1.** 

Using the table, we obtain 

1. P _(Z <_ 2 _)_ ≈ 0 _._ 9772, 

2. P _(Z >_ 2 _)_ ≈ 0 _._ 0228, 

3. P _(Z_ = 2 _)_ = 0, 

4. P _(Z <_ −2 _)_ ≈ 0 _._ 0228, 

5. P _(_ −2 _< Z <_ 2 _)_ ≈ 0 _._ 9544, 

6. P _(_ | _Z_ | _>_ 2 _)_ ≈ 0 _._ 0456, 

7. P _(_ −2 _< Z <_ 1 _)_ ≈ 0 _._ 8185, 

8. _z_ ≈ 1 _._ 6448, 

9. _z_ ≈ 1 _._ 6448, 

10. _z_ ≈ 1 _._ 2815. 

## **Exercise 6.2.3.** 

1. Differentiate _ϕ(z)_ = _(_ 1 _/_ ~~√~~ 2 _π)e_[−] _[z]_[2] _[/]_[2] twice and show that _ϕ_[′′] _(z)_ changes sign at _z_[2] = 1, that is, at _z_ = ±1. 

2. Differentiate _f (x)_ = _(_ 1 _/_ ~~√~~ 2 _πσ)e_[−] _[(][x]_[−] _[µ)]_[2] _[/]_[2] _[σ]_[ 2] twice and show that _f_[′′] _(x)_ changes sign at _((x_ − _µ)/σ)_[2] = 1, that is, at _(x_ − _µ)/σ_ = ±1. 

## **Exercise 6.2.7.** 

Compare _ce_[−] _[(][x]_[+][2] _[)]_[2] _[/]_[24] with the general normal p.d.f. _(_ 1 _/_ √2 _πσ)e_[−] _[(][x]_[−] _[µ)]_[2] _[/]_[2] _[σ]_[ 2] . 

## **Exercise 6.2.9.** 

P _(_ | _X_ 1 − _X_ 2| _> ._ 5 _)_ ≈ 0 _._ 27. 

## **Exercise 6.2.11.** 

Solve _z_ = _�_[−][1] _(_ 1 − _p)_ for _p_ , to get the area of the tail to the right of _z_ under the standard normal curve. Switch to the area of the corresponding left tail and solve the resulting equation for _z_ . 

## **Exercise 6.3.1.** 

With the binomial: P _(X_ = 3 _)_ ≈ 0 _._ 238. With the normal approximation: P _(_ 2 _._ 5 _< X_ ≤ 3 _._ 5 _)_ ≈ 0 _._ 2312. 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

303 

## **Exercise 6.3.3.** 

A single random number _X_ is a uniform random variable with _µ_ = 1 _/_ 2 and _σ_[2] = 1 _/_ 12. By Corollary 6.3.2, the average _X_ of _n_ = 100 i.i.d. copies of _X_ is approximately normal with ~~_µ_~~ _X_[=][1] _[/]_[2 and] _[ σ] X_[=][√] 1 _/_ 1200 ≈ 0 _._ 029. Thus, P _(_ 0 _._ 49 _< X <_ 0 _._ 51 _)_ = P _((_ 0 _._ 49 − 0 _._ 5 _)/_ 0 _._ 029 _< (X_ − 0 _._ 5 _)/_ 0 _._ 029 _< (_ 0 _._ 51 − 0 _._ 5 _)/_ 0 _._ 029 _)_ ≈ P _(_ −0 _._ 345 _< Z <_ 0 _._ 345 _)_ = 2 _�(_ 0 _._ 345 _)_ − 1 ≈ 0 _._ 27. 

## **Exercise 6.3.5.** 

1. _n_ ≥ 144. 

2. _n_ ≥ 390. 

## **Exercise 6.4.1.** 

_k_ −1 P( _r_ successes before _s_ failures _)_ =[�] _[r] k_[+] = _[s] r_[−][1] � _r_ −1� _p[r] q[k]_[−] _[r]_ . 

## **Exercise 6.4.5.** 

Use P _(Xr_ = _k, Xr_ + _s_ = _l)_ = P _(Xr_ = _k)_ P _(Xs_ = _l_ − _k)_ . 

## **Exercise 6.4.7.** 

Differentiate the gamma density from Definition 6.4.2. 

## **Exercise 6.4.9.** 

1. Modify the proof in Example 6.4.2. 

2. Use Part 1 and Var _(T )_ = _E(T_[2] _)_ − [ _E(T )_ ][2] . 

3. Use the definition of _ψ(t)_ and again modify the proof in Example 6.4.2. 

## **Exercise 6.4.11.** 

Use mathematical induction on _k_ . 

## **Exercise 6.4.13.** 

Compute _FU (u)_ first, then differentiate. _U_ turns out to be exponential with parameter _λ_ = 1 _/_ 2 _σ_[2] . In particular, the _χ_ 2[2][distribution][is][the][same][as][the][exponential][with] parameter 1 _/_ 2. 

304 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 6.4.15.** 

Use Theorem 4.5.8. 

## **Exercise 6.4.19.** 

Use Theorem 4.6.2, Equation 4.142 but, instead of evaluating the integral in the denominator, determine the appropriate coefficient for the numerator by noting that it being a power of _p_ times a power of 1 − _p_ , the posterior density _f P_ | _X_ must be beta. Thus, _f P_ | _X_ is beta with parameters _k_ + _r_ and _n_ − _k_ + _s_ , and _c_ = 1 _/B(k_ + _r, n_ − _k_ + _s)_ . 

## **Exercise 6.5.1.** 

Clearly, _Y_ 1 and _Y_ 2, as linear combinations of normals, are normal. To show that they are standard normal, compute their expectations and variances. 

## **Exercise 6.5.3.** 

Equate the coefficients of like powers in the exponents in Equation 6.147 and in the present problem. 

## **Exercise 6.5.5.** 

Use the result of Exercise 5.4.8 and Theorems 5.4.2, 6.5.1 and 6.5.4. 

## **Exercise 6.5.7.** 

First show that _X_ 2 under the condition _X_ 1 = 80 is normal with _µ_ ≈ 77 and _σ_ ≈ 8 _._ 57. Hence _x._ 90 ≈ 88. 

## **Exercise 6.5.9.** 

If _(X_ 1 _, X_ 2 _)_ is bivariate normal as given by Definition 6.5.1, then _aX_ 1 + _bX_ 2 is a linear combination of the independent normals _Z_ 1 and _Z_ 2, plus a constant, and so Theorems 6.2.4 and 6.2.6 show that it is normal. 

To prove the converse, assume that all linear combinations of _X_ 1 and _X_ 2 are normal, and choose two linear combinations, _T_ 1 = _a_ 1 _X_ 1 + _b_ 1 _X_ 2 and _T_ 2 = _a_ 2 _X_ 1 + _b_ 2 _X_ 2 such that Cov _(T_ 1 _, T_ 2 _)_ = 0. Such a choice is always possible, since if Cov _(X_ 1 _, X_ 2 _)_ = 0, then _T_ 1 = _X_ 1 and _T_ 2 = _X_ 2 will do, and otherwise the rotation from Exercise 6.5.5 achieves it. Next, proceed as in the proof of Theorem 6.5.1. 

## **Exercise 6.5.11.** 

_µU_ 1 = 0, _µU_ 2 = 5, _σ_ 1 _,_ 2 = 4 _._ 8, _σU_[2] 1[=][44] _[.]_[2,] _[σ] U_[ 2] 2[=][5] _[.]_[8,] _[σ][U]_ 1 _[,][U]_ 2[=][−][7,][and] _ρU_ 1 _,U_ 2 ≈−0 _._ 437. 

305 

Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 7.1.5.** 

(a) Differentiate ln _(L(λ))_ = _n_ ln _λ_ + _(λ_ − 1 _)_[�] ln _xi_ . 

(b) Express _λ_ as a function of _E(X )_ and replace _E(X )_ by _x n_ . 

## **Exercise 7.1.7.** 

Use Theorem 4.5.8 to find _fY (y)_ and the latter to compute _E(�)_ . 

## **Exercise 7.1.9.** 

� _σ_ ≈ 0 _._ 022 and the required approximate confidence intervals are _(_ 53 _._ 4% _,_ 60 _._ 6% _)_ , _(_ 52 _._ 7% _,_ 61 _._ 3% _)_ , and _(_ 51 _._ 3% _,_ 62 _._ 7% _)_ . 

## **Exercise 7.2.1.** 

The P-value is about 0 _._ 294. This probability is high enough for us to accept the null hypothesis, that is, that the low average of this class is due to chance, these students may well come from a population with mean grade 66. 

## **Exercise 7.2.3.** 

Using a large-sample paired Z-test for the mean increase _µ_ = _µ_ 2− _µ_ 1 of the weights, we find the approximate P-value to be 0 _._ 0002. Thus, we reject the null hypothesis: the diet is very likely to be effective; however, the improvement is slight and the decision might hinge on other factors, like the price and availability of the new diet. 

## **Exercise 7.3.1.** 

b) If _µ_ = 6 _._ 5, then the drug has really reduced the duration of the cold from 7 to 6.5 days, and the test will correctly show with probability 0 _._ 841 that the drug works. 

## **Exercise 7.3.3.** 

The rejection region is _(_ −∞ _,_ 26 _._ 5]. The power function is given by _π(µ)_ = P _(X_ ∈ _C_ | _µ)_ = P _(X_ ≤ 26 _._ 5| _µ)_ ≈ _�((_ 26 _._ 5 − _µ)/_ 24 _)_ . 

## **Exercise 7.3.5.** 

Let _X_ denote the number of nondefective chips. The rejection region is the set of integers _C_ = {0 _,_ 1 _,_ 2 _, . . . ,_ 10}. The operating characteristic function is 1 − _π( p)_ = 12 12 P _(X_ ∈ _C_ | _p)_ = � 0 � _p_[12] _(_ 1 − _p)_[0] + � 1 � _p_[11] _(_ 1 − _p)_[1] . 

306 Appendix II: Answers and Hints for Selected Odd-Numbered Exercises 

## **Exercise 7.4.1.** 

862 _._ 26 _< µ <_ 1035 _._ 74 and 41 _._ 8 ≤ _σ <_ 201 _._ 4. 

## **Exercise 7.4.3.** 

The P-value is P _(T_ ≥ 0 _._ 995 _)_ ≈ 0 _._ 2, and so we accept the null hypothesis, the truth of the store’s claim. 

## **Exercise 7.4.5.** 

Use the limit formula lim _k_ →∞ _(_ 1 + _x/k)[k]_ = _e[x]_ . 

## **Exercise 7.5.5.** 

Divide the interval into four equal parts (in order to have the expected numbers be at least five) and compute _χ_ ˆ[2] . 

## **Exercise 7.5.7.** 

Extend the given table to include the marginal frequencies. Hence, the expected frequencies under the assumption of independence can be obtained by multiplying each row frequency with each column frequency and dividing by 88. Compute _χ_ ˆ[2] and the number of degrees of freedom and use a _χ_[2] table. 

## **Exercise 7.6.1.** 

The P-value is about 0 _._ 0026. 

## **Exercise 7.6.3.** 

By the definition of _Fm,n_ and the independence of the chi-square variables involved, 

**==> picture [185 x 31] intentionally omitted <==**

Use the definition of the _�_ function in the evaluation of _E(_ 1 _/χn_[2] _[)]_[.] 

## **Exercise 7.7.1.** 

Use Equation 7.152. 

## **Exercise 7.7.5.** 

Use Equation 7.154. 

## **References** 

The following four references give more detailed introductions to probability at more or less the same or somewhat higher level than this book. 

- Gharahmani, Saeed: _Fundamentals of Probability_ , 3rd ed. Prentice-Hall, 2004. 

- Larsen, Richard J. and Morris L. Marx: _An Introduction to Probability and its Applications_ , Prentice-Hall, 1985. 

- Pitman, Jim: _Probability_ , Springer, 1993. 

- Ross, Sheldon: _A First Course in Probability_ , 7th ed. Macmillan 2005. 

The next reference is a great classic that gives a more advanced, deep treatment of discrete probability. 

- Feller, William: _An Introduction to Probability Theory and its Applications, Vol. 1_ , 3rd ed. Wiley, 1971. 

The next reference gives an excellent elementary, nonmathematical introduction to the concepts of statistics. 

- Freedman, David, Robert Pisani, and Roger Purves: _Statistics_ , 3rd ed. Norton, 1998. 

The remaining references provide more detail on mathematical statistics and include good discussions of probability as well. 

- DeGroot, Morris H. and Mark J. Schervish: _Probability and Statistics_ , 3rd ed. Addison-Wesley, 2002. 

- Larsen, Richard J. and Morris L. Marx: _An Introduction to Mathematical Statistics and its Applications_ , 3rd ed. Prentice-Hall, 2000. 

- Lindgren, Bernard W.: _Statistical Theory_ , 3rd ed. Macmillan 1976. 

## **Index** 

Addition principle, 15 Additivity of numbers, 16 Axioms, 37 

Balls to boxes, 34 Bayes’ theorem, 67 continuous versions, 122 Bernoulli random variable, 74 Beta function, 205 Beta random variable, 208 Binomial coefficient, 24 Binomial distribution, 44, 51 Binomial random variable, 74 Binomial theorem, 29 Birthday problem, 44 Bivariate density function, 99 Bivariate distribution function, 97 Bivariate normal pair, 211 Bivariate normal random variable, 211 Bivariate probability function, 96 

Cauchy random variable, 139 Central limit theorem, 197 Central moment generating function, 156 Central moments definiton of, 149 Characteristic function of a r.v., 155 Chebyshev’s inequality, 146 Chi-square random variable, 206 Chi-square tests, 253 Classical definition of probability, 40 Combination, 24 Complement, 8 Compound statements and events, 11 

Conditional density function, 117 Conditional distribution function, 117 Conditional distributions, 117 Conditional expectation, 163 Conditional probability, 55 Conditional probability function, 117 Conditional variance, 168 Confidence coefficient or level, 228 Confidence interval, 227 for sample standard deviation, 247 Consistent estimator, 223 Contingency table, 258 Continuity correction, 195 Convolution, 113 Correlation coefficient, 158 Covariance, 156 Critical region, 232 

de Moivre–Laplace limit theorem, 193 de M´er´e’s Paradox, 51 deMorgan’s laws, 10 Disjoint sets, 16 Distribution beta, 208 binomial, 44, 51, 74 bivariate normal, 213 Cauchy, 139 chi-square, 206 exponential, 83 gamma, 203 geometric, 76 hypergeometric, 43 mixed type, 83 multinomial, 99 

310 Index 

multivariate normal, 219 negative binomial, 201 normal, 185 of Fisher’s _F_ , 268 of maximum and minimum, 111 of sample variance, 246 distribution of Student’s _T_ , 249 Distribution Poisson, 177 standard normal, 188 uniform, 81 uniform on diagonal, 101 uniform on disc, 102 uniform on regions, 100 uniform on square, 101 Distribution function definition of, 72 properties of, 77 Division principle, 26 

Elementary event, 5 Empty set, 8, 38 Error types, 232 Estimate, 222 Estimator, 222 Events, 5, 7 Exclusive or, 12 Expectation conditional, 163 definition of, 127 of a binomial r.v., 137 of a function of a r.v., 133 of a geometric r.v., 135 of a hypergeometric r.v., 138 of a product, 138 of a sum, 137 of Bernoulli r.v., 128 of beta r.v., 209 of chi-square r.v., 207 of exponential r.v., 129 of _F_ r.v., 270 of gamma r.v., 205 of negative binomial r.v., 202 of Poisson r.v., 179 of symmetric distribution, 129 of uniform r.v., 129 Expected value definition of, 127 

Exponential distribution, 83 Exponential random variable, 83 Exponential waiting time, 82 

_F_ distribution, 268 _F_ random variable, 268 _F_ -test, 269 Factorial, 23 Fair game, 131 Fisher’s _F_ distribution, 268 Functions of random variables, 87 

Gambler’s ruin problem, 64, 68, 154 Gamma function, 202 Gamma random variable, 203 Geometric random variable, 76 Goodness of fit, 256 

Heteroscedasticity, 213 Homogeneity chi-square test for, 261 Homoscedasticity, 213 Hypergeometric distribution, 43 Hypothesis testing, 231 

Independence chi-square test for, 260 of events, 48, 58 of random variables, 106, 124 of sample mean and variance, 246 Indicator function, 222 Indicator r.v., 115 Indistinguishable objects, 34 Interarrival time in Poisson processes, 183 Intersection, 7 Interval estimates, 227 

Joint density function, 99 Joint distribution function, 97 Joint probability function, 96 

Kolmogorov–Smirnov distance, 271 Kolmogorov–Smirnov tests, 271 

Laplace’s rule of succession, 65 Large-sample _Z_ -test, 233 Law of large numbers, 147, 199 Least squares line, 160 Level of significance, 233 

Index 311 

Likelihood function, 222 Logical connectives, 11 

Marginal density function, 100 Marginal probability function, 96 Markov’s inequality, 130 Maximum likelihood definition of, 222 estimate of parameter of uniform distribution, 226 estimate of parameters of normal distribution, 223 Maximum of random variables, 111 Mean definition of, 127 Median, 169 Memoryless property, 183 Method of moments for estimates, 226 Minimum of random variables, 111 Mode, 209, 210 Moment generating function definition of, 149 multiplicative property of, 152 of a binomial r.v., 150 of chi-square, 207 of exponential r.v., 150 of gamma, 210 of geometric r.v., 150 of negative binomial, 202 of normal r.v., 190 of Poisson r.v., 179 of uniform r.v., 150 uniqueness of, 152 Moments definiton of, 149 Multinomial coefficient, 33 Multinomial theorem, 33 Multiplication principle, 20 Multivariate density function, 100 Multivariate probability function, 96 Mutually exclusive events, 16 

Negative binomial random variable, 201 Normal approximation 

to binomial, 195 Normal random variable, 185 Null distribution, 231 

Observed significance level, 235 

Operating characteristic function, 239 

P-value, 235 Paired tests, 238, 252 Pascal’s triangle, 28 Percentile, 172 Permutation, 23 Permutations with repetitions, 32 Poisson distribution, 177 Poisson process, 182 Poisson random variable, 177 Poker, 45 Poker dice, 45 Power function, 239 Prediction, 167 Probability classical definition of, 40 conditional, 55 of complements, 39 of empty set, 38 of events, 37 of subsets, 39 of unions, 38 space, 38 Probability density, 80 of a ratio, 248 of a sum, 113 Probability function definition of, 72 Probability generating function definition of, 153 Product of two independent random variables, 116 Quantile, 172 Quartiles, 173 Quotient of two independent random variables, 116 

Random number generation, 91 Random sample, 191, 221 Random variable Bernoulli, 74 beta, 208 binomial, 74 bivariate normal, 211 Cauchy, 139 chi-square, 206 definition of, 71 discrete, 75 

312 Index 

discrete uniform, 76 exponential, 83 _F_ , 268 gamma, 203 geometric, 76 indicator, 115 mixed type, 83 multivariate normal, 218 negative binomial, 201 normal, 185 Poisson, 177 standard normal, 188 _T_ , 249 uniform, 81 uniform on circle, 94 uniform on diagonal, 101 uniform on disc, 102 uniform on regions, 100 uniform on square, 101 Random variables functions of, 87 product of, 116 quotient of, 116 sum of, 113 Reduced sample space, 57 Regression line, 160, 213 Rejection region, 232 Relative frequency, 37 conditional, 54 Roulette, 131 

Saint Petersburg paradox, 131 Sample mean, 191, 221, 246 Sample size, 199 Sample space, 3 Sample standard deviation, 225 Sample variance, 225, 246 Sampling with replacement, 43 without replacement, 43 Sampling distribution, 221 Scatter plot, 160 Schwarz inequality, 158 Set operations, 7, 11 Sets, 7 Significance level, 233 Size of a sample, 199 of a test, 241 

of type two error, 239 Small sample test, 251 Square root law, 145 Standard deviation definition of, 141 of a Bernoulli r.v., 146 of a binomial r.v., 146 of a linear function of a r.v., 143 of a uniform r.v., 141 of exponential r.v., 144 Standard error, 148 Standard normal distribution, 188 Standardization, 143 Statistic, 221 Statistical test, 232 Student’s _T_ distribution, 249 Student’s _T_ statistic, 248 Student’s _t_ -test, 251 Subset, 7 Subtraction of sets, 8 Subtraction principle, 17 Sum of two independent random variables, 113 Superset, 7 Symmetric difference, 12 

_T_ distribution, 249 _T_ random variable, 249 _t_ -test, 251 two-sample, 265 Theorem of total expectation, 164 Theorem of total probability, 62 continuous versions, 122 Tree diagrams, 18 Triangle constructibility of, 108 Truth-set, 5 Two dice, 12, 74, 97 Two-sample _t_ -test, 265 Two-sample tests, 263 Two-sample _Z_ -test, 263 Types of error, 232 Unbiased estimator, 223 Uniform distribution, 81 Uniform random variable, 81 Union, 7 Variance 

Index 313 

alternative formula for, 144 conditional, 168 definition of, 141 of a Bernoulli r.v., 146 of a binomial r.v., 146 of a linear function of a r.v., 143 of a sum, 144 of a uniform r.v., 141 of beta r.v., 209 of chi-square r.v., 207 of exponential r.v., 144 of gamma r.v., 205 

of geometric r.v., 156 of negative binomial r.v., 202 of Poisson r.v., 179 of _T_ r.v., 252 Venn diagrams, 8 

Waiting time in Poisson processes, 183 

_Z_ -test, 235 two-sample, 263 

