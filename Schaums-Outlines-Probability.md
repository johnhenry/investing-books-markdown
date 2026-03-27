## SCHAUM’S oullines 

## PROBABILITY, 

HWEI HSU 

cs 

405 solved problems—fully explained—plus 150 supplementary problems 

—S 

Ideal for engineering, science, mathematics, management, and business students 

= 

Use with your class text or for self-study 

= Covers estimation theory, decision theory, and queuing os = AS Get we Wee a handle on key course Rane material in less time Wigs Use with these courses: AProbabiity (Aandom Processes (Bfochastic Processes (Probability and Random Variables (Antroduction to Probability and Statistics 

## Schaum's Outline of 

# **Theory and Problems of Probability, Random Variables, and Random Processes** 

Hwei P. Hsu, Ph.D. 

_Professor of Electrical Engineering Fairleigh Dickinson University_ 

**HWEI P. HSU** is Professor of Electrical Engineering at Fairleigh Dickinson University. He received his B.S. from National Taiwan University and M.S. and Ph.D. from Case Institute of Technology. He has published several books which include _Schaum's Outline of Analog and Digital Communications and Schaum's Outline of Signals and Systems._ 

Schaum's Outline of Theory and Problems of 

## PROBABILITY, RANDOM VARIABLES, AND RANDOM PROCESSES 

Copyright © 1997 by The McGraw-Hill Companies, Inc. All rights reserved. Printed in the United States of America. Except as permitted under the Copyright Act of 1976, no part of this publication may be reproduced or distributed in any form or by any means, or stored in a data base or retrieval system, without the prior written permission of the publisher. 

2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 PRS PRS 9 0 1 0 9 8 7 

## **ISBN 0-07-030644-3** 

Sponsoring Editor: Arthur Biderman Production Supervisor: Donald F. Schmidt Editing Supervisor: Maureen Walker 

## **Library of Congress Cataloging-in-Publication Data** 

Hsu, Hwei P. (Hwei Piao), date Schaum's outline of theory and problems of probability, random variables, and random processes / Hwei P. Hsu. p. cm. — (Schaum's outline series) Includes index. ISBN 0-07-030644-3 

1. Probabilities—Problems, exercises, etc. 2. ProbabilitiesOutlines, syllabi, etc. 3. Stochastic processes—Problems, exercises, etc. 4. Stochastic processes—Outlines, syllabi, etc. I. Title. QA273.25.H78 1996 519.2'076—dc20                                                                                                9618245 

CIP McGraw-Hill x2 

## **Preface** 

The purpose of this book is to provide an introduction to principles of probability, random variables, and random processes and their applications. 

The book is designed for students in various disciplines of engineering, science, mathematics, and management. It may be used as a textbook and/or as a supplement to all current comparable texts. It should also be useful to those interested in the field for self-study. The book combines the advantages of both the textbook and the so-called review book. It provides the textual explanations of the textbook, and in the direct way characteristic of the review book, it gives hundreds of completely solved problems that use essential theory and techniques. Moreover, the solved problems are an integral part of the text. The background required to study the book is one year of calculus, elementary differential equations, matrix analysis, and some signal and system theory, including Fourier transforms. 

I wish to thank Dr. Gordon Silverman for his invaluable suggestions and critical review of the manuscript. I also wish to express my appreciation to the editorial staff of the McGraw-Hill Schaum Series for their care, cooperation, and attention devoted to the preparation of the book. Finally, I thank my wife, Daisy, for her patience and encouragement. 

## HWEI P. HSU MONTVILLE, NEW JERSEY 

|**Contents**||
|---|---|
|Chapter 1.  Probability|1|
|1.1 Introduction|1|
|1.2 Sample Space and Events|1|
|1.3 Algebra of Sets|2|
|1.4 The Notion and Axioms of Probability|5|
|1.5 Equally Likely Events|7|
|1.6 Conditional Probability|7|
|1.7 Total Probability|8|
|1.8 Independent Events|8|
|Solved Problems|9|
|Chapter 2.  Random Variables|38|
|2.1 Introduction|38|
|2.2 Random Variables|38|
|2.3 Distribution Functions|39|
|2.4 Discrete Random Variables and Probability Mass Functions|41|
|2.5 Continuous Random Variables and Probability Density Functions|41|
|2.6 Mean and Variance|42|
|2.7 Some Special Distributions|43|
|2.8 Conditional Distributions|48|
|Solved Problems|48|
|Chapter 3.  Multiple Random Variables|79|
|3.1 Introduction|79|
|3.2 Bivariate Random Variables|79|
|3.3 Joint Distribution Functions|80|
|3.4 Discrete Random Variables - Joint Probability Mass Functions|81|
|3.5 Continuous Random Variables - Joint Probability Density Functions|82|
|3.6 Conditional Distributions|83|
|3.7 Covariance and Correlation Coefficient|84|
|3.8 Conditional Means and Conditional Variances|85|
|3.9 N-Variate Random Variables|86|
|3.10 Special Distributions|88|
|Solved Problems|89|



v 

vi 

|Chapter 4.  Functions of Random Variables, Expectation, Limit Theorems|122|
|---|---|
|4.1 Introduction|122|
|4.2 Functions of One Random Variable|122|
|4.3 Functions of Two Random Variables|123|
|4.4 Functions of n Random Variables|124|
|4.5 Expectation|125|
|4.6 Moment Generating Functions|126|
|4.7 Characteristic Functions|127|
|4.8 The Laws of Large Numbers and the Central Limit Theorem|128|
|Solved Problems|129|
|Chapter 5.  Random Processes|161|
|5.1 Introduction|161|
|5.2 Random Processes|161|
|5.3 Characterization of Random Processes|161|
|5.4 Classification of Random Processes|162|
|5.5 Discrete-Parameter Markov Chains|165|
|5.6 Poisson Processes|169|
|5.7 Wiener Processes|172|
|Solved Problems|172|
|Chapter 6.  Analysis and Processing of Random Processes|209|
|6.1 Introduction|209|
|6.2 Continuity, Differentiation, Integration|209|
|6.3 Power Spectral Densities|210|
|6.4 White Noise|213|
|6.5 Response of Linear Systems to Random Inputs|213|
|6.6 Fourier Series and Karhunen-Loéve Expansions|216|
|6.7 Fourier Transform of Random Processes|218|
|Solved Problems|219|
|Chapter 7.  Estimation Theory|247|
|7.1 Introduction|247|
|7.2 Parameter Estimation|247|
|7.3 Properties of Point Estimators|247|
|7.4 Maximum-Likelihood Estimation|248|
|7.5 Bayes' Estimation|248|
|7.6 Mean Square Estimation|249|
|7.7 Linear Mean Square Estimation|249|
|Solved Problems|250|



vii 

|Chapter 8.  Decision Theory|264|
|---|---|
|8.1 Introduction|264|
|8.2 Hypothesis Testing|264|
|8.3 Decision Tests|265|
|Solved Problems|268|
|Chapter 9. Queueing Theory|281|
|9.1 Introduction|281|
|9.2 Queueing Systems|281|
|9.3 Birth-Death Process|282|
|9.4 The M/M/1 Queueing System|283|
|9.5 The M/M/s Queueing System|284|
|9.6 The M/M/1/K Queueing System|285|
|9.7 The M/M/s/K Queueing System|285|
|Solved Problems|286|
|Appendix A.  Normal Distribution|297|
|Appendix B.  Fourier Transform|299|
|B.1 Continuous-Time Fourier Transform|299|
|B.2 Discrete-Time Fourier Transform|300|
|Index|303|



## Probability 

- 1.1 INTRODUCTION 

The study of probability stems from the analysis of certain games of chance, and it has found applications in most branches of science and engineering. In this chapter the basic concepts of probability theory are presented. 

1.2 SAMPLE SPACE AND EVENTS 

## A. Random Experiments: 

In the study of probability, any process of observation is referred to as an experiment. The results of an observation are called the outcomes of the experiment. An experiment is called a random experiment if its outcome cannot be predicted. Typical examples of a random experiment are the roll of a die, the toss of a coin, drawing a card from a deck, or selecting a message signal for transmission from several messages. 

## B. Sample Space: 

The set of all possible outcomes of a random experiment is called the sample space (or universal set), and it is denoted by S. An element in S is called a sample point. Each outcome of a random experiment corresponds to a sample point. 

EXAMPLE 1.1 Find the sample space for the experiment of tossing a coin (a) once and (6) twice. 

(a) There are two possible outcomes, heads or tails. Thus 

**==> picture [42 x 10] intentionally omitted <==**

where H and T represent head and tail, respectively. 

(b) There are four possible outcomes. They are pairs of heads and tails. Thus 

**==> picture [93 x 10] intentionally omitted <==**

EXAMPLE 1.2 Find the sample space for the experiment of tossing a coin repeatedly and of counting the number of tosses required until the first head appears. 

Clearly all possible outcomes for this experiment are the terms of the sequence 1], 2, 3,.... Thus 

## S={1,2,3,...} 

Note that there are an infinite number of outcomes. 

EXAMPLE 1.3 Find the sample space for the experiment of measuring (in hours) the lifetime of a transistor. Clearly all possible outcomes are all nonnegative real numbers. That is, S={t:0<1<0} 

where t represents the life ofa transistor in hours. 

Note that any particular experiment can often have many different sample spaces depending on the observation of interest (Probs. 1.1 and 1.2). A sample space S is said to be discrete if it consists of a finite number of 

1 

2 

PROBABILITY 

[CHAP | 

sample points (as in Example 1.1!) or countably infinite sample points (as in Example 1.2). A set is called countable if its elements can be placed in a one-to-one correspondence with the positive integers. A sample space S is said to be continuous if the sample points constitute a continuum (as in Example 1.3). 

## C. Events: 

Since we have identified a sample space S as the set of all possible outcomes of a random experiment, we will review some set notations in the following. If € is an element of S (or belongs to S), then we write 

## CeS 

If S is not an element of S (or does not belong to S), then we write 

**==> picture [21 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
c¢S<br>**----- End of picture text -----**<br>


A set A is called a subset of B, denoted by . 

## AcB 

if every element of A is also an element of B. Any subset of the sample space S is called an event. A sample point of S is often referred to as an elementary event. Note that the sample space S is the subset of itself, that is, S < S. Since S is the set of all possible outcomes, it is often called the certain event. 

EXAMPLE 1.4 Consider the experiment of Example 1.2. Let A be the event that the number of tosses required until the first head appears is even. Let B be the event that the number of tosses required until the first head appears is odd. Let C be the event that the number of tosses required until the first head appears is less than S. Express events A, B, and C. 

A=({2,4,6,...} B= {1,3,5,..} C ={1, 2,3,4} 

## 13 ALGEBRA OF SETS 

## A. Set Operations: 

## I. Equality: 

- Two sets A and B are equal, denoted A = B, if and only if Ac Band Bc A. 

## 2. Complementation: 

Suppose A < S. The complement of set A, denoted A, is the set containing all elements in S but notin A. 

   - A= {€:€eSand ¢ ¢ A} 

3. Union: 

The union of sets A and B, denoted A vu B, is the set containing all elements in either A or B or both. 

AUB={E:CeAorleB} 

4. Intersection: 

The intersection of sets A and B, denoted A - B, is the set containing all elements in both A and B. 

An B={l:€eAand Ce B} 

1] 

PROBABILITY 

3 

## CHAP. 

## 5. Null Set: 

The set containing no element is called the null set, denoted @. Note that 

## G=S 

## 6. Disjoint Sets: 

Two sets A and B are called disjoint or mutually exclusive if they contain no common element, thatis, if AA B= 2. 

The definitions of the union and intersection of two sets can be extended to any finite number of sets as follows: 

**==> picture [190 x 83] intentionally omitted <==**

**----- Start of picture text -----**<br>
fn<br>UA, =A, VU AZDU+ UA,<br>i=]<br>= {€:C eA, orCe€ A, or: fEA,}<br>(\4; =A, 0 AZ O°": OA,<br>i=<br>= {€:0€A, and€¢€ A, and---fe A,}<br>**----- End of picture text -----**<br>


Note that these definitions can be extended to an infinite number of sets: 

**==> picture [271 x 50] intentionally omitted <==**

In our definition of event, we state that every subset of S is an event, including S and the null set @. Then 

**==> picture [106 x 23] intentionally omitted <==**

If A and B are events in S, then 

A = the event that A did not occur Av B= the event that either A or B or both occurred A o B= the event that both A and B occurred Similarly, if A,, A2,..., A, are a sequence of[events][in][S,][then] 

(J A; = the event that at least one of the A; occurred; i=) () A; = the event that all of the A; occurred. f=1 

## B. Venn Diagram: 

A graphical representation that is very useful for illustrating set operation is the Venn diagram. For instance, in the three Venn diagrams shown in Fig. 1-1, the shaded areas represent, respectively, the events A U B, Ao B, and A. The Venn diagram in Fig. 1-2 indicates that B < A and the event A © Bis shown as the shaded area. 

4 

PROBABILITY 

[CHAP 1 

**==> picture [231 x 62] intentionally omitted <==**

**----- Start of picture text -----**<br>
ss<br>AB A ‘B<br>(a) Shaded region: AU B (b) Shaded region: AO B<br>**----- End of picture text -----**<br>


**==> picture [63 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
(c) Shaded region: A<br>**----- End of picture text -----**<br>


Fig. 1-1 

**==> picture [68 x 42] intentionally omitted <==**

**----- Start of picture text -----**<br>
A ss yy,<br>BCA<br>Shaded region: Am B<br>**----- End of picture text -----**<br>


Fig. 1-2 

## C. Identities: 

By the above set definitions or reference to Fig. 1-1, we obtain the following identities: 

|S=2|(1.1)|
|---|---|
|O=S|(1.2)|
|A=A|(1.3)|
|SUA=S|(1.4)|
|SAA=A|(1.5)|
|AUA=S|(1.6)|
|ANA=@B|(1.7)|



The union and intersection operations also satisfy the following laws: 

## Commutative Laws: 

AUVUB=BUA (1.8) ANB=BOA (1.9) 

Associative Laws: 

AV(BUQ=(AU BUC (1.10) AN(BAC)=(AN BAC (1.11) 

CHAP. 1] 

PROBABILITY 

5 

## Distributive Laws: 

**==> picture [282 x 28] intentionally omitted <==**

## De Morgan’s Laws: 

**==> picture [242 x 28] intentionally omitted <==**

These relations are verified by showing that any element that is contained in the set on the left side of the equality sign is also contained in the set on the right side, and vice versa. One way of showing this is by means ofa Venn diagram (Prob. 1.13). The distributive laws can be extended as follows: 

**==> picture [265 x 141] intentionally omitted <==**

Similarly, De Morgan’s laws also can be extended as follows (Prob. 1.17): 

## 1.4 THE NOTION AND AXIOMS OF PROBABILITY 

An assignment of real numbers to the events defined in a sample space S is known as the probability measure. Consider a random experiment with a sample space S, and let A be a particular event defined in S. 

## A. Relative Frequency Definition: 

Suppose that the random experiment is repeated n times. If event A occurs n(A) times, then the probability of event A, denoted P(A), is defined as 

> P(A) = lim -A (1.20) 

where n(A)/n is called the relative frequency of event A. Note that this limit may not exist, and in addition, there are many situations in which the concepts of repeatability may not be valid. It is clear that for any event A, the relative frequency ofA will have the following properties: 

1. O<n(A)/n < 1, where n(A)/n = 0 if A occurs in none of the n repeated trials and n(A)/n = 1 if A occurs in all of the n repeated trials. 

2. If A and B are mutually exclusive events, then 

   - n(A VU B) = n(A) + n(B) 

6 

PROBABILITY 

[CHAP 1 

and 

**==> picture [97 x 21] intentionally omitted <==**

**----- Start of picture text -----**<br>
mA vB) _n(A) | n(B)<br>n on n<br>**----- End of picture text -----**<br>


## B. Axiomatic Definition: 

- Let S be a finite sample space and A be an event in S. Then in the axiomatic definition, the 

- . probability P(A) of the event A is a real number assigned to A which satisfies the following three axioms: 

Axiom 1: P(A) >0 (1.21) Axiom 2: P(S)= 1 (1.22) Axiom 3: P(A U B) = P(A) + P(B) fANB=Q (1.23) 

If the sample space S is not finite, then axiom 3 must be modified as follows: 

- Axiom 3’; If A,, A,,... 18 an infinite sequence of mutually exclusive events in S (A; Nn Aj = @ fori # j), then 

**==> picture [256 x 26] intentionally omitted <==**

These axioms satisfy our intuitive notion of probability measure obtained from the notion of relative frequency. 

## C. Elementary Properties of Probability: ; By using the above axioms, the 

By using the above axioms, the following useful properties of probability can be obtained: 

- 1, P(A) =1— P(A) 

2. P(O)=0 

3. P(A) < P(B) ifAcB 

4. P(A) <1 

5. P(A U B)= P(A) + P(B) — P(A 1 B) 

- (1.25) 

(1.26) 

(1.27) 

(1.28) 

(1.29) 

6. IfA,, A2,...,A, are n arbitrary events in S, then 

**==> picture [329 x 39] intentionally omitted <==**

where the sum of the second term is over all distinct pairs of events, that of the third term is over all distinct triples of events, and so forth. 

7. If Ay, Az, ..., A, is a finite sequence of mutually exclusive events in S (A; 0 A; = © fori # J), then 

**==> picture [240 x 25] intentionally omitted <==**

and a similar equality holds for any subcollection of the events. 

Note that property 4 can be easily derived from axiom 2 and property 3. Since A < S, we have P(A) < P(S) =1 

CHAP. 1] 

PROBABILITY 

7 

**==> picture [169 x 10] intentionally omitted <==**

**----- Start of picture text -----**<br>
Thus, combining with axiom 1, we obtain<br>**----- End of picture text -----**<br>


0< P(A) <1 (1.32) 

Property 5 implies that 

P(A U B) < P(A) + P(B) (1.33) 

since P(A ~ B) > 0 by axiom 1. 

**==> picture [155 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
15 EQUALLY LIKELY EVENTS<br>**----- End of picture text -----**<br>


A. Finite Sample Space: 

**==> picture [416 x 276] intentionally omitted <==**

**----- Start of picture text -----**<br>
Consider a finite sample space S with n finite elements<br>S = {C1 on easy ¢,)<br>where ¢,;’s are elementary events. Let P(¢;) = p;. Then<br>1 O<p,<1 i=1,2,...,n (1.34)<br>2. i=lVp=Pi+P2t+P, = 1 (1.35)<br>3. If A= \)¢;, where J is a collection of subscripts, then<br>ie!<br>P(A)= ¥ PU) = Yip: (1.36)<br>GieA iel<br>Equally Likely Events:<br>When all elementary events (; (i = 1, 2,..., n) are equally likely, that is,<br>Py = P2=""*= Da<br>then from Eq. (1.35), we have<br>pas i=1,2...,n | (1.37)<br>and P(A) = nfA (1.38)<br>**----- End of picture text -----**<br>


B. Equally Likely Events: 

where n(A) is the number of outcomes belonging to event A and n is the number of sample points in S. 

## 16 CONDITIONAL PROBABILITY 

## A. Definition: 

The conditional probability of an event A given event B, denoted by P(A] B), is defined as 

P(A - B) ; P(A |B) =P(B) P(B)>090(B) > (1.39)1.39 where P(A - B) is the joint probability of A and B. Similarly, P(A 7 B) P(B| A) =~P(A) P(A)A)>0O (1.40)14 

8 

PROBABILITY 

[CHAP 1 

is the conditional probability of an event B given event A. From Eqs. (1.39) and (1.40), we have P(A & B) = P(A|B)P(B) = P(B| A)P(A) (1.41) 

Equation (1.41) is often quite useful in computing the joint probability of events. 

## B. Bayes’ Rule: 

From Eq. (1.41) we can obtain the following Bayes’ rule: 

**==> picture [255 x 23] intentionally omitted <==**

1.7 TOTAL PROBABILITY 

The events A,, Az,..., A, are called mutually exclusive and exhaustive if 

**==> picture [351 x 65] intentionally omitted <==**

Let B be any event in S. Then 

which is known as the total probability of event B (Prob. 1.47). Let A = A; in Eq. (1.42); then, using Eq. (1.44), we obtain 

**==> picture [264 x 37] intentionally omitted <==**

Note that the terms on the right-hand side are all conditioned on events A;, while the term on the left is conditioned on B. Equation (1.45) is sometimes referred to as Bayes’ theorem. 

## 18 INDEPENDENT EVENTS 

Two events A and B are said to be (statistically) independent if and only if 

P(A « B) = P(A)P(B) (1.46) 

It follows immediately that if A and B are independent, then by Eqs. (1.39) and (1.40), 

P(A|B) = P(A) and P(B| A) = P(B) (1.47) If two events A and B are independent, then it can be shown that A andB are also independent; that is (Prob. 1.53), 

**==> picture [417 x 41] intentionally omitted <==**

Thus, if A is independent of B, then the probability of A’s occurrence is unchanged by information as to whether or not B has occurred. Three events A, B, C are said to be independent if and only if 

**==> picture [273 x 49] intentionally omitted <==**

9 

## CHAP. 1] PROBABILITY 

We may also extend the definition of independence to more than three events. The events A,, A2,..., A, are independent if and only if for every subset {A;,, A;,,..., Aj,} (2 < k < n) of these events, P(A;, 0 Aj, A °°* A Aj) = P(A;,)P(A;,) +77 P(A) (1.51) Finally, we define an infinite sct of events to be independent if and only if every finite subset of these events is independent. To distinguish between the mutual exclusiveness (or disjointness) and independence of a collection of events we summarize as follows: 1. If {A;, i= 1, 2,..., n} is a sequence of mutually exclusive events, then (i=1U A) = i=| P(A) (1.52) 2. If {A;, i= 1, 2,..., } is a sequence of independent events, then ofi=1()in A) = i=1|]n P(4) (1.53) and a similar equality holds for any subcollection of the events. 

## Solved Problems 

## SAMPLE SPACE AND EVENTS 

- 1.1. Consider a random experiment of tossing a coin three times. 

   - (a) Find the sample space S, if we wish to observe the exact sequences of heads and tails obtained. 

   - (b) Find the sample space S, if we wish to observe the number of heads in the three tosses. 

   - (a) The sampling space S, is given by S, = {HHH, HHT, HTH, THH, HTT, THT, TTH, TTT} 

   - where, for example, HTH indicates a head on the first and third throws and a tail on the second throw. There are eight sample points in S,. 

   - (b) The sampling space S, is given by S, = {0, 1, 2, 3} 

   - where, for example, the outcome 2 indicates that two heads were obtained in the three tosses. The sample space S, contains four sample points. 

- 1.2. Consider an experiment of drawing two cards at random from a bag containing four cards marked with the integers 1 through 4. 

   - (a) Find the sample space S, of the experiment if the first card is replaced before the second is drawn. 

   - (b) Find the sample space S, of the experiment if the first card is not replaced. (a) The sample space S, contains 16 ordered pairs (i, ), 1 <i<4, | <j <4, where the first number indicates the first number drawn. Thus, a, (2) (4,3) dL, 4) 

   - s.= (2,1) (2,2) (2,3) (2,4) ‘13,0 (3,2) (3,3) (3,4) (4,1) (4,2) 4,3) (4,4) 

10 

PROBABILITY 

[CHAP 1 

(6) The sample space S, contains !2 ordered pairs (i, j), i #j, 1 <i<4,1<j <4, where the first number indicates the first number drawn. Thus, (1,2) (1,3) (4) 5. = (2,1) (2,3) (2, 4) > 18, B,2) 3.4) (4,1) (4,2) (4, 3) 

- 1.3. Anexperiment consists of rolling a die until a 6 is obtained. 

   - (a) Find the sample space S, if we are interested in all possibilities. 

   - (b) Find the sample space S, if we are interested in the number of throws needed to get a 6. 

   - (a) The sample space S, would be 

S, = {6, 16, 26, 36, 46, 56, 116, 126, 136, 146, 156, ...} 

where the first line indicates that a 6 is obtained in one throw, the second line indicates that a 6 is obtained in two throws, and so forth. 

- (6) In this case, the sample space S, is 

S, = {i:i > 1} = (1, 2,3,...} 

where / is an integer representing the number of throws needed to get a 6. 

1.4. Find the sample space for the experiment consisting of measurement of the voltage output v from a transducer, the maximum and minimum of which are +5 and —S volts, respectively. 

A suitable sample space for this experiment would be 

S={v: -S5<v<5} 

- 1.5. An experiment consists of tossing two dice. 

   - (a) Find the sample space S. 

   - (b) Find the event A that the sum of the dots on the dice equals 7. 

   - (c) Find the event B that the sum of the dots on the dice is greater than 10. 

   - (d) Find the event C that the sum of the dots on the dice is greater than 12. 

   - (a) For this experiment, the sample space S consists of 36 points (Fig. 1-3): 

      - S= {(i,ji, j= 1, 2, 3, 4, 5, 6} 

where i represents the number of dots appearing on one die andj represents the number of dots appearing on the other die. 

- (b) The event A consists of 6 points (see Fig. 1-3): 

   - A = {(I, 6), (2, 5), (3, 4), (4, 3), (5, 2), (6, J} 

- (c) The event B consists of3 points (see Fig. 1-3): 

      - B= (5, 6), (6, 5), (6, 6)} 

(d) The event C is an impossible event, that is, C = @. 

CHAP. 1] 

PROBABILITY 

{1 

**==> picture [242 x 374] intentionally omitted <==**

**----- Start of picture text -----**<br>
£(4,6)>~ (2,6) (3,6) (4,6) *.(5.6) (6,6)!<br>Q a SS B<br>(1, 8) ~. (2, 5) *~.(3, 5) (4,5) (5, 5) ~- (6,5).<br>(1.4) (2,4p~. (3,444.4) 54) (6,4)<br>(1,3) (2,3) (3, 3)-+.44,3)--5, 3) (6.3)<br>(1.2) (2.2) (3,2) (4, BP +.(5, 2). 2)<br>(1) 21) BA) 4A BAP. APs,<br>A<br>Fig. 1-3<br>dealer offers vehicles with the following options:<br>without automatic transmission<br>without air-conditioning<br>of two two choices of a stereo system<br>of three three exterior colors<br>space consists of the set of all possible vehicle types, what<br>space?<br>for the different types of vehicles is shown in Fig. 1-4.<br>points in S is 2 x 2 x 2 x 3 = 24.<br>Transmission Automatic Manual<br>Air-conditioning Yes No Yes No<br>Stereo | 2 | 2 1 2 | 2<br>Color<br>**----- End of picture text -----**<br>


- 1.6. An automobile dealer offers vehicles with the following options: 

   - (a) With or without automatic transmission 

   - (b) With or without air-conditioning 

   - (c) With one of two two choices of a stereo system 

   - (d) With one of three three exterior colors 

   - If the sample space consists of the set of all possible vehicle types, what is the number of outcomes in the sample space? 

The tree diagram for the different types of vehicles is shown in Fig. 1-4. From Fig. 1-4 we see that the number of sample points in S is 2 x 2 x 2 x 3 = 24. 

Fig. 1-4 

## 1.7. State every possible event in the sample space S = {a, b, c, d}. 

There are 2* = 16 possible events in S. They are @; {a}, {b}, {c}, {a}; (a, b}, {a, c}, (a, d}, {b, c}, {b, d}, {c, d}; {a, b, c}, (a, 5, d), (a, ¢, d}, {b, c, d}; S = (a, b,c, d}. 

1.8. How many events are there in a sample space S with n elementary events? 

Let S = {s,,5,,..., 5,}. Let Q be the family of all subsets of S. (Q is sometimes referred to as the power set of S.) Let S; be the set consisting of two statements, that is, 

S; = {Yes, the s, is in; No, the s, is not in} 

Then Q can be represented as the Cartesian product 

**==> picture [172 x 22] intentionally omitted <==**

12 

PROBABILITY [CHAP 1 characterized by an element in the above Cartesian product, we n(Q) = n(S,)n(S2) +++ n(S,) = 2" | = 2. is by the following summation: no) = _[{n(') ~ haa)" n! 

Since each subset of S can be uniquely characterized by an element in the above Cartesian product, we obtain the number of elements in Q by n(Q) = n(S,)n(S2) +++ n(S,) = 2" | where n(S;) = number of elements in S; = 2. An alternative way of finding n(Q) is by the following summation: 

The proof that the last sum is equal to 2” is not easy. 

## ALGEBRA OF SETS 

- 1.9. | Consider the experiment of Example 1.2. We define the events 

**==> picture [83 x 38] intentionally omitted <==**

where k is the number of tosses required until the first H (head) appears. Determine the events A, B,C,AUB,BUC,ANB,ANC,BAC,andAn B. 

A = {k: k is even} = {2, 4, 6,...} B= {k:k=1,2,3ork > 8} C = {kik 2 11} Au B= {k:k is odd or k = 4, 6} BuCez=C An B={5,7} An C={I,3, 5, 7,9} BoOC=8B Ao B= {4, 6} 

- 1.10. The sample space of an experiment is the real line expressed as 

      - S={vi-«© <v< a} 

   - (a) Consider the events 

   - Determine the events 

   - (b) Consider the events 

**==> picture [134 x 167] intentionally omitted <==**

CHAP. 1] 

PROBABILITY 

13 

## Determine the events 

- (a) It is clear that 

**==> picture [96 x 62] intentionally omitted <==**

**----- Start of picture text -----**<br>
UB and = ()B,<br>i=} i=1<br>UA, = {2 0<sv<]}<br>i=l<br>**----- End of picture text -----**<br>


- Noting that the A,’s are mutually exclusive, we have 

**==> picture [309 x 61] intentionally omitted <==**

**----- Start of picture text -----**<br>
a) A,= @<br>i=<br>(6) Noting that B, > B, >-:: > B,;>---,we have<br>{)B) = B, ={v:v<4} and ()B,= {v: 0 < 0}<br>i=1 f=)<br>**----- End of picture text -----**<br>


- 1.11. Consider the switching networks shown in Fig. 1-5. Let A,, A2, and A, denote the events that the switches s,, s,, and s, are closed, respectively. Let A,, denote the event that there is a closed path between terminals a and b. Express A,, in terms of A,, A,, and A, for each of the networks shown. 

**==> picture [269 x 132] intentionally omitted <==**

**----- Start of picture text -----**<br>
aa) Sz ‘3 “I5 2<br>(a)<br>(c)<br>$y<br>5, 54<br>53 —__Y.<br>a b a 84 a a b<br>(d)<br>(b)<br>Fig. 1-5<br>**----- End of picture text -----**<br>


- (a) From Fig. 1-5(a), we see that there is a closed path between a and b only if all switches s,, s,, and s, are closed. Thus, 

   - Ay =A, 0 A, Ay 

- (b) From Fig. 1-5(b), we see that there is a closed path between a and b if at least one switch is closed. Thus, 

   - Ay =A,U A, Ay 

- (c) From Fig. t-5(c), we see that there ts a closed path between a and b ifs, and either s, or s, are closed. Thus, 

Ay = A, A (A, VU Ad) 

Using the distributive law (1.12), we have 

      - Ag= (A, 9 A2) V (A, 21 As) 

   - which indicates that there is a closed path between a and b if s, and s, ors, and s, are closed. 

- (d) From Fig. 1-5(d), we see that there is a closed path between a and b if either s; and s2 are closed or s; is closed. Thus 

         - Ag =(A1 0 Az) UV Ag 

14 

(CHAP 1 

## PROBABILITY 

## 1.12. Verify the distributive law (J. 2). 

Let se [A (BU C)]. Then se 4 and se(B wu C). This means either that se A and se B or that seéAandseC;thatis,s e(A oO B) ors e(A A C). Therefore, 

AN(BUCKCTANB VIAN) Next, let se (A 9 B)U (A OC). Then seA and se Bor se A and seC. Thus seA and (seB or s €C). Thus, 

LA a BY) UV(AN CI)CAN(BUC) 

Thus, by the definition of equality, we have 

## AN(BUC)=(ANB)U{A NC) 

## 1.13. Using a Venn diagram, repeat Prob. 1.12. 

Figure 1-6 shows the sequence of relevant Venn diagrams. Comparing Fig. 1-6(b) and 1-6(e), we conclude that 

AQN(BUC)=(ANB)U(ANC) 

**==> picture [200 x 220] intentionally omitted <==**

**----- Start of picture text -----**<br>
‘|LO [°&\:LN<br>Co Ch<br>(a) Shaded region: BU C (b) Shaded region: AM (BUC)<br>‘]CX  B LL B<br>ri Te<br>(c) Shaded region: AB (} Shaded region’ AC<br>“CBsLL<br>Cc<br>(e) Shaded regions (AA B)ULA NC)<br>**----- End of picture text -----**<br>


Fig. 1-6 

1.14. Let 4 and B be arbitrary events. Show that A c Bifand only ifA 0 B= A. 

“If”? part: We show that if A 0 B= A, then Ac B. Let se A. Then s €(A «+ B), since A= AO B. Then by the definition of[intersection,][s][€][B.][Therefore,][A][<][B.] “Only if” part: We show that if A < B, then A ~ B= A. Note that from the definition of the intersection, (A © B)c A. Suppose s € A. If A c B, then s € B. Sos eA and se B; that is, se (A - B). Therefore, it follows that A < (A - B). Hence, A = A o B. This completes the proof. 

1.15. Let 4 be an arbitrary event in S and let @ be the null event. Show that 

- (a) AUGM=A (b) ANG=PG 

(1.54) (1.55) 

CHAP. 1] 

PROBABILITY 

15 

- (a) AU @M={s:seAorse GD} But, by definition, there are no s € @. Thus, 

AU@={s:seAS=A (6) AN @={s:seAandse O} But, since there are no s € @, there cannot be ans such that s e A ands € @. Thus, 

## ANG=G 

Note that Eq. (1.55) shows that @ is mutually exclusive with every other event and including with itself. 

- 1.16. Show that the null (or empty) set @ is a subset of every set A. 

From the definition of intersection, it follows that 

(AN B)cA and (AN B)cB (1.56) for any pair of events, whether they are mutually exclusive or not. If A and B are mutually exclusive events, that is, A 1 B = @, then by Eq. (1.56) we obtain 

Therefore, for any event A, 

**==> picture [249 x 41] intentionally omitted <==**

**----- Start of picture text -----**<br>
@cA and O@cB (1.57)<br>QcA (1.58)<br>**----- End of picture text -----**<br>


that is, @ is a subset of every set A. 

1.17. Verify Eqs. (1.18) and (1.19). (a) Suppose first that s € (0i= A.) then s ¢ (0i=4 Ai) That is, if s is not contained in any of the events A;, i = 1, 2,..., n, then s is contained in A, for all i= 1,2,...,n. Thus se (\4, 7=1 Next, we assume that se (\4, i=1 

Then s is contained in A; for all i = 1, 2,...,, which means that s is not contained in A; for any i = 1, 2,...,, implying that 

**==> picture [21 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
Thus,<br>**----- End of picture text -----**<br>


**==> picture [48 x 48] intentionally omitted <==**

This proves Eq. (1.18). 

- (b) Using Eqs. (1.18) and (1.3), we have 

i=1 f=1 Taking complements of both sides of the above yields i=1ja-(Aa)i=1 

which is Eq. (1.19). 

16 

PROBABILITY 

[CHAP | 

## THE NOTION AND AXIOMS OF PROBABILITY 

1.18. Using the axioms of probability, prove Eq. (1.25). 

We have 

S=AUA and ANA=B 

Thus, by axioms 2 and 3, it follows that 

P(S) = 1 = P(A) + P(A) 

from which we oblain 

P(A) = 1 — P(A) 

- 1.19. Verify Eq. (1.26). 

From Eg, (/.25), we have 

P(A) = 1 — P(A) 

Let A = @. Then, by Eq. (1.2), A = @ = S, and by axiom 2 we obtain P(Oy=1-— P(S)=1-1=0 

- 1.20. Verify Eq. (1.27). 

Let A c B. Then from the Venn diagram shown in Fig. 1-7, we sce that B=Avwu(AB) and An(An B)=S (1.59) 

Hence, from axiom 3, 

P(B) = P(A) + P(A 0 B) we conclude that P(A) < P(B) ifAcB 

However, by axiom 1, P(A 7 B) > 0. Thus, we conclude that 

**==> picture [5 x 6] intentionally omitted <==**

**----- Start of picture text -----**<br>
§<br>**----- End of picture text -----**<br>


Shaded region: 4 0 B 

Fig. 1-7 

- 1.21. Verify Eq. (7.29). 

From the Venn diagram of Fig. 1-8, each of the sets A U Band B can be represented, respectively, as a union of mutually exclusive sets as follows: AUB=AuU(ANB) and B=(An B)uU(An B) 

Thus, by axiom 3, 

P(A v B) = P(A) + P(A 2 B) (1,60) and P(B) = P(A 7 B) + P(A 2 B) (1.61) From Eq. (1.61), we have 

**==> picture [398 x 25] intentionally omitted <==**

P(A U B)= P(A) + P(B)— P(A 2 B) 

PROBABILITY 

17 

## CHAP. 1] 

**==> picture [184 x 68] intentionally omitted <==**

**----- Start of picture text -----**<br>
s RY<br>)D<br>Shaded region: AA B Shaded region: AN B<br>**----- End of picture text -----**<br>


Fig. 1-8 

1.22. Let P(A) = 0.9 and P(B) = 0.8. Show that P(A 1 B) > 0.7. 

From Eq. (1.29), we have 

P(A © B) = P(A) + P(B) ~ P(A uv B) 

By Eq. (1.32), 0 < P(A u B) < 1. Hence 

P(A © B) > P(A) + P(B)—1 (1.63) 

Substituting the given values of P(A) and P(B) in Eq. (1.63), we get 

P(A my B)>0.9+08-—1=07 

Equation (1.63) is known as Bonferroni's inequality. 

- 1.23. Show that 

**==> picture [274 x 11] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(A) = P(A 4 B) + P(A 2 B) (1.64)<br>**----- End of picture text -----**<br>


From the Venn diagram of Fig. 1-9, we see that A=(AnN B)U(An B) and (Any B)A(AN B)=B (1.65) 

Thus, by axiom 3, we have 

P(A) = P(A 7 B) + P(A 7B) 

**==> picture [55 x 8] intentionally omitted <==**

**----- Start of picture text -----**<br>
ANB ANB<br>**----- End of picture text -----**<br>


Fig. 1-9 

- 1.24. Given that P(A) = 0.9, P(B) = 0.8, and P(A 7 B) = 0.75, find (a) P(A u B); (b) P(A 7 B); and (c) P(A B). 

   - (a) By Eq. (1.29), we have P(A u B)= P(A) + P(B) — P(A 7 B) = 0.9 + 0.8 — 0.75 = 0.95 

   - (b) By Eq. (1.64) (Prob. 1.23), we have P(A 0 B) = P(A) — P(A 2 B) = 09 — 0.75 = 0.15 

   - (c) By De Morgan’s law, Eq. (1.14), and Eq. (1.25) and using the result from part (a), we get P(A0 B)=P(A VU B)=1— P(A B)=1—0.95= 0.05 

18 

(CHAP 1 

## PROBABILITY 

1.25. For any threc events A,, A,, and A,, show that 

P(A, UV A, UV A 3) = P(A,) + P(A2) + P(A3) — P(A, 7 A2) — P(A, 0 A3)— P(Az 0 A3) + P(A, 1 Az 1 A3) (1.66) 

Let B= A, u Aj. By Eq. (1.29), we have 

P(A, U B) = P(A,) + P(B) — P(A, 7 B) (1.67) 

Using distributive law (1.12), we have 

A, 0 B= A, (A, U Ay) =(Ay 0 Aa)U (A, 0 A) 

**==> picture [398 x 38] intentionally omitted <==**

Applying Eq. (1.29) to the set B = A, U A;3, we have 

**==> picture [294 x 9] intentionally omitted <==**

Substituting Eqs. (/.69) and (1.68) into Eq. (1.67), we get 

P(A, U Az U A3) = P(A,) + P(A) + P(A3) — P(A, 1 Az) — P(A, 2 A) — P(A, 0 Aj) + P(A, 0 A, Aj) 

## 1.26. Prove that 

**==> picture [241 x 25] intentionally omitted <==**

which is known as Boole’s inequality. 

We will prove Eq. (1.70) by induction. Suppose Eq. (1.70) is true for n = k. 

**==> picture [184 x 101] intentionally omitted <==**

Thus Eq. (/.70) is also true for n = k + |. By Eq. (1.33), Eq. (1.70) is true for n = 2. Thus, Eq. (1.70) is true forn > 2. 

1.27. Verify Eq. (1.31). 

Again we prove it by induction. Suppose Eq. (/.3/) is true for n = k. 

## Then 

**==> picture [125 x 51] intentionally omitted <==**

Using the distributive law (1.16), we have 

**==> picture [180 x 23] intentionally omitted <==**

CHAP. 

1] 

PROBABILITY 

19 

since A, \ A; = @ fori #j. Thus, by axiom 3, we have 

**==> picture [137 x 22] intentionally omitted <==**

which indicates that Eq. (/.3/) is also true for n = k + 1. By axiom 3, Eq. (/.3/) is true for n = 2. Thus, it is true forn > 2. 

1.28. A sequence of events {A,,n > 1} is said to be an increasing sequence if [Fig. 1-10(a)] A, CA, C°°- CA, CAL, Coe (1.71a) whereas it is said to be a decreasing sequence if [Fig. 1-10(b)] A, 2A,QD°* DALD AR DO (1.71) 

**==> picture [217 x 63] intentionally omitted <==**

**----- Start of picture text -----**<br>
A,)\A,<br>(a) ())<br>**----- End of picture text -----**<br>


Fig. 1-10 

If {A,, > 1} is an increasing sequence of events, we define a new event A,, by 

**==> picture [242 x 23] intentionally omitted <==**

Similarly, if {A,,n > 1} is a decreasing sequence of events, we define a new event A,, by 

**==> picture [397 x 40] intentionally omitted <==**

**==> picture [237 x 17] intentionally omitted <==**

which is known as the continuity theorem of probability. 

If {A,,n = 1} is an increasing sequence ofevents, then by definition 

**==> picture [50 x 22] intentionally omitted <==**

Now, we define the events B,, n > 1, by 

**==> picture [61 x 47] intentionally omitted <==**

Thus, B, consists of those elements in A, that are not in any of the earlier A,, k <n. From the Venn diagram shown in Fig. 1-11, it is seen that B, are mutually exclusive events such that n n om a () B, = (J 4; for alln 2 1, and (JB,= U4,= Ay. f= i=l i=1 i=l 

20 

PROBABILITY 

(CHAP 1 

**==> picture [176 x 92] intentionally omitted <==**

**----- Start of picture text -----**<br>
WSCS \<br>A ; RRQ UyCU)\~<br>SseSS Ay<br>A, OA, AoA,<br>Fig. 1-11<br>**----- End of picture text -----**<br>


Thus, using axiom 3’, we have 

**==> picture [276 x 74] intentionally omitted <==**

Next, if {A,, n > 1} is a decreasing sequence, then {A,, n > 1} is an increasing sequence. Hence, by Eq. (1.75), we have 

**==> picture [397 x 200] intentionally omitted <==**

Combining Eqs. (1.75) and (1.77), we obtain Eq. (1.74). 

## EQUALLY LIKELY EVENTS 

- 1.29. Consider a telegraph source generating two symbols, dots and dashes. We observed that the dots were twice as likely to occur as the dashes. Find the probabilities of the dot’s occurring and the dash’s occurring. 

CHAP. 1] PROBABILITY 

21 

. From the observation, we have 

P(dot) = 2P(dash) 

Then, by Eq. (1.35), 

## Thus, 

P(dot) + P(dash) = 3P(dash) = } P(dash) = 4 and P(dot) = % 

## 1.30. The sample space S of a random experiment is given by 

S = {a, b, c, a} 

with probabilities P(a) = 0.2, P(b) = 0.3, P(c) = 0.4, and P(d) = 0.1. Let A denote the event {a, b}, and B the event {b, c, d}. Determine the following probabilities: (a) P(A); (b) P(B); (c) P(A); (d) P(A uv B); and (e) P(A 7 B). 

Using Eq. (1.36), we obtain 

   - (a) P(A) = Pla) + P(b) = 0.2 +03 =0.5 

   - (b) P(B) = P(b) + P(c) + P(d) =0.3+04+40.1 =08 (c) A= {c,d}; P(A) = P(c) + P(d) =04 +01 =0.5 (4) AU B={a,b,c,d} =S; P(A u B) = P(S)=1 (e) AM B={b}; P(A B)= P(b) = 0.3 

- 1.31. An experiment consists of observing the sum of the dice when two fair dice are thrown (Prob. 1.5). Find (a) the probability that the sum is 7 and (b) the probability that the sum is greater than 10. 

   - (a) Let ¢,, denote the elementary event (sampling point) consisting of the following outcome: ¢;, = (i, j), where i represents the number appearing on one die andj represents the number appearing on the other die. Since the dice are fair, all the outcomes are equally likely. So P(¢;;) = ~¥z. Let A denote the event that the sum is 7. Since the events ¢;, are mutually exclusive and from Fig. 1-3 (Prob. 1.5), we have 

P(A) = Pllig V C25 U lxa YU Cas U C52 Y Cou) 

= PC 16) + P(lrs) + Pllsq) + P(Cas) + P(ls2) + Poe.) 

      - = 64) =3 

   - (b) Let B denote the event that the sum ts greater than 10. Then from Fig. 1-3, we obtain 

      - P(B) = P(Ss6 Y C65 Y Coe) = PlSs) + Plles) + P(S6e) = 3(s6) = ty 

- 1.32. There are n persons in a room. 

   - (a) What is the probability that at least two persons have the same birthday? 

   - (b) Calculate this probability for n = 50. 

   - (c) How large need n be for this probability to be greater than 0.5? (a) As each person can have his or her birthday on any one of 365 days (ignoring the possibility of February 29), there are a total of (365)" possible outcomes. Let A be the event that no two persons have the same birthday. Then the number of outcomes belonging to A is 

n(A) = (365364) - +: (365 -n + 1) 

Assuming that each outcome is equally likely, then by Eq. (1.38), 

pa) — 14A _@65)(364)(364) **«** >=-- (365( — n+ 1 1) (1.78) n(S) (365)" 

22 

PROBABILITY 

(CHAP I 

Let B be the event that at least two persons have the same birthday. Then B = A and by Eg. (1.25), P(B) = 1 — P(A). 

- (b) Substituting n = 50 in Eq. (/.78), we have P(A) 0.03 and P(B)x1~0.03 =0.97 

- (c) From Eq. (/.78), when n = 23, we have P(A)x 0.493 and = P(B) = 1 — P(A) = 0.507 

That is, if there are 23 persons in a room, the probability that at least two of them have the same birthday exceeds 0.5. 

- 1.33. A committee of 5 persons is to be selected randomly from a group of 5 men and 10 women. 

   - (a) Find the probability that the committee consists of 2 men and 3 women. 

   - (b) Find the probability that the committee consists of all women. 

   - (a) The number of total outcomes is given by 

**==> picture [44 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
nsS)= =('2)15<br>**----- End of picture text -----**<br>


It is assumed that “random selection” means that each of the outcomes is equally likely. Let A be the event that the committee consists of 2 men and 3 women. Then the number of outcomes belonging to A is given by 

Thus, by Eq. (7.38), 

**==> picture [140 x 92] intentionally omitted <==**

**----- Start of picture text -----**<br>
ma)A)= Bt5\/ 103<br>n(A) (5)<br>P(A)(4) = —— = 2/\3 =~ _—_400 2 04<br>n(S) ("?)5 1001<br>**----- End of picture text -----**<br>


- (b) Let B be the event that the committee consists of all women, Then the number of outcomes belonging to Bis 

Thus, by Eq. (1.38), 

**==> picture [142 x 90] intentionally omitted <==**

- 1.34. Consider the switching network shown in Fig, 1-12. It is equally likely that a switch will or will not work. Find the probability that a closed path will exist between terminals a and b. 

**==> picture [147 x 79] intentionally omitted <==**

**----- Start of picture text -----**<br>
|<br>a — 5 |. b<br>Fig. 1-12<br>**----- End of picture text -----**<br>


CHAP. 1] 

PROBABILITY 

23 

Consider a sample space S$ of which a typical outcome is (1, 0, 0, 1), indicating that switches 1 and 4 are closed and switches 2 and 3 are open. The sample space contains 2* = 16 points, and by assumption, they are equally likely (Fig. 1-13). 

Let A;, i= 1, 2, 3, 4 be the event that the switch s; is closed. Let A be the event that there exists a closed path between a and b. Then 

A= A, U (A, 0 Ay) U (Az 0 Ay) 

Applying Eq. (7.30), we have 

P(A) = PLA, v (A, 9 A3) U (AQ 9 Aad] = P(A,) + P(A, 1 As) + P(A, 1 Aa) — PLA, 9 (A, 4 A3)] — PLA, 9 (Az 9 Aa)] — PU(Az 9 Ay) 9 (Ad 9 AQ] + PLA, 1 (Az 1 A3) nN (Az 71 Ay) 

= P(A,) + P(A, A A3) + P(A, 0 AQ) — P(A, A Az 1 A3)— P(A, 9 AQ 7 AQ) — P(A2 A Ay TO Ag) + P(A, A A, 7 Ay 2 Ay) 

Now, for example, the event A, ™ A; contains all elementary events with a 1 in the second and third places. Thus, from Fig. 1-13, we see that n(A,) = 8 n(A, 0 A) =4 n(A, 0 Ay) =4 n(A, 0 A, Aj) =2 n(A, n A, Ay) =2 n(A, 0 A; Ay) = 2 nA, VN A, AZO Ag) = 1 Thus, PA) = ++ — a —w— % te = Hh © 0.688 

**==> picture [193 x 194] intentionally omitted <==**

**----- Start of picture text -----**<br>
0<br>0 - 0000<br>(a) + 0001<br>1 o 0010<br>0 1 - 0011;<br>0 0 0100<br>+ 0101<br>, 1<br>* 1 ° 0110<br>'1<br>' 0111<br>0 2 1900<br>H 0 + 1001<br>i 1 Oo  i010<br>L<br>1 - 1011<br>0 0 1100<br>1 1 1101<br>1 1110<br>Aaa<br>**----- End of picture text -----**<br>


Fig. 1-13 

- 1.35. Consider the experiment of tossing a fair coin repeatedly and counting the number of tosses required until the first head appears. 

   - (a) Find the sample space of the experiment. 

   - (b) Find the probability that the first head appcars on the kth toss. 

24 

PROBABILITY 

(CHAP 1 

- (c) Verify that P(S) = 1. 

- (a) The sample space of this experiment is 

**==> picture [155 x 10] intentionally omitted <==**

where e, is the elementary event that the first head appears on the kth toss. 

- (b) Since a fair coin is tossed, we assume that a head anda tail are equally likely to appear. Then P(H) = P(T) = 4. Let 

   - P(e,) = Dx k=1,2,3,... 

Since there are 2* equally likely ways of tossing a fair coin k times, only one of which consists of (k — 1) tails following a head we observe that 

**==> picture [282 x 67] intentionally omitted <==**

   - (c) Using the power series summation formula, we have 

- 1.36. Consider the experiment of Prob. 1.35. 

   - (a) Find the probability that the first head appears on an even-numbered toss. 

   - (b) Find the probability that the first head appears on an odd-numbered toss. 

   - (a) Let A be the event “the first head appears on an even-numbered toss.” Then, by Eq. (/.36) and using Eq. (1.79) of Prob. 1.35, we have 

**==> picture [271 x 16] intentionally omitted <==**

- (b) Let B be the event “the first head appears on an odd-numbered toss.” Then it is obvious that B = A. Then, by Eq. (/.25), we get 

**==> picture [338 x 57] intentionally omitted <==**

## CONDITIONAL PROBABILITY 

1.37. Show that P(A |B) defined by Eq. (1.39) satisfies the three axions of a probability, that is, 

- (a) P(A|B)>0 

- (b) P(S|B)=1 (c) P(A, U A2|B) = P(A,|B) + P(A2|B) if Ay 0 A.= 2D 

**==> picture [270 x 38] intentionally omitted <==**

By axiom 1, P(A m B) = 0. Thus, 

P(A|B) >90 

CHAP. 1] 

PROBABILITY 

25 

(6) By Eq. (1.5), S ©” B= B. Then _ PIS OB) _ PCB) _ PSB) =a iB)| 

- (c) By definition (1.39), 

P(A, u A,|B)= PAY 42) 9 BI P(B) 

Now by Eqs. (1.8) and (/.11), we have 

(A, U A.)A B=(A, 4 B) U (A, B) and A, © A, = @ implies that (A, 4 B) 4 (A, 4 B) = ©. Thus, by axiom 3 we get PAuA A, A2|B)|B) = —————-P(A, 0 B)+P(B)P(A, 0B) = 54P(A,P(B)AB) P(A,~PIB)7B) = P(A,|B) + P(A,|B) ifA,; NA, =D 

- 1.38. Find P(A |B) if(a) A 0 B= @,(b) Ac B,and(c) Bc A, 

   - (a) IfA4 a B= @, then P(A 4 B) = P(S) = 0. Thus, 

   - MAIA ==eP(AaiaMB)OO ES P(D)RB) ° 

   - (6) IfAcB,thenA \ B=A and p(A|p) = PA0P(B) 8) _ **P** (B)A) 

   - (c) If Bc A,thenA m B= Band p(d|p— 2408) _ PB **)** _ P(B) P(B) 

## 1.39. Show that if P(A |B) > P(A), then P(B|A) > P(B). 

- If P(A[B) =a > P(A), then P(A A B) > P(A)P(B). Thus, 

**==> picture [243 x 21] intentionally omitted <==**

- 1.40. Consider the experiment of throwing the two fair dice of Prob. 1.31 behind you; you are then informed that the sum is not greater than 3. 

   - (a) Find the probability of the event that two faces are the same without the information given. 

   - (b) Find the probability of the same event with the information given. 

   - (a) Let A be the event that two faces are the same. Then from Fig. 1-3 (Prob. 1.5) and by Eq. (/.38), we have 

A={(i,):i=1,2,..., 6 

and 

- _mA)_ 6 _! 

- PAV= 75) 36-6 

26 

PROBABILITY 

[CHAP |! 

(b) Let B be the event that the sum is not greater than 3. Again from Fig. 1-3, we see that B= {(i,i itj< 3} = {(1, 1), (1, 2), (2, D} 

and 

> P(B)(B) = ——n(B) = —3 =—1 n(S) 36 12 

Now A - B is the event that two faces are the same and also that their sum is not greater than 3. Thus, 

Then by definition (1.39), we obtain 

**==> picture [110 x 67] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(AOB=—Ts)0 B) = ————n(AoB) ==  —361<br>P(A|(A |B)B) = ————P(AQB)P(B) = 3%*&43= -1<br>**----- End of picture text -----**<br>


Note that the probability of the event that two faces are the same doubled from § to4 with the information given. 

## Alternative Solution: 

There are 3 elements in B, and 1 of them belongs to A. Thus, the probability of the same event with the information given is 3. 

1.41. Two manufacturing plants produce similar parts. Plant 1 produces 1,000 parts, 100 of which are defective. Plant 2 produces 2,000 parts, 150 of which are defective. A part is selected at random and found to be defective. What is the probability that it came from plant 1? 

Let B be the event that “the part selected is defective,” and let A be the event that “the part selected came from plant 1.” Then A - B is the event that the item selected is defective and came from plant 1. Since a part is selected at random, we assume equally likely events, and using Eq. (1.38), we have 

PUA B) = 3s = a 

Similarly, since there are 3000 parts and 250 of them are defective, we have 

PLB) = $85 = th 

By Eq. (1.39), the probability that the part came from plant | is 

**==> picture [132 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(A| B) = P(ANB)———— = +© ===042<br>P(B) tr 5<br>**----- End of picture text -----**<br>


Alternative Solution: 

There are 250 defective parts, and 100 of these are from plant 1. Thus, the probability that the defective part came from plant 1 is 382 = 0.4. 

- 1.42. A lot of 100 semiconductor chips contains 20 that are defective. Two chips are selected at random, without replacement, from the lot. 

   - (a) What is the probability that the first one selected is defective? 

   - (b} What is the probability that the second one selected is defective given that the first one was defective? 

   - (c} What is the probability that both are defective? 

27 

**==> picture [243 x 11] intentionally omitted <==**

**----- Start of picture text -----**<br>
CHAP. 1] PROBABILITY<br>**----- End of picture text -----**<br>


- (a) Let A denote the event that the first one selected is defective. Then, by Eq. (/.38), 

P(A) = #3, = 0.2 

- (b) Let B denote the event that the second one selected is defective. After the first one selected is defective, there are 99 chips left in the lot with 19 chips that are defective. Thus, the probability that the second one selected is defective given that the first one was defective is 

P(B\A) = 28 = 0.192 

- (c) By Eq. (1.41), the probability that both are defective is 

P(A © B) = P(B| A)P(A) = (33}(0.2) = 0.0384 

- 1.43. A number is selected at random from {1, 2, ..., 100). Given that the number selected is divisible by 2, find the probability that it is divisible by 3 or 5. Let A, = event that the number is divisible by 2 A, = event that the number is divisible by 3 A, = event that the number is divisible by 5 

Then the desired probability is 

**==> picture [426 x 316] intentionally omitted <==**

(1.81) 

## 1.45. 

Two cards are drawn at random from a deck. Find the probability that both are aces. 

Let A be the event that the first card is an ace, and B be the event that the second card is an ace. The desired probability is P(B > A). Since a card is drawn at random, P(A) = +. Now if the first card is an ace, then there will be 3 aces left in the deck of51 cards. Thus P(B| A) = 3. By Eq. (1.41), P(B 0 A) = P(B| A)P(A) = (8X34) = at 

28 

PROBABILITY 

[CHAP 1 

Check: 

By counting technique, we have 

**==> picture [128 x 45] intentionally omitted <==**

**----- Start of picture text -----**<br>
()<br>P(B(BOA A) A)= =oTON2  == G25=(4)(3) ~ 2211<br>2<br>**----- End of picture text -----**<br>


1.46. There are two identical decks of cards, each possessing a distinct symbol so that the cards from each deck can be identified. One deck of cards is laid out in a fixed order, and the other deck is shuffled and the cards laid out one by one on top of the fixed deck. Whenever two cards with the same symbol occur in the same position, we say that a match has occurred. Let the number of cards in the deck be 10. Find the probability of getting a match at the first four positions. 

Let A;, i = 1, 2, 3, 4, be the events that a match occurs at the ith position. The required probability is 

P(A, 0 A, 0 Ay 2 Ag) 

## By Eq. (1.81), 

P(A, 0 A, 0 Ay 0 Ag) = P(A,)P(Az|Ay)P(A3]4, 0 Ay)P(Ag|Ay 9 Aa 0 A3) 

There are 10 cards that can go into position 1, only one of which matches. Thus, P(A,) = 75. P(A2|A;) is the conditional probability of a match at position 2 given a match at position 1. Now there are 9 cards left to go into position 2, only one of which matches. Thus, P(A,|A,) =. In a similar fashion, we obtain P(A3|A, © A2) = $ and P(A4|A, A A, 0 A)= 4. Thus, 

P(A, 0 Az 0 Ay 0 Ag) = (ToXSHENF) = sORT 

## TOTAL PROBABILITY 

- 1.47. Verify Eq. (1.44). 

Since B \ S = B [and using Eq. (1.43)], we have 

**==> picture [299 x 25] intentionally omitted <==**

Now the events B 4 A;,i = 1, 2,..., n, are mutually exclusive, as seen from the Venn diagram of Fig. 1-14. Then by axiom 3 of probability and Eq. (1.41), we obtain 

**==> picture [192 x 18] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(B) = P(B a S) = »y P(B A A) = > P(B| A;)P(A;)<br>i=1 i=t<br>**----- End of picture text -----**<br>


**==> picture [196 x 151] intentionally omitted <==**

**----- Start of picture text -----**<br>
BOA, B<br>Ld<br>22aUW<br>G) Al<br>SSS<br>BOA, BOA, BOA,<br>Fig. 1-14<br>**----- End of picture text -----**<br>


CHAP. 1} 

PROBABILITY 

29 

(1.83) 

1.48. Show that for any events A and B in S, 

P(B) = P(B| A)P(A) + P(B| A)P(A) 

From Eq. (1.64) (Prob. 1.23), we have 

P(B) = P(B nA) + P(B nn A) 

Using Eq. (1.39), we obtain 

## P(B) = P(B| A)P(A) + P(B| A)P(A) 

Note that Eq. (1.83) is the special case of Eq. (1.44). 

- 1.49. Suppose that a laboratory test to detect a certain disease has the following statistics. Let 

A =event that the tested person has the disease 

B = event that the test result is positive 

## It is known that 

P(B| A) = 0.99 and P(B| A) = 0.005 

and 0.1 percent of the population actually has the disease. What is the probability that a person has the disease given that the test result is positive? 

From the given statistics, we have 

P(A) = 0,001 then P(A) = 0.999 

The desired probability is P(A | B). Thus, using Eqs. (1.42) and (1.83), we obtain 

(41 P(B| A)P(A) B) P(B| A)P(A) + P(B| A)P(A) ~_ (0.990.001) - 0.165 (0.99\0.001) + (0.005\0.999) 

Note that in only 16.5 percent of the cases where the tests are positive will the person actually have the disease even though the test is 99 percent effective in detecting the disease when it is, in fact, present. 

- 1.50. A company producing electric relays has three manufacturing plants producing 50, 30, and 20 percent, respectively, of its product. Suppose that the probabilities that a relay manufactured by these plants is defective are 0.02, 0.05, and 0.01, respectively. 

   - (a) Ifa relay is selected at random from the output of the company, what is the probability that it is defective? 

   - (b) Ifa relay selected at random is found to be defective, what is the probability that it was manufactured by plant 2? 

   - (a) Let B be the event that the relay is defective, and let A, be the event that the relay is manufactured by plant i (i = 1, 2, 3), The desired probability is P(B). Using Eq. (1.44), we have 

      - 3 

      - P(B) = } P(B\ Aj)P(A)) i=l 

      - = (0.02\0.5) + (0.05\0.3) + (0.01)(0.2) = 0.027 

30 

PROBABILITY 

{CHAP ! 

(b) The desired probability is P(A,] B). Using Eq. (1.42) and the result from part (a), we obtain P(A,(4218)|B) = —————.P(B|A,)P(A,)P(B) =— —_——(0.05)(0.3)0.027 = 0.996 

- 1.51. Two numbers are chosen at random from among the numbers | to 10 without replacement. Find the probability that the second number chosen is 5. 

Let A,;, i= 1, 2,..., 10 denote the event that the first number chosen is i. Let B be the event that the second number chosen is 5. Then by Eq. (/.44), 

- 10 

- P(B) = y P(B| A,)P(A)) i=1 

Now P(A;) = 75. P(B| A) is the probability that the second number chosen is 5, given that the first is i. If i = 5, then P(B] A) = 0. Ifi # 5, then P(B| A) = 4. Hence, 

10 P(B) = ¥ P(B| A))P(A) = 4X70) = 1 i=1 

- 1.52. Consider the binary communication channel shown in Fig. 1-15. The channel input symbol X may assume the state 0 or the state 1, and, similarly, the channel output symbol Y may assume either the state 0 or the state 1. Because of the channel noise, an input 0 may convert to an output | and vice versa. The channel is characterized by the channel transition probabilities po, Go» Pi» and Qi» defined by Po = P(y1| Xo) and Py = Plyo|X;) Go = P(¥o| Xo) and q, = P(yi 1X1) 

where x, and x, denote the events (X = 0) and (X = 1), respectively, and yg and y, denote the events (Y = 0) and (Y = 1), respectively. Note that pp + qo = 1 = p, + qy. Let P(xo) = 0.5, po = 0.1, and p, = 0.2. 

- (a) Find P(yo) and P(y,). 

- (b) If a0 was observed at the output, what is the probability that a 0 was the input state? 

- (c) Ifa 1 was observed at the output, what is the probability that a 1 was the input state? (d) Calculate the probability of error P,. 

- (a) We note that 

**==> picture [175 x 173] intentionally omitted <==**

**----- Start of picture text -----**<br>
th<br>0 1)<br>Po<br>x Y<br>Py<br>] 1<br>gq<br>Fig. 1-15<br>P(x,) = 1 — P(xo) = 1 — 0.5 = 0.5<br>P(¥o|Xo) = 4o =1—pPo = 1-01 = 0.9<br>Ply, (x) =4, =l—p, =1-02=08<br>**----- End of picture text -----**<br>


31 

## CHAP. 1] 

## PROBABILITY 

Using Eq. (1.44), we obtain 

P(¥o) = P(¥o| Xo)P(%o) + P(¥ol x1)P(x1) = 0.9(0.5) + 0.2(0.5) = 0.55 P(yy) = Plyybxo)P(Xo) + P(yy | x4)P(x) = 0.1(0.5) + 0.8(0.5) = 0.45 

- (b) Using Bayes’ rule (1.42), we have 

- (c) Similarly, 

**==> picture [166 x 67] intentionally omitted <==**

- (d) The probability of error is 

P, = P(Y;|Xo)P(Xo) + P(¥o1 ¥1)P(x,) = 0.10.5) + 0.2(0.5) = 0.15. 

## INDEPENDENT EVENTS 

- 1.53. Let A and B be events in a sample space S. Show that if A and B are independent, then so are (a) A and B, (b) A and B, and (c) A and B. 

   - (a) From Eq. (1.64) (Prob. 1.23), we have 

> P(A)= P(A 0 B) + P(A 2 B) 

Since 4 and B are independent, using Eqs. (/.46) and (1.25), we obtain 

P(A 7 B) = P(A) — P(A 2) B) = P(A) — P(A)P(B) = P(A)[1 ~ P(B)] = P(A)P(B) (1.84) 

Thus, by definition (1.46), A and B are independent. 

- (b) Interchanging A and B in Eq. (1.84), we obtain 

P(B 7 A) = P(B)P(A) 

which indicates that A and B are independent. 

- (c) We have 

P(A 74 B) = P[(A u B)] [Eq. (1.14)] =1—P(Au B) (Eq. (1.25)] =1—P(A)— P(B)+ P(A B) (Eq. (1.29)] = 1 — P(A)— P(B) + P(A)P(B) —_—_[Eq. (1.46)] = 1 — P(A) — P(B)[1 — P(A] = [1 — P(A)][1 — P(B)] = P(A)P(B) (Eq. (/.25)] 

## Hence, 4 and B are independent. 

1.54. Let A and B be events defined in a sample space S. Show that if both P(A) and P(B) are nonzero, then events A and B cannot be both mutually exclusive and independent. 

Let A and B be mutually exclusive events and P(A) #0, P(B) #0. Then P(A -m B) = P(@) =0 but P(A)P(B) # 0. Since 

P(A © B) # P(A)P(B) 

A and B cannot be independent. 

- 1.55. Show that if three events A, B, and C are independent, then A and (B vu C) are independent. 

32 

PROBABILITY 

(CHAP 1 

We have 

**==> picture [222 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
P[AN (BUC) =P[AN BULAN QO]<br>=P(ANB)+P(ANC)—-PANBOC)<br>**----- End of picture text -----**<br>


=P[AN BULAN QO] (Eq. (1.12)] =P(ANB)+P(ANC)—-PANBOC) — [Eq (1.29)] = P(A)P(B) + P(A)P(C) — P(A)P(B)P(C) (Eq. (1.50)] = P(A)P(B) + P(A)P(C) — P(A)P(B 7 C) (Eq. (/.50)] = P(A)[P(B) + P(C) — P(Ba C)] = P(A)P(B UC) [Eaq. (1.29)] 

Thus, A and (B u C) are independent. 

1.56. Consider the experiment of throwing two fair dice (Prob. 1.31). Let A be the event that the sum of[the][dice][is][7,] B be the event that the sum of the dice is 6, and C be the event that the first die is 4. Show that events A and C are independent, but events B and C are not independent. From Fig. 1-3 (Prob. 1.5), we see that 

A= {016,251 Saas S43» S52. Sei} B= {15s Sra 33> Sars Ss} C= {Ca Caz» C43 > baa, Cass bao} and ANC={ba3} BAC = {bax} Now P(A) = 3 =% P(B) = 3% P(C)=% =% and P(A 1 C) = x = P(A)P(C) Thus, events A and C are independent. But P(B.A C) = %& # P(B)P(C) 

Thus, events B and C are not independent. 

- 1.57. In the experiment of throwing two fair dice, let A be the event that the first die is odd, B be the event that the second die is odd, and C be the event that the sum is odd. Show that events A, B, and C are pairwise independent, but A, B, and C are not independent. 

From Fig. 1-3 (Prob. 1.5), we see that 

**==> picture [165 x 24] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(A) = P(B) = P(C) = 38 = $<br>PAN B)=P(ANC)=P(IBAC)=%=4<br>**----- End of picture text -----**<br>


Thus P(A mB) = 4 = P(A)P(B) P(A A C)= 4 = P(A)P(C) P(B A C)= 4 = P(B)P(C) 

which indicates that A, B, and C are pairwise independent. However, since the sum of two odd numbers is even, {A 1 Bn C)= @ and 

P(A BO C)=0# § = P(A)P(B)P(C) 

which shows that A, B, and C are not independent. 

- 1.58. A system consisting ofn separate components is said to be a series system if it functions when all n components function (Fig. 1-16). Assume that the components fail independently and that the probability of failure of component i is p;, i= 1, 2, ..., n. Find the probability that the system functions. 

Fig. 1-16 Series system. 

CHAP. 

1] 

PROBABILITY 

33 

Let A; be the event that component s; functions. Then P(A)= 1 — P(A) = 1 — p; Let A be the event that the system functions. Then, since A;’s are independent, we obtain P(A) = (Ai=] Ai) = i=)[] P(A) = TJi= - p) (1.85) 1.59, A system consisting of n separate components is said to be a parallel system if it functions when at least one of the components functions (Fig. 1-17). Assume that the components fail independently and that the probability of failure of component i is p;, 1 = 1, 2,..., . Find the probability that the system functions. 

Fig. 1-17 Parallel system. 

Let A; be the event that component s; functions. Then 

P(A) = p; 

Let A be the event that the system functions. Then, since A,’s are independent, we obtain 

play = 1 — Pui) = 1 ~ a i=1(\4,) = 1 - i=lTp: (1.86) 

- 1.60. Using Eqs. (1.85) and (1.86), redo Prob. 1.34, 

From Prob. 1.34, p; = 4, i = 1, 2, 3, 4, where p, is the probability of failure of switch s;. Let A be the event that there exists a closed path between a and 5b. Using Eq. (1.86), the probability of failure for the parallel combination of switches 3 and 4 is 

P34 = P3Pa = (32) = 3 

Using Eq. (1.85), the probability of failure for the combination of switches 2, 3, and 4 is 

Pass= | —(1— 3X1 —g=l-3=2 

Again, using Eq. (1.86), we obtain 

P(A)= 1 ~ pyPo3q= 1 — G8)= 1 - =8 

- 1.61. A Bernoulli experiment is a random experiment, the outcome of which can be classified in but one of two mutually exclusive and exhaustive ways, say success or failure. A sequence of Bernoulli trials occurs when a’ Bernoulli experiment is performed several independent times so that the probability of success, say p, remains the same from trial to trial. Now an infinite sequence of Bernoulli trials is performed. Find the probability that (a) at least 1 success occurs in the first x” trials; (b) exactly k successes occur in the first n trials; (c) all trials result in successes. 

   - (a) In order to find the probability of at least | success in the first n trials, it is easier to first compute the probability of the complementary event, that of no successes in the first n trials. Let A; denote the event 

34 

PROBABILITY (CHAP 1 

of a failure on the ith trial. Then the probability of no successes is, by independence, 

P(A, 0 Az °°: 0 A,) = P(A,)P(A2) +++ P(A,) = (1 — py” (1.87) 

- Hence, the probability that at least | success occurs in the first n trials is 1 — (1 — p)". 

- (b) In any particular sequence of the first n outcomes, if k successes occur, where k = 0, 1, 2, ..., n, then n — k failures occur. There are (") such sequences, and each one of these has probability p*(1 — p)"~*. Thus, the probability that exactly k successes occur in the first n trials is given by (Tu — py*. 

- (c) Since A; denotes the event of a success on the ith trial, the probability that all trials resulted in successes in the first n trials is, by independence, 

**==> picture [427 x 117] intentionally omitted <==**

Suppose that A occurs for the first time at the nth trial of the experiment. If A is to have occurred before B, then C must have occurred on the first (n ~ 1) trials. Let D be the event that A occurs before B. Then 

**==> picture [39 x 17] intentionally omitted <==**

**----- Start of picture text -----**<br>
D= (JD,<br>n=1<br>**----- End of picture text -----**<br>


where D,, is the event that C occurs on the first (n — 1) trials and A occurs on the nth trial. Since D,’s are mutually exclusive, we have 

**==> picture [60 x 16] intentionally omitted <==**

Since the trials are independent, we have 

P(D,) = [P(C)]" 1P(A) = rtp 

## Thus, 

**==> picture [399 x 51] intentionally omitted <==**

**----- Start of picture text -----**<br>
Thus, PD) = YP 'p=py k= =P<br>n=1 k=0 l—r p+q<br>°r P(D)(”) == —_“~—_Fa)P(A) + PB) (1.89)1.89<br>**----- End of picture text -----**<br>


## sincep+q+r=l. 

1.63. In a gambling game, craps, a pair of dice is rolled and the outcome of the experiment is the sum of the dice. The player wins on the first roll if the sum is 7 or 11 and loses if the sum is 2, 3, or 12. If the sum is 4, 5, 6, 8, 9, or 10, that number is called the player’s “point.” Once the point is established, the rule is: If the player rolls a 7 before the point, the player loses; but if the point is rolled before a 7, the player wins. Compute the probability of winning in the game of craps. 

Let A, B, and C be the events that the player wins, the player wins on the first roll, and the player gains point, respectively. Then P(A) = P(B) + P(C). Now from Fig. 1-3 (Prob. 1.5), P(B) = P(sum= 7) + Pisum = 11) = %& + 4% =% 

CHAP. 

1} 

PROBABILITY 

35 

Let A, be the event that point of k occurs before 7. Then P(C) = Y P(A,)P(point = k) kEt4, 5.6, 8.9, 10} By Eq. (1.89) (Prob. 1.62), P(A,)(Ay) = ————_—______—}P(sum =P(sumk) + =P(sumk) = 7) (1.90). Again from Fig. 1-3, P(sum = 4) = 3 Pisum = 5) — %& P(sum = 6) — 5 P(sum = 8) =% P(sum = 9) = *& P(sum = 10) = Now by Eq. (1.90), P(As) = 3 P(As) =3 P(Ay) = P(A) = 3y P(A.) = $ P(A,o) = 4 

Using these values, we obtain 

P(A) = P(B) + P(C) = % + 432 = 0.49293 

## Supplementary Problems 

- 1.64. Consider the experiment of selecting items from a group consisting of three items {a, b, c}. 

   - (a) Find the sample space S, of the experiment in which two items are selected without replacement. (b) Find the sample space S$, of the experiment in which two items are selected with replacement. 

   - Ans. (a) S$, = (ab, ac, ba, be, ca, cb} (b) S, = aa, ab, ac, ba, bb, be, ca, cb, cc} 

- 1.65. Let A and B be arbitrary events. Then show that A c Bifand only if A U B= B. Hint: Draw a Venn diagram. 

- 1.66. Let A and B be events in the sample space S. Show that if A < B, then Bc A. Hint: Draw a Venn diagram. 

- 1.67. Verify Eq. (1.13). 

- Hint: Draw a Venn diagram. 

- 1.68. Let A and B be any two events in S. The difference of B and A, denoted by B — A, is defined as B-A=BoOA 

- The symmetric difference of A and B, denoted by A A 8, is defined by AA B=(A— B)uU(B-- A) 

- Show that AA B=(AvU B)n (An B) 

Hint: Draw a Venn diagram. 

36 

PROBABILITY 

[CHAP 1 

- 1.69. Let A and B be any two events in S. Express the following events in terms of A and B. (a) At least one of[the][events][occurs.] 

   - (b) Exactly one of two events occurs. 

   - Ans. (a) AU By(b)AAB 

- 1.70. Let A, B, and C be any three events in S. Express the following events in terms of these events. 

   - (a) Either B or C occurs, but not A. 

   - (b) Exactly one of the events occurs. 

   - (c) Exactly two of the events occur. 

   - Ans. (a2) AN(BUC) (6) {AN(BUC)}U{BN(AUCH}U{C(A vu B)} (c) (ANB) ACLU ANC) BYU (BAO a A} 

- 1.71. A random experiment has sample space S = {a, b, c}. Suppose that P({a, c}) = 0.75 and P({b, c)} = 0.6. Find the probabilities of the elementary events. 

   - Ans. P(a) = 0.4, P(b) = 0.25, P(c) = 0.35 

- 1.72, Show that (a) P(A v B)=1—P(A[B)] (b) P(A © B) > 1 — P(A) — P(B) (c) P(A A B)= P(A v B)— P(A 2+ B) 

   - Hint: (a) Use Eqs. (7.15) and (2.25). 

      - (b) Use Eqs. (1.29), (1.25), and (7.28). (c) See Prob. 1.68 and use axiom 3. 

- 1.73. Let A, B, and C be three events in S. If P(A) = P(B) = 4, P(C)=4, P(A 7 B)=%, P(A C) =f, and P(B oO C)=0, find P(A UV BUC). Ans. 43 

- 1.74. Verify Eq. (1.30). 

Hint: Prove by induction. 

- 1.75. Show that 

   - P(A, 0 A, ++) OA,) 2 P(A\)+ P(A2) + +>+ P(A,)— (1 — DD 

   - Hint: Use induction to generalize Bonferroni's inequality (1.63) (Prob. 1.22). 

- 1.76. In an experiment consisting of 10 throws of a pair of fair dice, find the probability of the event that at least one double 6 occurs. Ans, 0.246 

- 1.77. Show that if P(A) > P(B), then P(A| B) > P(B| A). 

   - Hint: Use Eqs. (1.39) and (1.40), 

- 1.78. An urn contains 8 white balls and 4 red balls. The experiment consists of drawing 2 balls from the urn without replacement. Find the probability that both balls drawn are white. 

Ans. 0.424 

CHAP. 

1) 

PROBABILITY 

37 

- 1.79. There are 100 patients in a hospital with a certain disease. Of these, 10 are selected to undergo a drug treatment that increases the percentage cured rate from 50 percent to 75 percent. What is the probability that the patient received a drug treatment if the patient is known to be cured? 

Ans. 0.143 

- 1.80. Two boys and two girls enter a music hall and take four seats at random in a row. What is the probability that the girls take the two end seats? 

   - Ans, } 

- 1.81. Let A and B be two independent events in S. It is known that P(A 4 B) = 0.16 and P(A u B) = 0.64, Find P(A) and P(B). 

   - Ans. P(A) = P(B) =0.4 

- 1.82. The relay network shown in Fig. 1-18 operates if and only if there is a closed path of relays from left to right. Assume that relays fail independently and that the probability of failure of each relay is as shown. What is the probability that the relay network operates? 

Ans, 0.865 

**==> picture [33 x 10] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fig. 1-18<br>**----- End of picture text -----**<br>


## Random Variables 

## 2.1 INTRODUCTION 

In this chapter, the concept of a random variable is introduced. The main purpose of using a random variable is so that we can define certain probability functions that make it both convenient and easy to compute the probabilities of various events. 

## 2.2 RANDOM VARIABLES 

- A. Definitions: 

Consider a random experiment with sample space S. A random variable X(€) is a single-valued real function that assigns a real number called the value of X(0) to each sample point ¢ of S. Often, we use a single letter X for this function in place of X(¢) and use r.v. to denote the random variable, Note that the terminology used here is traditional. Clearly a random variable is not a variable at all in the usual sense, and it is a function. 

The sample space S is termed the domain of the r.v. X, and the collection of all numbers [values of X()] is termed the range of the r.v. X. Thus the range of X is a certain subset of the set of all real numbers (Fig. 2-1). 

**==> picture [417 x 130] intentionally omitted <==**

**----- Start of picture text -----**<br>
Note that two or more different sample points might give the same value of X(¢), but two differ-<br>ent numbers in the range cannot be assigned to the same sample point.<br>TN<br>X(%) R<br>Fig. 2-1 Random variable X as a function.<br>**----- End of picture text -----**<br>


EXAMPLE 2.1 [n the experiment of tossing a coin once (Example 1.1), we might define the r.v. X as (Fig. 2-2) X(H) =1 X(T) =0 

Note that we could also define another r.v., say Y or Z, with 

Y(H) =0, Y(T)=1 or Z(H) =0, Z(T)=0 

## B. Events Defined by Random Variables: 

**==> picture [400 x 29] intentionally omitted <==**

**==> picture [316 x 29] intentionally omitted <==**

**==> picture [285 x 26] intentionally omitted <==**

38 

CHAP. 2] 

RANDOM VARIABLES 

39 

Fig. 2-2. One random variable associated with coin tossing. 

These events have probabilities that are denoted by 

P(X = x) = P{E: X(Q) = x} P(X <x) = P{E: X(Q) < x} P(X > x) = P{l: X(Q) > x} P(x, < X < x2) = P{E: x, < X(Q) < x3} 

**==> picture [17 x 17] intentionally omitted <==**

EXAMPLE 2.2 In the experiment of tossing a fair coin three times (Prob. 1.1), the sample space S, consists of eight equally likely sample points S,; = {HHH, ..., TTT}. If X is the r.v. giving the number of heads obtained, find (a) P(X = 2);(b) P(X < 2). 

(a) Let AS, be the event defined by X = 2. Then, from Prob. 1.1, we have 

A=(X = 2)= {f: X(Q = 2} = {HHT, HTH, THH} 

Since the sample points are equally likely, we have 

P(X = 2) = P(A) =# 

(b) Let Bc S, be the event defined by X < 2. Then 

B=(X <2) = {¢: X(Q < 2} = (HTT, THT, TTH, TTT} and P(X <2)= P(B) =} =34 

## 2.3. DISTRIBUTION FUNCTIONS 

## A. Definition: 

The distribution function [or cumulative distribution function (cdf)] of X is the function defined by 

F(x) = P(X < x) -wD<x<@ (2.4) 

Most of the information about a random experiment described by the r.v. X is determined by the behavior of Fy(x). 

## B. Properties of F(x): 

Several properties of F y(x) follow directly from its definition (2.4). 

1. O< F(x) <1 (2.5) 2. Fy(x,) < Fx(x2) ifx, <x, (2.6) 3. lim Fy(x) = Fy(co) = 1 (2.7) 4. lim Fy(x) = Fy(—«) =0 (2.8) 5. lim Fy(x)= Fpa*)=Fya) at = lima+e (2.9) x7at O<e70 

40 

RANDOM VARIABLES 

[CHAP 2 

Property 1 follows because F,(x) is a probability. Property 2 shows that F(x) is a nondecreasing function (Prob, 2.5), Properties 3 and 4 follow from Eqs. (1.22) and (1.26): 

lim P(X < x) = P(X < 0) = P(S) = 1 

lim P(X <x) =P(X < —)= P(@) =0 

Property 5 indicates that F(x) is continuous on the right. This is the consequence of the definition (2.4). 

Table 2.1 

||-1<br>i)<br>0|
|---|---|
||0<br>(TTT)<br>3|
||1<br>(TTT, TTH, THT, HTT}<br>4—4|
||2<br>{TTT, TTH, THT, HTT, HHT, HTH, THH}<br>4|
||3<br>S<br>1|
||4<br>S<br>1|
|EXAMPLE 2.3|Consider the r.v. X defined in Example 2.2. Find and sketch the cdf Fy(x) ofX.|
|Table 2.1|gives Fy(x) = P(X < x) for<br>x = —1, 0, 1, 2, 3, 4. Since the value ofX must be an integer, the value of|
|F(x) for noninteger values of x must be the same as the value of Fy(x) for the nearest smaller integer value of x.||
|The F(x) is sketched in Fig. 2-3. Note that Fy(x) hasjumps at x = 0, 1, 2, 3, and that at each jump the upper value||
|isthecorrectvalueforFy(x).||



**==> picture [277 x 140] intentionally omitted <==**

**----- Start of picture text -----**<br>
F(x)<br>j O———-. +]?<br>'<br>;<br>1<br>4 '<br>“| 0 \ 2 3 4 x<br>**----- End of picture text -----**<br>


Fig. 2-3 

## C. Determination of Probabilities from the Distribution Function: 

From definition (2.4), we can compute other probabilities, such as P(a < X <b), P(X > a), and P(X < b) (Prob. 2.6): 

**==> picture [304 x 51] intentionally omitted <==**

CHAP. 2] 

RANDOM VARIABLES 

41 

## 2.4 DISCRETE RANDOM VARIABLES AND PROBABILITY MASS FUNCTIONS 

## A. Definition: 

Let X be ar.v. with cdf Fy(x). If Fy(x) changes values only in jumps (at most a countable number of them) and is constant between jumps—that is, Fy(x) is a staircase function (see Fig. 2-3}— then X is called a discrete random variable. Alternatively, X is a discrete r.v. only if its range contains a finite or countably infinite number of points. The r.v. X in Example 2.3 is an example of a discrete rv. 

## B. Probability Mass Functions: 

Suppose that the jumps in F(x) of a discrete r.v. X occur at the points x,, x,, ..., where the sequence may be either finite or countably infinite, and we assume x, < x; ifi <j. Then Fy(x;) — Fy(x;-,) = P(X < x) — P(X < x;-,) = P(X = x;) (2.13) Let Px(x) = P(X =x) (2.14) 

The function p,(x) is called the probability mass function (pmf) of the discrete r.v. X. 

## Properties ofp(x): 

1. O< pylx,)< 1 k=1,2,... (2.15) 2. px(x) =0 ifx #x, (k = 1, 2,...) (2.16) 3. DY px(x,) = 1 (2.17) k The cdfF y(x) ofa discrete r.v. X can be obtained by F x(x) = P(X <x) = YD) pxlx,) (2.18) XkSX 

## 2.55 CONTINUOUS RANDOM VARIABLES AND PROBABILITY DENSITY FUNCTIONS 

## A. Definition: 

Let X be a r.v. with cdf Fy(x). If Fy(x) is continuous and also has a derivative dF y(x)/dx which exists everywhere except at possibly a finite number of points and is piecewise continuous, then X is called a continuous random variable. Alternatively, X is a continuous r.v. only if its range contains an interval (either finite or infinite) of real numbers. Thus, if X is a continuous r.v., then (Prob. 2.18) 

P(X =x)=0 (2.19) 

Note that this is an example of an event with probability 0 that is not necessarily the impossible event D. 

In most applications, the r.v. is either discrete or continuous. But if the cdf Fy(x) of a rv. X possesses features of both discrete and continuous r.v.’s, then the r.v. X is called the mixed r.v. (Prob. 2.10). 

## B. Probability Density Functions: 

## Let 

**==> picture [240 x 21] intentionally omitted <==**

The function f,(x) is called the probability density function (pdf) of the continuous r.v. X. 

42 

RANDOM VARIABLES 

[CHAP 2 

Properties off,{x): 

1. f(x) 20 (2.21) 2. | Sx(x) dx =1 (2.22) 3. f(x) is piecewise continuous. 4. Pia<X<bj= [ bSxlx) dx (2.23) The cdf F(x) ofa continuous r.v. X can be obtained by F(x) = P(X < x)= { fxl€) dé (2.24) By Eq. (2.19), if X is a continuous r.v., then Pa<X <b)=P(a< X <b)=P(a<s X <b) = Pla< X <b) = | bSxl) dx = Fy(b) — F(a) (2.25) 

## 2.6 MEAN AND VARIANCE 

## A. Mean: 

The mean (or expected value) of a r.v. X, denoted by py or E(X), is defined by 

SY xy PxlX;) X: discrete by = E(X) = 4 4, (2.26) i xfy(x) dx X: continuous 

## B. Moment: 

The nth moment of ar.v. X is defined by 

**==> picture [293 x 44] intentionally omitted <==**

**----- Start of picture text -----**<br>
Y xX,"Px(X) X: discrete<br>E(X")=4 4. (2.27)<br>| x"f(x) dx X: continuous<br>**----- End of picture text -----**<br>


Note that the mean of X is the first moment of X. 

## C. Variance: 

**==> picture [400 x 29] intentionally omitted <==**

## Thus, 

**==> picture [303 x 37] intentionally omitted <==**

CHAP. 2] 

RANDOM VARIABLES 

43 

Note from definition (2.28) that 

Var(X) > 0 (2.30) 

The standard deviation ofa r.v. X, denoted by c,, is the positive square root of Var(X). Expanding the right-hand side of Eq. (2.28), we can obtain the following relation: 

Var(X) = E(X’) — [E(X)]? (2.31) 

which is a useful formula for determining the variance. 

## 2.7 SOME SPECIAL DISTRIBUTIONS 

In this section we present some important special distributions. 

## A. Bernoulli Distribution: 

Ary, X is called a Bernoulli r.v. with parameter p if its pmfis given by 

**==> picture [300 x 74] intentionally omitted <==**

**----- Start of picture text -----**<br>
px(k) = P(X = k) = pI — p)'~* k=0, 1 (2.32)<br>the cdf F ,(x) ,(x) of the the Bernoulli r.v. X is given by<br>0 x <0<br>Fy(x)= 4l—p O0<x<1 (2.33)<br>1 x>1<br>**----- End of picture text -----**<br>


where 0 < p < 1. By Eq. (2.18), the cdf F ,(x) ,(x) of the the Bernoulli r.v. X is given by 

Figure 2-4 illustrates a Bernoulli distribution. 

**==> picture [395 x 133] intentionally omitted <==**

**----- Start of picture text -----**<br>
Pyhat Fytx)<br>| L-------»<br>—_.-__.l=p ee |i l-p dae cmabneremceEi. g<br>0 | x 0 1 1<br>(a (by<br>Fig. 2-4 Bernoulli distribution.<br>**----- End of picture text -----**<br>


The mean and variance ofthe Bernoulli r.v. X are 

**==> picture [259 x 23] intentionally omitted <==**

A Bernoulli r.v. X is associated with some experiment where an outcome can be classified as either a “success” or a “failure,” and the probability of a success is p and the probability of a failure is 1 — p. Such experiments are often called Bernoulli trials (Prob. 1.61). 

44 

RANDOM VARIABLES 

[CHAP 2 

## B. Binomial Distribution: 

**==> picture [398 x 40] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ar.v. X is called a binomial r.v. with parameters (n, p) if its pmfis given by<br> k=O,.n (2.36)<br>pxlk) = P(X = k) = (7) py [*®]<br>**----- End of picture text -----**<br>


> where0 < p < 1] and 

**==> picture [415 x 273] intentionally omitted <==**

**----- Start of picture text -----**<br>
n\ ni<br>k} ki(n — ky!<br>which is known as the binomial coefficient. The corresponding cdf of X is<br>Fine k-O> Qt — pyrnk n<x<n+] (2.37)<br>Figure 2-5 illustrates the binomial distribution for n = 6 and p = 0.6.<br>Fan<br>pars 1.0 0.9533 ~—<br>!<br>ba 0% 0.76673<br>9.4 0.2768 0.3110 6 :<br>uassT ot<br>———<br>9.2 0.1866 as !<br>0.1382 ‘<br>0.1 0.2 v.12<br>0.0369 O.URG7 0.051 |<br>0.0041 Yo. -L. wees t . OOH | -—-L_--. 1 -- ~L. ~-L ds<br>0 i 2 4 a S$ if) c 0 | 2 a} 4 § 4 ig<br>(0) (»)<br>Fig. 2-5 Binomial distribution with n = 6, p = 0.6.<br>**----- End of picture text -----**<br>


The mean and variance of the binomial r.v. X are (Prob. 2.28) 

**==> picture [260 x 23] intentionally omitted <==**

A binomial r.v. X is associated with some experiments in which n independent Bernoulli trials are performed and X represents the number of successes that occur in the n trials. Note that a Bernoulli rv. is just a binomial r.v. with paramcters (1, p). 

## C. Poisson Distribution: 

Av. X is called a Poisson r.v. with parameter 2 (>0) ifits pmf is given by 

**==> picture [295 x 71] intentionally omitted <==**

The corresponding cdf of X is 

Figure 2-6 illustrates the Poisson distribution for A = 3. 

CHAP. 2] 

RANDOM VARIABLES 

45 

**==> picture [385 x 192] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fylxy<br>10 0.988 0.996)<br>0.916~~<br>oe—<br>0.8182 |<br>0.8 -_<br>Pha)<br>0.63721<br>0.3 0.6 '<br>0.2240 0.2240 94222<br>0.2 0.4 -—<br>0.1494 0.1680<br>ol 0.1008 oat Mig<br>0.0498 0.0504 \<br>, 8.0216 G08) 0.049%<br>19) l 2 3 4 5 6 7 K x 0 I 2 3 4 5 6 7 x x<br>(a) (b)<br>Fig. 2-6 Poisson distribution with A = 3.<br>**----- End of picture text -----**<br>


The mean and variance of the Poisson r.v. X are (Prob. 2.29) 

by = E(X)=A (2.42) oy? = Var(X) =A (2.43) 

The Poisson r.v. has a tremendous range of applications in diverse areas because it may be used as an approximation for a binomial r.v. with parameters (n, p) when n is large and p is small enough so that np is ofamoderate size (Prob. 2.40). 

Some examples of Poisson r.v.’s include 

1. The number of telephone calls arriving at a switching center during various intervals of time 

2. The number of misprints on a page ofa book 

3. The number of customers entering a bank during various intervals of time 

- D. Uniform Distribution: 

A tr.v. X is called a uniform r.v. over (a, b) if its pdf is given by 

The corresponding cdf of X is 

**==> picture [270 x 108] intentionally omitted <==**

**----- Start of picture text -----**<br>
! <x<b<br>Ix) = ——\b —a a<x (2.44)<br>0 otherwise<br>0 x<a<br>Fy(xya tn" a excd (2.45)<br>b-a<br>! x>b<br>**----- End of picture text -----**<br>


Figure 2-7 illustrates a uniform distribution. 

The mean and variance of the uniform r.v. X are (Prob. 2.31) 

**==> picture [258 x 49] intentionally omitted <==**

46 

RANDOM VARIABLES 

[CHAP 2 

**==> picture [348 x 132] intentionally omitted <==**

**----- Start of picture text -----**<br>
Syl) Fyn)<br>|<br>1<br>0 a b v ‘) a b x<br>(a) (b)<br>Fig. 2-7 Uniform distribution over (a, b).<br>**----- End of picture text -----**<br>


A uniform r.v, X is often used where we have no prior knowledge of the actual pdf and all continuous values in some range seem equally likely (Prob. 2.69). 

## E. Exponential Distribution: 

Ar.v. X is called an exponential r.v. with parameter A (>0) if its pdf is given by 

**==> picture [418 x 72] intentionally omitted <==**

which is sketched in Fig. 2-8(5). 

**==> picture [365 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
ful) Fe)<br>x | We ------------------------22255 - -<br>Wwe<br>bee AS<br>0 y 0} v<br>(a) (b)<br>Fig. 2-8 Exponential distribution.<br>**----- End of picture text -----**<br>


The mean and variance of the exponential r.v. X are (Prob. 2.32) 

**==> picture [248 x 48] intentionally omitted <==**

The most interesting property of the exponential distribution is its “memoryless” property. By this we mean that if the lifetime of an item is exponentially distributed, then an item which has been in use for some hours is as good as a new item with regard to the amount of time remaining until the item fails. The exponential distribution is the only distribution which possesses this property (Prob. 2.53). 

CHAP. 2] 

RANDOM VARIABLES 

47 

## F. Normal (or Gaussian) Distribution: 

A r.v. X is called a normal (or gaussian) r.v. if its pdfis given by 

**==> picture [417 x 76] intentionally omitted <==**

This integral cannot be evaluated in a closed form and must be evaluated numerically. It is convenient to use the function ®(z), defined as 

**==> picture [261 x 75] intentionally omitted <==**

to help us to evaluate the value of F(x). Then Eq. (2.53) can be written as 

## Note that 

O(—z) = 1 — Dz) 

**==> picture [22 x 10] intentionally omitted <==**

The function ®(z) is tabulated in Table A (Appendix A). Figure 2-9 illustrates a normal distribution. 

**==> picture [353 x 129] intentionally omitted <==**

**----- Start of picture text -----**<br>
fle) Fyn<br>|<br>a<br>\2no<br>0.8 Fe-------<br>0 u r 0 u \<br>{a) (pb)<br>**----- End of picture text -----**<br>


Fig. 2-9 Normal distribution. 

The mean and variance of the normal r.v. X are (Prob. 2.33) 

**==> picture [248 x 24] intentionally omitted <==**

We shall use the notation N(y; a7) to denote that X is norma) with mean p and variance o?. A normal r.v. Z with zero mean and unit variance—that is, Z = N(0; 1}—is called a standard normal tr.v. Note that the cdf of the standard normal r.v. is given by Eq. (2.54). The normal r.v. is probably the most important type of continuous r.v. It has played a significant role in the study of random phenomena in nature. Many naturally occurring random phenomena are approximately normal. Another reason for the importance of the normal r.v. is a remarkable theorem called the central limit theorem. This theorem states that the sum of a large number of independent r.v.’s, under certain conditions, can be approximated by a normal r.v. (see Sec. 4.8C). 

48 

RANDOM VARIABLES 

[CHAP 2 

2.8 CONDITIONAL DISTRIBUTIONS 

**==> picture [417 x 89] intentionally omitted <==**

The conditional cdf Fy(x|B) has the same properties as F,(x). (See Prob. 1.37 and Sec. 2.3.) In particular, 

**==> picture [418 x 121] intentionally omitted <==**

## Solved Problems 

## RANDOM VARIABLES 

- 2.1. Consider the experiment of throwing a fair die. Let X be the r.v. which assigns 1 if the number that appears is even and 0 if the number that appears is odd. 

   - (a) What is the range of X? 

   - (b) Find P(X = 1) and P(X = 0). The sample space § on which X is defined consists of 6 points which are equally likely: S = (1, 2,3, 4, 5, 6} 

   - (a) The range of X is Ry = {0, 1}. 

   - (b) (X = 1) = {2, 4, 6}. Thus, P(X = 1) = 2 = 4. Similarly, (X = 0) = {1, 3, 5}, and P(X = 0) = 4. 

- 2.2, Consider the experiment of tossing a coin three times (Prob. 1.1). Let X be the r.v. giving the number of heads obtained. We assume that the tosses are independent and the probability of a head is p. 

   - (a) What is the range of X? 

   - (b) Find the probabilities P(X = 0), P(X = 1), P(X = 2), and P(X = 3). The sample space S on which X is defined consists of eight sample points (Prob. 1.1): 

S = {HHH, HHT, .... TTT} 

- {a} The range ofX is Ry = {0, 1, 2, 3}. 

CHAP. 2] RANDOM VARIABLES 

49 

(b) If P(H) = p, then P(T) = | — p. Since the tosses are independent, we have P(X = 0) = P[{TTT}] =(1 — p) P(X = 1)= P[{HTT}] + P[{THT}] + P[{TTH}] = 30 — p)*p P(X = 2) = P[{HHT}] + P[{HTH}] + P[{THH}] = 3(1 — p)p? P(X = 3) = P[{HHH}] = p> 

- 2.3. An information source generates symbols at random froma four-letter alphabet {a, b, c, d} with probabilities P(a) = 4, P(b) = 4, and P(c) = P(d) = 4. A coding scheme encodes these symbols into binary codes as follows: 

a0 b10 c 110 d 111 

Let X be the r.v. denoting the length of the code, that is, the number of binary symbols (bits). 

   - (a) What is the range of X? 

   - (b) Assuming that the generations of symbols are independent, find the probabilities P(X = 1), P(X = 2), P(X = 3), and P(X > 3). 

   - (a) The range ofX is Ry = {1,2, 3}. 

   - (b) P(X = 1) = P[{a}] = Pla) = 3 P(X = 2) = P[{b}] = Pb) = 5 P(X = 3) = Pl{c, d}] = P(c) + P(d) =4 P(X > 3) = P(@) =0 

- 2.4. Consider the experiment of throwing a dart onto a circular plate with unit radius. Let X be the r.v. representing the distance of the point where the dart lands from the origin of the plate. Assume that the dart always lands on the plate and that the dart is equally likely to land anywhere on the plate. 

   - (a) What is the range of X? 

   - (b) Find (i) P(X < a) and (ii) Pia < X <b), wherea<b< 1. 

   - (a) The range ofX is Ry = {x:0< x < |}. 

   - (b) (i) (X <a) denotes that the point is inside the circle of radius a. Since the dart is equally likely to fall anywhere on the plate, we have (Fig. 2-10) 

         - P(X <a)= iea 2 =a’ 

         - that the point is inside the annular 2-10, we have 

         - Pla <X <b) = pg?2 2 al 

      - (it) {a < X <b) denotes the event that the point is inside the annular ring with inner radius a and outer radius b. Thus, from Fig. 2-10, we have 

## DISTRIBUTION FUNCTION 

2.5. Verify Eq. (2.6). 

Let x, <x,. Then (X < x,) is a subset of (¥ < x,); that is, (X < x,)<(X < x,). Then, by Eq. (/.27), we have 

P(X <x)<S P(X <x) or FF (X4) S Fx(X2) 

50 

RANDOM VARIABLES 

(CHAP 2 

**==> picture [92 x 106] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ko<br>Z<br>(UK<br>NSB<br>ee<br>**----- End of picture text -----**<br>


Fig. 2-10 

2.6. Verify (a) Eq. (2.10); (b) Eq. (2.11); (c) Eq. (2.12). (a) Since(X < b)=(X<a) Ula < X < b)and(X<a) n(a< X <b) = G, we have P(X < b)=P(X <a)+ Pla< X <b) or F y(b) = Fy(a)+ Pla< X <b) Thus, Pla < X <b) = Fy(b) — Fyfa) (b) Since (X < a) U(X > a) = Sand (X <a) (X >a) = G, we have P(X <a) + P(X > a) = P(S)=) Thus, P(X > a)=1-— P(X < a)= 1 — Fyfa) 

{c) Now P(X <b) = P[lim X <b —-—e} =I)im P(X <b — 6) r—0 £0 r>0 a) = lim Fy(b — e) = Fy(b7) +0 £20 

2.7. Show that 

(a) Plas X <b) = P(X =a) + Fy(b) — Fyla) (b) Pla< X < b) = Fy(b) — Fy(a) — P(X = db) (c) Plas X <b) = P(X =a) + Fy(b) — Fyla) — P(X = 5) (a) Using Eqs. (1.23) and (2.10). we have 

(2.64) 

(2.65) (2.66) 

PlasX <b)= P[(X =a) Ula<X < by} = P(X =a)+ Pla< X <b) = P(X =a) + Fy(b) — Fla) 

(b) We have 

> Pla<X <b)= Pita < X <b) U(X =))] = Pla< X <b) + P(X =b) 

CHAP. 

2] 

RANDOM VARIABLES 

51 

- Again using Eq. (2./0), we obtain Pia< X <b)=Pla<X <b)— P(X =b) = F,(b) — Fyia) — P(X = b) 

- (c) Similarly, Plas X <b)=Pla<s X <b) U(X =5)] = Pia< X < b) + P(X = b) 

Using Eq. (2.64), we obtain 

## Plas X <b)=Pla<X < b)— P(X =b) = P(X =a) + Fy{b) — Fy(a) — P(X = b) 

- 2.8. Let X be the r.v. defined in Prob. 2.3. 

   - (a) Sketch the cdf F(x) of X and specify the type of X. 

   - (b) Find (i) P(X < 1), (tt) P(1 < X < 2), (iii) P(X > 1), and (iv) P(1 < X < 2). 

   - (a) From the result of Prob. 2.3 and Eq. (2./8), we have 

- 0 x<1 

- 1 x23 

which is sketched in Fig. 2-11. The r.v. X is a discrete rv. 

- (b) (i) We see that 

## P(X < 1) = Fy(1) = 3 

- (ii) By Eq. (2.10), 

   - PUL < X <2)= F,(2)—F,(I)=3-4=4 

- (iii) By Eq. (2.11), 

   - P(X >I)=1-F,(I=1-34=3 

- (iv) By Eq. (2.64), 

- P(IL< X <2) = P(X =1)+ F,x2)- Fy()=$+32-43=3 

**==> picture [220 x 104] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fyn<br>( —_—_——_——_—_—_.<br>-———!<br>0 t 2 3 RY<br>Fig. 2-11<br>**----- End of picture text -----**<br>


2.9. - Sketch the cdf Fy(x) of the r.v. X defined in Prob. 2.4 and specify the type of X. From the result of Prob. 2.4, we have 

**==> picture [270 x 54] intentionally omitted <==**

**----- Start of picture text -----**<br>
= P(X <x) = 4x? O<x<l<br>Fy(x) ;] x1<x <0<br>which is sketched in Fig. 2-12. The r.v. X is a continuous r.v.<br>**----- End of picture text -----**<br>


52 

RANDOM VARIABLES 

(CHAP 2 

2.10. Consider the function given by 

**==> picture [169 x 208] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fy)<br>0 H x<br>Fig. 2-12<br>0 x<0<br>F(x) =4x+4 O<x<}<br>1 x24<br>**----- End of picture text -----**<br>


- (a) Sketch F(x) and show that F(x) has the properties of a cdf discussed in Sec. 2.3B, (b) If X is the r.v. whose cdf is given by F(x), find (i) P(X < 4), (ii) P(O < X < 4), (iii) P(X = 0), and (iv) PO < X < 4). 

- (c) Specify the type of X. 

- (a) The function F(x) is sketched in Fig. 2-3. From Fig. 2-13, we see that 0 < F(x) < | and F(x) is a nondecreasing function, F(— 00) = 0, F(oo) = |, F(0) = 4, and F(x) is continuous on the right. Thus, F(x) satisfies all the properties [Eqs. (2.5) to (2.9] required of a cdf. 

- (b) (i) We have 

PX Sa)=FG)=5+4=3 

- (ii) By Eq. (2.10), 

PO <X <3)=F()-~FO=3-$=4 

**==> picture [318 x 221] intentionally omitted <==**

**----- Start of picture text -----**<br>
(iii) By Eq. (2.12),<br>P(X = 0) = P(X <0)— P(X <0) = F(0)— FCO") = 4-0 = 4<br>(iv) By Eq. (2.64),<br>POO < X <4)= P(X =0) + FA) — FO) = 443-4 =3<br>Ther.v. X is a mixed rv.<br>Fx)<br>!<br>ie<br>a t ) x<br>Fig. 2-13<br>**----- End of picture text -----**<br>


- (c) Ther.v. X is a mixed rv. 

CHAP. 2] 

RANDOM VARIABLES 

53 

2.11. Find the values of constants a and b such that 

F(x)) = 1 —ae~*? x>0~ ‘0 x <0 is a valid cdf. To satisfy property | of F,(x) [0 < Fy(x) < 1], we must have 0 < a < | and b > 0. Since b > 0, property 3 of Fy{x) [Fy(oo) = 1] is satisfied. It is seen that property 4 of Fy(x)} [F,(~— 0) = 0} is also satisfied. For 0 <a <1 and b> 0, F(x) is sketched in Fig. 2-14. From Fig. 2-14, we see that F(x) is a nondecreasing function and continuous on the right, and properties 2 and 5 of J’,(x) are satisfied. Hence, we conclude that F(x) given is a valid cdf if0 < a < | and b > 0. Note that if a = 0, then the r.v. X is a discrete r.v.; if a = 1, then X is a continuous r.v.; and if0 <a < 1, then X is a mixed rv. 

**==> picture [156 x 118] intentionally omitted <==**

**----- Start of picture text -----**<br>
Pyar)<br>lea<br>\ |<br>0 v<br>Fig. 2-14<br>**----- End of picture text -----**<br>


## DISCRETE RANDOM VARIABLES AND PMF’S 

- 2.12. Suppose a discrete r.v. X has the following pmfs: 

px(1) = 3 Px(2) = 4 px(3) = px4) = 3 (a) Find and sketch the cdf F(x) of the r.v. X. 

- (b) Find (i) P(X < 1), (it) PO < X < 3), (ill) POL < X < 3). 

- (a) By Eq. (2.18), we obtain 

0 x<l 4 1<x<2 F dx) = P(X <x) = 73 2<x<3 % 3<x<4 1 x>4 

which is sketched in Fig, 2-15. 

- (b) (i) By Eq. (2.12), we see that 

P(X <1)=F,(17}=0 

- (ii) By Eq. (2.10), 

- P< X <3)=F,3)—F)=%-F=3 

(iii) By Eq. (2.64), PU<X <3)=P(X=1)+ Fx3)-F,(=4+ 9-4 =F 

54 

RANDOM VARIABLES 

[CHAP 2 

**==> picture [147 x 110] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fytxy<br>j —<br>o———<br>° t<br>Q 1 2 3 4 x<br>Fig, 2-15<br>**----- End of picture text -----**<br>


- 2.13. (a) Verify that the function p(x) defined by 

**==> picture [130 x 23] intentionally omitted <==**

is a pmf of a discrete r.v. X. 

- (b) Find (i) P(X = 2), (ii) P(X < 2), (iii) P(X = 1). 

- (a) Ttis clear that 0 < p(x) < J and 

- Leonieo 3 2G)efi naan3 1 

Thus, p(x) satisfies all properties of the pmf [Eqs. (2.15) to (2.17)] of a discrete r.v. X. 

- (b) (i) By definition (2.14), 

P(X = 2) = (2) = 4(4) = & 

- (ii) By Eq. (2.18), 

**==> picture [149 x 23] intentionally omitted <==**

- (iii) By Eq. (1.25), 

> P(X >1)=1-—P(X=0 =1-p0)=1-— f=} 

2.14. Consider the experiment of tossing an honest coin repeatedly (Prob. 1.35), Let the r.v. X denote the number of tosses required until the first head appears. 

- (a) Find and sketch the pmf p,{x) and the cdf F,(x) of X. 

- (b) Find (i) P< X < 4), (ii) P(X > 4). 

- (a) From the result of Prob. 1.35, the pmf ofX is given by 

Px(x) = pxlk) = P(X =k) = (3h kk =1,2,... 

Then by Eq. (2.18), 

or 

**==> picture [145 x 96] intentionally omitted <==**

CHAP. 2] 

RANDOM VARIABLES 

55 

These functions are sketched in Fig. 2-16. 

**==> picture [394 x 195] intentionally omitted <==**

**----- Start of picture text -----**<br>
(b) (i) By Eq. (2.10),<br>PIL<X <4)=F,(4)—F(I=R-F=%<br>(ii) By Eq. (1.25),<br>P(X > 4)=1-P(X<4) =1-F (4 =1-B=a%<br>Py) Fa)<br>i} ) oe——-<br>L<br>'<br>;<br>0i 2 3 4 a 0 1 2 3 4 Ay<br>Fig. 2-16<br>**----- End of picture text -----**<br>


- 2.15. Consider a sequence of Bernoulli trials with probability p of success. This sequence is observed until the first success occurs. Let the r.v. X denote the trial number on which this first success occurs. Then the pmf of X is given by 

Px(x) = P(X =x) =(1 — p)*~'p x=1,2,... (2.67) 

because there must be x — 1 failures before the first success occurs on trial x. The r.v. X defined by Eq. (2.67) is called a geometric r.v. with parameter p. 

- (a) Show that px(x) given by Eq. (2.67) satisfies Eq. (2.17). 

- (b) Find the cdf Fy(x) of X. 

- (a) Recall that for a geometric series, the sum is given by 

**==> picture [380 x 156] intentionally omitted <==**

Thus, 

   - (b) Using Eq. (2.68), we obtain 

- 2.16. Let X be a binomial r.v. with parameters (n, p). 

   - (a) Show that p,(x) given by Eq. (2.36) satisfies Eq. (2.17). 

56 

RANDOM VARIABLES 

(CHAP 2 

- (b) Find P(X > l)ifn =6andp=0.1. 

- (a) Recall! that the binomial expansion formula ts given by 

**==> picture [237 x 23] intentionally omitted <==**

Thus, by Eq. (2.36), 

**==> picture [309 x 87] intentionally omitted <==**

- 2.17. Let X be a Poisson r.v. with parameter A. 

   - (a) Show that p,(x) given by Eq. (2.40) satisfies Eq. (2.17). 

   - (b) Find P(X > 2) with 2 = 4. 

   - (a) By Eq, (2.40), 

   - (b) With A = 4, we have 

**==> picture [125 x 66] intentionally omitted <==**

2 and P(X < 2)= Y pk)=e “(+ 4 + 8) & 0.238 k=0 Thus, P(X > 2)=1— P(X < 2) 21 — 0.238 = 0.762 

## CONTINUOUS RANDOM VARIABLES AND PDF’S 

- 2.18. Verify Eq. (2./9). 

From Eggs. (1.27) and (2.10), we have 

P(X =x)< P(x —e< X < x)= Fyf{x)— Fy(x — 8) 

for any ¢ > 0. As F,(x) 1s continuous, the right-hand side of the above expression approaches 0 as ¢— 0. Thus, P(X = x) = 0. 

- 2.19. The pdf ofa continuous r.v. X is given by 

**==> picture [103 x 36] intentionally omitted <==**

**----- Start of picture text -----**<br>
+ O<x<1<br>Sidx) = 93 l<x<2<br>0 otherwise<br>**----- End of picture text -----**<br>


Find the corresponding cdf F(x) and sketch f,(x) and F(x). 

CHAP. 2] 

RANDOM VARIABLES 

57 

By Eq. (2.24), the cdf of X is given by 

**==> picture [429 x 288] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 x <0<br>[ol tdé=~3 O<x<l<br>Fy(x) = [sacs1[acmx  axa l<x<2<br>1 "2<br>[sae(0) [aceL 2<x<br>The functions f,(x) and F(x) are sketched in Fig. 2-17.<br>Sy) Fytx)<br>22<br>34 } 3<br>!L<br>3j 3<br>0 1 2 x 0 \ 2 r<br>(a) (>)<br>Fig. 2-17<br>2.20. Let X be a continuous r.v. X with pdf<br>**----- End of picture text -----**<br>


fx)[=] kx O<x<l 0 otherwise; 

## where k is a constant. 

- (a) Determine the value of k and sketch f(x). 

- (b) Find and sketch the corresponding cdf F(x). 

- (c) Find P(t < X < 2). 

- (a) By Eq. (2.2/), we must have k > 0, and by Eq. (2.22), 

Thus, k = 2 and 

[lo 1 kx dx =-=1k2 x0) = to2x 0<x<!otherwise 

which is sketched in Fig. 2-18(a). 

- (b) By Eq. (2.24), the cdf ofX is given by 

**==> picture [137 x 59] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 x<0<br>Fy{x) = [ora O0<x<!l<br>4<br>|0 2 dE = 1 }<x<br>**----- End of picture text -----**<br>


which is sketched in Fig, 2-18(5). 

**==> picture [430 x 170] intentionally omitted <==**

**----- Start of picture text -----**<br>
58 RANDOM VARIABLES [CHAP 2<br>Sax) Fx)<br>' |<br>ay Le<br>0 ' 2 x 0 ' 2 x<br>{a) {b)<br>**----- End of picture text -----**<br>


Fig. 2-18 

(c) By Eq. (2.25), 

## Pg < X <2)=F (2) — Fyx(4)=1—-(G) = 48 

2.21. Show that the pdf of a normal r.v. X given by Eq. (2.52) satisfies Eq. (2.22). From Eq. (2.52), 

["- fx) dx = aVJ 2no [J_ e %~HPK2a2) gy. 

Let y = (x — u)(/2 a). Then dx = J2e dy and 

**==> picture [397 x 262] intentionally omitted <==**

2.22. Consider a function 

Find the value of a such that f(x) is a pdf ofa continuous r.v. X. 

CHAP. 2] 

RANDOM VARIABLES 

59 

**==> picture [321 x 168] intentionally omitted <==**

from which we obtain a = 4. 

2.23. Ar.v. X is called a Rayleigh rv. if its pdf is given by 

**==> picture [264 x 33] intentionally omitted <==**

- (a) Determine the corresponding cdf F(x). 

- (b) Sketch f(x) and Fy(x) foro = 1. (a) By Eg. (2.24), the cdf of X is 

**==> picture [380 x 156] intentionally omitted <==**

- (b) With o = 1, we have 

2.24. Ar.v. X is called a gamma r.v. with parameter (a, 4) (a > O and 4 > 0) if its pdf is given by 

**==> picture [397 x 87] intentionally omitted <==**

60 

RANDOM VARIABLES 

[CHAP 2 

. 

**==> picture [420 x 144] intentionally omitted <==**

**----- Start of picture text -----**<br>
ff) Fy)<br>0.6 1<br>0.8<br>0.4<br>0.6<br>0.4<br>0.2<br>0.2<br>00<br>01 2 3 x 0 I 2 3 x<br>(a) (b)<br>Fig. 2-19 Rayleigh distribution with o = 1.<br>**----- End of picture text -----**<br>


- (a) Show that the gamma function has the following properties: 

   1. F(a + 1) = oF (a) a>0 2 TA+)=k! k (> 0): integer 3. TAs /2 

(2.78) (2.79) (2.80) 

- (b) Show that the pdf given by Eq. (2.76) satisfies Eq. (2.22). 

- (c) Plot f(x) for (a, A) = (1, 1), (2, 1), and (5, 2). 

- (a) Integrating Eq. (2.77) by parts (u = x*~', dv = e~* dx), we obtain 

**==> picture [287 x 49] intentionally omitted <==**

Replacing a by « + 1 in Eq. (2.81), we get Eq. (2.78). Next, by applying Eq. (2.78) repeatedly using an integral value of «, say a = k, we obtain 

**==> picture [297 x 83] intentionally omitted <==**

**==> picture [299 x 142] intentionally omitted <==**

in view of Eq. (2.73). 

(b) Now 

CHAP. 2] 

RANDOM VARIABLES 

61 

**==> picture [389 x 174] intentionally omitted <==**

**----- Start of picture text -----**<br>
fda)<br>1<br>0.8<br>“ a=1A=1<br>0.6<br>0.4 ye a=2,A=1<br>we 5,A=2<br>0.2<br>0<br>0 I 2 3 4 x<br>**----- End of picture text -----**<br>


Fig. 2-20 Gamma distributions for selected values of « and 2. 

- (c) The pdf’s f(x) with (a, 4) = (1, 1), (2, 1), and (5, 2) are plotted in Fig, 2-20. 

Note that when « = I, the gamma r.v. becomes an exponential r.v. with parameter 4 [Eq. (2.48)]. 

## MEAN AND VARIANCE 

**==> picture [430 x 325] intentionally omitted <==**

**----- Start of picture text -----**<br>
2.25. Consider a discrete r.v. X whose pmf is given by<br>1<br>_<br>Pxlx) = 333 otherwisex=- l, 0, l<br>(a) Plot p,(x) and find the mean and variance of X.<br>(b) Repeat (a) if the pmf is given by<br>(x) = 4 x = —2,0,2<br>px 0 otherwise<br>(a) The pmf p,(x) is plotted in Fig. 2-21(a). By Eq. (2.26), the mean of X is<br>Ay = E(X)= -14+0+1)=0<br>By Eq. (2.29), the variance of X is<br>oy? = Var(X) = E[(X — py)?) = E(X?) = $f(—1)? + 0)? + (1)"] = 3<br>(b) The pmf p,{x) is plotted in Fig. 2-21(b). Again by Eqs. (2.26) and (2.29), we obtain<br>Ay = E(X) = 4(-2 + 0+ 2) =0<br>Px) PA)<br>! I<br>oth. ota.<br>-2 -1 9 | 2 x -2 -l 0 ] 2 x<br>(a) (6)<br>Fig. 2-21<br>**----- End of picture text -----**<br>


62 

RANDOM VARIABLES 

[CHAP 2 

oy? = Var(X) = $[(—2)? + 0)? + (2°) = § 

Note that the variance of X is a measure of the spread of a distribution about its mean. 

2.26. Let ar.v. X denote the outcome of throwing a fair die. Find the mean and variance of X. 

Since the die is fair, the pmf of X is 

py(x) = py(k) = 4 k=1,2,...,6 and (2.29), the mean and variance of X X are By = E(X)= 40 + 243444546)=F =35 oy? = sl — 53 +(2- FP +3 —- GP $14 - 99 +56 -FP $6 - I= variance of X X can be found as follows: E(X*)= 17 +27 4374445746)= 3 

By Eqs. (2.26) and (2.29), the mean and variance of X X are 

Alternatively, the variance of X X can be found as follows: 

Hence, by Eq. (2.31), 

**==> picture [151 x 11] intentionally omitted <==**

## 2.27. Find the mean and variance of the geometric r.v. X defined by Eq. (2.67) (Prob. 2.15). 

To find the mean and variance of a geometric r.v. X, we need the following results about the sum of a geometric series and its first and second derivatives. Let 

**==> picture [398 x 302] intentionally omitted <==**

**==> picture [11 x 13] intentionally omitted <==**

**----- Start of picture text -----**<br>
Th<br>**----- End of picture text -----**<br>


Then by Eq. (2.3/), the variance of X is 

2.28. Let X be a binomial r.v. with parameters (n, p). Verify Eqs. (2.38) and (2.39). 

CHAP. 2] 

RANDOM VARIABLES 

63 

By Eqs. (2.26) and (2.36), and letting g = 1 — p, we have 

**==> picture [303 x 384] intentionally omitted <==**

**==> picture [21 x 14] intentionally omitted <==**

**==> picture [191 x 10] intentionally omitted <==**

**==> picture [427 x 162] intentionally omitted <==**

64 

RANDOM VARIABLES 

[CHAP 2 

and by Eq. (2.31), 

## oy? = Var(X) = E(X*) ~ [E(X)P =42 42-2 =A 

2.30. Find the mean and variance of the r.v. X of Prob. 2.20. From Prob. 2.20, the pdf of X is 

**==> picture [189 x 113] intentionally omitted <==**

By Eq. (2.26), the mean of X is 

By Eq. (2.27), we have 

Thus, by Eq. (2.31), the variance of X is 

oy? = War(X) = E(X*) — [E(X)]? = 3-3) =a 

2.31. Let X be a uniform r.v. over (a, b). Verify Eqs. (2.46) and (2.47). By Eqs. (2.44) and (2.26), the mean of X is 

**==> picture [318 x 112] intentionally omitted <==**

By Eq. (2.27), we have 

Thus, by Eq. (2.31), the variance of X is 

**==> picture [426 x 189] intentionally omitted <==**

CHAP. 2) 

RANDOM VARIABLES 

65 

Thus, by Eq. (2.37), the variance of X is 

**==> picture [156 x 23] intentionally omitted <==**

2.33. Let X = N(u; 07). Verify Eqs. (2.57) and (2.58). Using Eqs. (2.52) and (2.26), we have 

**==> picture [270 x 118] intentionally omitted <==**

Writing x as (x — yz) + yw, we have 

Letting y = x — yin the first integral, we obtain 

The first integral is zero, since its integrand is an odd function. Thus, by the property of pdf Eq, (2.22), we get 

Hy = EX) =p 

Next, by Eq. (2.29), 

**==> picture [303 x 178] intentionally omitted <==**

2.34. Find the mean and variance of a Rayleigh r.v. defined by Eq. (2.74) (Prob. 2.23), 

Using Eqs. (2.74) and (2.26), we have 

**==> picture [212 x 68] intentionally omitted <==**

Now the variance of N(0; 67) is given by 

66 

RANDOM VARIABLES 

(CHAP 2 

Since the integrand is an even function, we have 

**==> picture [398 x 160] intentionally omitted <==**

Hence, by Eq. (2.31), 

**==> picture [287 x 23] intentionally omitted <==**

2.35. Consider a continuous r.v. X with pdf f,(x). Iff;(x) = 0 for x < 0, then show that, for any a > 0, 

**==> picture [229 x 19] intentionally omitted <==**

where py = E(X). This is known as the Markov inequality. 

From Eq. (2.23), 

**==> picture [397 x 156] intentionally omitted <==**

Since f,(x) = 0 for x < 0, 

2.36. For any a > 0, show that 

where py and o,? are the mean and variance of X, respectively. This is known as the Chebyshev inequality. 

From Eq. (2.23), 

**==> picture [344 x 68] intentionally omitted <==**

CHAP. 2] 

67 

## RANDOM VARIABLES 

**==> picture [306 x 67] intentionally omitted <==**

**----- Start of picture text -----**<br>
||x-yx|za Sy(x) dx <=~oy?a or P(|X — pwy| >ab< oy?a<br>a = ko, in Eq. (2.97), we obtain<br>!<br>P(|X — py| 2 koy) < ra (2.98)<br>**----- End of picture text -----**<br>


## Hence, 

Note that by setting a = ko, in Eq. (2.97), we obtain 

Equation (2.98) says that the probability that a r.v. will fall k or more standard deviations from its mean is <1/k?. Notice that nothing at all is said about the distribution function of X. The Chebyshev inequality is therefore quite a generalized statement. However, when applied to a particular case, it may be quite weak. 

## SPECIAL DISTRIBUTIONS 

- 2.37. A binary source generates digits 1 and 0 randomly with probabilities 0.6 and 0.4, respectively. 

   - (a) What is the probability that two Is and three 0s will occur in a five-digit sequence? 

   - (b) What is the probability that at least three 1s will occur in a five-digit sequence? 

   - (a) Let X be the r.v. denoting the number of Is generated in a five-digit sequence. Since there are only two possible outcomes (1 or 0), the probability of generating | is constant, and there are five digits, it is clear that X is a binomial r.v. with parameters (n, p) = (5, 0.6). Hence, by Eq, (2.36), the probability that two 1s and three Os will occur in a five-digit sequence is 

P(X = 2) = (3)(0.6)7(0.4)? = 0.23 

**==> picture [285 x 72] intentionally omitted <==**

**----- Start of picture text -----**<br>
(b) The probability that at least three Is will occur in a five-digit sequence is<br>P(X >3)=1-—P(X <2)<br>where PX <2)=)>k=02 (Rjosroa*5  *— 0317<br>Hence, P(X > 3) = 1 — 0.317 = 0.683<br>**----- End of picture text -----**<br>


- 2.38. A fair coin is flipped 10 times, Find the probability of the occurrence of 5 or 6 heads. 

**==> picture [396 x 49] intentionally omitted <==**

**----- Start of picture text -----**<br>
Let the r.v. X denote the number of heads occurring when a fair coin is flipped 10 times. Then X is a<br>binomial r.v. with parameters (n, p) = (10, +). Thus, by Eq. (2.36),<br>P5<X <6)= »,6  (10 \3)1  (3)k | 10-k = 0.451<br>**----- End of picture text -----**<br>


- 2.39. Let X be a binomial r.v. with parameters (n, p), where 0 < p < 1. Show that as k goes from 0 to n, the pmf p,(k) of X first increases monotonically and then decreases monotonically, reaching its largest value when k is the largest integer less than or equal to (n + I)p. 

   - By Eq. (2.36), we have 

**==> picture [398 x 84] intentionally omitted <==**

**----- Start of picture text -----**<br>
pik) n k(= py #<br>_<br>pxlk ~ 1) n(ike ‘ n-k-t _(n=k+k(1 — p)Up (2.99),<br>k-1 p* “(1 — p)<br>Hence, py(k) > py(k — 1) if and only if (n —k + 1)p>kK(1 —p) or k <(n+ l)p. Thus, we see that py(k)<br>increases monotonically and reaches its maximum when k is the largest integer less than or equal to<br>(n + 1)p and then decreases monotonically.<br>**----- End of picture text -----**<br>


68 

RANDOM VARIABLES 

[CHAP 2 

- 2.40. Show that the Poisson distribution can be used as a convenient approximation to the binomial distribution for large n and small p. 

**==> picture [399 x 308] intentionally omitted <==**

Thus, in the case of large n and small p, 

which indicates that the binomial distribution can be approximated by the Poisson distribution. 

- 2.41. A noisy transmission channel has a per-digit error probability p = 0.01. 

   - (a) Calculate the probability of more than one error in 10 received digits. 

   - (b) Repeat (a), using the Poisson approximation Eq. (2./00). 

   - (a) It is clear that the number of errors in 10 received digits is a binomial r.v. X with parameters (n, p) = (10, 0.01). Then, using Eq. (2.36), we obtain 

P(X > 1)=1—-— P(X =0)—P(X = 1) =|— ( 010 Yo.0n%o99)" - (?PJoontos = 0.0042 

**==> picture [286 x 60] intentionally omitted <==**

- 2.42. The number of telephone calls arriving at a switchboard during any 10-minute period is known to be a Poisson r.v. X with A = 2. 

CHAP. 2] 

RANDOM VARIABLES 

69 

- (a) Find the probability that more than three calls will arrive during any 10-minute period. 

- (b) Find the probability that no calls will arrive during any 10-minute period. 

- (a) From Eq. (2.40), the pmf of X is 

**==> picture [288 x 66] intentionally omitted <==**

**----- Start of picture text -----**<br>
px{k)= Wl<br>P(X == e 7? k= 0,1...<br>3 Whi<br>Thus, P(X > 3) ==_ —P(X < 3)=1=|- ue -2%ki<br>=1—e%14+24+$+48) 20143<br>**----- End of picture text -----**<br>


(b) P(X =0)=p,(0) =e7? + 0.135 

- 2.43. Consider the experiment of throwing a pair of fair dice. 

   - (a) Find the probability that it will take less than six tosses to throwa 7, 

   - (b) Find the probability that it will take more than six tosses to throw a 7. 

   - (a) From Prob. 1.31(a), we see that the probability of throwing a 7 on any toss is 4. Let X denote the number of tosses required for the first success of throwing a 7. Then, from Prob. 2.15, it is clear that X is a geometric r.v. with parameter p = 4. Thus, using Eq, (2.7!) of Prob. 2.15, we obtain P(X < 6) = P(X < 5) = F,(5) = 1 — (8)° = 0.598 

   - (b) Similarly, we get 

P(X > 6)=1-—P(X<6) =1 — F,(6) = 1—[1 —(§)°] = ()° = 0.335 

- 2.44, Consider the experiment of rolling a fair die. Find the average number of rolls required in order to obtain a 6. 

Let X denote the number of trials (rolls) required until the number 6 first appears. Then X is a geometrical r.v. with parameter p = %. From Eq. (2.85) of Prob. 2.27, the mean of X is given by 

**==> picture [87 x 21] intentionally omitted <==**

Thus, the average number of rolls required in order to obtain a 6 is 6. 

- 2.45. Assume that the length of a phone call in minutes is an exponential r.v. X with parameter A = 3%. If someone arrives at a phone booth just before you arrive, find the probability that you will have to wait (a) less than 5 minutes, and (b) between 5 and 10 minutes. 

   - (a) From Eq. (2.48), the pdf of X is 

Sx) =_ i‘Toe1 ,—x/10 x>0x<0 Then 5 5 P(X < 5)= {{0} pre1° dx = -eae| Le) =1—e°°> = 0,393 Similarly, 10 P(S < X < 10) -[3 ype 719 dx =e °F — ee! 0.239 

- (b) Similarly, 

70 RANDOM VARIABLES 

(CHAP 2 

- 2.46. All manufactured devices and machines fail to work sooner or later. Suppose that the failure rate is constant and the time to failure (in hours) is an exponential r.v. X with parameter A. (a) Measurements show that the probability that the time to failure for computer memory chips in a given class exceeds 10* hours is e” ' (0.368). Calculate the value of the parameter 4. 

- (b) Using the value of the parameter 4 determined in part (a), calculate the time xg such that the probability that the time to failure is less than x, is 0.05. 

   - (a) From Eq. (2.49), the cdf of X 1s given by 

t-e* x>0 Fix)w== 0 x <0 Now P(X > 104)=1— P(X < 104) = 1 — F,(104) =|- (I -—e A108) = ge Atos =e} 

from which we obtain 4 = 107*. 

(b) We want F (Xo) = P(X < Xp) = 0.05 Hence, lL—e = ]—¢ 19 *%— 0.05 or ge 19 *xo = 0,95 from which we obtain 

Xy = —10*1In(0.95) = 513 hours 

- 2.47. A production line manufactures 1000-ohm (Q) resistors that have 10 percent tolerance. Let X denote the resistance ofa resistor. Assuming that X is a normal r.v. with mean 1000 and variance 2500, find the probability that a resistor picked at random will be rejected. 

Let A be the event that a resistor is rejected. Then A = {X < 900} U {X > 1100}. Since {X < 900} n {X > 1100} = @, we have 

P(A) = P(X < 900) + P(X > 1100) = Fy(900) + [1 — Fy(1100)] 

**==> picture [380 x 80] intentionally omitted <==**

- 2.48. The radial miss distance [in meters (m)] of the landing point of a parachuting sky diver from the center of the target area is known to bea Rayleigh r.v. X with parameter o? = 100. (a) Find the probability that the sky diver will land within a radius of 10 m from the center of the target area. 

   - (b) Find the radius r such that the probability that X > r is e~! (0.368). 

   - (a) Using Eq. (2.75) of Prob. 2.23, we obtain 

P(X < 10) = F,(10) = 1 — 27 199/200 = | — 9795 = 0,393 

(b) Now P(X >r)=1— P(X <n=l— Fyn = 1 = (1 — 772/200) = 912/200 _ yn} from which we obtain r? = 200 and r = ./200 = 14.142 m. 

CHAP. 2] 

RANDOM VARIABLES 

71 

## CONDITIONAL DISTRIBUTIONS 

2.49, Let X be a Poisson r.v. with parameter 4. Find the conditional pmf of X given B = (X is even). From Eq. (2.40), the pdf ofX is 

**==> picture [112 x 17] intentionally omitted <==**

Then the probability of event B is 

**==> picture [311 x 196] intentionally omitted <==**

Let A = {X is odd}. Then the probability of event A is 

Now 

Hence, adding Eqs. (2.10) and (2.102), we obtain 

Now, by Eq. (2.62), the pmf of X given B is 

**==> picture [333 x 99] intentionally omitted <==**

2.50. Show that the conditional cdf and pdf ofX given the event B = (a < X < b) are as follows: 

**==> picture [340 x 125] intentionally omitted <==**

72 

RANDOM VARIABLES 

(CHAP 2 

Substituting B = (a < X < 6) in Eq. (2.59), we have 

**==> picture [329 x 146] intentionally omitted <==**

By Eq, (2.63), the conditional pdf of X given a < X <b is obtained by differentiating Eq. (2./04) with respect to x. Thus, 

**==> picture [141 x 58] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 X<a<br>7 7 { ful6) a6<br>0 x >b<br>**----- End of picture text -----**<br>


- 2.51. Recall the parachuting sky diver problem (Prob. 2.48). Find the probability of the sky diver landing within a 10-m radius from the center of the target area given that the landing is within 50 m from the center of the target area. 

From Eq. (2.75) (Prob. 2.23) with o? = 100, we have 

F(x) =|-— e x7/200 

Setting x = 10 and b = 50 and a = —co in Eq. (2.104), we obtain 

**==> picture [172 x 32] intentionally omitted <==**

2.52. Let X = N(O; o”). Find E(X |X > 0) and Var(X|X > 0). From Eq. (2.52), the pdf ofX = N(O; 6?) is 

**==> picture [88 x 22] intentionally omitted <==**

Then by Eq. (2.105), 

**==> picture [397 x 73] intentionally omitted <==**

CHAP. 2] 

RANDOM VARIABLES 

73 

Let y = x?/(207). Then dy = x dx/o?, and we get 

**==> picture [397 x 91] intentionally omitted <==**

Then by Eq. (2.37), we obtain 

**==> picture [290 x 36] intentionally omitted <==**

2.53. Avr.v. X is said to be without memory, or memoryless, if 

P(X <x +t|X >t)= P(X <x) x,t >0 (2.110) Show that if X is a nonnegative continuous r.v. which is memoryless, then X must be an exponential r.v. By Eq. (1.39), the memoryless condition (2.110) is equivalent to 

eaeP(X <x+t,X>t = P(X <x) or P(X <x+t,X>0=P(X <x)P(X >0) (2.111) If X is a nonnegative continuous r.v., then Eq, (2.111) becomes 

Pt<X<x+th}=P0<X <x)P(X >t) + 0) — Fyx(t) = LFx(x) — FXO IO IO — Fy] the above equation, we get Fre +9 — Fr) FOU — Fx] _ t t F(x) = FX(O)[1 — F x(x)] (2.112) of F(x). F(x). Let R(x) = 1 — Fx(x) (2.113) 

or [by Eq. (2.25)], 

Fy(x + 0) — Fyx(t) = LFx(x) — FXO IO IO — Fy] 

Noting that F,(0) = 0 and rearranging the above equation, we get 

Taking the limit as t > 0, we obtain 

where F(x) denotes the derivative of F(x). F(x). Let 

Then Eq. (2.112) becomes 

Ry) = RYO)R x(x) 

The solution to this differential equation is given by 

## Ry(x) = ke®HO% 

where & is an integration constant. Noting that k = R,(0) = 1 and letting R(0) = —F,(0) = —f,(0) = —A, we obtain 

Ry(x) =e7** 

74 

RANDOM VARIABLES 

[CHAP 2 

and hence by Eq. (2.113), 

## Fy(x) =1—Ry(x) =1—e°* x>0 

Thus, by Eq. (2.49), we conclude that X is an exponential r.v. with parameter 4 = f,(0) (> 0). 

Note that the memoryless property Eq. (2.110) is also known as the Markov property (see Chap. 5), and it may be equivalently expressed as 

P(X >x+t|X >t) = P(X > x) x>0,t>0 (2.114) or P(X>x+)=P(X>x)P(X>) x>0,1>0 (2.115) 

Let X be the lifetime (in hours) of a component. Then Eq. (2.114) states that the probability that the component will operate for at least x + ¢ hours given that it has been operational for t hours is the same as the initial probability that it will operate for at least x hours. In other words, the component “forgets” how long it has been operating. 

Note that Eq. (2.115) is satisfied when X is an exponential r.v., since P(X > x) = 1 — Fy(x) =e ** and eg Mxr = 7 AX yg 7 At 

## Supplementary Problems 

- 2.54. Consider the experiment of tossing a coin. Heads appear about once out of every three tosses. If this experiment is repeated, what is the probability of the event that heads appear exactly twice during the first five tosses? 

Ans, 0.329 

- 2.55. Consider the experiment of tossing a fair coin three times (Prob. 1.1). Let X be the r.v. that counts the number of heads in each sample point. Find the following probabilities: (a) P(X < 1); (b) P(X > 1); and (c) P(O < X < 3). 

Ans. (a) 3, (b) 4 ~=§6(c) Z 

- 2.56. Consider the experiment of throwing two fair dice (Prob. 1.31). Let X be the r.v. indicating the sum of the numbers that appear. 

   - (a) What is the range of X? 

   - (b) Find (i) P(X = 3); (ii) P(X < 4); and (ili) P(3 < X < 7). 

Ans. (a) Ry = {2, 3,4,..., 12} 

- (b) (i) ts; (ai) g; (iii) 4 

2.57. Let X denote the number of heads obtained in the flipping of a fair coin twice. 

**==> picture [2 x 11] intentionally omitted <==**

**----- Start of picture text -----**<br>
;<br>**----- End of picture text -----**<br>


   - (a) Find the pmf of X. 

   - (b) Compute the mean and the variance of X. 

   - Ans. (a) px(0) = 4, Px(1) = 4, px(2) = 4 (b) E(X) = 1, Var(x) = $ 

- 2.58. | Consider the discrete r.v. X that has the pmf 

Px(x,) = (4) x, = 1, 2,3,... 

Let A = {€: X(¢) = 1, 3,5, 7,...}. Find P(A). 

Ans. } 

CHAP. 2] 

RANDOM VARIABLES 

75 

2.59. Consider the function given by 

**==> picture [108 x 32] intentionally omitted <==**

**----- Start of picture text -----**<br>
k<br>p= >fx ™ = 1, 2,3,...<br>0 otherwise<br>**----- End of picture text -----**<br>


where k is a constant. Find the value of k such that p(x) can be the pmf of a discrete r.v. X. Ans. k = 6/n? 

2.60. It is known that the floppy disks produced by company 4 will be defective with probability 0.01. The company sells the disks in packages of 10 and offers a guarantee of replacement that at most 1 of the 10 disks is defective. Find the probability that a package purchased will have to be replaced. Ans. 0.004 

2.61. Given that X is a Poisson r.v. and p,(0) = 0.0498, compute £(X) and P(X > 3), Ans. E(X) = 3, P(X > 3) = 0.5767 

2.62. A digital transmission system has an error probability of 107° per digit. Find the probability of three or more errors in 10° digits by using the Poisson distribution approximation. 

Ans. 0.08 

**==> picture [404 x 215] intentionally omitted <==**

**----- Start of picture text -----**<br>
2.63. Show that the pmf p,(x) ofa Poisson r.v. X with parameter 2 satisfies the following recursion formula:<br>Prk a k<br>+ I) = 7 Pxlk) Px(k — 1) = 9 pxlk)<br>Hint: Use Eq. (2.40).<br>2.64. The continuous r.v. X has the pdf<br>Fre) = ‘ok(x — x?) O<x<!1otherwise<br>where k is a constant. Find the value of k and the cdf of X.<br>0 x<0<br>Ans. k = 6; Fy{x)= 43x?- 2x8 <x SI<br>! x>l<br>2.65. The continuous r.v. X has the pdf<br>;<br>Sale) = sk(2x — x?) 0<x<2otherwise<br>**----- End of picture text -----**<br>


where k is a constant. Find the value ofk and P(X > 1). Ans. k=3: P(X > l)=4 

2.66. Ar.v. X is defined by the cdf 

**==> picture [99 x 32] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 x<0<br>Fyixj=45x O<x<l<br>k l<x<br>**----- End of picture text -----**<br>


(a) Find the value of k. 

(b) Find the type of X. (c) Find (i) P(g < X < 1); (ii) PZ < X < 1); and (iii) P(X > 2). 

76 

RANDOM VARIABLES 

[CHAP 2 

Ans. (a) k=1. 

- (b) Mixed r.v. (c) (i) 45 (ii) 4; (iii) 0 

2.67. It is known that the time (in hours) between consecutive traffic accidents can be described by the exponential r.v. X with parameter A = gg. Find (i) P(X < 60); (ii) P(X > 120); and (iii) P10 < X < 100). 

- Ans. (i) 0.632; (ii) 0.135; (iii) 0.658 

2.68. Binary data are transmitted over a noisy communication channel in block of 16 binary digits. The probability that a received digit is in error as a result of channel noise is 0.01. Assume that the errors occurring in various digit positions within a block are independent. 

   - (a) Find the mean and the variance of the number of errors per block. 

   - (b) Find the probability that the number of errors per block is greater than or equal to 4. 

   - Ans. (a) E(X) = 0.16, Var(X) = 0.158 

      - (b) 0.165 x 1074 

- 2.69, Let the continuous r.v. X denote the weight (in pounds) of a package. The range of weight of packages is between 45 and 60 pounds. 

   - (a) Determine the probability that a package weighs more than 50 pounds. (b) Find the mean and the variance of the weight of packages. 

   - Hint: Assume that X is uniformly distributed over (45, 60). Ans. (a) 3; (b) E(X) = 52.5, Var(X) = 18.75 

2.70. In the manufacturing of computer memory chips, company A produces one defective chip for every nine good chips. Let X be time to failure (in months) of chips. It is known that X is an exponential r.v. with parameter A = 4 for a defective chip and 4 = 74 with a good chip. Find the probability that a chip purchased randomly will fail before (a) six months of use; and (b) one year of use. Ans. (a) 0.501; (b) 0.729 

- 2.71. The median of a continuous r.v. X is the value of x = xq such that P(X > x9) = P(X < x_). The made of X is the value of x = x,, at which the pdf of X achieves its maximum value. 

   - (a) Find the median and mode of an exponential r.v. X with parameter A. (b) Find the median and modeof a normal r.v. X = N(p, 6°). 

   - Ans. (a) Xo = (In 2)/A = 0.693/A, x,, = 0 (b) Xo = Xm =H 

- 2.72. Let the r.v. X denote the number of defective components in a random sample of n components, chosen without replacement from a total of N components, r of which are defective. The r.v. X is known as the hypergeometric r.v. with parameters (N, r, n). 

(a) Find the pmf of X. 

- (b) Find the mean and variance of X. 

**==> picture [301 x 53] intentionally omitted <==**

**----- Start of picture text -----**<br>
Hint: To find E(X), note that<br>-1 N a -<br>(J-iG2)x x\x-1 mt (1)n za0 BO0C9\X/\n- x<br>To find Var(X), first find ELX(X — 1)].<br>**----- End of picture text -----**<br>


CHAP. 2] 

RANDOM VARIABLES 

77 

**==> picture [426 x 112] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ans. (rs)<br>(a) py(x) =“oe x=0, 1, 2,..., min{r, n}<br>(")<br>(6) EX)==n My2), p var(xyCane) == mnn(21-2N/\N—1)(N=2<br>2.73. A lot consisting of 100 fuses is inspected by the following procedure: Five fuses are selected randomly, and<br>if all five “blow” at the specified amperage, the lot is accepted. Suppose that the lot contains 10 defective<br>fuses. Find the probability of accepting the lot.<br>**----- End of picture text -----**<br>


- Hint: Let X bea r.v. equal to the number of defective fuses in the sample of 5 and use the result of Prob. 2.72. . 

Ans. 0,584 

- 2.74, Consider the experiment of observing a sequence of Bernoulli trials until exactly r successes occur. Let the r.v. X denote the number of trials needed to observe the rth success. The r.v. X is known as the negative binomial r.v. with parameter p, where p is the probability ofa success at each trial. 

   - (a) Find the pmf of xX. 

   - (b) Find the mean and variance of X. 

   - Hint: To find E(X), use Maclaurin’s series expansions of the negative binomial h(q) = (1 — q)~" and its derivatives h'(q) and h"(q), and note that 

**==> picture [210 x 23] intentionally omitted <==**

To find Var(X), first find E[(X — r)(X — r — 1)] using A’(q). x-l Ans. _ (a) pus) =(*~ {ou - pr ’ x=nrtil,... (&) EX) = (+)p1 Var(x) = "USP1-p 

- 2.75. Suppose the probability that a bit transmitted through a digital communication channel and received in error is 0.1. Assuming that the transmissions are independent events, find the probability that the third error occurs at the 10th bit. 

Ans. 0.017 

- 2.76. Ar.v. X is called a Laplace r.v. if its pdfis given by 

fy(x) = ke 4 A>0, -a<x<0@ 

where k is a constant. 

(a) Find the value of k. (6) Find the cdf of X. (c) Find the mean and the variance of X. 

**==> picture [215 x 36] intentionally omitted <==**

- 2.77. Ary, X is called a Cauchy r.v. if its pdf is given by 

Ix) k = aa -—-O<xX¥< 0 

78 

RANDOM VARIABLES 

[CHAP 2 

## where a (>0) and k are constants. 

- (a) Find the value of k. 

- (b) Find the cdfof X. 

- (c) Find the mean and the variance of X. 

Ans. (a) k=a/nx (b) Fy(x)==+-| | tan {x2 2 a 

- (c) E(X) =0, Var(X) does not exist. 

## Multiple Random Variables 

## 3.1 INTRODUCTION 

In many applications it is important to study two or more r.v.’s defined on the same sample space. In this chapter, we first consider the case of two r.v.’s, their associated distribution, and some properties, such as independence of the r.v.’s. These concepts are then extended to the case of many r.v.’s defined on the same sample space. 

## 3.2. BIVARIATE RANDOM VARIABLES 

## A. Definition: 

Let S be the sample space of a random experiment. Let X and Y be two r.v.’s. Then the pair (X, Y) is called a bivariate r.v. (or two-dimensional random vector) if each of X and Y associates a real number with every element of S. Thus, the bivariate r.v. (X, Y) can be considered as a function that to each point ¢ in S assigns a point (x, y) in the plane (Fig. 3-1). The range space of the bivariate r.v. (X, Y) is denoted by R,, and defined by 

## Ryy = {(x, y); 

## Ce S and X(0) = x, (0) = y} 

If the r.v.s X and Y are each, by themselves, discrete r.v.’s, then (X, Y) is called a discrete bivariate r.v. Similarly, if X and Y are each, by themselves, continuous r.v.’s, then (X, Y) is called a continuous bivariate r.v. If one of X and Y is discrete while the other is continuous, then (X, Y) is called a mixed bivariate r.v. 

**==> picture [304 x 167] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>s Ry<br>(X,Y) Te<br>lx '<br>x<br>x Rs<br>**----- End of picture text -----**<br>


Fig. 3-1 (X, Y) asa function from S to the plane. 

79 

80 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

## 33 JOINT DISTRIBUTION FUNCTIONS 

## A. Definition: 

The joint cumulative distribution function (or joint cdf) of X and Y, denoted by Fy,(x, y), is the function defined by 

Fyy(x, y) = P(X <x, Y < y) (3.1) The event (X < x, Y < y) in Eq. (3./) is equivalent to the event A 4 B, where A and B are events of S$ defined by A={CeS;X()<x} and = B= {LES: ¥(Y<y} (3.2) and P(A) = F(x) P(B) = Fy(y) Thus, Fyy(x, y) = P(A OB) (3.3) 

If, for particular values ofx and y, A and B were independent events of S, then by Eq. (1.46), 

F yx, y) = P(A 0 B) = P(A)P(B) = F (x)F yy) 

## B. Independent Random Variables: 

Two r.v.’s X and Y will be called independent if 

Fyylx, y) = Fy{x)F yy) (3.4) 

for every value of x and y. 

## C. Properties of Fyy(x, y): 

The joint cdf of two r.v.’s has many properties analogous to those of the cdf of a single r.v. 

lL. OK< Fyy(x, y) <1 2. Ifx, <x,,and y, < y, then 

(3.5) 

- FyAX1, Yt) S FylXz. Yi) S Frvlx2, 2) (3.6a) FyAlX1, Vi) S FxlXy, V2) S FrvlXz, ¥2) (3.60) 

- 3. lim Fyy(x, y) = Fyy(~, ©) = 1 (3.7) 4. lim Fyy(x, y) = Fyf—«, y) = 0 (3.8a) lim Fxy(x, y) = Fyy(x, —2) =0 (3.8b) 

- yrra 

- 5. lim Fyy(x, y) = Fxy(a*, y) = Fxy(a, y) (3.9a) lim Fyy(x, y) = Fyy(x, 67) = Fyy(x, 5) (3.96) 

- pobt 

- 6. P(x, < X <x, Y < y) = Fyylx2, y) — Fry(Xy, y) (3.10) P(X SX, ¥,< Y S< yo) = Fyy(x, Y2) — FrylXyi) (3.11) 

- 7. Ifx, <x, and y, <y2,then F yylX%25 ¥2) — Frys, ¥2) — Fry(¥2, 1) + FrylXy, yy) 20 (3.12) 

- Note that the left-hand side of Eq. (3.12) is equal to P(x, < X < x2, y, < Y < y,) (Prob. 3.5). 

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

81 

## D. Marginal Distribution Functions: 

Now lim(X <x, ¥ < y)=(X <x, ¥ <0) =(X <x) yoru the condition y < 00 is always satisfied. Then lim Fyy(x, y) = Fyy(x, 0) = Fy{x) (3.13) yoru 

since the condition y < 00 is always satisfied. Then 

Similarly, lim F yy(x, y) = Fyy(, y) = Fy(y) (3.14) 

The cdf’s Fy(x) and Fy(y), when obtained by Eqs. (3.13) and (3.14), are referred to as the marginal cdf’s ofX and Y, respectively. 

3.4 DISCRETE RANDOM VARIABLES—JOINT PROBABILITY MASS FUNCTIONS 

## A. Joint Probability Mass Functions: 

Let (X, Y) be a discrete bivariate r.v., and let (X, Y) take on the values (x;, y,) for a certain allowable set of integers i and j. Let 

PxylX;, yj) = P(X = x;, Y = y;) (3.15) 

The function pyy(x;, y;) is called the joint probability mass function (joint pmf) of (X, Y). 

## B. Properties of pyy(x,, y;): 

lL. OF pyy(X, yj) <1 (3.16) 2. YY Pxlxis ¥) = 1 (3.17) Mi Yj 3. PUX,Y)e A]= YY pylx,»)) (3.18) (xi ype Ra where the summation is over the points (x,, y;) in the range space R, corresponding to the event A. The joint cdf ofa discrete bivariate r.v. (X, Y) is given by 

**==> picture [270 x 19] intentionally omitted <==**

## C. Marginal] Probability Mass Functions: 

Suppose that for a fixed value X = x,, the r.v. Y can take on only the possible values y, (j = 1, 2, ...,n). Then 

**==> picture [277 x 19] intentionally omitted <==**

where the summation is taken over all possible pairs (x;, y;) with x; fixed. Similarly, 

**==> picture [277 x 12] intentionally omitted <==**

where the summation is taken over all possible pairs (x;, y,) with y; fixed. The pmf’s p,(x,) and p,(y,), when obtained by Eas. (3.20) and (3.21), are referred to as the marginal pmf’s of X and Y, respectively. 

## D. Independent Random Variables: 

IfX and Y are independent r.v.’s, then (Prob. 3.10) 

**==> picture [22 x 10] intentionally omitted <==**

PxylXi, Yj) = Pxlxi)Py(y)) 

82 

MULTIPLE RANDOM VARIABLES 

(CHAP 3 

## 35 CONTINUOUS RANDOM VARIABLES—JOINT PROBABILITY DENSITY FUNCTIONS 

## A. Joint Probability Density Functions: 

Let (X, Y) be a continuous bivariate r.v. with cdf Fy,{x, y) and let 

**==> picture [255 x 24] intentionally omitted <==**

The function fyy(x, y) is called the joint probability density function (joint pdf) of (X, Y). By integrating Eq. (3.23), we have F yy(x, y) = { x { y Sxvlg, m) dn ag (3.24) 

## B. Properties offyy(x, y): 

**==> picture [417 x 181] intentionally omitted <==**

## C. Marginal Probability Density Functions: 

By Eq. (3.13), 

**==> picture [417 x 145] intentionally omitted <==**

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

83 

## D. Independent Random Variables: 

If X and Y are independent r.v.’s, by Eq. (3.4), 

Fyy(x, y) = Fx(x)Fy(y) OFyy(x, y) 0 6 Then LOANax dy OP3x x(x) —ay Fy(y) or fxyl%, ¥) = fx) fy) (3.32) analogous with Eq. (3.22) for the discrete case. Thus, we say that the continuous r.v.’s X and Y are independent r.v.’s if and only if Eq. (3.32) is satisfied. 

## 3.6 CONDITIONAL DISTRIBUTIONS 

## A. Conditional Probability Mass Functions: 

If (X, Y) is a discrete bivariate r.v. with joint pmf py{x;, y,), then the conditional pmf of Y, given that X = x,, is defined by 

**==> picture [285 x 75] intentionally omitted <==**

Similarly, we can define pyjy(x;| y,) as 

B. Properties of py, x(y; | x,): 

1. OS pyjx(yjxi) <1 2. Y pyx(yjlxi) = 1 yj 

(3.35) (3.36) 

Notice that if X and Y are independent, then by Eq. (3.22), 

Pyix(y;| x)= Py(y;) and Pxyy(Xi 1 y;) = Px(x;) (3.37) 

## C. Conditional Probability Density Functions: 

If (X, Y) is a continuous bvivariate r.v. with joint pdf fyy(x, y), then the conditional pdf of Y, given that X = x, is defined by 

**==> picture [279 x 63] intentionally omitted <==**

Similarly, we can define fy,y(x | y) as 

## D. Properties offy | x(y| x): 

Ll. fyyxty}x)20 2. { Srix(v |x) dy = 1 

(3.40) (3.41) 

84 

MULTIPLE RANDOM VARIABLES 

(CHAP 3 

**==> picture [428 x 593] intentionally omitted <==**

**----- Start of picture text -----**<br>
||||||||||||||||||||||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|As|in|the|discrete|case,|if|X|and|Y|are|independent,|then|by|Eq.|(3.32),|
|Fyix(|1X)|=|fyly)|and|Sxl|y)|=|f(x)|(3.42)|
|3.7|COVARIANCE|AND|CORRELATION|COEFFICIENT|
|The|(k,|n)th|moment|of|a|bivariate|r.v.|(X,|Y)|is|defined|by|
|YY|xiky "px,|yp|(discrete|case)|
|Mun|=|E(X*Y")|=|44|on|(3.43)|
|||x*y"fyy(x,|y) dx dy|(continuous|case)|
|If|n|=|0,|we|obtain|the|kth|moment|of X,|and|if|k|=|0,|we|obtain|the|nth|moment|of|Y.|Thus,|
|Mio|=|E(X)|=|ux|and|Mo,|=|E(Y)|=|wy|(3.44)|
|If (X,|Y)|is|a|discrete|bivariate|r.v.,|then|using|Eqs.|(3.43),|(3.20),|and|(3.21),|we|obtain|
|Hy|=|E(X) = Y Ds|Xi Pxy(X,|Y{)|
|yy|Xi|
|= >xj [5yy PxylX, »»] = >Xi|X; Px(x;)|(3.45a)|
|Hy|=|E(Y)|= Y >|Vj PxXi,|y;)|
|xi|Yj|
|= Yvj ofxi PxylX;, v9] = >Yi y;Pyy;)|(3.45b)|
|Similarly,|we|have|
|E(X?)|= Y|Vx? px,|yj) = »|x;"px(Xx))|(3.46a)|
|yy|Xi|xt|
|E(Y?)|= > >|/’PxvlXi|y;)|= >|yj;|Pry)|(3.46b)|
|yy|Xi|yj|
|If (X,|Y)|is|a|continuous|bivariate|r.v.,|then|using|Eqs.|(3.43),|(3.30),|and|(3.31),|we|obtain|
|Hy = E(X) = ||{|Xfxy(x,|y) dx dy|
|= ||{|Sxy(x,|y) iy| dx = ||xfx(x) dx|(3.47a)|
|Hy = E(Y) = {|||Wxylx, y) dx dy|
|= {|{|Sxv(X, y) ax| dy= ||Wy(y) dy|(3.47b)|
|Similarly,|we|have|
|E(X?) = {|{|x7fyy(x,|y) dx dy = ||x*f(x) dx|(3.48a)|
|E(Y?) = ||||Wfxvlx,|y) dx dy =|y*frly) dy|(3.485)|

**----- End of picture text -----**<br>


CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

85 

The variances of X and Y are easily obtained by using Eq. (2.31). The (1, 1)th joint moment of(X,[Y),] mi, = E(XY) (3.49) 

is called the correlation of X and Y. If E(XY) =0, then we say that X and Y are orthogonal. The covariance ofX and Y, denoted by Cov(X, Y) or oxy, is defined by Cov(X, Y) = oxy = E[(X — pxX¥ — py)] (3.50) 

Expanding Eq. (3.50), we obtain 

Cov(X, Y) = E(X Y) — E(X)E(Y) (3.51) 

If Cov(X, Y) = 0, then we say that X and Y are uncorrelated. From Eq. (3.51), we see that X and Y are uncorrelated if 

E(X Y) = E(X)E(Y) (3.52) 

Note that if X and Y are independent, then it can be shown that they are uncorrelated (Prob. 3.32), but the converse is not true in general; that is, the fact that X and Y are uncorrelated does not, in general, imply that they are independent (Probs. 3.33, 3.34, and 3.38). The correlation coefficient, denoted by p(X, Y) or pxy, is defined by 

**==> picture [283 x 24] intentionally omitted <==**

It can be shown that (Prob. 3.36) 

Note that the correlation coefficient of X and Y is a measure of linear dependence between X and Y (see Prob. 4.40). 

## 3.8 CONDITIONAL MEANS AND CONDITIONAL VARIANCES 

If (X, Y) is a discrete bivariate r.v. with joint pmf pyy(x;, y,), then the conditional mean (or conditional expectation) of Y, given that X = x,, is defined by 

**==> picture [277 x 19] intentionally omitted <==**

The conditional variance of Y, given that X = x,, is defined by 

**==> picture [343 x 19] intentionally omitted <==**

which can be reduced to 

**==> picture [282 x 18] intentionally omitted <==**

The conditional mean of X, given that Y = y,, and the conditional variance of X, given that Y = y,, are given by similar expressions. Note that the conditional mean of Y, given that X = x,, is a function of x; alone. Similarly, the conditional mean of X, given that Y = y,, is a function of y, alone. If (X, Y) is a continuous bivariate r.v. with joint pdf fyy(x, y), the conditional mean of Y, given that X = x, is defined by 

**==> picture [417 x 72] intentionally omitted <==**

86 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

which can be reduced to 

## Var(Y |x) = E(Y?|x) — [E(Y |x]? 

(3.60) 

The conditional mean of X, given that Y = y, and the conditional variance of X, given that Y = y, are given by similar expressions. Note that the conditional mean of Y, given that X = x, is a function of x alone. Similarly, the conditional mean of X, given that Y = y, is a function of y alone (Prob. 3.40). 

## 3.9 N-VARIATE RANDOM VARIABLES 

In previous sections, the extension from one r.v. to two r.v.’s has been made. The concepts can be extended easily to any number of r.v.’s defined on the same sample space. In this section we briefly describe some of the extensions. 

## A. Definitions: 

Given an experiment, the n-tuple of r.v.’s (X,, Xz, ..., X,) is called an n-variate r.v. (or n- dimensional random vector) if each X;, i= 1, 2, ..., n, associates a real number with every sample point ¢ e€ S. Thus, an n-variate r.v. is simply a rule associating an n-tuple of real numbers with every CeS, Let (X,,..., X,) be an n-variate r.v. on S. Thenits joint cdf is defined as Frys x(X1y 05 Xp)= P(X, SXy,..-, Xp SX) (3.61) 

Note that 

**==> picture [256 x 11] intentionally omitted <==**

The marginal joint cdf’s are obtained by setting the appropriate X,s to +o in Eq. (3.61). For example, 

**==> picture [322 x 31] intentionally omitted <==**

**==> picture [270 x 10] intentionally omitted <==**

**==> picture [303 x 11] intentionally omitted <==**

The probability of any n-dimensional event A is found by summing Eq. (3.65) over the points in the n-dimensional range space R, corresponding to the event A: 

**==> picture [317 x 20] intentionally omitted <==**

Properties of px, ... x,(%15 +++ Xn)? 

**==> picture [417 x 34] intentionally omitted <==**

**==> picture [418 x 70] intentionally omitted <==**

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

87 

Conditional pmf’s are defined similarly. For example, 

**==> picture [416 x 225] intentionally omitted <==**

Properties of fx, ... x(X15 +++5 Xn): 

The marginal pdf’s of one or more of the r.v.’s are obtained by integrating Eq. (3.72) appropriately. For example, 

**==> picture [316 x 56] intentionally omitted <==**

Conditional pdf’s are defined similarly. For example, 

**==> picture [321 x 26] intentionally omitted <==**

The r.v.’s X,,..., X,, are said to be mutually independent if 

**==> picture [12 x 5] intentionally omitted <==**

for the discrete case, and 

**==> picture [271 x 19] intentionally omitted <==**

for the continuous case. 

The mean (or expectation) of X, in (X,,..., X,,) is defined as 

**==> picture [376 x 45] intentionally omitted <==**

The variance of X; is defined as 

**==> picture [121 x 11] intentionally omitted <==**

(3.83) 

88 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

The covariance of X, and X; is defined as 

**==> picture [294 x 12] intentionally omitted <==**

The correlation coefficient of X; and X; is defined as py = Cov(X;,oR X;AD LOij (3.85) 0,6; 0,6; 

## 3.10 SPECIAL DISTRIBUTIONS 

## A. Multinomial Distribution: 

The multinomial distribution is an extension of the binomial distribution. An experiment is termed a multinomial trial with parameters p,, p2,.-.., Py, if it has the following conditions: 

**==> picture [417 x 53] intentionally omitted <==**

Consider an experiment which consists of n repeated, independent, multinomial trials with parameters pi, P2,-.., Py. Let X; be the r.v. denoting the number of trials which result in A;. Then (X,, X2, ..., X,) is called the multinomial r.v. with parameters (n, p,, p2, .-., P,) and its pmf is given by (Prob. 3.46) 

**==> picture [417 x 54] intentionally omitted <==**

Note that when k = 2, the multinomial distribution reduces to the binomial distribution. 

## B. Bivariate Normal Distribution: 

A bivariate r.v. (X, Y) is said to be a bivariate normal (or gaussian) r.v. if its joint pdf is given by 

**==> picture [346 x 55] intentionally omitted <==**

where 1 — p,\? ~ _ ~ pn? a(x, y)=——l-p [(*)O.. - 2H0» \(—4)oy + (=)oy | (3.89) and y,, ty, 0,’, 6,” are the means and variances of X and Y, respectively. It can be shown that p is the correlation coefficient of X and Y (Prob. 3.50) and that X and Y are independent when p = 0 (Prob, 3.49). 

## C. N-variate Normal Distribution: 

Let (X,, ..., X,) be an n-variate r.v. defined on a sample space S. Let X be an n-dimensional random vector expressed as an n x 1 matrix: 

**==> picture [230 x 36] intentionally omitted <==**

**----- Start of picture text -----**<br>
x,<br>x=|: (3.90)<br>x,<br>**----- End of picture text -----**<br>


CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

89 

Let x be an n-dimensional vector (n x | matrix) defined by 

**==> picture [417 x 206] intentionally omitted <==**

## Solved Problems 

## BIVARIATE RANDOM VARIABLES AND JOINT DISTRIBUTION FUNCTIONS 

- 3.1. Consider an experiment of tossing a fair coin twice. Let (X, Y) be a bivariate r.v., where X is the number of heads that occurs in the two tosses and Y is the number of tails that occurs in the two tosses, 

   - (a) What is the range Ry of X? 

   - (b) What is the range Ry of Y? 

   - (c) Find and sketch the range Ryy of (X, Y). 

   - (d) Find P(X = 2, Y = 0), P(X =0, Y = 2), and P(X = 1, Y = 1), The sample space S of the experiment is 

S = {HH, HT, TH, TT} 

- (a) Ry = {0, 1, 2} 

- (b) Ry = {0, 1, 2} 

- (c) Ryy = {(2, 0), (1, 1), (0, 2)} which is sketched in Fig. 3-2. 

- (da) Since the coin is fair, we have 

P(X =2, Y =0)= P{HH} =3 P(X =0,Y =2)=P(TT} =4 P(X =1, Y = 1)= P{HT, TH} =3 

**==> picture [402 x 41] intentionally omitted <==**

90 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

**==> picture [270 x 118] intentionally omitted <==**

**----- Start of picture text -----**<br>
><br>MDP» LY<br>**----- End of picture text -----**<br>


CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

91 

The region corresponding to event A is expressed by x + y < 2, which is shown in Fig. 3-3(a), that is, the region below and including the straight line x + y = 2. 

The region corresponding to event B is expressed by x? + y* < 2?, which is shown in Fig, 3-3(b), that is, the region within the circle with its center at the origin and radius 2. 

The region corresponding to event C is shown in Fig. 3-3(c), which is found by noting that {min(X, Y) <2} =(X <2) u(¥ <2) 

The region corresponding to event D is shown in Fig. 3-3(d), which is found by noting that {max(X, Y) <2} =(X <2) a(Y¥ <2) 

- 3.3. Verify Eqs. (3.7), (3.84), and (3.85). 

Since {X < co, Y < wo} = S and by Eq. (1.22), 

P(X < 0, Y < ©) = Fy,(00, 0) = P(S) = 1 

Next, as we know, from Eq. (2.8), 

P(X = —-aw)=P(Y = —w)=0 Since (X =~0, Y<y)c(X =—-a) and (X <x, Y < -—w)c(Y= —w) and by Eq. (1.27), we have 

P(X = —0, Y<y)=Fyp—o, y)=0 P(X <x, Y = —0) = Fyp{x, -0) =0 

## 3.4. Verify Eqs. (3.10) and (3.11). 

Clearly (X<x,,Y <y)=(X <x, Ys yl U(x, <X<x,,Y¥ <y) The two events on the right-hand side are disjoint; hence by Eq. (1.23), P(X <x, Y <y)=P(X<x, YS y)+ Pix, <X <x,,Y sy) or P(x, <X Sx, Y Sy)=P(X <x,,Y <5) -P(X <x, VY <y) = Fyy(X2, y) — Fry(X Y) Similarly, (X <x, Y¥ <y,)=(XSX VY Sy)U(X Sx,y,< Y Sy.) Again the two events on the right-hand side are disjoint, hence P(X <x, Y Sy.)= P(X <x, VY <y,)+P(X Sx, y, < Y < yo) or P(X Sx, ¥, < Y Sy.) = P(X <x, Y Sy.) -P(X <x, ¥ <y,) = Fyy(%, ¥2) — Fry yi) 

3.5. Verify Eq. (3.12). 

Clearly 

(x, < X¥ $x.,Y < yz =(%, < X <x, VY Sy) le, <X <X2,y, < VY Sy) The two events on the right-hand side are disjoint; hence P(x, < X 3X, Y S ya)= P(x,< X Sx, Y Sy)+ Plxy < X SxXQ,y, < Y < yo) Then using Eq. (3.10), we obtain P(x, < X Sx2,9, < Y Sy.)= Plxy < X SX, VY Sy.)-— P(x, < X SQ, VY Sy) = Fyylx2, ¥2) — Fyl%1s Y2) — (FalX2s i) — Pay, Yi] = Fyyl%z, Yo) — Pav(¥1s V2) — Fav(¥as Vi) + Fry Ys) (3.95) 

92 

MULTIPLE RANDOM VARIABLES 

(CHAP 3 

Since the probability must be nonnegative, we conclude that 

F yX2, V2) — Fyyl%, Y2) — Fryl%a, Vi) + Frey yi) 20 

ifx, > x, andy, > yy. 

3.6. Consider a function 

F(x, y) = t—e ety 0<x<w0,0Sy<ow. 0 otherwise 

Can this function be a joint cdf of a bivariate r.v. (X, Y)? 

It is clear that F(x, y) satisfies properties 1 to 5 of a cdf [Eqs. (3.5) to (3.9)]. But substituting F(x, y) in Eq. (3.12) and setting x, = y, = 2 and x, = y, = 1, we get F(2, 2) — F(, 2) — F(2, 1) + FU, b= —e )—-—(—e 3)—( —e 4) 4+ (1 —e 74) = —e7442e73 —e 27 = —(e2?-e ' <0 

Thus, property 7 [Eq. (3.12)] is not satisfied. Hence F(x, y) cannot be a joint cdf. 

3.7. Consider a bivariate r.v. (X, Y). Show that if X and Y are independent, then every event of the form (a < X < b) is independent of every event of the form (c < Y < d). 

By definition (3.4), if X and Y are independent, we have 

F yx, y) = Fy(x)F yy) 

Setting x, = a,x, =b, y, =c, and y, = din Eq. (3.95) (Prob. 3.5), we obtain Pla< X <b,c<Y <d) = Fyylb, d) — Fyya, d) — Fyy(b, 0) + Fyyla, 0) = F,(b)Fyd) — Fa)F ld) — Fy(6)F (c) + Fya)\F yc) = [Fx(b) — F(a TF yd) — Fy(e)] =Pia<X <b)P(c< Y <a) 

which indicates that event (a < X < b) and event (c < Y < @) are independent [Eq. (/.46)]. 

## 3.8. The joint cdf of a bivariate r.v. (X, Y) is given by FyxX fx, y) = (d—-e *\l-—e”) x>0,y>0,0,p8>0. Y) \s otherwise 

- (a) Find the marginal cdf’s ofX and Y. (b) Show that X and Y are independent. (c) Find P(X < 1, Y < 1), P(X < 1), P(Y > 1), and P(X > x, Y > y). 

- (a) By Eqs. (3.13) and (3.14), the marginal cdf’s of X and Y are 

**==> picture [155 x 48] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fl0) = Fv 00) = 40l1—e™ x20x<0<br>Fy(y) = Fra, n={ol-e 8 ys0y<0<br>**----- End of picture text -----**<br>


- (b) Since Fyy(x, y) = Fy{x)Fyy), X and Y are independent. 

- (c) P(X <LY <N=Fy,fl, I) =(1 — eX —e7) P(X < 1)=FyA)=U -—e 9) P(YY>N)=1-P(Y <)=1-FYlj=e? 

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

93 

By De Morgan’s law (1.15), we have 

(X >x)A(Y > y)=(X >x)U(Y > py =(X Sx) U(Y Sy) Then by Eq, (1.29), PIX> x) A (Y¥ > y= PIX <x) + P(Y Sy)—P(X Sx, Y <y) = Fy(x) + Fry) — Fxylx, y) =(l-e ™)+(1-e°”)-(1 —e7™X1 — e7®) =1-—e° *%e 

Finally, by Eq. (1.25), we obtain 

P(X >x, ¥>yb=1—P[X >x)a(Y>y]=e Ve 

- 3.9. The joint cdf of a bivariate r.v. (X, Y) is given by 

0 x<0 or y<O0 Py O<x<a, O<y<b Fyy(x,y) = 4 P2 x2a, O<y<b pP3 «=~O0Sx<a, yo2b 1 x>a, y>b 

- (a) Find the marginal cdf’s ofX and Y. 

- (b) Find the conditions on p,, p,, and p, for which X and Y are independent. 

- (a) By Eq. (3.13), the marginal cdf of X is given by 

**==> picture [147 x 90] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 x <0<br>F(x)= Fyylx, ©) = V Py O<x<a<br>1 x>a<br>Y is given by<br>0 y<0<br>Fly)= Fyl(%.y)=4p. Os y<b<br>1 y>b<br>**----- End of picture text -----**<br>


   - By Eq. (3.14), the marginal cdf of Y is given by 

- (b) For X and Y to be independent, by Eq. (3.4), we must have Fy,(x, y) = Fy(x)Fy(y). Thus, for 0 < x < a, 0<y <b, we must have p, = pp; for X and Y to be independent. 

## DISCRETE BIVARIATE RANDOM VARIABLES—JOINT PROBABILITY MASS FUNCTIONS 

3.10. Verify Eq. (3.22). 

IfX and Y are independent, then by Eq. (1.46), 

PxylX;, ¥) = P(X =x;,Y = y) = P(X = x,)P(Y = yy) = Dy(x;)Pyly;) 

- 3.11. Two fair dice are thrown. Consider a bivariate r.v. (X, Y). Let X = 0 or 1 according to whether the first die shows an even number or an odd number of dots. Similarly, let Y = 0 or 1 according to the second die. 

   - (a) Find the range Ryy of (X, Y). 

   - (b) Find the joint pmf’s of (X, Y). 

94 

MULTIPLE RANDOM VARIABLES 

(CHAP 3 

- (a) The range of (X, Y) is 

Ryy = {(0, 0), (0, 1), (1, 0), (1, 1} 

- (b) It is clear that X and Y are independent and 

## P(X =0)=P(X =1)=3=4 PLY =0)= PLY = 1)= 3 =4 Thus Pri,)= PIX =, Y=)=P(X=)P(Y=jf=4 if=O,1 

- 3.12. Consider the binary communication channel shown in Fig. 3-4 (Prob. 1.52). Let (X, Y) be a bivariate r.v., where X is the input to the channel and Y is the output of the channel. Let P(X = 0) = 0.5, P(Y = 1)X = 0) = 0.1, and P(Y = 0/X = 1) = 0.2. 

   - (a) Find the joint pmf’s of (X, Y). (b) Find the marginal pmf’s of X and Y. 

   - (c) Are X and Y independent? 

   - (a) From the results of Prob. 1.52, we found that 

P(X= 1) =1~— P(X =0)=05 P(Y =0|X =0) =09 P(Y = 1|X =1)=08 

Then by Eq. (/.41), we obtain 

P(X =0, Y = 0) = P(Y =0|X =0)P(X = 0) = 0.9(0.5) = 0.45 P(X =0, Y=1)=P(Y = 1|X =0)P(X = 0) = 0.1(0.5) = 0.05 P(X =1, Y=0) = P(Y =0{X = 1)P(X = 1) = 0.2(0.5) = 0.1 P(X =1,¥ =1)= PY =1|X =1)P(X = 1) = 0.8(0.5) =04 

Hence, the joint pmf’s of (X, Y) are 

Pxy0, 0) = 0.45 Pxy(0, 1) = 0.05 pxxl, 0) = 0.1 purl, 1) = 0.4 

- (b) By Eq. (3.20), the marginal pmf’s of X are 

      - px(0) = ¥° pyy(0, y,) = 0.45 + 0.05 = 0.5 vy 

      - px(l) = > pxy(l, vy) = 0.1 + 0.4 = 0.5 vy 

   - By Eq. (3.21), the marginal pmf’s of Y are 

      - pO) = ¥° pyy{x;, 0) = 0.45 + 0.1 = 0.55 

**==> picture [165 x 142] intentionally omitted <==**

**----- Start of picture text -----**<br>
py) = ¥ pyy(x;, 1) = 0.05 + 0.4 = 0.45<br>P(Y =01X =0)<br>0a 00<br>x . Y<br>|aee 3 {<br>P(¥Y=t!X =1)<br>Fig. 3-4 Binary communication channel.<br>**----- End of picture text -----**<br>


CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

95 

(c) Now px(0)py(0) Hence X and Y are not independent. 

px(0)py(0) = 0.5(0.55) = 0.275 # pxy(0, 0) = 0.45 

- 3.13. Consider an experiment of drawing randomly three balls from an urn containing two red, three white, and four blue balls. Let (X, Y) be a bivariate r.v. where X and Y denote, respectively, the number of red and white balls chosen. 

   - (a) Find the range of (X, Y). (b) Find the joint pmf’s of (X, Y). 

   - (c) Find the marginal pmf’s ofX and Y. (d) Are X and Y independent? 

   - (a) The range of (X, Y) is given by Rxy = {(0, 9), (0, 1), (0, 2), (0, 3), (1, 0), (1, 1), (1, 2), (2, 0), (2, I} 

(b) The joint pmf’s of (X, Y) Pxyli, J) = P(X =i, Y =j) i=0,1,2 j}=0,1, 2,3 are given as follows: rnit.or= (SIC)4\ {9 =a4 roi n= (YG)3\/4\ {9 =i18 ri. OUIG)-&3\/4 9 12 — e0=()/G)=a3 9 1 Pall)1,0) = 2\f4 9 =—12 = 2\/3\/4 9 aa24 (MG) ag Pl) C/G) 84 PxlU2Y=\ *)1 3\No //9\_\3)> ba6 Parl2, 0) = (a)!2\f4\ (:){9 “a4 Pt = (Mi)2\/3\ (3)//9 ~ 843 

which are expressed in tabular form as in Table 3.1. 

(c) The marginal pmf’s of X are obtained from Table 3.1 by computing the row sums, and the marginal pmf’s of Y are obtained by computing the column sums. Thus px(0) = i px(l) = 34 Px(2) = ua Py(0) = a py(l) = Bt py(2) = ia Py(3) = ga 

Table 3.1 pyy(i, j) 

**==> picture [108 x 77] intentionally omitted <==**

**----- Start of picture text -----**<br>
J<br>i fot|: |<br>1 | 8 | a | x } 0<br>2/8 /|a& ] 0 |} 0<br>**----- End of picture text -----**<br>


96 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

(d) Since Pxv0, 0) = ga # px(O)py(0) = a3 (32) 

X and Y are not independent. 

3.14. The joint pmf ofa bivariate r.v. (X, Y) is given by 

**==> picture [198 x 26] intentionally omitted <==**

where k is a constant. 

(a) Find the value of k. 

(b) Find the marginal pmf’s of X and Y. 

- (c) Are X and Y independent? (a) By Eq. (3.17), 

**==> picture [260 x 39] intentionally omitted <==**

Thus, k = 7g. 

(b) By Eq. (3.20), the marginal pmf’s of X are 

**==> picture [224 x 93] intentionally omitted <==**

By Eq. (3.21), the marginal pmf’s of Y are 

- (c) Now px(x;)py(y,;) # Pxy(%. y;); hence X and Y are not independent. 

3.15. The joint pmf ofa bivariate r.v. (X, Y) is given by 

**==> picture [189 x 26] intentionally omitted <==**

where k is a constant. 

- (a) Find the value of k. 

- (b) Find the marginal pmf’s ofX and Y. 

- (c) Are X and Y independent? (a) By Eq. (3.17), 

**==> picture [210 x 38] intentionally omitted <==**

Thus, k = 35. 

- (b) By Eq. (3.20), the marginal pmf’s ofX are 

**==> picture [206 x 24] intentionally omitted <==**

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

97 

## By Eq. (3.2/), the marginal pmf’s of Y are 

**==> picture [210 x 23] intentionally omitted <==**

- (c) Now 

## Pxlx,)Py(y)) = 3X7; = PxylXj, y;) 

Hence X andY are independent. 

**==> picture [427 x 278] intentionally omitted <==**

which are tabulated in Table 3.2, 

- (c) From Table 3.2, we have 

**==> picture [202 x 23] intentionally omitted <==**

- 3 

- AX > Y= > Prvli, A) = Pyy(l, 0) + Pyy(2, 0) + Pyy(3. 0) + pyy(2, 1) + pyy(3, 1) + Pyy(3, 2) i>j = sh(81+ 81 + 274+ 814+ 2749)= HS 

Table 3.2 pyy(i, j) 

**==> picture [126 x 84] intentionally omitted <==**

**----- Start of picture text -----**<br>
j<br>PPP p<br>0 | a | && | se | m<br>1 | ty | se | 3 | sh<br>2 | ) 3 | % | sh<br>3°) 4 | 4% | se | m<br>**----- End of picture text -----**<br>


98 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

PIX+¥>4)= PY pyyli, i) = Pxyl2, 3) + Pyy, 2) + Pry(3, 3) itj>4 = 3h(3 494 )= 35 Thus, PX+y<4=1-P(X+y>4=1-a35= $99 

## CONTINUOUS BIVARIATE RANDOM VARIABLES—PROBABILITY DENSITY FUNCTIONS 

3.17. The joint pdf ofa bivariate r.v. (X, Y) is given by 

**==> picture [191 x 25] intentionally omitted <==**

where k is a constant. (a) Find the value of k. (b) Find the marginal pdf’s of X and Y. (c) Are X and Y independent? (a) By Eq. (3.26), 

**==> picture [194 x 168] intentionally omitted <==**

Thus k = 4. (b) By Eq. (3.30), the marginal pdf of X is 

Since fyy(x, y) is symmetric with respect to x and y, the marginal pdf of Y is 

**==> picture [117 x 24] intentionally omitted <==**

(c) Since fyy(x, y) ALA) fy), X and Y are not independent. 3.18. The joint pdf of a bivariate r.v. (X, Y) is given by 

Fav 9) = ‘%kxy O0<x<1O<y<lotherwise 

where k is a constant. (a) Find the value of k. (b) Are X and Y independent? (c) Find P(X + Y < 1), 

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

99 

**==> picture [371 x 210] intentionally omitted <==**

**----- Start of picture text -----**<br>
yy<br>0I : 0 ' :<br>(a) (b)<br>Fig. 3-5<br>(a) The range space Ryy is shown in Fig. 3-S(a). By Eq. (3.26),<br>{ax {J-«Bs) fra. ») dx dy =k [ot [syJo 1  axay= {lo (Sorl x\ 2 Io1<br>1 y k<br>= k - =-=<br>{ dy ri 1<br>**----- End of picture text -----**<br>


Thus k = 4. 

- (b) To determine whether X and Y are independent, we must find the marginal pdf's of X and Y. By Eq. (3.30), 

By symmetry, 

**==> picture [143 x 81] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>fil) [=] \4xyady = 2x O<x<1<br>0 otherwise<br>_<br>fy) = {j2y O<y<lotherwise<br>**----- End of picture text -----**<br>


Since fyy(x, y) = SAX) f(y), X and Y are independent. 

**==> picture [425 x 116] intentionally omitted <==**

## where k is a constant. 

- (a) Find the value of k. 

- (b) Are X and Y independent? 

**==> picture [325 x 63] intentionally omitted <==**

100 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

**==> picture [116 x 108] intentionally omitted <==**

**----- Start of picture text -----**<br>
¥<br>Ry,<br>t<br>v=N<br>Xv<br>0<br>**----- End of picture text -----**<br>


Fig. 3-6 

Thus k = 8. 

(b) By Eq. (3.30), the marginal pdf of X is 

**==> picture [173 x 188] intentionally omitted <==**

By Eq, (3.31), the marginal pdf of Y is 

Since fyy(x, y) # f(x) f(y), X and Y are not independent. 

Note that if the range space Ryy depends functionally on x or y, then X and Y cannot be independent r.v.’s, 

3.20. The joint pdf of a bivariate r.v. (X, Y) is given by 

## where k is a constant. 

- (a) Determine the value of k. (b) Find the marginal pdf’s of X and Y. (c) FindPQ < X <4,0< Y <4). 

**==> picture [330 x 44] intentionally omitted <==**

Thus k = 2. 

(b) By Eq. (3.30), the marginal] pdf of X is 

**==> picture [366 x 90] intentionally omitted <==**

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

101 

**==> picture [117 x 122] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>yex<br>; 7. Ry<br>R,<br>x<br>ol<br>3<br>Fig. 3-7<br>**----- End of picture text -----**<br>


- (c) The region in the xy plane corresponding to the event (0 < X < $,0 < Y < 4) is shown in Fig, 3-7 as the shaded area R,. Then 

   - PO<X <4,0<Y <4$)=P0<X <4,0<Y<X) = {| fons y) dx dy =2 {| dx dy = 2 x area(R,) = 2(4) = 4 R, Rs 

Note that the bivariate r.v. (X, Y) is said to be uniformly distributed over the region R yxy if its pdf is _ Faves 9) = ‘6jk (x,otherwisey) € Ryy (3.96) 

where k is a constant. Then by Eq. (3.26), the contant k must be k = 1/(area of Ryy). 

3.21. Suppose we select one point at random from within the circle with radius R. If we let the center of the circle denote the origin and define X and Y to be the coordinates of the point chosen (Fig. 3-8), then (X, Y) is a uniform bivariate r.v. with joint pdf given by Sxylx, y) = ‘ok x?x2 4 + y? y? > < R? R? 

where x is a constant. 

- (a) Determine the value of k. 

- (b) Find the marginal pdf’s of X and Y. 

- (c) Find the probability that the distance from the origin of the point selected is not greater than a. 

**==> picture [30 x 152] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>Fig. 3-8<br>**----- End of picture text -----**<br>


102 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

(a) By Eq. (3.26), 

**==> picture [314 x 185] intentionally omitted <==**

**==> picture [303 x 74] intentionally omitted <==**

3.22. The joint pdf of a bivariate r.v. (X, Y) is given by ke (ex * by) x>0,y>0 Parl x, = . y) \s otherwise 

where a and b are positive constants and k is a constant. 

- (a) Determine the value of k. (b) Are X and Y independent? 

**==> picture [319 x 67] intentionally omitted <==**

Thus k = ab. 

- (b) By Eq. (3.30), the marginal pdf of X is 

fy(s) = abe * |it) ee dy =ae ™ x>0 By Eq. (3.31), the marginal pdfof Y is fy) = abe |it} e-** dx = he ** y>0 Sincefy (x. y) = Srl) f(y), X and Y are independent. 

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

103 

- 3.23. A manufacturer has been using two different manufacturing processes to make computer memory chips. Let (X, Y) be a bivariate r.v., where X denotes the time to failure of chips made by process A and Y denotes the time to failure of chips made by process B. Assuming that the joint pdf of (X, Y) is Savlx, y) = abe™"**») = x¥>0,y>0: 0 otherwise 

where a = 10-4 and b = 1.2(107*), determine P(X > Y). 

The region in the xy plane corresponding to the event (X > Y) is shown in Fig. 3-9 as the shaded area. Then 

**==> picture [243 x 83] intentionally omitted <==**

**==> picture [91 x 111] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>x<br>0<br>Fig. 3-9<br>**----- End of picture text -----**<br>


- 3.24. A smooth-surface table is ruled with equidistant parallel lines a distance D apart. A needle of length L, where L < D, is randomly dropped onto this table. What is the probability that the needle will intersect one of the lines? (This is known as Buffon's needle problem.) 

We can determine the needle’s position by specifying a bivariate r.v. (X, ©), where X is the distance from the middle point of the needle to the nearest parallel line and © is the angle from the vertical to the needle (Fig. 3-10). We interpret the statement “the needle is randomly dropped” to mean that both X and © have uniform distributions and that X and © are independent. The possible values of X are between 0 and 

**==> picture [134 x 90] intentionally omitted <==**

**----- Start of picture text -----**<br>
D<br>xX<br>D iy<br>Fig. 3-10 Buffon’s needle problem.<br>**----- End of picture text -----**<br>


104 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

D/2, and the possible values of © are between 0 and x/2. Thus, the joint pdf of (X, ©) is 

**==> picture [308 x 32] intentionally omitted <==**

From Fig. 3-10, we see that the condition for the needle to intersect a line is X < L/2 cos 6. Thus, the probability that the needle will intersect a line is 

**==> picture [253 x 80] intentionally omitted <==**

## CONDITIONAL DISTRIBUTIONS 

- 3.25. Verify Eqs. (3.36) and (3.41). 

   - (a) By Eqs. (3.33) and (3.20), 

**==> picture [156 x 87] intentionally omitted <==**

   - (b) Similarly, by Eqs. (3.38) and (3.30), 

- 3.26. Consider the bivariate r.v. (X, Y) of Prob. 3.14. 

   - (a) Find the conditional pmf’s py,x(y;|x;) and pyyy(x;| y)). 

   - (b) Find P(¥Y = 2|X = 2)and P(X =2|Y = 2). 

   - (a) From the results of Prob. 3.14, we have 

**==> picture [183 x 54] intentionally omitted <==**

Thus, by Eqs. (3.33) and (3.34), 

**==> picture [165 x 53] intentionally omitted <==**

- (b) Using the results of part (a), we obtain 

**==> picture [165 x 45] intentionally omitted <==**

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

105 

3.27. Find the conditional pmf’s py)x(y;|x,) and py,y(x;| y;) for the bivariate r.v. (X, Y) of Prob. 3.15. From the results of Prob. 3.15, we have 

**==> picture [174 x 56] intentionally omitted <==**

**----- Start of picture text -----**<br>
PxrlXis ¥) =_ ‘3J30%1,2Yj x,otherwise= 1,2;. y,=1, 2,3<br>Px(X,) = 3x; x, =1,2<br>Pyly)) = 6Y; y,=1,2,3<br>**----- End of picture text -----**<br>


Thus, by Eggs. (3.33) and (3.34), 

**==> picture [396 x 77] intentionally omitted <==**

- 3.28. Consider the bivariate r.v. (X, Y) of Prob. 3.17. 

   - (a) Find the conditional pdf’s fy;x(y| x) and fyjy(x | y)(b) Find PO < Y <43|X =1). 

   - (a) From the results of Prob. 3.17, we have 

**==> picture [252 x 163] intentionally omitted <==**

Thus, by Eqs. (3.38) and (3.39), 

(b) Using the results of part (a), we obtain 

3.29. Find the conditional pdf’sfy, x(y| x) and fy,y(x | y) for the bivariate r.v. (X, Y) of Prob. 3.18. From the results of Prob. 3.18, we have 

**==> picture [283 x 115] intentionally omitted <==**

106 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

Again note that fy;x(v 1x) = fyly) and fyyy(«|y) = fx(x), aS must be the case since X and Y are independent, as shown in Prob. 3.18. 

**==> picture [396 x 143] intentionally omitted <==**

- 3.31. The joint pdf of a bivariate r.v. (X, Y) is given by 

**==> picture [165 x 35] intentionally omitted <==**

- (a) Show that fyy(x, y) satisfies Eq. (3.26). 

(b) Find P(X > 1|Y = y). (a) We have 

**==> picture [205 x 108] intentionally omitted <==**

(b) First we must find the marginal pdf on Y. By Eq. (3.31), 

**==> picture [280 x 164] intentionally omitted <==**

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

107 

## COVARIANCE AND CORRELATION COEFFICIENTS 

3.32. Let (X, Y) be a bivariate r.v. If X and Y are independent, show that X and Y are uncorrelated. 

If (X, Y) is a discrete bivariate r.v., then by Eqs. (3.43) and (3.22), 

**==> picture [320 x 135] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(XY) = x x XV Pryl%, y;) = y > Xi Vj Px(X)py(y,)<br>vy x ypu<br>= bxi spy) | yE vipa | = E(X)E(Y)<br>If (X, Y) is a continuous bivariate r.v., then by Eqs. (3.43) and (3.32),<br>E(XY)= | | “xy favs, y) dx dy = | | xyfelx fr») dx dy<br>= | f(x) dx | yy) dy = E(X)E(Y)<br>Thus, X and Y are uncorrelated by Eq. (3.52).<br>**----- End of picture text -----**<br>


- 3.33. Suppose the joint pmf of a bivariate r.v. (X, Y) is given by 

**==> picture [155 x 22] intentionally omitted <==**

(a) Are X and Y independent? (b) Are X and Y uncorrelated? 

- (a) By Eq. (3.20), the marginal pmf’s of X are 

**==> picture [130 x 63] intentionally omitted <==**

By Eq. (3.2/), the marginal pmf’s of Y are 

py(0) = > Pyy(x;. 0) = pyy(1, 0) = 3 Py(1) = > pxvlxi, 1) = pyy(0, 1) + pxy(2, 1) = 3 and Px, 1) = 3 # px(O)py(l) = § 

Thus X and Y are not independent. (b) By Eq.s (3.45a), (3.455), and (3.43), we have 

**==> picture [178 x 76] intentionally omitted <==**

Now by Eq. (3.51), 

Cov(X, Y) = E(XY) — E(X)E(Y) = % - (1)(4) =0 

108 

MULTIPLE RANDOM VARIABLES 

(CHAP 3 

Thus, X and Y are uncorrelated. 

3.34. Let (X, Y) be a bivariate r.v. with the joint pdf 

**==> picture [265 x 117] intentionally omitted <==**

Show that X and Y are not independent but are uncorrelated. 

By Eq. (3.30), the marginal pdf of X is 

Noting that the integrand of the first integral in the above expression is the pdf of N(0; 1) and the second integral in the above expression is the variance of N(O; 1), we have 

**==> picture [177 x 69] intentionally omitted <==**

Since fxy(x, y) is symmetric in x and y, we have 

Now fxy(x, y) # Sxl) f(y), and hence X and Y are not independent. Next, by Eqs. (3.47a) and (3.47b), 

**==> picture [93 x 52] intentionally omitted <==**

since for each integral the integrand is an odd function. By Eq. (3.43), 

**==> picture [146 x 9] intentionally omitted <==**

The integral vanishes because the contributions of the second and the fourth quadrants cancel those of the first and the third. Thus, E(X Y) = E(X)E(Y), and so X and Y are uncorrelated. 

## 3.35. Let (X, Y) be a bivariate r.v. Show that 

[E(XY)]? < E(X7)E(Y?) (3.97) 

## This is known as the Cauchy-Schwarz inequality. 

Consider the expression E[(X — «Y)?] for any two r.v.s X and Y and a real variable a. This expression, when viewed as a quadratic in «, is greater than or equal to zero; that is, 

E[(X — aY)?] >0 

for any value of «. Expanding this, we obtain 

E(X?) — 2aE(X Y) + «? E(¥?) > 0 

Choose a value of « for which the left-hand side of this inequality is minimum, 

_[E(XY)] *E(Y?) 

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

109 

which results in the inequality 

**==> picture [289 x 130] intentionally omitted <==**

- 3.36. Verify Eq. (3.54). 

or 

Then 

Since pyy is a real number, this implies 

lpxyl <1 or —1< pyy <1 

- 3.37. Let (X, Y) be the bivariate r.v. of Prob. 3.12. 

   - (a) Find the mean and the variance of X. 

   - (b) Find the mean and the variance of Y. 

   - (c) Find the covariance ofX and Y. 

   - (d) Find the correlation coefficient ofX and Y. 

   - (a) From the results of Prob. 3.12, the mean and the variance ofX are evaluated as follows: 

   - . E(X) = Y. x, px) = (OMO.5) + (1)(0.5) = 0.5 E(X?) = ¥° x;?px(x,) = (0)7(0.5) + (1)7(0.5) = 0.5 oy? = E(X*) —{E(X)}* = 0.5 — (0.5)? = 0.25 

   - (b) Similarly, the mean and the variance of Y are 

**==> picture [189 x 58] intentionally omitted <==**

- (c) By Eq. (3.43), 

- E(XY) = Y Y Xi VjPxy(Xis yj) vp 

- = (0X0}0.45) + (0)(1)(0.05) + ()(O)O.1) + (1)(1)(0.4) = 0.4 

By Eq. (3.51), the covariance ofX and Y is 

Cov(X, Y) = E(XY) — E(X)E(Y) = 0.4 — (0.5X0.45) = 0.175 

- (@) By Eq. (3.53), the correlation coefficient ofX and Y is Cov(X, Y) 0.175 

- Pxy wv = =axay —————0.25X0.2475) = 0.704 

3.38. Suppose that a bivariate r.v. (X, Y) 1s uniformly distributed over a unit circle (Prob. 3.21). 

110 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

- (a) Are X and Y independent? 

- (b) Are X and Y correlated? 

**==> picture [288 x 99] intentionally omitted <==**

Since fyy(x, y) #Sx(x) f(y), X and Y are not independent. (b) By Egs. (3.47a) and (3.47b), the means of X and Y are 

**==> picture [116 x 52] intentionally omitted <==**

since each integrand is an odd function. Next, by Eq. (3.43), 

BIXY) =~ {| xy dx dy =0 x2ty2<]1 The integral vanishes because the contributions of the second and the fourth quadrants cancel those of the first and the third. Hence, E(X Y) = E(X)E(Y) = 0 and X and Y are uncorrelated. 

## CONDITIONAL MEANS AND CONDITIONAL VARIANCES 

- 3.39. Consider the bivariate r.v. (X, Y) of Prob. 3.14 (or Prob. 3.26). Compute the conditional mean and the conditional variance of Y given x; = 2. 

From Prob. 3.26, the conditional pmf py,x(y;|x;) is 

## Thus, 

**==> picture [165 x 42] intentionally omitted <==**

**==> picture [372 x 123] intentionally omitted <==**

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

111 

- 3.40. Let (X, Y) be the bivariate r.v. of Prob. 3.20 (or Prob. 3.30), Compute the conditional means E(Y |x) and E(X | y). 

From Prob. 3.30, 

**==> picture [353 x 152] intentionally omitted <==**

- 3.41. Let (X, Y) be the bivariate r.v. of Prob. 3.20 (or Prob. 3.30). Compute the conditional variances Var(Y |x) and Var(X| y). 

**==> picture [353 x 127] intentionally omitted <==**

## N-DIMENSIONAL RANDOM VECTORS 

- 3.42. Let (X,, X2,, X34, X4) be a four-dimensional random vector, where X, (k = 1, 2, 3, 4) are independent Poisson r.v.’s with parameter 2. 

   - (a) Find P(X, = 1, X, =3,X,= 2, X, = 1). 

   - (b) Find the probability that exactly one of the X,’s equals zero. 

   - (a) By Eq. (2.40), the pmf of X, is 

**==> picture [269 x 21] intentionally omitted <==**

Since the X,’s are independent, by Eq. (3.80), 

**==> picture [379 x 71] intentionally omitted <==**

112 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

**==> picture [426 x 593] intentionally omitted <==**

MULTIPLE RANDOM VARIABLES 

113 

**==> picture [39 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
CHAP. 3]<br>**----- End of picture text -----**<br>


z>0 Sz) = } i} Suva yz) dx dy = ce[©] Since fyyz(x, y, 2) =Sxo)Sy) f(z), X. Y, and Z are independent. 

## 3.45. Show that 

**==> picture [397 x 71] intentionally omitted <==**

Now, by Eq. (3.38), 

Sux, ¥) = fy x(V LX) xX) 

Substituting this expression into Eq. (3.100), we obtain Sav2lX. Ys 2) = fax. AZ| Xx, Pfr Sxl) 

## SPECIAL DISTRIBUTIONS 

## 3.46. Derive Eq. (3.87). 

**==> picture [397 x 216] intentionally omitted <==**

Thus, we obtain 

**==> picture [8 x 7] intentionally omitted <==**

**==> picture [212 x 15] intentionally omitted <==**

- 3.47. Suppose that a fair die is rolled seven times. Find the probability that 1 and 2 dots appear twice each; 3, 4, and 5 dots once each; and 6 dots not at all. 

Let (X,, X...., X6) be a six-dimensional random vector, where X, denotes the number of times | dots appear in seven rolls of a fair die. Then (X,, X,,..., X,) is a multinomial r.v. with parameters (7, p,, p2, ---, 

114 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

pg) where p,; = 3 (i = 1, 2, ..., 6). Hence, by Eq. (3.87), 

**==> picture [368 x 25] intentionally omitted <==**

**==> picture [173 x 53] intentionally omitted <==**

- 3.48. Show that the pmf of a multinomial r.v. given by Eq. (3.87) satisfies the condition (3.68); that is, DD Pree xg Xt X20 00 Xe) = 1 (3.101) 

where the summation is over the set of all nonnegative integers x,, x2,..., x, whose sum is n. The multinomial theorem (which is an extension of the binomial theorem) states that 

**==> picture [302 x 68] intentionally omitted <==**

> wherex,+x,+°''+x, =nand 

is called the multinomial coefficient, and the summation is over the set of all nonnegative integers x,, x,,..., x, whose sum is n. Thus, setting a; = p, in Eq. (3.102), we obtain 

DY YS Praeger xgXae X20 oes Xe) = (Py + Pa + + py)” = (1)" = 1 

- 3.49. Let (X, Y) be a bivariate normal r.v. with its pdf given by Eq. (3.88). 

   - (a) Find the marginal pdf’s of X and Y. 

   - (b) Show that X and Y are independent when p = 0. 

   - (a) By Eq. (3.30), the marginal pdf of X is 

**==> picture [328 x 241] intentionally omitted <==**

CHAP. 3] 

115 

## MULTIPLE RANDOM VARIABLES 

**==> picture [426 x 594] intentionally omitted <==**

116 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

which is equal to the pdf of a normal r.v. with mean py + p(oy/o,XX — fy) and variance (1 — p*)sy?. Thus, we get 

**==> picture [427 x 115] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(Y oy<br>| x) = by + p=x (x — Bx) (3.108)<br>Note that when X and Y are independent, then p = 0 and E(Y | x) = py = E(Y).<br>3,52. The joint pdf of a bivariate r.v. (X, Y) is given by<br>fobs. = 2/3nFe1 orp] =H say ty tx -x<xX,yp< co<br>(a) Find the means ofX and Y.<br>**----- End of picture text -----**<br>


- (b) Find the variances of X and Y, (c) Find the correlation coefficient ofX and Y. 

**==> picture [400 x 90] intentionally omitted <==**

Comparing the above expressions with Eqs. (3.88) and (3.89), we see that fyy(x, y) is the pdf of a bivariate normal r.v. with zy = 0, zy = 1, and the following equations: 

**==> picture [111 x 57] intentionally omitted <==**

Solving for ay?, cy”, and p, we get 

## Oy? =ay7=2 and p= 

Hence 

(a) The mean of X is zero, and the mean of Y is 1. (b) The variance of both X andY¥ is 2. 

(c) The correlation coefficient ofX and Y¥ is 4. 

3.53. Consider a bivariate r.v. (X, Y), where X and Y denote the horizontal and vertical miss distances, respectively, from a target when a bullet is fired. Assume that X and Y are independent and that the probability of the bullet landing on any point of the xy plane depends only on the distance of the point from the target. Show that (X, Y) is a bivariate normal r.v. 

From the assumption, we have 

Sev ¥) =Se00 L(y) = glx? + y?) (3.109) 

for some function g. Differentiating Eq. (3.109) with respect to x, we have 

S xO fly) = 2xg(x? + y?) (3.110) 

Dividing Eq. (3.110) by Eq. (3.109) and rearranging, we get 

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

117 

**==> picture [237 x 22] intentionally omitted <==**

Note that the left-hand side of Eq. (3.1/1) depends only on x, whereas the right-hand side depends only on x? + y*; thus 

**==> picture [281 x 109] intentionally omitted <==**

where c is a constant. Rewriting Eq. (3./12) as 

and integrating both sides, we get 

where a and k are constants. By the properties of a pdf, the constant ¢ must be negative, and setting c = —1/o7, we have 

ful) = ke 8120 

**==> picture [241 x 39] intentionally omitted <==**

In a similar way, we can obtain the pdfof Y as 

**==> picture [24 x 8] intentionally omitted <==**

Since X and Y are independent, the joint pdf of (X, Y) is 

Suy(X, } (x2 ++ y2)202)y2 y) =frlx) fry) = notnO ex? 

which indicates that (X, Y) is a bivariate normal r.v. 

3.54. Let (X,, Xz,..., X,) be an n-variate normal r.v. with its joint pdf given by Eq. (3.92). Show that if the covariance of X,; and X; is zero for i # j, that is, 

**==> picture [270 x 156] intentionally omitted <==**

**----- Start of picture text -----**<br>
Cov(X;,X) =6;,= o;?4. i=j: 3.114<br>the covariance matrix K becomes<br>a2 0 - O<br>K=] 0. 67: +.; O. (3.115)<br>0 0 : 62<br>|det K |"? = o,0,-+-6, = []o; (3.116)<br>i=1<br>**----- End of picture text -----**<br>


then X,,X,,..., X, are independent. 

From Eq. (3.94) with Eq. (3.114), the covariance matrix K becomes 

It therefore follows that 

and 

118 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

**==> picture [297 x 87] intentionally omitted <==**

Then we can write 

**==> picture [398 x 172] intentionally omitted <==**

where 

Thus we conclude that X,, X2,..., X,, are independent. 

## Supplementary Problems 

- 3.55. Consider an experiment of tossing a fair coin three times. Let (X, Y) be a bivariate r.v., where X denotes the number of heads on the first two tosses and Y denotes the number of heads on the third toss. 

   - (a) Find the range of X. 

   - (b) Find the range of Y. 

   - (c) Find the range of (X, Y). 

   - (d) Find (i) P(X < 2, Y < 1); (ii) P(X < 1, Y < 1); and (iii) P(X <0, Y < 0). 

   - Ans. (a) Ry = {0, 1, 2} (b) Ry = (0, |} 

      - (c) Rey = {(0, 0), (0, 1), (1, 0), (1, 1), (2, 0), (2, 1} (d) (i) P(X <2, Y < 1)=1; (ii) P(X <1, Y < 1) = 3}; and (iii) P(X <0, Y <0) =% 

- 3.56. Let Fyy(x, y) be a joint cdf ofa bivariate r.v. (X, Y). Show that 

## P(X >a, Y >c)=1— F,(a) — Fy(c) + Fyy(a, c) 

where F(x) and Fy(y) are marginal cdf’s of X and Y, respectively. 

Hint: Set x, = 4, y, =c¢, and x, = y, = & in Eq. (3.95) and use Eqs. (3.13) and (3.14). 

CHAP. 3} 

MULTIPLE RANDOM VARIABLES 

119 

**==> picture [319 x 39] intentionally omitted <==**

**----- Start of picture text -----**<br>
3.57. Let the joint pmf of (X, Y) be given by<br>Pxvl%is )) =_ \sSk(x,+ yy) x;otherwise= 1, 2,3; y;=1,2<br>**----- End of picture text -----**<br>


where k is a constant. 

(a) Find the value of k. (b) Find the marginal pmf’s ofX and Y, Ans, (a) k= (b) px(x)) = a7(2x, +3) x, = 1,2, 3 pry) = (6+ 3y,)) yy = 1,2 

3.58. The joint pdf of (X, Y) is given by 

> Fxfeslx fer= VQ otherwisex>O0,y>0 where k is a constant. (a) Find the value of k. (b) Find P(X > 1, Y <1), P(X < Y), and P(X < 2). Ans. (a) k=2 (b) P(X >1,¥ <t)=e7! —e°3 0.318; P(X < Y)=4;P(X < 2)=1—e°? 0,865 

3.59. Let (X, Y) be a bivariate r.v., where X is a uniform r.v. over (0, 0.2) and Y is an exponential r.v, with parameter 5, and X and Y are independent. 

(a) Find the joint pdf of (X, Y). (b) Find P(Y < X). Ans.ms. y= 25e~ (5) 0<x<02,y>0. (a) far ¥) ‘o otherwise (b) PLY < X) =e"! = 0.368 

3.60. Let the joint pdf of (X, Y) be given by 

> Farle, y) = ioxe FD ysotherwise Oy>0 

(a) Show that f,{x, y) satisfies Eq. (3.26). (b) Find the marginal pdf’s of X and Y. Ans, (b) fix)=e * x>0 1 fly) =———Otie 7? 0 

3.61. The joint pdf of (X, Y) is given by 

**==> picture [185 x 22] intentionally omitted <==**

where k is a constant. 

(a) Find the value of k. 

(b) Find the marginal pdf’s ofX and Y. Ans, (a) k= 

120 

MULTIPLE RANDOM VARIABLES 

[CHAP 3 

(b) fx(x) = 4 x7(4 — 3x) O<x<2 (xy)za(4 — y)y? O<y<2 Sold) = \(az)5(4 — XB — ay?) 2<y<4 0 otherwise pdf of (X, Y) is given by favs y=_ {°fxye 2 xotherwiseSO, y>0 

3.62. The joint pdf of (X, Y) is given by 

(a) Find the marginal pdf’s of X and Y. (b) Are X and Y independent? Ans, (a) fy(x) = xe7?? x>0 fi) = ye"? yy > 0 (b) Yes 

3.63. The joint pdf of (X, Y) is given by 

   - far Y= {ée7 & ty) x>O0y>0otherwise 

- (a) Are X and Y independent? 

(b) Find the conditional pdf’s ofX and Y. Ans. (a) Yes (6) fxyy(xty) = eo * x>0 fyurylx)=e"> yy > 0 

3.64, The joint pdf of (X, Y) is given by 

**==> picture [114 x 24] intentionally omitted <==**

(a) Find the conditional pdf’s of Y, given that X = x. (b) Find the conditional cdf’s of Y, given that X = x. Ans. (a) fyxlylx)=e*” yax (6) Fyix(ylx) = {0 Ler ysxsx 

## 3.65. | Consider the bivariate r.v. (X, Y) of Prob. 3.14. 

(a) Find the mean and the variance of X. 

- (b) Find the mean and the variance of Y. 

- (c) Find the covariance ofX and Y. (d) Find the correlation coefficient ofX and Y. Ans, (a) E(X) = 23, Var(X) = xa (b) E(Y) = 43, Var(Y) = (c) CowX, Y)= —rex (d) p= —0.025 

3.66. Consider a bivariate r.v. (X, Y) with joint pdf 

Sarl y) = ye1 7 F722) —o<x,y< 0 2no 

Find P[(X, Y)|x? + y? <a?]. 

CHAP. 3] 

MULTIPLE RANDOM VARIABLES 

121 

Ans. 1 — e@7 724) 

**==> picture [425 x 103] intentionally omitted <==**

- (a) Find the means and variances of X and Y. 

- (b) Find the correlation coefficient of X and Y. 

Ans. (a) py = py =0 0x? =oy' =1 (6) p=% 

- 3.69. Let (X, Y, Z) be a trivariate r.v., where X, Y, and Z are independent and each has a uniform distribution over (0, 1). Compute P(X > Y > Z). 

Ans. 4 

# Functions of Random Variables, Expectation, Limit Theorems 

## 41 INTRODUCTION 

In this chapter we study a few basic concepts of functions of random variables and investigate the expected value of a certain function of a random variable. The techniques of moment generating functions and characteristic functions, which are very useful in some applications, are presented. Finally, the laws of large numbers and the central limit theorem, which is one of the most remarkable results in probability theory, are discussed. 

## 4.2 FUNCTIONS OF ONE RANDOM VARIABLE 

## A. Random Variable g(X): 

Given ar.v. X and a function g(x), the expression 

Y = g(X) (4.1) 

defines a new r.v. Y. With y a given number, we denote Dy the subset of Ry (range of X) such that g(x) < y. Then 

(Y < y) =[o(X) Ss y] =(X € Dy) (4.2) where (X € Dy) is the event consisting of al] outcomes ¢ such that the point X(¢) e Dy. Hence Fy(y) = P(Y < y) = Plo(X) < y] = P(X € Dy) (4.3) If X is a continuous r.v. with pdf f,(x), then Fy) = |Dy Ix(x) dx (4.4) 

## B. Determination off(y) from /{{x): 

Let X be a continuous r.v. with pdf f;(x). If the transformation y = g(x) is one-to-one and has the inverse transformation 

**==> picture [285 x 59] intentionally omitted <==**

then the pdf of Y is given by (Prob. 4.2) 

Note that if g(x) is a continuous monotonic increasing or decreasing function, then the transformation y = g(x) is one-to-one. If the transformation y = g(x) is not one-to-one, f(y) is obtained as follows: Denoting the real roots of y = g(x) by x,, that is, 

**==> picture [118 x 9] intentionally omitted <==**

**==> picture [17 x 9] intentionally omitted <==**

122 

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

123 

**==> picture [416 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
then fly) = » aex (4.8)<br>**----- End of picture text -----**<br>


where g’(x) is the derivative of g(x). 

4.3. FUNCTIONS OF TWO RANDOM VARIABLES 

A. One Function of Two Random Variables: 

Given two r.v.’s X and Y and a function g(x, y), the expression 

Z=@q(X, Y) (4.9) 

defines a new r.v. Z. With z a given number, we denote D, the subset of Ryy [range of (X, Y)] such that g(x, y) < z. Then 

(Z < z) = [9(X, Y) sz] = (X, YN e Dz} (4.10) 

where {(X, Y) € Dz} is the event consisting of all outcomes ¢ such that the point {X(0), Y(0)} € Dz. Hence 

**==> picture [416 x 127] intentionally omitted <==**

B. Two Functions of Two Random Variables: 

defines two new r.v.’s Z and W. With z and w two given numbers, we denote Dzy the subset of Ryy [range of (X, Y)] such that g(x, y) < z and A(x, y) < w. Then 

**==> picture [341 x 11] intentionally omitted <==**

where {(X, Y) € Dzy} is the event consisting of all outcomes ¢ such that the point {X(Q), Y(Q} € Dzy. Hence 

**==> picture [334 x 83] intentionally omitted <==**

In the continuous case, we have 

## Determination offzy(z, w) from fix, y): 

Let X and Y be two continuous r.v.’s with joint pdf fyy(x, y). If the transformation 

**==> picture [417 x 44] intentionally omitted <==**

124 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS [CHAP. 4 

then the joint pdf ofZ and W is given by 

Fawlz, w) = fr, YJ ym" (4.19) 

where x = q(z, w), y = r(z, w), and 

**==> picture [91 x 50] intentionally omitted <==**

**----- Start of picture text -----**<br>
dg ag| [oe a<br>0x oy Ox oy<br>**----- End of picture text -----**<br>


which is the jacobian of the transformation (4.17). If we define 

aq aq] fax ax dz aw 0z Ow then | J(z, w)| = | d(x, y)|7? (4.22) 

and Eq. (4.79) can be expressed as 

**==> picture [289 x 15] intentionally omitted <==**

## 4.4 FUNCTIONS OF 2 RANDOM VARIABLES 

## A. One Function of 2 Random Variables: 

Given nr.v.’s X,,..., X, and a function g(x,,..., x,), the expression 

Y =@(X,,..., X,) (4.24) 

defines a new r.v. Y. Then 

**==> picture [417 x 57] intentionally omitted <==**

**==> picture [306 x 26] intentionally omitted <==**

B. » Functions of n Random Variables: When the joint pdf of nr.v.’s X,,..., X,, is given and we want to determine the joint pdf of n r.v.’s Y,,.--, ¥,, where 

**==> picture [248 x 101] intentionally omitted <==**

the approach is the same as for two r.v.’s. We shall assume that the transformation 

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

125 

is One-to-one and has the inverse transformation 

**==> picture [76 x 10] intentionally omitted <==**

**==> picture [22 x 10] intentionally omitted <==**

**==> picture [426 x 120] intentionally omitted <==**

**----- Start of picture text -----**<br>
Xn = hve rey Yn)<br>Then the joint pdf of Y,,..., ¥, is given by<br>Sty, ™ yAY 1» tats y,) = fy, aa xX 15 trey Xn) I(x 4, erty x)? (4.31)<br>Ox, Ox,<br>where |Care? ae cr! (4.32)<br>Ox Ox,<br>**----- End of picture text -----**<br>


which is the jacobian of the transformation (4.29). 

## 45 EXPECTATION 

A. Expectation of a Function of One Random Variable: 

The expectation of Y = g(X) is given by 

**==> picture [327 x 55] intentionally omitted <==**

**----- Start of picture text -----**<br>
Y g(x)px(x,) (discrete case)<br>E(Y) = E{g(X)] = (4.33)<br>{ G(x) f(x) dx (continuous case)<br>**----- End of picture text -----**<br>


B. Expectation of a Function of More than One Random Variable: 

**==> picture [418 x 244] intentionally omitted <==**

## C. Linearity Property of Expectation: 

126 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS [CHAP. 4 

## D. Conditional Expectation as a Random Variable: 

In Sec. 3.8 we defined the conditional expectation of Y given X = x, E(Y| x) [Eq. (3.58)], which is, in general, a function of x, say H(x). Now A(X) is a function of the r.v. X; that is, 

H(X) = E(Y | X) (4.38) 

Thus, E(Y |X) is a function of the r.v. X. Note that E(Y | X) has the following property (Prob. 4.38): E{E(Y| X)] = E(Y) (4.39) 

4.6 MOMENT GENERATING FUNCTIONS 

A. Definition: 

The moment generating function of a r.v. X is defined by 

**==> picture [337 x 152] intentionally omitted <==**

where ¢ is a real variable. Note that M,(t) may not exist for all r.v.’s X. In general, M(t) will exist only for those values of t for which the sum or integral of Eq. (4.40) converges absolutely. Suppose that M,(t) exists. If we express e'* formally and take expectation, then 

and the kth moment of X is given by 

## where 

**==> picture [287 x 43] intentionally omitted <==**

## B. Joint Moment Generating Function: 

**==> picture [401 x 29] intentionally omitted <==**

**==> picture [418 x 140] intentionally omitted <==**

127 

## CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

**==> picture [354 x 42] intentionally omitted <==**

**----- Start of picture text -----**<br>
from which the various moments can be computed. If X,,..., X,, are independent, then<br>Mx, . xtr. a t,) = Efe Feb aXnyy = E(e!*) wan elrXn)<br>= E(e'®!) --- E(e™*) = My (t,) ++ My, (ta)<br>**----- End of picture text -----**<br>


**==> picture [22 x 14] intentionally omitted <==**

**----- Start of picture text -----**<br>
(4.49)<br>**----- End of picture text -----**<br>


C. Lemmas for Moment Generating Functions: 

Two important lemmas concerning moment generating functions are stated in the following: Lemma 4.1: If two rvs have the same moment generating functions, then they must have the same distribution. 

Lemma 4.2: 

4.2: Given cdfs F(x), F,(x), F(x), ... with corresponding moment generating functions M(t), M,(t), M,(t),..., then F,(x) > F(x) if M,(t) > M(t). 

## 4.7 CHARACTERISTIC FUNCTIONS 

## A. Definition: 

The characteristic function of a r.v. X is defined by 

**==> picture [417 x 389] intentionally omitted <==**

**----- Start of picture text -----**<br>
¥ e/*ipy(x)) (discrete case)<br>Y x(@) = E(e!?*) = (4.50)<br>{ e* f(x) dx (continuous case)<br>where w is a real variable andj = ./ —1. Note that ‘¥,(@) is obtained by replacing t in M(t) by jw if<br>M,(t) exists. Thus, the characteristic function has all the properties of the moment generating func-<br>tion. Now<br>aon =] 5 e*pgla)| =F le*psteal = 5 peu) = 1 <<br>for the discrete case and<br>|¥(o)| = | 3% f(x) dx | <| |e floc) dx| -| fy) dx = 1 < co<br>for the continuous case. Thus, the characteristic function ‘Y,(@) is always defined even if the moment<br>function M(t) is not (Prob. 4.58). Note that ‘P y(w) of Eq. (4.50) for the continuous case is the Fourier<br>transform (with the sign ofj reversed) of f(x). Because of this fact, if ¥y(w) is known, fy(x) can be<br>found from the inverse Fourier transform; that is,<br>f(x) = on1  { {* Yy(wje/°*;  dw (4.51)<br>Joint Characteristic Functions:<br>The joint characteristic function ¥ y(@), @,) of two r.v.’s X and Y is defined by<br>WY xy(@,, @2) = Eek ern]<br>SY ellos2 xi, Vad) (discrete case)<br>ik<br>= (4.52)<br>| | elixto2y f(x, y)dx dy (continuous case)<br>where w, and @, are real variables.<br>**----- End of picture text -----**<br>


## B. Joint Characteristic Functions: 

128 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

The expression of Eq. (4.52) for the continuous case is recognized as the two-dimensional Fourier transform (with the sign ofj reversed) of fy (x, y). Thus, from the inverse Fourier transform, we have Sev y) = (2np2rt] |oeis 3) |—pe)oc Pyl@,, wae HO?”. da, dws (4.53) From Eqs. (4.50) and (4.52), we see that ¥ (a) = Py(a, 9) Py(w) = ¥y(0, w) (4.54) which are called marginal characteristic functions. Similarly, we can define the joint characteristic function ofn r.v.’s X,,..., X,, by Wy, . x,(Q1 wees ,) _ E[e#or®s Fort onXa)) (4.55) As in the case of the moment generating function, if X,,..., X,, are independent, then Pye x(@1, --+5 On) = Py (@,) -++ By(o,) (4.56) 

## C. Lemmas for Characteristic Functions: 

As with the moment generating function, we have the following two lemmas: 

Lemma 4.3: A distribution function is uniquely determined by its characteristic function. 

Lemma 4.4: Given cdfs F(x), F,(x), F2(x), ... with corresponding characteristic functions 'P(w), ¥ \(@), P(e), ..., then F(x) > F(x) at points of continuity of F(x) if and only if ¥,(@) > ‘P(@) for every @. 

## 48 THE LAWS OF LARGE NUMBERS AND THE CENTRAL LIMIT THEOREM A. The Weak Law of Large Numbers: 

**==> picture [416 x 87] intentionally omitted <==**

Then, for any ¢ > 0, 

Equation (4.58) is known as the weak law of large numbers, and X,, is known as the sample mean. 

## B. The Strong Law of Large Numbers: 

Let X,,..., X, be a sequence of independent, identically distributed r.v.’s each with a finite mean E(X,) = wu. Then, for any ¢ > 0, (tim |X, ~ ul > e) =0 (4.59) where X, is the sample mean defined by Eq. (4.57). Equation (4.59) is known as the strong law of large numbers. 

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

129 

Notice the important difference between Eqs. (4.58) and (4.59). Equation (4.58) tells us how a sequence of probabilities converges, and Eq. (4.59) tells us how the sequence of r.v.’s behaves in the limit. The strong law of large numbers tells us that the sequence (X,,) is converging to the contant yp. 

## C. The Central Limit Theorem: 

**==> picture [416 x 79] intentionally omitted <==**

where X, is defined by Eq. (4.57). Then the distribution of Z, tends to the standard normal as n > 00; that is, 

**==> picture [242 x 9] intentionally omitted <==**

or 

**==> picture [274 x 11] intentionally omitted <==**

where @(z) is the cdf of a standard normal r.v. [Eq. (2.54)]. Thus, the central limit theorem tells us that for large n, the distribution of the sum S, = X, +--- + X, is approximately normal regardless of the form of the distribution of the individual] X,'s. Notice how much stronger this theorem is than the laws of large numbers. In practice, whenever an observed r.v. is known to be a sum of a large number of r.v.’s, then the central limit theorem gives us some justification for assuming that this sum is normally distributed. 

## Solved Problems 

## FUNCTIONS OF ONE RANDOM VARIABLE 

4.1. If X is N(u; o7), then show that Z = (X — p)/o is a standard normal r.v.; that is, N(0; 1). 

The cdf of Z is 

**==> picture [294 x 95] intentionally omitted <==**

130 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

**==> picture [13 x 13] intentionally omitted <==**

**----- Start of picture text -----**<br>
and<br>**----- End of picture text -----**<br>


**==> picture [103 x 25] intentionally omitted <==**

which indicates that Z = N(Q; 1). 

## 4.2. Verify Eq. (4.6). 

Assume that y = g(x) is a continuous monotonically increasing function [Fig. 4-!(a)]. Since y = g(x) is monotonically increasing, it has an inverse that we denote by x = g7 '(y) = h(y). Then Fy{y) = P(Y < y) = P[X < hiy)] = FyLAty)] (4.63) and d d Sly) = dy Fy(y) = dy {Fx[h(y)]} 

## and 

Applying the chain rule of differentiation to this expression yields 

**==> picture [84 x 21] intentionally omitted <==**

which can be written as 

**==> picture [256 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
SAY) dx<br>= Sxl) dy x = h(y) (4.64)<br>**----- End of picture text -----**<br>


Ify = g(x) is monotonically decreasing [Fig. 4.1(b)], then 

## Thus, 

**==> picture [288 x 38] intentionally omitted <==**

In Eq. (4.66), since y = g(x) is monotonically decreasing, dy/dx (and dx/dy) is negative. Combining Eqs. (4.64) and (4.66), we obtain 

dx dh(y) 

which is valid for any continuous monotonic (increasing or decreasing) function y = g(x). 

- 4.3. Let X be ar.v. with cdf Fy(x) and pdf fy(x). Let Y = aX + b, where a and b are real constants and a #0. 

   - (a) Find the cdf of Y in terms of Fy(x). 

**==> picture [342 x 149] intentionally omitted <==**

**----- Start of picture text -----**<br>
y y<br>v= Q(x)<br>os ee y= g(x)<br>x ae x<br>0 4, =A(y) 0 x, =Aly,)<br>(a) (b)<br>**----- End of picture text -----**<br>


Fig. 4-1 

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

131 

**==> picture [343 x 95] intentionally omitted <==**

**----- Start of picture text -----**<br>
¥bo-s5 me=b eee Bed<br>y=axtb<br>t Xx . x<br>OF ye Yb x= rb 0<br>a a<br>a>0O a<0<br>(a) (b)<br>**----- End of picture text -----**<br>


Fig. 4-2 

- (b) Find the pdf of Y in terms off,(x). (a) Ifa> 0, then [Fig. 4-2(a)] 

**==> picture [312 x 24] intentionally omitted <==**

Ifa < 0, then [Fig. 4-2(b)] 

**==> picture [398 x 219] intentionally omitted <==**

Note that Eq. (4.70) can also be obtained by differentiating Eqs. (4.67) and (4.69) with respect to y. 

44. Let ¥Y = aX + b. Determine the pdf of Y, if X is a uniform r.v. over (0, 1). The pdf of X is [Eq. (2.44)] 

Then by Eq. (4.70), we get 

**==> picture [283 x 74] intentionally omitted <==**

132 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

**==> picture [357 x 166] intentionally omitted <==**

**----- Start of picture text -----**<br>
¥ ¥<br>i yeaxtb<br>R |<br>, b yvrax+b<br>b1<br>i ath<br>v x<br>o|“————’ I 0} 1<br>Ry Ry<br>a> a<Q<br>(a) (b)<br>Fig. 4-3<br>**----- End of picture text -----**<br>


The range Ry is found as follows: From Fig. 4-3, we see that For a > 0: Ry = {y:b<y<a+b} For a < 0: Ry ={y:at+tbh<y<b} 

45. Let Y =aX +b. Show that if X = N(u; 0”), then Y = N(ap + 5; a?o’), and find the values of a and b so that Y = N(O; 1). 

Since X = N(u; 07), by Eq. (2.52), 

Hence, by Eq. (4.70), 

**==> picture [290 x 96] intentionally omitted <==**

which is the pdf of N(ayz + b; a?o?). Hence, Y = N(ap + b; a2o7). Next, let az + 6 = 0 and a’o? = 1, from which we get a = 1/o and b = —y/o. Thus, Y = (X — p)/a is N(O; 1) (see Prob. 4.1). 

- 4.6. Let X bear. with pdf f,(x). Let Y = X*. Find the pdf of Y. 

The event A =(Y < y) in Ry is equivalent to the event B =(-Jy <X< /y) in Ry (Fig. 4-4). If y <0, then 

> Fly)= P(Y <y)=90 

and f(y) = 0. Ify > 0, then 

**==> picture [398 x 85] intentionally omitted <==**

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

133 

**==> picture [274 x 128] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>yex<br>y<br>i|<br>=-vy 0 x= vy<br>Fig. 4-4<br>**----- End of picture text -----**<br>


## Alternative Solution: 

If y < 0, then the equation y = x? has no real solutions, hence f,(y) = 0. If y > 0, then y = x? has two solutions, x, = Jy and x,= —/y. Now, y = g(x) = x? and g(x) = 2x. Hence, by Eq. (4.8), 

fo) = el92/91 t+ i(-V/9. yy» > 0 0 y<0 4.7. Let Y = X?. Find the pdf of Y ifX = N(O; 1). Since X = N(0; 1) Sx)[=] 1 el? J 2n Since f(x) is an even function, by Eq. (4.74), we obtain ]] = fi) = 4/9 fi =e"?J/2ny » ys 0 (4.75) 0 y<0 48. Let Y = X?. Find and sketch the pdfof Y if X is a uniform r.v. over (—1, 2). The pdf ofX is [Eq. (2.44)] [Fig. 4-5(a)] 

**==> picture [277 x 190] intentionally omitted <==**

In this case, the range of Y is (0, 4), and we must be careful in applying Eq. (4.74). When 0 < y < 1, both Jy and —/Sy are in Ry =(—1, 2), and by Eq. (4.74), 

which is sketched in Fig. 4-S(b). 

134 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

**==> picture [378 x 325] intentionally omitted <==**

4.9. Let Y = e*. Find the pdf of Y if X is a uniform r.v. over (0, 1). The pdf ofX is 

The cdf of Y is 

## Thus 

Alternative Solution: 

The function y= g(x) =e” is a continuous monotonically increasing function. Its inverse is x = g7'(y) = h(y) = In y. Thus, by Eq. (4.6), we obtain 

or 

**==> picture [215 x 78] intentionally omitted <==**

4.10. Let Y = e*. Find the pdf of Y ifX = N(u; 0°). The pdf ofX is [Eq. (2.52)] 

**==> picture [397 x 89] intentionally omitted <==**

Thus, using the technique shown in the alternative solution of Prob. 4.9, we obtain 

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

135 

## 4.11. 

Let Y = tan X. Find the pdf of Y if X is a uniform r.v. over (— 2/2, 2/2). 

The cdf of X is [Eq. (2.45)] 

**==> picture [336 x 142] intentionally omitted <==**

Then the pdf of Y is given by 

Note that the r.v. Y is a Cauchy r.v. with parameter 1. 

- 4.12. Let X be a continuous r.v. with the cdf Fy(x). Let Y = F,(X). Show that Y is a uniform r.v. over (0, 1). 

**==> picture [398 x 61] intentionally omitted <==**

Hence, Y is a uniform r.v. over (0, 1). 

- 4.13. Let Y be a uniform r.v. over (0, 1). Let F(x) be a function which has the properties of the cdf of a continuous r.v. with F(a) = 0, F(b) = 1, and F(x) strictly increasing for a < x < 6, where a and b could be — co and oo, respectively. Let ¥ = F~1(¥). Show that the cdf ofX is F(x). 

Fy(x) = P(X <x) = P[F~(Y) < x] 

Since F(x) is strictly increasing, F~'(Y) < x is equivalent to Y < F(x), and hence 

Fy(x) = P(X < x)= PLY < F(x)] 

NowY is a uniform r.v. over (0, 1), and by Eq. (2.45), 

- Fy)=P(Y¥<y)=y O<y<l 

and accordingly, 

F(x) = P(X < x) = PLY < F(x)] = F(x) 0< F(x) <1 

Note that this problem is the converse of Prob. 4.12. 

136 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

**==> picture [427 x 265] intentionally omitted <==**

**----- Start of picture text -----**<br>
4.14, Let X be a continuous r.v. with the pdf<br>Ix) = ‘5e* x>0x<0<br>Find the transformation Y = g(X) such that the pdf of Y is<br>Sy) a a 0 <y< 1<br> = 9 2/y<br>0 otherwise<br>The cdf of X is<br>F(x) x e> dé l-e* x>0<br> = [Ln dg = L0 - \p 0<br>Then from the result of Prob. 4.12, the r.v. Z = | — e~* is uniformly distributed over (0, 1). Similarly, the<br>cdf of Y is<br>Fy»)= 0[x440 —F2/0 an ={y? O<y<lotherwisevs<br>and the rv. W = JY is uniformly distributed over (0, 1). Thus, by setting Z = W, the required transfor-<br>mation is Y =(1 — e7*)?.<br>**----- End of picture text -----**<br>


## FUNCTIONS OF TWO RANDOM VARIABLES 

- 4.15. Consider Z = X + Y. Show that if X and Y are independent Poisson r.v.’s with parameters A, and A,, respectively, then Z is also a Poisson r.v. with parameter A, + A,. 

We can write the event 

**==> picture [140 x 19] intentionally omitted <==**

**----- Start of picture text -----**<br>
(X+ Y =n)= \) (X =i, Y =n—i)<br>i=0<br>**----- End of picture text -----**<br>


**==> picture [398 x 126] intentionally omitted <==**

which indicates that Z = X + Y is a Poisson r.v. with 4, + A. 

4.16. Consider two r.v.’s X and Y with joint pdf fyy(x, y). Let Z = X + Y. 

- (a) Determine the pdf of Z. (b) Determine the pdf ofZ if X and Y are independent. 

CHAP. 4] 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

137 

**==> picture [126 x 138] intentionally omitted <==**

**----- Start of picture text -----**<br>
¥<br>z<br>LD» X+y=z<br>Yj ve<br>YI.Ly Yj<br>Fig. 4-6<br>**----- End of picture text -----**<br>


(a) The range Rz ofZ corresponding to the event (Z < z) =(X + Y < z) is the set of points (x, y) which lie on and to the left of the line z = x + y (Fig. 4-6). Thus, we have 

**==> picture [380 x 115] intentionally omitted <==**

**----- Start of picture text -----**<br>
Fz)=P(X+ Y¥<zj= | fl Sal y) “| dx (4.78)<br>The fde=< F42)=| | 1 fers y)naydy | laddx<br>n )=7FO=) lal. xy(X,<br>= { Sxy% z — x) dx (4.79)<br>If X X and Y are independent, then Eq. (4.79) reduces to<br>S,{2) = { Sx) fz — x) dx (4.80a)<br>**----- End of picture text -----**<br>


(b) If X X and Y are independent, then Eq. (4.79) reduces to 

**==> picture [380 x 49] intentionally omitted <==**

**----- Start of picture text -----**<br>
The integral on the right-hand side of Eq. (4.80a) is known as a convolution off,(z) and f,{z). Since the<br>convolution is commutative, Eq. (4.80a) can also be written as<br>Sd) = { Fy) fidz — y) dy (4.80)<br>**----- End of picture text -----**<br>


4.17. Using Eqs. (4.19) and (3.30), redo Prob. 4.16(a); that is, find the pdf ofZ = X + Y. Let Z=X+ Y and W = X. The transformation z = x+y, w=x has the inverse transformation x =w,y=z —w,and 

**==> picture [262 x 129] intentionally omitted <==**

**----- Start of picture text -----**<br>
dz oz<br>JOM Tayax awdy |i|[7 I<br>ox oy<br>obtain<br>Sawh2, ) = fyylw, Z - w)<br>we get<br>f(z) = | Saw(z, w) dw = | Sxy(w, 2 — w) dw = | SxylX, 2 — x) dx<br>**----- End of picture text -----**<br>


By Eq. (4.19), we obtain 

Hence, by Eq. (3.30), we get 

4.18. Suppose that X and Y are independent standard normal r.v.’s. Find the pdf of Z = X + Y. 

138 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS [CHAP. 4 

**==> picture [322 x 593] intentionally omitted <==**

with the change of variables u = J2x - 2/./2. Since the integrand is the pdf of N(0; 1), the integral is equal to unity, and we get fa2) = ] 42 og1 UIP a/ 20 J2 af 2n /2 which is the pdf of N(0; 2). Thus, Z is a normal r.v. with zero mean and variance 2. 

- 4.19. Let X and Y be independent uniform r.v.’s over (0, 1). Find and sketch the pdf of Z = X + Y. Since X and Y are independent, we have 

CHAP. 4] 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

139 

**==> picture [366 x 239] intentionally omitted <==**

**----- Start of picture text -----**<br>
z<br>2-2<br>“—<br>J I<br>ayG<br>SeWs x KO x<br>Oo ; | ) | z<br>(a) (b)<br>Lz)<br>A °<br>0| 2<br>(¢)<br>Fig. 4-7<br>**----- End of picture text -----**<br>


which is sketched in Fig. 4-7(c). Note that the same result can be obtained by the convolution off,(z) and Sy(2). 

- 4.20. Let X and Y be independent gamma r.v.’s with respective parameters (a, 4) and (B, 4). Show that Z =X +Yisalsoa gammatr.yv. with parameters (a + 8, A). 

From Eq. (2.76) (Prob. 2.24), 

**==> picture [303 x 200] intentionally omitted <==**

The range of Z is (0, co), and using Eq. (4.80a), we have 

140 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

where k is a constant which does not depend on z. The value of k is determined as follows: Using Eq. (2.22) and definition (2.77) of the gamma function, we have 

**==> picture [301 x 139] intentionally omitted <==**

4.21. Consider two r.v.’s X and Y with joint pdf fyy(x, y). Determine the pdf of Z = XY. 

Let Z= XY and W =X. The transformation z = xy, w = x has the inverse transformation x = w, y = z/w, and 

**==> picture [158 x 48] intentionally omitted <==**

Thus, by Eq. (4.23), we obtain 

and the marginal pdf of Z is 

**==> picture [279 x 90] intentionally omitted <==**

4.22. Let X and Y be independent uniform r.v.’s over (0, 1). Find the pdf of Z = XY. We have 

**==> picture [278 x 140] intentionally omitted <==**

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

141 

## Thus, 

**==> picture [106 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
frlz) = ‘0—Inz O<z<1otherwise<br>**----- End of picture text -----**<br>


4.23. Consider two r.v.’s X and Y with joint pdf f,y(x, y). Determine the pdf of Z = X/Y. 

Let Z = X/Y and W = Y. The transformation z = x/y, w = y has the inverse transformation x = zw, y = w, and 

**==> picture [397 x 135] intentionally omitted <==**

**----- Start of picture text -----**<br>
ax ox<br>= dz dw woz<br>J , = = =<br>(z, w) ay ey | 0 4 | w<br>oz Ow<br>Thus, by Eq. (4.23), we obtain<br>Srwlz, W) = |w| fxylzw, w) (4.83)<br>and the marginal pdf of Z is<br>SAlz) = | Jw] fer(zw, w) dw (4.84)<br>**----- End of picture text -----**<br>


Srwlz, W) = |w| fxylzw, w) (4.83) 

4.24, Let X and Y be independent standard normal r.v.’s. Find the pdf ofZ = X/Y. Since X and Y are independent, using Eq. (4.84), we have 

**==> picture [222 x 81] intentionally omitted <==**

which is the pdf of a Cauchy r.v. with parameter |. 

- 4.25. Let X and Y be two r.v.’s with joint pdf fyy(x, y) and joint cdf Fyy(x, y). Let Z = max(X, Y). 

   - (a) Find the cdf of Z. 

   - (b) Find the pdf ofZ if X and Y are independent. 

   - (a) The region in the xy plane corresponding to the event {max(X, Y) < z} is shown as the shaded area in Fig. 4-8. Then 

F(z) = P(Z < z)= P(X <2. Y <2) = Fyy(z, 2) (4.85) 

(b) If X and Y are independent, then 

**==> picture [66 x 9] intentionally omitted <==**

and differentiating with respect to z gives 

LA2) = f2)F lz) + Fyl2) fyl2) (4.86) 

142 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

**==> picture [88 x 86] intentionally omitted <==**

**----- Start of picture text -----**<br>
z (2, 2)<br>_<br>Y z<br>WIM.<br>**----- End of picture text -----**<br>


Fig. 4-8 

- 4.26. Let X and Y be two r.v.’s with joint pdf fyy(x, y) and joint cdf Fyy(x, y). Let W = min(X, Y). 

   - (a) Find the cdf of W. 

   - (b) Find the pdf of W if X and Y are independent. 

   - (a) The region in the xy plane corresponding to the event {min(X, Y) < w} is shown as the shaded area in Fig. 4-9. Then 

P(W sw) =P{(X <w) U(Y < w)} = P(X <w)+PY < w) — P{(X sw) n(Y < w)} Thus, Fw) = Fy(w) + Fy(w) — Fyy(w, w) (4.87) 

- (b) IfX and Y are independent, then 

Fy(w) = Fy(w) + Fy(w) — Fy(w)Fy(w) 

and differentiating with respect to w gives 

Salw) = Sx0) + fol) — Sx(w)F p(w) — F yw) fw) = fx(w)[l — Fy(w)] + fw)[1 — Fx(w)] (4.88) 

**==> picture [97 x 135] intentionally omitted <==**

**----- Start of picture text -----**<br>
y<br>Y<br>Wi)<br>_ 7 Yj,<br>S Vp Yj<br>Fig. 4-9<br>**----- End of picture text -----**<br>


4.27. Let X and Y be two r.v.’s with joint pdf fyy{x, y). Let 

R= /X*+Y? © = tan"! = 

(4.89) 

Find fee(r, 8) in terms offyy{x, y). 

CHAP. 4] 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

143 

**==> picture [313 x 142] intentionally omitted <==**

**----- Start of picture text -----**<br>
We assume that r > 0 and 0 < @ < 22. With this assumption, the transformation<br>Vx 2 +tyo=r2 tan'-=9-1/<br>x<br>has the inverse transformation<br>x=rcos 0 y=rsin6<br>Since<br>Ox Ox<br>Fle,x, yy) = or 00 =|].cos@ —rsin @ =f<br>oy oy sin 0 r cos 8<br>or 06<br>**----- End of picture text -----**<br>


by Eq. (4.23) we obtain 

**==> picture [256 x 9] intentionally omitted <==**

- 4.28. A voltage V is a function of time ft and is given by 

V(t) = X cos wt + Y sin wt (4.91) 

in which @ is a constant angular frequency and X¥ = Y = N(0; a”) and they are independent. 

- (a) Show that V(t) may be written as 

V(t) = R cos (at — ©) (4.92) 

(b) Find the pdf's of r.v.’s R and © and show that R and © are independent. 

**==> picture [312 x 95] intentionally omitted <==**

**----- Start of picture text -----**<br>
(a) We have<br>V(t) = X cos wt + Y sin wt<br>= /X?4+ ¥? | = cos wt +— sin ar)<br>= ./X? + ¥?(cos © cos wt + sin @ sin wt)<br>= R cos(wt — ©)<br>where Y<br>R=,/X*+Y? and © = tan’ ><br>**----- End of picture text -----**<br>


which is the transformation (4.89). 

(b) Since X = Y = N(O; a’) and they are independent, we have 

**==> picture [110 x 15] intentionally omitted <==**

Thus, using Eq. (4.90), we get 

**==> picture [380 x 103] intentionally omitted <==**

144 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

## FUNCTIONS OF N RANDOM VARIABLES 

4.29. Let X, Y, and Z be independent standard normal r.v.’s. Let W = (X? + ¥? + Z*)'/*, Find the pdf of W. 

We have 

**==> picture [293 x 65] intentionally omitted <==**

where Ry = {(x, y, z). x? + py? + z? < w?), Using spherical coordinates (Fig. 4-10), we have 

**==> picture [399 x 160] intentionally omitted <==**

**==> picture [162 x 87] intentionally omitted <==**

**----- Start of picture text -----**<br>
"Si<br>07 |<br>0 ; AY<br>‘Ss 1 ’ ¥<br>x<br>**----- End of picture text -----**<br>


Fig. 4-10 Spherical coordinates. 

- 4.30. Let X,,..., X, be n independent r.v.’s each with the identical pdf f(x). Let Z = max(X,, ..., X,). Find the pdf of Z. 

The probability P(z < Z < z + dz) is equal to the probability that one of the r.v.’s falls in (z, z + dz) and all others are less than z. The probability that one of X; (i = 1,..., n) falls in (z, z + dz) and all others 

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

145 

are all less thanz is 

**==> picture [78 x 23] intentionally omitted <==**

**==> picture [52 x 4] intentionally omitted <==**

**----- Start of picture text -----**<br>
z n-l<br>**----- End of picture text -----**<br>


**==> picture [397 x 101] intentionally omitted <==**

- 4.31. Let X,,..., X, ben independent r.v.’s each with the identical pdf f(x). Let W = min(X,, ..., X,). Find the pdf of W. 

**==> picture [398 x 105] intentionally omitted <==**

When n = 2, Eq. (4.100) reduces to 

**==> picture [281 x 23] intentionally omitted <==**

which is the same as Eq. (4.88) (Prob. 4.26) with f,(w) = fy) = f(w) and Fy(w) = Fy(w) = F(w). 

4.32. Let X;,i=1,..., n, be n independent gamma r.v.’s with respective parameters (a;, 4), i= 1,..., n, Let 

**==> picture [118 x 18] intentionally omitted <==**

**----- Start of picture text -----**<br>
Y=X,4+-:-+X,= > X,<br>i=)<br>**----- End of picture text -----**<br>


- Show that Y is also a gamma tr.v. with parameters ("| 9, A). 

We prove this proposition by induction. Let us assume that the proposition is true for n = k; that is, 

**==> picture [107 x 74] intentionally omitted <==**

is a gamma r.v. with parameters (8, 4) =(¥° a;, a). 

## Let 

Then, by the result of Prob. 4.20, we see that W is a gamma r.v. with parameters (8 + «.,, A) = (S32i] a;, 4). Hence, the proposition is true for n = k + 1. Next, by the result of Prob. 4.20, the proposition is true for n = 2, Thus, we conclude that the proposition is true for any n > 2. 

146 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

## 4,33. Let X,,..., X, be n independent exponential r.v.’s each with parameter A. Let 

## Y=HX,4+°:°+X,= > X; i=l 

## Show that Y is a gamma r.v. with parameters (n, A). 

We note that an exponential r.v. with parameter 4 is a gamma r.v. with parameters (1, A) (Prob. 2.24). Thus, from the result of Prob. 4.32 and setting «, = 1, we conclude that Y is a gamma r.v. with parameters (n, A). 

## 434. Let Z,,...,Z, ben independent standard normal r.v.’s. Let 

**==> picture [128 x 18] intentionally omitted <==**

**----- Start of picture text -----**<br>
Y=Z?+-:-+Z,/= ¥ Z?<br>i=l<br>**----- End of picture text -----**<br>


## Find the pdf of Y. 

Let Y,; = Z;?. Then by Eq. (4.75) (Prob. 4.7), the pdf of Y, is 

**==> picture [118 x 36] intentionally omitted <==**

Now, using Eq. (2.80), we can rewrite 

**==> picture [181 x 27] intentionally omitted <==**

and we recognize the above as the pdf of a gamma r.v. with parameters (4, 4) [Eq. (2.76)]. Thus, by the result of Prob. 4.32, we conclude that Y is the gamma r.v. with parameters (n/2, 4) and 

**==> picture [290 x 35] intentionally omitted <==**

When n is an even integer, T'(n/2) = [(n/2)— 1]!, whereas when n is odd, T'(n/2) can be obtained from T(x) = (a — ta — 1) (Eq. (2.78)] and 14) = /x [Eq. (2.80)]. 

Note that Equation (4./02) is referred to as the chi-square (x?) density function with n degrees of freedom, and Y is known as the chi-square (7) r.v. with n degrees of freedom. It is important to recognize that the sum of the squares of n independent standard normal r.v.’s is a chi-square r.v. with n degrees of freedom. The chi-square distribution plays an important role in statistical analysis. 

4.35. Let X,, X,, and X, be independent standard normal r.v.’s. Let 

**==> picture [84 x 37] intentionally omitted <==**

**----- Start of picture text -----**<br>
Y= X,+X,+X3<br>Y,=X,—-X,<br>Y3=X,—X3<br>**----- End of picture text -----**<br>


Determine the joint pdf of Y,, Y,, and Y;. 

Let VY, =X, +X24+Xy Y2 =X, —X2 (4.103) ¥3 = X2 — X3 

By Eq. (4.32), the jacobian of transformation (4.103) is 

**==> picture [131 x 31] intentionally omitted <==**

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

147 

Thus, solving the system (4.103), we get 

**==> picture [427 x 509] intentionally omitted <==**

- (a) By Eq. (4.33), 

**==> picture [197 x 47] intentionally omitted <==**

148 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

(CHAP. 4 

(b) Using: Eq. (4.105), we have 

Var(Y) = Var(aX + 6) = Ef(aX + b — [aE(X) + 5))*} = Efa*(X — E(X)]*} = a®E{LX — E(X)]*} = a? Var(X) 

4.38. Verify Eq. (4.39). 

**==> picture [322 x 88] intentionally omitted <==**

4.39. Let Z = aX + bY, where a and 6 are constants. Show that 

E(Z) = E(aX + bY) = aE(X) + bE(Y) (4.107) 

We verify for the continuous case. The proof for the discrete case is similar. 

**==> picture [253 x 98] intentionally omitted <==**

**==> picture [397 x 39] intentionally omitted <==**

440. Let Y= aX +5. 

- (a) Find the covariance of X and Y. 

- (b) Find the correlation coefficient ofX and Y. 

- (a) By Eq. (4.107), we have 

**==> picture [380 x 80] intentionally omitted <==**

**==> picture [398 x 39] intentionally omitted <==**

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

149 

## 4.41. Verify Eq. (4.36). 

Since X and Y are independent, we have 

**==> picture [176 x 85] intentionally omitted <==**

**----- Start of picture text -----**<br>
Elg(X)h(Y)] = | { AX)h(V) farv(x, y) dx dy<br>-| { Ax)W( fxd fyly) ax dy<br>-| Ax)fy (x) dx | h(y) fr) ay<br>= E[g(X)JE[h(Y)]<br>**----- End of picture text -----**<br>


The proof for the discrete case is similar. 

## 4.42. Let X and Y be defined by 

X =cos © Y=sinO 

- where @ is a random variable uniformly distributed over (0, 27). (a) Show that X and Y are uncorrelated. (b) Show that X and Y are not independent. 

- (a) We have 

(b) 

**==> picture [315 x 228] intentionally omitted <==**

E(X?Y?) = 4 #4 = E(X”)E(Y’) 

If X and Y were independent, then by Eq. (4.36), we would have E(X?Y?) = E(X?)E(Y’). Therefore, X and Y are not independent. 

4.43. Let X,,...,X, be nr.v.’s. Show that var{ i=$:a.X;) = i=1> j=.¥ 4,4; Cow(x;, X;) (4.111) 

150 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS [CHAP. 4 

If X,,..., X, are pairwise independent, then 

**==> picture [380 x 56] intentionally omitted <==**

Then by Eq. (4.108), we have 

**==> picture [204 x 201] intentionally omitted <==**

If X,,..., X, are pairwise independent, then (Prob. 3.22) 

and Eq. (4.111) reduces to 

## MOMENT GENERATING FUNCTIONS 

4.44. Let the moment ofa discrete r.v. X be given by 

   - E(X*) = 0.8 k=1,2,... 

- (a) Find the moment generating function of X. 

- (b) Find P(X = 0) and P(X = 1). 

(a) By Eq. (4.41), the moment generating function of X is 

**==> picture [298 x 72] intentionally omitted <==**

- (b) By definition (4.40), 

**==> picture [289 x 52] intentionally omitted <==**

Thus, equating Eqs. (4.113) and (4.114), we obtain 

151 

## CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

- 4.45. Let X be a Bernoulli r.v. (a) Find the moment generating function of X. (b) Find the mean and variance of X. 

   - (a) By definition (4.40) and Eq. (2.32), 

**==> picture [380 x 238] intentionally omitted <==**

**----- Start of picture text -----**<br>
M(t) = Ele“) = y ep x(X;))<br>= ep (0) + ep (1) = (1 — p) + pe! (4.115)<br>By Eq. (4.42),<br>E(X) = M,(0) = re| t=0 =p<br>E(X?) = Mx(0) = re t=0 =p<br>Hence, Var(X) = E(X?) — [E(X)]? = p — p? = p(1 — p)<br>be a binomial r.v. with parameters (n, p).<br>Find the moment generating function of X. X.<br>Find the mean and variance of X. X.<br>By definition (4.40) and Eq. (2.36), and letting q = 1 — p, we get<br>M,(t) = Ee*) = k=o> opto\k<br>=)k=0 (Tetak  = (q + pe'y (4.116)<br>**----- End of picture text -----**<br>


   - (b) By Eq. (4.42), 

- 4,46. Let X be a binomial r.v. with parameters (n, p). (a) Find the moment generating function of X. X. (b) Find the mean and variance of X. X. 

   - (a) By definition (4.40) and Eq. (2.36), and letting q = 1 — p, we get 

   - (b) The first two derivatives of M(t) are 

      - M x(t) = n(q + pet)’ "pet 

M xt) = n(q + pe'y” ‘pe! + n(n — 1N(q + pet)” (pel? 

Thus, by Eq. (4.42), 

Hy = E(X) = M;(0) = np E(X?) = Mx(0) = np + n(n — 1)p? Hence, ay? = E(X?) — [E(X)}? = np(t — p) 

- 4.47. Let X be a Poisson r.v. with parameter A. 

   - (a) Find the moment generating function of X. 

   - (b) Find the mean and variance of X. 

   - (a) By definition (4.40) and Eq. (2.40), 

M,(t) = E(e*) = ¥ ete? aa i=0 ag =e“yiso EYFF me Felt m gion (4.117) are M,(t) = dete 0 Mi(t) = (Aet)teter— 1} + Jeterer- 1) 

- (b) The first two derivatives of M,(t) are 

Thus, by Eq. (4.42), 

E(X) = M{(0) =a E(X?) = MZ) =22 +A 

152 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

## Hence, Var(X) = E(X?) — [E(X)}?? = 42 44-a? =A 

- 4.48. Let X be an exponential r.v. with parameter A. 

   - (a) Find the moment generating function of X. 

   - (b) Find the mean and variance of X. 

   - (a) By definition (4.40) and Eq. (2.48), 

**==> picture [379 x 165] intentionally omitted <==**

- (b) The first two derivatives of M,(t) are 

Thus, by Eq. (4.42), 

- 4.49. Find the moment generating function of the standard normal r.v. X = N(0; 1) and calculate the first three moments of X. 

By definition (4.40) and Eq. (2.52), 

**==> picture [278 x 115] intentionally omitted <==**

Combining the exponents and completing the square, that is, 

we obtain 

since the integrand is the pdf of N(t; 1). Differentiating M ,(t) with respect to ¢ three times, we have 

Mj{t) = te??? M(t) = (t? + Ve??? M(t) = (08 + 3ee!/? E(X) = M;(0) =0 E(X*) = Mj{0) = 1 E(X3) = M,0) = 0 

Thus, by Eq. (4.42), 

- 4.50. Let Y =aX + b. Let M,(t) be the moment generating function of X. Show that the moment generating function of Y is given by 

My(t) = eM (at) (4.120) 

By Eas. (4.40) and (4.105), 

My(t) = E(et’) = Efetax tbr] = eE(e'*) = eM (al) 

153 

## CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

## 4.51. Find the moment generating function ofa normal r.v. N(u; 07). 

If X is N(Q; 1), then from Prob. 4.1 (or Prob. 4.37), we see that Y = oX + pis N(u; a”). Then by setting a=aandb = p in Eq. (4.120) (Prob. 4.50) and using Eq. (4.119), we get My{t) = e My(ot) = ettee04/2 — eat+ o2i2 (4.121) 

- 4.52. Let X,,..., X, be n independent r.v.’s and let the moment generating function of X; be M,,(t). Let Y = X, + -:-4+ X,,. Find the moment generating function of Y. 

By definition (4.40), 

My(t) = E(e'’) = E{e* tot Kady] = Ecet* tae elXn) = E(e™) +» E(e'*)_ (independence) = My (0) ++» My(0) (4.122) 

- 4.53. Show that if X,,..., X, are independent Bernoulli r.v.’s with the parameter p, then Y = X, + +++ 4X, is a binomial r.v. with the parameters (n, p). 

Using Eqs. (4.122) and (4.115), the moment generating function of Y is 

- My(t)= J] (@ + pe’) = q + pe'y” q=1—p i=l 

- which is the moment generating function ofa ofaa binomial r.v. with parameters (n, p) (Eq. (4./16)]. Hence, Y a binomial r.v, with parameters (, p). 

- 4.54, Show that if X,,..., X, are independent Poisson r.v.’s X; having parameter A;, then Y = X, + +++ + X, is also a Poisson r.v. with parameter A = A, +-+- +A4,. Using Eqs. (4.122) and (4.117), the moment generating function of Y is M(t) = Il eet DO = olEAMer 1) phen) i=. 

which is the moment generating function ofa ofaa binomial r.v. with parameters (n, p) (Eq. (4./16)]. Hence, Y is a binomial r.v, with parameters (, p). 

which is the moment generating function ofa Poisson r.v. with parameter J. Hence, Y is a Poisson r.v. with parameter A = 2A, =A, +°°-+A,. Note that Prob. 4.15 is a special case for n = 2. 

- 4.55. Show that if X,, ..., X, are independent normal r.v.’s and X; = N(u;; 6,7), then Y = X, + +++ + X,, is also a normal r.v. with mean p = yp, +++: +, and variance o* = o,7 +++: +4,”. Using Eqs. (4.122) and (4.121), the moment generating function of Y is MAt) = Il eluit + 0202/2) — elEaHilt + (Loi2)12/2 _ ht + 0312/2 i=) 

which is the moment generating function of a normal r.v. with mean yp and variance a7. Hence, Y is a normal r.v. with mean p = wy, +++: +H, and variance o? = ¢,7+---+4,7. Note that Prob. 4.18 is a special case for n = 2 with p, = O and o? = 1. 

## 4.56. Find the moment generating function of a gamma r.v. Y with parameters (n, A). 

From Prob. 4.33, we see that if X,,..., X,, are independent exponential r.v.’s, each with parameter A, then Y = X, +---+X, is a gamma rv. with parameters (a, 4), Thus, by Eqs. (4.122) and (4.118), the moment generating function of Y is My(t) = n —d | =(—~—vi n 4.123 

154 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

## CHARACTERISTIC FUNCTIONS 

457. The rv. X can take on the values x, = —1 and x, = +1 with pmf’s p,(x,) = px(x2) = 0.5. Determine the characteristic function of X. 

By definition (4.50), the characteristic function of X is 

Y (ow) = 0.5e7 + 0.5e!” = He” + e ) = cos w 

4.58. Find the characteristic function of a Cauchy r.v. X with parameter a and pdf given by 

**==> picture [153 x 21] intentionally omitted <==**

By direct integration (or from the Table of Fourier transforms in Appendix B), we have the following Fourier transform pair: 

**==> picture [119 x 111] intentionally omitted <==**

Now, by the duality property of the Fourier transform, we have the following Fourier transform pair: 

or (by the linearity property of the Fourier transform) 

Thus, the characteristic function of X is 

**==> picture [226 x 11] intentionally omitted <==**

Note that the moment generating function of the Cauchy r.v. X does not exist, since E(X") > oo for n > 2. 

4.59. The characteristic function of a r.v. X is given by 

**==> picture [125 x 26] intentionally omitted <==**

Find the pdf of X. 

From formula (4.5/), we obtain the pdf ofX as 

**==> picture [180 x 95] intentionally omitted <==**

4.60. Find the characteristic function ofa normal r.v. X = N(u; 6°). The moment generating function of N(u; a7) is [Eq. (4.121)] 

M(t) = en*e2 

CHAP. 4} FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

155 

**==> picture [397 x 40] intentionally omitted <==**

**----- Start of picture text -----**<br>
Thus the characteristic function of N(u; 07) is obtained by setting ¢ = jw in M,(t); that is,<br>YW y(@) = et 72 | t=jw = gion arm? (4.125)<br>**----- End of picture text -----**<br>


4.61. Let Y = aX + b. Show that if ¥y(q@) is the characteristic function of X, then the characteristic function of Y is given by 

P (wo) = e°?Y (aw) (4.126) 

By definition (4.50), 

Py(w) = E(e/*") = Efex) = elMbE(eie%) = ei (aw) 

4.62. Using the characteristic equation technique, redo part (b) of Prob. 4.16. Let Z = X + Y, where X and Y are independent. Then ¥(w) = E(e#”?) = E(eitX +) =~ E(e/*) E(e!#") = P(o)¥ (o) (4.127) Applying the convolution theorem of the Fourier transform (Appendix B), we obtain Sz) = F '[¥(@)] = F- [TP (o)¥ fo)] = fyl2) * fz) = { Se fz — x) dx 

## THE LAWS OF LARGE NUMBERS AND THE CENTRAL LIMIT THEOREM 

4.63. Verify the weak law of large numbers (4.58); that is, 

lim P(|X,-—p|>e)=0 foranye 

where X,= = 1 (X, +--+: + X,) and E(X,) = p, Var(X;) = 0. 

Using Eqs. (4.108) and (4.112), we have 

**==> picture [265 x 65] intentionally omitted <==**

Then it follows from Chebyshev’s inequality [Eq. (2.97)] (Prob. 2.36) that 

Since lim,_.,, ¢7/(ne”) = 0, we get 

lim P(|X, — u| > 6) = 0 

- 4.64. Let X be ar.v. with pdf f,(x) and let X,, ..., X, be a set of independent r.v.’s each with pdf f,(x). Then the set of r.v.’s X,, ..., X, is called a random sample of size n of X. The sample mean is defined by 

**==> picture [256 x 24] intentionally omitted <==**

156 

[CHAP. 4 

## FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

**==> picture [399 x 216] intentionally omitted <==**

**----- Start of picture text -----**<br>
Let X,, ..., X, be a random sample of X with mean yp and variance o?. How many<br>samples of X should be taken if the probability that the sample mean will not deviate from the<br>true mean p by more than g/10 is at least 0.95?<br>Setting ¢ = 0/10 in Eq. (4.129), we have<br>P(| xX,=  — —)=1-P(|X,—-pl<—)<——a = o a 100<br>( . n>) ( . risa) so = —n<br>— ]<br>or pix, nis)10  21n<br>Thus if we want this probability to be at least 0.95, we must have 100/n < 0.05 or n > 100/0.05 = 2000.<br>Verify the central limit theorem (4.61).<br>Let X,,...,X, be a sequence of independent, identically distributed r.v.’s with E(X,) =p and<br>Var(X;) = o?. Consider the sum S, = X, ++-+ + X,. Then by Eqs. (4.108) and (4.112), we have E(S,) = nu<br>and Var(S,) = no?. Let<br>Z,-2S,-Jno  -—yJn1  i=)2 (S>"(X;-o “) (4.131)<br>**----- End of picture text -----**<br>


## 4.65. Verify the central limit theorem (4.61). 

Then by Eqs. (4.105) and (4.106), we have E(Z,) = 0 and Var(Z,) = 1. Let M(t) be the moment generating function of the standardized r.v. Y, = (X; — p)/o. Since E(Y,) = 0 and E(Y,?) = Var(Y,) = 1, by Eq. (4.42), we have 

M(0) = 1 M'(0) = E(¥) = 0 M"(0) = E(Y?) = 1 Given that M'(t) and M’(t) are continuous functions of ¢, a Taylor (or Maclaurin) expansion of M(t) about t = 0 can be expressed as t? ? M(t)= M(0)+ M'(O)t + M"(4) 5 = 1 + M%4) > O<y,<t By adding and subtracting ¢?/2, we have 

**==> picture [398 x 231] intentionally omitted <==**

**==> picture [62 x 8] intentionally omitted <==**

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

157 

- 4.66. Let X,,..., X, be n independent Cauchy r.v.’s with identical pdf shown in Prob. 4.58. Let 

**==> picture [203 x 24] intentionally omitted <==**

- (a) Find the characteristic function of Y,. 

- (b) Find the pdf of Y,. (c) Does the central! limit theorem hold? 

- (a) From Eq. (4.124), the characteristic function of X; is 

Wx (w) = eel 

Let Y =X, +--+: +X, Then the characteristic function of Y is Wow) = Ee”) = E[eiott#9] = T] yl) = eral (4.134) i=) 

Now Y, = (t/n)Y. Thus, by Eq. (4.126), the characteristic function of Y, is 

**==> picture [257 x 23] intentionally omitted <==**

   - (b) Equation (4.135) indicates that Y, is also a Cauchy r.v. with parameter a, and its pdfis the same as that of X;. 

   - (c) Since the characteristic function of Y, is independent of n and so is its pdf, Y, does not tend to a normal r.v. aS n > 06, and so the central limit theorem does not hold in this case. 

- 4.67. Let Y be a binomial r.v. with parameters (n, p). Using the central limit theorem, derive the approximation formula 

**==> picture [255 x 28] intentionally omitted <==**

where P(z) is the cdfof a standard normal r.v. [Eq. (2.54)]. 

**==> picture [398 x 62] intentionally omitted <==**

Thus, for large n, Z, is normally distributed and 

P(Z, < x) © M(x) 

**==> picture [25 x 9] intentionally omitted <==**

Substituting Eq. (4.137) into Eq. (4.138) gives 

**==> picture [331 x 56] intentionally omitted <==**

Because we are approximating a discrete distribution by a continuous one, a slightly better approximation is given by 

**==> picture [251 x 27] intentionally omitted <==**

Formula (4.139) is referred to as a continuity correction of Eq. (4.136). 

158 

FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4. 

4.68. Let Y bea Poisson r.v. with parameter 4. Using the central limit theorem, derive approximation formula: 

**==> picture [244 x 28] intentionally omitted <==**

We saw in Prob, 4.54 that if X,, ..., X, are independent Poisson r.v.’s X,; having parameter A,, then Y = X, +--- +X, is also a Poisson r.v. with parameter A = A, + +++ + A,. Using this fact, we can view a Poisson r.v. Y with parameter A as a sum of independent Poisson r.v.’s X;, i = l,..., n, each with parameter A/n; that is, 

**==> picture [75 x 36] intentionally omitted <==**

The central limit theorem then implies that the r.v. Z defined by 

**==> picture [242 x 25] intentionally omitted <==**

is approximately normal and 

**==> picture [59 x 10] intentionally omitted <==**

**==> picture [24 x 10] intentionally omitted <==**

Substituting Eq. (4.141) into Eq. (4.142) gives 

**==> picture [276 x 57] intentionally omitted <==**

Again, using a continuity correction, a slightly better approximation is given by 

**==> picture [247 x 25] intentionally omitted <==**

## Supplementary Problems 

469. Let Y = 2X + 3. Find the pdf of Y if X is a uniform r.v. over (—1, 2). 1 3 Ansns **.** = l<y<7 fuly) fi otherwise 4.70. Let X bear.v. with pdf f,(x). Let Y = |X|. Find the pdf of Y in terms off,(x). Ansns **.** Sx) = 3Sx) +f-y) yyy<O0 > 

4.71. Let Y = sin X, where X is uniformly distributed over (0, 22). Find the pdf of Y. : Ans. fay)=4n/l—-y 1 1 0 otherwise 

CHAP. 4] FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

159 

**==> picture [427 x 204] intentionally omitted <==**

**----- Start of picture text -----**<br>
4.72. Let X and Y be independent r.v.’s, each uniformly distributed over (0, 1). Let Z=X+Y,W=X— Y,<br>Find the marginal pdfs ofZ and W.<br>z O<z<1) w+ -l<w<0<br>Ans. f{z)=4—-z+2 1<z<2 fol) =§-—w4+l O<w<l<br>0 otherwise 0 otherwise<br>4.73. Let X and Y be independent exponential r.v.’s with parameters « and £, respectively. Find the pdf of<br>(a) Z = X — Y;(b) Z = X/Y3(c) Z = max(X, Y): (ad) Z = min(X, Y).<br>a e” z>0 ap +0<br>Ans. ow —— z<br>(a) f(z) = ap (b) fz(z) = 4 (az + BY<br>—— eb z<0 0 z<0<br>a+<br>(c) folz) = \.ae "(1 — e 87) + Be F(1 — e *)} z>0z<0<br>(4)a = (a + ple@*F® 2z>0<br>f(z) ‘s z<0<br>**----- End of picture text -----**<br>


4.74. Let X denote the number of heads obtained when three independent tossings of a fair coin are made. Let Y = X?. Find E(Y). 

Ans. 3 

- 4.75. Let X be a uniform r.v. over (—1, 1). Let Y = X". 

   - (a) Calculate the covariance of X and Y. 

   - (b) Calculate the correlation coefficient of X and Y. 

**==> picture [331 x 72] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ans. (a) CowX, Y)=§n4+2—— n == odd (b) pyy = varvinn+2 +1) n= odd<br>0 n= even 0 n= even<br>Let the moment generating function of a discrete r.v. X be given by<br>M,(t) = 0.25e’ + 0.35e7" + 0.4027<br>**----- End of picture text -----**<br>


4.76, Let the moment generating function of a discrete r.v. X be given by 

Find P(X = 3). 

Ans. 0.35 

- 4.77. Let X be a geometric r.v. with parameter p. 

   - (a) Determine the moment generating function of X. (b) Find the mean of X forp = 3. 

Ans. (a) Mil) = pe' t<~—Ing,qgq=1l-—p (b) E(X)= 33 

- 4.78. Let X be a uniform r.v. over (a, b). 

   - (a) Determine the moment generating function of X. (b) Using the result of (a), find E(X), E(X*), and E(X°3). 

      - et — ef 

(b) E(X) = 4(b + a), E(X*) = 4(b? + ab + a’) E(X3) = 3(b° + b?a + ba? + a?) 

160 FUNCTIONS OF RANDOM VARIABLES, EXPECTATION, LIMIT THEOREMS 

[CHAP. 4 

- 4.79. Consider a r.v. X with pdf 

fl X) = eei} PB? -w<x< x J 328 Find the moment generating function of X. Ans. M,(t) = e777 8? 4.80. Let ¥ = N(0; 1). Using the moment generating function of X, determine F(X”). Ansns **.** E(X")= 0 n=1,3.5,... E(X") { 3Beee(n- 1) n=2,4,6,... 

- 4.81. Let X and Y be independent binomial r.v.’s with parameters (n, p) and (m, p), respectively. Let Z = X + Y. What is the distribution of Z? 

Hint: Use the moment generating functions. 

Ans. Z is a binomial r.v. with parameters (n + m, p). 

- 4.82. Let(X, Y) be a continuous bivariate r.v. with joint pdf 

PVFeylos xX, Yy=y) ety0 x>O0y>0otherwiseé 

- (a) Find the jointmoment function of X and Y. 

- (b) Find the joint moments m,9, M%o,, and m,,. 

! Ans. ( (a) Myyf{t,, xed (2)2) = —————_-(1 —t,)(1 —t,) (b) myo 10 = 1,mM,1 = 1,m,, TL =1 

4.83, Let (X, Y) be a bivariate normal r.v. defined by Eq. (3.88). Find the joint moment generating function of X and Y. 

Ans. Myy(ty. t2) = eli + uy + lax?[+][Wy] raxayp= t220y2)/2 

- 4.84. Let X,,..., X, ben independent r.v.’s and X; > 0. Let 

YH XX, X= [I Xx; i=t 

Show that for large n, the pdf of Y is approximately log-normal. 

Hint: Take the natural logarithm of Y and use the central limit theorem and the result of Prob. 4.10. 

485. Let Y =(X — fx where X is a Poisson r.v. with parameter 4. Show that Y ~ N(O: 1) when 2 is sufficiently large. 

Hint: Find the moment generating function of Y and let 4 > x. 

- 4.86. Consider an experiment of tossing a fair coin 1000 times. Find the probability of obtaining more that 520 heads (a) by using formula (4./36), and (h) by formula (4.139). Ans. (a) 0.1038 (b) 0.0974 

- 4.87. The number of cars entering a parking lot is Poisson distributed with a rate of 100 cars per hour, Find the time required for more than 200 cars to have entered the parking lot with probability 0.90 (a) by using formula (4.140), and (b) by formula (4.143). 

Ans. (a) 2.189h (b) 2.1946 h 

## Random Processes 

## 5.1 INTRODUCTION 

In this chapter, we introduce the concept of a random (or stochastic) process. The theory of random processes was first developed in connection with the study of fluctuations and noise in physical systems. A random process is the mathematical model of an empirical process whose development is governed by probability laws. Random processes provides useful models for the studies of such diverse fields as statistical physics, communication and control, time series analysis, population growth, and management sciences. 

## 5.2 RANDOM PROCESSES 

1. Defintion: 

A random process is a family of r.v.’s {X(t), te T} defined on a given probability space, indexed by the parameter /, where 1 varies over an index set T. Recall that a random variable is a function defined on the sample space S (Sec. 2.2). Thus, a random process {X(t), t € T} is really a function of two arguments {X(t, f), te T, ¢ € S}. For a fixed t(=t,), X(t,, 0) = X,{0) is a rv. denoted by X(t,), as ¢ varies over the sample space S. On the other hand, for a fixed sample point ¢; € S, X(t, ¢)) = Xt) is a single function of time t, called a sample function or a realization of the process. The totality of all sample functions is called an ensemble. Of course if both ¢ and 1 are fixed, X(t,, ¢;) is simply a real number. In the following we use the notation X(t) to represent X(t, {). 

## B. Description of a Random Process: 

In a random process {X(t), 1 € T}, the index set T is called the parameter set of the random process. The values assumed by X(t) are called states, and the set of all possible values forms the state space E of the random process. If the index set T of a random process is discrete, then the process is called a discrete-parameter (or discrete-time) process. A discrete-parameter process is also called a random sequence and is denoted by {X,,n = 1, 2,...}. If T is continuous, then we have a continuousparameter (or continuous-time) process. If the state space E of a random process is discrete, then the process is called a discrete-staute process, often referred to as a chain. In this case, the state space E is often assumed to be {0, 1, 2, ...}. If the state space E is continuous, then we have a continuous-stale process. 

A complex random process X(t) is defined by 

X(t) = X(t) + jX 0) 

where X ,(t) and X,(t) are (real) random processes andj = Ji. Throughout this book, all random processes are real random processes unless specified otherwise. 

## 5.3 CHARACTERIZATION OF RANDOM PROCESSES 

## A. Probabilistic Descriptions: 

Consider a random process X(t). For a fixed time t,, X(t;) = X, is ar.v., and its cdf Fy(x,; ¢,) is defined as 

Fy(x13 &)) = P{X(t) < xy} 

(5.1) 

161 

162 

RANDOM PROCESSES 

(CHAP 5 

Fy(x,; t,) is known as the first-order distribution of X(t). Similarly, given t; and t,, X(t,) = X, and X(t,) = X, represent two r.v.’s. Their joint distribution is known as the second-order distribution of X(t) and is given by 

Fy(x1, X25 t,t) = P{X(t,) < x1, X(t.) < x2} (5.2) 

In general, we define the nth-order distribution of X(t) by 

FylXq, 0065 Xqh bys ees Un) = PEX(t:) S X,,..., X(t) S Xn} (5.3) If X(t) is a discrete-time process, then X(t) is specified by a collection of pmf’s: DylXq, 0-0) Xs bay ey Oy) = PLX(t,) = xy, ..., X(t,) = xy} (5.4) If X(t) is a continuous-time process, then X(t) is specified by a collection of pdf's: Fal OF (Xy, 0003 Xpb by eres bn) ty 09 Xiah bay 09 bg) = ES (5.5) 

The complete characterization of X(t) requires knowledge of all the distributions as n— oo. Fortunately, often much less is sufficient. 

## B. Mean, Correlation, and Covariance Functions: 

As in the case of r.v.’s, random processes are often described by using statistical averages. The mean of X(t) 1s defined by 

## By(t) = ELX(0)] 

**==> picture [18 x 10] intentionally omitted <==**

where X(t) is treated as a random variable for a fixed value of t. In general, z(t) is a function of time, and it is often called the ensemble average of X(t). A measure of dependence among the r.v.’s of X(t) is provided by its autocorrelation function, defined by 

Rx(t, 5) = ELX(t)X(s)] (5.7) 

**==> picture [417 x 61] intentionally omitted <==**

**==> picture [332 x 23] intentionally omitted <==**

It is clear that if the mean of X(t) is zero, then Ky(t, s) = R(t, s). Note that the variance of X(t) is given by 

y(t) = Var[X(t)] = E{LX() — wyx(t)1?} = Kult, 8) (5.11) If X(t) is a complex random process, then its autocorrelation function R,(t, s) and autocovariance function K,(t, s) are defined, respectively, by Rx(t, s) = ELX()X*(s)] (5.12) and K y(t, s) = E{LX(0) — ex()JLX(s) — wx(s)*} (5.13) 

where * denotes the complex conjugate. 

## 5.4 CLASSIFICATION OF RANDOM PROCESSES 

If a random process X(t) possesses some special probabilistic structure, we can specify less to characterize X(t) completely. Some simple random processes are characterized completely by only the first- and second-order distributions. 

CHAP. 5] 

RANDOM PROCESSES 

163 

## A. Stationary Processes: 

A random process {X(t), t € T} is said to be stationary or strict-sense stationary if, for all n and for every set of time instants (¢; € T, i= 1, 2,..., n}, 

F(xp5 000) Xn bay eee ty) = Fy(Xy, -.., Xap ty +t, ---, , +7) (5.14) 

for any t. Hence, the distribution of a stationary process will be unaffected by a shift in the time origin, and X(t) and X(t +t) will have the same distributions for any t. Thus, for the first-order distribution, 

||||||Fy(x; t) = Fy{x;t + t) = Fy{x)|(5.15)|
|---|---|---|---|---|---|---|
|and|||||Sdx3 =fix)|(5.16)|
|Then|||||LyXt) = ELX()] = 4|(5.17)|
||||||Var[X(t)] = 0?|(5.18)|
|where|yuand|o?|are|contants.|Similarly, for the second-order distribution,||
||||||F y{X1, X23 by, 2) = Fy{x1, X25 ty<br>— ¢)|(5.19)|
|and|||||Syl%q,X23th,te)=Sy(%1,X23te—£4)|(5.20)|



Nonstationary processes are characterized by distributions depending on the points t,,t,,..., t,: 

## B. Wide-Sense Stationary Processes: 

If stationary condition (5.14) of a random process X(t) does not hold for all n but holds for n < k, then we say that the process X(t) is stationary to order k. If X(t) is stationary to order 2, then X(t) is said to be wide-sense stationary (WSS) or weak stationary. If X(t) is a WSS random process, then we have 

1. ELX(¢)] = u (constant) 

**==> picture [23 x 10] intentionally omitted <==**

2. Ry(t, s) = ELX(HX(s)] = Ry(|s — #1) (5.22) 

Note that a strict-sense stationary process is also a WSS process, but, in general, the converse is not true. 

## C. Independent Processes: 

In a random process X(t), if X(t;) for i = 1, 2,..., n are independent r.v.’s, so that for n = 2, 3,..., F X45 000) Xiph bay eee ty) = [] Fate ti) (5.23) 

then we call X(t) an independent random process. Thus, a first-order distribution is sufficient to characterize an independent random process X(t). 

; 

## D. Processes with Stationary Independent Increments: 

A random process {X(t), t = 0) is said to have independent increments if whenever 0 < t, <t, < vos, 

X(0), X(t,) — X(0), X(t.) — X(t,), ..., X(t) — X(t,-1) 

164 

RANDOM PROCESSES 

[CHAP 5 

are independent. If { X(t), t > 0) has independent increments and X(t) — X(s) has the same distribution as X(t + h) — X(s +h) for all s, t, A > 0, s <t, then the process X(t) is said to have stationary independent increments. Let {X(t), t > 0} be a random process with stationary independent increments and assume that X(0) = 0. Then (Probs. 5.21 and 5.22) 

where np, = E{X(1)] and 

E(X(t)] = yt (5.24) Var[X(t)] = o,7t (5.25) 

## where o,* = Var[X(1)]. 

From Eq. (5.24), we see that processes with stationary independent increments are nonstationary. Examples of processes with stationary independent increments are Poisson processes and Wiener processes, which are discussed in later sections. 

## E. Markov Processes: 

A random process {X(t), t € T} is said to be a Markov process if PEX (tn 41) s Xn+t | X(¢;) = X15 X(t) = X2; srry X(t,) = Xn} = PEX (ths 1) s Xntd | X(t,) = Xn} (5.26) whenevert; < tz <<°'' <t, <Cyoy. A discrete-state Markov process ts called a Markov chain. For a discrete-parameter Markov chain {X,,, n = 0} (see Sec. 5.5), we have for every n 

PUXns1 =ILXo Hig, Xi =i,,.-., X, = I) = P(X, =F/X, =D (5.27) 

Equation (5.26) or Eq. (5.27) is referred to as the Markov property (which is also known as the memoryless property). This property of a Markov process states that the future state of the process depends only on the present state and not on the past history. Clearly, any process with independent increments is a Markov process. 

Using the Markov property, the nth-order distribution of a Markov process X(t) can be expressed as (Prob. 5.25) 

**==> picture [356 x 19] intentionally omitted <==**

Thus, all finite-order distributions of a Markov process can be expressed in terms of the second-order distributions. 

## F. Normal Processes: 

A random process {X(t), t€ T} is said to be a normal (or gaussian) process if for any integer n and any subset {t,,...,¢,} of 7, the n r.v.’s X(t), ..., X(t,) are jointly normally distributed in the sense that their joint characteristic function is given by Px Xtg(@15 veey Oy) = E{exp j[@, X(t,) tr +O, X(t,)]} . n 1 n Ld . = exp, >i=1 © ELX(t)] 73 i=1X~ k=1Loa, Cov[X(t), xt} (5.29) where @,, ..., @, are any real numbers (see Probs. 5.59 and 5.60). Equation (5.29) shows that a normal process is completely characterized by the second-order distributions. Thus, if a normal process is wide-sense stationary, then it is also strictly stationary. 

CHAP. 5] 

RANDOM PROCESSES 

165 

## G. Ergodic Processes: 

Consider a random process { X(t), —00 <t< 0} with a typical sample function x(t). The time average of x(t) is defined as 

**==> picture [314 x 74] intentionally omitted <==**

Similarly, the time autocorrelation function R(t) of x(t) is defined as 

A random process is said to be ergodic if it has the property that the time averages of sample functions of the process are equal to the corresponding statistical or ensemble averages. The subject of ergodicity is extremely complicated. However, in most physical applications, it is assumed that stationary processes are ergodic. 

## 5.5 DISCRETE-PARAMETER MARKOV CHAINS 

In this section we treat a discrete-parameter Markov chain {X,, n > 0} with a discrete state space E = {0, 1, 2,...}, where this set may be finite or infinite. If X, =i, then the Markov chain is said to be in state i at time n (or the nth step). A discrete-parameter Markov chain {X,, n > 0} is characterized by [Eq. (5.27)] P(X 41 =J)Xo Hin, X, =H, .--, Xn = i) = P(X,ay =J|X, = i) (5.32) where P{x,+, =j|X, =i} are known as one-step transition probabilities. If P{x,4, =j|X, = i} is independent of n, then the Markov chain is said to possess stationary transition probabilities and the process is referred to as a homogeneous Markov chain. Otherwise the process is known as a nonhomogeneous Markov chain. Note that the concepts of a Markov chain’s having stationary transition probabilities and being a stationary random process should not be confused. The Markov process, in general, is not stationary. We shall consider only homogeneous Markov chains in this section. 

## A. Transition Probability Matrix: 

Let {X,, n >= 0} be a homogeneous Markov chain with a discrete infinite state space E = {0, 1, 2,...}. Then 

ij = P(X, =X, = ih iz0,j/20 (5.33) 

regardless of the value of n. A transition probability matrix of {X,,n > 0} is defined by 

**==> picture [135 x 34] intentionally omitted <==**

**----- Start of picture text -----**<br>
Poo Pos: Por *""<br>P=[p,] = Pio Pais Pra 7°<br>P2o P21 P22 °*"*<br>**----- End of picture text -----**<br>


where the elements satisfy 

**==> picture [294 x 18] intentionally omitted <==**

166 

RANDOM PROCESSES 

[CHAP 5 

In the case where the state space E is finite and equal to {1, 2,..., m}, P is m x m dimensional; that is, 

**==> picture [417 x 85] intentionally omitted <==**

**----- Start of picture text -----**<br>
Pry Py2 *'*) Pim<br>mi Pm2 ut Pram<br>where pi = Y pi = 1 i=1,2,...,m (5.35)<br>g=t<br>**----- End of picture text -----**<br>


A square matrix whose elements satisfy Eq. (5.34) or (5.35) is called a Markov matrix or stochastic matrix. 

## B. Higher-Order Transition Probabilities—Chapman-Kolmogorov Equation: 

Tractability of Markov chain models is based on the fact that the probability distribution of {X,,, 1 = 0} can be computed by matrix manipulations. Let P = [p,;) be the transition probability matrix of a Markov chain {X,, n > 0}. Matrix powers of P are defined by 

P? = pp 

with the (i, f)th element given by 

**==> picture [65 x 18] intentionally omitted <==**

Note that when the state space E is infinite, the series above converges, since by Eq. (5.34), > Pix Pry S > Pix = 1 k k 

Similarly, P? = PP? has the (i, /)th element 

**==> picture [247 x 59] intentionally omitted <==**

and in general, P"*’ = PP" has the (i, f)th element 

Finally, we define P® = I, where I is the identity matrix. The n-step transition probabilities for the homogeneous Markov chain {X,, n > 0} are defined by 

P(X, = j|Xo =i) 

Then we can show that (Prob. 5.70) 

piv” = P(X, =f|Xo =i) (5.37) 

We compute p,;”” by taking matrix powers. The matrix identity 

when written in terms of elements 

pr+m — prp™ n,m>0 pm => pia Pas (5.38) k 

CHAP. 5] 

RANDOM PROCESSES 

167 

is known as the Chapman-Kolmogorov equation. It expresses the fact that a transition from i toj in n +m steps can be achieved by moving from i to an intermediate & in n steps (with probability p,'”), and then proceeding to j from k in m steps (with probability p,,”). Furthermore, the events “go from i to k in n steps” and “go from & toj in m steps” are independent. Hence the probability of the transition from i toj in n+ m steps via i, k, j is p,”p,;°". Finally, the probability of the transition from i to j is obtained by summing over the intermediate state k. 

## C. The Probability Distribution of {X, , 1 > 0}: 

Let pn) = P(X, = i) and 

## where 

p(n) = [poln) pln) p(n) -**] ¥ p,(n) = 1 k 

Then p(0) = P(X = i) are the initial-state probabilities, 

PO) = [po(0) pi(0) p(0) --*) 

is called the initial-state probability vector, and p(n) is called the state probability vector after n transitions or the probability distribution of X,,. Now it can be shown that (Prob. 5.29) 

p(n) = p(0)P” (5.39) 

which indicates that the probability distribution of a homogeneous Markov chain is completely determined by the one-step transition probability matrix P and the initial-state probability vector p(0). 

## D. Classification of States: 

## 1. Accessible States: 

State j is said to be accessible from state i if for some n > 0, p," > 0, and we write i> j. Two states i and j accessible to each other are said to communicate, and we write i<j. If all states communicate with each other, then we say that the Markov chain is irreducible. 

## 2, Recurrent States: 

**==> picture [417 x 192] intentionally omitted <==**

168 

RANDOM PROCESSES 

[CHAP 5 

That is, starting from j, the probability of eventual return to j is one. A recurrent statej is said to be positive recurrent if 

**==> picture [400 x 147] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(T,|Xo =f) < 2 (5.45)<br>state j is said to be null recurrent if<br>E(T;|Xo =j) = © (5.46)<br>that<br>x“<br>E(T|Xo =) = ¥ nf” (5.47)<br>n=0<br>States:<br>State j is said to be transient (or nonrecurrent) if<br>fy = PT, < 2|Xo =) <1 (5.48)<br>**----- End of picture text -----**<br>


and state j is said to be null recurrent if 

Note that 

3. Transient States: 

In this case there is positive probability of never returning to statej. 

4. Periodic and Aperiodic States: 

We define the period of statej to be 

d(j) = ged{n > 1: p,” > 0} 

where gcd stands for greatest common divisor. 

If d(j) > 1, then statej is called periodic with period d(j). If d(j) = 1, then statej is called aperiodic. Note that whenever p;; > 0,j is aperiodic. 

## 5. Absorbing States: 

Statej is said to be an absorbing state if p,, = 1; that is, once statej is reached, it is never left. 

## E. Absorption Probabilities: 

Consider a Markov chain X(n) = {X,, n > 0} with finite state space E = {1, 2,..., N} and transition probability matrix P. Let A = {1,..., m} be the set of absorbing states and B = {m+ 1,..., N} be a set of nonabsorbing states. Then the transition probability matrix P can be expressed as 

**==> picture [262 x 92] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 Os 0 0 tes 0<br>: Don : tnt : 1 Oo<br>Pm+1.1 . ve Pm+i,m Pm+i,m+1 ut Pm+i1,N<br>PN. "ttt PN.m Pr.m+t  *""  — PN,N<br>**----- End of picture text -----**<br>


where | is an m x m identity matrix, O is an m x (N — m) zero matrix, and 

**==> picture [417 x 64] intentionally omitted <==**

**----- Start of picture text -----**<br>
Pm+t,1 ure Pmt+i,m Pmti,mt+1 use Pm+i,Nn<br>R=] 200i: Q=| 2 i: (5.496)<br>Pn. "7" PNLm Prrmt+t 7° PNW<br>Note that the elements of R are the one-step transition probabilities from nonabsorbing to absorbing<br>states, and the elements of Q are the one-step transition probabilities among the nonabsorbing states.<br>**----- End of picture text -----**<br>


CHAP. 5] 

RANDOM PROCESSES 

169 

## Let U = [u,;], where 

## Uj = P{X, = jl A)|Xo = ke B)} 

It is seen that U is an (N — m) x m matrix and its elements are the absorption probabilities for the various absorbing states. Then it can be shown that (Prob. 5.40) 

## U=(1—Q)'R=OR (5.50) 

The matrix ® = (J — Q)~? is known as the fundamental matrix of the Markov chain X(n). Let J denote the total time units (or steps) to absorption from state k. Let 

T= [Ta +1 Th+2 °°" Ty] 

Then it can be shown that (Prob. 5.74) 

**==> picture [288 x 25] intentionally omitted <==**

where @,; is the (k, i)th element of the fundamental matrix ®. 

## F. Stationary Distributions: 

Let P be the transition probability matrix of a homogeneous Markov chain {X,, n > 0}. If there exists a probability vector p such that 

pP =p (5.52) 

then p is called a stationary distribution for the Markov chain. Equation (5.52) indicates that a stationary distribution p is a (left) eigenvector ofP with eigenvalue 1. Note that any nonzero multiple of p is also an eigenvector of P. But the stationary distribution p is fixed by being a probability vector; that is, its components sum to unity. 

## G. Limiting Distributions: 

A Markov chain is called regular if there is a finite positive integer m such that after m time-steps, every state has a nonzero chance of being occupied, no matter what the initial state. Let A >O denote that every element a,; of A satisfies the condition a;; > 0. Then, for a regular Markov chain with transition probability matrix P, there exists an m > 0 such that P” > O. For a regular homogeneous Markov chain we have the following theorem: 

## THEOREM 5.5.1 

Let {X,, n> 0} be a regular homogeneous finite-state Markov chain with transition matrix P. Then 

lim P" = P 

**==> picture [22 x 12] intentionally omitted <==**

where P is a matrix whose rows are identical and equal to the stationary distribution p for the Markov chain defined by Eq. (5.52). 

## 5.6 POISSON PROCESSES 

## A. Definitions: 

Let ¢ represent a time variable. Suppose an experiment begins at t = 0. Events of a particular kind occur randomly, the first at T,, the second at T,, and so on. The r.v. 7; denotes the time at which the ith event occurs, and the values ¢; of T; (i = 1, 2,...) are called points of occurrence (Fig. 5-1). 

170 

RANDOM PROCESSES 

[CHAP 5 

**==> picture [403 x 54] intentionally omitted <==**

**----- Start of picture text -----**<br>
+$— 7, oe 7, 7, '+——7, ——1<br>a"=<br>0 4 b 4 fel J<br>Fig. 5-1<br>**----- End of picture text -----**<br>


**==> picture [416 x 12] intentionally omitted <==**

and T,=0. Then Z, denotes the time between the (n — 1)st and the nth events (Fig. 5-1). The sequence of ordered r.v.’s {Z,, n = 1} is sometimes called an interarrival process. If all r.v.’s Z, are independent and identically distributed, then {Z,, n > 1} is called a renewal process or a recurrent process. From Eq. (5.54), we see that 

where 7, denotes the time from the beginning until the occurrence of the nth event. Thus, {T,, » = 0} is sometimes called an arrival process. 

## B. Counting Processes: 

A random process { X(t), t = 0} is said to be a counting process if X(t) represents the total number of “events” that have occurred in the interval (0, t). From its definition, we see that for a counting process, X(t) must satisfy the following conditions: 

1. X(t) > 0 and X(0) = 0. 

2. X(t) is integer valued. 

3. X(s)< X(t) ifs <t. 

4. X(t) — X(s) equals the number of events that have occurred on the interval (s, 1). 

A typical sample function (or realization) of X(t) is shown in Fig. 5-2. 

A counting process X(t) is said to possess independent increments if the numbers of events which occur in disjoint time intervals are independent. A counting process X(t) is said to possess stationary increments if the number of events in the interval (s + h, t + h}that[is,][X(t] +[h)] —[X(s] +[h}—has][the] same distribution as the number of events in the interval (s, t}—that is, X(t) — X(s}for all s < t and h> 0. 

**==> picture [329 x 107] intentionally omitted <==**

**----- Start of picture text -----**<br>
x(0)<br>4—<br>2—_—<br>| —_!<br>1<br>i) t 4 Hou t<br>Fig. 5-2. A sample function of a counting process.<br>**----- End of picture text -----**<br>


## C. Poisson Processes: 

One of the most important types of counting processes is the Poisson process (or Poisson counting process), which is defined as follows: 

CHAP. 5] 

RANDOM PROCESSES 

171 

## DEFINITION 5.6.1 

A counting process X(t) is said to be a Poisson process with rate (or intensity) A{ > 0) if 

1. xX(0)=0. 2. X(t) has independent increments. 

3. The number of events in any interval of length ¢ is Poisson distributed with mean At; that is, for alls,t > 0, 

**==> picture [416 x 64] intentionally omitted <==**

**----- Start of picture text -----**<br>
P[X(t — ay At)’<br>+ s) — X(s) =n] =e ar n=0, 1, 2,... (5.55)<br>It follows from condition 3 of Def. 5.6.1 that a Poisson process has stationary increments and that<br>EL X(t)] = At (5.56)<br>**----- End of picture text -----**<br>


Then by Eq. (2.43) (Sec. 2.7C), we have 

Var[X(t)] = At (5.57) 

Thus, the expected number of events in the unit interval (0, 1), or any other interval! of unit length, is just A (hence the name of the rate or intensity). 

An alternative definition of a Poisson process is given as follows: 

## DEFINITION 5.6.2 

A counting process X(t) is said to be a Poisson process with rate (or intensity) A(> 0) if 

1. X(0)=0. 

2. X(t) has independent and stationary increments. 

3. PLX(t + At) — X(t) = 1] =A At + ofAt) 4. PUX(t + At) — X(t) > 2] = ofAt) 

where o(At) is a function of At which goes to zero faster than does At; that is, 

. o(At) lim —— =0 (5.58) aso Al 

- Note: Since addition or multiplication by a scalar does not change the property of approaching zero, even when divided by At, o(At) satisfies useful identities such as o(At) + o(At) = o(At) and ao(At) = o(At) for all constant a. 

It can be shown that Def. 5.6.1 and Def. 5.6.2 are equivalent (Prob. 5.49). Note that from conditions 3 and 4 of Def. 5.6.2, we have (Prob. 5.50) 

PLX(t + At) — X(t) = 0] = 1 — A At + o(At) (5.59) 

Equation (5.59) states that the probability that no event occurs in any short interval approaches unity as the duration of the interval approaches zero. Jt can be shown that in the Poisson process, the intervals between successive events are independent and identically distributed exponential r.v.’s (Prob. 5.53). Thus, we also identify the Poisson process as a renewal process with exponentially distributed intervals. 

The autocorrelation function R,(t, s) and the autocovariance function K,(t, s) of a Poisson process X(t) with rate A are given by (Prob. 5.52) 

Ry{t, s) = A min(t, s) + A?ts (5.60) 

K,(t, s) = A min(t, s) 

(5.61) 

172 

RANDOM PROCESSES 

[CHAP 5 

## 5.7 WIENER PROCESSES 

Another example of random processes with independent stationary increments is a Wiener process. 

## DEFINITION 5.7.1 

A random process { X(t), t = 0} is called a Wiener process if 

- 1, X(t) has stationary independent increments. 

2. The increment X(t) — X(s) (t > s) is normally distributed. 

3. ELX(t)] =0. 

4. x(0)=0. 

The Wiener process is also known as the Brownian motion process, since it originates as a model for Brownian motion, the motion of particles suspended in a fluid. From Def. 5.7.1, we can verify that a Wiener process is a norma! process (Prob. 5.61) and 

E[X(t)] =0 (5.62) Var[X(t)] = o7t (5.63) 

where o? is a parameter of the Wiener process which must be determined from observations. When o* = 1, X(t) is called a standard Wiener (or standard Brownian motion) process. 

The autocorrelation function R,(t,s) and the autocovariance function K,(t,s) of a Wiener process X(t) are given by (see Prob. 5.23) 

R,(t, s) = Kx(t, s) =o? min(t,s) s,t>0 (5.64) 

## DEFINITION 5.7.2 

A random process {X(t), t = 0} is called a Wiener process with drift coefficient p if 

1. X(t) has stationary independent increments. 

2. X(t) is normally distributed with mean yt. 

3. X(0) =0. 

From condition 2, the pdf ofa standard Wiener process with drift coefficient y is given by 

Fx)(x) = a=J2nt1 eT NAN (5.65) 

## Solved Problems 

## RANDOM PROCESSES 

- 5.1. Let X,, Xz, ... be independent Bernoulli r.v.’s (Sec. 2.7A) with P(X, = 1) = p and P(X, = 0) = q=1-—p for all n. The collection of r.v.’s {X,, n = 1} is a random process, and it is called a Bernoulli process. 

   - (a) Describe the Bernoulli process. 

   - (b) Construct a typical sample sequence of the Bernoulli process. 

   - (a) The Bernoulli process {X,, n = 1} is a discrete-parameter, discrete-state process. The state space is E = {0, 1}, and the index set is T = {1, 2,...}. 

CHAP. 5] 

RANDOM PROCESSES 

173 

(6) A sample sequence of the Bernoulli process can be obtained by tossing a coin consecutively. If a head appears, we assign |, and if a tail appears, we assign 0. Thus, for instance, 

**==> picture [351 x 50] intentionally omitted <==**

**----- Start of picture text -----**<br>
n 1 2 3 4 5 6 7 8 9 10 on<br>Coin tossing H T T H H H T H H T tee<br>X, I 0 0 1 I I 0 1 1 0 mee<br>The sample sequence {x,} obtained above is plotted in Fig. 5-3.<br>**----- End of picture text -----**<br>


**==> picture [426 x 156] intentionally omitted <==**

**----- Start of picture text -----**<br>
x,<br>! e ee @e e e<br>0 2 4 6 8 LO n<br>Fig. 5-3. A sample function ofa Bernoulli process.<br>5.2. Let Z,, Zz, ... be independent identically distributed r.v.s with P(Z,=1)=p and<br>P(Z,= -—1)=q=1-—p foralln. Let<br>n<br>xX, = YZ; n=1,2,... (5.66)<br>i=1<br>**----- End of picture text -----**<br>


**==> picture [22 x 12] intentionally omitted <==**

and X, = 0. The collection of r.v.’s {X,, 2 > 0} is a random process, and it is called the simple random walk X(n) in one dimension. 

- (a) Describe the simple random walk X(n). 

- (b) Construct a typical sample sequence (or realization) of X(n). 

- (a) The simple random walk X(n) is a discrete-parameter (or time), discrete-state random process. The state space is E = {..., —2, —1,0, 1, 2,...}, and the index parameter set is T = {0, 1, 2,...}. 

- (b) A sample sequence x(n) of a simple random walk X(n) can be produced by tossing a coin every second and letting x(n) increase by unity if a head appears and decrease by unity if a tail appears. Thus, for instance, 

**==> picture [344 x 34] intentionally omitted <==**

**----- Start of picture text -----**<br>
n 0 } 2 3 4 5 6 7 8 9 10 tee<br>Coin tossing H T T H H H T H H T tee<br>x(n) 0 1 0 -) 0 1 2 1 2 3 2 vee<br>**----- End of picture text -----**<br>


The sample sequence x(n) obtained above is plotted in Fig. 5-4. The simple random walk X(n) specified in this problem is said to be unrestricted because there are no bounds on the possible values of X,. 

The simple random walk process is often used in the following primitive gambling model: Toss a coin. If a head appears, you win one dollar; if a tail appears, you lose one dollar (see Prob. 5.38). 

- 5.3. Let {X,, n= 0} be a simple random walk of Prob. 5,2. Now let the random process X(t) be defined by 

## X(t)= X, n<t<n+1 

## (a) Describe X(t). 

## (b) Construct a typical sample function of X(t). 

- (a) The random process X(t) is a continuous-parameter (or time), discrete-state random process. The state space is E = {..., —2, —1,0, 1, 2,...}, and the index parameter set is T = {t, t > 0}. 

- (b) A sample function x(t) of X(t) corresponding to Fig. 5-4 is shown in Fig. 5-5. 

174 

RANDOM PROCESSES 

[CHAP 5 

**==> picture [339 x 266] intentionally omitted <==**

**----- Start of picture text -----**<br>
x(n}<br>3e<br>2e e e<br>|eee<br>0<br>24 6 8 10 n<br>-l e<br>-2<br>Fig. 5-4 A sample function of a random walk.<br>x(t)<br>3 VV—_=<br>1 4<br>2 = — ——<br>, 1| 1<br>|<br>' ' !<br>t<br>01<br>2' I 6 8 10 t<br>-I a<br>2<br>**----- End of picture text -----**<br>


Fig. 5-5 

## 5.4. Consider a random process X(t) defined by 

X(t) = Y cos wt t>0 

where q@ is a constant and Y is a uniform r.v. over (0, 1). 

   - (a) Describe X(t). 

   - (b) Sketch a few typical sample functions of X(¢). 

   - (a) The random process X(t) is a continuous-parameter (or time), continuous-state random process. The state space is E = {x: —1 <x < 1} and the index parameter set is T = {1:1 > O}. 

   - (b) Three sample functions of X(t} are sketched in Fig. 5-6. 

- 5.5. Consider patients coming to a doctor’s office at random points in time. Let X, denote the time (in hours) that the mth patient has to wait in the office before being admitted to see the doctor. 

   - (a) Describe the random process X(n) = {X,,n = 1}. 

   - (b) Construct a typical sample function of X(n). 

   - (a) The random process X{n) is a discrete-parameter, continuous-state random process. The state space is E = {x: x > 0), and the index parameter set is T = {1, 2,...}. 

   - (b) Asample function x(n) of X(n)} is shown in Fig. 5-7. 

## CHARACTERIZATION OF RANDOM PROCESSES 

5.6. Consider the Bernoulli process of Prob. 5.1. Determine the probability of occurrence of the sample sequence obtained in part (b) of Prob. 5.1. 

CHAP. 5] 

RANDOM PROCESSES 

175 

**==> picture [185 x 283] intentionally omitted <==**

**----- Start of picture text -----**<br>
x<br>1<br>Y=1<br>i<br>(1)<br>1<br>2<br>Y=31<br>t<br>x4)<br>y=0<br>i)<br>**----- End of picture text -----**<br>


**==> picture [2 x 5] intentionally omitted <==**

**----- Start of picture text -----**<br>
t<br>**----- End of picture text -----**<br>


Fig. 5-6 

Since X,,'s are independent, we have 

P(X = Xy, X= X= Xqy 001) X= Xq) = P(X, = Xy)P(X2 = Xp) ++ P(X, = x) Thus, for the sample sequence of Fig. 5-3, 

**==> picture [374 x 241] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(X = Xy, X= X= Xqy 001) X= Xq) = P(X, = Xy)P(X2 = Xp) ++ P(X, = x) (5.67)<br>for the sample sequence of Fig. 5-3,<br>P(X,= 1, X,=0, X, =0,X,=1,X,=1,X, = 1, X,=0, Xg = 1, Xo = 1, X1) = 0) = p°q*<br>x(n)<br>ian<br>2 4 6 8 10 12 n<br>Fig. 5-7<br>**----- End of picture text -----**<br>


176 

RANDOM PROCESSES 

(CHAP 5 

5.7. Consider the random process X(t) of Prob. 5.4. Determine the pdfs of X(t) at t = 0, 2/4, 2/2, T/@. 

For tr = 0, X(0) = Y cos 0 = Y. Thus, 

**==> picture [135 x 66] intentionally omitted <==**

**----- Start of picture text -----**<br>
Frol) = ‘0| O<x<totherwise<br>n/4 = t/\/2 Y. Thus,<br>Srecaofx) = J2 0<x<I//2<br>Kinja VQ otherwise<br>**----- End of picture text -----**<br>


For t = 2/4, X(n/4w) = Y¥ cos n/4 = t/\/2 Y. Thus, 

For ( = n/2@, X(n/2w) = Y cos n/2 = 0; that is, X(2/2w) = 0 irrespective of the value of ¥Y. Thus, the pmf of X(w/2@) is 

PX(n/ 20) = P(X =0)=1 For t = x/w, X(x/w) = ¥ cos x = —Y. Thus, Franiah2) = ‘0| otherwise—-l<x<0 

- 5.8. Derive the first-order probability distribution of the simple random walk X(n) of Prob. 5.2. 

The first-order probability distribution of the simple random walk X(n) is given by 

p(k) = P(X, =k) 

where k is an integer. Note that P(X, = 0) = 1. We note that p,(k) = 0 ifn <|k| because the simple random walk cannot get to level k in less than |k| steps. Thus, n > |k|. 

Let N,~ and N,~ be the r.v.’s denoting the numbers of +1s and —Is, respectively, in the first n steps. Then 

**==> picture [231 x 26] intentionally omitted <==**

Adding Eas. (5.68) and (5.69), we get 

N,' =4n+ X,) (5.70) 

Thus, X, =k if and only if N,* = 4(n + k). From Eq. (5.70), we note that 2N,* =n+ X, must be even. Thus, X,, must be even ifn is even, and X,, must be odd if n is odd. We note that N,,* is a binomial r.v. with parameters (n, p). Thus, by Eq. (2.36), we obtain 

**==> picture [286 x 23] intentionally omitted <==**

where n > |k|, and n and k are either both even or both odd. 

## 5.9. Consider the simple random walk X(n) of Prob. 5.2. 

- (a) Find the probability that X(n) = —2 after four steps. 

- (b) Verify the result of part (a) by enumerating all possible sample sequences that lead to the value X(n) = —2 after four steps. 

**==> picture [310 x 36] intentionally omitted <==**

CHAP. 5] 

RANDOM PROCESSES 

177 

**==> picture [435 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
x(n} X(7) x(n) x(7)<br>22<br>1e I 1 1<br>0 0 4) 0<br>2 4 2 4 2 4 2 4<br>-l e -l e e -l e @ -I e<br>_2 e -2 e -2 e e -2 e e<br>=3 3 -3 3 e<br>Fig. 5-8<br>**----- End of picture text -----**<br>


- (b) All possible sample functions that lead to the value X, = —2 after 4 steps are shown in Fig. 5-8. For each sample sequence, P(X, = — 2) = pq®. There are only four sample functions that lead to the value X, = --2 after four steps. Thus P(X, = —2) = 4pq?. 

5.10 Find the mean and variance of the simple random walk X(n) of Prob. 5.2. 

From Eq, (5.66), we have 

**==> picture [398 x 112] intentionally omitted <==**

Then, because the Z, are iid r.v.’s and X) = 0, by Eqs. (4.108) and (4.112), we have 

E(X,) = #( >hed 2,) = nE(Z,) Var(X,) = Var yk=1 2,) =n Var(Z,) Now E(Z,) = (Ip +(—la=p-4 (5.74) E(Z,”) = ()?p +(—I*geptq=l (5.75) Thus Var(Z,) = E(Z,”) — [E(Z,)]? = | —(p — 4)? = 4pq (5.76) Hence, E(X,,) = n(p — 4) q=l-—p (5.77) Var(X,) = 4npq q=l-p (5.78) 

Note that ifp = q = 4, then 

E(X,) = 0 (5.79) Var(X,) =n (5.80) 

5.11. Find the autocorrelation function Ry(n, m) of the simple random walk X(n) of Prob. 5.2. 

178 

RANDOM PROCESSES 

(CHAP 5 

From Eq. (5.73), we can express X,, as 

**==> picture [250 x 17] intentionally omitted <==**

**==> picture [287 x 28] intentionally omitted <==**

By Eq. (5.7), 

R,(n, m) = E[X(n)X(m)] = E(X,, X,,) 

Then by Eq. (5.82), 

**==> picture [315 x 28] intentionally omitted <==**

Using Eqs. (5.74) and (5.75), we obtain 

**==> picture [398 x 38] intentionally omitted <==**

Note that if p = q = 4, then 

Ry(n, m) = min(n, m) n,m>0O (5.85) 

5.12. Consider the random process X(t) of Prob. 5.4; that is, 

X(t) = Y cos wt t>0 

where @ is a constant and Y is a uniform r.v. over (0, 1). 

- (a) Find ELX(t)). 

- (b) Find the autocorrelation function R(t, s) of X(t). 

- (c) Find the autocovariance function K,(t, s) of X(¢). 

- (a) From Eqs. (2.46) and (2.91), we have E(Y) = } and E(Y?) = 3. Thus 

E{X(t)] = E(Y cos wt) = E(Y) cos wt = $ cos wt (5,86) 

- (b) By Eq. (5.7), we have 

Ry(t, s) = EL X(t)X(s)] = E(Y? cos wt cos ws) = E(Y”) cos wt cos ws = 4 COS wt cos ws (5.87) 

- (c) By Eq. (5.10), we have 

K x(t, s) = Ry(t, s) — ELX()JELX(s)} = } CoS wt cos ws — $ cos wt cos ws = js COS wt cos ws (5.88) 

- 5.13. Consider a discrete-parameter random process X(n) = {X,,n > 1} where the X,’s are iid r.v.'s with common cdf F,(x), mean yp, and variance o?. 

   - (a) Find the joint cdf of X(n). 

   - (b) Find the mean of X(n). 

   - (c) Find the autocorrelation function R,(n, m) of X(n). 

   - (d) Find the autocovariance function K ,(n, m) of X(n). 

CHAP. 5] 

RANDOM PROCESSES 

179 

(a) Since the X,’s are iid r.v.’s with common cdf F(x), the joint cdf of X(n) is given by Eylsis ons 8) = TLFed = Fate 

**==> picture [20 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
(5.89)<br>**----- End of picture text -----**<br>


(b) The mean of X(n) is 

Lx(n) = E(X,) = ub for all n (5.90) 

(c) Ifn +m, by Eqs. (5.7) and (5.90), 

Ry(n, m) = E(X,X,,) = E(X,)E(Xq) = 12 

If n = m, then by Eq. (2.31), 

**==> picture [25 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
Hence,<br>**----- End of picture text -----**<br>


(a) By Eq. (5.10), 

**==> picture [284 x 84] intentionally omitted <==**

## CLASSIFICATION OF RANDOM PROCESSES 

5.14. Show that a random process which is stationary to order n is also stationary to all orders lower than n. 

Assume that Eq. (5.14) holds for some particular n; that is, 

P{X(t,) < xy, ..., X(t,) S xq} = P{X(t, +1) Sx, ..., X(t, + 1) SX} 

for any t. Letting x, — 00, we have [see Eq. (3.63)] 

P{X(t,) SXy,.0-, X(th-y) S Xp—p} = P{X(ty + Sy, -.., X(t +S X43 

and the process is stationary to order n ~ 1. Continuing the same procedure, we see that the process is stationary to all orders lower than n. 

## 5.15. Show that if {X(t}, t € T} is a strict-sense stationary random process, then it is also WSS. 

Since X(t) is strict-sense stationary, the first- and second-order distributions are invariant through time translation for all c € 7. Then we have 

udt) = ELX(1)] = ELX(t + 1)) = w(t + 0) 

and hence the mean function y,{t) must be constant; that is, 

E[X(t)] = u (constant) 

Similarly, we have 

EL X(s)X(t)] = E[X(s + 1)X(t + 2)] 

so that the autocorrelation function would depend on the time points s and t only through the difference |t — s|. Thus, X(t) is WSS. 

- 5.16. Let {X,, 1 > 0} be a sequence of iid r.v.’s with mean 0 and variance 1. Show that {X,, n > 0} is a WSS process. 

By Eq. (5.90), 

E(X,,) = 0 (constant) for all n 

180 

RANDOM PROCESSES 

[CHAP 5 

and by Eq. (5.91), 

Ryn, n+ k) = E(X,Xqae) =ae : * which depends only on k. Thus, {X,} is a WSS process. 

- 5.17. Show that if a random process X(t) is WSS, then it must also be covariance stationary. 

If X(t) is WSS, then 

## Now 

E[X(t)] = u (constant) for all t Ry(t, t + t)] = Ry{z) for all ¢ Ky(t, t+ t) = Cov[X (X(t + t)] = Rylt, t+ 0) — ELX(QIELX(t + 2) = R,(t) — y? 

which indicates that K ,{t, f+ t) depends only on 7; thus, X(t) is covariance stationary. 

- 5.18. Consider a random process X(t) defined by 

X(t) = U cos wt + V sin wt -x<t< 0 (5.93) 

where w is constant and U andV are r.v.’s. 

(a) Show that the condition 

E(U) = E(V) = 0 (5.94) 

is necessary for X(t) to be stationary. 

(b) Show that X(t) is WSS if and only if U and V are uncorrelated with equal variance; that is, E(UV) = 0 E(U2) = E(V?) =o? (5.95) 

(a) Now 

By{t) = ELX()] = E(U) cos wt + E(V) sin wt 

must be independent of t for X(t) to be stationary. This is possible only if py(t)=0, that is, E(U) = E(V) = 0. (6) If X(t) is WSS, then 

## ELX?(0)) = | x(=)| = Ry) = 0? 

But X(0) = U and X(x/2w) = V; thus 

E(U?) = E(V2) = oy? = 0? 

Using the above result, we obtain 

Ry(t, +t) = ELX()X(t + 2] = E{(U cos wt + V sin wt)[U cos w(t + t) + V sin w(t + 13} = 67 cos wt + E(UV) sin(2wt + wr) (5.96) 

which will be a function of z only if E(UV) = 0. Conversely, if E(UV) = 0 and E(U?) = E(V?) = o?, then from the result of part (@) and Eq. (5.96), we have 

Bylt) =0 

Rt, (+ t) = 6? cos wt = R(t) 

Hence, X(t) is WSS. 

CHAP, 5] 

RANDOM PROCESSES 

181 

## 5.19. Consider a random process X(t) defined by 

X(t)= Ucost+V sint -x<t<aw where U and V are independent r.v.’s, each of which assumes the values —2 and 1 with the probabilities 4 and 4, respectively. Show that X(t) is WSS but not strict-sense stationary. 

We have 

E(U) = E(V) = $(—2) + #1) =0 E(U*) = E(V*) = $(—2)* + $1)? = 2 

Since U and V are independent, 

## E(UV) = E(U)E(V) = 0 

Thus, by the results of Prob. 5.18, X(t) is WSS. To see if X(t) is strict-sense stationary, we consider ELX°(t)]. 

E[X3(t)] = E[(U cos t + V sin t)*] = E(U*) cos? t + 3E(U7V) cos? t sin t + 3E(UV?) cos ¢ sin? ¢ + E(V%) sin? ¢ 

Now E(U°) = E(V*) = $(—2)3 + 3(1)3 = —2 E(U*V) = E(U*)E(V) = 0 E(UV?) = E(U)E(V?) =0 Thus E(X3(t)] = —2(cos? t + sin? t) 

which is a function of t. From Eq. (5.16), we see that all the moments of a strict-sense stationary process must be independent of time. Thus X(t) is not strict-sense stationary. 

## §.20. Consider a random process X(t) defined by 

X(t) = A cos(@t + O) —-am<t<@ where A and q@ are constants and © is a uniform r.v. over (—72, 7). Show that X(t) is WSS. 

From Eq. (2.44), we have 

**==> picture [397 x 57] intentionally omitted <==**

Setting s = ¢ + t in Eq. (5.7), we have 

**==> picture [309 x 71] intentionally omitted <==**

Since the mean of X(t) is a constant and the autocorrelation of X(t) is a function of time difference only, we conclude that X(t) is WSS. 

- 5.21. Let {X(t), t = 0} be a random process with stationary independent increments, and assume that X(0) = 0. Show that 

E[X(t)] = wyt 

(5.99) 

182 

RANDOM PROCESSES 

[CHAP 5 

## where uw, = ELX(1)]. 

## Let f(t) = E[X(t)] = ELX(s) — X(0)] 

Then, for any ¢ and s and using Eq. (4./08) and the property of the stationary independent increments, we have 

f(t +s) = E[X(t+s)- XO] 

= E[X(t + s) — X(s) + X(s) — X(0)] 

= E[X(t + s) — X(s)] + E[X(s) — X(0)] = E[X(t) — X(0)] + EL X(s) — X(0)] =f(t) + f(s) (5.100) 

The only solution to the above functional equation is f(t) = ct, where c is a constant. Since c = f(1) = E(LX(1)], we obtain 

ELX())=4jt wy = ELX(1)] 

- 5.22. Let {X(t), t > 0} be a random process with stationary independent increments, and assume that X(0) = 0. Show that 

(a) Var[X(t)] = o,7t (5.101) (b) Var[X(t) — X(s)]=6,27(t—s) t>s (5.102) 

where o ,? = Var[X(1)]. 

- (a) Let g(t) = Var[ X(t)] = Var[ X(t) — X(0)] 

Then, for any ¢ and s and using Eq. (4.112) and the property of the stationary independent increments, we get 

g(t + s) = Var[X(t + s) — X(0)] 

= Var[X(t + s) — X(s) + X(s) — X(0)] 

= Var({X(t + s) — X(s)] + Var(X(s) — X(0)] 

= Var(X(t) — X(0)] + Var[X(s) — X(0)] = g(t) + g(s) 

which is the same functional equation as Eq. (5./00). Thus, g(t) = kt, where k is a constant. Since k = g(1) = Var[X(1)], we obtain 

Var[X(t)] = 0,7t o,? = Var[X(1)] 

- (b) Lett > s. Then 

Var[X(t)] = Var[X(t) — X(s) + X(s) — X(0)] = Var[ X(t) — X(s)] + Var[X(s) — X(0)] = Var[X(t) — X(s)] + Var[X(s)] 

Thus, using Eq. (5./01), we obtain 

Var[X(t) — X(s)] = Var[X(t)] — Var[X(s)] = ¢,7(¢ — s) 

- 5.23. Let {X(t), t = 0} be a random process with stationary independent increments, and assume that X(0) = 0. Show that 

Cov[X(t), X(s)] = Ky(t, 8) = 0,7 min(t, s) (5.103) 

where o,* = Var[X(1)]. 

CHAP. 5] 

RANDOM PROCESSES 

183 

By definition (2.28), 

Var[ X(t) — X(s)] = B({X() ~ X(s) ~ ELX( — X(5)]}) 

= E[({X(t) — E[X(t)]} — {X(s) — E[X(s)}})7] 

- = E({X(t) — ELX()]}? — 2(X(0) — ELX(O]}{X(s) — ELX(s)]} + (X(s) — ELX(S)]}) = Var[X(t)] — 2 Cov[ X(t), X(s)] + Var[X(s)] 

Thus, Cov[X(t), X(s)] = ${Var[X(t)] + Var[X(s)] — Var[X(t) — X(s)]} 

Using Eqs. (5.101) and (5.102), we obtain 

or where o,? = Var[X(1)]. 

**==> picture [182 x 38] intentionally omitted <==**

- 5.24. (a) Show that a simple random walk X(n) of Prob, 5.2 is a Markov chain. 

   - (b) Find its one-step transition probabilities. 

   - (a) From Eq. (5.73) (Prob. 5.10), X(n) = {X,, n = 0} can be expressed as 

**==> picture [130 x 16] intentionally omitted <==**

**----- Start of picture text -----**<br>
X,=0 X,= ¥Z,; n>t<br>i=<br>**----- End of picture text -----**<br>


where Z, (n = 1, 2,...) are iid r.v.’s with P(Z, =k) =a, (k=1, -L) and a; =p a_,;=q=1-p Then X(n) = {X,,, n = 0} is a Markov chain, since P(X +1 = ine 1X0=9, X= iy, Xn= I) = P(Zys + in = ins |Xq =0, X, =i;,..., X, = i,) = PZ a4. = inet — bn) = Ging yin = P(X = ba | Xn = A) 

since Z,4, is independent of Xo, X4,..., Xp. 

- (b) The one-step transition probabilities are given by 

**==> picture [202 x 32] intentionally omitted <==**

**----- Start of picture text -----**<br>
p k=j+l<br>Pr = P(X,=k|X,-,=f))=\qel—p k=j-]<br>0 otherwise<br>**----- End of picture text -----**<br>


which do not depend on n. Thus, a simple random walk X(n) is a homogeneous Markov chain. 

- 5.25. Show that for a Markov process X(t), the second-order distribution is sufficient to characterize X(t). 

Let X(t) be a Markov process with the nth-order distribution 

F(Xys X25 0005 Xn bay bay eves bn)= P{X (ty) SX, X (tq) S Xz, 0, Xl) S Ky} Then, using the Markov property (5.26), we have 

FryfX1, Xq5 0-25 Xqi Cys bas ees En) = PEX(t,) S X,| X(t) Sy, X (tq) S XQ, ---, X(th- 1) S Xn-1} x P{X(t,) <x, X(t2) S xX2,---, X(ty-1) S Xp_1} = P{X (ty) < Xq| X(ty—1) S Xn—bP (Xs es nets Lay ees bead) Applying the above relation repeatedly for lower-order distribution, we can write 

FryXq. X25 002) Xms bay Lay oe Oy) = Fey, ty) T] P{X (ty) S x1 Xe 1) S Xe-1} (5.104) k=2 

184 

RANDOM PROCESSES 

[CHAP 5 

Hence, all finite-order distributions of a Markov process can be completely determined by the second-order distribution. 

## 5.26. Show that if a normal process is WSS, then it is also strict-sense stationary. 

**==> picture [398 x 59] intentionally omitted <==**

Now we translate all of the time instants ¢,, t,, ..., ¢, by the same amount t. The joint characteristic function of[the][new][r.v.’s][X(t;][+][7),] i = 1, 2,...,.n, is then 

**==> picture [352 x 61] intentionally omitted <==**

which indicates that the joint characteristic function (and hence the corresponding joint pdf) is unaffected by a shift in the time origin. Since this result holds for any n and any set of time instants(t; € T, i = 1, 2,..., n), it follows that if a normal process is WSS, then it is also strict-sense stationary. 

5.27. Let {X(t), —oc <t < oo} be a zero-mean, stationary, normal process with the autocorrelation function 

**==> picture [273 x 83] intentionally omitted <==**

Let {X(t,), i= 1, 2,..., n} be a sequence ofn samples of the process taken at the time instants 

Find the mean and the variance of the sample mean 

**==> picture [230 x 23] intentionally omitted <==**

Since X(t) is zero-mean and stationary, we have 

**==> picture [399 x 144] intentionally omitted <==**

## Thus 

and 

CHAP. 5] 

RANDOM PROCESSES 

185 

By Eq. (5.107), 

## Thus 

**==> picture [292 x 61] intentionally omitted <==**

## DISCRETE-PARAMETER MARKOV CHAINS 

5.28. Show that if P is a Markov matrix, then P” is also a Markov matrix for any positive integer n. 

**==> picture [245 x 44] intentionally omitted <==**

Then by the property of a Markov matrix [Eq. (5.35)], we can write 

or 

## where 

**==> picture [261 x 92] intentionally omitted <==**

**----- Start of picture text -----**<br>
Pur Pir 7" Pam | I !<br>Pi2 P22 *** Pam || _ 1<br>Pm Pm2 ue Primm I !<br>Pa=a (5.111)<br>at=f[l 1: 1]<br>**----- End of picture text -----**<br>


Premultiplying both sides of Eq. (5.111) by P, we obtain 

P?a = Pa=a 

which indicates that P? is also a Markov matrix. Repeated premultiplication by P yields 

Plaza 

which shows that P” is also a Markov matnx. 

5.29. Verify Eq. (5.39); that is, 

## p(n) = p(0)P” 

We verify Eq. (5.39) by induction. If the state of XQ is i, state X, will bej only if a transition is made from i to j. The events {X) = i, i = 1, 2,...} are mutually exclusive, and one of them must occur. Hence, by the law of total probability [Eq. (7.44)], 

**==> picture [397 x 35] intentionally omitted <==**

In terms of vectors and matrices, Eq. (5.112) can be expressed as 

**==> picture [44 x 9] intentionally omitted <==**

**==> picture [24 x 9] intentionally omitted <==**

Thus, Eq. (5.39) is true for n = 1. Assume now that Eq. (5.39) is true for n = k; that is, 

p(k) = p(0)P* 

186 

RANDOM PROCESSES 

(CHAP 5 

Again, by the law of total probability, 

**==> picture [398 x 36] intentionally omitted <==**

In terms of vectors and matrices, Eq. (5.114) can be expressed as 

p(k + 1) = p(k)P = p(0)P*P = p(0)P**! (5.115) 

which indicates that Eq. (5.39) is true for k + 1. Hence, we conclude that Eq. (5.39) is true for alln > 1. 

- 5.30. Consider a two-state Markov chain with the transition probability matrix 

**==> picture [380 x 189] intentionally omitted <==**

(a) Show that the n-step transition probability matrix P” is given by 

(b) Find P” when n- oo. (a) From matrix analysis, the characteristic equation of P is 

**==> picture [380 x 200] intentionally omitted <==**

Thus, by Eq. (5.118), we obtain 

(b+) IfO0<a<1,0<b<1,then0<1—a<Jand|1—a—b6|<1.Solim,.,(1 — a— 5)" =0and lim 1 ba ne P? = ——lt "| Note that a limiting matrix exists and has the same rows (see Prob. 5.47). 

5.31. An example of a two-state Markov chain is provided by a communication network consisting of the sequence (or cascade) of stages of binary communication channels shown in Fig. 5-9. Here X, 

CHAP. 5] 

RANDOM PROCESSES 

187 

**==> picture [119 x 84] intentionally omitted <==**

**----- Start of picture text -----**<br>
Xx, ,=0 l-a x, =0<br>x, ,=) ]~pb x, =!<br>**----- End of picture text -----**<br>


Fig. 5-9 Binary communication network. 

denotes the digit leaving the nth stage of the channel and X, denotes the digit entering the first stage. The transition probability matrix of this communication network is often called the channel matrix and is given by Eq. (5.116); that is, 

**==> picture [187 x 21] intentionally omitted <==**

Assume that a = 0.1 and b = 0.2, and the initial distribution is P(X) = 0) = P(X, = 1) = 0.5. 

- (a) Find the distribution of X,. 

- (b) Find the distribution of X, when n > o., 

- (a) The channel matrix of the communication network is 

   - p= 0.9 0.1 0.2 0.8 

and the initial distribution is 

p(0) = [0.5 0.5] 

By Eq. (5.39), the distribution of X,, is given by 

**==> picture [187 x 129] intentionally omitted <==**

Letting a = 0.1 and b = 0.2 in Eq. (5.117), we get 

Thus, the distribution of X, is 

**==> picture [159 x 71] intentionally omitted <==**

188 

RANDOM PROCESSES [CHAP 5 

**==> picture [315 x 71] intentionally omitted <==**

**----- Start of picture text -----**<br>
that is,<br>P(( X ,,, == 0)0)  ==23 -———(0.7)"6 and P(X,(X, ==!)1) 31 + (07)=~4+——6<br>(b) Since lim, .(0.7)" = 0, the distribution of X,, when n— © is<br>PX, =0=% and P(X, =1)=4<br>**----- End of picture text -----**<br>


5.32. Verify the transitivity property of the Markov chain; that is, ifi sj andj> k, then i k. By definition, the relations i j and j-» k imply that there exist integers n and m such that p,” > 0 and p,'” > 0. Then, by the Chapman-Kolmogorov equation (5.38), we have Pe =F a Pa = Pi Dy’ > O (5.122) 

Therefore i > k. 

## 5.33. Verify Eq. (5.42). 

If the Markov chain {X,,} goes from state i to statej in m steps, the first step must take the chain from i to some state k, where k # j. Now after that first step to k, we have m — 1 steps left, and the chain must get to state j, from state k, on the last of those steps. That is, the first visit to state j must occur on the (m — 1)st step, starting now in state k. Thus we must have Sif = pa fO-? m = 2, 3,... ktj 

## 5.34. Show that in a finite-state Markov chain, not all states can be transient. 

Suppose that the states are 0, 1,..., m, and suppose that they are all transient. Then by definition, after a finite amount of time (say 7), state 0 will never be visited; after a finite amount of time (say 7,), state 1 will never be visited; and so on. Thus, after a finite time T = max{To, T,,..., T,,}, no state will be visited. But as the process must be in some state after time T, we have a contradiction. Thus, we conclude that not all states can be transient and at least one of the states must be recurrent. 

5.35. A state transition diagram of a finite-state Markov chain is a line diagram with a vertex corresponding to each state and a directed line between two vertices i and j if pj; > 0. In such a diagram, if one can move from i andj by a path following the arrows, then i j. The diagram is useful to determine whether a finite-state Markov chain is irreducible or not, or to check for periodicities. Draw the state transition diagrams and classify the states of the Markov chains with the following transition probability matrices: 

**==> picture [250 x 118] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 0 0 O05 05<br>(a) P=|]05 O 0 5 0.5 (b) P= 1 0 0 0<br>05 05 0 o 1 0 °<br>: ‘ 0 1 0 0<br>03 04 0 0 03<br>0 1 O O 0<br>(c) P=] 0 0 0 06 04<br>0 0 oO O 1<br>0 0 1 =O 0<br>**----- End of picture text -----**<br>


CHAP. 5] 

RANDOM PROCESSES 

189 

**==> picture [348 x 132] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.3<br>0\<br>|2<br>03 0 0.4<br>0.5 0.5 0.5<br>) 0 4 0.4 |<br>0.5<br>|<br>es 3 2<br>0.5 3 0.6<br>(a) (hb) (ec)<br>**----- End of picture text -----**<br>


Fig. 5-10 State transition diagram. 

- (a) The state transition diagram of the Markov chain with P of part (a) is shown in Fig. 5-10(a). From Fig. 5-10(a), it is seen that the Markov chain is irreducible and aperiodic. For instance, one can get back to state 0 in two steps by going from 0 to | to 0. However, one can also get back to state 0 in three steps by going from 0 to 1 to 2 to 0. Hence 0 is aperiodic. Similarly, we can see that states | and 2 are also aperiodic. 

- (b) The state transition diagram of the Markov chain with P of part (b) is shown in Fig. 5-10(b). From Fig. 5-10(b), it is seen that the Markov chain is irreducible and periodic with period 3. 

- (c) The state transition diagram of the Markov chain with P of part (c) is shown in Fig. 5-10(c). From Fig. 5-10(c), it is seen that the Markov chain is not irreducible, since states 0 and 4 do not communicate, and state | is absorbing. 

## §.36. Consider a Markov chain with state space {0, 1} and transition probability matrix 

**==> picture [32 x 8] intentionally omitted <==**

**----- Start of picture text -----**<br>
10<br>**----- End of picture text -----**<br>


**==> picture [20 x 6] intentionally omitted <==**

**----- Start of picture text -----**<br>
22<br>**----- End of picture text -----**<br>


- (a) Show that state 0 is recurrent. 

- (b) Show that state 1 is transient. 

- (a) By Eqs. (5.41) and (5.42), we have 

**==> picture [146 x 36] intentionally omitted <==**

**----- Start of picture text -----**<br>
foo!= Poo = | fio= Pio = 4<br>foo” = Por fio’ = (0)5 = 0<br>foo” = 9 n2>2<br>**----- End of picture text -----**<br>


Then, by Eqs. (5.43), 

**==> picture [309 x 111] intentionally omitted <==**

Thus, by definition (5.44), state 0 is recurrent. 

- (b) Similarly, we have 

Thus, by definition (5.48), state 1 is transient. 

190 

RANDOM PROCESSES 

[CHAP 5 

## 5.37. Consider a Markov chain with state space {0, 1, 2} and transition probability matrix 

**==> picture [64 x 36] intentionally omitted <==**

Show that state 0 is periodic with period 2. 

The characteristic equation of P is given by 

**==> picture [186 x 32] intentionally omitted <==**

Thus, by the Cayley-Hamilton theorem (in matrix analysis), we have P? = P. Thus, for n > 1, 

**==> picture [204 x 77] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 4 $7]/0 4 3 1 0 0<br>Pe>—= P>=11 0 Of}1 0 O]=/0 4 34<br>1 0 OJL1 0 0 0 4 3<br>044<br>pert. P=/1 0 0<br>1 0 0<br>**----- End of picture text -----**<br>


## Therefore 

d(0) = ged{n = 1: poo” > 0} = ged{2, 5, 6,...} =2 

Thus, state 0 is periodic with period 2. 

Note that the state transition diagram corresponding to the given P is shown in Fig. 5-11. From Fig. 5-11, it is clear that state 0 is periodic with period 2. 

**==> picture [213 x 86] intentionally omitted <==**

**----- Start of picture text -----**<br>
i1<br>22<br>0<br>1I<br>Fig. 5-11<br>**----- End of picture text -----**<br>


- 5.38. Let two gamblers, A and B, initially have k dollars and m dollars, respectively. Suppose that at each round of their game, A wins one dollar from B with probability p and loses one dollar to B with probability g = 1 — p. Assume that A and B play until one of them has no money left. (This is known as the Gambler’s Ruin problem.) Let X,, be A’s capital after round n, where n = 0, 1, 2,...and X, =k. 

   - (a) Show that X(n) = {X,,, n > 0} is a Markov chain with absorbing states. (b) Find its transition probability matrix P. 

CHAP. 5] RANDOM PROCESSES 

191 

- (a) The total capita! of the two players at all times is 

## kim=N 

Let Z, (n > 1) be independent r.v.’s with P(Z, = 1) =p and P(Z, = —1)=q=1-—p for all n. Then 

## X,=X,-;+Z, n=1,2... 

and X, =k. The game ends when X, = 0 or X, = N. Thus, by Probs. 5.2 and 5.24, X(n) = {X,, n 20} is a Markov chain with state space E = {0, 1, 2,..., N}, where states 0 and N are absorbing states. The Markov chain X(n) is also known as a simple random walk with absorbing barriers. (b) Since 

**==> picture [168 x 47] intentionally omitted <==**

**----- Start of picture text -----**<br>
Pisa = P(Xn4, =i+ 1[X,=) =p<br>Bi = P(Xne, =11X,=)=0 i#0,N<br>Po.o = P(Xq+1 = 0/X, = 9) = 1<br>**----- End of picture text -----**<br>


the transition probability matrix P is 

**==> picture [295 x 89] intentionally omitted <==**

For example, when p = gq = 3 and N = 4, 

**==> picture [92 x 57] intentionally omitted <==**

**----- Start of picture text -----**<br>
100 0 0<br>$ 0 $ 0 0<br>P=|0 + 0 4 0<br>00 4 0 ¢<br>000 0 1<br>**----- End of picture text -----**<br>


5.39. Consider a homogeneous Markov chain X(n) = {X,, n = 0} with a finite state space E = {0, |, ..., N}, of which A = {0, 1,..., m}, m > 1, is a set of absorbing states and B = {m+ 1,..., N} is a set of nonabsorbing states. It is assumed that at least one of the absorbing states in A is accessible from any nonabsorbing states in B. Show that absorption of X(n) in one or another of the absorbing states is certain. 

If X € A, then there is nothing to prove, since X(n) is already absorbed. Let X € B. By assumption, there is at least one state in A which is accessible from any state in B. Now assume that state k € A is accessible fromj € B. Let ny, (<c) be the smallest number n such that Pye > 0. For a given state j, let n, be the largest of n,, as k varies and n’ be the largest of n, asj varies. After n’ steps, no matter what the initial state of X(n), there is a probability p > 0 that X(n) is in an absorbing state. Therefore 

P{X, €B}=1—p and 0 < 1 — p < 1. It follows by homogeneity and the Markov property that P{X gin € BY = (1 — pk k=1,2,... 

192 

RANDOM PROCESSES 

[CHAP 5 

**==> picture [300 x 29] intentionally omitted <==**

**----- Start of picture text -----**<br>
Now since lim, .,,(1 — p)* = 0, we have<br>lim P{X,¢ B}=0 or lim P{X,¢€B= A} =1<br>**----- End of picture text -----**<br>


which shows that absorption of X(n) in one or another of the absorption states is certain. 

## 5.40. Verify Eq. (5.50). 

Let X(n) = {X,, n = 0} be a homogeneous Markov chain with a finite state space E = {0, 1, ..., N}, of which A = {0, J, ..., m}, m > 1, is a set of absorbing states and B = {m+ 1,..., N} is a set of nonabsorbing states. Let state k € B at the first step go to i € E with probability p,,. Then 

**==> picture [397 x 81] intentionally omitted <==**

Then Eq. (5.124) becomes 

**==> picture [306 x 22] intentionally omitted <==**

But p,j,kK=m+1,...,N5j=1,...,m, are the elements ofR, whereas p,,,k =m+1,....N;i=m4+1,..., N are the elements of Q [see Eq. (5.49a)]. Hence, in matrix notation, Eq. (5.125) can be expressed as 

**==> picture [270 x 12] intentionally omitted <==**

Premultiplying both sides of the second equation of Eq. (5.126) with (I — Q)~', we obtain 

U=(1-Q)'R=0R 

- 5.41. Consider a simple random walk X(n) with absorbing barriers at state 0 and state N = 3 (see Prob, 5.38). 

   - (a) Find the transition probability matrix P. 

   - (b) Find the probabilities of absorption into states 0 and 3. 

   - (a) The transition probability matrix P is [Eq. (5.123)] 

0 1! 2 3 oJ! 0 0 0 p= lig O p O 21/0 q O p 31/0 0 0 1 

- (b) Rearranging the transition probability matrix P as [Eq. (5.49a)], 

0 3 1 2 oJ! 0 0 0 p= 3;0 1 0 0 l}qg 0 O p 2190 p gq 90 

CHAP. 5] 

. RANDOM PROCESSES 

193 

and by Eq. (5.49b), the matrices Q and R are given by 

## Then and 

**==> picture [306 x 81] intentionally omitted <==**

By Eq. (5.50), 

**==> picture [322 x 25] intentionally omitted <==**

**==> picture [345 x 156] intentionally omitted <==**

Note that 

which confirm the proposition of Prob. 5.39. 

§.42._ Consider the simple random walk X(n) with absorbing barriers at 0 and 3 (Prob. 5.41). Find the expected time (or steps) to absorption when X, = 1 and when Xy = 2. 

The fundamental matrix ® of X(n) is [Eq. (5.127)] 

**==> picture [294 x 79] intentionally omitted <==**

**----- Start of picture text -----**<br>
o-|o"Ga $22és) 1—pqlqJ b "|1}<br>when X, =i. Then by Eq. (5.51), we get<br>a7) -——+p) A(T) -—\— | +1) (5.129)<br>"= pq "T= p94<br>**----- End of picture text -----**<br>


Let 7; be the time to absorption when X, =i. Then by Eq. (5.51), we get 

5.43. Consider the gambler’s game described in Prob. 5.38. What is the probability of A’s losing all his money? 

Let P(k), k =0, 1, 2,..., N, denote the probability that A loses all his money when his initial capital is k dollars. Equivalently, P(k) is the probability of absorption at state 0 when XQ = k in the simple random 

194 

RANDOM PROCESSES 

[CHAP 5 

walk X(n) with absorbing barriers at states O and N. Now if0 <k <N, then P(k)= pP(k + 1) + qP(k— 1) k=1,2,...,.N—1 (5.130) 

where pP(k + 1) is the probability that A wins the first round and subsequently loses al! his money and qP(k — 1) is the probability that A loses the first round and subsequently loses all his money. Rewriting Eq. (5.130), we have 

**==> picture [308 x 22] intentionally omitted <==**

which is a second-order homogeneous linear constant-coefficient difference equation. Next, we have 

P(0) = 1 and P(N) =0 (5.132) 

since ifk = 0, absorption at 0 is a sure event, and if k = N, absorption at N has occurred and absorption at 0 is impossible. Thus, finding P(k) reduces to solving Eq. (5.131) subject to the boundary conditions given by Eq. (5.432). Let P(k) = * Then Eq. (5.131) becomes 

**==> picture [398 x 386] intentionally omitted <==**

Thus, when p = q = 3, 

5.44. Show that Eq. (5.134) is consistent with Eq. (5.128). 

CHAP. 5] 

RANDOM PROCESSES 

195 

**==> picture [293 x 63] intentionally omitted <==**

Now from Eq. (5.128), we have 

**==> picture [75 x 19] intentionally omitted <==**

- 5.45. Consider the simple random walk X(n) with state space E = {0, 1, 2,..., N}, where 0 and N are absorbing states (Prob. 5.38). Let r.v. 7, denote the time (or number of steps) to absorption of X(n) when X, =k, k =0,1,..., N. Find E(%). 

Let Y(k) = E(T,). Clearly, ifk = 0 or k = N, then absorption is immediate, and we have 

Y(0) = Y(N) =0 (5.137) 

Let the probability that absorption takes m steps when X, = k be defined by 

**==> picture [266 x 10] intentionally omitted <==**

Then, we have (Fig. 5-12) 

**==> picture [397 x 346] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(k, m) = pP(k + 1, m— 1) + qP(k — 1, m—1) (5.139)<br>and ¥(k)= E(T;) = ¥. mP(k,m) = p Y mP(k+ 1, m— 1) +4 ¥ mPlk— 1, m—1)<br>m=1 m= m=1<br>Setting m — 1 = i, we get a<br>Y(kK)=p>Y (+ IPR + 1) +¢¥ (i+ YP(k- 1,1<br>i=0 i=0<br>= p> iPkk+1,i)+4¥ iPk—1)+pY Pkt+ld+qyY Pk—-1,)<br>=0 i=0 i=0 1=0<br>x(n) fk - 1)<br>m<br>e e e<br>e e e<br>e e<br>a+l e e<br>Pp<br>a<br>q<br>a-l e e e<br>e e e<br>ee<br>ee<br>0<br>0 1 2 3 k n<br>Fig. 5-12. Simple random walk with absorbing barriers.<br>**----- End of picture text -----**<br>


196 

RANDOM PROCESSES 

(CHAP 5 

**==> picture [398 x 115] intentionally omitted <==**

Thus, finding P(k) reduces to solving Eq. (5.141) subject to the boundary conditions given by Eq. (5.137). Let the general solution of Eq. (5.141) be 

¥(k) = ¥i(k) + ¥,(k) 

where Y,(k) is the homogeneous solution satisfying 

**==> picture [398 x 416] intentionally omitted <==**

from which we get a = 1/(q — p) and 

Since Eq. (5.142) is the same as Eq. (5.131), by Eq. (5.133), we obtain 

Solving for ¢, and c,, we obtain 

Substituting these values in Eq. (5.146), we obtain (for p # q) 

When p = q = 4, we have 

CHAP. 5] 

RANDOM PROCESSES 

197 

- §.46. Consider a Markov chain with two states and transition probability matrix 

**==> picture [45 x 15] intentionally omitted <==**

**----- Start of picture text -----**<br>
P [=] 0 1<br>**----- End of picture text -----**<br>


- (a) Find the stationary distribution p of the chain. 

- (b) Find lim,..,, P”. 

- (a) By definition (5.52), 

**==> picture [233 x 36] intentionally omitted <==**

which yields p, = p,. Since p, + p, = 1, we obtain 

**==> picture [260 x 63] intentionally omitted <==**

and lim,_.,, P” does not exist. 

- 5.47. Consider a Markov chain with two states and transition probability matrix 

**==> picture [39 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
t4<br>22<br>**----- End of picture text -----**<br>


- (a) Find the stationary distribution p of the chain. 

- (b) Find lim,,, P”. 

- (c) Find lim,.,,. P” by first evaluating P”. 

- (a) By definition (5.52), we have 

**==> picture [243 x 86] intentionally omitted <==**

Each of these equations is equivalent to p, = 2p,. Since p, + p, = |, we obtain 

p=(5 3] 

- (b) Since the Markov chain is regular, by Eq. (5.53), we obtain 

**==> picture [156 x 23] intentionally omitted <==**

198 

RANDOM PROCESSES 

[CHAP 5 

(c) Setting a = 4 and b = $ in Eq. (5.120) (Prob. 5.30), we get 

Since lim, _.,, (4)" = 0, we obtain 

**==> picture [129 x 72] intentionally omitted <==**

**----- Start of picture text -----**<br>
a3 $=<br>e-Labely3 3 73 3<br>nxlim P” = n>xlim kL2 2 (33 3/<br>**----- End of picture text -----**<br>


## POISSON PROCESSES 

5.48. Let 7, denote the arrival time of the nth customer at a service station. Let Z, denote the time interval between the arrival of the nth customer and the (n — 1)st customer; that is, Z, = T, — Th-1 n> i (5.149) and Ty = 0, Let {X(t), t > 0} be the counting process associated with {T,, n > 0}. Show that if X(t) has stationary increments, then Z,,n = 1, 2,..., are identically distributed r.v.’s. 

We have 

P(Z, > z)=1— P(Z, <2) = 1— F;,(z) 

By Eq. (5.149), P(Z, > 2) = P(T, — T,-, > 2) = P(T, > T,-, + 2) 

Suppose that the observed value of T,_, is t,-,;. The event (7, > T,_, + z|7,-,; = ¢,— 4) occurs if and only if X(t) does not change count during the time interval (t,- ,,¢,-, + z) (Fig. 5-13). Thus, 

P(Z,> 2| Thy = ty-1)= PCT, > Th-1 + 21 Th = bn) = P[X(t,_, + 2) — X(t,-1) = 0] or P(Z, <2|T,-; =t,-,)= | — PLX(t,-, + z) — X(t,-1) = OF (5.150) Since X(t) has stationary increments, the probability on the right-hand side of Eq. (5.150) is a function only of the time difference z. Thus 

P(Z, <z|T,-, =t,-,)=1 — P[X(z) = 0] (5.151) 

which shows that the conditional distribution function on the left-hand side of Eq. (5.151) is independent of the particular value of n in this case, and hence we have 

F(z) = P(Z, < z) = 1 — P[X(z) =0] (5.152) 

which shows that the cdf of Z, is independent of n. Thus we conclude that the Z,’s are identically distributed r.v.’s. 

**==> picture [367 x 54] intentionally omitted <==**

**----- Start of picture text -----**<br>
— 7, Pe 7, >I +— 7 —>1<br>i ee i en ce [is<br>0 f fel f, !<br>Fig. 5-13<br>**----- End of picture text -----**<br>


5.49. Show that Definition 5.6.2 implies Definition 5.6.1. 

Let p,(t) = P[X(t) = n]. Then, by condition 2 of Definition 5.6.2, we have 

Pot + At) = P[X(t + At) = 0] = PLX(t) = 0, X(t + Ad — X(0) = 0] = P[X(t) = O]P[X(t + At) — X(t) = 0) 

CHAP. 5] 

RANDOM PROCESSES 

199 

Now, by Eq. (5.59), we have 

**==> picture [280 x 53] intentionally omitted <==**

Letting At > 0, and by Eq. (5.58), we obtain 

Polt) = —Apolt) (5.153) 

Solving the above differential equation, we get 

Polt) = ke~** 

where k is an integration constant. Since po(0) = P[X(0) = 0] = 1, we obtain 

Polt) =e * (5.154) 

Similarly, for n > 0, 

p,{t + At) = P[X(t + At) =n] = P[X(t) =n, X(t + At) — X(0) = 0] 

**==> picture [318 x 17] intentionally omitted <==**

Now, by condition 4 of Definition 5.6.2, the last term in the above expression is o(At). Thus, by conditions 2 and 3 of Definition 5.6.2, we have 

PAt + At) = p,()L1 — A At + o(At)] + p,— (t)[A At + o(At)] + o(At) 

**==> picture [284 x 20] intentionally omitted <==**

and letting Ar > 0 yields 

**==> picture [398 x 254] intentionally omitted <==**

Then by Eq. (5.154), we have 

where c is an integration constant. Since p,(0) = P[X(0) = 1] = 0, we obtain 

## To show that 

200 

RANDOM PROCESSES 

[CHAP 5 

Substituting the above expression into Eq. (5.156), we have 

Integrating, we get 

Since p,(0) = 0, c, = 0, and we obtain 

**==> picture [81 x 111] intentionally omitted <==**

**----- Start of picture text -----**<br>
d a Ane 1<br>q Le ndtll = 7<br>. Aty"<br>ep) = + 6,<br>n!<br>p,{t) =e **.  ar(At)”<br>**----- End of picture text -----**<br>


**==> picture [24 x 21] intentionally omitted <==**

**----- Start of picture text -----**<br>
(5.158)<br>**----- End of picture text -----**<br>


which is Eq. (5.55) of Definition 5.6.1. Thus we conclude that Definition 5.6.2 implies Definition 5.6.1. 

## §.50. Verify Eq. (5.59). 

We note first that X(t) can assume only nonnegative integer values; therefore, the same is true for the counting increment X(¢ + At) — X(t). Thus, summing over all possible values of the increment, we get 

¥. PLX(t + At) — X() = k] = PLX(t + Ad) — X() = 0) k=0 + P[X(t + At) — X(t) = 1] + PLX(t + At) — X(t) > 2) =] Substituting conditions 3 and 4 of Definition 5.6.2 into the above equation, we obtain P[X(t + At) — X(t) = 0] = 1 — A At + ofA) 

- 5.51. (a) Using the Poison probability distribution in Eq. (5.158), obtain an analytical expression for the correction term o(Ad) in the expression (condition 3 of Definition 5.6.2) 

P[X(t + At) — X(t) = 1] = A At + o(Ad) (5.159) (b) Show that this correction term does have the property of Eq. (5.58); that is, lim. Ad)Oo(At =0 aro At (a) Since the Poisson process X(t) has stationary increments, Eq. (5.159) can be rewritten as P[X(At) = 1] = p,(At) = A At 4+ o(At) (5.160) Using Eq. (5.158) [or Eq. (5.157)], we have p,(At)=4 Ate?“ = 4 Awl +e727% — 1) =AAtr+ 4 At(e™?™ — 1) 

Equating the above expression with Eq. (5.160), we get A At + ofAt) = 4 At + 4 At(e™*4* — 1) from which we obtain 

o(At) = 4 At(e™*™ ~ 1) (5.161) (b) From Eq. (5.16/), we have tim ADAt tim AOEA Ate?“ —=D1 8 jim yore— 1) <0 aro Al aro At ato 

5.52. Find the autocorrelation function R,{t, s) and the autocovariance function K y(t, s) of a Poisson process X(t) with rate 2. 

CHAP. 5] 

RANDOM PROCESSES 

201 

From Eas. (5.56) and (5.57), 

E[X(t)] = at Var[X(t)] = At 

Now, the Poisson process X(t) is a random process with stationary independent increments and X(0) = 0. Thus, by Eq. (5.103) (Prob. 5.23), we obtain 

Kx(t, s) = 6, min(t, s) = A min(t, s) (5.162) 

since o,? = Var[X(1)] = 4. Next, since E[X(t)]E[X(s)] = A2ts, by Eq. (5./0), we obtain 

R,{t, s) =A min(t, s) + 2?ts (5.163) 

- 5.53. Show that the time intervals between successive events (or interarrival times) in a Poisson process X(t) with rate A are independent and identically distributed exponential r.v.’s with parameter A. 

Let Z,, Z,, ... be the r.v.’s representing the lengths of interarrival times in the Poisson process X(t). First, notice that {Z, > t} takes place if and only if no event of the Poisson process occur in the interval (0, t), and thus by Eq. (5.154), 

P(Z, > t) = P{X(t) =0} =e7* 

or F,(t) = P(Z,<t))=1—e* 

Hence Z, is an exponential r.v. with parameter A [Eq. (2.49)]. Let f(t) be the pdf of Z,. Then we have 

**==> picture [282 x 73] intentionally omitted <==**

which indicates that Z, is also an exponential r.v. with parameter A and is independent of Z,. Repeating the same argument, we conclude that Z,, Z,,... are iid exponential r.v.’s with parameter A. 

- 5.54. Let T, denote the time of the nth event of a Poisson process X(t) with rate 4. Show that T) is a gamma r.v. with parameters (n, A). 

   - Clearly, 

T,=Z,+2,++ +2, 

where Z,,n = 1, 2,..., are the interarrival times defined by Eq. (5.149). From Prob. 5.53, we know that Z, are iid exponential r.v.’s with parameter 2. Now, using the result of Prob. 4.33, we see that T, is a gamma r.v. with parameters (n, 4), and its pdf is given by [Eq. (2.76)]: 

**==> picture [260 x 33] intentionally omitted <==**

The random process {T,, n = 1} is often called an arrival process. 

5.55. Suppose ¢ is not a point at which an event occurs in a Poisson process X(t) with rate A. Let W(t) be the r.v. representing the time until the next occurrence of an event. Show that the distribution of W(t) is independent oft and W(t) is an exponential r.v. with parameter 2. Let s (0 < s <1t) be the point at which the last event [say the (n — 1)st event] occurred (Fig. 5-14). The event {W(t) > t} is equivalent to the event 

{Z, >t—s+t|Z,>t—s} 

202 

RANDOM PROCESSES 

[CHAP 5 

**==> picture [397 x 133] intentionally omitted <==**

**----- Start of picture text -----**<br>
+ 4, ——_1<br>es eS a a SS EY SS<br>0 t t y t 4, {<br>0 — Ws)I<br>Fig. 5-14<br>Thus, using Eq. (5.164), we have<br>P[W(t)>t] =P(Z,>t—s+t|Z,>t-—s)<br>P(Z,>t—st) eMrstO<br>= —__——_ = —— = ¢@<br>PZ, >t — 5) ets)<br>and P[W(t) <t] =1-—e** (5.166)<br>**----- End of picture text -----**<br>


Thus, using Eq. (5.164), we have 

which indicates that W(t) is an exponential r.v. with parameter 4 and is independent of t. Note that W(t) is often called a waiting time. 

- 5.56. Patients arrive at the doctor’s office according to a Poisson process with rate A = 75 minute. The doctor will not see a patient until at least three patients are in the waiting room. 

   - (a) Find the expected waiting time until the first patient is admitted to see the doctor. 

   - (b) What is the probability that nobody is admitted to see the doctor in the first hour? 

   - (a) Let T, denote the arrival time of the nth patient at the doctor’s office. Then 

**==> picture [254 x 55] intentionally omitted <==**

**----- Start of picture text -----**<br>
T,=Z,+Z,+°:°-+Z,<br>r.v.’s with parameter 4 = 5. By Eqs. (4.108) and (2.50),<br>E(T,) = (5n  2.) =Da  AZ)=n-5I (5.167)<br>**----- End of picture text -----**<br>


- where Z,,n = 1, 2,..., are iid exponential r.v.’s with parameter 4 = 5. By Eqs. (4.108) and (2.50), 

The expected waiting time until the first patient is admitted to see the doctor is 

E(T;) = 3(10) = 30 minutes 

- (b) Let X(t) be the Poisson process with parameter A = zy. The probability that nobody is admitted to see the doctor in the first hour is the same as the probability that at most two patients arrive in the first 60 minutes. Thus, by Eq. (5.55), 

P[X(60) — X(0) < 2] = P[X(60) — X(0) = 0] + P[X(60) — X(0) = 1] + P[X(60) — X(0) = 2) = e7 80/10 + 7 60/10/88) + eg 00/105 (8)? =e (1 +6 + 18) = 0.062 

5.57. Let T, denote the time of the nth event of a Poisson process X(t) with rate 4. Suppose that one event has occurred in the interval (0, t). Show that the conditional distribution of arrival time T, is uniform over (0, ¢). 

- Fort <¢, 

**==> picture [298 x 93] intentionally omitted <==**

which indicates that T, is uniform over (0, t) [see Eq. (2.45)]. 

CHAP. 5] 

RANDOM PROCESSES 

203 

- 5.58. Consider a Poisson process X(t) with rate A, and suppose that each time an event occurs, it is classified as either a type 1 or a type 2 event. Suppose further that the event is classified as a type 1 event with probability p and a type 2 event with probability 1 — p. Let X ,(t) and X,(t) denote the number of type | and type 2 events, respectively, occurring in (0, 1). Show that {X ,(z), ¢ > 0} and {X,(t), ! = 0} are both Poisson processes with rates Ap and A(1 — p), respectively. Furthermore, the two processes are independent. 

We have 

## X(t) = X(t) + X(t) 

First we calculate the joint probability PLX ,(t) = k, X(t) = m). 

PX ,(t) =k, X,(t) =m] = Y PLX,(t) = k, X,(t) = m| X(t) = n]P[X(t) = 1) n=0 

Note that 

P[X,(t) =k, X(t) = m| X(t) =n] =0 whenn#k+m Eq. (5.158), we obtain PLX ,(t) = k, X(t) = m] = PLX,(t) =k, X2(t) = m| X(t) =k + mPLX(t) =k + m] = P[X,(t) =k, X,(t) = m| X(t) = a [X00 =k Xa(0) = mI X(0) = k + mje 

Thus, using Eq. (5.158), we obtain 

Now, given that k + m events occurred, since each event has probability p of being a type 1 event and probability 1 — p of being a type 2 event, it follows that 

**==> picture [397 x 272] intentionally omitted <==**

and so X,(t) is a Poisson process with rate A(1 — p). Finally, from Eqs. (5.770), (5.171), and (5.169), we see that PLX \(t) = k, X2(t) =m) = PLX (1) = kPLX(.) =m) 

Hence, X ,(t) and X ,(t) are independent. 

204 

RANDOM PROCESSES 

[CHAP 5 

## WIENER PROCESSES 

**==> picture [426 x 100] intentionally omitted <==**

Yy(@) = Efeionxs tot aeXad] = Vy, i x,(@a,, ve.) @4,) (5.173) 

Now, by the results of Prob, 4.55, we see that Y is a normal r.v. with mean and variance given by [Eqs. (4.108) and (4.111)] 

**==> picture [306 x 49] intentionally omitted <==**

Thus, by Eq. (4.125), 

**==> picture [397 x 172] intentionally omitted <==**

Then we can write 

**==> picture [285 x 50] intentionally omitted <==**

and Eq. (5.172) can be expressed more compactly as 

5.60. Let X,,..., X, be jointly normal r.v.’s Let 

Y, =01,X, +e + a,,X, : (5.178) Yn = Omi X 4 +t + Ginn Xn where a, (i = 1,...,m;j=1,..., n) are constants. Show that Y;, ..., ¥,, are also jointly normal r.v.’s. 

CHAP. 5} 

RANDOM PROCESSES 

205 

**==> picture [396 x 121] intentionally omitted <==**

**----- Start of picture text -----**<br>
x, Y, Ay 0 ay<br>Let X=]: Y=|: A=(aJ=| i<br>xX, Yon Bint ue ann<br>Then Eq. (5.178) can be expressed as<br>Y = AX (5.179)<br>Hy @; Fir Fy<br>Let bx = EX)<br>=] o=| : Kx=(oul=| 00.<br>Ha Ory ony uv Onn<br>**----- End of picture text -----**<br>


Then Eq. (5.178) can be expressed as 

Then the characteristic function for Y can be written as 

PAO), ..., Bq) = E(e’?¥) = E(ei™ 4%) = E[el47™™) = py 47) 

Since X is a normal random vector, by Eq. (5.177) we can write 

**==> picture [397 x 56] intentionally omitted <==**

Comparing Eqs. (5.177) and (5.180), we see that Eq. (5./80) is the characteristic function ofa random vector Y. Hence, we conclude that Y,,..., ¥,, are also jointly normal r.v.’s 

Note that on the basis of the above result, we can say that a random process { X(t), t € T} is a normal process if every finite linear combination of the r.v.’s X(t;), t; € T is normally distributed. 

## 5.61. Show that a Wiener process X(t) is a normal process. 

Consider an arbitrary linear combination 

Ya; X(t)) = a, X(t,) + ay X(ty) + +> + a, X(t.) (5.182) i=1 where 0 <t, <-+: <¢, and a; are real constants. Now we write i=& aX(t) = (ay + 0+ + agEX.) — X(O)] + (ay + 0° + GIX (tg) — X(t) Now from conditions 1 and 2 of Definition 5.7.1, the right-hand side of Eq. (5.183) is a linear combination of independent normal r.v.’s. Thus, based on the result of Prob. 5.60, the left-hand side of Eq. (5.183) is also a normal r.v.; that is, every finite linear combination of the r.v.’s X(t,) is a normal r.v. Thus we conclude that the Wiener process X(t) is a normal process. 

5.62. A random process {X(t), t € T} is said to be continuous in probability if for every e > Oandt eé T, lim P{| X(t + A) — X(t)| > e} =0 (5.184) h>0 

Show that a Wiener process X(t) is continuous in probability. 

**==> picture [291 x 36] intentionally omitted <==**

206 

RANDOM PROCESSES 

[CHAP 5 

Since X(t) has stationary increments, we have 

Var[X(t + h) — X(t)] = Var[X(h)] = 07h 

in view of Eq. (5.63). Hence, 

lim P{| X(t + A) — X(t)|> 8} = lim Zh = 9 AO rao & 

Thus the Wiener process X(t) is continuous in probability. 

## Supplementary Problems 

§.63. | Consider a random process X(n) = {X,, n > 1}, where 

X,=Z,;+Z,4+°:'+Z, 

and Z, are iid r.v.’s with zero mean and variance o7. Is X(n) stationary? 

Ans. No. 

- 5.64, Consider a random process X(t) defined by 

X(t) = Y cos(wt + ©) 

where Y and © are independent r.v.’s and are uniformly distributed over (—A, A) and (—z, z), respectively. 

(a) Find the mean of X(t). 

(b) Find the autocorrelation function R(t, s) of X(t). Ans. (a) E[X(t)] =9; (b) Rx(t, s) = $A? cos w(t — 5) 

5.65. Suppose that a random process X(t) is wide-sense stationary with autocorrelation 

Ry(t, t+ 1) = ele 

(a) Find the second moment ofthe r.v, X(5). 

(b) Find the second moment of the r.v. X(5) — X(3). Ans. (a) ELX*(S)}=1; (6) E{CX(5) — X(3)P} = 20 — 7) 

5.66. Consider a random process X(t) defined by 

X(t)=U cost+(V + 1) sine —-o<t<aw 

where U and V are independent r.v.’s for which 

E(U) = E(V) = 90 E(U?)= E(V?)=1 

(a) Find the autocovariance function K y(t, s) of X(t). 

(b) Is X(t) WSS? Ans. (a) Ky,(t, s) = cos(s — t); (b) No. 

5.67. Consider the random processes 

X(t) = Ag cos(@pt + ©) Y(t) = A, cos(w,t + ®) 

where(—@, 7). yo A,, @,, and @, are constants, and r.v.’s © and ® are independent and uniformly distributed over 

CHAP. 5} 

RANDOM PROCESSES 

207 

(a) Find the cross-correlation function of Ryy{t, t + 7) of X(t) and Y(2). (b) Repeat (a) if © = ¢. 

   - Ans. (a) Ryy(t,¢+ 7) =0 (b) AoA, Ryy(t, (+1) = i cos[(@, — @o)t + @,t) 

- 5.68. Given a Markov chain {X,, n > 0}, find the joint pmf 

P(X9 =i9, X; =i,,..., X, = i,) 

Hint: Use Eq. (5.32). Ans. Pig)Pigi Pits “"" Din vin 

- 5.69. Let {X,, n > 0} be a homogeneous Markov chain. Show that PUXn+, = Ky ees Xn am = Km Xo = toy ey Xp =I = P(X, =Ky, 0, Xm = Kl Xo = 1) 

- Hint: Use the Markov property (5.27) and the homogeneity property. 

- 5.70. Verify Eq. (5.37). 

Hint: Write Eq. (5.39) in terms of components. 

- 5.71. Find P” for the following transition probability matrices: 

**==> picture [288 x 120] intentionally omitted <==**

**----- Start of picture text -----**<br>
(a) , 0 1 0 0 1 0 0<br>r=[ 4‘ os: (6b) P=|0 1 0 (c) P=| 0 1 0<br>0 0 1 0.3 0.2 0.5<br>1 0 0 0 1 o 0<br>Ans. (a) PP= 1 0 + (0.5)" “14 (6) P"=]0 1 O<br>0 0 1<br>! 0 0 0 0 0<br>(c) P? =] 0 1 0O]+(05)7 0 0 0<br>06 04 0 -06 —04 1<br>**----- End of picture text -----**<br>


5.72. A certain product is made by two companies, A and B, that control the entire market. Currently, A and B have 60 percent and 40 percent, respectively, of the total market. Each year, A loses } of its market share to B, while B loses } of its share to A. Find the relative proportion of the market that each hold after 2 years. Ans. A has 43.3 percent and B has 56.7 percent. 

- §.73. Consider a Markov chain with state {0, 1, 2} and transition probability matrix 

0 3 ¥ P=/4} 0 43 1 0 0 

Is state 0 periodic? 

Hint: Draw the state transition diagram. 

Ans. No. 

- 5.74. Verify Eq. (5.52). 

208 

RANDOM PROCESSES 

[CHAP 5 

Hint: Let N =[N,y], where Nj, is the number of times the state k(€ B) is occupied until absorption takes place when X(n) starts in state j(€ B). Then T, = )vem+. N35 calculate E(N,,). 

5.75. Consider a Markov chain with transition probability matrix 

0.6 0.2 0.2 P=|04 05 O.1 06 O 04 

Find the steady-state probabilities. 

Ans. p=[$ § 3] 

5.76. Let X(t) be a Poisson process with rate 4. Find E[X?(e)]. Ans. At+ 70? 

5.77. Let X(t) be a Poisson process with rate 4. Find E{[ X(t) — X(s)]?} fort > s. 

Hint: Use the independent stationary increments condition and the result of Prob. 5.76. Ans, A(t — s) + A2(t — sy? 

5.78. Let X(t) be a Poisson process with rate A. Find 

P[X(t — d) = k| X(t) = J] d>0 

**==> picture [121 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ans i! t—d\*/d\i"*<br>ga—mpit a Jt<br>**----- End of picture text -----**<br>


5.79. Let T, denote the time of the nth event ofa Poisson process with rate A. Find the variance of T,. Ans. n/i? 

5.80. Assume that customers arrive at a bank in accordance with a Poisson process with rate 4 = 6 per hour, and suppose that each customer is a man with probability 4 and a woman with probability 3. Now suppose that 10 men arrived in the first 2 hours. How many woman would you expect to have arrived in the first 2 hours? 

Ans. 4 

- 5.81. Let X,,..., X, be jointly normal r.v.’s. Let 

Y=X,t¢, i=1,..,n 

where c; are constants. Show that Y,,..., ¥, are also jointly normal r.v.’s. 

Hint: See Prob. 5.60. 

- 5.82. Derive Eq. (5.63). 

Hint; Use condition (1) ofa Wiener process and Eq. (5.102) of Prob. 5.22, 

## Analysis and Processing of Random Processes 

## 6.1 INTRODUCTION 

In this chapter, we introduce the methods for analysis and processing of random processes. First, we introduce the definitions of stochastic continuity, stochastic derivatives, and stochastic integrals of random processes. Next, the notion of power spectral density is introduced. This concept enables us to study wide-sense stationary processes in the frequency domain and define a white noise process. The response of linear systems to random processes is then studied. Finally, orthogonal and spectral representations of random processes are presented. 

## 6.2 CONTINUITY, DIFFERENTIATION, INTEGRATION 

In this section, we shall consider only the continuous-time random yrocesses. 

## A. Stochastic Continuity: 

A random process X(t) is said to be continuous in mean square or mean square (m.s.) continuous if 

lim E{LX(t + e) — X(0)]7} =0 (6.1) 670 

The random process X(t) is m.s. continuous if and only if its autocorrelation function is continuous (Prob. 6.1). If X(t) is WSS, then it is m.s. continuous if and only if its autocorrelation function R,(t) is continuous at t = 0. If X(t) is m.s. continuous, then its mean is continuous; that is, 

lim p(t + &) = y(t) (6.2) 270 

which can be written as 

lim ELX(t + ¢)] = Eflim X(t + 8)] (6.3) e-0 670 

Hence, if X(t) is m.s. continuous, then we may interchange the ordering of the operations of expectation and limiting. Note that m.s. continuity of X(t) does not imply that the sample functions of X(t) are continuous. For instance, the Poisson process is m.s. continuous (Prob. 6.46), but sample functions of the Poisson process have a countably infinite number of discontinuities (see Fig. 5-2). 

## B. Stochastic Derivatives: 

A random process X(t) is said to have a m.s. derivative X’(t) if 

**==> picture [416 x 74] intentionally omitted <==**

209 

210 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

The m.s. derivative of X(t) exists if 07Ry(t, s)/ét Os exists (Prob. 6.6). If X(t) has the m.s. derivative X’(t), then its mean and autocorrelation function are given by 

**==> picture [268 x 53] intentionally omitted <==**

Equation (6.6) indicates that the operations of differentiation and expectation may be interchanged. If X(t) is a normal random process for which the m.s. derivative X’(t) exists, then X(t) is also a normal random process (Prob. 6.10). 

## C. Stochastic Integrals: 

**==> picture [417 x 102] intentionally omitted <==**

This implies that if X(t) is m.s. continuous, then its m.s. integral Y(t) exists (see Prob. 6.1). The mean and the autocorrelation function of Y(t) are given by 

**==> picture [326 x 90] intentionally omitted <==**

Equation (6.10) indicates that the operations of integration and expectation may be interchanged. If X(t) is a normal random process, then its integral Y(t) is also a normal random process. This follows from the fact that X, X(t,) At; is a linear combination of the jointly normal r.v.’s. (see Prob. 5.60). 

6.3 POWER SPECTRAL DENSITIES 

In this section we assume that all random processes are WSS. 

## A. Autocorrelation Functions: 

The autocorrelation function of a continuous-time random process X(t) is defined as [Eq. (5.7)] 

Ry(t) = ELX()X(t + 1)] (6.12) 

## Properties of R(t): 

1. Ry(—t) = R(t) 2. | Rx(t)| < Rx(0) 3. R,(0) = ELX()] > 0 

(6.13) (6.14) (6.15) 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

211 

Property 3 [Eq. (6./5)] is easily obtained by setting t = 0 in Eq. (6.12). If we assume that X(t) is a voltage waveform across a 1-Q resistor, then E[X(t)] is the average value of power delivered to the 1-Q resistor by X(t). Thus, E[X?(t)] is often called the average power of X(t). Properties | and 2 are verified in Prob. 6.13. 

In case of a discrete-time random process X(n), the autocorrelation function of X(n) is defined by 

Ry(k) = ELX(n)X(n + K)] (6.16) 

Various properties of Ry(k) similar to those of R(t) can be obtained by replacing t by k in Eqs. (6./3) to (6.15). 

## B. Cross-Correlation Functions 

The cross-correlation function of two continuous-time jointly WSS random processes X(t) and Y(t) is defined by 

## Ryy(t) = E[X(t)¥(t + 1)] 

(6.17) 

## Properties of Ryy(t): 

|1.|Ry(—1) = Ryx(®)|(6.18)|
|---|---|---|
|2.|| Rxyt)| < /Rx(0)Ry{0)|(6.19)|
|3.||Rxy(t)| < 2ERx(0) + R,(0)]|(6.20)|
|These properties are verified in Prob. 6.14. Two processes X(t) and Y(t) are called (mutually) orthog-|||
|onal|if||



Ryy(t) = 0 for all t (6.21) 

Similarly, the cross-correlation function of two discrete-time jointly WSS random processes X(n) and Y(n) is defined by 

Ryy(k) = ELX(n)Y(n + k)] (6.22) 

and various properties of Ryy(k) similar to those of Ry y(t) can be obtained by replacing t by k in Eqs. (6.18) to (6.20). 

## C. Power Spectral Density: 

The power spectral density (or power spectrum) S,(w) of a continuous-time random process X(t) is defined as the Fourier transform of R(t): 

**==> picture [416 x 83] intentionally omitted <==**

## Properties of Sy{): 

1. S,(q@) is real and S,(w) > 0. 

(6.25) 

212 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

(CHAP 6 

**==> picture [417 x 143] intentionally omitted <==**

Thus, taking the inverse Fourier transform of $,{Q), we obtain 

## Properties ofSQ): 

1, S$,(Q + 2x) = S,(Q) 2. S,(Q) is real and S,(Q) > 0. 3. Sy(—Q) = S$,(Q) 4. ELX?(n)] = R,(0) = on1 | n $,(Q) dQ 

(6.30) (6.31) (6.32) (6.33) 

Note that property 1 [Eq. (6.30)] follows from the fact that e~¥* is periodic with period 22. Hence it is sufficient to define $,(Q) only in the range (—z, 2). 

## D. Cross Power Spectral Densities: 

The cross power spectral density (or cross power spectrum) Syy(w) of two continuous-time random processes X(t) and Y(t) is defined as the Fourier transform of Rxy(t): 

**==> picture [270 x 73] intentionally omitted <==**

Thus, taking the inverse Fourier transform of S,y(w), we get 

## Properties ofSy): 

Unlike S,(@), which is a real-valued function of w, Sy,{@), in general, is a complex-valued function. 

1. Syy(@) = Syx(—@) (6.36) 2. Sxy—@) = S¥y(@) (6.37) Similarly, the cross power spectral density Sy (Q) of two discrete-time random processes X(n) and Y(n) is defined as the Fourier transform of Ryy(k): 

**==> picture [22 x 25] intentionally omitted <==**

**==> picture [270 x 67] intentionally omitted <==**

Thus, taking the inverse Fourier transform of S,y(Q), we get 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

213 

## Properties of Sy(Q): 

Unlike S,{Q), which is a real-valued function of w, Syy(Q), in general, is a complex-valued func- 

tion. 

1. Syy(Q + 22) = SyQ) (6.40) 2. Sxy(Q) = Syx(—-Q) (6.41) 3. Sx —Q) = S¥YAQ) (6.42) 

- 6.4 WHITE NOISE 

A continuous-time white noise process, W(t), is a WSS zero-mean continuous-time random process whose autocorrelation function is given by Ry(t) = 076(t) (6.43) where 6(t) is a unit impulse function (or Dirac 6 function) defined by { 5(t)h(t) dt = $(0) (6.44) where ¢(t) is any function continuous at t = 0. Taking the Fourier transform of Eq. (6.43), we obtain Sy{@) = 0? | d(t)e 3°° dt = 0? (6.45) which indicates that X(t) has a constant power spectral density (hence the name white noise). Note that the average power of W(t) is not finite. Similarly, a WSS zero-mean discrete-time random process W(n) is called a discrete-time white noise if its autocorrelation function is given by Ry lk) = 076(k) (6.46) where 6(k) is a unit impulse sequence (or unit sample sequence) defined by 6(k)9) = 1 k=0 47 ‘0 k#0 (6.47) Taking the Fourier transform of Eq. (6.46), we obtain SQ) = 0? SY d(kje~* = o? —n<Q<n (6.48) k=—-@ 

which indicates that X(t) has a constant power spectral density (hence the name white noise). Note that the average power of W(t) is not finite. 

Similarly, a WSS zero-mean discrete-time random process W(n) is called a discrete-time white noise if its autocorrelation function is given by 

Again the power spectral density of W(n) is a constant. Note that $,(Q + 2x) = S,(Q) and the average power of W(n) is o? = Var[W(n)], which is finite. 

## 65 RESPONSE OF LINEAR SYSTEMS TO RANDOM INPUTS 

## A. Linear Systems: 

A system is a mathematical model of a physical process that relates the input (or excitation) signal x to the output (or response) signal y. Then the system is viewed as a transformation (or mapping) of x into y. This transformation is represented by the operator T as (Fig. 6-1) 

## y=Tx (6.49) 

If x and y are continuous-time signals, then the system is called a continuous-time system, and if x and y are discrete-time signals, then the system is called a discrete-time system. If the operator T is a 

214 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

**==> picture [99 x 48] intentionally omitted <==**

**----- Start of picture text -----**<br>
x y<br>System<br>T<br>Fig. 6-1<br>**----- End of picture text -----**<br>


linear operator satisfying 

T{x, + x,.} = Tx, + Tx, =y, + y2 (Additivity) T{ax} = aTx = ay (Homogeneity) 

where « is a scalar number, then the system represented by T is called a linear system. A system is called time-invariant if a time shift in the input signal causes the same time shift in the output signal. Thus, for a continuous-time system, 

**==> picture [95 x 11] intentionally omitted <==**

for any value of t,), and for a discrete-time system, 

T{x(n — no)} = y(n — No) 

for any integer ny. For a continuous-time linear time-invariant (LTI) system, Eq. (6.49) can be expressed as 

## where 

**==> picture [260 x 43] intentionally omitted <==**

is known as the impulse response of a continuous-time LTI system. The right-hand side of Eq. (6.50) is commonly called the convolution integral of h(t) and x(t), denoted by A(t) * x(t). For a discrete-time LTI system, Eq. (6.49) can be expressed as 

## where 

**==> picture [255 x 35] intentionally omitted <==**

is known as the impulse response (or unit sample response) of a discrete-time LTI system. The righthand side of Eq. (6.52) is commonly called the convolution sum of h(n) and x(n), denoted by h(n) * x(n). 

## B. Response of a Continuous-Time Linear System to Random Input: 

When the input to a continuous-time linear system represented by Eq. (6.49) is a random process {X(0), t € T,}, then the output will also be a random process { Y(t), t € T,}; that is, 

**==> picture [271 x 12] intentionally omitted <==**

For any input sample function x,(t), the corresponding output sample function is 

**==> picture [238 x 11] intentionally omitted <==**

If the system is LTI, then by Eq. (6.50), we can write 

**==> picture [416 x 73] intentionally omitted <==**

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

215 

**==> picture [417 x 89] intentionally omitted <==**

where H(0) = H(@)|,,-9 and H(w) is the frequency response of the system defined by the Fourier transform of h(t); that is, 

**==> picture [329 x 122] intentionally omitted <==**

The autocorrelation function of Y(t) is, from Eq. (6.58), 

Setting s = t + 7, we get 

From Eqs. (6.59) and (6.62), we see that the output Y(t) is also WSS. Taking the Fourier transform of Eq. (6.62), the power spectral density of Y(t) is given by (Prob. 6.25) 

**==> picture [293 x 25] intentionally omitted <==**

Thus, we obtain the important result that the power spectral density of the output is the product of the power spectral density of the input and the magnitude squared of the frequency response of the system. 

When the autocorrelation function of the output Ry(t) is desired, it is easier to determine the power spectral density S,(@) and then evaluate the inverse Fourier transform (Prob. 6.26). Thus, 

**==> picture [329 x 74] intentionally omitted <==**

By Eq. (6.15), the average power in the output Y(t) is 

## C. Response of a Discrete-Time Linear System to Random Input: 

When the input to a discrete-time LTI system is a discrete-time random process X(n), then by Eq. (6.52), the output Y(n) is 

**==> picture [256 x 12] intentionally omitted <==**

The autocorrelation function of Y(n) is given by 

**==> picture [299 x 18] intentionally omitted <==**

216 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

(CHAP 6 

When X(n) is WSS, then from Eq. (6.66), 

**==> picture [274 x 13] intentionally omitted <==**

where H(0) = H(Q){g-.9 and H(Q) is the frequency response of the system defined by the Fourier transform of h(n): 

**==> picture [254 x 12] intentionally omitted <==**

The autocorrelation function of Y(n) is, from Eq. (6.67), 

**==> picture [303 x 18] intentionally omitted <==**

Setting m =n + k, we get 

**==> picture [317 x 21] intentionally omitted <==**

From Eas. (6.68) and (6.71), we see that the output Y(n) is also WSS. Taking the Fourier transform of Eq. (6.71), the power spectral density of Y(n) is given by (Prob. 6.28) 

SQ) = | H(Q)|?Sx(Q) (6.72) 

which is the same as Eq. (6.63). 

## 6.6 FOURIER SERIES AND KARHUNEN-LOEVE EXPANSIONS 

A. Stochastic Periodicity: 

A continuous-time random process X(t) is said to be m.s. periodic with period T if 

E{[X(t + T) — X(t)]?} =0 (6.73) 

If X(t) is WSS, then X(t) is m.s. periodic if and only if its autocorrelation function is periodic with period T; that is, 

Ry({t + T) = Ry(t) (6.74) 

## B. Fourier Series: 

Let X(t) be a WSS random process with periodic R,(t) having period T. Expanding R,(t) into a Fourier series, we obtain 

**==> picture [417 x 90] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ryxt)= Yc, eer Wo = 2n/T (6.75)<br>where 1 (7 .<br>o=sT [Jo Ry(t)e"7° dt (6.76)<br>Let X(t) be expressed as<br>X= YX, eet Wy = 2n/T (6.77)<br>**----- End of picture text -----**<br>


CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

217 

where X,, are r.v.’s given by 

**==> picture [258 x 25] intentionally omitted <==**

Note that, in general, X,, are complex-valued r.v.’s. For complex-valued r.v.’s, the correlation between two r.v.’s X and Y is defined by E(X Y*). Then X(t) is called the m.s. Fourier series of X(t) such that (Prob. 6.34) 

**==> picture [289 x 96] intentionally omitted <==**

Furthermore, we have (Prob. 6.33) 

## C. Karhunen-Loeve Expansion 

Consider a random process X(t) which is not periodic. Let X(t) be expressed as 

**==> picture [416 x 114] intentionally omitted <==**

Then X(t) is called the Karhunen-Loéve expansion of X(t) such that (Prob. 6.38) 

**==> picture [254 x 12] intentionally omitted <==**

**==> picture [416 x 41] intentionally omitted <==**

where A, and @,(t) are called the eigenvalues and the corresponding eigenfunctions of the integral equation (6.86). It is known from the theory of integral equations that if R,{t, s) is continuous, then @,(t) of Eq. (6.86) are orthonormal as in Eq. (6.83), and they satisfy the following identity: 

**==> picture [260 x 18] intentionally omitted <==**

which is known as Mercer’s theorem. 

With the above results, we can show that Eq. (6.85) is satisfied and the coefficient X, are orthogonal r.v.’s (Prob. 6.37); that is, 

**==> picture [291 x 26] intentionally omitted <==**

218 ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

6.7 FOURIER TRANSFORM OF RANDOM PROCESSES 

A. Continuous-Time Random Processes: The Fourier transform of a continuous-time random process X(t) is a random process X(w) given by J" dt (6.89) X() = { X(the which is the stochastic integral, and the integra! is interpreted as an m.s. limit; that is, 2 |Z - fo X(t)e~ 4 i 2bao (6.90) Note that X(w) is a complex random process. Similarly, the inverse Fourier transform x(t) 1 [?. . =—2n {J- xX(w)e! dw (6.91) is also a stochastic integral and should also be interpreted in the m.s. sense. The properties of continuous-time Fourier transforms (Appendix B) also hold for random processes (or random signals), For instance, if Y(t) is the output ofa continuous-time LTI system with input X(t), then ¥(w) = X(w)H(w) (6.92) 

**==> picture [417 x 53] intentionally omitted <==**

Then the autocorrelation function of X(w) is given by (Prob. 6.41) Rx(@,, @2) = E[X(w,)X*(w2)] = Ryo, —@2) (6.94) If X(t) is real, then E[X(w,)X(@,)] = Rx(@,, @) (6.95) X(—a@) = X*(w) (6.96) Ry(-o, —@2)= Re, 2) (6.97) 

If X(t) is a WSS random process with autocorrelation function R(t, s) = Ry(t — s) = R(t) and power spectral density S,(w), then (Prob. 6.42) 

Ry(@,, @2) = 20S (w,)d(@, + @2) (6.98) 

Ry(@,, W2) = 22S \(w,)d(w, — @2) (6.99) 

Equation (6.99) shows that the Fourier transform of a WSS random process is nonstationary white noise. 

## B. Discrete-Time Random Processes: 

The Fourier transform of a discrete-time random process X(n) is a random process X(Q) given by (in m.s. sense) 

XQ= Y X(me-™ (6.100) 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

219 

Similarly, the inverse Fourier transform 

**==> picture [262 x 25] intentionally omitted <==**

should also be interpreted in the m.s. sense. Note that X(Q + 2x) = X(Q) and the properties of discrete-time Fourier transforms (Appendix B) also hold for discrete-time random signals. For instance, if Y(n) is the output of a discrete-time LTI system with input X(n), then ¥(Q) = KX(Q)H(Q) (6.102) 

where H(Q) is the frequency response of the system. Let R,(Q,, Q,) be the two-dimensional Fourier transform of R,(n, m): 

**==> picture [302 x 17] intentionally omitted <==**

**==> picture [416 x 28] intentionally omitted <==**

If X(n) is a WSS random process with autocorrelation function R,(n, m) = Ry(n — m) = R,(k) and power spectral density $,(Q), then 

**==> picture [277 x 28] intentionally omitted <==**

Equation (6.106) shows that the Fourier transform of a discrete-time WSS random process is nonstationary white noise. 

## Solved Problems 

## CONTINUITY, DIFFERENTIATION, INTEGRATION 

6.1. Show that the random process X(t) is m.s. continuous if and only if its autocorrelation function Rx{t, s) is continuous. 

We can write 

**==> picture [319 x 23] intentionally omitted <==**

Thus, if R(t, s) is continuous, then 

lim E{[X(t + e) — X(0]?} = lim {Ry(t + 6, 6 + e) — 2Ry(t + 6, O+ Rylt, OH} =0 e>0 270 

and X(t) is m.s. continuous. Next, consider 

Ryxlt + €, t+ €2) — Rylt, 0 = ELL X(t + €,) ~— X(IL X(t + €2) — X(0)]} + EX[X(t + €:) — X(Q)X()} + E{LX(t + €2) — X(N] X(} 

Applying Cauchy-Schwarz inequality (3.97) (Prob. 3.35), we obtain 

Rylt + €1, + €2) — Rylt. ) < (E{LX(t + €,) — XIOPJE{LX(t + 22) — X(Q)?3)'? +1E{(X(t + €,) — X(N PP ELX2(0))'? + (ELL X(t + 2) — X(OPJELX2(H])? 

Thus if X(t) is m.s. continuous, then by Eq. (6./) we have 

lim Ry(t + 6, ¢+ €,)— Rylt, ) = 9 €1,6270 

that is, Ry(¢, s) is continuous. This completes the proof. 

220 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

6.2. Show that a WSS random process X(t) is m.s. continuous if and only if its autocorrelation function R(t) is continous at t = 0. 

If X(t) is WSS, then Eq. (6.107) becomes 

E{LX(t + €) — X(0)?} = 2[Rx(0) — Rexle)] (6.108) 

Thus if R,(t) is continuous at t = 0, that is, 

lim [R x2) — Ry(0)] = 0 27-0 then lim E{[X(t + e) — X(t)]7} =0 c-0 

that is, X(t) is m.s. continuous. Similarly, we can show that if X(t) is m.s. continuous, then by Eq. (6.108), R,(t) is continuous at t = 0. 

- 6.3. Show that if X(t) is m.s. continuous, then its mean is continuous; that is, 

lim p(t + €) = px(t) 270 

We have 

Var[X(t + 6) — X(t)] = E{LX(t + €) — X(e)}?} — {ELX(t + @) — X(O]}? 20 Thus E{LX(t + ) ~ X())?} > {ELX(t + 8) — XJ}? = Laat +.) — xP If X(t) is m.s. continuous, then as ¢ > 0, the left-hand side of the above expression approaches zero. Thus lim [y(t + €)—~ pO) =O or lim [y(t + €) = p(t) e70 c>O0 

6.4. Show that the Wiener process X(t) is m.s. continuous. 

From Eq. (5.64), the autocorrelation function of the Wiener process X(t) is given by R,{t, s) = 6? min(t, s) 

Thus, we have 

Since 

|Ry(t + €, £ + €2) — Ry(t, | = o7| min(t + €,, £ + €,) ~ | < 6? max(e,, €,) lim max(e,, €.)=90 ty. £270 

R,{t, s) is continuous. Hence the Wiener process X(t) is m.s. continuous. 

6.5. Show that every m.s. continuous random process is continuous in probability. A random process X(t) is continuous in probability if, for every t and a > 0 (see Prob. 5.62), lim P{| X(t + e) — X(t)| > a} =0 <-0 

Applying Chebyshev inequality (2.97) (Prob. 2.37), we have 

PE|X(t +e) — X(N > a} < E[| X(t — X(t)/? 

Now, if X(t) is m.s. continuous, then the right-hand side goes to 0 as e > 0, which implies that the left-hand side must also go to 0 as e0. Thus, we have proved that if X(t) is m.s. continuous, then it is also continuous in probability. 

6.6. Show that a random process X(t) has a m.s. derivative X(t) if d7Ry(t, s\/dt Os exists at s = t. 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

221 

## Let 

**==> picture [243 x 21] intentionally omitted <==**

By the Cauchy criterion (see the note at the end of this solution), the m.s. derivative X(t) exists if 

**==> picture [397 x 179] intentionally omitted <==**

provided 07R,(t, s)/0t ds exists at s = ¢. Setting e, = e, in Eq. (6.112), we get 

lim EL Y(t; £,)] = lim E[Y(t; e2)] = Rz 6,70 £270 

and by Eq. (6.//1), we obtain 

**==> picture [299 x 17] intentionally omitted <==**

Thus, we conclude that X(t) has a m.s. derivative X(t) if 07R,(t, s)/dt Os exists at s = t. If X(9 is WSS, then the above conclusion is equivalent to the existence of 07R,(t)/@?r at t = 0. 

Note: In real analysis, a function g(e) of some parameter ¢ converges to a finite value if 

lim [g(€,) — g(e,)] = 0 £),¢270 

This is known as the Cauchy criterion. 

- 6.7. Suppose a random process X(t) has a m.s. derivative X(t). 

   - (a) Find ELX(t)]. 

   - (b) Find the cross-correlation function of X(t) and X’(f). 

   - (c) Find the autocorrelation function of X‘(t). 

   - (a) We have 

**==> picture [261 x 73] intentionally omitted <==**

222 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

**==> picture [397 x 87] intentionally omitted <==**

**==> picture [398 x 110] intentionally omitted <==**

6.8. If X(t) is a WSS random process and has a mss. derivative X’(t), then show that 

- (a) d Ryxdt) =F Rel) (6.117) 

- (6) @ Ry{t) = — ie R(t) (6.118) 

- (a) For a WSS process X(t), Ry(t, s) = Ry(s — t). Thus, setting s—¢ =+t in Eq. (6.115) of Prob. 6.7, we obtain CR,(s — t)/és = dR,(t)/dt and Ryx(t, aR,(t € +t) = Ryx{t) =aet 

- (b) Now OR,(s — )/dt = —dR,(t)/dt. Thus, d?Ry(s — t)/dt ds = —d?Ry(t)/dt?, and by Eq. (6.116) of Prob. 6.7, we have 

   - Ryt, ¢ + t) = Ry(t) = — =zd? Ry(t) dt 

6.9. Show that the Wiener process X(t) does not have a m.s. derivative. From Eq. (5.64), the autocorrelation function of the Wiener process X(t) is given by 

**==> picture [399 x 96] intentionally omitted <==**

and it is not continuous at s = (Fig. 6-2). Thus d7R,(t, s)/@t ds does not exist at s = t, and the Wiener process X(t) does not have a m.s. derivative. 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

223 

**==> picture [132 x 106] intentionally omitted <==**

**----- Start of picture text -----**<br>
u(t —s)<br>!<br>0 $s t<br>Fig. 6-2 Shifted unit step function.<br>**----- End of picture text -----**<br>


Note that although a m.s. derivative does not exist for the Wiener process, we can define a generalized derivative of the Wiener process (see Prob. 6.20). 

- 6.10. Show that if X(t) is a normal random process for which the m.s. derivative X’(t) exists, then X’(t) is also a normal random process, 

Let X(t) be a normal random process. Now consider 

**==> picture [81 x 25] intentionally omitted <==**

Then, nr.v.’s ¥,(t,), ¥i(t2), .--, Y¥(t,) are given by a linear transformation of the jointly normal r.v.’s X(¢,), X(t, + 8), X(t2), X(t, + 4), -.., X(t,), X(t, + 4). It then follows by the result of Prob. 5.60 that Y,(t,), Y,(t2), ..+, ¥(t,) are jointly normal r.v.’s, and hence Y,(t) is a normal random process, Thus, we conclude that the m.s, derivative X’(t), which is the limit of Y(t) as e— 0, is also a normal random process, since m.s. convergence implies convergence in probability (see Prob. 6.5). 6.11. Show that the m.s. integral of a random process X(t) exists if the following integral exists: [10t [Rutvtois B) da dB Ams. integral of X(t) is defined by [Eq. (6.8)] Y() = [xTot da = Lim.An~?O Yft X(t,) At; Again using the Cauchy criterion, the m.s. integral Y(t) of X(t) exists if At,limA%-70elyi X(t) At; — Yk X(t) ai | 2} =0 (6.120) As in the case of the m.s. derivative [Eq. (6.///)], expanding the square, we obtain eyi X(t) At; — Yk X(t,) ai |2} = Epstok Y X(e)X(t,) At; Ate + YYik X(t)X(t,) At; Ag, — 2 VYisk X(t) X(t) At, a =>) DY Ryxlt;, t) At Ay + YY Rylt;, &) At; A — 2 YY Ryley, ty) At; AG, ik ik ik 

and Eq. (6.120) holds if 

lim YY Rylt;, t) At; Ay Au. AutO tok 

224 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

exists, or, equivalently, 

**==> picture [73 x 23] intentionally omitted <==**

exists. 

6.12. Let X(t) be the Wiener process with parameter a7. Let Y() = |0 X(a) da 

(a) Find the mean and the variance of Y(t). (b) Find the autocorrelation function of Y(t). (a) By assumption 3 of the Wiener process (Sec. 5.7), that is, E[X(t)] = 0, we have ELY(1)] = Hf [0 X(a) ax] = |‘0 E([X(a)] da = 0 (6.121) Then Var[Y(t)] = E(Y(1)] = |O [evoxv0 da dB = |0 |v0 Ra, B) da dp By Eq. (5.64), Ry(a, 8) = a7 min(a, 8); thus, referring to Fig. 6-3, we obtain Var[Y(t)] = 0? | | min(a, B) dx dB =o? * ° a t a o7t3 [ap0 ("ada0 +o* [as0 |fe pap (6.122) (b) Lett > s > 0 and write Y(t) = [xe‘0 da + |Ss [X(a) — X(s)] da + (t — s)X(s) = Y(s)+ [Ue — X(s)] da + (t — s)X(s) Then, fort > s > 0, Ry(t, s) = ELY()Y(s)] = E[Y*(s)] + { E{(X(a) — X(s)] ¥(s)} da + (t — s)E[X(s)¥(s)] (6.123) 6 pra a= t —see—- eee arp x 0 t a Fig. 6-3 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

225 

Now by Eq. (6.122), 

2,3 ELY%s)] = Var[Y(s)] = > Using assumptions 1, 3, and 4 of the Wiener process (Sec. 5.7), and since s < @ < #, we have [etxSs — X(s)] ¥(s)} da = [zeeS — X(s)] |0 X(B) ap} da = |Ss {0 E{[X(a) — X(s)][X(B) — X(0)]} dB da = |Ss |‘0 E[X(a) — X(s)]ELX(s) — X(0)] dB da = 0 Finally, for0 < B <s, (t — s)ELX(s)¥(s)] = (t — 5) |0 E[X(s)X(B)] 4B = (ts) |0Ry(s, B) dB = (t— 8) |0 o? min(s, B) dB = ot —s) [eap=orSs —95s? Substituting these results into Eq. (6.123), we get Ry(t, s) = >2.3 + 07(t —s) 52 = : o75(3t — s) Since Ry(t, s) = Ry(s, t), we obtain _ Ry(t, s) = oaffo?s?Q3t-—s) —t) s>t>0t>s20 (6.124) SPECTRAL DENSITY Verify Eqs. (6.13) and (6.14). From Eq. (6.12), Ry(t) = ELX(t)X(t + 1)] Setting ¢ + t = s, we get Ry(t) = ELX(s — 1)X(s)] = ELX(s)X(s — 1)] = R12) Next, we have E{[X(t) + X(t + 2)]?} 20 Expanding the square, we have E(X2(t) + 2X()X(t +t) + X72(r + 2)] =O or ELX2(t)) + 2ELX (X(t + t)] + ELX2(t +] 2 0 Thus 2R,(0) + 2Rx(t) > 0 from which we obtain Eq. (6.14); that is, R,x(O) > | Ry(t)| 

## POWER SPECTRAL DENSITY 

6.13. Verify Eqs. (6.13) and (6.14). From Eq. (6.12), 

6.14. Verify Eqs. (6.18) to (6.20). 

226 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

(CHAP 6 

By Eq. (6.17), 

Ryl—1) = ELX(N Y(t ~ 2] 

Settingt— t = s, we get 

or 

Ryy(—1) = ELX(s + t)¥(s)} = ELY(s)X(s + 2)] = Ry x(t) Next, from the Cauchy-Schwarz inequality, Eq. (3.97) (Prob. 3.35), it follows that {ELX(QY(C + d)]}? < ELXPQVELY(t + 0] [Rxy(2)]* < Ry(0)Ry(0) 

from which we obtain Eq. (6./9); that is, 

## Now 

|Rev(0)| < ORO)/R E{(X(t) — Y(t + 7P}>0 

Expanding the square, we have 

or Thus 

E[X?(t) — 2X() Y(t + 4+ Y(t +7) 20 E[X2(t)] — 2E[X()Y(t + 2)] + ELY2(t + 2)] > 0 R,(0) — 2Ryy{z) + Ry(0) > 0 

from which we obtain Eq. (6.20); that is, 

Ryy(t) S$ 2[RxO) + Ry(0)] 

6.15. Two random processes X(t) and Y(t) are given by X(t) = A cos(@t + ©) Y(t) = A sin(wt + ©) where A and m are constants and © is a uniform r.v. over (0, 22). Find the cross-correlation function of X(t) and Y(t) and verify Eq. (6.18). 

From Eq. (6.17), the cross-correlation function of X(t) and Y(t) is 

**==> picture [300 x 69] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ryylt, (+ 7) = ELX()Y(t + 1)]<br>= E{A? cos(wt + ©) sin[a(t + t) + OF}<br>= “ E{sin(2wt + wt + 20) — sin(—wrt)]<br>A<br>=F sin ot = Rx,(7) (6.125)<br>**----- End of picture text -----**<br>


Similarly, 

**==> picture [300 x 69] intentionally omitted <==**

From Eqs. (6.125) and (6,126), we see that 

## Ryf{-) = “ sin @(—t) = — S sin wt = Ry[y(t)] 

which verifies Eq. (6.18). 

6.16. Show that the power spectrum of a (real) random process X(t) is real and verify Eq. (6.26). 

CHAP. 6) 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

227 

From Eq. (6.23) and expanding the exponential, we have 

**==> picture [295 x 73] intentionally omitted <==**

**----- Start of picture text -----**<br>
S,(@) = { Ry(t)e 72 dt<br>= { Ry{tXcos wt —j sin wt) dt<br>= { R(t) cos wt dt —j { R(t) sin wt dt (6.127)<br>**----- End of picture text -----**<br>


Since R,(—t) = R,(t), Ry(t) cos wt is an even function of t and R(t) sin wt is an odd function of t, and hence the imaginary term in Eq. (6.127) vanishes and we obtain 

**==> picture [251 x 23] intentionally omitted <==**

which indicates that S,(q) is real. Since cos(— wt) = cos(w7), it follows that 

Sy{--@) ='S,(@) 

which indicates that the power spectrum of a real random process X(t) is an even function of frequency. 

## 6.17. Consider the random process 

## ¥(t) = (— 1x 

where X(t) is a Poisson process with rate A. Thus Y(t) starts at Y(0) = 1 and switches back and forth from +1 to —1 at random Poisson times T;, as shown in Fig. 6-4. The process Y(t) is known as the semirandom telegraph signal because its initial value Y(0) = 1 is not random. (a) Find the mean of Y(t). 

- (b) Find the autocorrelation function of Y(t). 

- (a) We have 

**==> picture [110 x 23] intentionally omitted <==**

Thus, using Eq. (5.55), we have 

**==> picture [199 x 74] intentionally omitted <==**

**==> picture [13 x 8] intentionally omitted <==**

**----- Start of picture text -----**<br>
BAC)<br>**----- End of picture text -----**<br>


**==> picture [175 x 80] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>0 t<br>-1<br>**----- End of picture text -----**<br>


Fig. 6-4 Semirandom telegraph signal. 

228 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

Hence By(t) = ELY()] = (PLY) = 1) + (- PLY) = —1] =e “(cosh At — sinh At) = e7?*" (6.129) (b) Similarly, since Y(s)¥(t+7)=1 if there are an even number of events in (¢, t+) for t>0 and Y(t)¥(t + t) = —1 if there are an odd number of events, then fort >Oandt+t> 0, Rt, t +t) = ELY(OY(e + 1] _ i AO ~ ay (Ae) —ar =e - (—4r)" Ar, — Ar 7 2Ar “Lar =e te * =e? which indicates that Ry(!, 1 + t) = Ry(t), and by Eq. (6.13), Ry(t) = e741 (6.130) 

Note that since E[ Y(t)] is not a constant, Y(t) is not WSS. 

- 6.18. Consider the random process 

## Z(t) = AY(t) 

where Y(t) is the semirandom telegraph signal of Prob. 6.17 and A is a r.v. independent of Y(t) and takes on the values +1 with equal probability. The process Z(f) is known as the random telegraph signal. 

- (a) Show that Z(t) is WSS. 

- (b) Find the power spectral density of Z(t). 

- (a) Since E(A) = 0 and E(A?) = 1, the mean of Z(1) is 

Het) = E[Z(t)] = E(A)ELY(t)] = 0 

(6.131) 

and the autocorrelation of Z(t) is 

Rot, t+ 0) = ELA? YY (t + )] = E(AXEL YOY + 0D] = RA +0) 

Thus, using Eq. (6./30), we obtain 

      - RAt, t+ 0) = R,{t) = elt (6.132) 

   - Thus, we see that Z(t) is WSS. 

- (b) Taking the Fourier transform of Eq. (6.132) (see Appendix B), we see that the power spectrum of Z(t) is given by 

**==> picture [222 x 20] intentionally omitted <==**

**----- Start of picture text -----**<br>
So) = 6.133<br>A= ae (6.133)<br>**----- End of picture text -----**<br>


- 6.19. Let X(t) and Y(t) be both zero-mean and WSS random processes. Consider the random process Z(t) defined by 

Z(t) = X(t) + Y(t) 

- (a) Determine the autocorrelation function and the power spectral density of Z(t), (i) if X(t) and Y(t) are jointly WSS; (ii) if X(t) and Y(t) are orthogonal. 

- (b) Show that if X(t) and Y(t) are orthogonal, then the mean square of Z(t) is equal to the sum of the mean squares of X(t) and Y(t). 

- (a) The autocorrelation of Z(t) is given by R(t, s) = EL Z(t)Z(s)] = E{[X() + Y(OILX(s) + ¥(s)]} = EL X()X(s)] + ELX(Q¥(s)] + ELY(OX(s)] + ELY(OY(s)] = R,(t, s) + Ryylt, s) + Ryyx(t. s) + Ry{t, 5) 

CHAP. 6) 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

229 

(i) If X(t) and Y(t) are jointly WSS, then we have 

Rit) = Ry(t) + Ryy(t) + Ryx(t) + Ry{t) where t = s — t. Taking the Fourier transform of the above expression, we obtain 

Sz(w) = Sylw) + Syyle) + Syx(@) + Syl) 

(ii) If X(t) and Y(t) are orthogonal [Eq. (6.2/)], 

Ryy(t) = Ryx{t) = 0 

Then R(t) = Ry{t) + Ry(t) (6.134a) 

Sz(w) = Sy(w) + Sw) (6.134b) 

(b) Setting tr = 0 in Eq. (6.134a), and using Eq. (6.15), we get 

E[Z*(0)] = E[X7(t)] + ELY7(0)] 

which indicates that the mean square of Z(t) is equal to the sum of the mean squares of X(t) and Y(t). 

## WHITE NOISE 

- 6.20. Using the notion of generalized derivative, show that the generalized derivative X‘(t) of the Wiener process X(t) is a white noise. 

From Eq. (5.64), 

R,(t, s) = 0? min(t, s) 

and from Eq. (6.119) (Prob. 6.9), we have 

**==> picture [242 x 20] intentionally omitted <==**

**----- Start of picture text -----**<br>
é<br>as Rx(t, s) = o7u(t — s) (6.135)<br>**----- End of picture text -----**<br>


Now, using the 6 function, the generalized derivative ofa unit step function u(r) is given by 

© ult) = 540) 

Applying the above relation to Eq. (6.135), we obtain 

**==> picture [276 x 21] intentionally omitted <==**

**----- Start of picture text -----**<br>
a Ryx{t, s) = 07 é u(t — s) = o7d(t — s) (6.136)<br>ot ds ot<br>**----- End of picture text -----**<br>


which is, by Eq. (6.116) (Prob. 6.7), the autocorrelation function of the generalized derivative X‘(t) of the Wiener process X(t); that is, 

RyAt, s) = 678(t — s) = 075(t) (6.137) 

where t = 1 — s. Thus, by definition (6.43), we see that the generalized derivative X‘(t) of the Wiener process X(t) is a white noise. 

Recall that the Wiener process is a normal process and its derivative is also normal (see Prob. 6.10). Hence, the generalized derivative X‘(t) of the Wiener process is called white normal (or white gaussian) noise. 

## 6.21. Let X(t) be a Poisson process with rate 4. Let 

Y(t} = X(t) — At 

Show that the generalized derivative Y’(t) of Y(t) is a white noise. 

Since Y(t) = X(t) — At, we have formally 

Y(t) = X(t)—A 

(6.138) 

230 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

## Then 

**==> picture [297 x 50] intentionally omitted <==**

Now, from Eas. (5.56) and (5.60), we have 

E[X(t)] = at Ry(t, s) = A min(t, s) + A7¢s 

**==> picture [398 x 53] intentionally omitted <==**

Substituting Eq. (6.141) into Eq. (6.139), we obtain 

ELY(t)] =0 (6.143) 

Substituting Eqs. (6.141) and (6.142) into Eq. (6.140), we get 

**==> picture [233 x 9] intentionally omitted <==**

Hence we see that Y(t) is a zero-mean WSS random process, and by definition (6.43), Y(t) is a white noise with o? = J. The process Y’(t) is known as the Poisson white noise. 

- 6.22. Let X(t) be a white normal noise. Let 

‘ Y(t)= [xe0 da 

- (a) Find the autocorrelation function of Y(¢). 

- (b) Show that Y(0 is the Wiener process. 

- (a) From Eq. (6.137) of Prob. 6.20, 

R,(t, s) = a78(t — s) 

Thus, by Eq, (6.11), the autocorrelation function of Y(t) is 

**==> picture [260 x 96] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ry(t, s) = [0 |v0 Ry(a, B) dB da<br>= i [o°60 JO  — B) da dB<br>=a? [ae0 map<br>=@ min(t,s)<br> {19) dB = a? min(t, s) (6.145)<br>**----- End of picture text -----**<br>


(b) Comparing Eq. (6.145) and Eq. (5.64), we see that Y(t) has the same autocorrelation function as the Wiener process. In addition, Y(t) is normal, since X(t) is a normal process and Y(0) = 0. Thus, we conclude that Y(t) is the Wiener process. 

- 6.23. Let ¥(n) = X(n) + W(n), where X(n) = A (for all n) and A is ar.v. with zero mean and variance 67, and W(n) is a discrete-time white noise with average power a7. It is also assumed that X(n) and W(n) are independent. 

   - (a) Show that Y(n) is WSS. 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

231 

(b) Find the power spectral density SQ) of Y(n). (a) The mean of Y(n) is 

ELY(n)] = E[X(n)] + E[W(n)] = E(A) + E[W(n)] = 0 

The autocorrelation function of Y(n) is 

Ry(n, n +k) = E{[X(n) + Wn) [X(n +k) + Win + K)]} = E[X(n)X(n + k)] + ELX(n)JETW(n + k)] + ELWO)JELX(n + k)] + ELWn)W(n + &)] = E(A?) + Ry(k) = 04? + 675(k) = Ry(k) (6.146) 

Thus Y(n) is WSS. 

(b) Taking the Fourier transform of Eq. (6.146), we obtain SQ) = 2160 475(Q) + 0? —n<Q<n (6.147) 

## RESPONSE OF LINEAR SYSTEMS TO RANDOM INPUTS 

6.24. Derive Eq. (6.58). 

Using Eq. (6.56), we have 

**==> picture [199 x 85] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ry(t, s) = ELY(t)¥(s)]<br>= ef | . h(a) X(t — a) da [" h(B)X(s — B) i]<br>X(t — a)X(s — B)] da ap<br>= { i A(a)h(B)E(<br>y(t — a, s — B) da dB<br>= [ [ h(a)h(B)R<br>**----- End of picture text -----**<br>


6.25. Derive Eq. (6.63). 

From Eq. (6.62), we have 

x(t + & — B) da dB Ry(t) = i i h(@)A(B)R Taking the Fourier transform of Ry{t), we obtain y(t + a — Ble1°! da dB dt Sy(@) = [- Ry(tje72"! dt = i [’ [" A(a)h(B)R Letting t + « — B = A, we get Soo) = | : I: | * p(a)hB)R(Aye O-=*P da dB dA 44 d2 = [ h(a)el* da, [° A(B)e~ 4? dB [" Ry{Aje" = H(—@)H(o)S,(@) = H*(@)H()Sy(@) = | H(@) |? Sy(@) 

Taking the Fourier transform of Ry{t), we obtain 

6.26. A WSS random process X(t) with autocorrelation function 

R,(t) =e"! 

232 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

where a is a real positive constant, is applied to the input of an LTI system with impulse response 

h(t) = e7 u(t) 

where b is a real positive constant. Find the autocorrelation function of the output Y(t) of the system. 

The frequency response H(w) of the system is 

The power spectral density of X(t) is 

**==> picture [109 x 65] intentionally omitted <==**

By Eq. (6.63), the power spectral density of Y(¢) is 

**==> picture [196 x 48] intentionally omitted <==**

Taking the inverse Fourier transform of both sides of the above equation, we obtain 

**==> picture [326 x 205] intentionally omitted <==**

6.27. Verify Eq. (6.25), that is, the power spectral density of any WSS process X(t) is real and S,(q@) > 0. 

The realness of S,(@) was shown in Prob. 6.16. Consider an ideal bandpass filter with frequency response (Fig. 6-5) 

with a random process X(t) as its input. 

Hence, from Eq. (6.27), we have 

which indicates that the area of $,(@) in any interval of @ is nonnegative. This is possible only if S,(w) > 0 for every w. 

**==> picture [218 x 91] intentionally omitted <==**

**----- Start of picture text -----**<br>
H(w)<br>~W?2 -W| 0 an Ww @<br>**----- End of picture text -----**<br>


Fig. 6-5 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

233 

## 6.28. Verify Eq. (6.72). 

From Eq. (6.71), we have 

**==> picture [142 x 16] intentionally omitted <==**

**----- Start of picture text -----**<br>
RAK = YY AMAORAK+i-)<br>t=-a l=-o@<br>**----- End of picture text -----**<br>


Taking the Fourier transform of Ry(k), we obtain 

Lettingk + 

**==> picture [276 x 119] intentionally omitted <==**

- 6.29. The discrete-time system shown in Fig. 6-6 consists of one unit delay element and one scalar multiplier (a < 1). The input X(n) is discrete-time white noise with average power a”. Find the spectral density and average power of the output Y(n). 

**==> picture [186 x 106] intentionally omitted <==**

**----- Start of picture text -----**<br>
X(n) ¥(n)<br>——>()<br>+<br>+<br>La<br>Y(n-1) delay<br>Fig. 6-6<br>**----- End of picture text -----**<br>


From Fig. 6-6, Y({n) and X(n) are related by 

Y(n) = aY(n — 1) + X(n) (6.148) 

The impulse response h(n) of the system is defined by 

**==> picture [241 x 10] intentionally omitted <==**

Solving Eq. (6.149), we obtain 

A(n) = a"u(n) (6.150) 

where u(n) is the unit step sequence defined by 

**==> picture [72 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
wn) = to1 n<0n>0<br>**----- End of picture text -----**<br>


Taking the Fourier transform of Eq. (6.150), we obtain 

**==> picture [188 x 21] intentionally omitted <==**

234 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

## Now, by Eq. (6.48), 

## SQ) = a? |[Qlh<n 

and by Eq. (6.72), the power spectral density of Y(n) is 

**==> picture [156 x 63] intentionally omitted <==**

**==> picture [24 x 20] intentionally omitted <==**

Taking the inverse Fourier transform of Eq. (6./51), we obtain 

**==> picture [69 x 20] intentionally omitted <==**

Thus, by Eq. (6.33), the average power of Y(n) is 

**==> picture [99 x 21] intentionally omitted <==**

**==> picture [427 x 152] intentionally omitted <==**

(b) Similarly, 

**==> picture [233 x 48] intentionally omitted <==**

- 6.31. Let Y(t) be the output of an LT] system with impulse response A(t) when a WSS random process X(t) is applied as input. Show that 

   - (a) Syy(@) = H(o)Sa) {b) Sy(w) = H*(a)Sxy(@) 

(6.154) (6.155) 

- (a) If X(t) is WSS, then Eq. (6.152) of Prob. 6.30 becomes 

**==> picture [380 x 67] intentionally omitted <==**

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

235 

Taking the Fourier transform of Eq. (6.157), we obtain 

**==> picture [379 x 288] intentionally omitted <==**

**----- Start of picture text -----**<br>
F*" dB dt<br>Sy@) = { Ryfae4" dt = { { h(B)Ryx(t — Ble<br>~ | | WB)R (Je +) dB dd<br>= { h(B)e~°F dp { Ry(Aje 44 dd = H(w)S,(w)<br>Similarly, if X(t) X(t) is WSS, then by Eq. (6.156), Eq. (6.153) becomes<br>Ry{t, s)= h(a)Ryy(s —t + a) da<br>which indicates that Ry(t, s) is a function of the time difference t = s — t only. Hence<br>R,(0) = { h(a)Ryy(t + a) da (6.158)<br>Taking the Fourier transform Ry(t), we obtain<br>1°" da dt<br>S\(w) = {-—@Ry(t)e* dt = {-@ {—@ h(a)R y(t + ae”<br>24 -® da da<br>= { { h(a)Ryy(Aje<br>= | h(a)el* da [ RyyAje~4* da<br>= H(—@)Sy pw) = H*()Sxy(w)<br>**----- End of picture text -----**<br>


(b) Similarly, if X(t) X(t) is WSS, then by Eq. (6.156), Eq. (6.153) becomes 

Taking the Fourier transform Ry(t), we obtain 

Note that from Eqs. (6.154) and (6.155), we obtain Eq. (6.63); that is, 

Sy(w) = H*(w)Sxy(w) = H*(w)H()S,(@) = | H(w) 7Sx(a) 

- 6.32. Consider a WSS process X(t) with autocorrelation function R,(t) and power spectral density S,(@). Let X(t) = dX(t)/dt. Show that 

**==> picture [398 x 159] intentionally omitted <==**

**----- Start of picture text -----**<br>
(a) d<br>Rxx{t) = an Rx(t) (6.159)<br>(b) d?<br>RyAt) = — 7a Ry{t) (6.160)<br>(c) Sy(@) = w?S,() (6.161)<br>(a) If X(t) is the input to a differentiator, then its output is Y(t) = X(t). The frequency response of a<br>differentiator is known as H(w) = jw. Then from Eq. (6.154),<br>Sxx(@) = H(@)S;() = joS (aw)<br>Taking the inverse Fourier transform of both sides, we obtain<br>Ryxx(t) d<br> = atT R,{z)<br>**----- End of picture text -----**<br>


- (6b) From Eq. (6.155), 

Sw) = H*(o)Syx{w) = —joSyx(o) 

236 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

Again taking the inverse Fourier transform of both sides and using the result of part (a), we have 

**==> picture [134 x 22] intentionally omitted <==**

(c) From Eq. (6.63), 

Sy(@) = | H(@)?Sy(@) = | jo /?Sy(@) = 7S (aw) Note that Eqs. (6.159) and (6.160) were proved in Prob. 6.8 by a different method. 

## FOURIER SERIES AND KARHUNEN-LOEVE EXPANSIONS 

6.33. Verify Eqs. (6.80) and (6.81). From Eq. (6.78), 

**==> picture [148 x 97] intentionally omitted <==**

Since X(t) is WSS, E{X(t)] = py. and we have 

Again using Eq, (6.78), we have 

**==> picture [303 x 267] intentionally omitted <==**

Now 

Letting — s = 1, and using Eq. (6.76), we obtain 

Thus 

6.34. Let X(t) be the Fourier series representation of X(t) shown in Eq. (6.77). Verify Eq. (6.79). 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

237 

From Eq. (6.77), we have 

**==> picture [293 x 98] intentionally omitted <==**

Now, by Eqs. (6.8/) and (6.162), we have 

**==> picture [95 x 42] intentionally omitted <==**

Using these results, finally we obtain 

**==> picture [229 x 21] intentionally omitted <==**

since each sum above equals R,(0) [see Eq. (6.75)]. 

6.35. Let X(t) be ms. periodic and represented by the Fourier series [Eq. (6.77)] 

Show that 

**==> picture [273 x 69] intentionally omitted <==**

From Eq. (6.81), we have 

**==> picture [246 x 14] intentionally omitted <==**

Setting t = 0 in Eq. (6.75), we obtain ELIX(OFT=RWO= SY g= Y BIXL) Equation (6.163) is known as Parseval's theorem for the Fourier series. 

6.36. Ifarandom process X(t) is represented by a Karhunen-Loéve expansion [Eq. (6.82)] 

**==> picture [132 x 23] intentionally omitted <==**

and X,’s are orthogonal, show that ¢,(t) must satisfy integral equation (6.86); that is, [Rut s)d,{s) ds = A,d,(t} O<1<T 

Consider 

X(OXT = Xp XT) m=t 

238 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

## Then 

**==> picture [398 x 116] intentionally omitted <==**

Thus, equating Eqs. (6.165) and (6.166), we obtain 

{9)TRylt, S\Pj(8) ds = E(| X17),(t) = An halt) 

where A, = E(| X, |”). 

6.37. Let X(t) be the Karhunen-Loéve expansion of X(t) shown in Eq. (6.82). Verify Eq. (6.88). From Eqs. (6.166) and (6.86), we have 

**==> picture [308 x 105] intentionally omitted <==**

Now by Eqs. (6.83), (6.84), and (6.167) we obtain 

6.38. Let X(t) be the Karhunen-Loéve expansion of X(t) shown in Eq. (6.82). Verify Eq. (6.85). From Eq. (6.82), we have 

**==> picture [266 x 98] intentionally omitted <==**

Using Eqs. (6.167) and (6.168), we have 

**==> picture [302 x 28] intentionally omitted <==**

since by Mercer’s theorem [Eq. (6.87)] 

**==> picture [92 x 16] intentionally omitted <==**

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

239 

and 

4, = E(|X,|?) = ar 

6.39. Find the Karhunen-Loéve expansion of the Wiener process X(t). 

From Eq. (5.64), 

**==> picture [397 x 138] intentionally omitted <==**

Differentiating Eq. (6.171) with respect to ¢ again, we obtain 

**==> picture [235 x 20] intentionally omitted <==**

A general solution of Eq. (6.172) is 

$,({t) = a, Sin w,t + b, Cos w,t @, = 0/2, 

In order to determine the values of a,, b,, and A, (or w,), we need appropriate boundary conditions. From Eq. (6.170), we see that $,(0) = 0. This implies that 6, = 0. From Eq. (6.171), we see that $,(T) = 0. This implies that 

**==> picture [291 x 256] intentionally omitted <==**

Therefore the eigenvalues are given by 

The normalization requirement {Eq. (6.83)] implies that 

Thus, the eigenfunctions are given by 

and the Karhunen-Loéve expansion of the Wiener process X(t) is 

where X,, are given by 

and they are uncorrelated with variance A,. 

240 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

6.40. Find the Karhunen-Loéve expansion of the white normal (or white gaussian) noise W(t). 

From Eq. (6.43), 

Ry(t. s) = o7d(t — s) 

Substituting the above expression into Eq. (6.86), we obtain 

**==> picture [167 x 23] intentionally omitted <==**

or [by Eq. (6.44)] 

a7 lt) = Ay Pall) (6.176) 

which indicates that all 4, =o? and ¢,(f) are arbitrary. Thus, any complete orthogonal set {#,(¢)} with corresponding eigenvalues 4, = a? can be used in the Karhunen-Loéve expansion of the white gaussian noise. 

## FOURIER TRANSFORM OF RANDOM PROCESSES 

6.41. Derive Eq. (6.94). 

**==> picture [334 x 116] intentionally omitted <==**

**----- Start of picture text -----**<br>
From Eq. (6.89),<br>X(w,) = | X(t)e 2°" dt X(w,) = | X(s)e~ #8 ds<br>Then Rqo,, @,) = ELX(w,)X*w,)] = e | . | “X()XHs)eHo 028) ar as|<br>-| | “ ELX(t)X*(s)JeHOt 2 de ds<br>[dr] [ds] [=] [Ry(w,,] [-@)]<br>= I [ Rylt, sje [Hout!)]<br>**----- End of picture text -----**<br>


in view of Eq. (6.93). 

6.42. Derive Eqs. (6.98) and (6.99). 

**==> picture [291 x 155] intentionally omitted <==**

Next, from Eq. (6.94) and the above result, we obtain 

Ryx{@,, @2) = Ro, —@2) = 2nS(@,)d(@, ~ @2) 

CHAP. 6] ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

241 

- 6.43. Let X(w) be the Fourier transform of a random process X(t). If X(w) is a white noise with zero mean and autocorrelation function q(w,)d(@, — @), then show that X(t) is WSS with power spectral density q(w)/27. 

**==> picture [398 x 198] intentionally omitted <==**

which depends only on t — s = t. Hence, we conclude that X(t) is WSS. Setting t — s = 7 and w, = w in Eq. (6.178), we have 

**==> picture [208 x 50] intentionally omitted <==**

in view of Eq. (6.24). Thus, we obtain S,(@) = q(w)/27. 

6.44. Verify Eq. (6.104). 

By Eq. (6.100), 

**==> picture [331 x 66] intentionally omitted <==**

in view of Eq. (6.103). 

6.45. Derive Eqs. (6.105) and (6.106). 

If X(n) is WSS, then Ry{n, m) = Rx(n — m). By Eq. (6.103), and letting n — m = k, we have 

**==> picture [177 x 63] intentionally omitted <==**

242 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

From the Fourier transform pair (Appendix B) x(n) = 1 2726(Q), we have 

Se ims 9D = 2n7G(Q, + Q) Hence R (Q,, Q2) = 2nSy(2,)d(Q, + Q,) Next, from Eq. (6.704) and the above result, we obtain Rx(Qy, Q2) = RyQy, —Q,) = 2nS,(Q,)H(Q, — Q2) 

## Supplementary Problems 

6.46. Is the Poisson process X(t) m.s. continuous? 

Hint: Use Eq. (5.60) and proceed as in Prob. 6.4. Ans. Yes. 

- 6.47. Let X(t) be defined by (Prob. 5.4) 

X(t) = Y cos wt t>0 

where Y is a uniform r.v. over (0, 1) and w is a constant. 

(a) Is X(t) ms. continuous? (b) Does X(t) have a ms. derivative? Hint: Use Eq. (5.87) of Prob, 5.12. Ans. (a) Yes; (b) yes. 

6.48. Let Z(t) be the random telegraph signal of Prob. 6.18. 

(a) Is Z(t) m.s. continuous? (b) Does Z(t) have a ms. derivative? Hint: Use Eq. (6.132) of Prob. 6.18. Ans. (a) Yes; (b) no. 

6.49. Let X(t) be a WSS random process, and let X(t) be its m.s. derivative. Show that ELX(1)X(t)] = 0. Hint: Use Eqs. (6.13) (or (6.14)) and (6.117). 

## 6.50. Let 

**==> picture [87 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
Z(t) = 72 [ t+ Tj/2 X(a) da<br>**----- End of picture text -----**<br>


where X(t) is given by Prob. 6.47 with w = 22/T. 

(a) Find the mean of Z(t). 

(b) Find the autocorrelation function of Z(t). Ans. (a) ~—-—sin1, at t (6) R(t, s) = =>4.sin wt sin. ws 3n 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

243 

- 6.51. Consider a WSS random process X(t) with E[X(t)] = py. Let 

**==> picture [93 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
(X())r = al1 -T/2Tj2 X(t) dt<br>**----- End of picture text -----**<br>


The process X(t) is said to be ergodic in the mean if 

Lim. <X(0)>7 = ELX(0] = wx Tom 

Find E[<X(t)>7]. 

Ans. by 

6.52. Let X(t) = A cos(w,t + ©), where A and w, are constants, © is a uniform r.v. over (—x, x) (Prob. 5.20), Find the power spectral density of X(t). 

A’nx Ans. S,(@) = > [5(m — wo) + d(w + @o)] 

- 6.53. A random process Y(t) is defined by 

Y(t) = AX(t) cos(w,t + ©) 

where A and w, are constants, © is a uniform r.v. over (—z, 2), and X(t) is a zero-mean WSS random process with the autocorrelation function R,(t) and the power spectral density S,(w). Furthermore, X(t) and © are independent. Show that Y(t) is WSS, and find the power spectral density of Y(t). 

AZ Ans. Sy(w) = 7 [S,(w@ — w,) + Sy(w + @,)] 

- 6.54. Consider a discrete-time random process defined by 

X(n) = ¥ a; cos(Q;n + ©,) i=1 

where a; and Q, are real constants and ©, are independent uniform r.v.’s over (—7, 2). 

(a) Find the mean of X{(n). 

(b) Find the autocorrelation function of X(n). Ans, (a) E[X(n] =90 (b) 12 4 Ry(n, n+k= 5 i=t¥ a? cos(Q; k) 

655. Consider a discrete-time WSS random process X(n) with the autocorrelation function 

R,{k) = 10e7 °-5!*! 

Find the power spectra] density of X(n). 

6.32 Ans. . $,(Q)SlQ)= = ———_———_Tse aiscosQ SOQ SS? 

- 6.56. Let X(t) and Y(t) be defined by 

X(t) = U cos wot + V sin wot Y(t)= V cos wot — U sin wot 

where w, is constant and U and V are independent r.v.’s both having zero mean and variance o. 

(a) Find the cross-correlation function of X(t) and Y(t). 

- (b) Find the cross power spectral density of X(t) and Y(¢). 

244 ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

Ans. (a) Ryy(t,t +1) = — 07 sin wot (b) Syxy(w) — jo*n[d(w — Wo) — Hw + @)] 

- 6.57. Verify Eqs. (6.36) and (6.37). 

   - Hint: Substitute Eq. (6./8) into Eq. (6.34). 

- 6.58. Let Y(t) = X(t) + W(t), where X(t) and W(t) are orthogona! and W(t) is a white noise specified by Eq. (6.43) or (6.45). Find the autocorrelation function of Y(t). 

   - Ans. Rt, s) = Ry(t, s) + 76(t — s) 

**==> picture [418 x 39] intentionally omitted <==**

**----- Start of picture text -----**<br>
6.59. A zero-mean WSS random process X(t) is called band-limited white noise if its spectral density is given by<br>AYxo) = ‘0No/2 |w||w| >< wy@,<br>**----- End of picture text -----**<br>


Find the autocorrelation function of X(t). 

## Ans. Ret) = No@s[@ot] Si8 22 Wgt 

- 6.60. A WSS random process X(t) is applied to the input of an LTI system with impulse response h(t) = 3e7 **u(t). Find the mean value of Y(t) of the system if E[X(t)] = 2. 

   - Hint: Use Eq. (6.59). 

   - Ans. 3 

- 6.61, The input X(t) to the RC filter shown in Fig. 6-7 is a white noise specified by Eq. (6.45). Find the meansquare value of Y(t). 

Hint; Use Eqs. (6.64) and (6.65). Ans. o*/(2RC) 

**==> picture [160 x 87] intentionally omitted <==**

**----- Start of picture text -----**<br>
| R | |<br>X(t) Cc 1400)<br>Fig. 6-7 RC filter.<br>**----- End of picture text -----**<br>


- 6.62. The input X(z) to a differentiator is the random telegraph signal of Prob. 6.18. 

   - (a) Determine the power spectral density of the differentiator output. (b) Find the mean-square value of the differentiator output. Ans, 4hw? (a) Sy(w) = wo + 4.2 (b) ELY2(1)] = 00 

- 6.63. Suppose that the input to the filter shown in Fig. 6-8 is a white noise specified by Eq. (6.45). Find the power spectral density of Y(¢). 

Ans. Sy(w) = o*(1 + a? + 2a cos wT) 

CHAP. 6] 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

245 

**==> picture [170 x 107] intentionally omitted <==**

**----- Start of picture text -----**<br>
X() G) ¥()<br>Delay<br>T<br>Fig. 6-8<br>**----- End of picture text -----**<br>


- 6.64, Verify Eq. (6.67). 

Hint: Proceed as in Prob. 6.24. 

- 6.65. Suppose that the input to the discrete-time filter shown in Fig. 6-9 is a discrete-time white noise with average power o”. Find the power spectral density of Y(n). 

Ans. S92) = o%(1 + a? + 2a cos Q) 

**==> picture [172 x 106] intentionally omitted <==**

**----- Start of picture text -----**<br>
X(1) ¥(n)<br>>)<br>+<br>Zi<br>Unit<br>delay<br>Fig. 6-9<br>**----- End of picture text -----**<br>


- 6.66. Using the Karhunen-Loéve expansion of the Wiener process, obtain the Karhunen-Loéve expansion of the white normal noise. 

**==> picture [243 x 56] intentionally omitted <==**

**----- Start of picture text -----**<br>
Hint: Take the derivative of Eq. (6.175) of Prob. 6.39.<br>Ans. 2 2 ]<br>[eS meo(n—3) O<1<T<br>where W, are independent normal r.v.’s with the same variance o°.<br>**----- End of picture text -----**<br>


- 6.67. Let Y(t) = X(t) + W(t), where X(t) and W(t) are orthogonal and W(t) is a white noise specified by Eq. (6.43) or (6.45). Let @,(t) be the eigenfunctions of the integral equation (6.86) and 2, the corresponding eigenvalues. (a) Show that @¢,(t) are also the eigenfunctions of the integral equation for the Karhunen-Loéve expansion of Y(t) with Ry(z, s). 

   - (b) Find the corresponding eigenvalues. 

Hint: Use the result of Prob. 6.58. 

Ans. (b) 4, + 0° 

- 6.68. Suppose that 

X() =) X, e770" 

where X, are r.v.’s and @, is a constant. Find the Fourier transform of X(t). Ans. X(w) = ¥. 2nX,,5(@ — nero) 

246 

ANALYSIS AND PROCESSING OF RANDOM PROCESSES 

[CHAP 6 

6.69. Let ¥(w) be the Fourier transform of a continuous-time random process X(t). Find the mean of X(a). where py{t) = EL X(2)] Ans. ¥([py(t)] = | Byte[#'][ dts] 

6.70. Let 

XQ) = Yo X(nje™ 

where E(X(n)] =0 and E[X(n)X(k)] = a, 6(n — k). Find the mean and the autocorrelation function of X(Q). 

Ans. ELX(Q)] =0 RQ, QL= YY 9 ,2e HOO)" 

7.1 INTRODUCTION 

## Estimation Theory 

In this chapter, we present a classical estimation theory. There are two basic types of estimation problems. In the first type, we are interested in estimating the parameters of one or more r.v.’s, and in the second type, we are interested in estimating the value of an inaccessible r.v. Y in terms of the observation of an accessible r.v. X. 

## 7.2 PARAMETER ESTIMATION 

Let X be ar.v. with pdf f(x) and X,,..., X, a set of n independent r.v.’s each with pdf f(x). The set of r.v.’s (X,, ..., X,) is called a random sample (or sample vector) of size n of X. Any real-valued function of a random sample s(X,,..., X,) is called a statistic. 

Let X be ar.v. with pdf f(x; 6) which depends on an unknown parameter 0. Let (X,, ..., X,) bea random sample of X. In this case, the joint pdf of X,,..., X,, is given by 

**==> picture [12 x 5] intentionally omitted <==**

**==> picture [416 x 39] intentionally omitted <==**

For a particular set of observations X, = x,,..., X, = X,, the value of the estimator s(x,, ..., x,) will be called an estimate of 9 and denoted by 6. Thus an estimator is a r.v. and an estimate is a particular realization of it. It is not necessary that an estimate of a parameter be one single value; instead, the estimate could be a range of values. Estimates which specify a single value are called point estimates, and estimates which specify a range of values are called interval estimates. 

## 7.3 PROPERTIES OF POINT ESTIMATORS 

## A. Unbiased Estimators: 

An estimator © = s(X,,.-., X,) is said to be an unbiased estimator of the parameter 6 if 

E(@) = 6 (7.3) 

for all possible values of 6. If © is an unbiased estimator, then its mean square error is given by 

E[(© — 6)°] = E{[© — E(©)]*} = Var(©) (7.4) 

That is, its mean square error equals its vanance. 

## B. Efficient Estimators: 

An estimator ©, is said to be a more efficient estimator of the parameter 6 than the estimator ©, 

if 

1. ©, and ©, are both unbiased estimators of 6. 

247 

248 

ESTIMATION THEORY 

(CHAP 7 

## 2. Var(©,) < Var(©,). 

The estimator Oy, = s(X,,..., X,) is said to be a most efficient (or minimum variance) unbiased estimator of the parameter @ if 

1. Jt is an unbiased estimator of 6. 

2. Var(Oyy) < Var(©) for all ©. 

## C. Consistent Estimators: 

The estimator ©, of @ based on a random sample of size n is said to be consistent if for any small e>O0, 

lim P()®, -—@|<«e=1 (7.5) or equivalently, lim P(|O,— @|>e) =0— @|>e) =0 @|>e) =0 =0 (7.6) The following two conditions are sufficient to define consistency (Prob. 7.5): 1. lim E(©,) = @ (7.7) 2. lim Var(©,) =0 (7.8) 

or equivalently, lim P(|O,— @|>e) =0— @|>e) =0 @|>e) =0 =0 The following two conditions are sufficient to define consistency (Prob. 7.5): 

- 7.4 MAXIMUM-LIKELIHOOD ESTIMATION 

Let f(x; 0) =f(x,,..., x,; 8) denote the joint pmf of the r.v.’s X,,..., X, when they are discrete, and let it be their joint pdf when they are continuous. Let 

L(8) = f(x; 8) =f(x1, +5 Xn3 9) (7.9) Now L(@) represents the likelihood that the values x,, ..., x, will be observed when @ is the true value of the parameter. Thus L(@) is often referred to as the likelihood function of the random sample. Let Out = SX4,.--, X,) be the maximizing value of L(@); that is, 

L(Oy4,) = max L(O) (7.10) 6 Then the maximum-likelihood estimator of @ is Onur = (X4,.--, X,) (7.11) 

and @4,; is the maximum-likelihood estimate of @. 

Since L(@) is a product of either pmf’s or pdfs, it will always be positive (for the range of possible value of 0). Thus In L(@) can always be defined, and in determining the maximizing value of 8, it is often useful to use the fact that L(@) and In L(@) have their maximum at the same value of 9. Hence, we may also obtain 6,,, by maximizing In L(6). 

## 7.5 BAYES’ ESTIMATION 

Suppose that the unknown parameter @ is considered to be a r.v. having some fixed distribution or prior pdf f(@). Then f(x; @) is now viewed as a conditional pdf and written as f(x|6), and we can express the joint pdfof the random sample (X,,..., X,,) and @ as P(X ts os Xps O) =S (Kay oes Xp OLB) (7.12) 

(7.12) 

CHAP. 7] 

ESTIMATION THEORY 

249 

and the marginal pdf of the sample is given by 

**==> picture [324 x 155] intentionally omitted <==**

**----- Start of picture text -----**<br>
Firion = |Re flere om 6) dé (7.13)<br>the possible value of 8. 8. The other conditional pdf,<br>f(O\x,,...,x%, vs =oSees!CRE a (CESom 7147.14<br>posterior pdf of 6. Thus the prior pdf f(@) f(@) represents our information about @<br>of the outcomes of X,,..., X,, and the posterior pdf f(@|x,, ..., x,) rep-<br>about 6 after having observed the sample.<br>of 6, defined by<br>Oy = BIOL x ens xa) = |Re Of es 9) (7.15)<br>**----- End of picture text -----**<br>


where R, is the range of the possible value of 8. 8. The other conditional pdf, 

is referred to as the posterior pdf of 6. Thus the prior pdf f(@) f(@) represents our information about @ prior to the observation of the outcomes of X,,..., X,, and the posterior pdf f(@|x,, ..., x,) represents our information about 6 after having observed the sample. The conditional mean of 6, defined by 

is called the Bayes’ estimate of @, and 

@, = E(6|X,,..., X,) (7.16) 

is called the Bayes’ estimator of 0. 

- 7.6 MEAN SQUARE ESTIMATION 

In this section, we deal with the second type of estimation problem—that is, estimating the value of an inaccessible r.v. Y in terms of the observation of an accessible r.v. X. In general, the estimator Y of Y is given by a function of X, g(X). Then Y — Y = Y — g(X) is called the estimation error, and there is a cost associated with this error, CTY — g(X)]. We are interested in finding the function g(X) that minimizes this cost. When X and Y are continuous r.v.’s, the mean square (m.s.) error is often used as the cost function, 

**==> picture [274 x 46] intentionally omitted <==**

It can be shown that the estimator of Y given by (Prob. 7.17), 

is the best estimator in the sense that the m.s. error defined by Eq. (7./7) is a minimum. 

## 7.7 LINEAR MEAN SQUARE ESTIMATION 

Now consider the estimator Y of Y given by 

**==> picture [416 x 127] intentionally omitted <==**

250 

ESTIMATION THEORY 

[CHAP 7 

and the minimum m.s. error e,, is (Prob. 7.22) 

em = Oy(1 — pry’) (7.23) where oxy = Cow(X, Y) and pyy is the correlation coefficient of X and Y. Note that Eq. (7.21) states that the optimum linear m.s. estimator Y = aX + b of Y is such that the estimation error Y — Y = Y — (aX + b) is orthogonal to the observation X. This is known as the orthogonality principle. The line y = ax + bis often called a regression line. Next, we consider the estimator Y of Y with a linear combination of the random sample (X,, sees Xy) by 

**==> picture [233 x 18] intentionally omitted <==**

Again, we maintain that in order to produce the linear estimator with the minimum m.s. error, the coefficients a; must be such that the following orthogonality conditions are satisfied (Prob. 7.35): 

**==> picture [295 x 25] intentionally omitted <==**

Solving Eq. (7.25) for a;, we obtain 

**==> picture [417 x 90] intentionally omitted <==**

**----- Start of picture text -----**<br>
a=R'b (7.26)<br>where<br>a by Ryo Ray<br>a=|: b=| - 6; = E(YX)) R=]: 7): Rj = E(X;X))<br>a, 5, Rut ue Run<br>and R7' is the inverse of [R.]<br>**----- End of picture text -----**<br>


## Solved Problems 

## PROPERTIES OF POINT ESTIMATORS 

- 7.1. Let (X,,..., X,) be a random sample of X having unknown mean yu. Show that the estimator of u defined by 

**==> picture [236 x 23] intentionally omitted <==**

is an unbiased estimator of yu. Note that X is known as the sample mean (Prob. 4.64). 

By Eq. (4.108), 

**==> picture [304 x 38] intentionally omitted <==**

**==> picture [428 x 53] intentionally omitted <==**

CHAP. 7] 

ESTIMATION THEORY 

251 

where X is the sample mean, is a biased estimator of o?. 

**==> picture [397 x 202] intentionally omitted <==**

which shows that S? is a biased estimator of o?. 

7.3. Let(X,,..., X,) be a random sample ofa Poisson r.v. X with unknown parameter J. (a) Show that 

**==> picture [180 x 23] intentionally omitted <==**

are both unbiased estimators of A. 

(b) Which estimator is more efficient? (a) By Eqs. (2.42) and (4.108), we have 

**==> picture [204 x 115] intentionally omitted <==**

Thus, both estimators are unbiased estimators of A. (b) By Eqs. (2.43) and (4.112), 

Thus, ifn > 2, A, is a more efficient estimator of A than A,, since A/n < 4/2. 

7.4. Let (X,,..., X,) be a random sample of X with mean y and variance o”. A linear estimator of yu is defined to be a linear function of X,, ..., X,, (X,, ..., X,). Show that the linear estimator defined by [Eq. (7.27)], 12 _ M=- ) X,=X nj=h 

252 

ESTIMATION THEORY 

[CHAP 7 

is the most efficient linear unbiased estimator of p. 

Assume that 

**==> picture [112 x 19] intentionally omitted <==**

is a linear unbiased estimator of » with lower variance than M. Since M, is unbiased, we must have 

**==> picture [123 x 17] intentionally omitted <==**

which implies that )7_, a; = 1. By Eq. (4.112), 

**==> picture [398 x 152] intentionally omitted <==**

which, by assumption (7.30), is less than 0. This is impossible unless a; = !/n, implying that M is the most efficient linear unbiased estimator of y. 

7.5. Show that if 

lim E(©,) = 8 and lim Var(®,) = 0 a-@w a-@o 

then the estimator ©, is consistent. 

Using Chebyshev’s inequality (2.97), we can write 

**==> picture [316 x 70] intentionally omitted <==**

Thus, if 

lim E(©,) = @ and lim Var(©,) = 0 then lim P(\O, — 8] => &) =90 

that is, ©, is consistent [see Eq. (7.6)]. 

- 7.6. Let (X,,..., X,) be a random sample of a uniform r.v. X over (0, a), where a is unknown. Show that 

A = max(X,, X;,..., X,) 

(7.31) 

is a consistent estimator of the parameter a. 

CHAP. 7] 

ESTIMATION THEORY 

253 

If X is uniformly distributed over (0, a), then from Eqs. (2.44), (2.45), and (4.98) of Prob. 4.30, the pdf of Z = max(X,, ..., X,) is 

**==> picture [398 x 146] intentionally omitted <==**

**==> picture [22 x 73] intentionally omitted <==**

**----- Start of picture text -----**<br>
Thus<br>and<br>Next,<br>**----- End of picture text -----**<br>


Thus, by Eqs. (7.7) and (7.8), A is a consistent estimator of parameter a. 

## MAXIMUM-LIKELIHOOD ESTIMATION 

7.7, Let (X,, ..., X,) be a random sample of a binomial r.v. X with parameters (m, p), where m is assumed to be known and p unknown. Determine the maximum-likelihood estimator of p. 

The likelihood function is given by [Eq. (2.36)] 

**==> picture [254 x 51] intentionally omitted <==**

Taking the natural logarithm of the above expression, we get 

**==> picture [398 x 198] intentionally omitted <==**

7.8. Let (X,,..., X,) be a random sample ofa Poisson r.v. with unknown parameter A. Determine the maximum-likelihood estimator of A. 

254 

ESTIMATION THEORY 

[CHAP 7 

The likelihood function is given by [Eq. (2.40)] 

**==> picture [398 x 200] intentionally omitted <==**

Thus, 

## where 

- 7.9. Let (X,,..., X,) be a random sample of an exponential r.v. X with unknown parameter A. Determine the maximum-likelihood estimator of A. 

   - The likelihood function is given by [Eq. (2.48)] 

**==> picture [398 x 133] intentionally omitted <==**

Hence, the maximum-likelihood estimator of A is given by 

**==> picture [262 x 34] intentionally omitted <==**

- 7.10. Let (X,,..., X,) be a random sample of a normal random r.v. X with unknown mean yp and unknown variance o”. Determine the maximum-likelihood estimators of p and o?. The likelihood function is given by [Eq. (2.52)] 

**==> picture [197 x 52] intentionally omitted <==**

CHAP. 7] 

ESTIMATION THEORY 

255 

## Thus, 

**==> picture [187 x 163] intentionally omitted <==**

In order to find the values of p and o maximizing the above, we compute 

Equating these equations to zero, we get 

## and 

Solving for jfiy;, and Gy,, the maximum-likelihood estimates of p and o? are given, respectively, by 

**==> picture [243 x 50] intentionally omitted <==**

Hence, the maximum-likelihood estimators ofy and o? are given, respectively, by 

**==> picture [242 x 51] intentionally omitted <==**

## BAYES’ ESTIMATION 

## TAL 

Let (X,,..., X,,) be the random sample of a Bernoulli r.v. X¥ with pmf given by (Eq. (2.32)] 

(x; p) = pl — py’ x=0,1 (7.43) 

where p, 0 < p <1, is unknown. Assume that p is a uniform r.v. over (0, 1). Find the Bayes’ estimator of p. 

The prior pdf of p is the uniform pdf; that is, 

**==> picture [397 x 179] intentionally omitted <==**

The posterior pdf of p is given by 

Then, by Eq. (7.12), 

256 

ESTIMATION THEORY 

[CHAP 7 

Thus, by Eq. (7.14), the posterior pdf of p is 

**==> picture [397 x 298] intentionally omitted <==**

and by Eas. (7.15) and (7.44), 

- 7.12. Let (X,, ..., X,) be a random sample of an exponential r.v. X with unknown parameter A. Assume that / is itself to be an exponential r.v. with parameter «. Find the Bayes’ estimator of 4. The assumed pnor pdf of A is [Eq. (2.48)] 

where m = )'"., x,. Then, by Eqs. (7.12) and (7.13), 

**==> picture [398 x 262] intentionally omitted <==**

CHAP. 7] 

ESTIMATION THEORY 

257 

and the Bayes’ estimator of 4 is 

**==> picture [247 x 33] intentionally omitted <==**

7.13. Let (X,,..., X,) be a random sample of a normal r.v. X with unknown mean yp and variance 1. Assume that yp is itself to be a normal r.v. with mean 0 and variance 1. Find the Bayes’ estimator of p. 

The assumed prior pdf of y is 

**==> picture [68 x 22] intentionally omitted <==**

Then by Eq. (7.12), 

**==> picture [344 x 116] intentionally omitted <==**

Then, by Eq. (7.14), the posterior pdf of y is given by 

**==> picture [293 x 52] intentionally omitted <==**

where C = C(x,, ..., X,) is independent of yu. However, Eq. (7.48) is just the pdf ofa normal r.v. with mean 

**==> picture [52 x 147] intentionally omitted <==**

and variance 

Hence, the conditional distribution of u given x,,..., x, 1s the normal distribution with mean 

and variance 

Thus, the Bayes’ estimate of y is given by 

**==> picture [263 x 21] intentionally omitted <==**

258 

[CHAP 7 

## ESTIMATION THEORY 

and the Bayes’ estimator of p is 

**==> picture [253 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
Mp=—~ ¥X,=—-<br>n+1,5 n+1 Xk (7.50)<br>**----- End of picture text -----**<br>


- 7.14. Let (X,, ..., X,) be a random sample of a r.v. X with pdf f(x; 6), where @ is an unknown parameter. The statistics L and U determine a 100{1 — a) percent confidence interval (L, U) for the parameter 6 if 

**==> picture [273 x 11] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(L<@8<U)>1-24 O<a<l1 (7.51)<br>**----- End of picture text -----**<br>


and | —« is called the confidence coefficient. Find L and U if X is a normal r.v. with known variance o* and mean p is an unknown parameter. IfX = N(z; 07), then 

**==> picture [129 x 26] intentionally omitted <==**

**----- Start of picture text -----**<br>
z-5=# where ¥=1 3.x,<br>a/./n Niz\<br>**----- End of picture text -----**<br>


is a standard normal r.v., and hence for a given x we can find a number z,,. from Table A (Appendix A) such that 

**==> picture [262 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
of 242 < xX=uo/./n < tan) =Il-a (7.52)<br>**----- End of picture text -----**<br>


For example, if 1 — « = 0.95, then z,,. = 29,925 = 1.96, and if 1 — a = 0.9, then z,,. = 29.95 = 1.645. Now, recalling that ¢ > 0, we have the following equivalent inequality relationships; 

## and 

S22 < wan < 2y/2 =24(0/,/n) < X — p< 24;,(0/./n) —X — zy,(0//n) < —p < ~X + 2,,.(0/,/n) X + 2,,(0/./n) > w > X — z4,2(0/</n) 

Thus, we have 

**==> picture [290 x 12] intentionally omitted <==**

and so 

**==> picture [297 x 12] intentionally omitted <==**

7.15. Consider a normal r.v. with variance 1.66 and unknown mean uy. Find the 95 percent confidence interval for the mean based on a random sample of size 10. As shown in Prob. 7.14, for 1 — « = 0.95, we have z,,2 = Zo.925 = 1.96 and 

Z4;(0/s/n) = 1.96(,/1.66/,/10) = 0.8 

Thus, by Eq. (7.54), the 95 percent confidence interval for p is (X — 0.8, ¥ +08) 

## MEAN SQUARE ESTIMATION 

7.16. Find the ms. estimate of a r.v. Y by a constant c. By Eq. (7.17), the m.s. error is e=E[(Y —c)]= [" (y — f(y) dy (7.55) 

CHAP. 7] 

ESTIMATION THEORY 

259 

Clearly the m.s. error e depends on c, and it is minimum if 

**==> picture [397 x 94] intentionally omitted <==**

Thus, we conclude that the m.s. estimate c of Y is given by 

7.17. Find the m.s. estimator of ar.v. Y by a function g(X) of the r.v. X. 

By Eq. (7.17), the m.s. error is 

**==> picture [301 x 113] intentionally omitted <==**

Since f(x, y) = f(y|x) f(x), we can write 

Since the integrands above are positive, the m.s. error e is minimum if the inner integrand, 

is minimum for every x. Comparing Eq. (7.58) with Eq. (7.55) (Prob. 7.16), we see that they are the same form if c is changed to g(x) and f(y) is changed to f(y| x). Thus, by the result of Prob. 7.16 [Eq. (7.56)], we conclude that the m.s. estimate of Y is given by 

**==> picture [266 x 23] intentionally omitted <==**

Hence, the m.s. estimator of Y is 

**==> picture [235 x 11] intentionally omitted <==**

7.18. Find the ms. error if g(x) = E(Y |x) is the m.s. estimate of Y. 

As we see from Eq. (3.58), the conditional mean E(Y |x) of Y, given that X = x, is a function of x, and by Eq. (4.39), 

**==> picture [397 x 37] intentionally omitted <==**

**==> picture [315 x 80] intentionally omitted <==**

Note that Eq. (7.62) is the generalization of Eq. (7.61). Next, we note that Elg,(X)92(¥Y)1x] = Elg,()9.(¥) 1x] = gi(Elg2(Y)|x] (7.63) 

260 

ESTIMATION THEORY 

(CHAP 7 

Then by Eqs. (7.62) and (7.63), we have 

**==> picture [398 x 43] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(g,(X)92(¥)] = E{E(g(X)g2(¥)|XI} = Elgs(X)E(g2(¥)| X]} (7.64)<br>Now, setting g,(X) = g(X) and g,(Y) = Y in Eq. (7.64), and using Eq. (7.18), we obtain<br>E[g(X)¥) = Elg(X)E(Y¥ | X)] = E[g?(X))<br>**----- End of picture text -----**<br>


Thus, the m.s. error is given by 

e = EXLY — 9(X))"} = E(¥’) — 2E[g(X)¥] + Elg7(X1] = E(Y*) — E[g*(X)) (7.65) 7.19. Let Y = X? and X be a uniform r.v. over (— 1, 1). Find the ms. estimator of Y in terms ofX and its m.s. error. 

By Eq. (7./8), the m.s. estimate of Y is given by 

g(x) = E(Y |x) = E(X?|X =x) = x? 

Hence, the m.s. estimator of Y is 

Y= x? (7.66) 

The mss. error is 

e = EXLY — g(X))’} = E{[X? — X?]?} =0 (7.67) 

LINEAR MEAN SQUARE ESTIMATION 7.20. Derive the orthogonality principle (7.21) and Eq. (7.22). 

By Eq. (7.20), the m.s. error is 

e(a, b) = E{LY — (aX + b)]?} 

Clearly, the m.s. error e is a function of a and 6, and it is minimum if de/éa = 0 and de/db = 0. Now == E{2(Y — (aX + b)])(—X)} = —2E(LY — (aX + b)]X} < = E{2[Y — (aX + b)\(—1)} = -2E{LY — (aX + d)]} 

Setting de/éa = 0 and de/db = 0, we obtain 

**==> picture [246 x 26] intentionally omitted <==**

Note that Eq. (7.68) is the orthogonality principle (7.21). Rearranging Eqs. (7.68) and (7.69), we get 

E(X?)a + E(X)\b = E(XY) E(X)a + b = E(Y) 

Solving for a and b, we obtain Eq. (7.22); that is, 

a BXY) — EX)E(Y) ony ory E(X*) — [E(X)] Gx” Ox b = E(Y) — aE(X) = py — apy 

where we have used Eqs. (2.31), (3.51), and (3.53). 

7.21. Show that m.s. error defined by Eq. (7.20) is minimum when Eqs. (7.68) and (7.69) are satisfied. 

CHAP. 7] 

ESTIMATION THEORY 

261 

Assume that ¥ = cX + d, where c and d are arbitrary constants. Then ec, d) = E{LY — (cX + d)}?} = E{LY — (aX +) +(a—0)X + (b—d)]?} = E{[Y — (aX + 6)]?} + E{[(a — 0)X + (b — d)]*} + 2a — QE{LY — (aX + b)]X} + 2b — DE{LY — (aX + b)]} = ea, b) + E{[(a — c)X + (b— a)]?} + 2(a — c)E{LY — (aX + b)]X} + 2b — d)E{LY — (aX + 5)]} 

The last two terms on the right-hand side are zero when Eqs. (7.68) and (7.69) are satisfied, and the second term on the right-hand side is positive if a 4c and b 4 d. Thus, e(c, d) > e(a, b) for any c and d. Hence, e(a, b) is minimum. 

- 7.22. Derive Eq. (7.23). 

By Eqs. (7.68) and (7.69), we have 

**==> picture [332 x 38] intentionally omitted <==**

Using Eqs. (2.31), (3.51), and (3.53), and substituting the values of a and b [Eq. (7.22)] in the above expression, the minimum m.s. error is 

**==> picture [249 x 35] intentionally omitted <==**

which is Eq. (7.23). 

7.23. Let Y = X?, and let X be a uniform r.v. over (—1, 1) (see Prob. 7.19). Find the linear m.s. estimator of Y in terms of X and its m.s. error. The linear m.s. estimator of Y in terms of X is 

Y=aX+b 

where a and b are given by [Eq. (7.22)] 

**==> picture [104 x 20] intentionally omitted <==**

Now, by Eqs. (2.46) and (2.44), 

Hy = E(X) =0 = E(X3) = 31 {-11 

**==> picture [165 x 23] intentionally omitted <==**

By Eq. (3.51), 

Oxy = Cov(XY) = E(XY) — E(X)E(Y) =0 

Thus, a = 0 and b = E(Y), and the linear m.s. estimator of Y is Y¥ =b=E(Y) (7.70) 

and the m.s. error is 

e = E{LY — E(Y)}?} =0,? (7.71) 

7.24, Find the minimum m.s. error estimator of Y in terms of X when X and Y are jointly normal Lv.’s, 

262 

ESTIMATION THEORY 

[CHAP 7 

By Eq. (7./8), the minimum m.s. error estimator of Y in terms of X is 

Y = E(Y|X) 

Now, when X and Y arejointly normal, by Eq. (3./08) (Prob. 3.51), we have 

E(Y | x) = pxy o— X + wy — Pxy o— bx ox ox Hence, the minimum m.s. error estimator of Y is “oo ¥ = E(Y |X) = pyy —* X + by — Pxy — Mx (7.72) ox ox 

Comparing Eq. (7.72) with Eqs. (7.19) and (7.22), we see that for jointly normal r.v.’s the linear m.s. estimator is the minimum m.s. error estimator. 

## Supplementary Problems 

- 7.25. Let (X,, ..., X,) be a random sample of X having unknown mean uy and variance o”. Show that the estimator of o? defined by 

**==> picture [94 x 21] intentionally omitted <==**

**----- Start of picture text -----**<br>
S,?Pama =——1  LuJ" (x,- Xy— ®<br>**----- End of picture text -----**<br>


where X is the sample mean, is an unbiased estimator of a. Note that S,? is often called the sample variance. 

## Hint: Show that S,? = —n—- S*, and use Eq. (7.29). 

- 7.26. Let(X,,..., X,) be a random sample of X having known mean yp and unknown variance a”, Show that the estimator of o” defined by 

**==> picture [76 x 21] intentionally omitted <==**

**----- Start of picture text -----**<br>
Sy? =~1 D(X;n _ py?<br>Mijn<br>**----- End of picture text -----**<br>


is an unbiased estimator of o?. 

Hint: Proceed as in Prob. 7.2. 

- 7.27. Let (X,,..., X,) be a random sample ofa binomial r.v. X with parameter (m, p), where p is unknown. Show that the maximum-likelihood estimator of p given by Eq. (7.34) is unbiased. 

   - Hint: Use Eq. (2.38). 

- 7.28. Let (X,,..., X,) be a random sample of a Bernoulli r.v. X with pmf f(x; p) = p*(1 — p)'~*, x = 0, 1, where p,0 < p < 1, is unknown. Find the maximum-likelihood estimator of p. 12 = 

- Ans. Py, =- >, X,=X Mint 

- 7.29. The values of a random sample, 2.9, 0.5, 1.7, 4.3, and 3.2, are obtained from a r.v. X that is uniformly distributed over the unknown interval (a, 6). Find the maximum-likelihood estimates of a and b. Ans. Gy, = min x, = 0.5, by = max x, =43 

CHAP. 7] 

ESTIMATION THEORY 

263 

- 7.30. In analyzing the flow of traffic through a drive-in bank, the times (in minutes) between arrivals of 10 customers are recorded as 3.2, 2.1, 5.3, 4.2, 1.2, 2.8, 6.4, 1.5, 1.9, and 3.0. Assuming that the interarrival time is an exponential r.v. with parameter A, find the maximum likelihood estimate of 4. 

## Ans. 

   - duygp = a 

   - OME 3.16 

- 7.31, Let (X,,..., X,) be a random sample of a normal r.v. X with known mean yu and unknown variance o?. Find the maximum likelihood estimator of 07. 

i n Ans. Sy? = n i=1YX, — ny 

- 7.32. Let (X,, ..., X,) be the random sample of a normal r.v. X with mean yu and variance o?, where p is unknown. Assume that p is itself to be a normal r.v. with mean p, and variance o,7. Find the Bayes’ estimate of yu. Ans. ia=ipa (25+ ( Hea 5)/(5+5)™\(Lit) x=<zalsLM 

- 7.33. Let (X,,..., X,) be the random sample ofa normal r.v. X with variance 100 and unknown yp. What sample size nis required such that the width of 95 percent confidence interval is 5? 

   - Ans. n= 62 

- 7.34, Find a constant a such that if ¥ is estimated by aX, the m.s. error is minimum, and also find the minimum M.S. error é€,,. 

Ans. a= E(XY)/E(X?) en = E(Y’) — [E(XY)P/LE(X)Y 

- 7.35. Derive Eqs. (7.25) and (7.26). 

Hint: Proceed as in Prob. 7.20. 

## Decision Theory 

## 8.1 INTRODUCTION 

There are many situations in which we have to make decisions based on observations or data that are random variables. The theory behind the solutions for these situations is known as decision theory ot hypothesis testing. In communication or radar technology, decision theory or hypothesis testing is known as (signal) detection theory. In this chapter we present a brief review of the binary decision theory and various decision tests. 

## 8.2 HYPOTHESIS TESTING 

## A. Definitions: 

A Statistical hypothesis is an assumption about the probability law of r.v.’s. Suppose we observe a random sample (X,,..., X,) of ar.v. X whose pdf f(x; 0) = f(x, ..., x,; 6) depends on a parameter 0. We wish to test the assumption 6 = 0) against the assumption @ = 6,. The assumption @ = Qo is denoted by Ho and is called the null hypothesis. The assumption @ = @, is denoted by H, and is called the alternative hypothesis. 

Hy: §6=6 9 (Null hypothesis) H,: @=86, (Alternative hypothesis) 

A hypothesis is called simple if all parameters are specified exactly. Otherwise it is called composite. Thus, suppose H: @ = @) and H,: 0 # 69; then Hg is simple and H, 1s composite. 

## B. Hypothesis Testing and Types of Errors: 

Hypothesis testing is a decision process establishing the validity of a hypothesis. We can think of the decision process as dividing the observation space R” (Euclidean n-space) into two regions Rg and R,. Let x =(x,,..., x,) be the observed vector. Then if x € Ry, we will decide on H,; if x € Ry, we decide on H,. The region Ry is known as the acceptance region and the region R, as the rejection (or critical) region (since the null hypothesis is rejected). Thus, with the observation vector (or data), one of the following four actions can happen: 

- 1, Ho true; accept Ho 

2. Ho true; reject Hy (or accept H,) 

3. Hy, true; accept H, 

4. H, true; reyect H, (or accept Ho) 

The first and third actions correspond to correct decisions, and the second and fourth actions correspond to errors. The errors are classified as 

1. Typelerror: Reject Hy (or accept H,) when Hp is true. 

2. Type llerror: Reject H, (or accept Hy) when H, is true. 

Let P, and P,, denote, respectively, the probabilities of Type I and Type II errors: 

**==> picture [276 x 30] intentionally omitted <==**

264 

CHAP. 8] 

DECISION THEORY 

265 

where D, (i = 0, 1) denotes the event that the decision is made to accept H;. P; is often denoted by a and is known as the level of significance, and Py is denoted by 8 and (1 — f) is known as the power of the test. Note that since a and B represent probabilities of events from the same decision problem, they are not independent of each other or of the sample size n. It would be desirable to have a decision process such that both « and § will be small. However, in general, a decrease in one type of error leads to an increase in the other type for a fixed sample size (Prob. 8.4). The only way to simultaneously reduce both type of errors is to increase the sample size (Prob. 8.5). One might also attach some relative importance (or cost) to the four possible courses of action and minimize the total cost of the decision (see Sec. 8.3D). 

The probabilities of correct decisions (actions 1 and 3) may be expressed as 

P(Do| Ho) = P(x € Ro; Ho) (8.3) P(D,|H,) = P(x € Ry; H,) (8.4) 

In radar signal detection, the two hypotheses are 

Hy: No target exists H,: Target is present 

In this case, the probability of a Type 1 error P; = P(D,|H,) is often referred to as the false-alarm probability (denoted by P;), the probability of a Type II error Py = P(D)|H,) as the miss probability (denoted by Py), and P(D,|H,) as the detection probability (denoted by Pp). The cost of failing to detect a target cannot be easily determined. In general we set a value of P; which is acceptable and seek a decision test that constrains P,; to this value while maximizing Pp (or equivalently minimizing P,,). This test is known as the Neyman- Pearson test (see Sec. 8.3C), 

## 8.3 DECISION TESTS 

## A. Maximum-Likelihood Test: 

**==> picture [417 x 249] intentionally omitted <==**

**----- Start of picture text -----**<br>
Let x be the observation vector and P(x|H,), i = 0.1, denote the probability of observing x given<br>that H; was true. In the maximum-likelihood test, the decision regions Rp and R, are selected as<br>Ro = {x: P(x| Ho) > P(x} H,)} (8.5)<br>R, = {x: P(x| Ho) < P(x| H,)}<br>Thus, the maximum-likelihood test can be expressed as<br>d(x)=4°” tiH ifif P(x|H»)P(x| Ho) <> P(x|H,)P(x! H;) 9)8.6<br>The above decision test can be rewritten as<br>Pali) Ay<br>P(x] Ho) S|a5 (8.7)<br>If we define the likelihood ratio A(x) as<br>A(x) = =———P(x|H;) (8.8)<br>P(x| Ho)<br>then the maximum-likelihood test (8.7) can be expressed as<br>Hi<br>A(x) 2 1 (8.9)<br>Ho<br>**----- End of picture text -----**<br>


266 

DECISION THEORY 

[CHAP. 8 

which is called the likelihood ratio test, and 1 is called the threshold value of the test. Note that the likelihood ratio A(x) is also often expressed as 

**==> picture [241 x 24] intentionally omitted <==**

## B. MAP Test: 

Let P(H;|x), i= 0, 1, denote the probability that H; was true given a particular value of x. The conditional probability P(H;|x) is called a posteriori (or posterior) probability, that is, a probability that is computed after an observation has been made. The probability P(H;), i = 0, 1, is called a priori (or prior) probability. In the maximum a posteriori (MAP) test, the decision regions Ro and R, are selected as R, = {x: P(Ho|x) < P(H;|%)} 

Thus, the MAP test is given by 

**==> picture [286 x 24] intentionally omitted <==**

which can be rewritten as 

**==> picture [246 x 75] intentionally omitted <==**

Using Bayes’ rule (Eq. (1.42)], Eq. (8.13) reduces to 

Using the likelihood ratio A(x) defined in Eq. (8.8), the MAP test can be expressed in the following likelihood ratio test as 

**==> picture [244 x 25] intentionally omitted <==**

where » = P(H,)/P(H,) is the threshold value for the MAP test. Note that when P(H,) = P(H,), the maximum-likelihood test is also the MAP test. 

## C. Neyman-Pearson Test: 

As we mentioned before, it is not possible to simultaneously minimize both a(=P,) and B( = Py). The Neyman-Pearson test provides a workable solution to this problem in that the test minimizes B for a given level of a. Hence, the Neyman-Pearson test is the test which maximizes the power of the test 1 — B for a given level of significance a. In the Neyman-Pearson test, the critical (or rejection) region R, is selected such that 1 — B = 1 — P(D)|H,) = P(D, | H,) is maximum subject to the conStraint a = P(D,|H)) = a. This is a classical problem in optimization: maximizing a function subject to a constraint, which can be solved by the use of Lagrange multiplier method. We thus construct the objective function 

J =(1— B) — Ala — a) 

**==> picture [22 x 10] intentionally omitted <==**

where A > 0 is a Lagrange multiplier. Then the critical region R, is chosen to maximize J. It can be shown that the Neyman-Pearson test can be expressed in terms of the likelihood ratio test as 

CHAP. 8] 

DECISION THEORY 

267 

## (Prob. 8.8) 

**==> picture [236 x 25] intentionally omitted <==**

where the threshold value 7 of the test is equal to the Lagrange multiplier 2, which is chosen to satisfy the contraint « = a. 

## D. Bayes’ Test: 

Let C;, be the cost associated with (D;, H,), which denotes the event that we accept H, when H, is true, Then the average cost, which is known as the Bayes’ risk, can be written as 

C = Coo P(Do, Ho) + Cio P(D1, Ho) + Cor P(Do, Hy) + Cy P(D1, 4) (8.18) 

where P(D;, H,) denotes the probability that we accept H; when H, is true. By Bayes’ rule (1.42), we have 

C = Coo P(Do| Ho)P(Ho) + Cro P(D; | Ho)P(Ho) + CorP(Do| H1)P(H 1) + Cy: P(D,|H,)P(H;) (8.19) 

## In general, we assume that 

Cio > Coo and Coy > Cyy (8.20) 

since it is reasonable to assume that the cost of making an incorrect decision is higher than the cost of making a correct decision. The test that minimizes the average cost C is called the Bayes’ test, and it can be expressed in terms of the likelihood ratio test as (Prob. 8.10) 

**==> picture [264 x 25] intentionally omitted <==**

Note that when Cig — Cog = Co, — Cy, the Bayes’ test (8.21) and the MAP test (8.15) are identical. 

## E. Minimum Probability of Error Test: 

If we set Cog = Cy, =O and Co, = Cy9 = 1 in Eq. (8.18), we have 

**==> picture [277 x 11] intentionally omitted <==**

which is just the probability of making an incorrect decision. Thus, in this case, the Bayes’ test yields the minimum probability of error, and Eq. (8.21) becomes 

**==> picture [244 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
A(x) 2me [27] =——*P(Ho)PU,) 629)8.23<br>**----- End of picture text -----**<br>


We see that the minimum probability of error test is the same as the MAP test. 

## F. Minimax Test: 

We have seen that the Bayes’ test requires the a priori probabilities P(H)) and P(H,). Frequently, these probabilities are not known. In such a case, the Bayes’ test cannot be applied, and the following minimax (min-max) test may be used. In the minimax test, we use the Bayes’ test which corresponds to the least favorable P(H,) (Prob. 8.12). In the minimax test, the critical region Rf is defined by 

(8.24) 

max C[P(H,), R*¥] = min max C[P(H,), R,] < max C[P(H,), Ry] P(Ho) Ri P(Ho) P(Ho) 

268 

DECISION THEORY 

[CHAP. 8 

for all R, # R¥. In other words, Rf is the critical region which yields the minimum Bayes’ risk for the least favorable P(H,). Assuming that the minimization and maximization operations are interchangeable, then we have 

**==> picture [417 x 60] intentionally omitted <==**

where C*[P(H)] is the minimum Bayes’ risk associated with the a priori probability P(H). Thus, Eq. (8.25) states that we may find the minimax test by finding the Bayes’ test for the least favorable P(H,), that is, the P(H,) which maximizes C[P(H)]. 

## Solved Problems 

## HYPOTHESIS TESTING 

- 8.1. Suppose a manufacturer of memory chips observes that the probability of chip failure is p = 0.05. A new procedure is introduced to improve the design of chips. To test this new procedure, 200 chips could be produced using this new procedure and tested. Let r.v. X denote the number of these 200 chips that fail. We set the test rule that we would accept the new procedure if X < 5. Let 

Ho: p=0.05 (No change hypothesis) H,: p< 0.05 (Improvement hypothesis) 

## Find the probability ofaType I error. 

If we assume that these tests using the new procedure are independent and have the same probability of failure on each test, then X is a binomial r.v. with parameters (n, p) = (200, p). We make a Type I error if X <5 when in fact p = 0.05. Thus, using Eq. (2.37), we have 

**==> picture [167 x 34] intentionally omitted <==**

Since n is rather large and p is small, these binomial probabilities can be approximated by Poisson probabilities with 4 = np = 200(0.05) = 10 (see Prob. 2.40). Thus, using Eq. (2.100), we obtain 

**==> picture [94 x 22] intentionally omitted <==**

Note that Hy is a simple hypothesis but H, is a composite hypothesis. 

- 8.2. Consider again the memory chip manufacturing problem of Prob. 8.1. Now let 

   - Ho: p= 0.05 (No change hypothesis) H,: p=0.02 (Improvement hypothesis) 

Again our rule is, we would reject the new procedure if X > 5. Find the probability of a Type II error. 

CHAP. 8] 

DECISION THEORY 

269 

Now both hypotheses are simple. We make a Type II error if X > 5 when in fact p = 0.02. Hence, by Eq. (2.37), 

**==> picture [167 x 80] intentionally omitted <==**

Again using the Poisson approximation with 2 = np = 200(0.02) = 4, we obtain 

- 8.3. Let (X,,..., X,) be a random sample ofa normal r.v. X with mean yu and variance 100. Let 

## Hy: p=S50 Hy: b= py (>S0) 

and sample size n = 25. As a decision procedure, we use the rule to reject Ho if X > 52, where x is the value of the sample mean X defined by Eq. (7.27). 

- (a) Find the probability of rejecting Hy: » = S0 as a function of p (> 50). (6) Find the probability of a Type I error a. 

- (c) Find the probability of a Type Il error B (i) when p, = 53 and (ii) when p, = SS. 

- (a) Since the test calls for the rejection of Hy: u = 50 when x > 52, the probability of rejecting Hy is given by 

glu) = P(X > 52; y) (8.27) 

Now, by Eqs. (4.112) and (7.27), we have 

**==> picture [379 x 66] intentionally omitted <==**

The function g(z) is known as the power function of the test, and the value of g(u) at w= ny, g(u,), is called the power at py. 

- (b) Note that the power at » = 50, g(5S0), is the probability of rejecting Hy: # = 50 when Hy is true—that is, a Type I error. Thus, using Table A (Appendix A), we obtain a = P, = 9(50)=1— o( ==")52 — 50 = 1 — O(1) = 0.1587 

- (c) Note that the power at p = py, g(H,), is the probability of rejecting Hy: » = SO when pw = py. Thus, 1 — g(u,) is the probability of accepting Hy when p = p,—-that is, the probability of a Type I] error p. (i) Setting # = pw, = 53 in Eq. (8.28) and using Table A (Appendix A), we obtain B= Py =1 — 9(53) = (===)52 — 53 = O— $)= 1 — (4) = 0.3085 

- (ii) Similarly, for p = yw, = 55 we obtain B= Py, =1 — 9(55) = o( =>")$2 — 55 = O(— 3) = | — &(3) = 0.0668 

- Notice that clearly, the probability ofaType II error depends on the value of y,. 

270 

[CHAP. 8 

## DECISION THEORY 

- 8.4. Consider the binary decision problem of Prob. 8.3. We modify the decision rule such that we reject Hy, ifx >c. 

   - (a) Find the value ofc such that the probability of a Type I error « = 0.05. (b) Find the probability of a Type II error 8 when x, = 55 with the modified decision rule. 

   - (a) Using the result of part (6) in Prob. 8.3, c is selected such that [see Eq. (8.27)] 

a = g(50) = P(X > c; p = 50) = 0.05 

**==> picture [344 x 190] intentionally omitted <==**

**----- Start of picture text -----**<br>
However, when yp = 50, X¥ = N(50; 4), and [see Eq. (8.28)]<br>g(50) X — 50 — 50 — 50<br>= P Ao82 So2 1-90) = 1-o £5)2 «005<br>From Table A (Appendix A), we have (1.645) = 0.95. Thus<br>—— 50 = 1.645 and c = 50 + 2(1.645) = 53.29<br>(b) The power function g(z) with the modified decision rule is<br>g(u) = P(X— > 53.29; p) = P(——*#xX - 53.29 — 53,29 —<br>2 > 2 * J _@ 22a")2<br>Setting » = », = 55 and using Table A (Appendix A), we obtain<br>B= Py = 1 —9(55) = o(22=®53.29 — 55} = 0{—0.855)<br>= 1 — 0(0.855) = 0.1963<br>**----- End of picture text -----**<br>


Comparing with the results of Prob. 8.3, we notice that with the change of the decision rule, @ is reduced from 0.1587 to 0.05, but f is increased from 0.0668 to 0.1963. 

8.5. Redo Prob. 8.4 for the case where the sample size n = 100. 

- (a) With n = 100, we have 

**==> picture [117 x 21] intentionally omitted <==**

As in part (a) of Prob. 8.4, c is selected so that 

**==> picture [228 x 134] intentionally omitted <==**

Since X = N(50; 1), we have 

Thus 

- (b) The power function is 

Setting » = », = 55 and using Table A (Appendix A), we obtain 

B = Py = 1 — 9(55) = (51.645 — 55) = &{ -3.355) ~ 0.0004 

CHAP. 8] 

DECISION THEORY 

271 

Notice that with sample size n = 100, both « and £ have decreased from their respective original values of 0.1587 and 0.0668 when n = 25. 

## DECISION TESTS 

8.6. Ina simple binary communication system, during every T seconds, one of two possible signals So(t) and s,(t) is transmitted. Our two hypotheses are 

Ho: So(t) was transmitted. H,: s,(t) was transmitted. 

## We assume that 

sot}=0 and s\(th=1 O<t<T The communication channel adds noise n(t), which is a zero-mean normal random process with variance |. Let x(t) represent the received signal: 

x(t) = s(t) + n(t) i=0,1 

We observe the received signal x(t) at some instant during each signaling interval. Suppose that we received an observation x = 0.6. 

- (a) Using the maximum likelihood test, determine which signal is transmitted. (b) Find P, and Py. 

- (a) The received signal under each hypothesis can be written as 

Hy: x=n Hy; x=l+n 

Then the pdf ofx under each hypothesis is given by 

f(x| Ho) ==I e™*22/2 af 2m l (x 12/2 f(x|H,)=— =e af 2n 

The likelihood ratio is then given by 

A(x) = f(x} Hy) = ptt 1/2) f(x| Ho) 

By Eq. (8.9), the maximum likelihood test is 

**==> picture [41 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
Hy<br>ef 1/2) 2 1<br>Ho<br>**----- End of picture text -----**<br>


Taking the natural logarithm of the above expression, we get 

**==> picture [100 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
Wy Hy<br>x~320 or x24<br>Ho Ho<br>**----- End of picture text -----**<br>


Since x = 0.6 > 3, we determine that signal s,(t) was transmitted. 

(b) The decision regions are given by Ro = {x: x < 4} =(—%, 9) R, = {x: x > ¥} = (4, 0) 

272 

DECISION THEORY 

[CHAP. 8 

**==> picture [332 x 107] intentionally omitted <==**

- 8.7. In the binary communication system of Prob. 8.6, suppose that P(Hy) = 4 and P(H,) = 4. (a) Using the MAP test, determine which signal is transmitted when x = 0.6. (b) Find P, and Py. 

   - (a) Using the result of Prob. 8.6 and Eq. (8.15), the MAP test is given by 

**==> picture [79 x 23] intentionally omitted <==**

Taking the natural logarithm of[the][above][expression,][we][get] 

**==> picture [167 x 24] intentionally omitted <==**

Since x = 0.6 < 1.193, we determine that signal s(t) was transmitted. 

- (6) The decision regions are given by 

**==> picture [132 x 22] intentionally omitted <==**

Thus, by Eqs. (8./) and (8.2) and using Table A (Appendix A), we obtain 

**==> picture [302 x 88] intentionally omitted <==**

8.8. Derive the Neyman-Pearson test, Eq. (8.17). 

From Eq. (8.16), the objective function is 

J = (1 — B) — Ala — &) = PD, | Hy) — ALP(D, | Ho) — %] (8.29) where 4 is an undetermined Lagrange multiplier which is chosen to satisfy the constraint « = a. Now, we wish to choose the critical region R, to maximize J. Using Eqs. (8./) and (8.2), we have 

**==> picture [283 x 51] intentionally omitted <==**

CHAP. 8] 

DECISION THEORY 

273 

To maximize J by selecting the critical region R,, we select x € R, such that the integrand in Eq. (8.30) is positive. Thus R, is given by 

R, = {x: [f(x] H,) — Af(x| H,)] > 0} 

and the Neyman-Pearson test is given by 

**==> picture [71 x 24] intentionally omitted <==**

and A is determined such that the constraint 

a= P= PD, | Ho) = |RyS(x| Ho) dx = a 

is satisfied. 

- 8.9. Consider the binary communication system of Prob. 8.6 and suppose that we require that « = P, = 0.25. 

   - (a) Using the Neyman-Pearson test, determine which signal is transmitted when x = 0.6. 

   - (b) Find Py. 

   - (a) Using the result of Prob, 8.6 and Eq. (8./7), the Neyman-Pearson test is given by 

Ay e* - 4/2) z A Ho 

Taking the natural logarithm of the above expression, we get 

Hy Hy x-32 INA or x24$4lnd Ho Ho 

The critical region R, is thus 

R, ={x:x>4+4In 4} 

Now we must determine A such that a = P; = P(D,|H») = 0.25. By Eq. (8.1), we have 

P= 1 * - 42/2 1 AIH) = [Strifei dem | /2+inaé / ix=1 (3+ Ina) Thus 1 — O(5 4+ In A) = 0.25 or O(5 + In 4) = 0.75 From Table A (Appendix A), we find that 0(0.674) = 0.75. Thus 

$4 ind =0.6749 A= 1.19 

Then the Neyman-Pearson test is 

**==> picture [36 x 23] intentionally omitted <==**

Since x = 0.6 < 0.674, we determine that signal so(t) was transmitted. 

- (b) By Eq. (8.2), we have 

Py= PDoIn)= |Ro fatty d= ——VJ 2n1 |J,0.674e 2 dx 1 -0.326 =— e772 dy = (0.326) = 0.3722 

- 8.10. Derive Eq. (8.21). 

274 

DECISION THEORY 

[CHAP. 8 

By Eq. (8.19), the Bayes’ risk is 

**==> picture [398 x 255] intentionally omitted <==**

(Cor — Cr)P(H I(x] Hy) > (Cro — Coo)P(Ho)f(x | Ho) 

for all x € R,. That is, we decide to accept H, if 

(Coy — Cr )P(A I(x Hy) > (Cpo — Coo)P(Ho)f(x] Ho) ratio, we obtain A(x) = J (x|H,) > (C19 ~ Coo)P(H[o)] J (x| Ho) wo (Cor ~ C11) P(A) 

In terms of the likelihood ratio, we obtain 

which is Eq. (8.22). 

8.11. Consider a binary decision problem with the following conditional pdf’s: 

f(x| Ho) = yeh" f(x|H,) = e77 

The Bayes’ costs are given by 

- Coo = Cy, = 9 Co. = 2 Cryo =! 

- (a) Determine the Bayes’ test if P(H) = 3 and the associated Bayes’ risk. (b) Repeat (a) with P(H,) = 4. 

- (a) The likelihood ratio is 

**==> picture [380 x 67] intentionally omitted <==**

CHAP. 8] 

DECISION THEORY 

275 

Taking the natural logarithm of both sides of the last expression yields 

**==> picture [80 x 23] intentionally omitted <==**

Thus, the decision regions are given by 

**==> picture [328 x 67] intentionally omitted <==**

and by Eq. (8.19), the Bayes’ risk is 

C = P(D,| Ho)P(Ho) + 2P(Do| H,)P(H,) = (0.5%) + 2(0.25\4) = 0.5 

- (b) The Bayes’ test is 

**==> picture [284 x 192] intentionally omitted <==**

- 8.12. Consider the binary decision problem of Prob. 8.11 with the same Bayes’ costs. Determine the minimax test. 

From Eq. (8.33), the likelihood ratio is 

**==> picture [397 x 143] intentionally omitted <==**

In terms of P(H,), the Bayes’ test [Eq. (8.2)] becomes 

Taking the natura] logarithm of both sides of the last expression yields 

276 

DECISION THEORY 

[CHAP. 8 

**==> picture [398 x 95] intentionally omitted <==**

From the definition of 6 [Eq. (8.34)], we have 

**==> picture [302 x 66] intentionally omitted <==**

**==> picture [118 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
C*(P(H,)]= = 28P(H,) — 9P*(Ho)©<br>SCT = PG)<br>**----- End of picture text -----**<br>


Now the value of P(H,) which maximizes C* can be obtained by setting dC*[P(H)]/dP(H,) equal to zero and solving for P(H). The result yields P(H,) = %. Substituting this value into Eq. (8.34), we obtain the following minimax test: 

**==> picture [116 x 23] intentionally omitted <==**

- 8.13. Suppose that we have n observations X;, i= 1, ..., n, of radar signals, and X; are normal iid r.v.’s under each hypothesis. Under Hy, X; have mean py and variance a”, while under H,, X; have mean p, and variance a7, and 44, > uo. Determine the maximum likelihood test. 

By Eq. (2.52) for each X,;, we have 

**==> picture [227 x 230] intentionally omitted <==**

Since the X; are independent, we have 

With 4, — uy > 0, the likelihood ratio is then given by 

Hence, the maximum likelihood test is given by 

CHAP. 8] 

DECISION THEORY 

277 

Taking the natural logarithm of both sides of the above expression yields 

or 

**==> picture [253 x 52] intentionally omitted <==**

Equation (8.36) indicates that the statistic 

**==> picture [26 x 21] intentionally omitted <==**

provides enough information about the observations to enable us to make a decision. Thus, it is called the sufficient statistic for the maximum likelihood test. 

- 8.14. Consider the same observations X;, i = 1,..., n, of radar signals as in Prob. 8.13, but now, under Hy, X; have zero mean and variance o,”, while under H,, X; have zero mean and variance ¢,?, and a,” > ¢?. Determine the maximum likelihood test. 

In a similar manner as in Prob. 8.13, we obtain 

**==> picture [397 x 225] intentionally omitted <==**

is the sufficient statistic for the maximum likelihood test. 

- 8.15. In the binary communication system of Prob. 8.6, suppose that we have n independent observations X; = X(t), i= 1,...,n,whereOQ<t, <-+:-<t,< T. 

   - (a) Determine the maximum likelihood test. (b) Find P, and Py for n = 5 and n = 10. 

   - (a) Setting zo = 0 and p, = | in Eq. (8.36), the maximum likelihood test is 

12 Ay Ni=1 Ho 

278 

DECISION THEORY 

[CHAP. 8 

## (b) Let 

**==> picture [45 x 21] intentionally omitted <==**

**==> picture [380 x 147] intentionally omitted <==**

Note that P; = P;,. Using Table A {Appendix A), we have 

**==> picture [176 x 24] intentionally omitted <==**

- 8.16. In the binary communication system of Prob. 8.6, suppose that s(t) and s,(t) are arbitrary signals and that n observations of the received signal x(t) are made. Let n samples of so(t) and s,(t) be represented, respectively, by 

   - So = [Sor So2s++++ Sond” and $1 = [813 S250 Sind” 

where T denotes “transpose of.” Determine the MAP test. For each X,, we can write 

**==> picture [140 x 52] intentionally omitted <==**

Since the noise components are independent, we have 

**==> picture [399 x 198] intentionally omitted <==**

CHAP. 8} 

DECISION THEORY 

279 

## Supplementary Problems 

8.17. Let (X,,..., X,) be a random sample of a Bernoulli r.v. X with pmf f(x; p) = p(1—p)i* p(1—p)i* x where it is known that 0 < p < 4. Let 

f(x; p) = p(1—p)i* p(1—p)i* x =O 1 

Hy: p=4 . Hy: p=p, (<4) 

and n = 20. As a decision test, we use the rule to reject Ho if )"_, x; < 6. 

- (a) Find the power function g(p) of the test. 

- (6) Find the probability ofa Type | error a. 

(c) Find the probability ofaType I error £ (i) when p, = 4 and (ii) when p, = zy. 

Ans. (a) gp)=©°k=0©° 

(a) ° 20 k 20-k gp)=©°k=0©° {| JpXl —p) O<ps<i (b) « =0.0577; (c) (i) B = 0.2142, (ii) B = 0.0024 

- 8.18. Let (X,,..., X,) be a random sample of a normal r.v. X with mean yp and variance 36. Let 

Hy: p=50 Hi: p=55 

As a decision test, we use the rule to accept Hy if x < 53, where X is the value of the sample mean. 

(a) Find the expression for the critical region R,. 

- (b) Find « and f for n = 16. 

] n Ans. (a) Ry = {(x,,...,Xx); ¥ = 53} whereX =- )° x; Ny=i 

- (b) «= 0.0228, 8 = 0.0913 

8.19. Let (X,,..., X,) be a random sample ofa normal r.v. X with mean yp and variance L00, Let 

Hy: p= 50 Hy: p=55 

As a decision test, we use the rule that we reject Hy ifX > c. Find the value of c and sample size n such that a = 0.025 and f = 0.05. 

Ans. c= 52.718,n = 52 

- 8.20. Let X be a normal r.v. with zero mean and variance o?. Let 

Hy: a =1 H,: o7=4 

Determine the maximum likelihood test. 

Ay Ans. |x| 2 1.36 Ho 

- 8.21. Consider the binary decision problem of Prob. 8.20. Let P(H,) = 4 and P(H,) = 4. Determine the MAP test. 

Ay Ans. |x| 2 1.923 Ho 

280 

DECISION THEORY 

[CHAP. 8 

- 8.22. Consider the binary communication system of Prob. 8.6. 

   - (a) Construct a Neyman-Pearson test for the case where « = 0.1. 

   - (b) Find £. 

Ay 

   - Ans. (a) |x| 2 1.282; (6) B=06111 Ho 

- 8.23. Consider the binary decision problem of Prob. 8.11. Determine the Bayes’ test if P(H) = 0.25 and the Bayes’ costs are 

Coo = Ci, = 0 Co. =1 Cy= 2 Ay Ans, |x| $ 1.10 Ho 

## Queueing Theory 

## 9.1 INTRODUCTION 

Queueing theory deals with the study of queues (waiting lines). Queues abound in practical situations. The earliest use of queueing theory was in the design of a telephone system. Applications of queueing theory are found in fields as seemingly diverse as traffic control, hospital management, and time-shared computer system design. In this chapter, we present an elementary queueing theory. 

## 9.2 QUEUEING SYSTEMS 

## A. Description: 

A simple queueing system is shown in Fig. 9-1. Customers arrive randomly at an average rate of A,- Upon arrival, they are served without delay if there are available servers; otherwise, they are made to wait in the queue until it is their turn to be served. Once served, they are assumed to leave the system. We will be interested in determining such quantities as the average number of customers in the system, the average time a customer spends in the system, the average time spent waiting in the queue, etc. 

**==> picture [175 x 10] intentionally omitted <==**

**----- Start of picture text -----**<br>
Arrivals Departures<br>**----- End of picture text -----**<br>


Fig. 9-1 A simple queueing system. 

The description of any queueing system requires the specification of three parts: 

1. The arrival process 

2. The service mechanism, such as the number of servers and service-time distribution 

3. The queue discipline (for example, first-come, first-served) 

## B. Classification: 

The notation A/B/s/K is used to classify a queueing system, where A specifies the type of arrival process, B denotes the service-time distribution, s specifies the number of servers, and K denotes the capacity of the system, that is, the maximum number of customers that can be accommodated. If K is not specified, it is assumed that the capacity of the system is unlimited. For example, an M/M/2 queueing system (M stands for Markov) is one with Poisson arrivals (or exponential interarrival time distribution), exponential service-time distribution, and 2 servers. An M/G/! queueing system has Poisson arrivals, general service-time distribution, and a single server. A special case is the M/D/1 queueing system, where D stands for constant (deterministic) service time. Examples of queueing systems with limited capacity are telephone systems with limited trunks, hospital emergency rooms with limited beds, and airline terminals with limited space in which to park aircraft for loading and unloading. In each case, customers who arrive when the system is saturated are denied entrance and are lost. 

## C. Useful Formulas 

Some basic quantities of queueing systems are 

281 

282 

QUEUEING THEORY 

[CHAP. 9 

- L: the average number of customers in the system 

- L,: the average number of customers waiting in the queue 

- L,: the average number of customers in service 

- W: the average amount of time that a customer spends in the system 

- W,: the average amount of time that a customer spends waiting in the queue W,: the average amount of time that a customer spends in service 

Many useful relationships between the above and other quantities of interest can be obtained by using the following basic cost identity: 

Assume that entering customers are required to pay an entrance fee (according to some rule) to the system. Then we have 

Average rate at which the system earns = A, x average amount an entering customer (9.1) 

pays where A, is the average arrival rate of entering customers 

**==> picture [55 x 24] intentionally omitted <==**

**----- Start of picture text -----**<br>
A, = lim.  XW)X(t<br>{72<br>**----- End of picture text -----**<br>


and X(t) denotes the number of customer arrivals by time t. 

If we assume that each customer pays $1 per unit time while in the system, Eq. (9.1) yields 

- L=i,W (9.2) 

Equation (9.2) is sometimes known as Little's formula. Similarly, if we assume that each customer pays $1 per unit time while in the queue, Eq. (9./) yields 

L,=4.W, (9.3) 

If we assume that each customer pays $1 per unit time while in service, Eq. (9.1) yields 

L, = 1,W, (9.4) 

Note that Eqs. (9.2) to (9.4) are valid for almost all queueing systems, regardless of the arrival process, the number of servers, or queueing discipline. 

## 9.3. BIRTH-DEATH PROCESS 

We say that the queueing system is in state S, if there are n customers in the system, including those being served. Let M(t) be the Markov process that takes on the value n when the queueing system is in state S, with the following assumptions: 

1. If the system is in state S,, it can make transitions only to S,_, or S,,,, 1 > 1; that is, either a customer completes service and leaves the system or, while the present customer is still being serviced, another customer arrives at the system; from So, the next state can only be S,. 

2. If the system is in state S, at time t, the probability of a transition to S,., in the time interval (t,t + At) is a, At. We refer to a, as the arrival parameter (or the birth parameter). 

3. If the system is in state S, at time t, the probability of a transition to S,_, in the time interval (t, 2 + At)is d, At. We refer to d, as the departure parameter (or the death parameter). 

The process N(t) is sometimes referred to as the birth-death process. 

   - Let p,(t) be the probability that the queueing system is in state S, at time ¢; that is, 

P(t) = P{N(t) = n} (9.5) 

- Then we have the following fundamental recursive equations for N(t) (Prob. 9.2): 

D,At) = (a, + d,,)P,{t) + @y-1Py- i(d) + dy + 1Pn+ i(t) ne 1 , (9.6) Polt) = — (do + do)polt) + 41p,(t) 

CHAP. 9] 

QUEUEING THEORY 

283 

Assume that in the steady state we have 

**==> picture [416 x 51] intentionally omitted <==**

and for the special case with dy = 0, 

**==> picture [235 x 10] intentionally omitted <==**

Equations (9.8) and (9.9) are also known as the steady-state equilibrium equations. The state transition diagram for the birth-death process is shown in Fig. 9-2. 

**==> picture [222 x 41] intentionally omitted <==**

**----- Start of picture text -----**<br>
cr) a, a, 4,<br>a, a, dy, a,<br>**----- End of picture text -----**<br>


Fig. 9-2. State transition diagram for the birth-death process. 

Solving Eqs. (9.8) and (9.9) in terms of po, we obtain 

**==> picture [416 x 151] intentionally omitted <==**

**----- Start of picture text -----**<br>
bale)<br>Pr=>1 d, P ie)<br>P2= dd.Ug a  Po<br>te? (9.10)<br>—<br>Pr 494, 7° Gy-]<br>d,d, Lae d, Po<br>where py can be determined from the fact that<br>Py< pp= ( 1+—244d, , 40%d,d,Bop° =1 (9.11)<br>provided that the summation in parentheses converges to a finite value.<br>**----- End of picture text -----**<br>


## 9.4 THE M/M/1 QUEUEING SYSTEM 

In the M/M/1 queueing system, the arrival process is the Poisson process with rate A (the mean arrival rate) and the service time is exponentially distributed with parameter y (the mean service rate). Then the process N(t) describing the state of the M/M/1 queueing system at time ¢ is a birth-death process with the following state independent parameters: 

**==> picture [416 x 86] intentionally omitted <==**

where p = A/u < 1, which implies that the server, on the average, must process the customers faster than their average arrival rate; otherwise the queue length (the number of customers waiting in the queue) tends to infinity. The ratio p = A/u is sometimes referred to as the traffic intensity of the 

284 

QUEUEING THEORY 

(CHAP. 9 

system. The traffic intensity of the system is defined as 

Traffic intensity. = —————_—_—__——.mean service time = ——————mean arrival rate mean interarriva] time mean service rate 

The average number of customers in the system is given by (Prob. 9.4) 

**==> picture [248 x 24] intentionally omitted <==**

Then, setting 2, = 4 in Eqs. (9.2) to (9.4), we obtain (Prob. 9.5) 

**==> picture [260 x 84] intentionally omitted <==**

9.5 THE M/M/s QUEUEING SYSTEM 

In the M/M/s queueing system, the arrival process is the Poisson process with rate J and each of the s servers has an exponential service time with parameter y. In this case, the process M(t) describing the state of the M/M/s queueing system at time t is a birth-death process with the following parameters: 

**==> picture [304 x 25] intentionally omitted <==**

Note that the departure parameter d, is state dependent. Then, from Eqs. (9.10) and (9.11), we obtain (Prob. 9.10) 

**==> picture [280 x 80] intentionally omitted <==**

where p = A/(su) < 1. Note that the ratio p = A/(sy) is the traffic intensity of the M/M/s queueing system. The average number of customers in the system and the average number of customers in the queue are given, respectively, by (Prob. 9.12) 

**==> picture [262 x 130] intentionally omitted <==**

By Eqs. (9.2) and (9.3), the quantities W and W, are given by 

CHAP. 9] 

QUEUEING THEORY 

285 

## 9.66 THE M/M/1/K QUEUEING SYSTEM 

**==> picture [417 x 154] intentionally omitted <==**

Then, from Eqs. (9.10) and (9.11), we obtain (Prob. 9.14) 

where p = A/u. It is important to note that it is no longer necessary that the traffic intensity p = A/p be less than 1. Customers are denied service when the system is in state K. Since the fraction of arrivals that actually enter the system is | — p,, the effective arrival rate is given by 

**==> picture [237 x 11] intentionally omitted <==**

The average number of customers in the system is given by (Prob. 9.15) 

**==> picture [293 x 122] intentionally omitted <==**

Then, setting A, = A, in Eqs. (9.2) to (9.4), we obtain 

9.7 THE M/M/s/K QUEUEING SYSTEM Similarly, the M/M/s/K queueing system can be modeled as a birth-death process with the following parameters: 

**==> picture [317 x 128] intentionally omitted <==**

Then, from Eqs. (9.10) and (9.11), we obtain (Prob. 9.17) 

where p = A/(su). Note that the expression for p, is identical in form to that for the M/M/s system, Eq. (9.21). They differ only in the py term. Again, it is not necessary that p = A/(s) be less than 1. The 

286 

QUEUEING THEORY 

[CHAP. 9 

**==> picture [417 x 164] intentionally omitted <==**

## Solved Problems 

## 9.1. | Deduce the basic cost identity (9.1). 

Let T be a fixed large number. The amount of money earned by the system by time T can be computed by multiplying the average rate at which the system earns by the length of time T. On the other hand, it can also be computed by multiplying the average amount paid by an entering customer by the average number of customers entering by time T, which is equal to A,T, where A, is the average arrival rate of entering customers. Thus, we have 

Average rate at which the system earns x T = average amount paid by an entering customer x (/,T) Dividing both sides by T (and letting T — oo), we obtain Eq. (9.1). 

## 9.2. Derive Eq. (9.6). 

From properties 1 to 3 of the birth-death process N(t), we see that at time t + At, the system can be in state S, in three ways: 

1. By being in state S, at time ¢ and no transition occurring in the time interval (t, t + Art). This happens with probability (1 —a,At)(1—d,At)+1-—(a,+d,) At [by neglecting the second-order effect a, d,(At)?}. 

2. By being in state S,_, at time ¢ and a transition to S, occurring in the time interval (t, t + At). This happens with probability a,_, At. 

3. By being in state $,,, at time ¢ and a transition to S, occurring in the time interval (t, ¢ + At). This happens with probability d,, , At. 

## Let 

p{t) = PLN(t) = i] 

## Then, using the Markov property of N(t), we obtain 

pat + At) = [1 — (a, + d,) At}p,(t) + a,-1 At pr-s() + y+) At Pa i(t) on BI pot + At) = [1 — (ag + do) At}po(t) + ad, At p,(t) 

CHAP. 9] 

QUEUEING THEORY 

287 

## Rearranging the above relations 

**==> picture [273 x 45] intentionally omitted <==**

Letting Ar > 0, we obtain 

Pit) = — (Aq + 4,)Pa(t) + On -1Pp-() + dye Pro ilt) nel Pol!) = — (ao + do)polt) + 41 pi l(t) 

## 9.3. Derive Eqs. (9.13) and (9.14). 

Setting a, = A,d) = 0, and d, = yin Eq. (9.10), we get 

**==> picture [75 x 85] intentionally omitted <==**

where py is determined by equating 

from which we obtain 

**==> picture [162 x 93] intentionally omitted <==**

9.4. Derive Eq. (9.1/5). 

Since p, is the steady-state probability that the system contains exactly n customers, using Eq. (9.14), the average number of customers in the M/M/I queueing system is given by 

**==> picture [381 x 175] intentionally omitted <==**

where p = A/p < 1. Using the algebraic identity 

we obtain 

9.5. Derive Eqs. (9.16) to (9.18). 

288 

(CHAP. 9 

## QUEUEING THEORY 

which is Eq. (9.16). Next, by definition, 

**==> picture [224 x 11] intentionally omitted <==**

**----- Start of picture text -----**<br>
W,=W-W, (9.43)<br>**----- End of picture text -----**<br>


where W, = 1/p, that is, the average service time. Thus, 

**==> picture [141 x 66] intentionally omitted <==**

**----- Start of picture text -----**<br>
W, =—~!  ~-=——_I A = _P<br>w-A pb wBH-A) BO — [p)]<br>(9.3),<br>Az 2<br>L, = AW, = ——— = a<br>wu—A) 1—p<br>**----- End of picture text -----**<br>


which is Eq. (9.17). Finally, by Eq. (9.3), 

which is Eq. (9.18). 

9.6. Let W, denote the amount of time an arbitrary customer spends in the M/M/1 queueing system. Find the distribution of W,. 

We have 

P{W, <a} = ¥ P{W, <a|n in the system when the customer arrives} n=0 

x P{n in the system when the customer arrives} (9.44) 

where n is the number of customers in the system. Now consider the amount of time W, that this customer will spend in the system when there are already n customers when he or she arrives. When n = 0, then W, = Wy), that is, the service time. When n > 1, there will be one customer in service and n — 1 customers waiting in line ahead of this customer's arrival, The customer in service might have been in service for some time, but because of the memoryless property of the exponential distribution of the service time, it follows that (see Prob. 2.57) the arriving customer would have to wait an exponential amount of time with parameter for this customer to complete service. In addition, the customer also would have to wait an exponential amount of time for each of the other n — | customers in line. Thus, adding his or her own service time, the amount of time W, that the customer will spend in the system when there are already n customers when he or she arrives is the sum of n + 1 iid exponential r.v.’s with parameter yp. Then by Prob. 4.33, we see that this r.v. is a gamma r.v. with parameters (n + 1, wv). Thus, by Eq. (2.83), P{W, a t ie <a|n in the system when customer arrives} = io pe"™ the system when customer arrives} = io pe"™ system when customer arrives} = io pe"™ when customer arrives} = io pe"™ customer arrives} = io pe"™ arrives} = io pe"™ = io pe"™o pe"™ pe"™ wyn!n! dt 

**==> picture [316 x 61] intentionally omitted <==**

**----- Start of picture text -----**<br>
P{W, a t ie<br> <a|n in the system when customer arrives} = io pe"™ the system when customer arrives} = io pe"™ system when customer arrives} = io pe"™ when customer arrives} = io pe"™ customer arrives} = io pe"™ arrives} = io pe"™ = io pe"™o pe"™ pe"™ wyn!n!<br>From Eq. (9.14),<br>P{n . . A\fA\"<br>in the system when customer arrives} = p, = (: — “\(2)B/\B<br>**----- End of picture text -----**<br>


Hence, by Eq. (9.44), 

**==> picture [236 x 79] intentionally omitted <==**

**----- Start of picture text -----**<br>
a a t a A A na<br>n=0LJo n! B/\B<br>=f‘0 u-a  Ae nzo>a (ayAlMN! Aa ae<br>@<br>. .<br>= [uae0  dt= 1 —e 4% (9.45)<br>**----- End of picture text -----**<br>


Thus, by Eq. (2.79), W, is an exponential r.v. with parameter » — A. Note that from Eq. (2.99), E(W,) = 1f{u — 4), which agrees with Eq. (9.16), since W = E(W,). 

9.7. Customers arrive at a watch repair shop according to a Poisson process at a rate of one per every 10 minutes, and the service time is an exponential r.v. with mean 8 minutes. (a) Find the average number of customers L, the average time a customer spends in the shop W, and the average time a customer spends in waiting for service W,,. 

289 

## CHAP. 9] QUEUEING THEORY 

- (b) Suppose that the arrival rate of the customers increases 10 percent. Find the corresponding changes in L, W, and W,,. 

- (a) The watch repair shop service can be modeled as an M/M/1 queueing system with 2 = 75, u = g. Thus, from Eqs. (9.15), (9.16), and (9.43), we have 

**==> picture [139 x 62] intentionally omitted <==**

**----- Start of picture text -----**<br>
A 1<br>L=—— = wa =4<br>u-A 3 -%5<br>Ww er rel 40 minutesminut<br>u-A 4-7<br>W, = W — W,= 40 — 8 = 32 minutes<br>**----- End of picture text -----**<br>


(b) NowA= 3, p = 4. Then 

**==> picture [139 x 61] intentionally omitted <==**

**----- Start of picture text -----**<br>
A I<br>L=——~ = —_ =8<br>k-A g-5<br>W= 1 I .<br>pa = y-4 = 72 minutes<br>W, = W — W, = 72 — 8 = 64 minutes<br>**----- End of picture text -----**<br>


It can be seen that an increase of 10 percent in the customer arrival rate doubles the average number of customers in the system. The average time a customer spends in queue is also doubled. 

- 9.8. A drive-in banking service is modeled as an M/M/1 queueing system with customer arrival rate of 2 per minute. It is desired to have fewer than 5 customers line up 99 percent of the time. How fast should the service rate be? 

From Eq. (9.14), 

P{5 or more customers in the system} = )'p,= Vi(l—p)p"=p> p=n=5 n=5 i In order to have fewer than 5 customers line up 99 percent of the time, we require that this probability be less than 0.01. Thus, 

from which we obtain 

**==> picture [168 x 65] intentionally omitted <==**

**----- Start of picture text -----**<br>
p= 2 5<br> (7)LB < 0.01<br>5 as 25<br>Y= O01> —— =——001 = 3200 or 2D> 5.024<br>**----- End of picture text -----**<br>


Thus, to meet the requirements, the average service rate must be at least 5.024 customers per minute. 

- 9.9. People arrive at a telephone booth according to a Poisson process at an average rate of 12 per hour, and the average time for each call is an exponential r.v. with mean 2 minutes. 

   - (a) What is the probability that an arriving customer will find the telephone booth occupied? 

   - (b) It is the policy of the telephone company to install additional booths if customers wait an average of 3 or more minutes for the phone. Find the average arrival rate needed to justify a second booth. 

   - (a) The telephone service can be modeled as an M/M/! queueing system with 2= 4, p= 4, and p= Aju = 2. The probability that an arriving customer will find the telephone occupied is P(L > 0), where L is the average number of customers in the system. Thus, from Eq. (9.!3), 

P(L>0)=!1—pp=1—-(l-p)=p =%=04 

290 

QUEUEING THEORY 

(CHAP. 9 

(b) From Eq. (9.17), 

**==> picture [121 x 21] intentionally omitted <==**

from which we obtain A > 0.3 per minute. Thus, the required average arrival rate to justify the second booth is 18 per hour. 

- 9.10. Derive Eqs. (9.20) and (9.21). 

From Eqs. (9.19) and (9.10), we have 

**==> picture [251 x 51] intentionally omitted <==**

Let p = A/(sp). Then Eqs. (9.46) and (9.47) can be rewritten as 

**==> picture [89 x 45] intentionally omitted <==**

which is Eq. (9.21). From Eq. (9.11), po is obtained by equating 

Using the summation formula 

**==> picture [266 x 68] intentionally omitted <==**

we obtain Eq. (9.20); that is, 

**==> picture [204 x 15] intentionally omitted <==**

provided p = A/(sp) < 1. 

- 9.11. Consider an M/M/s queueing system. Find the probability that an arriving customer is forced to join the queue. 

An arriving customer is forced to join the queue when all servers are busy—that is, when the number of customers in the system is equal to or greater than s. Thus, using Eqs. (9.20) and (9.21), we get 

**==> picture [275 x 79] intentionally omitted <==**

Equation (9.49) is sometimes referred to as Erlang's delay (or C) formula and denoted by C(s, A/u). Equation (9.49) is widely used in telephone systems and gives the probability that no trunk (server) is available for an incoming call! (arriving customer) in a systemof s trunks. 

- 9.12. Derive Eqs. (9.22) and (9.23). 

CHAP. 9] 

291 

## QUEUEING THEORY 

Equation (9.21) can be rewritten as 

**==> picture [397 x 432] intentionally omitted <==**

Next, using Eqs. (9.21) and (9.50), the average number of customers in the queue is 

9.13. A corporate computing center has two computers of the same capacity. The jobs arriving at the center are of two types, internal jobs and external jobs. These jobs have Poisson arrival times with rates 18 and 15 per hour, respectively. The service time for a job is an exponential r.v, with mean 3 minutes. 

- (a) Find the average waiting time per job when one computer is used exclusively for internal jobs and the other for external jobs. 

- (b) Find the average waiting time per job when two computers handle both types ofjobs. (a) When the computers are used separately, we treat them as two M/M/1 queueing systems. Let W,, and W,, be the average waiting time per internal job and per external job, respectively. For internal jobs, 

292 

[CHAP. 9 

## QUEUEING THEORY 

A, = $8 = fy and p, = 4. Then, from Eq. (9.16), 

**==> picture [97 x 22] intentionally omitted <==**

For external jobs, 4, = 43 = 4 and yp, = 4, and 

**==> picture [88 x 23] intentionally omitted <==**

- (6b) When two computers handle both types of jobs, we model the computing service as an M/M/2 queueing system with 

**==> picture [186 x 21] intentionally omitted <==**

Now, substituting s = 2 in Eqs. (9.20), (9.22), (9.24), and (9.25), we get 

**==> picture [260 x 137] intentionally omitted <==**

Thus, from Eq. (9.54), the average waiting time per yob when both computers handle both types of[jobs] is given by 

From these results, we see that it is more efficient for both computers to handle both types ofjobs. 

9.14. Derive Eqs. (9.27) and (9.28). 

From Eqs. (9.26) and (9.10), we have 

**==> picture [263 x 67] intentionally omitted <==**

From Eq. (9.11), po is obtained by equating KK 

Using the summation formula 

**==> picture [295 x 85] intentionally omitted <==**

9.15. 

Derive Eq. (9.30). 

CHAP. 9] 

293 

## QUEUEING THEORY 

Using Eqs. (9.28) and (9.51), the average number of customers in the system is given by 

**==> picture [162 x 77] intentionally omitted <==**

9.16. Consider the M/M/1/K queueing system. Show that 

**==> picture [235 x 71] intentionally omitted <==**

In the M/M/1/K queueing system, the average number of customers in the system is 

**==> picture [151 x 26] intentionally omitted <==**

The average number of customers in the queue is 

**==> picture [102 x 24] intentionally omitted <==**

A customer arriving with the queue in state S, has a wait time T, that is the sum of n independent exponential r.v.’s, each with parameter yp. The expected value of this sum is n/u [Eq. (4.108)}]. Thus, the average amount of time that a customer spends waiting in the queue is 

**==> picture [313 x 68] intentionally omitted <==**

Note that Eqs. (9.57) to (9.59) are equivalent to Eqs. (9.37) to (9.33) (Prob. 9.27). 

9.17. Derive Eqs. (9.35) and (9.36). 

As in Prob. 9.10, from Eqs. (9.34) and (9.10), we have 

**==> picture [261 x 52] intentionally omitted <==**

Let p = A/(sz). Then Eqs. (9.60) and (9.61) can be rewritten as 

**==> picture [106 x 45] intentionally omitted <==**

294 

QUEUEING THEORY 

[CHAP. 9 

which is Eq. (9.36). From Eq. (9.11), po is obtained by equating 

**==> picture [202 x 290] intentionally omitted <==**

Using the summation formula (9.56), we obtain 

which is Eq. (9.35). 

9.18. Derive Eq. (9.37). 

Using Eq. (9.36) and (9.51), the average number of customers in the queue is given by 

9.19, Consider an M/M/s/s queueing system. Find the probability that all servers are busy. 

Setting K = s in Eqs. (9.60) and (9.61), we get 

**==> picture [253 x 21] intentionally omitted <==**

and pg is obtained by equating 

**==> picture [253 x 109] intentionally omitted <==**

## Thus 

The probability that all servers are busy is given by 

Note that in an M/M/s/s queueing system, if an arriving customer finds that all servers are busy, the customer will turn away and is lost. In a telephone system with s trunks, p, is the portion of incoming calls which will receive a busy signal. Equation (9.64) is often referred to as Erlang’s loss (or B) formula and is commonly denoted as B(s, 2/p). 

9.20. An air freight terminal has four loading docks on the main concourse. Any aircraft which arrive when all docks are full are diverted to docks on the back concourse. The average aircraft arrival 

CHAP. 9] 

QUEUEING THEORY 

295 

rate is 3 aircraft per hour. The average service time per aircraft is 2 hours on the main concourse and 3 hours on the back concourse. 

- (a) Find the percentage of the arriving aircraft that are diverted to the back concourse. 

- (b) If a holding area which can accommodate up to 8 aircraft is added to the main concourse, find the percentage of the arriving aircraft that are diverted to the back concourse and the expected delay time awaiting service, 

- (a) The service system at the main concourse can be modeled as an M/M/s/s queueing system with s = 4, A=3, w= 4, and d/u = 6. The percentage of the arriving aircraft that are diverted to the back concourse is 

100 x P(all docks on the main concourse are full) 

From Eq. (9.64), P(all docks on the main concourse are full) = p, =in64/4! = Tis54 ~ 0.47 ¥ (6"/n!) n=0 Thus, the percentage of the arriving aircraft that are diverted to the back concourse is about 47 percent. 

- (b) With the addition ofa holding area for 8 aircraft, the service system at the main concourse can now be modeled as an M/M/s/K queueing system with s = 4, K = 12, and p = Asp) = 1.5. Now, from Eqs. (9.35) and (9.36), 

**==> picture [164 x 36] intentionally omitted <==**

**----- Start of picture text -----**<br>
Po — + — {——_ x 0.00024<br>= [eS3 6" +S64 (4i)~15. -1<br>1.51244<br>**----- End of picture text -----**<br>


Thus, about 33.2 percent of[the][arriving][aircraft][will][still][be][diverted][to][the][back][concourse.] Next, from Eq. (9.37), the average number of aircraft in the queue is L, = 0.00024 _ 1569) _ {1 — [1 + (1 — 1.5)8](1.5)8} x 6.0565 a” 4t(l — 1.5)? , wes 

Then, from Eq. (9.40), the expected delay time waiting for service is 

**==> picture [167 x 22] intentionally omitted <==**

Note that when the 2-hour service time is added, the total expected processing time at the main concourse will be 5.022 hours compared to the 3-hour service time at the back concourse. 

## Supplementary Problems 

- 9.21. Customers arrive at the express checkout lane in a supermarket in a Poisson process with a rate of 15 per hour. The time to check out a customer is an exponential r.v. with mean of 2 minutes. 

   - (a) Find the average number of customers present. 

   - (b) What is the expected idle delay time experienced by a customer? (c) What is the expected time for a customer to clear a system? Ans. (a) 1; (b) 2 min; (c) 4 min 

- 9.22. Consider an M/M/1 queueing system. Find the probability of finding at least k customers in the system. Ans. p* = (a/p)*. 

296 

QUEUEING THEORY 

[CHAP. 9 

- 9.23. Ina university computer center, 80 jobs an hour are submitted on the average. Assuming that the computer service is modeled as an M/M/1 queueing system, what should the service rate be if the average turnaround time (time at submission to time of getting job back) is to be less than 10 minutes? Ans. 1.43 jobs per minute 

- 9.24. The capacity of a communication line is 2000 bits per second. The line is used to transmit 8-bit characters, and the total volume of expected calls for transmission from many devices to be sent on the line is 12,000 characters per minute. Find (a) the traffic intensity, (b) the average number of characters waiting to be transmitted, and (c) the average transmission (including queueing delay) time per character. Ans. (a) 0.8; (b) 3.2; (c) 20ms 

- 9.25. A bank counter is currently served by two tellers. Customers entering the bank join a single queue and go to the next available teller when they reach the head of the line. On the average, the service time for a customer is 3 minutes, and 15 customers enter the bank per hour. Assuming that the arrivals process is Poisson and the service time is an exponential r.v., find the probability that a customer entering the bank will have to wait for service. Ans. 0.205 

- 9.26. A post office has three clerks serving at the counter. Customers arrive on the average at the rate of 30 per hour, and arriving customers are asked to form a single queue. The average service time for each customer is 3 minutes. Assuming that the arrivals process is Poisson and the service time is an exponential r.v., find (a) the probability that all the clerks will be busy, (b) the average number of customers in the queue, and (c) the average length of time customers have to spend in the post office. Ans. (a) 0.237; (b) 0.237; (c) 3.947 min 

- 9.27. Show that Eqs. (9.57) to (9.59) and Eqs. (9.31) to (9.33) are equivalent. Hint: Use Eq. (9.29), 

- 9.28. Find the average number of customers L in the M/M/I/K queueing system when 4 = yp. Ans. K/2 

- 9.29. A gas station has one diesel fuel pump for trucks only and has room for three trucks (including one at the pump). On the average trucks arrive at the rate of 4 per hour, and each truck takes 10 minutes to service. Assume that the arrivals process is Poisson and the service time is an exponential r.v. (a) What is the average time for a truck from entering to leaving the station? (b) What is the average time for a truck to wait for service? (c) What percentage of[the][truck][traffic][is][being][turned][away?] Ans. (a) 20.15 min; (b) 10.14 min; (c) 12.3 percent 

- 9.30. Consider the air freight terminal service of Prob. 9.20. How many additional docks are needed so that at least 80 percent of the arriving aircraft can be served in the main concourse with the addition of holding area? 

Ans. 4 

## Normal Distribution 

**==> picture [320 x 167] intentionally omitted <==**

**----- Start of picture text -----**<br>
O(z) = —=1 7 e272ay dé<br>a/ 2 Jo<br>@(—z) = 1 — &z)<br>pY 0.4<br>l-@<br>7<br>® (2) 3<br>NY<br>3-200 +I 0 1, 2 3 3 el 0 1. 3<br>~ “w2 So/2<br>(a) (b)<br>**----- End of picture text -----**<br>


Fig. A 

|= <br>0.0|[om <br>0.5000|[on <br>0.5040|[om <br>0.5080|Table A <br> | om <br>0.5120|Table A <br> | om <br>0.5120|NormalDistribution®(z)<br> [om | oo | om <br>0.5160<br>0.5199<br>0.5239|NormalDistribution®(z)<br> [om | oo | om <br>0.5160<br>0.5199<br>0.5239|NormalDistribution®(z)<br> [om | oo | om <br>0.5160<br>0.5199<br>0.5239|[om | ow | om)<br>0.5279<br>0.5319<br>0.5359|[om | ow | om)<br>0.5279<br>0.5319<br>0.5359|[om | ow | om)<br>0.5279<br>0.5319<br>0.5359|
|---|---|---|---|---|---|---|---|---|---|---|---|
|0.1|0.5399|0.5438|0.5478||0.5517|0.5557|0.5596|0.5636|0.5675|0.5714|0.5753|
|0.2|0.5793|0.5832|0.5871||0.5910|0.5948|0.5987|0.6026|0.6064|0.6103|0.6141|
|0.3|0.6179|0.6217|0.6255||0.6293|0.6331|0.6368|0.6406|0.6443|0.6480|0.6517|
|0.4|0.6554|0.6591|0.6628||0.6664|0.6700|0.6736|0.6772|0.6808|0.6844|0.6879|
|0.5|0.6915|0.6950|0.6985||0.7019|0.7054|0.7088|0.7123|0.7157|0.7190|0.7224|
|0.6|0.7257|0.7291|0.7324||0.7357|0.7389|0.7422|0.7454|0.7486|0.7517|0.7549|
|0.7|0.7580|0.7611|0.7642||0.7673|0.7703|0.7734|0.7764|0.7794|0.7823|0.7852|
|0.8|0.7881|0.7910|0.7939||0.7967|0.7995|0.8023|0.8051|0.8078|0.8106|0.8133|
|0.9|0.8159|0.8186|0.8212||0.8238|0.8364|0.8289|0.8315|0.8340|0.8365|0.8389|
|1.0|0.8413|0.8438|0.8461||0.8485|0.8508|0.8531|0.8554|0.8577|0.8599|0.8621|
|11|0.8643|0.8665|0.8686||0.8708|0.8729|0.8749|0.8770|0.8790|0.8810|0.8830|
|1.2|0.8849|0.8869|0.8888||0.8907|0.8925|0.8944|0.8962|0.8980|0.8997|0.9015|
|1.3|0.9032|0.9049|0.9066||0.9082|0.9099|0.9115|0.9131|0.9147|0.9162|0.9177|
|1.4|0.9192|0.9207|0.9222||0.9236|0.9251|0.9265|0.9279|0.9292|0.9306|0.9319|
|1.5|0.9332|0.9345|0.9357||0.9370|0.9382|0.9394|0.9406|0.9418|0.9429|0.9441|
|1.6|0.9452|0.9463|0.9474||0.9484|0.9495|0.9505|0.9515|0.9525|0.9535|0.9545|
|1.7|0.9554|0.9564|0.9573||0.9582|0.9591|0.9599|0.9608|0.9616|0.9625|0.9633|
|1.8|0.9641|0.9649|0.9656||0.9664|0.9671|0.9678|0.9686|0.9693|0.9699|0.9706|
|1.9|0.9713|0.9719|0.9726||0.9732|0.9738|0.9744|0.9750|0.9756|0.9761|0.9767|
|2.0|0.9772|0.9778|0.9783||0.9788|0.9793|0.9798|0.9803|0.9808|0.9812|0.9817|
|2.1|0.9821|0.9826|0.9830||0.9834|0.9838|0.9842|0.9846|0.9850|0.9854|0.9857|
|2.2|0.9861|0.9864|0.9868||0.9871|0.9875|0.9878|0.9881|0.9884|0.9887|0.9890|
|2.3|0.9893|0.9896|0.9898||0.9901|0.9904|0.9906|0.9909|0.9911|0.9913|0.9916|
|2.4|0.9918|0.9920|0.9922||0.9925|0.9927|0.9929|0.9931|0.9932|0.9934|0.9936|



297 

298 

TABLE A NORMAL DISTRIBUTION 

[APP. A 

|[om|[om|[on|[om|TableA—Continued<br>[om[om[om[om|TableA—Continued<br>[om[om[om[om|TableA—Continued<br>[om[om[om[om|TableA—Continued<br>[om[om[om[om|TableA—Continued<br>[om[om[om[om|[ow|om|om)|[ow|om|om)|[ow|om|om)|
|---|---|---|---|---|---|---|---|---|---|---|---|
|2.5|0.9938|0.9940|0.9941|0.9943|0.9945||0.9946|0.9948|0.9949|0.9951|0.9952|
|2.6|0.9953|0.9955|0.9956|0.9957|0.9959||0.9960|0.9961|0.9962|0.9963|0.9964|
|2.7|0.9965|0.9966|0.9967|0.9968|0.9969||0.9970|0.9971|0.9972|0.9973|0.9974|
|2.8|0.9974|0.9975|0.9976|0.9977|0.9977||0.9078|0.9979|0.9979|0.9980|0.998!|
|2.9|0.9981|0.9982|0.9982|0.9983|0.9984||0.9984|0.9085|0.9985|0.9986|0.9986|
|3.0|0.9987|0.9987|0.9987|0.9988|0.9988||0.9989|0.9989|0.9989|0.9990|0.9990|
|3.1|0.9990|{ 0.9991|0.9991|0.9991|0.9992|{||0.9992 | 0.9992 | 0.9992 | 0.9993 | 0.9993|||||
|3.2|0.9993|0.9993|0.9994|0.9994|0.9994||0.9994|0.9994|0.9995|0.9995|0.9995|
|3.3|0.9995|0.9995|0.9996|0.9996|0.9996||0.9996|0.9996|0.9996|0.9996|0.9997|
|3.4|0.9997|0.9997|0.9997|0.9997|0.9997||0.9997|0.9997|0.9997|0.9998|0.9998|
|3.5|0.9998|0.9998|0.9998|0.9998|0.9998||0.9998|0.9998|0.9998|0.9998|0.9998|
|3.6|0.9998|0.9999|0.9999|0.9999|0.9999||0.9999|0.9999|0.9999|0.9999|0.9999|



|||The|material|below|refers to Fig.|A.||
|---|---|---|---|---|---|---|---|
|0|0.2||0.1|0.05|0.025|0.01|0.005|
|Ze)2|1.282||1.645|1.960|2.240|2.576|2.807|



## Fourier Transform 

## B11 CONTINUOUS-TIME FOURIER TRANSFORM Definition: 

**==> picture [420 x 432] intentionally omitted <==**

**----- Start of picture text -----**<br>
||||||||||||
|---|---|---|---|---|---|---|---|---|---|---|
|X(@) = ||*|x(the~/!|dt|x(t) =|a1|||[°|X(w)je.|da|
|Se|Table B-1|Properties of|the Continuous-Time Fourier Transform|
|x(t)|X(o)|
|x,(t)|X (a)|
|x(t)|X|(a)|
|Linearity|a,x,(t)|+|a, x2(t)|a,X|,(w)|+|a, X,(w)|
|Time|shifting|x(t|—|tg)|e|140|X(q)|
|Frequency|shifting|elotx(t)|X(@|—|@)|
|Time scaling|x(at)|—_Ja]|X(2)\a|
|Time|reversal|x(—2)|X(-@)|
|Duality|X(t)|21x(—@)|
|Time differentiation|ae|jaX(w)|
|Frequency differentiation|(—jt)x(t)|a|
|Integration|||x(t) dt|mX(0)5(w) + a X()|
|Convolution|X(t)|*|x(t) = {|X4(t)x,(t —|t) dt|X ,(w)X|(a)|
|Multiplication|X4(t)x2(t)|_ X (@)|* X,(@)|
|_/2H {J|[x]|X ,(A)X,(@ — a) da|
|Real|signal|x(t)|=|x(t)|+|x,(t)|X(@)|=|A(@)|+ fB(w)|
|X(—@)|=|X*(o)|
|Even|component|x(t)|Re{X(w)}|=|A(a)|
|Odd|component|X(t)|j|Im{X(@)}|= jB(w)|
|Parseval’s|theorem|||| x(t)|? de =|x {|||X(@)|[|?][ dw]|

**----- End of picture text -----**<br>


299 

300 

FOURIER TRANSFORM 

(APP. B 

Table B-2. Common Continuous-Time Fourier Transform Pairs 

**==> picture [243 x 345] intentionally omitted <==**

**----- Start of picture text -----**<br>
eeee ee<br>1. 6(t) 1<br>2. S(t — to) e ivto<br>3. l 228(w)<br>4. efeot 225(w@ — Wo)<br>5. COS Wot n[d(w — wo) + 5(w + Wo)]<br>6. SIN Wot —jn[d(@ — wy) — dw + &o)]<br>1 t>0 1<br>7 : = 3} —<br>u(t) ‘) <0 md(w) + jo<br>1<br>8. e- “ul t) a>0o ——<br>jJot+a<br>1<br>9 . te —atu(t) a> 0) _(ja + ap<br>10 eal a>0 a<br>: ato?<br>1<br>11. ——_ —alw|<br>eae e<br>12. em a>O0 % 4 -wtj4a<br>a<br>1 |t]<a sin wa<br>13 . = 24a -———<br>Pat) ‘0 |t|>a 0a<br>4. —sinmtat Pl) = ‘0] Jal<alw) >a<br>1 1>0 2<br>15 : sep = 1 t<0 jw<br>16. mw a Qn<br>k=-@Y dt — kT) WM k=>~a@Ka — kao), = -<br>**----- End of picture text -----**<br>


B22 DISCRETE-TIME FOURIER TRANSFORM Definition: 

**==> picture [226 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
X(Q) = y= x(n)e7 .2" x(n) = on1  { [* X(Q)e" dQ,<br>**----- End of picture text -----**<br>


Table B-3_ Properties of the Discrete-Time Fourier Transform 

||x(n)||X(Q)|
|---|---|---|---|
||x,(n)||X(Q)|
||X3(n)||X(Q)|
|Periodicity|x(n)|X(Q + 22) = X(Q)||
|Linearity|a,X,{n) + a,x,(n)|a,|X (Q) + a, X(Q)|
|Timeshifting|x(n—No)||e710X(Q)|



APP. B] 

FOURIER TRANSFORM 

301 

Table B-3—Continued 

**==> picture [414 x 555] intentionally omitted <==**

**----- Start of picture text -----**<br>
Frequency shifting e)%0" x(n) X(Q — Qp)<br>Time reversal x(—h) X(-Q)<br>Frequency differentiation nx(n) j a<br>Accumulation ko=-a> x(k) 1X(0)5(Q) + otaa  X(Q)<br>Convolution x(n) * x,(n)= Yo x4(k)x2(n — k) X (Q)X ,(Q)<br>k=-@<br>Multiplication 1<br>X,(n)x,(n) =via X (Q) @ X,(Q)<br>-i2a |J_.X ,(A)X [(Q] [—] [a)][ dd]<br>Real sequence x(n) = x,(n) + x,(n) X(Q) = A(Q) + JB)<br>X(—Q) = X*(Q)<br>Even component x,(n) Re{ X(Q)} = A(Q)<br>Odd component x,(n) j Im{X(Q)} = jB(Q)<br>Parseval’s theorem n=~YLkoO Ixy)? = an]RJ | x | X(Q)|? dQ<br>Table B-4 Common Discrete-Time Fourier Transform Pairs<br>i<br>i n=0<br>' . d(n) = 1<br>(n) ‘0 n #0<br>2. 5(n — no) e J2n0<br>3. x(n) = 1 276(Q)<br>4. eiMon 2n5(Q -- Qo)<br>5. cos Nyon n[6(Q — Qo) + 6(Q + D))<br>6. sin Qon —jrLdQ — Qo) ~ 6Q + OQ)<br>! n>0 1<br>7 . = — bi ——;<br>u(n) \) n<0 no{Q) + 1—e<br>l<br>8. a’u(n) ja|<1 T-aem<br>1<br>9. (n + l)a"u(n) lal<1 (1 ae<br>10 |n| jal <1 _ t-a@<br>‘ “ 1 — 2a cos Q + a?<br>11. x(n) = 1 [In| SN, sin[Q(NPP, + $)]<br>0 [In] > N, sin(Q/2)<br>12 | ——sin Wn  0<W<n x)= 4)i 0<|Q|<WW<|Q\cn<br>13. yan©  — kNo) Q, YPe] (Q- kM) M=—2<br>kaa k=-2 No<br>**----- End of picture text -----**<br>


## **Index** 

## **A** 

a priori probability, 266 a posteriori probability, 266 Absorbing states, 168 Absorption, 168 probability, 168 Acceptance region, 264 Accessible states, 167 Algebra of sets, 2-5, 12 Alternative hypothesis, 264 Aperiodic states, 168 Arrival parameter, 282 Arrival process, 170, 201 Autocorrelation, 162, 210 Autocovariance, 162 Axioms of probability, 5-6 

## **B** 

Bayes' 

estimator, 249 estimation, 248, 255 rule, 8 test, 267 theorem, 8 Bernoulli distribution, 43 experiment, 33 process, 172 r.v., 43 trials, 33 Best estimator, 249 Biased estimator, 251 Binomial distribution, 44 coefficient, 44 r.v., 44 Birth-death process, 282 Bivariate normal distribution, 88 r.v., 79, 89 Bonferroni's inequality, 17 Boole's inequality, 18 Brownian motion process (see Wiener process) Buffon's needle, 103 

## **C** 

Cauchy criterion, 221 r.v., 77-78, 135 Cauchy-Schwarz inequality, 108 Central limit theorem, 47, 128-129, 155-156 Chapman-Kolomogorov equation, 166 Characteristic function, 127-128, 154 

303 

304                                                                                                                                                                             Index 

Chebyshev inequality, 66 Chi-square (c2) r.v., 146 Complement of set, 2 Complex random process, 161-162, 218 Composite hypothesis, 264 Conditional distribution, 48, 71, 83, 104 expectation, 85, 126 mean, 85, 110 probability, 7, 24 probability density function (pdf), 83 probability mass function (pmf), 83 variance, 85, 110 Confidence coefficient, 258 interval, 258 Consistent estimator, 248 Continuity theorem of probability, 19 Convolution, 137, 214 integral, 214 sum, 214 Correlation, 85 coefficient, 84-85, 107 Counting process, 170 Covariance, 84-85, 107 matrix, 89 Craps, 34 Critical region, 264 Cross-correlation, 211 Cross power spectral density (or spectrum), 212 Cumulative distribution function (cdf), 37 

**D** Decision test, 265, 271 Bayes', 267, 274 likelihood ratio, 266 MAP (maximum a posteriori), 266 maximum-likelihood, 265 minimax (min-max), 267 minimum probablity of error, 267 Neyman-Pearson, 266, 272 Decision theory, 264 De Morgan's laws, 5 Dirac d function, 213 Disjoint sets, 3 Distribution Bernoulli,, 43 binomial, 44 conditional, 48, 71, 83, 104 exponential, 46 first-order, 162 limiting, 169 normal (or gaussian), 47 nth-order, 162 Poisson, 44, 68 

Index                                                                                                                                                                             305 Distribution ( _continued_ ) second-order, 162 stationary, 169 uniform, 45 Distribution function, 37, 39, 49 cumulative (cdf), 37 Domain, 38 **E** Efficient estimator, 247 Ensemble, 161 average, 162 Equally likely events, 7, 20 Ergodic, in the mean, 243 process, 165 Erlang's, delay (or C) formula, 290 loss (or B) formula, 294 Estimates, point, 247 interval, 247 Estimation, 247 Bayes', 255 error, 249 linear, 249 mean square, 249 maximum likelihood, 253 mean square, 249 parameter, 247 Estimator, Bayes' 249 best, 249 biased, 251 consistent, 248 efficient, 247 maximum-likelihood, 248 minimum mean square error, 249 point, 247, 250 unbiased, 247 Events, 2, 9 certain, 3 elementary, 2 equally likely, 7, 20 impossible, 3 independent, 8 mutually exclusive, 6 and exhaustive, 8 null, 3 Expectation, 42, 125 conditional, 85, 126 Expected value (see Mean) Experiment, Bernoulli, 33 random, 1 Exponential, distribution, 46 r.v., 46 

**F** Fourier series, 216, 236 

306                                                                                                                                                                             Index 

Fourier series ( _continued_ ) Perseval's theorem for, 237 Fourier transform, 218, 240, 299 Functions of r.v.'s, 122-124, 129, 136, 144 

## **G** 

Gambler's ruin, 190 Gamma, function, 59 r.v., 59, 145 Gaussian distribution (see Normal distribution) Geometric r.v., 55, 62 

## **H** 

Hypergeometric r.v., 76 Hypothesis alternative, 264 composite, 264 null, 264 simple, 264 Hypothesis testing, 264-275, 268 level of significance, 265 power of, 265 

## **I** 

Impulse response, 214 Independent (statistically) events, 8 increments, 163 process, 163 r.v.'s, 80-81, 83 Interarrival process, 170 Intersection of sets, 2 Interval estimate, 247 

## **J** 

Jacobian, 125 Joint characteristic function, 127 distribution function, 80, 89 moment-generating function, 126 probability density function (pdf), 82 probability mass function (pmf), 82 

## **K** 

Karhunen-Loeve expansion, 217, 231 

## **L** 

Lagrange multiplier, 266 Laplace r.v., 77 Law of large numbers, 128, 155 Level of significance, 265 Likelihood function, 248 ratio, 265 test, 260 

Index                                                                                                                                                                             307 Limiting distribution, 169 Linear mean-square estimation, 249 Linear system, 213, 231 impulse response of, 214 response to random inputs, 213-215, 231 Little's formula, 282 Log-normal r.v., 134 

**M** MAP (maximum a posteriori) test, 266 Marginal distribution function, 81 cumulative distribution function (cdf), 81 probability density function (pdf), 82 probability mass function (pmf), 81 Markov chains, 164 discrete-parameter, 165-169, 185 homogeneous, 165 irreducible, 167 nonhomogeneous, 165 regular, 169 inequality, 66 matrix, 166 process, 164, 183 property, 74, 164 Maximum likelihood estimator, 248 Mean, 42 Mean square continuity, 209 derivative, 209 error, 249 minimum, 250 estimation, 249 linear, 249 integral, 210 periodicity, 216 Median, 76 Memoryless property (see Markov property) Mercer's theorem, 217 Minimax (min-max) test, 267 Minimum probability of error test, 267 Minimum variance estimator, 248 Mixed r.v., 41 Mode, 76 Moment, 42, 84 Moment generating function, 126 Most efficient estimator, 248 Multinomial coefficient, 114 distribution, 88 theorem, 114 trial, 88 Multiple r.v., 79 

308                                                                                                                                                                             Index 

Mutually exclusive events, 3, 6, 9 and exhaustive events, 8 sets, 3 

## **N** 

Negative binomial r.v., 77 Neyman-Pearson test, 266, 272 Normal distribution, 47, 297 bivariate, 88 n-variate, 88 process, 164, 184 r.v., 47 standard, 47 Null event (set), 3 hypothesis, 264 recurrent state, 168 

**O** Orthogonal r.v., 85 Orthogonality principle, 250 Outcomes, 1 

## **P** 

Parameter estimation, 247 Parameter set, 161 Parseval's theorem, 237 Periodic states, 168 Point estimators, 247, 250 Point of occurrence, 169 Poisson, distribution, 44, 68 process, 169-171 r.v., 44 white noise, 230 Positive recurrent states, 168 Posterior probability, 266 Power function, 269 of test, 265 Power spectral density (or spectrum), 210-213, 225 Prior probability, 266 Probability, 1 density function (pdf), 41 mass function (pmf), 41 measure, 5 **Q** Queueing system, 281 theory, 281 

Index                                                                                                                                                                             309 **R** Random experiment, 1 process, 161 complex, 161-162, 218 independent, 163 real, 161 sample, 155, 247 telegraph signal, 228 semi, 227 variable (r.v.), 38 continuous, 41, 76, 82 discrete, 41 function of, 122 mixed, 41 vector, 79, 86 walk, 173 simple, 173, 183, 195 Range, 38 Rayleigh r.v., 59, 143 Real random process, 161 Recurrent states, 167 null, 168 positive, 168 Regression line, 250 Rejection region, 264 Relative frequency, 5 Renewal process, 170 

**S** Sample function, 161 mean, 128, 155 point, 1 space, 1 variance, 262 vector (see Random sample) Sets, 1 algebra of, 2-5, 12 disjoint, 3 intersection of, 2 mutually exclusive, 3 union of, 2 Simple hypothesis, 264 random walk, 173, 183, 195 Standard deviation, 43 normal r.v., 47 State space, 161 States absorbing, 168 accessible, 167 aperiodic, 168 periodic, 168 

310                                                                                                                                                                             Index 

States ( _continued_ ) recurrent, 167 null, 168 positive, 168 transient, 168 Stationary distributions, 169 independent increments, 163 processes, 163 strict sense, 163 wide sense (WSS), 163 transition probability, 165 Statistic, 247 sufficient, 277 Stochastic, continuity, 209 derivative, 209 integral, 210 matrix, (see Markov matrix) periodicity, 216 process, (see Random process) System, linear, 213 linear time invariance (LTI), 213-216 response to random inputs, 213-216 parallel, 33 series, 12 

## **T** 

Threshold value, 266 Time-average, 165 Time autocorrelation function, 165 Total probability, 8 Traffic intensity, 283-284 Transient states, 168 Transition probability, 165 matrix, 165 stationary, 165 Type I error, 264 Type II error, 264 

## **U** 

Unbiased estimator, 247 Uncorrelated r.v.'s, 85 Uniform, distribution, 45 r.v., 45 Union of sets, 2 Unit, impulse function (see Dirac d function) impulse sequence, 213 sample response, 214 sample sequence, 213 Universal set, 1 

## **V** 

Variance, 42 conditional, 85 Vector mean, 89 

Index                                                                                                                                                                             311 

Venn diagram, 3 

## **W** 

Waiting time, 202 White noise, 213, 229 normal (or gaussian), 229 Poisson, 230 Wiener-Khinchin relations, 211 Wiener process, 172, 204 standard, 172 with drift coefficient, 172 

Improve your probability astahiias of good grades with this oullinesA g OVER 30 MILLION SOLD There is no better tool to help you conquer the complexSchaum'sbookUsedandcal asiarandomwithconcepts best-sellingyourprocessestextoookpeclaLbrmeeytof orodability.collegethanor forthiscourseindependent newrandomtitleoutline4 variables,in study,series.- this SchiRelatedMathematicsais Titlesin7Outlin& Statistics. as the will help you acheive @ better understanding of ‘Advanced Calculus subject matter with only a modest investment of hovered Mathemence time. It won't take long to see measurable improvefeeaiid ments in your grades, loo. Beginning Calculus: Designed for students in various disciplines of CE ey engineenna.business.completelythis solvedscienca,effectiveproblemsmathematics,study withtoo! explanationsgivesmanagementyou 405and and Cofegeoewep[pleeealaret] Algebra.eemeies: ard Es standin 150 additional supplementary problems with answers Complex Vanables or hints, These solved problems demonstrate vital Ditterential Equations, 2nd Eu Iheory and techniques, strongly reinforcing the fosrclelyr oben material you learn in class. Elementary Algebra, 2nd Ea. This outstanding course supplement includes chapof (including Arithmetic) ** FunctionsMultiple randomof randomvariablesvariables, expectation. ang FounerGeneral Anabysis.Topatogy * Analysisimit theoremsorrpaentsinesand processing of random, processes Gacenatry,GroupLaplaceTheoryTranstorms2nd Ed. Estimationtneory theory, decision theory, and queuing preaFormulasashi aholand T **a** bles cay Whether used along with your text, as a review guide, ‘Businessand Economics or for self study, his practical and accessible Medes Reutae Agobea resource will yield salid resulls in na time. You can Numerical Analysis, 2nd Ed. relyserieson trustedSchaum's,by collagethe lop-sethngstudents aroundcourse outhnethe world. proteinsteph tihentiza! MeGraw-Hill 7 Set Theory& Related os @staistics, 2nd Ed. $13.95 USA ‘Trigonometry, 2nd Ed. é TS8N 0-07-O20b44-3 Concepts + ‘inckcatrsAtuiat(@) thatnesta Schourr’s toate Bectronic 5z | antherTutor is a0 ét 

$13.95 USA 

