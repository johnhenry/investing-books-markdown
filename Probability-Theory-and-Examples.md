Cambridge Series in Statistical and Probabilistic Mathematics 

Probability Theory and Examples 

Fourth Edition 

7 ao = is. pes, 

CAMBRIDGE 

This page intentionally left blank 

## Probability 

## Theory and Examples 

Fourth Edition 

This book is an introduction to probability theory covering laws of large numbers, central limit theorems, random walks, martingales, Markov chains, ergodic theorems, and Brownian motion. It is a comprehensive treatment concentrating on the results that are the most useful for applications. Its philosophy is that the best way to learn probability is to see it in action, so there are 200 examples and 450 problems. 

Rick Durrett received his Ph.D. in operations research from Stanford University in 1976. After nine years at UCLA and twenty-five at Cornell University, he moved to Duke University in 2010, where he is a professor of mathematics. He is the author of 8 books and more than 170 journal articles on a wide variety of topics, and he has supervised more than 40 Ph.D. students. He is a member of the National Academy of Science and the American Academy of Arts and Sciences and a Fellow of the Institute of Mathematical Statistics. 

CAMBRIDGE SERIES IN STATISTICAL AND PROBABILISTIC MATHEMATICS 

_Editorial Board:_ 

- Z. Ghahramani, _Department of Engineering, University of Cambridge_ 

- R. Gill, _Department of Mathematics, Utrecht University_ 

- F. Kelly, _Statistics Laboratory, University of Cambridge_ 

- B. D. Ripley, _Department of Statistics, University of Oxford_ 

- S. Ross, _Department of Industrial & Systems Engineering, University of Southern California_ 

- M. Stein, _Department of Statistics, University of Chicago_ 

This series of high-quality upper-division textbooks and expository monographs covers all aspects of stochastic applicable mathematics. The topics range from pure and applied statistics to probability theory, operations research, optimization, and mathematical programming. The books contain clear presentations of new developments in the field and also of the state of the art in classical methods. While emphasizing rigorous treatment of theoretical methods, the books also contain applications and discussions of new techniques made possible by advances in computational practice. 

## _Already Published_ 

1. _Bootstrap Methods and Their Application_ , by A. C. Davison and D. V. Hinkley 

2. _Markov Chains_ , by J. Norris 

3. _Asymptotic Statistics_ , by A. W. van der Vaart 

4. _Wavelet Methods for Time Series Analysis_ , by Donald B. Percival and Andrew T. Walden 

5. _Bayesian Methods_ , by Thomas Leonard and John S. J. Hsu 

6. _Empirical Processes in M-Estimation_ , by Sara van de Geer 

7. _Numerical Methods of Statistics_ , by John F. Monahan 

8. _A User’s Guide to Measure Theoretic Probability_ , by David Pollard 

9. _The Estimation and Tracking of Frequency_ , by B. G. Quinn and E. J. Hannan 

10. _Data Analysis and Graphics Using R_ , by John Maindonald and John Braun 

11. _Statistical Models_ , by A. C. Davison 

12. _Semiparametric Regression_ , by D. Ruppert, M. P. Wand, and R. J. Carroll 

13. _Exercise in Probability_ , by Loic Chaumont and Marc Yor 

14. _Statistical Analysis of Stochastic Processes in Time_ , by J. K. Lindsey 

15. _Measure Theory and Filtering_ , by Lakhdar Aggoun and Robert Elliott 

16. _Essentials of Statistical Inference_ , by G. A. Young and R. L. Smith 

17. _Elements of Distribution Theory_ , by Thomas A. Severini 

18. _Statistical Mechanics of Disordered Systems_ , by Anton Bovier 

19. _The Coordinate-Free Approach to Linear Models_ , by Michael J. Wichura 

20. _Random Graph Dynamics_ , by Rick Durrett 

21. _Networks_ , by Peter Whittle 

22. _Saddlepoint Approximations with Applications_ , by Ronald W. Butler 

23. _Applied Asymptotics_ , by A. R. Brazzale, A. C. Davison, and N. Reid 

24. _Random Networks for Communication_ , by Massimo Franceschetti and Ronald Meester 

25. _Design of Comparative Experiments_ , by R. A. Bailey 

26. _Symmetry Studies_ , by Marlos A. G. Viana 

27. _Model Selection and Model Averaging_ , by Gerda Claeskens and Nils Lid Hjort 

28. _Bayesian Nonparametrics_ , by Nils Lid Hjort, Peter M¨uller, and Stephen G. Walker 

29. _From Finite Sample to Asymptotic Methods in Statistics_ , by Pranab K. Sen, Julio M. Singer, and Antonio C. Pedroso de Lima 

30. _Brownian Motion_ , by Peter M¨orters and Yuval Peres 

## Probability 

## Theory and Examples 

## Fourth Edition 

## RICK DURRETT 

_Department of Mathematics, Duke University_ 

## cambridge university press 

Cambridge, New York, Melbourne, Madrid, Cape Town, Singapore, S˜ao Paulo, Delhi, Dubai, Tokyo, Mexico City 

Cambridge University Press 32 Avenue of the Americas, New York, NY 10013-2473, USA 

www.cambridge.org Information on this title: www.cambridge.org/9780521765398 

> ⃝C Rick Durrett 1991, 1995, 2004, 2010 

This publication is in copyright. Subject to statutory exception and to the provisions of relevant collective licensing agreements, no reproduction of any part may take place without the written permission of Cambridge University Press. 

First edition published 1991 by Wadsworth Publishing Second edition published 1995 by Duxbury Press Third edition published 2004 by Duxbury Press Fourth edition published 2010 by Cambridge University Press 

Printed in the United States of America 

_A catalog record for this publication is available from the British Library._ 

_Library of Congress Cataloging in Publication data_ 

Durrett, Richard, 1951– Probability : theory and examples / Rick Durrett. – 4th ed. p. cm. Includes bibliographical references and index. ISBN 978-0-521-76539-8 (hardback) 1. Probabilities. I. Title. QA273.D865 2010 519.2–dc22 2010013387 

ISBN 978-0-521-76539-8 Hardback 

Cambridge University Press has no responsibility for the persistence or accuracy of URLs for external or third-party Internet Web sites referred to in this publication and does not guarantee that any content on such Web sites is, or will remain, accurate or appropriate. 

## Contents 

|_Preface_|_Preface_||_page_ix|
|---|---|---|---|
|1|Measure Theory||1|
||1.1|Probability Spaces|1|
||1.2|Distributions|9|
||1.3|Random Variables|14|
||1.4|Integration|17|
||1.5|Properties of the Integral|23|
||1.6|Expected Value|27|
|||1.6.1<br>Inequalities|27|
|||1.6.2<br>Integration to the Limit|29|
|||1.6.3<br>Computing Expected Values|30|
||1.7|Product Measures, Fubini’s Theorem|36|
|2|Laws of Large Numbers||41|
||2.1|Independence|41|
|||2.1.1<br>Suffcient Conditions for Independence|43|
|||2.1.2<br>Independence, Distribution, and Expectation|45|
|||2.1.3<br>Sums of Independent Random Variables|47|
|||2.1.4<br>Constructing Independent Random Variables|50|
||2.2|Weak Laws of Large Numbers|53|
|||2.2.1<br>_L_2 Weak Laws|53|
|||2.2.2<br>Triangular Arrays|56|
|||2.2.3<br>Truncation|59|
||2.3|Borel-Cantelli Lemmas|64|
||2.4|Strong Law of Large Numbers|73|
||2.5|Convergence of Random Series*|78|
|||2.5.1<br>Rates of Convergence|82|
|||2.5.2<br>Infnite Mean|84|
||2.6|Large Deviations*|86|
|3|Central Limit Theorems||94|
||3.1|The De Moivre-Laplace Theorem|94|
||3.2|Weak Convergence|97|
|||3.2.1<br>Examples|97|
|||3.2.2<br>Theory|100|



v 

vi 

_Contents_ 

||3.3|Characteristic Functions|106|
|---|---|---|---|
|||3.3.1<br>Defnition, Inversion Formula|106|
|||3.3.2<br>Weak Convergence|112|
|||3.3.3<br>Moments and Derivatives|114|
|||3.3.4<br>Polya’s Criterion*|118|
|||3.3.5<br>The Moment Problem*|120|
||3.4|Central Limit Theorems|124|
|||3.4.1<br>i.i.d. Sequences|124|
|||3.4.2<br>Triangular Arrays|129|
|||3.4.3<br>Prime Divisors (Erd¨os-Kac)*|133|
|||3.4.4<br>Rates of Convergence (Berry-Esseen)*|137|
||3.5|Local Limit Theorems*|141|
||3.6|Poisson Convergence|146|
|||3.6.1<br>The Basic Limit Theorem|146|
|||3.6.2<br>Two Examples with Dependence|151|
|||3.6.3<br>Poisson Processes|154|
||3.7|Stable Laws*|158|
||3.8|Infnitely Divisible Distributions*|169|
||3.9|Limit Theorems in R_d_|172|
|4|Random Walks||179|
||4.1|Stopping Times|179|
||4.2|Recurrence|189|
||4.3|Visits to 0, Arcsine Laws*|201|
||4.4|Renewal Theory*|208|
|5|Martingales||221|
||5.1|Conditional Expectation|221|
|||5.1.1<br>Examples|223|
|||5.1.2<br>Properties|226|
|||5.1.3<br>Regular Conditional Probabilities*|230|
||5.2|Martingales, Almost Sure Convergence|232|
||5.3|Examples|239|
|||5.3.1<br>Bounded Increments|239|
|||5.3.2<br>Polya’s Urn Scheme|241|
|||5.3.3<br>Radon-Nikodym Derivatives|242|
|||5.3.4<br>Branching Processes|245|
||5.4|Doob’s Inequality, Convergence in_Lp_|249|
|||5.4.1<br>Square Integrable Martingales*|254|
||5.5|Uniform Integrability, Convergence in_L_1|258|
||5.6|Backwards Martingales|264|
||5.7|Optional Stopping Theorems|269|
|6|Markov Chains||274|
||6.1|Defnitions|274|
||6.2|Examples|277|
||6.3|Extensions of the Markov Property|282|
||6.4|Recurrence and Transience|288|
||6.5|Stationary Measures|296|
||6.6|Asymptotic Behavior|307|



vii 

_Contents_ 

||6.7|Periodicity, Tail_σ_-feld*|314|
|---|---|---|---|
||6.8|General State Space*|318|
|||6.8.1<br>Recurrence and Transience|322|
|||6.8.2<br>Stationary Measures|323|
|||6.8.3<br>Convergence Theorem|324|
|||6.8.4<br>GI/G/1 Queue|325|
|7|Ergodic Theorems||328|
||7.1|Defnitions and Examples|328|
||7.2|Birkhoff’s Ergodic Theorem|333|
||7.3|Recurrence|338|
||7.4|A Subadditive Ergodic Theorem*|342|
||7.5|Applications*|347|
|8|Brownian Motion||353|
||8.1|Defnition and Construction|353|
||8.2|Markov Property, Blumenthal’s 0-1 Law|359|
||8.3|Stopping Times, Strong Markov Property|365|
||8.4|Path Properties|370|
|||8.4.1<br>Zeros of Brownian Motion|370|
|||8.4.2<br>Hitting Times|371|
|||8.4.3<br>L´evy’s Modulus of Continuity|375|
||8.5|Martingales|376|
|||8.5.1<br>Multidimensional Brownian Motion|380|
||8.6|Donsker’s Theorem|382|
||8.7|Empirical Distributions, Brownian Bridge|391|
||8.8|Laws of the Iterated Logarithm*|396|
||Appendix A: Measure Theory Details||401|
||A.1|Carath´eodory’s Extension Theorem|401|
||A.2|Which Sets Are Measurable?|407|
||A.3|Kolmogorov’s Extension Theorem|410|
||A.4|Radon-Nikodym Theorem|412|
||A.5|Differentiating under the Integral|416|
|_References_|||419|
|_Index_|||425|



## Preface 

In 1989 when the first edition of this book was completed, my sons David and Greg were 3 and 1, and the cover picture showed the Dow Jones at 2650. The past 20 years have brought many changes, but the song remains the same. The title of the book indicates that as we develop the theory, we will focus our attention on examples. Hoping that the book would be a useful reference for people who apply probability in their work, we have tried to emphasize the results that are important for applications, and have illustrated their use with roughly 200 examples. Probability is not a spectator sport, so the book contains almost 450 exercises to challenge readers and to deepen their understanding. 

This fourth edition has two major changes (in addition to a new publisher): 

- (i) The book has been converted from TeX to LaTeX. The systematic use of labels should eventually eliminate problems with references to other points in the text. In addition, the picture environment and graphicx package has allowed the figures lost from the third edition to be reintroduced and a number of new ones to be added. 

- (ii) Four sections of the old appendix have been combined with the first three sections of Chapter 1 to make a new first chapter on measure theory, which should allow the book to be used by people who do not have this background without making the text tedious for those who have. 

**Acknowledgments.** I am always grateful to the many people who sent me comments and typos. Helping to correct the first edition were David Aldous, Ken Alexander, Daren Cline, Ted Cox, Robert Dalang, Joe Glover, David Griffeath, Phil Griffin, Joe Horowitz, Olav Kallenberg, Jim Kuelbs, Robin Pemantle, Yuval Peres, Ken Ross, Steve Samuels, Byron Schmuland, Jon Wellner, and Ruth Williams. 

The third edition benefited from input from Manel Baucells, Eric Blair, ZhenQing Chen, Finn Christensen, Ted Cox, Bradford Crain, Winston Crandall, Amir Dembo, Neil Falkner, Changyong Feng, Brighten Godfrey, Boris Granovsky, Jan Hannig, Andrew Hayen, Martin Hildebrand, Kyoungmun Jang, Anatole Joffe, Daniel Kifer, Steve Krone, Greg Lawler, T. Y. Lee, Shlomo Levental, Torgny Lindvall, Arif Mardin, Carl Mueller, Robin Pemantle, Yuval Peres, Mark Pinsky, Ross Pinsky, Boris Pittel, David Pokorny, Vinayak Prabhu, Brett Presnell, Jim Propp, 

ix 

_Preface_ 

x 

Yossi Schwarzfuchs, Rami Shakarchi, Lian Shen, Marc Shivers, Rich Sowers, Bob Strain, Tsachy Weissman, and Hao Zhang. 

New helpers for the fourth edition include John Angus, Phillipe Charmony, Adam Cruz, Ricky Der, Justin Dyer, Piet Groeneboom, Vlad Island, Elena Kosygina, Richard Laugesen, Sungchul Lee, Shlomo Levental, Ping Li, Fredddy L´opez, Lutz Mattner, Piotr Milos, Davey Owen, Brett Presnell, Igal Sason, Alex Smith, Laurent Tournier, Harsha Wabgaonkar, John Walsh, Tsachy Weissman, Neil Wu, Ofer Zeitouni, Martin Zerner, and Andrei Zherebtsov. I apologize to those whose names have been omitted or are new typos. 

**Family update.** David graduated from Ithaca College in May 2009 with a degree in print journalism, and like many of his peers is struggling to find work. Greg has one semester to go at MIT and is applying to graduate schools in computer science. He says he wants to do research in “machine learning,” so perhaps he can write a program to find and correct the typos in my books. 

After 25 years in Ithaca, we moved to Durham in June 2010 and I have taken a position in the math department at Duke. Everyone seems to focus on the fact that we are trading very cold winters for hotter summers and a much longer growing season, but the real attraction is the excellent opportunities for interdisciplinary research in the Research Triangle. 

The more things change, the more they stay the same: inevitably there will be typos in the new version. You can email me at rtd@math.duke.edu 

_Rick Durrett, July 2010_ 

**1** 

## Measure Theory 

In this chapter, we recall some definitions and results from measure theory. Our purpose here is to provide an introduction for readers who have not seen these concepts before and to review that material for those who have. Harder proofs, especially those that do not contribute much to one’s intuition, are hidden away in the Appendix. Readers with a solid background in measure theory can skip Sections 1.4, 1.5, and 1.7, which were previously part of the Appendix. 

## **1.1 Probability Spaces** 

Here and throughout the book, terms being defined are set in **boldface** . We begin with the most basic quantity. A **probability space** is a triple ( _�, F, P_ ) where _�_ is a set of “outcomes,” _F_ is a set of “events,” and _P_ : _F_ → [0 _,_ 1] is a function that assigns probabilities to events. We assume that _F_ is a _σ_ **-field** (or _σ_ **-algebra** ), that is, a (nonempty) collection of subsets of _�_ that satisfy 

(i) if _A_ ∈ _F_ then _A[c]_ ∈ _F_ , and 

(ii) if _Ai_ ∈ _F_ is a countable sequence of sets then ∪ _iAi_ ∈ _F_ . 

Here and in what follows, **countable** means finite or countably infinite. Since ∩ _iAi_ = (∪ _iA[c] i_[)] _[c]_[,][it][follows][that][a] _[σ]_[-field][is][closed][under][countable][intersections.] We omit the last property from the definition to make it easier to check. 

Without _P_ , ( _�, F_ ) is called a **measurable space** , that is, it is a space on which we can put a measure. A **measure** is a nonnegative countably additive set function; that is, a function _µ_ : _F_ → **R** with 

(i) _µ_ ( _A_ ) ≥ _µ_ (∅) = 0 for all _A_ ∈ _F,_ and 

(ii) if _Ai_ ∈ _F_ is a countable sequence of disjoint sets, then 

**==> picture [96 x 25] intentionally omitted <==**

If _µ_ ( _�_ ) = 1, we call _µ_ a **probability measure** . In this book, probability measures are usually denoted by _P_ . 

1 

_Measure Theory_ 

2 

The next result gives some consequences of the definition of a measure that we will need later. In all cases, we assume that the sets we mention are in _F_ . 

**Theorem 1.1.1.** _Let µ be a measure on_ ( _�, F_ ) 

- _(i)_ **Monotonicity.** _If A_ ⊂ _B then µ_ ( _A_ ) ≤ _µ_ ( _B_ ) _._ 

**==> picture [280 x 13] intentionally omitted <==**

- _(iii)_ **Continuity from below.** _If Ai_ ↑ _A (i.e., A_ 1 ⊂ _A_ 2 ⊂ _. . . and_ ∪ _iAi_ = _A) then µ_ ( _Ai_ ) ↑ _µ_ ( _A_ ) _._ 

- _(iv)_ **Continuity from above.** _If Ai_ ↓ _A (i.e., A_ 1 ⊃ _A_ 2 ⊃ _. . . and_ ∩ _iAi_ = _A_ ) _, with µ_ ( _A_ 1) _<_ ∞ _then µ_ ( _Ai_ ) ↓ _µ_ ( _A_ ) _._ 

_Proof._ 

- (i) Let _B_ − _A_ = _B_ ∩ _A[c]_ be the **difference** of the two sets. Using + to denote disjoint union, _B_ = _A_ + ( _B_ − _A_ ) so 

**==> picture [160 x 10] intentionally omitted <==**

- (ii) Let _A_[′] _n_[=] _[ A][n]_[ ∩] _[A]_[,] _[ B]_[1][=] _[ A]_[′] 1[and for] _[ n >]_[ 1,] _[ B][n]_[=] _[ A]_[′] _n_[−∪] _[n] m_[−] =[1] 1[(] _[A] m_[′][)] _[c]_[. Since the] _Bn_ are disjoint and have union _A_ , we have, using (i) of the definition of measure, _Bm_ ⊂ _Am_ , and (i) of this theorem, 

**==> picture [146 x 31] intentionally omitted <==**

- (iii) Let _Bn_ = _An_ − _An_ −1. Then the _Bn_ are disjoint and have ∪[∞] _m_ =1 _[B][m]_[=] _[ A]_[,] ∪ _[n] m_ =1 _[B][m]_[=] _[ A][n]_[ so] 

**==> picture [232 x 32] intentionally omitted <==**

- (iv) _A_ 1 − _An_ ↑ _A_ 1 − _A_ so (iii) implies _µ_ ( _A_ 1 − _An_ ) ↑ _µ_ ( _A_ 1 − _A_ ). Since _A_ 1 ⊃ _B_ , we have _µ_ ( _A_ 1 − _B_ ) = _µ_ ( _A_ 1) − _µ_ ( _B_ ) and it follows that _µ_ ( _An_ ) ↓ _µ_ ( _A_ ). ■ 

The simplest setting, which should be familiar from undergraduate probability, is: 

**Example 1.1.1. Discrete probability spaces.** Let _�_ = a countable set, that is, finite or countably infinite. Let _F_ = the set of all subsets of _�_ . Let 

**==> picture [235 x 25] intentionally omitted <==**

A little thought reveals that this is the most general probability measure on this space. In many cases when _�_ is a finite set, we have _p_ ( _ω_ ) = 1 _/_ | _�_ | where | _�_ | = the number of points in _�_ . 

For a simple concrete example that requires this level of generality, consider the astragali, dice used in ancient Egypt made from the ankle bones of sheep. This die 

_1.1 Probability Spaces_ 

3 

could come to rest on the top side of the bone for four points or on the bottom for three points. The side of the bone was slightly rounded. The die could come to rest on a flat and narrow piece for six points or somewhere on the rest of the side for one point. There is no reason to think that all four outcomes are equally likely, so we need probabilities _p_ 1, _p_ 3, _p_ 4, and _p_ 6 to describe _P_ . 

To prepare for our next definition, we need: 

**Exercise 1.1.1.** (i) If _Fi_ , _i_ ∈ _I_ are _σ_ -fields, then ∩ _i_ ∈ _I Fi_ is. Here _I_ ̸= ∅ is an arbitrary index set (i.e., possibly uncountable). (ii) Use the result in (i) to show that if we are given a set _�_ and a collection _A_ of subsets of _�_ , then there is a smallest _σ_ -field containing _A_ . We will call this the _σ_ **-field generated by** _A_ and denote it by _σ_ ( _A_ ). 

Let **R** _[d]_ be the set of vectors ( _x_ 1 _, . . . xd_ ) of real numbers and _R[d]_ be the **Borel sets,** the smallest _σ_ -field containing the open sets. When _d_ = 1, we drop the superscript. 

**Example 1.1.2. Measures on the real line.** Measures on ( **R** _, R_ ) are defined by giving probability a **Stieltjes measure function** with the following properties: (i) _F_ is nondecreasing. 

(ii) _F_ is right continuous, that is, lim _y_ ↓ _x F_ ( _y_ ) = _F_ ( _x_ ). 

**Theorem 1.1.2.** _Associated with each Stieltjes measure function F there is a unique measure µ on_ ( **R** _, R_ ) _with µ_ ( _a, b_ ]) = _F_ ( _b_ ) − _F_ ( _a_ ) 

**==> picture [236 x 10] intentionally omitted <==**

When _F_ ( _x_ ) = _x_ the resulting measure is called **Lebesgue measure** . 

The proof of Theorem 1.1.2 is a long and winding road, so we will content ourselves with describing the main ideas involved in this section and hide the remaining details in the Appendix in Section A.1. The choice of “closed on the right” in ( _a, b_ ] is dictated by the fact that if _bn_ ↓ _b_ then we have 

**==> picture [81 x 11] intentionally omitted <==**

The next definition will explain the choice of “open on the left.” 

A collection _S_ of sets is said to be a **semialgebra** if (i) it is closed under intersection, that is, _S_ , _T_ ∈ _S_ implies _S_ ∩ _T_ ∈ _S_ , and (ii) if _S_ ∈ _S_ then _S[c]_ is a finite disjoint union of sets in _S_ . An important example of a semialgebra is: 

**Example 1.1.3.** _Sd_ = the empty set plus all sets of the form 

**==> picture [272 x 12] intentionally omitted <==**

The definition in (1.1.1) gives the values of _µ_ on the semialgebra _S_ 1. To go from semialgebra to _σ_ -algebra we use an intermediate step. A collection _A_ of subsets 

_Measure Theory_ 

4 

of _�_ is called an **algebra** (or **field** ) if _A, B_ ∈ _A_ implies _A[c]_ and _A_ ∪ _B_ are in _A_ . Since _A_ ∩ _B_ = ( _A[c]_ ∪ _B[c]_ ) _[c]_ , it follows that _A_ ∩ _B_ ∈ _A_ . Obviously a _σ_ -algebra is an algebra. An example in which the converse is false is: 

**Example 1.1.4.** Let _�_ = **Z** = the integers. _A_ = the collection of _A_ ⊂ **Z** so that _A_ or _A[c]_ is finite is an algebra. 

**Lemma 1.1.3.** _If S is a semialgebra, then S_[¯] = { _finite disjoint unions of sets in S_ } _is an algebra, called the_ **algebra generated by** _S._ 

_Proof._ Suppose _A_ = + _iSi_ and _B_ = + _j Tj_ , where + denotes disjoint union and we assume the index sets are finite. Then _A_ ∩ _B_ = + _i,j Si_ ∩ _Tj_ ∈ _S_[¯] . As for complements, if _A_ = + _iSi_ then _A[c]_ = ∩ _iSi[c]_[.][The][definition][of] _[S]_[implies] _[S] i[c]_[∈] _[S]_[¯][.][We] have shown that _S_[¯] is closed under intersection, so it follows by induction that _A[c]_ ∈ _S_[¯] _._ ■ 

**Example 1.1.5.** Let _�_ = **R** and _S_ = _S_ 1. Then _S_[¯] 1 = the empty set plus all sets of the form 

**==> picture [189 x 14] intentionally omitted <==**

Given a set function _µ_ on _S_ , we can extend it to _S_[¯] by 

**==> picture [110 x 32] intentionally omitted <==**

By a **measure on an algebra** _A_ , we mean a set function _µ_ with 

(i) _µ_ ( _A_ ) ≥ _µ_ (∅) = 0 for all _A_ ∈ _A_ , and 

(ii) if _Ai_ ∈ _A_ are disjoint _and their union is in A_ , then 

**==> picture [109 x 31] intentionally omitted <==**

_µ_ is said to be _σ_ **-finite** if there is a sequence of sets _An_ ∈ _A_ so that _µ_ ( _An_ ) _<_ ∞ and ∪ _nAn_ = _�_ . Letting _A_[′] 1[=] _[ A]_[1][ and for] _[ n]_[ ≥][2,] 

**==> picture [219 x 14] intentionally omitted <==**

we can without loss of generality assume that _An_ ↑ _�_ or the _An_ are disjoint. 

The next result helps us to extend a measure defined on a semialgebra _S_ to the _σ_ -algebra it generates, _σ_ ( _S_ ) 

**Theorem 1.1.4.** _Let S be a semialgebra and let µ defined on S have µ_ (∅) = 0 _. Suppose (i) if S_ ∈ _S is a finite disjoint union of sets Si_ ∈ _S then µ_ ( _S_ ) =[�] _i[µ]_[(] _[S][i]_[)] _[,] and (ii) if Si, S_ ∈ _S with S_ = + _i_ ≥1 _Si then µ_ ( _S_ ) ≤[�] _i_ ≥1 _[µ]_[(] _[S][i]_[)] _[. Then][ µ][ has a unique]_ 

5 

_1.1 Probability Spaces_ 

_extension µ_ ¯ _that is a measure on S_[¯] _the algebra generated by S. If µ_ ¯ _is sigma-finite then there is a unique extension ν that is a measure on σ_ ( _S_ ) _._ 

In (ii) above, and in what follows, _i_ ≥ 1 indicates a countable union, while a plain subscript _i_ or _j_ indicates a finite union. The proof of Theorems 1.1.4 is rather involved, so it is given in Section A.1. To check condition (ii) in the theorem, the following is useful. 

**Lemma 1.1.5.** _Suppose only that (i) holds. (a) If A, Bi_ ∈ _S_[¯] _with A_ = + _[n] i_ =1 _[B][i][then][µ]_[¯][(] _[A]_[)][ =][ �] _i[µ]_[¯][(] _[B][i]_[)] _[.] (b) If A, Bi_ ∈ _S_[¯] _with A_ ⊂∪ _[n] i_ =1 _[B][i][then][µ]_[¯][(] _[A]_[)][ ≤][�] _i[µ]_[¯][(] _[B][i]_[)] _[.]_ 

_Proof._ Observe that it follows from the definition that if _A_ = + _iBi_ is a finite disjoint union of sets in _S_[¯] and _Bi_ = + _j Si,j_ , then 

**==> picture [144 x 26] intentionally omitted <==**

To prove (b), we begin with the case _n_ = 1, _B_ 1 = _B_ . _B_ = _A_ + ( _B_ ∩ _A[c]_ ) and _B_ ∩ _A[c]_ ∈ _S_[¯] , so 

**==> picture [160 x 11] intentionally omitted <==**

**==> picture [274 x 11] intentionally omitted <==**

**==> picture [99 x 10] intentionally omitted <==**

**==> picture [204 x 10] intentionally omitted <==**

so using (a), (b) with _n_ = 1, and (a) again 

**==> picture [286 x 31] intentionally omitted <==**

_Proof of Theorem 1.1.2._ Let _S_ be the semialgebra of half-open intervals ( _a, b_ ] with −∞≤ _a < b_ ≤∞. To define _µ_ on _S_ , we begin by observing that 

**==> picture [249 x 17] intentionally omitted <==**

and _µ_ (( _a, b_ ]) = _F_ ( _b_ ) − _F_ ( _a_ ) makes sense for all −∞≤ _a < b_ ≤∞ since _F_ (∞) _>_ −∞ and _F_ (−∞) _<_ ∞. 

If ( _a, b_ ] = + _[n] i_ =1[(] _[a][i][, b][i]_[] then after relabeling the intervals we must have] _[ a]_[1][=] _[ a]_[,] _bn_ = _b_ , and _ai_ = _bi_ −1 for 2 ≤ _i_ ≤ _n_ , so condition (i) in Theorem 1.1.4 holds. To check (ii), suppose first that −∞ _< a < b <_ ∞, and ( _a, b_ ] ⊂∪ _i_ ≥1( _ai, bi_ ] where (without loss of generality) −∞ _< ai < bi <_ ∞. Pick _δ >_ 0 so that _F_ ( _a_ + _δ_ ) _< F_ ( _a_ ) + _ϵ_ and pick _ηi_ so that 

**==> picture [120 x 12] intentionally omitted <==**

6 

_Measure Theory_ 

The open intervals ( _ai, bi_ + _ηi_ ) cover [ _a_ + _δ, b_ ], so there is a finite subcover ( _αj , βj_ ), 1 ≤ _j_ ≤ _J_ . Since ( _a_ + _δ, b_ ] ⊂∪ _[J] j_ =1[(] _[α][j][, β][j]_[], (b) in Lemma][ 1.1.5][ implies] 

**==> picture [299 x 35] intentionally omitted <==**

So, by the choice of _δ_ and _ηi_ , 

**==> picture [183 x 32] intentionally omitted <==**

and since _ϵ_ is arbitrary, we have proved the result in the case −∞ _< a < b <_ ∞. To remove the last restriction, observe that if ( _a, b_ ] ⊂∪ _i_ ( _ai, bi_ ] and ( _A, B_ ] ⊂ ( _a, b_ ] has −∞ _< A < B <_ ∞, then we have 

**==> picture [163 x 32] intentionally omitted <==**

Since the last result holds for any finite ( _A, B_ ] ⊂ ( _a, b_ ], the desired result follows. ■ 

## _Measures on_ **R[d]** 

Our next goal is to prove a version of Theorem 1.1.2 for **R** _[d]_ . The first step is to introduce the assumptions on the defining function _F_ . By analogy with the case _d_ = 1 it is natural to assume: 

- (i) It is nondecreasing, that is, if _x_ ≤ _y_ (meaning _xi_ ≤ _yi_ for all _i_ ), then _F_ ( _x_ ) ≤ _F_ ( _y_ ) _._ 

- (ii) _F_ is right continuous, that is, lim _y_ ↓ _x F_ ( _y_ ) = _F_ ( _x_ ) (here _y_ ↓ _x_ means each _yi_ ↓ _xi_ ). 

However this time it is not enough. Consider the following _F_ : 

**==> picture [202 x 66] intentionally omitted <==**

See Figure 1.1 for a picture. A little thought shows that 

_µ_ (( _a_ 1 _, b_ 1] × ( _a_ 2 _, b_ 2]) = _µ_ ((−∞ _, b_ 1] × (−∞ _, b_ 2]) − _µ_ ((−∞ _, a_ 1] × (−∞ _, b_ 2]) 

− _µ_ ((−∞ _, b_ 1] × (−∞ _, a_ 2]) + _µ_ ((−∞ _, a_ 1] × (−∞ _, a_ 2]) 

= _F_ ( _b_ 1 _, b_ 2) − _F_ ( _a_ 1 _, b_ 2) − _F_ ( _b_ 1 _, a_ 2) + _F_ ( _a_ 1 _, a_ 2) 

Using this with _a_ 1 = _a_ 2 = 1 − _ϵ_ and _b_ 1 = _b_ 2 = 1 and letting _ϵ_ → 0, we see that _µ_ ({1 _,_ 1}) = 1 − 2 _/_ 3 − 2 _/_ 3 + 0 = −1 _/_ 3 

_1.1 Probability Spaces_ 

7 

**==> picture [121 x 121] intentionally omitted <==**

Figure 1.1. Picture of the counterexample. 

Similar reasoning shows that _µ_ ({1 _,_ 0}) = _µ_ ({0 _,_ 1} = 2 _/_ 3. 

To formulate the third and final condition for _F_ to define a measure, let 

**==> picture [132 x 31] intentionally omitted <==**

where −∞ _< ai < bi <_ ∞. To emphasize that ∞’s are not allowed, we will call _A_ a finite rectangle. Then _V_ = the vertices of the rectangle _A_ . If _v_ ∈ _V_ , let 

**==> picture [119 x 15] intentionally omitted <==**

**==> picture [110 x 25] intentionally omitted <==**

We will let _µ_ ( _A_ ) = _�AF_ , so we must assume 

(iii) _�AF_ ≥ 0 for all rectangles _A_ . 

**Theorem 1.1.6.** _Suppose F_ : **R** _[d]_ → [0 _,_ 1] _satisfies (i)–(iii) given above. Then there is a unique probability measure µ on_ ( **R** _[d] , R[d]_ ) _so that µ_ ( _A_ ) = _�AF for all finite rectangles._ 

**Example 1.1.6.** Suppose _F_ ( _x_ ) =[�] _[d] i_ =1 _[F][i]_[(] _[x]_[),][where][the] _[F][i]_[satisfy][(i)][and][(ii)][of] Theorem 1.1.2. In this case, 

**==> picture [128 x 33] intentionally omitted <==**

When _Fi_ ( _x_ ) = _x_ for all _i_ , the resulting measure is Lebesgue measure on **R** _[d]_ . 

_Proof._ We let _µ_ ( _A_ ) = _�AF_ for all finite rectangles and then use monotonicity to extend the definition to _Sd_ . To check (i) of Theorem 1.1.4, call _A_ = + _kBk_ a **regular subdivision** of _A_ if there are sequences _ai_ = _αi,_ 0 _< αi,_ 1 _. . . < αi,ni_ = _bi_ so that each rectangle _Bk_ has the form 

**==> picture [261 x 11] intentionally omitted <==**

_Measure Theory_ 

8 

Figure 1.2. Conversion of a subdivision to a regular one. 

It is easy to see that for regular subdivisions _λ_ ( _A_ ) =[�] _k[λ]_[(] _[B][k]_[). (First consider the] case in which all the endpoints are finite, and then take limits to get the general case.) To extend this result to a general finite subdivision _A_ = + _j Aj_ , subdivide further to get a regular one see Figure 1.2. 

The proof of (ii) is almost identical to that in Theorem 1.1.2. To make things easier to write and to bring out the analogies with Theorem 1.1.2, we let 

**==> picture [146 x 50] intentionally omitted <==**

for _x, y_ ∈ **R** _[d]_ . Suppose first that −∞ _< a < b <_ ∞, where the inequalities mean that each component is finite, and suppose ( _a, b_ ] ⊂∪ _i_ ≥1( _a[i] , b[i]_ ], where (without loss of generality) −∞ _< a[i] < b[i] <_ ∞. Let 1[¯] = (1 _, . . . ,_ 1), pick _δ >_ 0 so that 

**==> picture [137 x 12] intentionally omitted <==**

and pick _ηi_ so that 

**==> picture [165 x 13] intentionally omitted <==**

The open rectangles ( _a[i] , b[i]_ + _ηi_ 1) cover [[¯] _a_ + _δ_ 1[¯] _, b_ ], so there is a finite subcover ( _α[j] , β[j]_ ), 1 ≤ _j_ ≤ _J_ . Since ( _a_ + _δ_ 1[¯] _, b_ ] ⊂∪ _[J] j_ =1[(] _[α][j][, β][j]_[], (b) in Lemma][ 1.1.5][ implies] 

**==> picture [252 x 35] intentionally omitted <==**

So, by the choice of _δ_ and _ηi_ , 

**==> picture [142 x 32] intentionally omitted <==**

and since _ϵ_ is arbitrary, we have proved the result in the case −∞ _< a < b <_ ∞. The proof can now be completed exactly as before. ■ 

_1.2 Distributions_ 

9 

## _**Exercises**_ 

**1.1.2.** Let _�_ = **R** , _F_ = all subsets so that _A_ or _A[c]_ is countable, _P_ ( _A_ ) = 0 in the first case and = 1 in the second. Show that ( _�, F, P_ ) is a probability space. 

**1.1.3.** Recall the definition of _Sd_ from Example 1.1.3. Show that _σ_ ( _Sd_ ) = _R[d]_ , the Borel subsets of **R** _[d]_ . 

**1.1.4.** A _σ_ -field _F_ is said to be **countably generated** if there is a countable collection _C_ ⊂ _F_ so that _σ_ ( _C_ ) = _F_ . Show that _R[d]_ is countably generated. 

**1.1.5.** (i) Show that if _F_ 1 ⊂ _F_ 2 ⊂ _. . ._ are _σ_ -algebras, then ∪ _iFi_ is an algebra. (ii) Give an example to show that ∪ _iFi_ need not be a _σ_ -algebra. 

**1.1.6.** A set _A_ ⊂{1 _,_ 2 _, . . ._ } is said to have **asymptotic density** _θ_ if 

**==> picture [137 x 15] intentionally omitted <==**

Let _A_ be the collection of sets for which the asymptotic density exists. Is _A_ a _σ_ -algebra? an algebra? 

## **1.2 Distributions** 

Probability spaces become a little more interesting when we define random variables on them. A real-valued function _X_ defined on _�_ is said to be a **random variable** if for every Borel set _B_ ⊂ **R** we have _X_[−][1] ( _B_ ) = { _ω_ : _X_ ( _ω_ ) ∈ _B_ } ∈ _F_ . When we need to emphasize the _σ_ -field, we will say that _X_ is _F_ - **measurable** or write _X_ ∈ _F_ . If _�_ is a discrete probability space (see Example 1.1.1), then any function _X_ : _�_ → **R** is a random variable. A second trivial, but useful, type of example of a random variable is the **indicator function** of a set _A_ ∈ _F_ : 

**==> picture [95 x 34] intentionally omitted <==**

The notation is supposed to remind you that this function is 1 on _A_ . Analysts call this object the characteristic function of _A_ . In probability, that term is used for something quite different. (See Section 3.3.) 

If _X_ is a random variable, then _X_ induces a probability measure on **R** called its **distribution** by setting _µ_ ( _A_ ) = _P_ ( _X_ ∈ _A_ ) for Borel sets _A_ . Using the notation introduced above, the right-hand side can be written as _P_ ( _X_[−][1] ( _A_ )). In words, we pull _A_ ∈ _R_ back to _X_[−][1] ( _A_ ) ∈ _F_ and then take _P_ of that set. 

To check that _µ_ is a probability measure we observe that if the _Ai_ are disjoint, then using the definition of _µ_ ; the fact that _X_ lands in the union if and only if it lands in one of the _Ai_ ; the fact that if the sets _Ai_ ∈ _R_ are disjoint then the events { _X_ ∈ _Ai_ } are disjoint; and the definition of _µ_ again, we have: 

**==> picture [338 x 25] intentionally omitted <==**

_Measure Theory_ 

10 

**==> picture [265 x 62] intentionally omitted <==**

Figure 1.3. Definition of the distribution of _X_ . 

The distribution of a random variable _X_ is usually described by giving its **distribution function** , _F_ ( _x_ ) = _P_ ( _X_ ≤ _x_ ). 

**Theorem 1.2.1.** _Any distribution function F has the following properties:_ 

_(i) F is nondecreasing._ 

_(ii)_ lim _x_ →∞ _F_ ( _x_ ) = 1 _,_ lim _x_ →−∞ _F_ ( _x_ ) = 0 _._ 

_(iii) F is right continuous, that is,_ lim _y_ ↓ _x F_ ( _y_ ) = _F_ ( _x_ ) _._ 

_(iv) If F_ ( _x_ −) = lim _y_ ↑ _x F_ ( _y_ ) _then F_ ( _x_ −) = _P_ ( _X < x_ ) _._ 

_(v) P_ ( _X_ = _x_ ) = _F_ ( _x_ ) − _F_ ( _x_ −) _._ 

_Proof._ To prove (i), note that if _x_ ≤ _y_ then { _X_ ≤ _x_ } ⊂{ _X_ ≤ _y_ }, and then use (i) in Theorem 1.1.1 to conclude that _P_ ( _X_ ≤ _x_ ) ≤ _P_ ( _X_ ≤ _y_ ). 

To prove (ii), we observe that if _x_ ↑∞, then { _X_ ≤ _x_ } ↑ _�_ , while if _x_ ↓−∞, then { _X_ ≤ _x_ } ↓∅, and then use (iii) and (iv) of Theorem 1.1.1. 

To prove (iii), we observe that if _y_ ↓ _x_ , then { _X_ ≤ _y_ } ↓{ _X_ ≤ _x_ }. 

To prove (iv), we observe that if _y_ ↑ _x_ , then { _X_ ≤ _y_ } ↑{ _X < x_ }. 

For (v), note _P_ ( _X_ = _x_ ) = _P_ ( _X_ ≤ _x_ ) − _P_ ( _X < x_ ) and use (iii) and (iv). ■ 

The next result shows that we have found more than enough properties to characterize distribution functions. 

**Theorem 1.2.2.** _If F satisfies (i), (ii), and (iii) in Theroem 1.2.1, then it is the distribution function of some random variable._ 

_Proof._ Let _�_ = (0 _,_ 1), _F_ = the Borel sets, and _P_ = Lebesgue measure. If _ω_ ∈ (0 _,_ 1), let 

**==> picture [121 x 11] intentionally omitted <==**

Once we show that 

(∗) { _ω_ : _X_ ( _ω_ ) ≤ _x_ } = { _ω_ : _ω_ ≤ _F_ ( _x_ )} 

the desired result follows immediately since _P_ ( _ω_ : _ω_ ≤ _F_ ( _x_ )) = _F_ ( _x_ ). (Recall _P_ is Lebesgue measure.) To check ( _⋆_ ), we observe that if _ω_ ≤ _F_ ( _x_ ) then _X_ ( _ω_ ) ≤ _x_ , since _x_ ∈{ _/ y_ : _F_ ( _y_ ) _< ω_ }. On the other hand if _ω > F_ ( _x_ ), then since _F_ is right continuous, there is an _ϵ >_ 0 so that _F_ ( _x_ + _ϵ_ ) _< ω_ and _X_ ( _ω_ ) ≥ _x_ + _ϵ > x._ ■ 

_1.2 Distributions_ 

11 

**==> picture [170 x 73] intentionally omitted <==**

**----- Start of picture text -----**<br>
�<br>y<br>� [���]<br>x<br>F [−][1] ( x ) F [−][1] ( y )<br>**----- End of picture text -----**<br>


Figure 1.4. Picture of the inverse defined in the proof of Theorem 1.2.2. 

Even though _F_ may not be 1-1 and onto, we will call _X_ the inverse of _F_ and denote it by _F_[−][1] . The scheme in the proof of Theorem 1.2.2 is useful in generating random variables on a computer. Standard algorithms generate random variables _U_ with a uniform distribution; then one applies the inverse of the distribution function defined in Theorem 1.2.2 to get a random variable _F_[−][1] ( _U_ ) with distribution function _F_ . 

If _X_ and _Y_ induce the same distribution _µ_ on ( **R** _, R_ ), we say _X_ and _Y_ are **equal in distribution** . In view of Theorem 1.1.2, this holds if and only if _X_ and _Y_ have the same distribution function, that is, _P_ ( _X_ ≤ _x_ ) = _P_ ( _Y_ ≤ _x_ ) for all _x_ . When _X_ and _Y_ have the same distribution, we like to write 

**==> picture [31 x 13] intentionally omitted <==**

but this is too tall to use in text, so for typographical reasons we will also use _X_ = _d Y_ . 

When the distribution function _F_ ( _x_ ) = _P_ ( _X_ ≤ _x_ ) has the form 

**==> picture [227 x 26] intentionally omitted <==**

we say that _X_ has **density function** _f_ . In remembering formulas, it is often useful to think of _f_ ( _x_ ) as being _P_ ( _X_ = _x_ ) although 

**==> picture [161 x 27] intentionally omitted <==**

By popular demand we have ceased our previous practice of writing _P_ ( _X_ = _x_ ) for the density function. Instead we will use things like the lovely and informative _fX_ ( _x_ ). 

We can start with _f_ and use (1.2.1) to define a distribution function _F_ . In order to end up with a distribution function it is necessary and sufficient that _f_ ( _x_ ) ≥ 0 and � _f_ ( _x_ ) _dx_ = 1. Three examples that will be important in what follows are: 

**Example 1.2.1. Uniform distribution on (0,1).** _f_ ( _x_ ) = 1 for _x_ ∈ (0 _,_ 1) and 0 otherwise. Distribution function: 

**==> picture [109 x 47] intentionally omitted <==**

_Measure Theory_ 

12 

**Example 1.2.2. Exponential distribution with rate** _λ_ **.** _f_ ( _x_ ) = _λe_[−] _[λx]_ for _x_ ≥ 0 and 0 otherwise. Distribution function: 

**==> picture [116 x 34] intentionally omitted <==**

## **Example 1.2.3. Standard normal distribution.** 

**==> picture [129 x 13] intentionally omitted <==**

In this case, there is no closed-form expression for _F_ ( _x_ ), but we have the following bounds that are useful for large _x_ : 

**Theorem 1.2.3.** _For x >_ 0 _,_ 

**==> picture [294 x 27] intentionally omitted <==**

_Proof._ Changing variables _y_ = _x_ + _z_ and using exp(− _z_[2] _/_ 2) ≤ 1 gives 

**==> picture [319 x 26] intentionally omitted <==**

For the other direction, we observe 

**==> picture [309 x 27] intentionally omitted <==**

A distribution function on **R** is said to be **absolutely continuous** if it has a density and **singular** if the corresponding measure is singular w.r.t. Lebesgue measure. See Section A.4 for more on these notions. An example of a singular distribution is: 

**Example 1.2.4. Uniform distribution on the Cantor set.** The Cantor set _C_ is defined by removing (1 _/_ 3 _,_ 2 _/_ 3) from [0,1] and then removing the middle third of each interval that remains. We define an associated distribution function by setting _F_ ( _x_ ) = 0 for _x_ ≤ 0, _F_ ( _x_ ) = 1 for _x_ ≥ 1, _F_ ( _x_ ) = 1 _/_ 2 for _x_ ∈ [1 _/_ 3 _,_ 2 _/_ 3], _F_ ( _x_ ) = 1 _/_ 4 for _x_ ∈ [1 _/_ 9 _,_ 2 _/_ 9], _F_ ( _x_ ) = 3 _/_ 4 for _x_ ∈ [7 _/_ 9 _,_ 8 _/_ 9] _, . . ._ There is no _f_ for which (1.2.1) holds because such an _f_ would be equal to 0 on a set of measure 1. From the definition, it is immediate that the corresponding measure has _µ_ ( _C[c]_ ) = 0 _._ 

A probability measure _P_ (or its associated distribution function) is said to be **discrete** if there is a countable set _S_ with _P_ ( _S[c]_ ) = 0. The simplest example of a discrete distribution is 

**Example 1.2.5. Point mass at 0.** _F_ ( _x_ ) = 1 for _x_ ≥ 0, _F_ ( _x_ ) = 0 for _x <_ 0 _._ 

_1.2 Distributions_ 

13 

**==> picture [276 x 92] intentionally omitted <==**

**----- Start of picture text -----**<br>
-<br>-<br>-<br>-<br>-<br>-<br>-<br>-<br>0 1<br>**----- End of picture text -----**<br>


Figure 1.5. Cantor distribution function. 

In Section 1.6, we will see the Bernoulli, Poisson, and geometric distributions. The next example shows that the distribution function associated with a discrete probability measure can be quite wild. 

**Example 1.2.6. Dense discontinuities.** Let _q_ 1, _q_ 2 _, . . ._ be an enumeration of the rationals. Let _αi >_ 0 have[�][∞] _i_ =1 _[α]_[1][=][ 1 and let] 

**==> picture [92 x 32] intentionally omitted <==**

where 1[ _θ,_ ∞)( _x_ ) = 1 if _x_ ∈ [ _θ,_ ∞) = 0 otherwise. 

## _**Exercises**_ 

**1.2.1.** Suppose _X_ and _Y_ are random variables on ( _�, F, P_ ) and let _A_ ∈ _F_ . Show that if we let _Z_ ( _ω_ ) = _X_ ( _ω_ ) for _ω_ ∈ _A_ and _Z_ ( _ω_ ) = _Y_ ( _ω_ ) for _ω_ ∈ _A[c]_ , then _Z_ is a random variable. 

**1.2.2.** Let _χ_ have the standard normal distribution. Use Theorem 1.2.3 to get upper and lower bounds on _P_ ( _χ_ ≥ 4). 

**1.2.3.** Show that a distribution function has at most countably many discontinuities. 

**1.2.4.** Show that if _F_ ( _x_ ) = _P_ ( _X_ ≤ _x_ ) is continuous then _Y_ = _F_ ( _X_ ) has a uniform distribution on (0,1), that is, if _y_ ∈ [0 _,_ 1], _P_ ( _Y_ ≤ _y_ ) = _y._ 

**1.2.5.** Suppose _X_ has continuous density _f_ , _P_ ( _α_ ≤ _X_ ≤ _β_ ) = 1 and _g_ is a function that is strictly increasing and differentiable on ( _α, β_ ). Then _g_ ( _X_ ) has density _f_ ( _g_[−][1] ( _y_ )) _/g_[′] ( _g_[−][1] ( _y_ )) for _y_ ∈ ( _g_ ( _α_ ) _, g_ ( _β_ )) and 0 otherwise. When _g_ ( _x_ ) = _ax_ + _b_ with _a >_ 0, _g_[−][1] ( _y_ ) = ( _y_ − _b_ ) _/a_ , so the answer is (1 _/a_ ) _f_ (( _y_ − _b_ ) _/a_ ). 

**1.2.6.** Suppose _X_ has a normal distribution. Use the previous exercise to compute the density of exp( _X_ ). (The answer is called the **lognormal distribution** .) 

**1.2.7.** (i) Suppose _X_ has density function _f_ . Compute the distribution function of _X_[2] and then differentiate to find its density function. (ii) Work out the answer when _X_ has a standard normal distribution to find the density of the **chi-square distribution** . 

_Measure Theory_ 

14 

## **1.3 Random Variables** 

In this section, we will develop some results that will help us later to prove that quantities we define are random variables, that is, they are measurable. Since most of what we have to say is true for random elements of an arbitrary measurable space ( _S, S_ ) and the proofs are the same (sometimes easier), we will develop our results in that generality. First we need a definition. A function _X_ : _�_ → _S_ is said to be a **measurable map** from ( _�, F_ ) to ( _S, S_ ) if 

**==> picture [209 x 13] intentionally omitted <==**

If ( _S, S_ ) = ( **R** _[d] , R[d]_ ) and _d >_ 1, then _X_ is called a **random vector** . Of course, if _d_ = 1, _X_ is called a **random variable** , or r.v. for short. 

The next result is useful for proving that maps are measurable. 

**Theorem 1.3.1.** _If_ { _ω_ : _X_ ( _ω_ ) ∈ _A_ } ∈ _F for all A_ ∈ _A and A_ **generates** _S (i.e., S is the smallest σ -field that contains A_ ) _, then X is measurable._ 

_Proof._ Writing { _X_ ∈ _B_ } as shorthand for { _ω_ : _X_ ( _ω_ ) ∈ _B_ }, we have 

**==> picture [118 x 30] intentionally omitted <==**

So the class of sets _B_ = { _B_ : { _X_ ∈ _B_ } ∈ _F_ } is a _σ_ -field. Since _B_ ⊃ _A_ and _A_ generates _S_ , _B_ ⊃ _S._ ■ 

It follows from the two equations displayed in the previous proof that if _S_ is a _σ_ -field, then {{ _X_ ∈ _B_ } : _B_ ∈ _S_ } is a _σ_ -field. It is the smallest _σ_ -field on _�_ that makes _X_ a measurable map. It is called the _σ_ **-field generated by** _X_ and denoted _σ_ ( _X_ ) _._ For future reference we note that 

**==> picture [242 x 11] intentionally omitted <==**

**Example 1.3.1.** If ( _S, S_ ) = ( **R** _, R_ ), then possible choices of _A_ in Theorem 1.3.1 are {(−∞ _, x_ ] : _x_ ∈ **R** } or {(−∞ _, x_ ) : _x_ ∈ **Q** } where **Q** = the rationals. 

**Example 1.3.2.** If ( _S, S_ ) = ( **R** _[d] , R[d]_ ), a useful choice of _A_ is 

**==> picture [216 x 11] intentionally omitted <==**

or occasionally the larger collection of open sets. 

**Theorem 1.3.2.** _If X_ : ( _�, F_ ) → ( _S, S_ ) _and f_ : ( _S, S_ ) → ( _T, T_ ) _are measurable maps, then f_ ( _X_ ) _is a measurable map from_ ( _�, F_ ) _to_ ( _T, T_ ) 

_Proof._ Let _B_ ∈ _T_ . { _ω_ : _f_ ( _X_ ( _ω_ )) ∈ _B_ } = { _ω_ : _X_ ( _ω_ ) ∈ _f_[−][1] ( _B_ )} ∈ _F_ , since by assumption _f_[−][1] ( _B_ ) ∈ _S_ . ■ 

15 

_1.3 Random Variables_ 

From Theorem 1.3.2, it follows immediately that if _X_ is a random variable then so is _cX_ for all _c_ ∈ **R** , _X_[2] , sin( _X_ ), and so on. The next result shows why we wanted to prove Theorem 1.3.2 for measurable maps. 

**Theorem 1.3.3.** _If X_ 1 _, . . . Xn are random variables and f_ : ( **R** _[n] , R[n]_ ) → ( **R** _, R_ ) _is measurable, then f_ ( _X_ 1 _, . . . , Xn_ ) _is a random variable._ 

_Proof._ In view of Theorem 1.3.2, it suffices to show that ( _X_ 1 _, . . . , Xn_ ) is a random vector. To do this, we observe that if _A_ 1 _, . . . , An_ are Borel sets then 

**==> picture [235 x 11] intentionally omitted <==**

Since sets of the form _A_ 1 × · · · × _An_ generate _R[n]_ , the desired result follows from Theorem 1.3.1. ■ 

**Theorem 1.3.4.** _If X_ 1 _, . . . , Xn are random variables then X_ 1 + · · · + _Xn is a random variable._ 

_Proof._ In view of Theorem 1.3.3, it suffices to show that _f_ ( _x_ 1 _, . . . , xn_ ) = _x_ 1 + · · · + _xn_ is measurable. To do this, we use Example 1.3.1 and note that { _x_ : _x_ 1 + · · · + _xn < a_ } is an open set and hence is in _R[n]_ . ■ 

**Theorem 1.3.5.** _If X_ 1 _, X_ 2 _, . . . are random variables then so are_ 

**==> picture [220 x 17] intentionally omitted <==**

_Proof._ Since the infimum of a sequence is _< a_ if and only if some term is _< a_ (if all terms are ≥ _a_ , then so is the infimum), we have 

**==> picture [147 x 15] intentionally omitted <==**

A similar argument shows {sup _n Xn > a_ } = ∪ _n_ { _Xn > a_ } ∈ _F_ . For the last two, we observe 

**==> picture [126 x 60] intentionally omitted <==**

To complete the proof in the first case, note that _Yn_ = inf _m_ ≥ _n Xm_ is a random variable for each _n_ , so sup _n Yn_ is as well. ■ 

From Theorem 1.3.5, we see that 

**==> picture [282 x 18] intentionally omitted <==**

16 

_Measure Theory_ 

is a measurable set. (Here ≡ indicates that the first equality is a definition.) If _P_ ( _�o_ ) = 1, we say that _Xn_ **converges almost surely** , or a.s. for short. This type of convergence is called almost everywhere in measure theory. To have a limit defined on the whole space, it is convenient to let 

**==> picture [79 x 17] intentionally omitted <==**

but this random variable may take the value +∞ or −∞. To accommodate this and some other headaches, we will generalize the definition of random variable. 

A function whose domain is a set _D_ ∈ _F_ and whose range is **R**[∗] ≡ [−∞ _,_ ∞] is said to be a **random variable** if for all _B_ ∈ _R_[∗] we have _X_[−][1] ( _B_ ) = { _ω_ : _X_ ( _ω_ ) ∈ _B_ } ∈ _F_ . Here _R_[∗] = the Borel subsets of **R**[∗] with **R**[∗] given the usual topology, that is, the one generated by intervals of the form [−∞ _, a_ ), ( _a, b_ ) and ( _b,_ ∞] where _a, b_ ∈ **R** . The reader should note that the **extended real line** ( **R**[∗] _, R_[∗] ) is a measurable space, so all the results above generalize immediately. 

## _**Exercises**_ 

**1.3.1.** Show that if _A_ generates _S_ , then _X_[−][1] ( _A_ ) ≡{{ _X_ ∈ _A_ } : _A_ ∈ _A_ } generates _σ_ ( _X_ ) = {{ _X_ ∈ _B_ } : _B_ ∈ _S_ }. 

**1.3.2.** Prove Theorem 1.3.4 when _n_ = 2 by checking { _X_ 1 + _X_ 2 _< x_ } ∈ _F_ . 

**1.3.3.** Show that if _f_ is continuous and _Xn_ → _X_ almost surely, then _f_ ( _Xn_ ) → _f_ ( _X_ ) almost surely. 

**1.3.4.** (i) Show that a continuous function from **R** _[d]_ → **R** is a measurable map from ( **R** _[d] , R[d]_ ) to ( **R** _, R_ ). (ii) Show that _R[d]_ is the smallest _σ_ -field that makes all the continuous functions measurable. 

**1.3.5.** A function _f_ is said to be **lower semicontinuous** or l.s.c. if 

**==> picture [89 x 17] intentionally omitted <==**

and **upper semicontinuous** (u.s.c.) if − _f_ is l.s.c. Show that _f_ is l.s.c. if and only if { _x_ : _f_ ( _x_ ) ≤ _a_ } is closed for each _a_ ∈ **R** and conclude that semicontinuous functions are measurable. 

**1.3.6.** Let _f_ : **R** _[d]_ → **R** be an arbitrary function and let _f[δ]_ ( _x_ ) = sup{ _f_ ( _y_ ) : | _y_ − _x_ | _< δ_ } and _fδ_ ( _x_ ) = inf{ _f_ ( _y_ ) : | _y_ − _x_ | _< δ_ } where | _z_ | = ( _z_ 1[2][+ · · · +] _[ z] d_[2][)][1] _[/]_[2][. Show] that _f[δ]_ is l.s.c. and _fδ_ is u.s.c. Let _f_[0] = lim _δ_ ↓0 _f[δ]_ , _f_ 0 = lim _δ_ ↓0 _fδ_ , and conclude that the set of points at which _f_ is discontinuous = { _f_[0] ̸= _f_ 0} is measurable. 

## **1.3.7.** A function _ϕ_ : _�_ → **R** is said to be **simple** if 

**==> picture [97 x 32] intentionally omitted <==**

_1.4 Integration_ 

17 

where the _cm_ are real numbers and _Am_ ∈ _F_ . Show that the class of _F_ measurable functions is the smallest class containing the simple functions and closed under pointwise limits. 

**1.3.8.** Use the previous exercise to conclude that _Y_ is measurable with respect to _σ_ ( _X_ ) if and only if _Y_ = _f_ ( _X_ ) where _f_ : **R** → **R** is measurable. 

**1.3.9.** To get a constructive proof of the last result, note that { _ω_ : _m_ 2[−] _[n]_ ≤ _Y <_ ( _m_ + 1)2[−] _[n]_ } = { _X_ ∈ _Bm,n_ } for some _Bm,n_ ∈ _R_ and set _fn_ ( _x_ ) = _m_ 2[−] _[n]_ for _x_ ∈ _Bm,n_ and show that as _n_ →∞ _fn_ ( _x_ ) → _f_ ( _x_ ) and _Y_ = _f_ ( _X_ ). 

## **1.4 Integration** 

Let _µ_ be a _σ_ -finite measure on ( _�, F_ ). We will be primarily interested in the special case _µ_ is a probability measure, but we will sometimes need to integrate with respect to infinite measure, and and it is no harder to develop the results in general. 

In this section we will define � _f dµ_ for a class of measurable functions. This is a four-step procedure: 

1. Simple functions 

2. Bounded functions 

3. Nonnegative functions 

4. General functions 

This sequence of four steps is also useful in proving integration formulas. See, for example, the proofs of Theorems 1.6.9 and 1.7.2. 

_Step 1. ϕ_ is said to be a **simple function** if _ϕ_ ( _ω_ ) =[�] _[n] i_ =1 _[a][i]_[1] _[A] i_[and] _[ A][i]_[are disjoint] sets with _µ_ ( _Ai_ ) _<_ ∞. If _ϕ_ is a simple function, we let 

**==> picture [103 x 32] intentionally omitted <==**

The representation of _ϕ_ is not unique since we have not supposed that the _ai_ are distinct. However, it is easy to see that the last definition does not contradict itself. 

We will prove the next three conclusions four times, but before we can state them for the first time, we need a definition. _ϕ_ ≥ _ψ µ_ - **almost everywhere** (or _ϕ_ ≥ _ψ µ_ -a.e.) means _µ_ ({ _ω_ : _ϕ_ ( _ω_ ) _< ψ_ ( _ω_ )}) = 0. When there is no doubt about what measure we are referring to, we drop the _µ._ 

**Lemma 1.4.1.** _Let ϕ and ψ be simple functions._ 

_(i) If ϕ_ ≥ 0 _a.e. then_ � _ϕ dµ_ ≥ 0 _. (ii) For any a_ ∈ **R** _,_ � _aϕ dµ_ = _a_ � _ϕ dµ. (iii)_ � _ϕ_ + _ψ dµ_ = � _ϕ dµ_ + � _ψ dµ._ 

_Measure Theory_ 

18 

_Proof._ (i) and (ii) are immediate consequences of the definition. To prove (iii), suppose 

**==> picture [164 x 33] intentionally omitted <==**

To make the supports of the two functions the same, we let _A_ 0 = ∪ _iBi_ −∪ _iAi_ , let _B_ 0 = ∪ _iAi_ −∪ _iBi_ , and let _a_ 0 = _b_ 0 = 0. Now 

**==> picture [151 x 33] intentionally omitted <==**

and the _Ai_ ∩ _Bj_ are pairwise disjoint, so 

**==> picture [330 x 147] intentionally omitted <==**

In the next-to-last step, we used _Ai_ = + _j_ ( _Ai_ ∩ _Bj_ ) and _Bj_ = + _i_ ( _Ai_ ∩ _Bj_ ), where + denotes a disjoint union. ■ 

We will prove (i)–(iii) three more times as we generalize our integral. As a consequence of (i)–(iii), we get three more useful properties. To keep from repeating their proofs, which do not change, we will prove: 

**Lemma 1.4.2.** _If (i) and (iii) hold then we have: (iv) If ϕ_ ≤ _ψ a.e. then_ � _ϕ dµ_ ≤ � _ψ dµ. (v) If ϕ_ = _ψ a.e. then_ � _ϕ dµ_ = � _ψ dµ. If, in addition, (ii) holds when a_ = −1 _we have (vi)_ | � _φ dµ_ | ≤ � | _φ_ | _dµ_ 

_Proof._ By (iii), � _ψ dµ_ = � _φ dµ_ + � ( _ψ_ − _φ_ ) _dµ_ and the second integral is ≥ 0 by (i), so (iv) holds. _ϕ_ = _ψ_ a.e. implies _ϕ_ ≤ _ψ_ a.e. and _ψ_ ≤ _ϕ_ a.e, so (v) follows from two applications of (iv). To prove (vi) now, notice that _φ_ ≤| _φ_ |, so (iv) implies � _φ dµ_ ≤ � | _φ_ | _dµ_ . − _φ_ ≤| _φ_ |, so (iv) and (ii) imply − � _φ dµ_ ≤ � | _φ_ | _dµ_ . Since | _y_ | = max( _y,_ − _y_ ), the result follows. ■ 

_Step 2._ Let _E_ be a set with _µ_ ( _E_ ) _<_ ∞ and let _f_ be a bounded function that vanishes on _E[c]_ . To define the integral of _f_ , we observe that if _ϕ, ψ_ are simple 

_1.4 Integration_ 

19 

functions that have _ϕ_ ≤ _f_ ≤ _ψ_ , then we want to have 

**==> picture [138 x 25] intentionally omitted <==**

so we let 

**==> picture [268 x 27] intentionally omitted <==**

Here and for the rest of Step 2, we assume that _ϕ_ and _ψ_ vanish on _E[c]_ . To justify the definition, we have to prove that the sup and inf are equal. It follows from (iv) in Lemma 1.4.2 that 

**==> picture [124 x 27] intentionally omitted <==**

To prove the other inequality, suppose | _f_ | ≤ _M_ and let 

**==> picture [280 x 66] intentionally omitted <==**

By definition, _ψn_ ( _x_ ) − _ϕn_ ( _x_ ) = ( _M/n_ )1 _E_ , so 

**==> picture [144 x 25] intentionally omitted <==**

Since _ϕn_ ( _x_ ) ≤ _f_ ( _x_ ) ≤ _ψn_ ( _x_ ), it follows from (iii) in Lemma 1.4.1 that 

**==> picture [236 x 59] intentionally omitted <==**

The last inequality holds for all _n_ , so the proof is complete. 

■ 

**Lemma 1.4.3.** _Let E be a set with µ_ ( _E_ ) _<_ ∞ _. If f and g are bounded functions that vanish on E[c] then:_ 

_(i) If f_ ≥ 0 _a.e. then_ � _f dµ_ ≥ 0 _. (ii) For any a_ ∈ **R** _,_ � _af dµ_ = _a_ � _f dµ. (iii)_ � _f_ + _g dµ_ = � _f dµ_ + � _g dµ. (iv) If g_ ≤ _f a.e. then_ � _g dµ_ ≤ � _f dµ. (v) If g_ = _f a.e. then_ � _g dµ_ = � _f dµ. (vi)_ | � _f dµ_ | ≤ � | _f_ | _dµ._ 

_Measure Theory_ 

20 

_Proof._ Since we can take _φ_ ≡ 0, (i) is clear from the definition. To prove (ii), we observe that if _a >_ 0, then _aϕ_ ≤ _af_ if and only if _ϕ_ ≤ _f_ , so 

**==> picture [324 x 83] intentionally omitted <==**

For _a <_ 0, we observe that _aϕ_ ≤ _af_ if and only if _ϕ_ ≥ _f_ , so 

To prove (iii), we observe that if _ψ_ 1 ≥ _f_ and _ψ_ 2 ≥ _g_ , then _ψ_ 1 + _ψ_ 2 ≥ _f_ + _g_ , so 

**==> picture [189 x 26] intentionally omitted <==**

Using linearity for simple functions, it follows that 

**==> picture [305 x 57] intentionally omitted <==**

To prove the other inequality, observe that the last conclusion applied to − _f_ and − _g_ and (ii) imply 

**==> picture [177 x 26] intentionally omitted <==**

(iv)–(vi) follow from (i)–(iii) by Lemma 1.4.2. 

**==> picture [8 x 8] intentionally omitted <==**

**Notation.** We define the integral of _f_ over the set _E_ : 

**==> picture [109 x 26] intentionally omitted <==**

_Step 3._ If _f_ ≥ 0, then we let 

**==> picture [359 x 27] intentionally omitted <==**

The last definition is nice since it is clear that this is well defined. The next result will help us compute the value of the integral. 

**Lemma 1.4.4.** _Let En_ ↑ _� have µ_ ( _En_ ) _<_ ∞ _and let a_ ∧ _b_ = min( _a, b_ ) _. Then_ 

**==> picture [162 x 27] intentionally omitted <==**

_Proof._ It is clear that from (iv) in Lemma 1.4.3 that the left-hand side increases as _n_ does. Since _h_ = ( _f_ ∧ _n_ )1 _En_ is a possibility in the sup, each term is smaller than the 

_1.4 Integration_ 

21 

integral on the right. To prove that the limit is � _f dµ_ , observe that if 0 ≤ _h_ ≤ _f_ , _h_ ≤ _M_ , and _µ_ ({ _x_ : _h_ ( _x_ ) _>_ 0}) _<_ ∞, then for _n_ ≥ _M_ using _h_ ≤ _M_ , (iv), and (iii), 

**==> picture [214 x 28] intentionally omitted <==**

Now 0 ≤ � _En[c][h dµ]_[ ≤] _[Mµ]_[(] _[E] n[c]_[∩{] _[x]_[:] _[ h]_[(] _[x]_[)] _[ >]_[ 0][}][)][ →][0 as] _[ n]_[ →∞][, so] 

**==> picture [140 x 27] intentionally omitted <==**

which proves the desired result since _h_ is an arbitrary member of the class that defines the integral of _f_ . ■ 

**Lemma 1.4.5.** _Suppose f , g_ ≥ 0 _._ 

_(i)_ � _f dµ_ ≥ 0 _(ii) If a >_ 0 _then_ � _af dµ_ = _a_ � _f dµ. (iii)_ � _f_ + _g dµ_ = � _f dµ_ + � _g dµ (iv) If_ 0 ≤ _g_ ≤ _f a.e. then_ � _g dµ_ ≤ � _f dµ. (v) If_ 0 ≤ _g_ = _f a.e. then_ � _g dµ_ = � _f dµ._ 

Here we have dropped (vi) because it is trivial for _f_ ≥ 0. 

_Proof._ (i) is trivial from the definition. (ii) is clear, since when _a >_ 0, _ah_ ≤ _af_ if and only if _h_ ≤ _f_ and we have � _ah dµ_ = _a_ � _h du_ for _h_ in the defining class. For (iii), we observe that if _f_ ≥ _h_ and _g_ ≥ _k_ , then _f_ + _g_ ≥ _h_ + _k_ so taking the sup over _h_ and _k_ in the defining classes for _f_ and _g_ gives 

**==> picture [154 x 25] intentionally omitted <==**

To prove the other direction, we observe ( _a_ + _b_ ) ∧ _n_ ≤ ( _a_ ∧ _n_ ) + ( _b_ ∧ _n_ ), so (iv) from Lemma 1.4.3 and (iii) from Lemma 1.4.4 imply 

**==> picture [230 x 27] intentionally omitted <==**

Letting _n_ →∞ and using Lemma 1.4.4 gives (iii). As before, (iv) and (v) follow from (i), (iii), and Lemma 1.4.2. ■ 

_Step 4._ We say _f_ is integrable if � | _f_ | _dµ <_ ∞. Let 

**==> picture [218 x 12] intentionally omitted <==**

where _a_ ∨ _b_ = max( _a, b_ ). Clearly, 

**==> picture [254 x 13] intentionally omitted <==**

We define the integral of _f_ by 

**==> picture [150 x 25] intentionally omitted <==**

_Measure Theory_ 

22 

The right-hand side is well defined since _f_[+] , _f_[−] ≤| _f_ | and we have (iv) in Lemma 1.4.5. For the final time, we will prove our six properties. To do this, it is useful to know: 

**==> picture [318 x 13] intentionally omitted <==**

**==> picture [142 x 26] intentionally omitted <==**

_Proof. f_ 1 + _f_[−] = _f_ 2 + _f_[+] and all four functions are ≥ 0, so by (iii) of Lemma 1.4.5, 

**==> picture [360 x 41] intentionally omitted <==**

Rearranging gives the desired conclusion. 

**Theorem 1.4.7.** _Suppose f and g are integrable._ 

_(i) If f_ ≥ 0 _a.e. then_ � _f dµ_ ≥ 0 _. (ii) For all a_ ∈ **R** _,_ � _af dµ_ = _a_ � _f dµ. (iii)_ � _f_ + _g dµ_ = � _f dµ_ + � _g dµ. (iv) If g_ ≤ _f a.e. then_ � _g dµ_ ≤ � _f dµ. (v) If g_ = _f a.e. then_ � _g dµ_ = � _f dµ. (vi)_ | � _f dµ_ | ≤ � | _f_ | _dµ._ 

_Proof._ (i) is trivial. (ii) is clear since if _a >_ 0, then ( _af_ )[+] = _a_ ( _f_[+] ), and so on. To prove (iii), observe that _f_ + _g_ = ( _f_[+] + _g_[+] ) − ( _f_[−] + _g_[−] ), so using Lemma 1.4.6 and Lemma 1.4.5, 

**==> picture [318 x 72] intentionally omitted <==**

As usual, (iv)–(vi) follow from (i)–(iii) and Lemma 1.4.2. 

## **Notation for special cases** 

- (a) When ( _�, F, µ_ ) = ( **R** _[d] , R[d] , λ_ ), we write � _f_ ( _x_ ) _dx_ for � _f dλ._ 

- _b_ 

- (b) When ( _�, F, µ_ ) = ( **R** _, R, λ_ ) and _E_ = [ _a, b_ ], we write � _a[f]_[ (] _[x]_[)] _[ dx]_[ for] � _E[f][dλ.]_ (c) When ( _�, F, µ_ ) = ( **R** _, R, µ_ ) with _µ_ (( _a, b_ ]) = _G_ ( _b_ ) − _G_ ( _a_ ) for _a < b_ , we write � _f_ ( _x_ ) _dG_ ( _x_ ) for � _f dµ._ 

- (d) When _�_ is a countable set, _F_ = all subsets of _�_ , and _µ_ is counting measure, we write[�] _i_ ∈ _�[f]_[ (] _[i]_[) for] � _f dµ_ . 

We mention example (d) primarily to indicate that results for sums follow from those for integrals. The notation for the special case in which _µ_ is a probability measure will be taken up in Section 1.6. 

_1.5 Properties of the Integral_ 

23 

## _**Exercises**_ 

**1.4.1.** Show that if _f_ ≥ 0 and � _f dµ_ = 0, then _f_ = 0 a.e. 

**1.4.2.** Let _f_ ≥ 0 and _En,m_ = { _x_ : _m/_ 2 _[n]_ ≤ _f_ ( _x_ ) _<_ ( _m_ + 1) _/_ 2 _[n]_ }. As _n_ ↑∞, 

**==> picture [118 x 31] intentionally omitted <==**

**1.4.3.** Let _g_ be an integrable function on **R** and _ϵ >_ 0. (i) Use the definition of the integral to conclude there is a simple function _ϕ_ =[�] _k[b][k]_[1] _[A] k_[with] � | _g_ − _ϕ_ | _dx < ϵ._ (ii) Use Exercise A.2.1 to approximate the _Ak_ by finite unions of intervals to get a **step function** 

**==> picture [84 x 35] intentionally omitted <==**

with _a_ 0 _< a_ 1 _<_ · · · _< ak_ , so that � | _ϕ_ − _q_ | _< ϵ_ . (iii) Round the corners of _q_ to get a continuous function _r_ so that � | _q_ − _r_ | _dx < ϵ._ 

## **1.4.4.** Prove the **Riemann-Lebesgue lemma.** If _g_ is integrable then 

**==> picture [120 x 25] intentionally omitted <==**

Hint: If _g_ is a step function, this is easy. Now use the previous exercise. 

## **1.5 Properties of the Integral** 

In this section, we will develop properties of the integral defined in the last section. Our first result generalizes (vi) from Theorem 1.4.7. 

**Theorem 1.5.1. Jensen’s inequality.** _Suppose ϕ is convex, that is,_ 

**==> picture [188 x 10] intentionally omitted <==**

_for all λ_ ∈ (0 _,_ 1) _and x, y_ ∈ **R** _. If µ is a probability measure, and f and ϕ_ ( _f_ ) _are integrable then_ 

**==> picture [124 x 27] intentionally omitted <==**

_Proof._ Let _c_ = � _f dµ_ and let _ℓ_ ( _x_ ) = _ax_ + _b_ be a linear function that has _ℓ_ ( _c_ ) = _ϕ_ ( _c_ ) and _ϕ_ ( _x_ ) ≥ _ℓ_ ( _x_ ). To see that such a function exists, recall that convexity implies 

**==> picture [195 x 24] intentionally omitted <==**

(The limits exist since the sequences are monotone.) If we let _a_ be any number between the two limits and let _ℓ_ ( _x_ ) = _a_ ( _x_ − _c_ ) + _ϕ_ ( _c_ ), then _ℓ_ has the desired 

_Measure Theory_ 

24 

properties. With the existence of _ℓ_ established, the rest is easy. (iv) in Theorem 1.4.7 implies 

**==> picture [359 x 48] intentionally omitted <==**

Let ∥ _f_ ∥ _p_ = (� | _f_ | _[p] dµ_ )[1] _[/p]_ for 1 ≤ _p <_ ∞, and notice ∥ _cf_ ∥ _p_ = | _c_ | · ∥ _f_ ∥ _p_ for any real number _c_ . 

**Theorem 1.5.2. H¨older’s inequality.** _If p, q_ ∈ (1 _,_ ∞) _with_ 1 _/p_ + 1 _/q_ = 1 _, then_ 

**==> picture [108 x 25] intentionally omitted <==**

_Proof._ If ∥ _f_ ∥ _p_ or ∥ _g_ ∥ _q_ = 0, then | _fg_ | = 0 a.e., so it suffices to prove the result when ∥ _f_ ∥ _p_ and ∥ _g_ ∥ _q >_ 0 or by dividing both sides by ∥ _f_ ∥ _p_ ∥ _g_ ∥ _q_ , when ∥ _f_ ∥ _p_ = ∥ _g_ ∥ _q_ = 1. Fix _y_ ≥ 0 and let 

**==> picture [213 x 31] intentionally omitted <==**

so _ϕ_ has a minimum at _xo_ = _y_[1] _[/]_[(] _[p]_[−][1)] . _q_ = _p/_ ( _p_ − 1) and _xo[p]_[=] _[ y][p/]_[(] _[p]_[−][1)][=] _[ y][q]_[, so] 

**==> picture [179 x 13] intentionally omitted <==**

Since _xo_ is the minimum, it follows that _xy_ ≤ _x[p] /p_ + _y[q] /q_ . Letting _x_ = | _f_ |, _y_ = | _g_ |, and integrating 

**==> picture [267 x 26] intentionally omitted <==**

**Remark.** The special case _p_ = _q_ = 2 is called the **Cauchy-Schwarz inequality** . One can give a direct proof of the result in this case by observing that for any _θ_ , 

**==> picture [311 x 27] intentionally omitted <==**

so the quadratic _aθ_[2] + _bθ_ + _c_ on the right-hand side has at most one real root. Recalling the formula for the roots of a quadratic 

**==> picture [79 x 27] intentionally omitted <==**

we see _b_[2] − 4 _ac_ ≤ 0, which is the desired result. 

Our next goal is to give conditions that guarantee 

**==> picture [151 x 25] intentionally omitted <==**

First, we need a definition. We say that _fn_ → _f_ **in measure** , that is, for any _ϵ >_ 0, _µ_ ({ _x_ : | _fn_ ( _x_ ) − _f_ ( _x_ )| _> ϵ_ }) → 0 as _n_ →∞. On a space of finite measure, this is 

25 

_1.5 Properties of the Integral_ 

a weaker assumption than _fn_ → _f_ a.e., but the next result is easier to prove in the greater generality. 

**Theorem 1.5.3. Bounded convergence theorem.** _Let E be a set with µ_ ( _E_ ) _<_ ∞ _. Suppose fn vanishes on E[c] ,_ | _fn_ ( _x_ )| ≤ _M, and fn_ → _f in measure. Then_ 

**==> picture [112 x 25] intentionally omitted <==**

**Example 1.5.1.** Consider the real line **R** equipped with the Borel sets _R_ and Lebesgue measure _λ_ . The functions _fn_ ( _x_ ) = 1 _/n_ on [0 _, n_ ] and 0 otherwise on show that the conclusion of Theorem 1.5.3 does not hold when _µ_ ( _E_ ) = ∞. 

_Proof._ Let _ϵ >_ 0, _Gn_ = { _x_ : | _fn_ ( _x_ ) − _f_ ( _x_ )| _< ϵ_ } and _Bn_ = _E_ − _Gn_ . Using (iii) and (vi) from Theorem 1.4.7, 

**==> picture [266 x 79] intentionally omitted <==**

_fn_ → _f_ in measure implies _µ_ ( _Bn_ ) → 0. _ϵ >_ 0 is arbitrary and _µ_ ( _E_ ) _<_ ∞, so the proof is complete. ■ 

**Theorem 1.5.4. Fatou’s lemma.** _If fn_ ≥ 0 _then_ 

**==> picture [168 x 25] intentionally omitted <==**

**Example 1.5.2.** Example 1.5.1 shows that we may have strict inequality in Theorem 1.5.4. The functions _fn_ ( _x_ ) = _n_ 1(0 _,_ 1 _/n_ ]( _x_ ) on (0,1) equipped with the Borel sets and Lebesgue measure show that this can happen on a space of finite measure. 

_Proof._ Let _gn_ ( _x_ ) = inf _m_ ≥ _n fm_ ( _x_ ). _fn_ ( _x_ ) ≥ _gn_ ( _x_ ) and as _n_ ↑∞ _,_ 

**==> picture [126 x 15] intentionally omitted <==**

Since � _fn dµ_ ≥ � _gn dµ_ , it suffices then to show that 

**==> picture [120 x 25] intentionally omitted <==**

Let _Em_ ↑ _�_ be sets of finite measure. Since _gn_ ≥ 0 and for fixed _m_ 

( _gn_ ∧ _m_ ) · 1 _Em_ → ( _g_ ∧ _m_ ) · 1 _Em_ a.e. 

26 

_Measure Theory_ 

the bounded convergence theorem, 1.5.3, implies 

**==> picture [294 x 43] intentionally omitted <==**

Taking the sup over _m_ and using Theorem 1.4.4 gives the desired result. 

**Theorem 1.5.5. Monotone convergence theorem.** _If fn_ ≥ 0 _and fn_ ↑ _f then_ 

**==> picture [89 x 25] intentionally omitted <==**

_Proof._ Fatou’s lemma, Theorem 1.5.4, implies liminf � _fn dµ_ ≥ � _f dµ_ . On the other hand, _fn_ ≤ _f_ implies lim sup � _fn dµ_ ≤ � _f dµ._ ■ 

**Theorem 1.5.6. Dominated convergence theorem.** _If fn_ → _f a.e.,_ | _fn_ | ≤ _g for all n, and g is integrable, then_ � _fn dµ_ → � _f dµ._ 

_Proof. fn_ + _g_ ≥ 0 so Fatou’s lemma implies 

**==> picture [160 x 26] intentionally omitted <==**

Subtracting � _g dµ_ from both sides gives 

**==> picture [124 x 77] intentionally omitted <==**

Applying the last result to − _fn_ , we get 

and the proof is complete. 

**==> picture [8 x 8] intentionally omitted <==**

## _**Exercises**_ 

## **1.5.1.** Let ∥ _f_ ∥∞ = inf{ _M_ : _µ_ ({ _x_ : | _f_ ( _x_ )| _> M_ }) = 0}. Prove that 

**==> picture [109 x 25] intentionally omitted <==**

## **1.5.2.** Show that if _µ_ is a probability measure then 

**==> picture [89 x 17] intentionally omitted <==**

**1.5.3. Minkowski’s inequality.** (i) Suppose _p_ ∈ (1 _,_ ∞). The inequality | _f_ + _g_ | _[p]_ ≤ 2 _[p]_ (| _f_ | _[p]_ + | _g_ | _[p]_ ) shows that if ∥ _f_ ∥ _p_ and ∥ _g_ ∥ _p_ are _<_ ∞ then ∥ _f_ + _g_ ∥ _p <_ ∞. Apply H¨older’s inequality to | _f_ || _f_ + _g_ | _[p]_[−][1] and | _g_ || _f_ + _g_ | _[p]_[−][1] to show ∥ _f_ + _g_ ∥ _p_ ≤ ∥ _f_ ∥ _p_ + ∥ _g_ ∥ _p._ (ii) Show that the last result remains true when _p_ = 1 or _p_ = ∞ _._ 

_1.6 Expected Value_ 

27 

## **1.5.4.** If _f_ is integrable and _Em_ are disjoint sets with union _E_ then 

**==> picture [112 x 32] intentionally omitted <==**

So if _f_ ≥ 0, then _ν_ ( _E_ ) = � _E[f][dµ]_[ defines a measure.] 

**==> picture [261 x 35] intentionally omitted <==**

**1.5.7.** Let _f_ ≥ 0. (i) Show that � _f_ ∧ _n dµ_ ↑ � _f dµ_ as _n_ →∞. (ii) Use (i) to conclude that if _g_ is integrable and _ϵ >_ 0, then we can pick _δ >_ 0 so that _µ_ ( _A_ ) _< δ_ implies � _A_[|] _[g]_[|] _[dµ < ϵ]_[.] 

**1.5.8.** Show that if _f_ is integrable on [ _a, b_ ], _g_ ( _x_ ) = �[ _a,x_ ] _[f]_[ (] _[y]_[)] _[ dy]_[ is continuous on] ( _a, b_ ). 

**1.5.9.** Show that if _f_ has ∥ _f_ ∥ _p_ = (� | _f_ | _[p] dµ_ )[1] _[/p] <_ ∞, then there are simple functions _φn_ so that ∥ _φn_ − _f_ ∥ _p_ → 0 _._ 

**==> picture [324 x 13] intentionally omitted <==**

## **1.6 Expected Value** 

We now specialize to integration with respect to a probability measure _P_ . If _X_ ≥ 0 is a random variable on ( _�, F, P_ ) then we define its **expected value** to be _EX_ = � _X dP_ , which always makes sense, but may be ∞. To reduce the general case to the nonnegative case, let _x_[+] = max{ _x,_ 0} be the **positive part** and let _x_[−] = max{− _x,_ 0} be the **negative part** of _x_ . We declare that _EX_ **exists** and set _EX_ = _EX_[+] − _EX_[−] whenever the subtraction makes sense, that is, _EX_[+] _<_ ∞ or _EX_[−] _<_ ∞. 

_EX_ is often called the **mean** of _X_ and denoted by _µ_ . _EX_ is defined by integrating _X_ , so it has all the properties that integrals do. From Theorems 1.4.5 and 1.4.7 and the trivial observation that _E_ ( _b_ ) = _b_ for any real number _b_ , we get the following: 

**Theorem 1.6.1.** _Suppose X, Y_ ≥ 0 _or E_ | _X_ | _, E_ | _Y_ | _<_ ∞ _._ 

_(a) E_ ( _X_ + _Y_ ) = _EX_ + _EY ._ 

_(b) E_ ( _aX_ + _b_ ) = _aE_ ( _X_ ) + _b for any real numbers a, b._ 

_(c) If X_ ≥ _Y then EX_ ≥ _EY ._ 

In this section, we will restate some properties of the integral derived in the last section in terms of expected value and prove some new ones. To organize things, we will divide the developments into three subsections. 

## **1.6.1** _**Inequalities**_ 

For probability measures, Theorem 1.5.1 becomes: 

_Measure Theory_ 

28 

**==> picture [217 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
5<br>4<br>3<br>Eg(X)<br>2<br>1<br>g(EX)<br>0<br>0.5 1 1.5 2 2.5 3 3.5<br>**----- End of picture text -----**<br>


Figure 1.6. Jensen’s inequality for _g_ ( _x_ ) = _x_[2] − 3 _x_ + 3, _P_ ( _X_ = 1) = _P_ ( _X_ = 3) = 1 _/_ 2. 

## **Theorem 1.6.2. Jensen’s inequality.** _Suppose ϕ is_ **convex** _, that is,_ 

_λϕ_ ( _x_ ) + (1 − _λ_ ) _ϕ_ ( _y_ ) ≥ _ϕ_ ( _λx_ + (1 − _λ_ ) _y_ ) 

_for all λ_ ∈ (0 _,_ 1) _and x, y_ ∈ **R** _. Then_ 

**==> picture [85 x 10] intentionally omitted <==**

_provided both expectations exist, that is, E_ | _X_ | _and E_ | _ϕ_ ( _X_ )| _<_ ∞ _._ 

To recall the direction in which the inequality goes, note that if _P_ ( _X_ = _x_ ) = _λ_ and _P_ ( _X_ = _y_ ) = 1 − _λ_ , then (see Figure 1.6) 

_Eφ_ ( _X_ ) = _λϕ_ ( _x_ ) + (1 − _λ_ ) _ϕ_ ( _y_ ) ≥ _ϕ_ ( _λx_ + (1 − _λ_ ) _y_ ) = _φ_ ( _EX_ ) 

Two useful special cases are | _EX_ | ≤ _E_ | _X_ | and ( _EX_ )[2] ≤ _E_ ( _X_[2] ). 

**Theorem 1.6.3. H¨older’s inequality.** _If p, q_ ∈ [1 _,_ ∞] _with_ 1 _/p_ + 1 _/q_ = 1 _, then_ 

**==> picture [94 x 12] intentionally omitted <==**

_Here_ ∥ _X_ ∥ _r_ = ( _E_ | _X_ | _[r]_ )[1] _[/r] for r_ ∈ [1 _,_ ∞) _;_ ∥ _X_ ∥∞ = inf{ _M_ : _P_ (| _X_ | _> M_ ) = 0} _._ 

To state our next result, we need some notation. If we only integrate over _A_ ⊂ Q , we write 

**==> picture [90 x 18] intentionally omitted <==**

**Theorem 1.6.4. Chebyshev’s inequality.** _Suppose ϕ_ : **R** → **R** _has ϕ_ ≥ 0 _, let A_ ∈ _R and let iA_ = inf{ _ϕ_ ( _y_ ) : _y_ ∈ _A_ } _._ 

**==> picture [189 x 10] intentionally omitted <==**

_Proof._ The definition of _iA_ and the fact that _φ_ ≥ 0 imply that 

**==> picture [139 x 11] intentionally omitted <==**

_1.6 Expected Value_ 

29 

So taking expected values and using part (c) of Theorem 1.6.1 gives the desired result. ■ 

**Remark.** Some authors call this result **Markov’s inequality** and use the name Chebyshev’s inequality for the special case in which _ϕ_ ( _x_ ) = _x_[2] and _A_ = { _x_ : | _x_ | ≥ _a_ }: 

**==> picture [229 x 13] intentionally omitted <==**

## **1.6.2** _**Integration to the Limit**_ 

Our next step is to restate the three classic results from the previous section about what happens when we interchange limits and integrals. 

**Theorem 1.6.5. Fatou’s lemma.** _If Xn_ ≥ 0 _then_ 

**==> picture [128 x 15] intentionally omitted <==**

**Theorem 1.6.6. Monotone convergence theorem.** _If_ 0 ≤ _Xn_ ↑ _X then EXn_ ↑ _EX._ 

**Theorem 1.6.7. Dominated convergence theorem.** _If Xn_ → _X a.s.,_ | _Xn_ | ≤ _Y for all n, and EY <_ ∞ _, then EXn_ → _EX._ 

The special case of Theorem 1.6.7 in which _Y_ is constant is called the **bounded convergence theorem** . 

In the developments below, we will need another result on integration to the limit. Perhaps the most important special case of this result occurs when _g_ ( _x_ ) = | _x_ | _[p]_ with _p >_ 1 and _h_ ( _x_ ) = _x_ . 

## **Theorem 1.6.8.** _Suppose Xn_ → _X a.s. Let g, h be continuous functions with_ 

_(i) g_ ≥ 0 _and g_ ( _x_ ) →∞ _as_ | _x_ | →∞ _,_ 

_(ii)_ | _h_ ( _x_ )| _/g_ ( _x_ ) → 0 _as_ | _x_ | →∞ _, and_ 

_(iii) Eg_ ( _Xn_ ) ≤ _K <_ ∞ _for all n. Then Eh_ ( _Xn_ ) → _Eh_ ( _X_ ) _._ 

_Proof._ By subtracting a constant from _h_ , we can suppose without loss of generality that _h_ (0) = 0. Pick _M_ large so that _P_ (| _X_ | = _M_ ) = 0 and _g_ ( _x_ ) _>_ 0 when | _x_ | ≥ _M_ . Given a random variable _Y_ , let _Y_[¯] = _Y_ 1(| _Y_ |≤ _M_ ). Since _P_ (| _X_ | = _M_ ) = 0, _X_[¯] _n_ → _X_[¯] a.s. Since _h_ ( _X_[¯] _n_ ) is bounded and _h_ is continuous, it follows from the bounded convergence theorem that 

**==> picture [84 x 12] intentionally omitted <==**

(a) 

_Measure Theory_ 

30 

To control the effect of the truncation, we use the following: 

(b) | _Eh_ ( _Y_[¯] ) − _Eh_ ( _Y_ )| ≤ _E_ | _h_ ( _Y_[¯] ) − _h_ ( _Y_ )| ≤ _E_ (| _h_ ( _Y_ )|; | _Y_ | _> M_ ) ≤ _ϵM Eg_ ( _Y_ ) where _ϵM_ = sup{| _h_ ( _x_ )| _/g_ ( _x_ ) : | _x_ | ≥ _M_ }. To check the second inequality, note that when | _Y_ | ≤ _M_ , _Y_[¯] = _Y_ , and we have supposed _h_ (0) = 0. The third inequality follows from the definition of _ϵM_ . 

Taking _Y_ = _Xn_ in (b) and using (iii), it follows that 

(c) | _Eh_ ( _X_[¯] _n_ ) − _Eh_ ( _Xn_ )| ≤ _KϵM_ 

To estimate | _Eh_ ( _X_[¯] ) − _Eh_ ( _X_ )|, we observe that _g_ ≥ 0 and _g_ is continuous, so Fatou’s lemma implies 

**==> picture [134 x 15] intentionally omitted <==**

Taking _Y_ = _X_ in (b) gives 

(d) | _Eh_ ( _X_[¯] ) − _Eh_ ( _X_ )| ≤ _KϵM_ 

The triangle inequality implies 

**==> picture [279 x 31] intentionally omitted <==**

Taking limits and using (a), (c), (d), we have 

**==> picture [160 x 18] intentionally omitted <==**

which proves the desired result since _K <_ ∞ and _ϵM_ → 0 as _M_ →∞. 

**==> picture [8 x 8] intentionally omitted <==**

## **1.6.3** _**Computing Expected Values**_ 

Integrating over ( _�, F, P_ ) is nice in theory, but to do computations we have to shift to a space on which we can do calculus. In most cases, we will apply the next result with _S_ = **R** _[d]_ . 

**Theorem 1.6.9. Change of variables formula.** _Let X be a random element of_ ( _S, S_ ) _with distribution µ, that is, µ_ ( _A_ ) = _P_ ( _X_ ∈ _A_ ) _. If f is a measurable function from_ ( _S, S_ ) _to_ ( **R** _, R_ ) _so that f_ ≥ 0 _or E_ | _f_ ( _X_ )| _<_ ∞ _, then_ 

**==> picture [109 x 25] intentionally omitted <==**

**Remark.** To explain the name, write _h_ for _X_ and _P_ ◦ _h_[−][1] for _µ_ to get 

**==> picture [167 x 26] intentionally omitted <==**

_1.6 Expected Value_ 

31 

_Proof._ We will prove this result by verifying it in four increasingly general special cases that parallel the way that the integral was defined in Section 1.4. The reader should note the method employed, since it will be used several times below. 

Case 1: Indicator functions. If _B_ ∈ _S_ and _f_ = 1 _B_ , then recalling the relevant 

**==> picture [216 x 26] intentionally omitted <==**

Case 2: Simple functions. Let _f_ ( _x_ ) =[�] _[n] m_ =1 _[c][m]_[1] _[B] m_[where] _[ c][m]_[∈] **[R]**[,] _[ B][m]_[∈] _[S]_[. The] linearity of expected value, the result of Case 1, and the linearity of integration imply 

**==> picture [225 x 72] intentionally omitted <==**

Case 3: Nonegative functions. Now if _f_ ≥ 0 and we let 

**==> picture [120 x 11] intentionally omitted <==**

where [ _x_ ] = the largest integer ≤ _x_ and _a_ ∧ _b_ = min{ _a, b_ }, then the _fn_ are simple and _fn_ ↑ _f_ , so using the result for simple functions and the monotone convergence theorem: 

**==> picture [270 x 26] intentionally omitted <==**

Case 4: Integrable functions. The general case now follows by writing _f_ ( _x_ ) = _f_ ( _x_ )[+] − _f_ ( _x_ )[−] . The condition _E_ | _f_ ( _X_ )| _<_ ∞ guarantees that _Ef_ ( _X_ )[+] and _Ef_ ( _X_ )[−] are finite. So using the result for nonnegative functions and linearity of expected value and integration: 

**==> picture [300 x 57] intentionally omitted <==**

which completes the proof. 

**==> picture [9 x 7] intentionally omitted <==**

A consequence of Theorem 1.6.9 is that we can compute expected values of functions of random variables by performing integrals on the real line. Before we can treat some examples, we need to introduce the terminology for what we are about to compute. If _k_ is a positive integer, then _EX[k]_ is called the **kth moment** of _X_ . The first moment _EX_ is usually called the **mean** and denoted by _µ_ . If _EX_[2] _<_ ∞, 

_Measure Theory_ 

32 

then the **variance** of _X_ is defined to be var ( _X_ ) = _E_ ( _X_ − _µ_ )[2] . To compute the variance the following formula is useful: 

**==> picture [278 x 32] intentionally omitted <==**

From this it is immediate that 

**==> picture [213 x 13] intentionally omitted <==**

Here _EX_[2] is the expected value of _X_[2] . When we want the square of _EX_ , we will write ( _EX_ )[2] . Since _E_ ( _aX_ + _b_ ) = _aEX_ + _b_ by (b) of Theorem 1.6.1, it follows easily from the definition that 

**==> picture [278 x 33] intentionally omitted <==**

We turn now to concrete examples and leave the calculus in the first two examples to the reader. (Integrate by parts.) 

## **Example 1.6.1.** If _X_ has an **exponential distribution** with rate 1, then 

**==> picture [121 x 27] intentionally omitted <==**

So the mean of _X_ is 1 and variance is _EX_[2] − ( _EX_ )[2] = 2 − 1[2] = 1. If we let _Y_ = _X/λ_ , then by Exercise 1.2.5, _Y_ has density _λe_[−] _[λy]_ for _y_ ≥ 0, the **exponential density** with parameter _λ_ . From (b) of Theorem 1.6.1 and (1.6.4), it follows that _Y_ has mean 1 _/λ_ and variance 1 _/λ_[2] _._ 

**Example 1.6.2.** If _X_ has a **standard normal distribution** , 

**==> picture [257 x 56] intentionally omitted <==**

If we let _σ >_ 0, _µ_ ∈ **R** , and _Y_ = _σX_ + _µ_ , then (b) of Theorem 1.6.1 and (1.6.4) imply _EY_ = _µ_ and var ( _Y_ ) = _σ_[2] . By Exercise 1.2.5, _Y_ has density 

**==> picture [145 x 13] intentionally omitted <==**

the **normal distribution** with mean _µ_ and variance _σ_[2] . 

We will next consider some discrete distributions. The first is very simple, but will be useful several times below, so we record it here. 

_1.6 Expected Value_ 

33 

**Example 1.6.3.** We say that _X_ has a **Bernoulli distribution** with parameter _p_ if _P_ ( _X_ = 1) = _p_ and _P_ ( _X_ = 0) = 1 − _p_ . Clearly, 

**==> picture [134 x 11] intentionally omitted <==**

Since _X_[2] = _X_ , we have _EX_[2] = _EX_ = _p_ and 

**==> picture [212 x 13] intentionally omitted <==**

**Example 1.6.4.** We say that _X_ has a **Poisson distribution** with parameter _λ_ if 

**==> picture [188 x 13] intentionally omitted <==**

To evaluate the moments of the Poisson random variable, we use a little inspiration to observe that for _k_ ≥ 1 

**==> picture [296 x 75] intentionally omitted <==**

where the equalities follow from (i) the fact that _j_ ( _j_ − 1) · · · ( _j_ − _k_ + 1) = 0 when _j < k_ , (ii) canceling part of the factorial, and (iii) the fact that Poisson distribution has total mass 1. Using the last formula, it follows that _EX_ = _λ_ while 

**==> picture [260 x 13] intentionally omitted <==**

**Example 1.6.5.** _N_ is said to have a **geometric distribution** with success probability _p_ ∈ (0 _,_ 1) if 

**==> picture [196 x 13] intentionally omitted <==**

_N_ is the number of independent trials needed to observe an event with probability _p_ . Differentiating the identity 

**==> picture [86 x 32] intentionally omitted <==**

and referring to Example A.5.3 for the justification gives 

**==> picture [150 x 72] intentionally omitted <==**

_Measure Theory_ 

34 

From this it follows that 

**==> picture [275 x 126] intentionally omitted <==**

## _**Exercises**_ 

**1.6.1.** Suppose _ϕ_ is strictly convex, that is, _>_ holds for _λ_ ∈ (0 _,_ 1). Show that, under the assumptions of Theorem 1.6.2, _ϕ_ ( _EX_ ) = _Eϕ_ ( _X_ ) implies _X_ = _EX_ a.s. 

**1.6.2.** Suppose _φ_ : **R** _[n]_ → **R** is convex. Imitate the proof of Theorem 1.5.1 to show 

**==> picture [171 x 11] intentionally omitted <==**

provided _E_ | _φ_ ( _X_ 1 _, . . . , Xn_ )| _<_ ∞ and _E_ | _Xi_ | _<_ ∞ for all _i_ . 

**1.6.3. Chebyshev’s inequality is and is not sharp.** (i) Show that Theorem 1.6.4 is sharp by showing that if 0 _< b_ ≤ _a_ are fixed, there is an _X_ with _EX_[2] = _b_[2] for which _P_ (| _X_ | ≥ _a_ ) = _b_[2] _/a_[2] . (ii) Show that Theorem 1.6.4 is not sharp by showing that if _X_ has 0 _< EX_[2] _<_ ∞, then 

**==> picture [131 x 17] intentionally omitted <==**

## **1.6.4. One-sided Chebyshev bound.** (i) Let _a > b >_ 0, 0 _< p <_ 1, and let _X_ have 

_P_ ( _X_ = _a_ ) = _p_ and _P_ ( _X_ = − _b_ ) = 1 − _p_ . Apply Theorem 1.6.4 to _φ_ ( _x_ ) = ( _x_ + _b_ )[2] and conclude that if _Y_ is any random variable with _EY_ = _EX_ and var ( _Y_ ) = var ( _X_ ), then _P_ ( _Y_ ≥ _a_ ) ≤ _p_ and equality holds when _Y_ = _X_ . 

(ii) Suppose _EY_ = 0, var ( _Y_ ) = _σ_[2] , and _a >_ 0. Show that _P_ ( _Y_ ≥ _a_ ) ≤ _σ_[2] _/_ ( _a_[2] + _σ_[2] ), and there is a _Y_ for which equality holds. 

## **1.6.5. Two nonexistent lower bounds.** 

Show that: (i) if _ϵ >_ 0, inf{ _P_ (| _X_ | _> ϵ_ ) : _EX_ = 0 _,_ var ( _X_ ) = 1} = 0. (ii) if _y_ ≥ 1, _σ_[2] ∈ (0 _,_ ∞), inf{ _P_ (| _X_ | _> y_ ) : _EX_ = 1 _,_ var ( _X_ ) = _σ_[2] } = 0. 

**1.6.6. A useful lower bound.** Let _Y_ ≥ 0 with _EY_[2] _<_ ∞. Apply the CauchySchwarz inequality to _Y_ 1( _Y>_ 0) and conclude 

**==> picture [111 x 13] intentionally omitted <==**

**1.6.7.** Let _�_ = (0 _,_ 1) equipped with the Borel sets and Lebesgue measure. Let _α_ ∈ (1 _,_ 2) and _Xn_ = _n[α]_ 1(1 _/_ ( _n_ +1) _,_ 1 _/n_ ) → 0 a.s. Show that Theorem 1.6.8 can be 

35 

_1.6 Expected Value_ 

applied with _h_ ( _x_ ) = _x_ and _g_ ( _x_ ) = | _x_ |[2] _[/α]_ , but the _Xn_ are not dominated by an integrable function. 

**1.6.8.** Suppose that the probability measure _µ_ has _µ_ ( _A_ ) = � _A[f]_[ (] _[x]_[)] _[ dx]_[for all] _[ A]_[ ∈] _R_ . Use the proof technique of Theorem 1.6.9 to show that for any _g_ with _g_ ≥ 0 or � | _g_ ( _x_ )| _µ_ ( _dx_ ) _<_ ∞, we have 

**==> picture [144 x 25] intentionally omitted <==**

**1.6.9. Inclusion-exclusion formula** . Let _A_ 1 _, A_ 2 _, . . . An_ be events and _A_ = ∪ _[n] i_ =1 _[A][i]_[. Prove that 1] _[A]_[=][ 1][ −][�] _[n] i_ =1[(1][ −][1] _[A] i_[). Expand out the right-hand side, then] take expected value to conclude 

**==> picture [300 x 67] intentionally omitted <==**

**1.6.10. Bonferroni inequalities.** Let _A_ 1 _, A_ 2 _, . . . An_ be events and _A_ = ∪ _[n] i_ =1 _[A][i]_[.] Show that 1 _A_ ≤[�] _[n] i_ =1[1] _[A] i_[, and so forth, and then take expected values to conclude] 

**==> picture [308 x 115] intentionally omitted <==**

In general, if we stop the inclusion-exclusion formula after an even (odd) number of sums, we get an lower (upper) bound. 

**1.6.11.** If _E_ | _X_ | _[k] <_ ∞ then for 0 _< j < k_ , _E_ | _X_ | _[j] <_ ∞, and furthermore 

**==> picture [90 x 13] intentionally omitted <==**

**1.6.12.** Apply Jensen’s inequality with _ϕ_ ( _x_ ) = _e[x]_ and _P_ ( _X_ = log _ym_ ) = _p_ ( _m_ ) to conclude that if[�] _[n] m_ =1 _[p]_[(] _[m]_[)][ =][ 1 and] _[ p]_[(] _[m]_[)] _[, y][m][>]_[ 0, then] 

**==> picture [108 x 31] intentionally omitted <==**

When _p_ ( _m_ ) = 1 _/n_ , this says the arithmetic mean exceeds the geometric mean. 

**1.6.13.** If _EX_ 1[−] _[<]_[ ∞][and] _[ X][n]_[↑] _[X]_[, then] _[ EX][n]_[↑] _[EX]_[.] 

36 

_Measure Theory_ 

**1.6.14.** Let _X_ ≥ 0 but do NOT assume _E_ (1 _/X_ ) _<_ ∞. Show 

**==> picture [263 x 17] intentionally omitted <==**

**1.6.15.** If _Xn_ ≥ 0, then _E_ ([�][∞] _n_ =0 _[X][n]_[)][ =][ �][∞] _n_ =0 _[EX][n][.]_ 

**1.6.16.** If _X_ is integrable and _An_ are disjoint sets with union _A_ , then 

**==> picture [112 x 32] intentionally omitted <==**

that is, the sum converges absolutely and has the value on the right. 

## **1.7 Product Measures, Fubini’s Theorem** 

Let ( _X, A, µ_ 1) and ( _Y, B, µ_ 2) be two _σ_ -finite measure spaces. Let 

**==> picture [171 x 11] intentionally omitted <==**

**==> picture [134 x 10] intentionally omitted <==**

Sets in _S_ are called **rectangles** . It is easy to see that _S_ is a semialgebra: 

**==> picture [189 x 11] intentionally omitted <==**

**==> picture [208 x 10] intentionally omitted <==**

Let _F_ = _A_ × _B_ be the _σ_ -algebra generated by _S._ 

**Theorem 1.7.1.** _There is a unique measure µ on F with_ 

**==> picture [115 x 11] intentionally omitted <==**

**Notation.** _µ_ is often denoted by _µ_ 1 × _µ_ 2 _._ 

_Proof._ By Theorem 1.1.4 it is enough to show that if _A_ × _B_ = + _i_ ( _Ai_ × _Bi_ ) is a finite or countable disjoint union, then 

**==> picture [128 x 24] intentionally omitted <==**

For each _x_ ∈ _A_ , let _I_ ( _x_ ) = { _i_ : _x_ ∈ _Ai_ }. _B_ = + _i_ ∈ _I_ ( _x_ ) _Bi_ , so 

**==> picture [143 x 25] intentionally omitted <==**

Integrating with respect to _µ_ 1 and using Exercise 1.5.6 gives 

**==> picture [148 x 24] intentionally omitted <==**

which proves the result. 

■ 

_1.7 Product Measures, Fubini’s Theorem_ 

37 

Using Theorem 1.7.1 and induction, it follows that if ( _�i, Fi, µi_ ), _i_ = 1 _, . . . , n_ , are _σ_ -finite measure spaces and _�_ = _�_ 1 × · · · × _�n_ , there is a unique measure _µ_ on the _σ_ -algebra _F_ generated by sets of the form _A_ 1 × · · · × _An_ , _Ai_ ∈ _Fi_ , that has 

**==> picture [148 x 31] intentionally omitted <==**

When ( _�i, Fi, µi_ ) = ( **R** _, R, λ_ ) for all _i_ , the result is Lebesgue measure on the Borel subsets of _n_ dimensional Euclidean space **R** _[n] ._ 

Returning to the case in which ( _�, F, µ_ ) is the product of two measure spaces, ( _X, A, µ_ ) and ( _Y, B, ν_ ), our next goal is to prove: 

**==> picture [353 x 46] intentionally omitted <==**

_Proof._ We will prove only the first equality, since the second follows by symmetry. Two technical things that need to be proved before we can assert that the first integral makes sense are: 

When _x_ is fixed, _y_ → _f_ ( _x, y_ ) is _B_ measurable. 

_x_ → � _Y[f]_[ (] _[x, y]_[)] _[µ]_[2][(] _[dy]_[) is] _[ A]_[ measurable.] 

We begin with the case _f_ = 1 _E_ . Let _Ex_ = { _y_ : ( _x, y_ ) ∈ _E_ } be the **cross-section** at _x._ 

**Lemma 1.7.3.** _If E_ ∈ _F then Ex_ ∈ _B._ 

_Proof._ ( _E[c]_ ) _x_ = ( _Ex_ ) _[c]_ and (∪ _iEi_ ) _x_ = ∪ _i_ ( _Ei_ ) _x_ , so if _E_ is the collection of sets _E_ for which _Ex_ ∈ _B_ , then _E_ is a _σ_ -algebra. Since _E_ contains the rectangles, the result follows. ■ 

**Lemma 1.7.4.** _If E_ ∈ _F, then g_ ( _x_ ) ≡ _µ_ 2( _Ex_ ) _is A measurable and_ 

**==> picture [80 x 26] intentionally omitted <==**

Notice that it is not obvious that the collection of sets for which the conclusion is true is a _σ_ -algebra since _µ_ ( _E_ 1 ∪ _E_ 2) = _µ_ ( _E_ 1) + _µ_ ( _E_ 2) − _µ_ ( _E_ 1 ∩ _E_ 2). Dynkin’s _π_ − _λ_ Theorem (A.1.4) was tailor-made for situations like this. 

_Proof._ If conclusions hold for _En_ and _En_ ↑ _E_ , then Theorem 1.3.5 and the monotone convergence theorem imply that they hold for _E_ . Since _µ_ 1 and _µ_ 2 are _σ_ - finite, it is enough then to prove the result for _E_ ⊂ _F_ × _G_ with _µ_ 1( _F_ ) _<_ ∞ and _µ_ 2( _G_ ) _<_ ∞, or taking _�_ = _F_ × _G_ we can suppose without loss of generality that _µ_ ( _�_ ) _<_ ∞. Let _L_ be the collection of sets _E_ for which the conclusions hold. 

_Measure Theory_ 

38 

We will now check that _L_ is a _λ_ -system. Property (i) of a _λ_ -system is trivial. (iii) follows from the first sentence in the proof. To check (ii) we observe that 

**==> picture [225 x 11] intentionally omitted <==**

and integrating over _x_ gives the second conclusion. Since _L_ contains the rectangles, a _π_ -system that generates _F_ , the desired result follows from the _π_ − _λ_ theorem. ■ 

We are now ready to prove Theorem 1.7.2 by verifying it in four increasingly general special cases. 

Case 1. If _E_ ∈ _F_ and _f_ = 1 _E_ , then (∗) follows from Lemma 1.7.4 

Case 2. Since each integral is linear in _f_ , it follows that (∗) holds for simple functions. 

Case 3. Now if _f_ ≥ 0 and we let _fn_ ( _x_ ) = ([2 _[n] f_ ( _x_ )] _/_ 2 _[n]_ ) ∧ _n_ , where [ _x_ ] = the largest integer ≤ _x_ , then the _fn_ are simple and _fn_ ↑ _f_ , so it follows from the monotone convergence theorem that (∗) holds for all _f_ ≥ 0 _._ 

Case 4. The general case now follows by writing _f_ ( _x_ ) = _f_ ( _x_ )[+] − _f_ ( _x_ )[−] and applying Case 3 to _f_[+] , _f_[−] , and | _f_ |. ■ 

To illustrate why the various hypotheses of Theorem 1.7.2 are needed, we will now give some examples where the conclusion fails. 

**Example 1.7.1.** Let _X_ = _Y_ = {1 _,_ 2 _, . . ._ } with _A_ = _B_ = all subsets and _µ_ 1 = _µ_ 2 = counting measure. For _m_ ≥ 1, let _f_ ( _m, m_ ) = 1 and _f_ ( _m_ + 1 _, m_ ) = −1, and let _f_ ( _m, n_ ) = 0 otherwise. We claim that 

**==> picture [218 x 24] intentionally omitted <==**

A picture is worth several dozen words: 

**==> picture [138 x 83] intentionally omitted <==**

In words, if we sum the columns first, the first one gives us a 1 and the others 0, while if we sum the rows each one gives us a 0. 

_1.7 Product Measures, Fubini’s Theorem_ 

39 

**Example 1.7.2.** Let _X_ = (0 _,_ 1), _Y_ = (1 _,_ ∞), both equipped with the Borel sets and Lebesgue measure. Let _f_ ( _x, y_ ) = _e_[−] _[xy]_ − 2 _e_[−][2] _[xy] ._ 

**==> picture [242 x 62] intentionally omitted <==**

The next example indicates why _µ_ 1 and _µ_ 2 must be _σ_ -finite. 

**Example 1.7.3.** Let _X_ = (0 _,_ 1) with _A_ = the Borel sets and _µ_ 1 = Lebesgue measure. Let _Y_ = (0 _,_ 1) with _B_ = all subsets and _µ_ 2 = counting measure. Let _f_ ( _x, y_ ) = 1 if _x_ = _y_ and 0 otherwise 

**==> picture [322 x 58] intentionally omitted <==**

Our last example shows that measurability is important or maybe that some of the axioms of set theory are not as innocent as they seem. 

**Example 1.7.4.** By the axiom of choice and the continuum hypothesis one can define an order relation _<_[′] on (0,1) so that { _x_ : _x <_[′] _y_ } is countable for each _y_ . Let _X_ = _Y_ = (0 _,_ 1), let _A_ = _B_ = the Borel sets and _µ_ 1 = _µ_ 2 = Lebesgue measure. Let _f_ ( _x, y_ ) = 1 if _x <_[′] _y_ , = 0 otherwise. Since { _x_ : _x <_[′] _y_ } and { _y_ : _x <_[′] _y_ } _[c]_ are countable, 

**==> picture [147 x 58] intentionally omitted <==**

## _**Exercises**_ 

**==> picture [360 x 51] intentionally omitted <==**

**Corollary.** Let _X_ = {1 _,_ 2 _, . . ._ } , _A_ = all subsets of _X_ , and _µ_ 1 = counting measure. If[�] _n_ � | _fn_ | _dµ <_ ∞, then[�] _n_ � _fn dµ_ = �� _n[f][n][ dµ]_[.] 

_Measure Theory_ 

40 

**1.7.2.** Let _g_ ≥ 0 be a measurable function on ( _X, A, µ_ ). Use Theorem 1.7.2 to conclude that 

**==> picture [323 x 27] intentionally omitted <==**

**1.7.3.** Let _F_ , _G_ be Stieltjes measure functions, and let _µ_ , _ν_ be the corresponding measures on ( **R** _, R_ ). Show that 

(i) �( _a,b_ ][{] _[F]_[(] _[y]_[)][ −] _[F]_[(] _[a]_[)][}] _[dG]_[(] _[y]_[)][ =][ (] _[µ]_[ ×] _[ ν]_[)(][{][(] _[x, y]_[) :] _[ a][< x]_[≤] _[y]_[≤] _[b]_[}][)] (ii) �( _a,b_ ] _[F]_[(] _[y]_[)] _[ dG]_[(] _[y]_[)][ +] �( _a,b_ ] _[G]_[(] _[y]_[)] _[ dF]_[(] _[y]_[)] 

**==> picture [210 x 26] intentionally omitted <==**

(iii) If _F_ = _G_ is continuous, then �( _a,b_ ][2] _[F]_[(] _[y]_[)] _[dF]_[(] _[y]_[)][ =] _[ F]_[ 2][(] _[b]_[)][ −] _[F]_[ 2][(] _[a]_[)] _[.]_ 

To see that the second term in (ii) is needed, let _F_ ( _x_ ) = _G_ ( _x_ ) = 1[0 _,_ ∞)( _x_ ) and _a <_ 0 _< b._ 

**1.7.4.** Let _µ_ be a finite measure on **R** and _F_ ( _x_ ) = _µ_ ((−∞ _, x_ ]). Show that 

**==> picture [155 x 26] intentionally omitted <==**

**1.7.5.** Show that _e_[−] _[xy]_ sin _x_ is integrable in the strip 0 _< x < a_ , 0 _< y_ . Perform the double integral in the two orders to get 

**==> picture [334 x 26] intentionally omitted <==**

and replace 1 + _y_[2] by 1 to conclude ���0 _a_[(sin] _[ x]_[)] _[/x dx]_[ −][(arctan] _[ a]_[)] �� ≤ 2 _/a_ for _a_ ≥ 1. 

**2** 

## Laws of Large Numbers 

## **2.1 Independence** 

Measure theory ends and probability begins with the definition of independence. We begin with what we hope is a familiar definition and then work our way up to a definition that is appropriate for our current setting. 

Two events _A_ and _B_ are **independent** if _P_ ( _A_ ∩ _B_ ) = _P_ ( _A_ ) _P_ ( _B_ ). 

Two random variables _X_ and _Y_ are **independent** if for all _C, D_ ∈ _R_ , 

_P_ ( _X_ ∈ _C, Y_ ∈ _D_ ) = _P_ ( _X_ ∈ _C_ ) _P_ ( _Y_ ∈ _D_ ) 

that is, the events _A_ = { _X_ ∈ _C_ } and _B_ = { _Y_ ∈ _D_ } are independent. 

Two _σ_ -fields _F_ and _G_ are **independent** if for all _A_ ∈ _F_ and _B_ ∈ _G_ the events _A_ and _B_ are independent. 

As the next exercise shows, the second definition is a special case of the third. 

**Exercise 2.1.1.** (i) Show that if _X_ and _Y_ are independent then _σ_ ( _X_ ) and _σ_ ( _Y_ ) are. (ii) Conversely, if _F_ and _G_ are independent, _X_ ∈ _F_ , and _Y_ ∈ _G_ , then _X_ and _Y_ are independent. 

The first definition is, in turn, a special case of the second. 

**Exercise 2.1.2.** (i) Show that if _A_ and _B_ are independent, then so are _A[c]_ and _B_ , _A_ and _B[c]_ , and _A[c]_ and _B[c]_ . (ii) Conclude that events _A_ and _B_ are independent if and only if their indicator random variables 1 _A_ and 1 _B_ are independent. 

In view of the fact that the first definition is a special case of the second, which is a special case of the third, we take things in the opposite order when we say what it means for several things to be independent. We begin by reducing to the case of finitely many objects. An infinite collection of objects ( _σ_ -fields, random variables, or sets) is said to be independent if every finite subcollection is. 

41 

_Laws of Large Numbers_ 

42 

_σ_ -fields _F_ 1 _, F_ 2 _, . . . , Fn_ are **independent** if whenever _Ai_ ∈ _Fi_ for _i_ = 1 _, . . . , n_ , we have 

**==> picture [109 x 32] intentionally omitted <==**

Random variables _X_ 1 _, . . . , Xn_ are **independent** if whenever _Bi_ ∈ _R_ for _i_ = 1 _, . . . , n_ we have 

**==> picture [166 x 31] intentionally omitted <==**

Sets _A_ 1 _, . . . , An_ are **independent** if whenever _I_ ⊂{1 _, . . . n_ } we have 

**==> picture [107 x 25] intentionally omitted <==**

At first glance, it might seem that the last definition does not match the other two. However, if you think about it for a minute, you will see that if the indicator variables 1 _Ai_ , 1 ≤ _i_ ≤ _n_ are independent and we take _Bi_ = {1} for _i_ ∈ _I_ , and _Bi_ = **R** for _i_ ̸∈ _I_ then the condition in the definition results. Conversely, 

**Exercise 2.1.3.** Let _A_ 1 _, A_ 2 _, . . . , An_ be independent. Show (i) _A[c]_ 1 _[, A]_[2] _[, . . . , A][n]_[are] independent; (ii) 1 _A_ 1 _, . . . ,_ 1 _An_ are independent. 

One of the first things to understand about the definition of independent events is that it is not enough to assume _P_ ( _Ai_ ∩ _Aj_ ) = _P_ ( _Ai_ ) _P_ ( _Aj_ ) for all _i_ ̸= _j_ . A sequence of events _A_ 1 _, . . . , An_ with the last property is called **pairwise independent** . It is clear that independent events are pairwise independent. The next example shows that the converse is not true. 

**Example 2.1.1.** Let _X_ 1, _X_ 2, _X_ 3 be independent random variables with 

**==> picture [141 x 10] intentionally omitted <==**

Let _A_ 1 = { _X_ 2 = _X_ 3}, _A_ 2 = { _X_ 3 = _X_ 1} and _A_ 3 = { _X_ 1 = _X_ 2}. These events are pairwise independent since if _i_ ̸= _j_ , then 

_P_ ( _Ai_ ∩ _Aj_ ) = _P_ ( _X_ 1 = _X_ 2 = _X_ 3) = 1 _/_ 4 = _P_ ( _Ai_ ) _P_ ( _Aj_ ) 

but they are not independent since 

**==> picture [239 x 11] intentionally omitted <==**

In order to show that random variables _X_ and _Y_ are independent, we have to check that _P_ ( _X_ ∈ _A_ , _Y_ ∈ _B_ ) = _P_ ( _X_ ∈ _A_ ) _P_ ( _Y_ ∈ _B_ ) for all Borel sets _A_ and _B_ . Since there are a lot of Borel sets, our next topic is 

_2.1 Independence_ 

43 

## **2.1.1** _**Sufficient Conditions for Independence**_ 

Our main result is Theorem 2.1.3. To state that result, we need a definition that generalizes all our earlier definitions. 

Collections of sets _A_ 1 _, A_ 2 _, . . . , An_ ⊂ _F_ are said to be **independent** if whenever _Ai_ ∈ _Ai_ and _I_ ⊂{1 _, . . . , n_ } we have _P_ (∩ _i_ ∈ _I Ai_ ) =[�] _i_ ∈ _I[P]_[(] _[A][i]_[)] 

If each collection is a single set, that is, _Ai_ = { _Ai_ }, this definition reduces to the one for sets. 

**Lemma 2.1.1.** _Without loss of generality we can suppose each Ai contains �. In this case the condition is equivalent to_ 

**==> picture [201 x 32] intentionally omitted <==**

_since we can set Ai_ = _� for i_ ̸∈ _I ._ 

_Proof._ If _A_ 1 _, A_ 2 _, . . . , An_ are independent and _A_[¯] _i_ = _Ai_ ∪{ _�_ } then _A_[¯] 1 _, A_[¯] 2 _, . . . ,_ ¯ ¯ _An_ are independent, since if _Ai_ ∈ _Ai_ and _I_ = { _j_ : _Aj_ = _�_ } ∩ _iAi_ = ∩ _i_ ∈ _I Ai_ . ■ 

The proof of Theorem 2.1.3 is based on Dynkin’s _π_ − _λ_ theorem. To state this result, we need two definitions. We say that _A_ is a _π_ **-system** if it is closed under intersection, that is, if _A, B_ ∈ _A_ then _A_ ∩ _B_ ∈ _A_ . We say that _L_ is a _λ_ **-system** if (i) _�_ ∈ _L_ . (ii) If _A, B_ ∈ _L_ and _A_ ⊂ _B_ , then _B_ − _A_ ∈ _L_ . (iii) If _An_ ∈ _L_ and _An_ ↑ _A_ , then _A_ ∈ _L_ . 

**Theorem 2.1.2.** _π_ − _λ_ **Theorem** _. If P is a π-system and L is a λ-system that contains P, then σ_ ( _P_ ) ⊂ _L._ 

The proof is hidden away in Section A.1 of the Appendix. 

**Theorem 2.1.3.** _Suppose A_ 1 _, A_ 2 _, . . . , An are independent and each Ai is a π- system. Then σ_ ( _A_ 1) _, σ_ ( _A_ 2) _, . . . , σ_ ( _An_ ) _are independent._ 

_Proof._ Let _A_ 2 _, . . . , An_ be sets with _Ai_ ∈ _Ai_ , let _F_ = _A_ 2 ∩· · · ∩ _An_ and let _L_ = { _A_ : _P_ ( _A_ ∩ _F_ ) = _P_ ( _A_ ) _P_ ( _F_ )}. Since _P_ ( _�_ ∩ _F_ ) = _P_ ( _�_ ) _P_ ( _F_ ), _�_ ∈ _L_ . To check (ii) of the definition of a _λ_ -system, we note that if _A, B_ ∈ _L_ with _A_ ⊂ _B_ , then ( _B_ − _A_ ) ∩ _F_ = ( _B_ ∩ _F_ ) − ( _A_ ∩ _F_ ). So, using (i) in Theorem 1.1.1, the fact _A, B_ ∈ _L_ and then (i) in Theorem 1.1.1 again: 

**==> picture [316 x 10] intentionally omitted <==**

**==> picture [191 x 10] intentionally omitted <==**

and we have _B_ − _A_ ∈ _L_ . To check (iii), let _Bk_ ∈ _L_ with _Bk_ ↑ _B_ and note that ( _Bk_ ∩ _F_ ) ↑ ( _B_ ∩ _F_ ), so using (iii) in Theorem 1.1.1, the fact that _Bk_ ∈ _L_ , and then 

_Laws of Large Numbers_ 

44 

(iii) in Theorem 1.1.1 again: 

**==> picture [271 x 16] intentionally omitted <==**

Applying the _π_ − _λ_ theorem now gives _L_ ⊃ _σ_ ( _A_ 1). It follows that if _A_ 1 ∈ _σ_ ( _A_ 1) and _Ai_ ∈ _Ai_ for 2 ≤ _i_ ≤ _n_ , then 

**==> picture [197 x 32] intentionally omitted <==**

Using Lemma 2.1.1 now, we have 

(∗) If _A_ 1 _, A_ 2 _, . . . , An_ are independent then _σ_ ( _A_ 1) _, A_ 2 _, . . . , An_ are independent. 

Applying (∗) to _A_ 2 _, . . . , An, σ_ ( _A_ 1) (which are independent since the definition is unchanged by permuting the order) shows that _σ_ ( _A_ 2) _, A_ 3 _, . . . , An_ , _σ_ ( _A_ 1) are independent, and after _n_ iterations we have the desired result. ■ 

**Remark.** The reader should note that it is not easy to show that if _A, B_ ∈ _L_ then _A_ ∩ _B_ ∈ _L_ , or _A_ ∪ _B_ ∈ _L_ , but it is easy to check that if _A, B_ ∈ _L_ with _A_ ⊂ _B_ then _B_ − _A_ ∈ _L_ . 

Having worked to establish Theorem 2.1.3, we get several corollaries. 

**Theorem 2.1.4.** _In order for X_ 1 _, . . . , Xn to be independent, it is sufficient that for all x_ 1 _, . . . , xn_ ∈ (−∞ _,_ ∞] 

**==> picture [197 x 32] intentionally omitted <==**

_Proof._ Let _Ai_ = the sets of the form { _Xi_ ≤ _xi_ }. Since 

**==> picture [171 x 10] intentionally omitted <==**

where ( _x_ ∧ _y_ ) _i_ = _xi_ ∧ _yi_ = min{ _xi, yi_ }. _Ai_ is a _π_ -system. Since we have allowed _xi_ = ∞, _�_ ∈ _Ai_ . Exercise 1.3.1 implies _σ_ ( _Ai_ ) = _σ_ ( _Xi_ ), so the result follows from Theorem 2.1.3. ■ 

The last result expresses independence of random variables in terms of their distribution functions. The next two exercises treat density functions and discrete random variables. 

**Exercise 2.1.4.** Suppose ( _X_ 1 _, . . . , Xn_ ) has density _f_ ( _x_ 1 _, x_ 2 _, . . . , xn_ ), that is 

**==> picture [231 x 26] intentionally omitted <==**

45 

_2.1 Independence_ 

If _f_ ( _x_ ) can be written as _g_ 1( _x_ 1) · · · _gn_ ( _xn_ ) where the _gm_ ≥ 0 are measurable, then _X_ 1 _, X_ 2 _, . . . , Xn_ are independent. Note that the _gm_ are not assumed to be probability densities. 

**Exercise 2.1.5.** Suppose _X_ 1 _, . . . , Xn_ are random variables that take values in countable sets _S_ 1 _, . . . , Sn_ . Then in order for _X_ 1 _, . . . , Xn_ to be independent, it is sufficient that whenever _xi_ ∈ _Si_ , 

**==> picture [198 x 31] intentionally omitted <==**

Our next goal is to prove that functions of disjoint collections of independent random variables are independent. See Theorem 2.1.6 for the precise statement. First we will prove an analogous result for _σ_ -fields. 

**Theorem 2.1.5.** _Suppose Fi,j ,_ 1 ≤ _i_ ≤ _n,_ 1 ≤ _j_ ≤ _m_ ( _i_ ) _are independent and let Gi_ = _σ_ (∪ _j Fi,j_ ) _. Then G_ 1 _, . . . , Gn are independent._ 

_Proof._ Let _Ai_ be the collection of sets of the form ∩ _j Ai,j_ where _Ai,j_ ∈ _Fi,j_ . _Ai_ is a _π_ -system that contains _�_ and contains ∪ _j Fi,j_ , so Theorem 2.1.3 implies _σ_ ( _Ai_ ) = _Gi_ are independent. ■ 

**Theorem 2.1.6.** _If for_ 1 ≤ _i_ ≤ _n,_ 1 ≤ _j_ ≤ _m_ ( _i_ ) _, Xi,j are independent and fi_ : **R** _[m]_[(] _[i]_[)] → **R** _are measurable, then fi_ ( _Xi,_ 1 _, . . . , Xi,m_ ( _i_ )) _are independent._ 

_Proof._ Let _Fi,j_ = _σ_ ( _Xi,j_ ) and _Gi_ = _σ_ (∪ _j Fi,j_ ). Since _fi_ ( _Xi,_ 1 _, . . . , Xi,m_ ( _i_ )) ∈ _Gi_ , the desired result follows from Theorem 2.1.5 and Exercise 2.1.1. ■ 

A concrete special case of Theorem 2.1.6 that we will use in a minute is: if _X_ 1 _, . . . , Xn_ are independent, then _X_ = _X_ 1 and _Y_ = _X_ 2 · · · _Xn_ are independent. Later, when we study sums _Sm_ = _X_ 1 + · · · + _Xm_ of independent random variables _X_ 1 _, . . . , Xn_ , we will use Theorem 2.1.6 to conclude that if _m < n_ then _Sn_ − _Sm_ is independent of the indicator function of the event {max1≤ _k_ ≤ _m Sk > x_ }. 

## **2.1.2** _**Independence, Distribution, and Expectation**_ 

Our next goal is to obtain formulas for the distribution and expectation of independent random variables. 

**Theorem 2.1.7.** _Suppose X_ 1 _, . . . , Xn are independent random variables and Xi has distribution µi. Then_ ( _X_ 1 _, . . . , Xn_ ) _has distribution µ_ 1 × · · · × _µn._ 

46 

_Laws of Large Numbers_ 

_Proof._ Using the definitions of (i) _A_ 1 × · · · × _An_ , (ii) independence, (iii) _µi_ , and (iv) _µ_ 1 × · · · × _µn_ , 

**==> picture [305 x 51] intentionally omitted <==**

The last formula shows that the distribution of ( _X_ 1 _, . . . , Xn_ ) and the measure _µ_ 1 × · · · × _µn_ agree on sets of the form _A_ 1 × · · · × _An_ , a _π_ -system that generates _R[n]_ . So Theorem 2.1.2 implies they must agree. ■ 

**Theorem 2.1.8.** _Suppose X and Y are independent and have distributions µ and ν. If h_ : **R**[2] → **R** _is a measurable function with h_ ≥ 0 _or E_ | _h_ ( _X, Y_ )| _<_ ∞ _, then_ 

**==> picture [166 x 25] intentionally omitted <==**

_In particular, if h_ ( _x, y_ ) = _f_ ( _x_ ) _g_ ( _y_ ) _where f, g_ : **R** → **R** _are measurable functions with f, g_ ≥ 0 _or E_ | _f_ ( _X_ )| _and E_ | _g_ ( _Y_ )| _<_ ∞ _, then_ 

**==> picture [135 x 10] intentionally omitted <==**

_Proof._ Using Theorem 1.6.9 and then Fubini’s theorem (Theorem 1.7.2), we have 

**==> picture [245 x 25] intentionally omitted <==**

To prove the second result, we start with the result when _f, g_ ≥ 0. In this case, using the first result, the fact that _g_ ( _y_ ) does not depend on _x_ , and then Theorem 1.6.9 twice, we get 

**==> picture [323 x 57] intentionally omitted <==**

Applying the result for nonnegative _f_ and _g_ to | _f_ | and | _g_ | shows _E_ | _f_ ( _X_ ) _g_ ( _Y_ )| = _E_ | _f_ ( _X_ )| _E_ | _g_ ( _Y_ )| _<_ ∞, and we can repeat the last argument to prove the desired result. ■ 

From Theorem 2.1.8, it is only a small step to 

**Theorem 2.1.9.** _If X_ 1 _, . . . , Xn are independent and have (a) Xi_ ≥ 0 _for all i, or (b) E_ | _Xi_ | _<_ ∞ _for all i, then_ 

**==> picture [103 x 33] intentionally omitted <==**

_that is, the expectation on the left exists and has the value given on the right._ 

_2.1 Independence_ 

47 

_Proof. X_ = _X_ 1 and _Y_ = _X_ 2 · · · _Xn_ are independent by Theorem 2.1.6, so taking _f_ ( _x_ ) = | _x_ | and _g_ ( _y_ ) = | _y_ |, we have _E_ | _X_ 1 · · · _Xn_ | = _E_ | _X_ 1| _E_ | _X_ 2 · · · _Xn_ |, and it follows by induction that if 1 ≤ _m_ ≤ _n_ , 

**==> picture [118 x 31] intentionally omitted <==**

If the _Xi_ ≥ 0, then | _Xi_ | = _Xi_ and the desired result follows from the special case _m_ = 1. To prove the result in general, note that the special case _m_ = 2 implies _E_ | _Y_ | = _E_ | _X_ 2 · · · _Xn_ | _<_ ∞, so using Theorem 2.1.8 with _f_ ( _x_ ) = _x_ and _g_ ( _y_ ) = _y_ shows _E_ ( _X_ 1 · · · _Xn_ ) = _EX_ 1 · _E_ ( _X_ 2 · · · _Xn_ ), and the desired result follows by induction. ■ 

**Example 2.1.2.** It can happen that _E_ ( _XY_ ) = _EX_ · _EY_ without the variables being independent. Suppose the joint distribution of _X_ and _Y_ is given by the following table: 

**==> picture [95 x 65] intentionally omitted <==**

where _a, b >_ 0, _c_ ≥ 0, and 2 _a_ + 2 _b_ + _c_ = 1. Things are arranged so that _XY_ ≡ 0. Symmetry implies _EX_ = 0 and _EY_ = 0, so _E_ ( _XY_ ) = 0 = _EXEY_ . The random variables are not independent since 

**==> picture [228 x 10] intentionally omitted <==**

Two random variables _X_ and _Y_ with _EX_[2] _, EY_[2] _<_ ∞ that have _EXY_ = _EXEY_ are said to be **uncorrelated** . The finite second moments are needed so that we know _E_ | _XY_ | _<_ ∞ by the Cauchy-Schwarz inequality. 

## **2.1.3** _**Sums of Independent Random Variables**_ 

**Theorem 2.1.10.** _If X and Y are independent, F_ ( _x_ ) = _P_ ( _X_ ≤ _x_ ) _, and G_ ( _y_ ) = _P_ ( _Y_ ≤ _y_ ) _, then_ 

**==> picture [164 x 26] intentionally omitted <==**

The integral on the right-hand side is called the **convolution** of _F_ and _G_ and is denoted _F_ ∗ _G_ ( _z_ ). The meaning of _dG_ ( _y_ ) will be explained in the proof. 

_Proof._ Let _h_ ( _x, y_ ) = 1( _x_ + _y_ ≤ _z_ ). Let _µ_ and _ν_ be the probability measures with distribution functions _F_ and _G_ . Since for fixed _y_ 

**==> picture [240 x 25] intentionally omitted <==**

_Laws of Large Numbers_ 

48 

using Theorem 2.1.8 gives 

**==> picture [259 x 57] intentionally omitted <==**

The last equality is just a change of notation. We regard _dG_ ( _y_ ) as a shorthand for “integrate with respect to the measure _ν_ with distribution function _G_ .” ■ 

To treat concrete examples, we need a special case of Theorem 2.1.10. 

**Theorem 2.1.11.** _Suppose that X with density f and Y with distribution function G are independent. Then X_ + _Y has density_ 

**==> picture [119 x 25] intentionally omitted <==**

_When Y has density g, the last formula can be written as_ 

**==> picture [123 x 25] intentionally omitted <==**

_Proof._ From Theorem 2.1.10, the definition of density function, and Fubini’s theorem (Theorem 1.7.2), which is justified since everything is nonnegative, we get 

**==> picture [299 x 59] intentionally omitted <==**

The last equation says that _X_ + _Y_ has density _h_ ( _x_ ) = � _f_ ( _x_ − _y_ ) _dG_ ( _y_ ). The second formula follows from the first when we recall the meaning of _dG_ ( _y_ ) given in the proof of Theorem 2.1.10 and use Exercise 1.6.8. ■ 

Theorem 2.1.11 plus some ugly calculus allows us to treat two standard examples. These facts should be familiar from undergraduate probability. 

**Example 2.1.3.** The **gamma density** with parameters _α_ and _λ_ is given by 

**==> picture [178 x 34] intentionally omitted <==**

where _�_ ( _α_ ) = �0∞ _[x][α]_[−][1] _[e]_[−] _[x][dx.]_ 

**Theorem 2.1.12.** _If X_ = _gamma_ ( _α, λ_ ) _and Y_ = _gamma_ ( _β, λ_ ) _are independent, then X_ + _Y is gamma_ ( _α_ + _β, λ_ ) _. Consequently if X_ 1 _, . . . Xn are independent exponential_ ( _λ_ ) _r.v.’s, then X_ 1 + · · · + _Xn, has a gamma_ ( _n, λ_ ) _distribution._ 

_2.1 Independence_ 

49 

_Proof._ Writing _fX_ + _Y_ ( _z_ ) for the density function of _X_ + _Y_ and using Theorem 2.1.11 

**==> picture [237 x 61] intentionally omitted <==**

so it suffices to show the integral is _x[α]_[+] _[β]_[−][1] _�_ ( _α_ ) _�_ ( _β_ ) _/�_ ( _α_ + _β_ ). To do this, we begin by changing variables _y_ = _xu_ , _dy_ = _x du_ to get 

**==> picture [318 x 28] intentionally omitted <==**

There are two ways to complete the proof at this point. The soft solution is to note that we have shown that the density _fX_ + _Y_ ( _x_ ) = _cα,βe_[−] _[λ] λ[α]_[+] _[β] x[α]_[+] _[β]_[−][1] where 

**==> picture [178 x 28] intentionally omitted <==**

There is only one norming constant _cα,β_ that makes this a probability distribution, so recalling the definition of the beta distribution, we must have _cα,β_ = 1 _/�_ ( _α_ + _β_ ). 

The less elegant approach for those of us who cannot remember the definition of the beta is to prove the last equality by calculus. Rewriting (2.1.1) with the right-hand side on the left, multiplying each side of by _e_[−] _[x]_ , integrating from 0 to ∞, and then using Fubini’s theorem on the right we have 

**==> picture [318 x 93] intentionally omitted <==**

which gives the first result. The second follows from the fact that a gamma(1 _, λ_ ) is an exponential with parameter _λ_ and induction. ■ 

**Example 2.1.4. Normal distribution.** In Example 1.6.2, we introduced the normal density with mean _µ_ and variance _a_ , 

**==> picture [136 x 13] intentionally omitted <==**

**Theorem 2.1.13.** _If X_ = _normal_ ( _µ, a_ ) _and Y_ = _normal_ ( _ν, b_ ) _are independent, then X_ + _Y_ = _normal_ ( _µ_ + _ν, a_ + _b_ ) _._ 

50 

_Laws of Large Numbers_ 

_Proof._ It is enough to prove the result for _µ_ = _ν_ = 0. Suppose _Y_ 1 = normal(0 _, a_ ) and _Y_ 2 = normal(0 _, b_ ). Then Theorem 2.1.11 implies 

**==> picture [195 x 26] intentionally omitted <==**

Dropping the constant in front, the integral can be rewritten as 

**==> picture [284 x 101] intentionally omitted <==**

since −{ _a/_ ( _a_ + _b_ )}[2] + { _a/_ ( _a_ + _b_ )} = _ab/_ ( _a_ + _b_ )[2] . Factoring out the term that does not depend on _x_ , the last integral 

**==> picture [265 x 68] intentionally omitted <==**

since the last integral is the normal density with parameters _µ_ = _az/_ ( _a_ + _b_ ) and _σ_[2] = _ab/_ ( _a_ + _b_ ) without its proper normalizing constant. Reintroducing the constant we dropped at the beginning, 

**==> picture [302 x 28] intentionally omitted <==**

## **2.1.4** _**Constructing Independent Random Variables**_ 

The last question that we have to address before we can study independent random variables is: do they exist? (If they don’t exist, then there is no point in studying them!) If we are given a finite number of distribution functions _Fi,_ 1 ≤ _i_ ≤ _n_ , it is easy to construct independent random variables _X_ 1 _, . . . , Xn_ with _P_ ( _Xi_ ≤ _x_ ) = _Fi_ ( _x_ ). Let _�_ = **R** _[n]_ , _F_ = _R[n]_ , _Xi_ ( _ω_ 1 _, . . . , ωn_ ) = _ωi_ (the _i_ th coordinate of _ω_ ∈ **R** _[n]_ ), and let _P_ be the measure on _R[n]_ that has 

**==> picture [309 x 10] intentionally omitted <==**

If _µi_ is the measure with distribution function _Fi_ then _P_ = _µ_ 1 × · · · × _µn_ . 

To construct an infinite sequence _X_ 1 _, X_ 2 _, . . ._ of independent random variables with given distribution functions, we want to perform the last construction on the infinite product space 

**==> picture [249 x 13] intentionally omitted <==**

51 

_2.1 Independence_ 

where **N** = {1 _,_ 2 _, . . ._ } and **N** stands for **natural numbers** . We define _Xi_ ( _ω_ ) = _ωi_ and we equip **R[N]** with the product _σ_ -field _R_ **[N]** , which is generated by the **finite dimensional sets** = sets of the form { _ω_ : _ωi_ ∈ _Bi,_ 1 ≤ _i_ ≤ _n_ } where _Bi_ ∈ _R_ . It is clear how we want to define _P_ for finite dimensional sets. To assert the existence of a unique extension to _R_ **[N]** , we use Theorem A.3.1: 

**Theorem 2.1.14. Kolmogorov’s extension theorem** _. Suppose we are given probability measures µn on_ ( **R** _[n] , R[n]_ ) _that are consistent, that is,_ 

**==> picture [296 x 11] intentionally omitted <==**

_Then there is a unique probability measure P on_ ( **R[N]** _, R_ **[N]** ) _with_ 

**==> picture [276 x 11] intentionally omitted <==**

In what follows we will need to construct sequences of random variables that take values in other measurable spaces ( _S, S_ ). Unfortunately, Theorem 2.1.14 is not valid for arbitrary measurable spaces. The first example (on an infinite product of different spaces _�_ 1 × _�_ 2 × _. . ._ ) was constructed by Andersen and Jessen (1948). (See Halmos, 1950, p. 214, or Neveu, 1965, p. 84.) For an example in which all the spaces _�i_ are the same, see Wegner (1973). Fortunately, there is a class of spaces that is adequate for all of our results and for which the generalization of Kolmogorov’s theorem is trivial. 

( _S, S_ ) is said to be **nice** if there is a 1-1 map _ϕ_ from _S_ into **R** so that _ϕ_ and _ϕ_[−][1] are both measurable. 

Such spaces are often called **standard Borel spaces** , but we already have too many things named after Borel. The next result shows that most spaces arising in applications are nice. 

**Theorem 2.1.15.** _If S is a Borel subset of a complete separable metric space M, and S is the collection of Borel subsets of S, then_ ( _S, S_ ) _is nice._ 

_Proof._ We begin with the special case _S_ = [0 _,_ 1) **[N]** with metric 

**==> picture [120 x 31] intentionally omitted <==**

If _x_ = ( _x_[1] _, x_[2] _, x_[3] _, . . ._ ), expand each component in binary _x[j]_ = _.x_ 1 _[j][x]_ 2 _[j][x]_ 3 _[j][. . .]_[ (taking] the expansion with an infinite number of 0’s). Let 

**==> picture [162 x 14] intentionally omitted <==**

To treat the general case, we observe that by letting 

**==> picture [142 x 10] intentionally omitted <==**

52 

_Laws of Large Numbers_ 

(for more details, see Exercise 2.1.6), we can suppose that the metric has _d_ ( _x, y_ ) _<_ 1 for all _x, y_ . Let _q_ 1 _, q_ 2 _, . . ._ be a countable dense set in S. Let 

**==> picture [142 x 10] intentionally omitted <==**

_ψ_ : _S_ → [0 _,_ 1) _[N]_ is continuous and 1-1. _ϕo_ ◦ _ψ_ gives the desired mapping. ■ 

**Exercise 2.1.6.** Let _ρ_ ( _x, y_ ) be a metric. (i) Suppose _h_ is differentiable with _h_ (0) = 0, _h_[′] ( _x_ ) _>_ 0 for _x >_ 0, and _h_[′] ( _x_ ) decreasing on [0 _,_ ∞). Then _h_ ( _ρ_ ( _x, y_ )) is a metric. (ii) _h_ ( _x_ ) = _x/_ ( _x_ + 1) satisfies the hypotheses in (i). 

**Caveat emptor.** The proof above is somewhat light when it comes to details. For a more comprehensive discussion, see Section 13.1 of Dudley (1989). An interesting consequence of the analysis there is that for Borel subsets of a complete separable metric space the continuum hypothesis is true: that is, all sets are either finite, countably infinite, or have the cardinality of the real numbers. 

## _**Exercises**_ 

**2.1.7.** Let _�_ = (0 _,_ 1), _F_ = Borel sets, _P_ = Lebesgue measure. _Xn_ ( _ω_ ) = sin(2 _πnω_ ), _n_ = 1 _,_ 2 _, . . ._ are uncorrelated but not independent. 

**2.1.8.** (i) Show that if _X_ and _Y_ are independent with distributions _µ_ and _ν_ , then 

**==> picture [163 x 25] intentionally omitted <==**

(ii) Conclude that if _X_ has continuous distribution, _P_ ( _X_ = _Y_ ) = 0. 

**2.1.9.** Prove directly from the definition that if _X_ and _Y_ are independent and _f_ and _g_ are measurable functions, then _f_ ( _X_ ) and _g_ ( _Y_ ) are independent. 

**2.1.10.** Let _K_ ≥ 3 be a prime and let _X_ and _Y_ be independent random variables that are uniformly distributed on {0 _,_ 1 _, . . . , K_ − 1}. For 0 ≤ _n < K_ , let _Zn_ = _X_ + _nY_ mod _K_ . Show that _Z_ 0 _, Z_ 1 _, . . . , ZK_ −1 are **pairwise independent** , that is, each pair is independent. They are not independent because if we know the values of two of the variables, then we know the values of all the variables. 

**2.1.11.** Find four random variables taking values in {−1 _,_ 1} so that any three are independent but all four are not. Hint: Consider products of independent random variables. 

**2.1.12.** Let _�_ = {1 _,_ 2 _,_ 3 _,_ 4}, _F_ = all subsets of _�_ , and _P_ ({ _i_ }) = 1 _/_ 4. Give an example of two collections of sets _A_ 1 and _A_ 2 that are independent but whose generated _σ_ -fields are not. 

53 

_2.2 Weak Laws of Large Numbers_ 

**2.1.13.** Show that if _X_ and _Y_ are independent, integer-valued random variables, then 

**==> picture [213 x 24] intentionally omitted <==**

**2.1.14.** In Example 1.6.4, we introduced the Poisson distribution with parameter _λ_ , which is given by _P_ ( _Z_ = _k_ ) = _e_[−] _[λ] λ[k] /k_ ! for _k_ = 0 _,_ 1 _,_ 2 _, . . ._ Use the previous exercise to show that if _X_ = Poisson( _λ_ ) and _Y_ = Poisson( _µ_ ) are independent, then _X_ + _Y_ = Poisson( _λ_ + _µ_ ). 

**2.1.15.** _X_ is said to have a Binomial( _n, p_ ) distribution if 

**==> picture [150 x 28] intentionally omitted <==**

(i) Show that if _X_ = Binomial( _n, p_ ) and _Y_ = Binomial( _m, p_ ) are independent, then _X_ + _Y_ = Binomial( _n_ + _m, p_ ). (ii) Look at Example 1.6.3 and use induction to conclude that the sum of _n_ independent Bernoulli( _p_ ) random variables is Binomial( _n, p_ ). 

**2.1.16.** It should not be surprising that the distribution of _X_ + _Y_ can be _F_ ∗ _G_ without the random variables being independent. Suppose _X, Y_ ∈{0 _,_ 1 _,_ 2} and take each value with probability 1/3. (a) Find the distribution of _X_ + _Y_ assuming _X_ and _Y_ are independent. (b) Find all the joint distributions ( _X, Y_ ) so that the distribution of _X_ + _Y_ is the same as the answer to (a). 

**2.1.17.** Let _X, Y_ ≥ 0 be independent with distribution functions _F_ and _G_ . Find the distribution function of _XY_ . 

**2.1.18.** If we want an infinite sequence of coin tossings, we do not have to use Kolmogorov’s theorem. Let _�_ be the unit interval (0,1) equipped with the Borel sets _F_ and Lebesgue measure P. Let _Yn_ ( _ω_ ) = 1 if [2 _[n] ω_ ] is odd and 0 if [2 _[n] ω_ ] is even. Show that _Y_ 1 _, Y_ 2 _, . . ._ are independent with _P_ ( _Yk_ = 0) = _P_ ( _Yk_ = 1) = 1 _/_ 2. 

## **2.2 Weak Laws of Large Numbers** 

In this section, we will prove several “weak laws of large numbers.” The first order of business is to define the mode of convergence that appears in the conclusions of the theorems. We say that _Yn_ converges to _Y_ **in probability** if for all _ϵ >_ 0, _P_ (| _Yn_ − _Y_ | _> ϵ_ ) → 0 as _n_ →∞. 

## **2.2.1** _**L**_ **[2]** _**Weak Laws**_ 

Our first set of weak laws come from computing variances and using Chebyshev’s inequality. Extending a definition given in Example 2.1.2 for two random variables, 

54 

_Laws of Large Numbers_ 

a family of random variables _Xi_ , _i_ ∈ _I_ with _EXi_[2] _[<]_[ ∞][is said to be] **[ uncorrelated]** if we have 

**==> picture [176 x 12] intentionally omitted <==**

The key to our weak law for uncorrelated random variables, Theorem 2.2.3, is: 

**==> picture [343 x 33] intentionally omitted <==**

_where var_ ( _Y_ ) = _the variance of Y._ 

_Proof._ Let _µi_ = _EXi_ and _Sn_ =[�] _[n] i_ =1 _[X][i]_[. Since] _[ ES][n]_[=][ �] _[n] i_ =1 _[µ][i]_[, using the defini-] tion of the variance, writing the square of the sum as the product of two copies of the sum, and then expanding, we have 

**==> picture [283 x 125] intentionally omitted <==**

where in the last equality we have separated out the diagonal terms _i_ = _j_ and used the fact that the sum over 1 ≤ _i < j_ ≤ _n_ is the same as the sum over 1 ≤ _j < i_ ≤ _n_ . 

The first sum is var ( _X_ 1) + · · · + var ( _Xn_ ), so we want to show that the second sum is zero. To do this, we observe 

**==> picture [280 x 31] intentionally omitted <==**

since _Xi_ and _Xj_ are uncorrelated. ■ 

In words, Theorem 2.2.1 says that for uncorrelated random variables, the variance of the sum is the sum of the variances. The second ingredient in our proof of Theorem 2.2.3 is the following consequence of (1.6.4): 

**==> picture [93 x 13] intentionally omitted <==**

The third and final ingredient is 

**==> picture [308 x 11] intentionally omitted <==**

_Proof._ Chebyshev’s inequality, Theorem 1.6.4, with _ϕ_ ( _x_ ) = _x[p]_ and _X_ = | _Zn_ | implies that if _ϵ >_ 0 then _P_ (| _Zn_ | ≥ _ϵ_ ) ≤ _ϵ_[−] _[p] E_ | _Zn_ | _[p]_ → 0. ■ 

55 

_2.2 Weak Laws of Large Numbers_ 

We can now easily prove 

**Theorem 2.2.3.** _L_[2] **weak law.** _Let X_ 1 _, X_ 2 _, . . . be uncorrelated random variables with EXi_ = _µ and var_ ( _Xi_ ) ≤ _C <_ ∞ _. If Sn_ = _X_ 1 + · · · + _Xn then as n_ →∞ _, Sn/n_ → _µ in L_[2] _and in probability._ 

_Proof._ To prove _L_[2] convergence, observe that _E_ ( _Sn/n_ ) = _µ_ , so 

**==> picture [330 x 24] intentionally omitted <==**

To conclude there is also convergence in probability, we apply the Lemma 2.2.2 to _Zn_ = _Sn/n_ − _µ_ . ■ 

The most important special case of Theorem 2.2.3 occurs when _X_ 1 _, X_ 2 _, . . ._ are independent random variables that all have the same distribution. In the jargon, they are **independent and identically distributed** , or **i.i.d.** for short. Theorem 2.2.3 tells us in this case that if _EXi_[2] _[<]_[ ∞][,][then] _[S][n][/n]_[converges][to] _[µ]_[ =] _[ EX][i]_[in] probability as _n_ →∞. In Theorem 2.2.9 below, we will see that _E_ | _Xi_ | _<_ ∞ is sufficient for the last conclusion, but for the moment we will concern ourselves with consequences of the weaker result. 

Our first application is to a situation that on the surface has nothing to do with randomness. 

**Example 2.2.1. Polynomial approximation** . Let _f_ be a continuous function on [0,1], and let 

**==> picture [311 x 31] intentionally omitted <==**

be the **Bernstein polynomial of degree** _n_ associated with _f_ . Then as _n_ →∞ 

**==> picture [116 x 19] intentionally omitted <==**

_Proof._ First observe that if _Sn_ is the sum of _n_ independent random variables with _P_ ( _Xi_ = 1) = _p_ and _P_ ( _Xi_ = 0) = 1 − _p_ , then _EXi_ = _p_ , var ( _Xi_ ) = _p_ (1 − _p_ ) and 

**==> picture [152 x 27] intentionally omitted <==**

so _Ef_ ( _Sn/n_ ) = _fn_ ( _p_ ). Theorem 2.2.3 tells us that as _n_ →∞, _Sn/n_ → _p_ in probability. The last two observations motivate the definition of _fn_ ( _p_ ), but to prove the desired conclusion we have to use the proof of Theorem 2.2.3 rather than the result itself. 

56 

_Laws of Large Numbers_ 

Combining the proof of Theorem 2.2.3 with our formula for the variance of _Xi_ and the fact that _p_ (1 − _p_ ) ≤ 1 _/_ 4 when _p_ ∈ [0 _,_ 1], we have 

**==> picture [244 x 24] intentionally omitted <==**

To conclude now that _Ef_ ( _Sn/n_ ) → _f_ ( _p_ ), let _M_ = sup _x_ ∈[0 _,_ 1] | _f_ ( _x_ )|, let _ϵ >_ 0, and pick _δ >_ 0 so that if | _x_ − _y_ | _< δ_ then | _f_ ( _x_ ) − _f_ ( _y_ )| _< ϵ_ . (This is possible since a continuous function is uniformly continuous on each bounded interval.) Now, using Jensen’s inequality, Theorem 1.6.2, gives 

**==> picture [323 x 11] intentionally omitted <==**

Letting _n_ →∞, we have lim sup _n_ →∞ | _Ef_ ( _Sn/n_ ) − _f_ ( _p_ )| ≤ _ϵ_ , but _ϵ_ is arbitrary so this gives the desired result. ■ 

Our next result is for comic relief. 

**Example 2.2.2. A high-dimensional cube is almost the boundary of a ball.** Let _X_ 1 _, X_ 2 _, . . ._ be independent and uniformly distributed on (−1 _,_ 1). Let _Yi_ = _Xi_[2][,] which are independent since they are functions of independent random variables. _EYi_ = 1 _/_ 3 and var ( _Yi_ ) ≤ _EYi_[2][≤][1, so Theorem][ 2.2.3][ implies] 

**==> picture [243 x 14] intentionally omitted <==**

Let _An,ϵ_ ={ _x_ ∈ **R** _[n]_ :(1− _ϵ_ ) ~~[√]~~ _n/_ 3 _<_ | _x_ | _<_ (1 + _ϵ_ )[√] _n/_ 3} where | _x_ |= ( _x_ 1[2][+ · · · +] _xn_[2][)][1] _[/]_[2][.][If][we][let][|] _[S]_[|][denote][the][Lebesgue][measure][of] _[S]_[,][then][the][last][conclu-] sion implies that for any _ϵ >_ 0, | _An,ϵ_ ∩ (−1 _,_ 1) _[n]_ | _/_ 2 _[n]_ → 1, or, in words, most of the volume of the cube (−1 _,_ 1) _[n]_ comes from _An,ϵ_ , which is almost the boundary of the ball of radius ~~[√]~~ _n/_ 3. 

## **2.2.2** _**Triangular Arrays**_ 

Many classical limit theorems in probability concern arrays _Xn,k_ , 1 ≤ _k_ ≤ _n_ of random variables and investigate the limiting behavior of their row sums _Sn_ = _Xn,_ 1 + · · · + _Xn,n_ . In most cases, we assume that the random variables on each row are independent, but for the next trivial (but useful) result, we do not need that assumption. Indeed, here _Sn_ can be any sequence of random variables. 

**==> picture [293 x 13] intentionally omitted <==**

**==> picture [144 x 26] intentionally omitted <==**

_Proof._ Our assumptions imply _E_ (( _Sn_ − _µn_ ) _/bn_ )[2] = _bn_[−][2][var (] _[S][n]_[)][ →][0,][so][the] desired conclusion follows from Lemma 2.2.2. ■ 

57 

_2.2 Weak Laws of Large Numbers_ 

We will now give three applications of Theorem 2.2.4. For these three examples, the following calculation is useful: 

**==> picture [239 x 72] intentionally omitted <==**

**Example 2.2.3. Coupon collector’s problem.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. uniform on {1 _,_ 2 _, . . . , n_ }. To motivate the name, think of collecting baseball cards (or coupons). Suppose that the _i_ th item we collect is chosen at random from the set of possibilities and is independent of the previous choices. Let _τk[n]_[=][ inf][{] _[m]_[ :][ |{] _[X]_[1] _[, . . . , X][m]_[}| =] _[ k]_[}] be the first time we have _k_ different items. In this problem, we are interested in the asymptotic behavior of _Tn_ = _τn[n]_[, the time to collect a complete set. It is easy to] see that _τ[n]_ 1[=][ 1. To make later formulas work out nicely, we will set] _[ τ][ n]_ 0[=][ 0. For] 1 ≤ _k_ ≤ _n_ , _Xn,k_ ≡ _τk[n]_[−] _[τ] k[ n]_ −1[represents the time to get a choice different from our] first _k_ − 1, so _Xn,k_ has a geometric distribution with parameter 1 − ( _k_ − 1) _/n_ and is independent of the earlier waiting times _Xn,j_ , 1 ≤ _j < k_ . Example 1.6.5 tells us that if _X_ has a geometric distribution with parameter _p_ , then _EX_ = 1 _/p_ and var ( _X_ ) ≤ 1 _/p_[2] . Using the linearity of expected value, bounds on[�] _[n] m_ =1[1] _[/m]_[in] (2.2.1), and Theorem 2.2.1, we see that 

**==> picture [263 x 73] intentionally omitted <==**

Taking _bn_ = _n_ log _n_ and using Theorem 2.2.4, it follows that 

**==> picture [177 x 28] intentionally omitted <==**

and hence _Tn/_ ( _n_ log _n_ ) → 1 in probability. 

For a concrete example, take _n_ = 365, that is, we are interested in the number of people we need to meet until we have seen someone with every birthday. In this case the limit theorem says it will take about 365 log 365 = 2153 _._ 46 tries to get a complete set. Note that the number of trials is 5.89 times the number of birthdays. 

**Example 2.2.4. Random permutations.** Let _�n_ consist of the _n_ ! permutations (i.e., one-to-one mappings from {1 _, . . . , n_ } onto {1 _, . . . , n_ }) and make this into a probability space by assuming all the permutations are equally likely. This application of the weak law concerns the cycle structure of a random permutation _π_ , so we begin by describing the decompostion of a permutation into cycles. Consider the sequence 1 _, π_ (1) _, π_ ( _π_ (1)) _, . . ._ Eventually, _π[k]_ (1) = 1. When it does, we say the 

58 

_Laws of Large Numbers_ 

first cycle is completed and has length _k_ . To start the second cycle, we pick the smallest integer _i_ not in the first cycle and look at _i, π_ ( _i_ ) _, π_ ( _π_ ( _i_ )) _, . . ._ until we come back to _i_ . We repeat the construction until all the elements are accounted for. For example, if the permutation is 

**==> picture [168 x 24] intentionally omitted <==**

then the cycle decomposition is (136) (2975) (48). 

Let _Xn,k_ = 1 if a right parenthesis occurs after the _k_ th number in the decomposition, _Xn,k_ = 0 otherwise and let _Sn_ = _Xn,_ 1 + · · · + _Xn,n_ = the number of cycles. (In the example, _X_ 9 _,_ 3 = _X_ 9 _,_ 7 = _X_ 9 _,_ 9 = 1, and the other _X_ 9 _,m_ = 0.) I claim that 

**==> picture [328 x 16] intentionally omitted <==**

Intuitively, this is true since, independent of what has happened so far, there are _n_ − _j_ + 1 values that have not appeared in the range, and only one of them will complete the cycle. 

_Proof._ To prove this, it is useful to generate the permutation in a special way. Let _i_ 1 = 1. Pick _j_ 1 at random from {1 _, . . . , n_ } and let _π_ ( _i_ 1) = _j_ 1. If _j_ 1 ̸= 1, let _i_ 2 = _j_ 1. If _j_ 1 = 1, let _i_ 2 = 2. In either case, pick _j_ 2 at random from {1 _, . . . , n_ } −{ _j_ 1}. In general, if _i_ 1 _, j_ 1 _, . . . , ik_ −1 _, jk_ −1 have been selected and we have set _π_ ( _iℓ_ ) = _jℓ_ for 1 ≤ _ℓ< k_ , then (a) if _jk_ −1 ∈{ _i_ 1 _, . . . , ik_ −1} so a cycle has just been completed, we let _ik_ = inf({1 _, . . . , n_ } −{ _i_ 1 _, . . . , ik_ −1}) and (b) if _jk_ −1 ∈{ _/ i_ 1 _, . . . , ik_ −1}, we let _ik_ = _jk_ −1. In either case we pick _jk_ at random from {1 _, . . . , n_ } −{ _j_ 1 _, . . . , jk_ −1} and let _π_ ( _ik_ ) = _jk._ 

The construction above is tedious to write out, or to read, but now I can claim with a clear conscience that _Xn,_ 1 _, . . . , Xn,n_ are independent and _P_ ( _Xn,k_ = 1) = 1 _/_ ( _n_ − _j_ + 1) because when we pick _jk_ , there are _n_ − _j_ + 1 values in {1 _, . . . , n_ } − { _j_ 1 _, . . . , jk_ −1} and only one of them will complete the cycle. ■ 

To check the conditions of Theorem 2.2.4, now note 

**==> picture [277 x 52] intentionally omitted <==**

where the results on the second line follow from Theorem 2.2.1, the fact that var ( _Y_ ) ≤ _EY_[2] , and _Xn,k_[2][=] _[ X][n,k]_[.][Now] _[ES][n]_[∼][log] _[ n]_[,][so][if] _[b][n]_[=][ (log] _[ n]_[)] _[.]_[5][+] _[ϵ]_[with] _ϵ >_ 0, the conditions of Theorem 2.2.4 are satisfied and it follows that 

**==> picture [169 x 28] intentionally omitted <==**

59 

_2.2 Weak Laws of Large Numbers_ 

Taking _ϵ_ = 0 _._ 5, we have that _Sn/_ log _n_ → 1 in probability, but (∗) says more. We will see in Example 3.4.6 that (∗) is false if _ϵ_ = 0 _._ 

**Example 2.2.5. An occupancy problem** . Suppose we put _r_ balls at random in _n_ boxes, that is, all _n[r]_ assignments of balls to boxes have equal probability. Let _Ai_ be the event that the _i_ th box is empty and _Nn_ = the number of empty boxes. It is easy to see that 

**==> picture [243 x 11] intentionally omitted <==**

A little calculus (take logarithms) shows that if _r/n_ → _c_ , _ENn/n_ → _e_[−] _[c]_ . (For a proof, see Lemma 3.1.1.) To compute the variance of _Nn_ , we observe that 

**==> picture [202 x 37] intentionally omitted <==**

var ( _Nn_ ) = _ENn_[2][−][(] _[EN][n]_[)][2][=] � _P_ ( _Ak_ ∩ _Am_ ) − _P_ ( _Ak_ ) _P_ ( _Am_ ) 1≤ _k,m_ ≤ _n_ 

**==> picture [311 x 13] intentionally omitted <==**

The first term comes from _k_ ̸= _m_ and the second from _k_ = _m_ . Since (1 − 2 _/n_ ) _[r]_ → _e_[−][2] _[c]_ and (1 − 1 _/n_ ) _[r]_ → _e_[−] _[c]_ , it follows easily from the last formula that var ( _Nn/n_ ) = var ( _Nn_ ) _/n_[2] → 0. Taking _bn_ = _n_ in Theorem 2.2.4 now we have 

**==> picture [130 x 11] intentionally omitted <==**

**==> picture [79 x 9] intentionally omitted <==**

To truncate a random variable _X_ at level _M_ means to consider 

**==> picture [158 x 34] intentionally omitted <==**

To extend the weak law to random variables without a finite second moment, we will truncate and then use Chebyshev’s inequality. We begin with a very general but also very useful result. Its proof is easy because we have assumed what we need for the proof. Later we will have to work a little to verify the assumptions in special cases, but the general result serves to identify the essential ingredients in the proof. 

**Theorem 2.2.6. Weak law for triangular arrays.** _For each n let Xn,k,_ 1 ≤ _k_ ≤ _n, be independent. Let bn >_ 0 _with bn_ →∞ _, and let X_[¯] _n,k_ = _Xn,k_ 1(| _Xn,k_ |≤ _bn_ ) _. Suppose that as n_ →∞ 

_(i)_[�] _[n] k_ =1 _[P]_[(][|] _[X][n,k]_[|] _[ > b][n]_[)][ →][0] _[, and] (ii) bn_[−][2] � _nk_ =1 _[E][X]_[¯] _n,k_[2][→][0] _[.]_ 

60 

_Laws of Large Numbers_ 

_If we let Sn_ = _Xn,_ 1 + · · · + _Xn,n and put an_ =[�] _[n] k_ =1 _[E][X]_[¯] _[n,k][, then]_ 

**==> picture [143 x 11] intentionally omitted <==**

_Proof._ Let _S_[¯] _n_ = _X_[¯] _n,_ 1 + · · · + _X_[¯] _n,n_ . Clearly, 

**==> picture [258 x 28] intentionally omitted <==**

To estimate the first term, we note that 

**==> picture [291 x 31] intentionally omitted <==**

by (i). For the second term, we note that Chebyshev’s inequality, _an_ = _ES_[¯] _n_ , Theorem 2.2.1, and var ( _X_ ) ≤ _EX_[2] imply 

**==> picture [359 x 89] intentionally omitted <==**

From Theorem 2.2.6, we get the following result for a single sequence. 

**Theorem 2.2.7. Weak law of large numbers.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with_ 

**==> picture [147 x 10] intentionally omitted <==**

_Let Sn_ = _X_ 1 + · · · + _Xn and let µn_ = _E_ ( _X_ 11(| _X_ 1|≤ _n_ )) _. Then Sn/n_ − _µn_ → 0 _in probability._ 

**Remark.** The assumption in the theorem is necessary for the existence of constants _an_ so that _Sn/n_ − _an_ → 0. See Feller, Vol. II (1971), pp. 234–6, for a proof. 

_Proof._ We will apply Theorem 2.2.6 with _Xn,k_ = _Xk_ and _bn_ = _n_ . To check (i), we note 

**==> picture [179 x 31] intentionally omitted <==**

by assumption. To check (ii), we need to show _n_[−][2] · _nEX_[¯] _n,_[2] 1[→][0. To do this, we] need the following result, which will be useful several times below. 

**==> picture [329 x 14] intentionally omitted <==**

61 

_2.2 Weak Laws of Large Numbers_ 

_Proof._ Using the definition of expected value, Fubini’s theorem (for nonnegative random variables), and then calculating the resulting integrals gives 

**==> picture [307 x 93] intentionally omitted <==**

which is the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

Returning to the proof of Theorem 2.2.7, we observe that Lemma 2.2.8 and the fact that _X_[¯] _n,_ 1 = _X_ 11(| _X_ 1|≤ _n_ ) imply 

**==> picture [271 x 26] intentionally omitted <==**

since _P_ (| _X_[¯] _n,_ 1| _> y_ ) = 0 for _y_ ≥ _n_ and = _P_ (| _X_ 1| _> y_ ) − _P_ (| _X_ 1| _> n_ ) for _y_ ≤ _n_ . We claim that _yP_ (| _X_ 1| _> y_ ) → 0 implies 

**==> picture [194 x 27] intentionally omitted <==**

as _n_ →∞. Intuitively, this holds since the right-hand side is the average of _g_ ( _y_ ) = 2 _yP_ (| _X_ 1| _> y_ ) over [0 _, n_ ] and _g_ ( _y_ ) → 0 as _y_ →∞. To spell out the details, note that 0 ≤ _g_ ( _y_ ) ≤ 2 _y_ and _g_ ( _y_ ) → 0 as _y_ →∞, so we must have _M_ = sup _g_ ( _y_ ) _<_ ∞. If we let _ϵK_ = sup{ _g_ ( _y_ ) : _y > K_ }, then by considering the integrals over [0 _, K_ ] and [ _K, n_ ] separately 

**==> picture [195 x 26] intentionally omitted <==**

Dividing by _n_ and letting _n_ →∞, we have 

**==> picture [169 x 26] intentionally omitted <==**

Since _K_ is arbitrary and _ϵK_ → 0 as _K_ →∞, the desired result follows. ■ 

Finally, we have the weak law in its most familiar form. 

**Theorem 2.2.9.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with E_ | _Xi_ | _<_ ∞ _. Let Sn_ = _X_ 1 + · · · + _Xn and let µ_ = _EX_ 1 _. Then Sn/n_ → _µ in probability._ 

**Remark.** Applying Lemma 2.2.8 with _p_ = 1 − _ϵ_ and _ϵ >_ 0, we see that _xP_ (| _X_ 1| _> x_ ) → 0 implies _E_ | _X_ 1|[1][−] _[ϵ] <_ ∞, so the assumption in is not much 

62 

_Laws of Large Numbers_ 

_Proof._ Two applications of the dominated convergence theorem imply 

**==> picture [229 x 31] intentionally omitted <==**

Using Theorem 2.2.7, we see that if _ϵ >_ 0 then _P_ (| _Sn/n_ − _µn_ | _> ϵ/_ 2) → 0. Since _µn_ → _µ_ , it follows that _P_ (| _Sn/n_ − _µ_ | _> ϵ_ ) → 0. ■ 

**Example 2.2.6.** For an example where the weak law does not hold, suppose _X_ 1 _, X_ 2 _, . . ._ are independent and have a **Cauchy distribution** : 

**==> picture [129 x 27] intentionally omitted <==**

As _x_ →∞, 

**==> picture [257 x 26] intentionally omitted <==**

From the necessity of the condition above, we can conclude that there is no sequence of constants _µn_ so that _Sn/n_ − _µn_ → 0. We will see later that _Sn/n_ always has the same distribution as _X_ 1. (See Exercise 3.3.8.) 

As the next example shows, we can have a weak law in some situations in which _E_ | _X_ | = ∞. 

**Example 2.2.7. The “St. Petersburg paradox.”** Let _X_ 1 _, X_ 2 _, . . ._ be independent random variables with 

**==> picture [136 x 13] intentionally omitted <==**

In words, you win 2 _[j]_ dollars if it takes _j_ tosses to get a heads. The paradox here is that _EX_ 1 = ∞, but you clearly wouldn’t pay an infinite amount to play this game. An application of Theorem 2.2.6 will tell us how much we should pay to play the game _n_ times. 

In this example, _Xn,k_ = _Xk_ . To apply Theorem 2.2.6, we have to pick _bn_ . To do this, we are guided by the principle that in checking (ii) we want to take _bn_ as small as we can and have (i) hold. With this in mind, we observe that if _m_ is an integer, 

**==> picture [147 x 33] intentionally omitted <==**

Let _m_ ( _n_ ) = log2 _n_ + _K_ ( _n_ ) where _K_ ( _n_ ) →∞ and is chosen so that _m_ ( _n_ ) is an integer (and hence the displayed formula is valid). Letting _bn_ = 2 _[m]_[(] _[n]_[)] , we have 

**==> picture [193 x 13] intentionally omitted <==**

63 

_2.2 Weak Laws of Large Numbers_ 

proving (i). To check (ii), we observe that if _X_[¯] _n,k_ = _Xk_ 1(| _Xk_ |≤ _bn_ ) then 

**==> picture [199 x 35] intentionally omitted <==**

So the expression in (ii) is smaller than 2 _n/bn_ , which → 0 since 

**==> picture [166 x 13] intentionally omitted <==**

The last two steps are to evaluate _an_ and to apply Theorem 2.2.6. 

**==> picture [124 x 35] intentionally omitted <==**

so _an_ = _nm_ ( _n_ ). We have _m_ ( _n_ ) = log _n_ + _K_ ( _n_ ) (here and until the end of the example all logs are base 2), so if we pick _K_ ( _n_ ) _/_ log _n_ → 0, then _an/n_ log _n_ → 1 as _n_ →∞. Using Theorem 2.2.6 now, we have 

**==> picture [131 x 24] intentionally omitted <==**

If we suppose that _K_ ( _n_ ) ≤ log log _n_ for large _n_ , then the last conclusion holds with the denominator replaced by _n_ log _n_ , and it follows that _Sn/_ ( _n_ log _n_ ) → 1 in probability. 

Returning to our original question, we see that a fair price for playing _n_ times is $ log2 _n_ per play. When _n_ = 1024, this is $10 per play. Nicolas Bernoulli wrote in 1713, “There ought not to exist any even halfway sensible person who would not sell the right of playing the game for 40 ducates (per play).” If the wager were 1 ducat, one would need 2[40] ≈ 10[12] plays to start to break even. 

## _**Exercises**_ 

**2.2.1.** Let _X_ 1 _, X_ 2 _, . . ._ be uncorrelated with _EXi_ = _µi_ and var ( _Xi_ ) _/i_ → 0 as _i_ → ∞. Let _Sn_ = _X_ 1 + · · · + _Xn_ and _νn_ = _ESn/n_ then as _n_ →∞, _Sn/n_ − _νn_ → 0 in _L_[2] and in probability. 

**2.2.2.** The _L_[2] weak law generalizes immediately to certain dependent sequences. Suppose _EXn_ = 0 and _EXnXm_ ≤ _r_ ( _n_ − _m_ ) for _m_ ≤ _n_ (no absolute value on the left-hand side!) with _r_ ( _k_ ) → 0 as _k_ →∞. Show that ( _X_ 1 + · · · + _Xn_ ) _/n_ → 0 in probability. 

**2.2.3. Monte Carlo integration** . (i) Let _f_ be a measurable function on [0 _,_ 1] with 1 _[<]_[ ∞][.][Let] _[U]_[1] _[, U]_[2] _[, . . .]_[be][independent][and][uniformly][distributed][on] �0[|] _[f]_[ (] _[x]_[)][|] _[dx]_ [0 _,_ 1], and let 

**==> picture [142 x 13] intentionally omitted <==**

1 1 Show that _In_ → _I_ ≡ �0 _[f][dx]_[ in probability. (ii) Suppose] �0[|] _[f]_[ (] _[x]_[)][|][2] _[ dx][<]_[ ∞][. Use] Chebyshev’s inequality to estimate _P_ (| _In_ − _I_ | _> a/n_[1] _[/]_[2] ). 

64 

_Laws of Large Numbers_ 

**2.2.4.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xi_ = (−1) _[k] k_ ) = _C/k_[2] log _k_ for _k_ ≥ 2 where _C_ is chosen to make the sum of the probabilities = 1. Show that _E_ | _Xi_ | = ∞, but there is a finite constant _µ_ so that _Sn/n_ → _µ_ in probability. 

**2.2.5.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xi > x_ ) = _e/x_ log _x_ for _x_ ≥ _e_ . Show that _E_ | _Xi_ | = ∞, but there is a sequence of constants _µn_ →∞ so that _Sn/n_ − _µn_ → 0 in probability. 

**2.2.6.** (i) Show that if _X_ ≥ 0 is integer valued _EX_ =[�] _n_ ≥1 _[P]_[(] _[X]_[≥] _[n]_[). (ii) Find a] similar expression for _EX_[2] _._ 

**2.2.7.** Generalize Lemma 2.2.8 to conclude that if _H_ ( _x_ ) = �(−∞ _,x_ ] _[h]_[(] _[y]_[)] _[ dy]_[with] _h_ ( _y_ ) ≥ 0, then 

**==> picture [153 x 27] intentionally omitted <==**

An important special case is _H_ ( _x_ ) = exp( _θx_ ) with _θ >_ 0 _._ 

**2.2.8. An unfair “fair game.”** Let _pk_ = 1 _/_ 2 _[k] k_ ( _k_ + 1), _k_ = 1 _,_ 2 _, . . ._ and _p_ 0 = 1 −[�] _k_ ≥1 _[p][k]_[.] 

**==> picture [184 x 32] intentionally omitted <==**

so if we let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xn_ = −1) = _p_ 0 and 

**==> picture [151 x 13] intentionally omitted <==**

then _EXn_ = 0. Let _Sn_ = _X_ 1 + · · · + _Xn_ . Use (5.5) with _bn_ = 2 _[m]_[(] _[n]_[)] where _m_ ( _n_ ) = min{ _m_ : 2[−] _[m] m_[−][3] _[/]_[2] ≤ _n_[−][1] } to conclude that 

**==> picture [157 x 11] intentionally omitted <==**

**2.2.9. Weak law for positive variables.** Suppose _X_ 1 _, X_ 2 _, . . ._ are i.i.d., _P_ (0 ≤ _s Xi <_ ∞) = 1 and _P_ ( _Xi > x_ ) _>_ 0 for all _x_ . Let _µ_ ( _s_ ) = �0 _[x dF]_[(] _[x]_[)][and] _[ν]_[(] _[s]_[)][ =] _µ_ ( _s_ ) _/s_ (1 − _F_ ( _s_ )). It is known that there exist constants _an_ so that _Sn/an_ → 1 in probability, if and only if _ν_ ( _s_ ) →∞ as _s_ →∞. Pick _bn_ ≥ 1 so that _nµ_ ( _bn_ ) = _bn_ (this works for large _n_ ), and use Theorem 2.2.6 to prove that the condition is 

## **2.3 Borel-Cantelli Lemmas** 

If _An_ is a sequence of subsets of _�_ , we let 

**==> picture [284 x 16] intentionally omitted <==**

(the limit exists since the sequence is decreasing in _m_ ) and let 

lim inf _An_ = lim _n_ = _m[A][n]_[= {] _[ω]_[ that are in all but finitely many] _[ A][n]_[}] _m_ →∞[∩][∞] 

65 

_2.3 Borel-Cantelli Lemmas_ 

(the limit exists since the sequence is increasing in _m_ ). The names lim sup and lim inf can be explained by noting that 

**==> picture [234 x 18] intentionally omitted <==**

It is common to write lim sup _An_ = { _ω_ : _ω_ ∈ _An_ i.o.}, where i.o. stands for infinitely often. An example which illustrates the use of this notation is “ _Xn_ → 0 a.s. if and only if for all _ϵ >_ 0, _P_ (| _Xn_ | _> ϵ_ i.o.) = 0.” The reader will see many other examples below. The next result should be familiar from measure theory even though its name may not be. 

**==> picture [295 x 13] intentionally omitted <==**

**==> picture [70 x 10] intentionally omitted <==**

_Proof._ Let _N_ =[�] _k_[1] _[A] k_[be][the][number][of][events][that][occur.][Fubini’s][theorem] implies _EN_ =[�] _k[P]_[(] _[A][k]_[)] _[ <]_[ ∞][, so we must have] _[ N][<]_[ ∞][a.s.] ■ 

The next result is a typical application of the Borel-Cantelli lemma. 

**Theorem 2.3.2.** _Xn_ → _X in probability if and only if for every subsequence Xn_ ( _m_ ) _there is a further subsequence Xn_ ( _mk_ ) _that converges almost surely to X._ 

_Proof._ Let _ϵk_ be a sequence of positive numbers that ↓ 0. For each _k_ , there is an _n_ ( _mk_ ) _> n_ ( _mk_ −1) so that _P_ (| _Xn_ ( _mk_ ) − _X_ | _> ϵk_ ) ≤ 2[−] _[k]_ . Since 

**==> picture [140 x 32] intentionally omitted <==**

the Borel-Cantelli lemma implies _P_ (| _Xn_ ( _mk_ ) − _X_ | _> ϵk_ i.o.) = 0, that is, _Xn_ ( _mk_ ) → _X_ a.s. To prove the second conclusion, we note that if for every subsequence _Xn_ ( _m_ ) there is a further subsequence _Xn_ ( _mk_ ) that converges almost surely to _X_ then we can apply the next lemma to the sequence of numbers _yn_ = _P_ (| _Xn_ − _X_ | _> δ_ ) for any _δ >_ 0 to get the desired result. ■ 

**Theorem 2.3.3.** _Let yn be a sequence of elements of a topological space. If every subsequence yn_ ( _m_ ) _has a further subsequence yn_ ( _mk_ ) _that converges to y, then yn_ → _y._ 

_Proof._ If _yn_ ̸→ _y_ , then there is an open set _G_ containing _y_ and a subsequence _yn_ ( _m_ ) with _yn_ ( _m_ ) ̸∈ _G_ for all _m_ , but clearly no subsequence of _yn_ ( _m_ ) converges to _y_ . ■ 

**Remark.** Since there is a sequence of random variables that converges in probability but not a.s. (for an example, see Exercises 2.3.13 or 2.3.14), it follows from Theorem 2.3.3 that a.s. convergence does not come from a metric, or even from 

66 

_Laws of Large Numbers_ 

a topology. Exercise 2.3.8 will give a metric for convergence in probability, and Exercise 2.3.9 will show that the space of random variables is a complete space under this metric. 

Theorem 2.3.2 allows us to upgrade convergence in probability to convergence almost surely. An example of the usefulness of this is 

**Theorem 2.3.4.** _If f is continuous and Xn_ → _X in probability then f_ ( _Xn_ ) → _f_ ( _X_ ) _in probability. If, in addition, f is bounded, then Ef_ ( _Xn_ ) → _Ef_ ( _X_ ) _._ 

_Proof._ If _Xn_ ( _m_ ) is a subsequence then Theorem 2.3.2 implies there is a further subsequence _Xn_ ( _mk_ ) → _X_ almost surely. Since _f_ is continuous, Exercise 1.3.3 implies _f_ ( _Xn_ ( _mk_ )) → _f_ ( _X_ ) almost surely and Theorem 2.3.2 implies _f_ ( _Xn_ ) → _f_ ( _X_ ) in probability. If _f_ is bounded, then the bounded convergence theorem implies _Ef_ ( _Xn_ ( _mk_ )) → _Ef_ ( _X_ ), and applying Theorem 2.3.3 to _yn_ = _Ef_ ( _Xn_ ) gives the desired result. ■ 

As our second application of the Borel-Cantelli lemma, we get our first strong law of large numbers: 

**Theorem 2.3.5.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EXi_ = _µ and EXi_[4] _[<]_[ ∞] _[.][If][S][n]_[=] _X_ 1 + · · · + _Xn then Sn/n_ → _µ a.s._ 

_Proof._ By letting _Xi_[′][=] _[ X][i]_[−] _[µ]_[,][we][can][suppose][without][loss][of][generality][that] _µ_ = 0. Now 

**==> picture [209 x 37] intentionally omitted <==**

Terms in the sum of the form _E_ ( _Xi_[3] _[X][j]_[),] _[E]_[(] _[X] i_[2] _[X][j][X][k]_[),][and] _[E]_[(] _[X][i][X][j][X][k][X][ℓ]_[)][are][0] (if _i, j, k, ℓ_ are distinct) since the expectation of the product is the product of the expectations, and in each case one of the terms has expectation 0. The only terms that do not vanish are those of the form _EXi_[4][and] _[ EX] i_[2] _[X] j_[2][=][ (] _[EX] i_[2][)][2][. There are] _[ n]_ and 3 _n_ ( _n_ − 1) of these terms, respectively. (In the second case we can pick the two indices in _n_ ( _n_ − 1) _/_ 2 ways, and with the indices fixed, the term can arise in a total of six ways.) The last observation implies 

**==> picture [183 x 13] intentionally omitted <==**

where _C <_ ∞. Chebyshev’s inequality gives us 

**==> picture [184 x 14] intentionally omitted <==**

Summing on _n_ and using the Borel-Cantelli lemma gives _P_ (| _Sn_ | _> nϵ_ i.o.) = 0. Since _ϵ_ is arbitrary, the proof is complete. ■ 

The converse of the Borel-Cantelli lemma is trivially false. 

67 

_2.3 Borel-Cantelli Lemmas_ 

**Example 2.3.1.** Let _�_ = (0 _,_ 1), _F_ = Borel sets, _P_ = Lebesgue measure. If _An_ = (0 _, an_ ) where _an_ → 0 as _n_ →∞, then lim sup _An_ = ∅, but if _an_ ≥ 1 _/n_ , we have � _an_ = ∞. 

The example just given suggests that for general sets we cannot say much more than the next result. 

**Exercise 2.3.1.** Prove that _P_ (lim sup _An_ ) ≥ lim sup _P_ ( _An_ ) and _P_ (lim inf _An_ ) ≤ lim inf _P_ ( _An_ ) 

For independent events, however, the necessary condition for _P_ (lim sup _An_ ) _>_ 0 is sufficient for _P_ (lim sup _An_ ) = 1 _._ 

**Theorem 2.3.6. The second Borel-Cantelli lemma** _. If the events An are independent, then_[�] _P_ ( _An_ ) = ∞ _implies P_ ( _An i.o._ ) = 1 _._ 

_Proof._ Let _M < N <_ ∞. Independence and 1 − _x_ ≤ _e_[−] _[x]_ imply 

**==> picture [250 x 75] intentionally omitted <==**

So _P_ (∪[∞] _n_ = _M[A][n]_[)][ =][ 1][for][all] _[M]_[,][and][since][∪][∞] _n_ = _M[A][n]_[↓][lim sup] _[ A][n]_[it][follows][that] _P_ (lim sup _An_ ) = 1. ■ 

A typical application of the second Borel-Cantelli lemma is: 

**Theorem 2.3.7.** _If X_ 1 _, X_ 2 _, . . . are i.i.d. with E_ | _Xi_ | = ∞ _, then P_ (| _Xn_ | ≥ _n i.o._ ) = 1 _. So if Sn_ = _X_ 1 + · · · + _Xn then P_ (lim _Sn/n exists_ ∈ (−∞ _,_ ∞)) = 0 _._ 

_Proof._ From Lemma 2.2.8, we get 

**==> picture [221 x 32] intentionally omitted <==**

Since _E_ | _X_ 1| = ∞ and _X_ 1 _, X_ 2 _, . . ._ are i.i.d., it follows from the second BorelCantelli lemma that _P_ (| _Xn_ | ≥ _n_ i.o.) = 1. To prove the second claim, observe that 

**==> picture [148 x 26] intentionally omitted <==**

68 

_Laws of Large Numbers_ 

and on _C_ ≡{ _ω_ : lim _n_ →∞ _Sn/n_ exists ∈ (−∞ _,_ ∞)}, _Sn/_ ( _n_ ( _n_ + 1)) → 0. So, on _C_ ∩{ _ω_ : | _Xn_ | ≥ _n_ i.o.}, we have 

**==> picture [120 x 28] intentionally omitted <==**

contradicting the fact that _ω_ ∈ _C_ . From the last observation, we conclude that 

**==> picture [123 x 11] intentionally omitted <==**

and since _P_ (| _Xn_ | ≥ _n_ i.o.) = 1, it follows that _P_ ( _C_ ) = 0. ■ 

Theorem 2.3.7 shows that _E_ | _Xi_ | _<_ ∞ is necessary for the strong law of large numbers. The reader will have to wait until Theorem 2.4.1 to see that condition is also sufficient. The next result extends the second Borel-Cantelli lemma and sharpens its conclusion. 

**Theorem 2.3.8.** _If A_ 1 _, A_ 2 _, . . . are pairwise independent and_[�][∞] _n_ =1 _[P]_[(] _[A][n]_[)][ = ∞] _[,] then as n_ →∞ 

**==> picture [149 x 33] intentionally omitted <==**

_Proof._ Let _Xm_ = 1 _Am_ and let _Sn_ = _X_ 1 + · · · + _Xn_ . Since the _Am_ are pairwise independent, the _Xm_ are uncorrelated and hence Theorem 2.2.1 implies 

**==> picture [163 x 10] intentionally omitted <==**

var ( _Xm_ ) ≤ _E_ ( _Xm_[2][)][ =] _[ E]_[(] _[X][m]_[),][since] _[X][m]_[∈{][0] _[,]_[ 1][}][,][so][var (] _[S][n]_[)][ ≤] _[E]_[(] _[S][n]_[).][Cheby-] shev’s inequality implies 

(∗) _P_ (| _Sn_ − _ESn_ | _> δESn_ ) ≤ var ( _Sn_ ) _/_ ( _δESn_ )[2] ≤ 1 _/_ ( _δ_[2] _ESn_ ) → 0 

as _n_ →∞ (since we have assumed _ESn_ →∞). 

The last computation shows that _Sn/ESn_ → 1 in probability. To get almost sure convergence, we have to take subsequences. Let _nk_ = inf{ _n_ : _ESn_ ≥ _k_[2] }. Let _Tk_ = _Snk_ and note that the definition and _EXm_ ≤ 1 imply _k_[2] ≤ _ETk_ ≤ _k_[2] + 1. Replacing _n_ by _nk_ in (∗) and using _ETk_ ≥ _k_[2] shows 

**==> picture [156 x 13] intentionally omitted <==**

So[�][∞] _k_ =1 _[P]_[(][|] _[T][k]_[ −] _[ET][k]_[|] _[ > δET][k]_[)] _[ <]_[ ∞][,][and][the][Borel-Cantelli][lemma][implies] _P_ (| _Tk_ − _ETk_ | _> δETk_ i.o.) = 0. Since _δ_ is arbitrary, it follows that _Tk/ETk_ → 1 a.s. To show _Sn/ESn_ → 1 a.s., pick an _ω_ so that _Tk_ ( _ω_ ) _/ETk_ → 1 and observe that if _nk_ ≤ _n < nk_ +1, then 

**==> picture [123 x 26] intentionally omitted <==**

69 

_2.3 Borel-Cantelli Lemmas_ 

To show that the terms at the left and right ends → 1, we rewrite the last inequalities as 

**==> picture [198 x 27] intentionally omitted <==**

From this, we see it is enough to show _ETk_ +1 _/ETk_ → 1, but this follows from 

**==> picture [156 x 13] intentionally omitted <==**

and the fact that {( _k_ + 1)[2] + 1} _/k_[2] = 1 + 2 _/k_ + 2 _/k_[2] → 1. ■ 

The moral of the proof of Theorem 2.3.8 is that if you want to show that _Xn/cn_ → 1 a.s. for sequences _cn, Xn_ ≥ 0 that are increasing, it is enough to prove the result for a subsequence _n_ ( _k_ ) that has _cn_ ( _k_ +1) _/cn_ ( _k_ ) → 1. For practice with this technique, try the following. 

**Exercise 2.3.2.** Let 0 ≤ _X_ 1 ≤ _X_ 2 _. . ._ be random variables with _EXn_ ∼ _an[α]_ with _a, α >_ 0, and var ( _Xn_ ) ≤ _Bn[β]_ with _β <_ 2 _α_ . Show that _Xn/n[α]_ → _a_ a.s. 

**Exercise 2.3.3.** Let _Xn_ be independent Poisson r.v.’s with _EXn_ = _λn_ , and let _Sn_ = _X_ 1 + · · · + _Xn_ . Show that if[�] _λn_ = ∞, then _Sn/ESn_ → 1 a.s. 

**Example 2.3.2. Record values.** Let _X_ 1 _, X_ 2 _, . . ._ be a sequence of random variables and think of _Xk_ as the distance for an individual’s _k_ th high jump or shot-put toss so that _Ak_ = { _Xk >_ sup _j<k Xj_ } is the event that a record occurs at time _k_ . Ignoring the fact that an athelete’s performance may get better with more experience or that injuries may occur, we will suppose that _X_ 1 _, X_ 2 _, . . ._ are i.i.d. with a distribution _F_ ( _x_ ) that is continuous. Even though it may seem that the occurrence of a record at time _k_ will make it less likely that one will occur at time _k_ + 1, we 

_Claim._ The _Ak_ are independent with _P_ ( _Ak_ ) = 1 _/k_ . 

To prove this, we start by observing that since _F_ is continuous _P_ ( _Xj_ = _Xk_ ) = 0 for any _j_ ̸= _k_ (see Exercise 2.1.8), so we can let _Y_ 1 _[n][> Y][ n]_ 2 _[>]_[ · · ·] _[ > Y][ n] n_[be the random] variables _X_ 1 _, . . . , Xn_ put into decreasing order and define a random permutation of {1 _, . . . , n_ } by _πn_ ( _i_ ) = _j_ if _Xi_ = _Yj[n]_[, that is, if the] _[ i]_[th random variable has rank] _j_ . Since the distribution of ( _X_ 1 _, . . . , Xn_ ) is not affected by changing the order of the random variables, it is easy to see: 

(a) The permutation _πn_ is uniformly distributed over the set of _n_ ! possibilities. 

_Proof of (a)._ This is “obvious” by symmetry, but if one wants to hear more, we can argue as follows. Let _πn_ be the permutation induced by ( _X_ 1 _, . . . , Xn_ ), and let _σn_ be a randomly chosen permutation of {1 _, . . . , n_ } independent of the _X_ sequence. Then we can say two things about the permutation induced by ( _Xσ_ (1) _, . . . , Xσ_ ( _n_ )): (i) it is _πn_ ◦ _σn_ , and (ii) it has the same distribution as _πn_ . The desired result follows 

_Laws of Large Numbers_ 

70 

now by noting that if _π_ is any permutation, _π_ ◦ _σn_ , is uniform over the _n_ ! possibilities. ■ 

Once you believe (a), the rest is easy: 

(b) _P_ ( _An_ ) = _P_ ( _πn_ ( _n_ ) = 1) = 1 _/n_ . 

**==> picture [298 x 10] intentionally omitted <==**

**==> picture [203 x 12] intentionally omitted <==**

Intuitively, this is true since if we condition on the ranks of _Xm_ +1 _, . . . , Xn_ , then this determines the set of ranks available for _X_ 1 _, . . . , Xm_ , but all possible orderings of the ranks are equally likely and hence there is probability 1 _/m_ that the smallest rank will end up at _m_ . 

_Proof of (c)._ If we let _σm_ be a randomly chosen permutation of {1 _, . . . , m_ }, then (i) _πn_ ◦ _σm_ has the same distribution as _πn_ , and (ii) since the application of _σm_ randomly rearranges _πn_ (1) _, . . . , πn_ ( _m_ ) the desired result follows. ■ 

If we let _m_ 1 _< m_ 2 _. . . < mk_ , then it follows from (c) that 

**==> picture [159 x 11] intentionally omitted <==**

and the claim follows by induction. 

Using Theorem 2.3.8 and the by now familiar fact that[�] _[n] m_ =1[1] _[/m]_[ ∼][log] _[ n]_[, we] have 

**Theorem 2.3.9.** _If Rn_ =[�] _[n] m_ =1[1] _[A] m[is][the][number][of][records][at][time][n][then][as] n_ →∞ _,_ 

**==> picture [92 x 11] intentionally omitted <==**

The reader should note that the last result is independent of the distribution _F_ (as long as it is continuous). 

**Remark.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with a distribution that is continuous. Let _Yi_ be the number of _j_ ≤ _i_ with _Xj > Xi_ . It follows from (a) that _Yi_ are independent random variables with _P_ ( _Yi_ = _j_ ) = 1 _/i_ for 0 ≤ _j < i_ − 1 _._ 

**Comic relief.** Let _X_ 0 _, X_ 1 _, . . ._ be i.i.d. and imagine they are the offers you get for a car you are going to sell. Let _N_ = inf{ _n_ ≥ 1 : _Xn > X_ 0}. Symmetry implies _P_ ( _N > n_ ) ≥ 1 _/_ ( _n_ + 1). (When the distribution is continuous this probability is exactly 1 _/_ ( _n_ + 1), but our distribution now is general and ties go to the first person who calls.) Using Exercise 2.2.7 now: 

**==> picture [181 x 32] intentionally omitted <==**

_2.3 Borel-Cantelli Lemmas_ 

71 

so the expected time you have to wait until you get an offer better than the first one is ∞. To avoid lawsuits, let me hasten to add that I am not suggesting that you should take the first offer you get! 

**Example 2.3.3. Head runs.** Let _Xn_ , _n_ ∈ **Z** , be i.i.d. with _P_ ( _Xn_ = 1) = _P_ ( _Xn_ = −1) = 1 _/_ 2. Let _ℓn_ = max{ _m_ : _Xn_ − _m_ +1 = · · · = _Xn_ = 1} be the length of the run of +1’s at time _n_ , and let _Ln_ = max1≤ _m_ ≤ _n ℓm_ be the longest run at time _n_ . We use a two-sided sequence so that for all _n_ , _P_ ( _ℓn_ = _k_ ) = (1 _/_ 2) _[k]_[+][1] for _k_ ≥ 0. Since _ℓ_ 1 _<_ ∞, the result we are going to prove 

**==> picture [228 x 11] intentionally omitted <==**

is also true for a one-sided sequence. To prove (2.3.1), we begin by observing 

**==> picture [146 x 13] intentionally omitted <==**

for any _ϵ >_ 0, so it follows from the Borel-Cantelli lemma that _ℓn_ ≤ (1 + _ϵ_ ) log2 _n_ for _n_ ≥ _Nϵ_ . Since _ϵ_ is arbitrary, it follows that 

**==> picture [126 x 17] intentionally omitted <==**

To get a result in the other direction, we break the first _n_ trials into disjoint blocks of length [(1 − _ϵ_ ) log2 _n_ ] + 1, on which the variables are all 1 with probability 

**==> picture [126 x 13] intentionally omitted <==**

to conclude that if _n_ is large enough so that [ _n/_ {[(1 − _ϵ_ ) log2 _n_ ] + 1}] ≥ _n/_ log2 _n_ 

_P_ ( _Ln_ ≤ (1 − _ϵ_ ) log2 _n_ ) ≤ (1 − _n_[−][(1][−] _[ϵ]_[)] _/_ 2) _[n/]_[(log][2] _[ n]_[)] ≤ exp(− _n[ϵ] /_ 2 log2 _n_ ) 

which is summable, so the Borel-Cantelli lemma implies 

**==> picture [122 x 15] intentionally omitted <==**

**Exercise 2.3.4.** Show that lim sup _n_ →∞ _ℓn/_ log2 _n_ = 1, lim inf _n_ →∞ _ℓn_ = 0 a.s. 

## _**Exercises**_ 

**2.3.5.** Prove the first result in Theorem 2.3.4 directly from the definition. 

**2.3.6. Fatou’s lemma.** Suppose _Xn_ ≥ 0 and _Xn_ → _X_ in probability. Show that lim inf _n_ →∞ _EXn_ ≥ _EX_ . 

**2.3.7. Dominated convergence.** Suppose _Xn_ → _X_ in probability and (a) | _Xn_ | ≤ _Y_ with _EY <_ ∞ or (b) there is a continuous function _g_ with _g_ ( _x_ ) _>_ 0 for large _x_ with | _x_ | _/g_ ( _x_ ) → 0 as | _x_ | →∞ so that _Eg_ ( _Xn_ ) ≤ _C <_ ∞ for all _n_ . Show that _EXn_ → _EX._ 

**2.3.8.** Show (a) that _d_ ( _X, Y_ ) = _E_ (| _X_ − _Y_ | _/_ (1 + | _X_ − _Y_ |)) defines a metric on the set of random variables, that is, (i) _d_ ( _X, Y_ ) = 0 if and only if _X_ = _Y_ a.s., (ii) 

_Laws of Large Numbers_ 

72 

_d_ ( _X, Y_ ) = _d_ ( _Y, X_ ), (iii) _d_ ( _X, Z_ ) ≤ _d_ ( _X, Y_ ) + _d_ ( _Y, Z_ ) and (b) that _d_ ( _Xn, X_ ) → 0 as _n_ →∞ if and only if _Xn_ → _X_ in probability. 

**2.3.9.** Show that random variables are a complete space under the metric defined in the previous exercise, that is, if _d_ ( _Xm, Xn_ ) → 0 whenever _m_ , _n_ →∞, then there is a r.v. _X_ ∞ so that _Xn_ → _X_ ∞ in probability. 

**2.3.10.** If _Xn_ is any sequence of random variables, there are constants _cn_ →∞ so that _Xn/cn_ → 0 a.s. 

**2.3.11.** (i) If _P_ ( _An_ ) → 0 and[�][∞] _n_ =1 _[P]_[(] _[A] n[c]_[∩] _[A][n]_[+][1][)] _[ <]_[ ∞][then] _[ P]_[(] _[A][n]_[ i.o.)][ =][ 0. (ii)] Find an example of a sequence _An_ to which the result in (i) can be applied but the Borel-Cantelli lemma cannot. 

**2.3.12.** Let _An_ be a sequence of independent events with _P_ ( _An_ ) _<_ 1 for all _n_ . Show that _P_ (∪ _An_ ) = 1 implies _P_ ( _An_ i.o.) = 1 _._ 

**2.3.13.** Let _X_ 1 _, X_ 2 _, . . ._ be independent. Show that sup _Xn <_ ∞ a.s. if and only if � _n[P]_[(] _[X][n][> A]_[)] _[ <]_[ ∞][for some] _[ A]_[.] 

**2.3.14.** Let _X_ 1 _, X_ 2 _, . . ._ be independent with _P_ ( _Xn_ = 1) = _pn_ and _P_ ( _Xn_ = 0) = 1 − _pn_ . Show that (i) _Xn_ → 0 in probability if and only if _pn_ → 0, and (ii) _Xn_ → 0 a.s. if and only if[�] _pn <_ ∞. 

**2.3.15.** Let _Y_ 1 _, Y_ 2 _, . . ._ be i.i.d. Find necessary and sufficient conditions for 

(i) _Yn/n_ → 0 almost surely, (ii) (max _m_ ≤ _n Ym_ ) _/n_ → 0 almost surely, 

(iii) (max _m_ ≤ _n Ym_ ) _/n_ → 0 in probability, and (iv) _Yn/n_ → 0 in probability. 

**2.3.16.** The last two exercises give examples with _Xn_ → _X_ in probability without _Xn_ → _X_ a.s. There is one situation in which the two notions are equivalent. Let _X_ 1 _, X_ 2 _, . . ._ be a sequence of r.v.’s on ( _�, F, P_ ) where _�_ is a countable set and _F_ consists of all subsets of _�_ . Show that _Xn_ → _X_ in probability implies _Xn_ → _X_ a.s. 

**2.3.17.** Show that if _Xn_ is the outcome of the _n_ th play of the St. Petersburg game (Example 2.2.7), then lim sup _n_ →∞ _Xn/_ ( _n_ log2 _n_ ) = ∞ a.s. and hence the same result holds for _Sn_ . This shows that the convergence _Sn/_ ( _n_ log2 _n_ ) → 1 in probability proved in Section 2.2 does not occur a.s. 

**2.3.18.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xi > x_ ) = _e_[−] _[x]_ , let _Mn_ = max1≤ _m_ ≤ _n Xm_ . Show that (i) lim sup _n_ →∞ _Xn/_ log _n_ = 1 a.s. and (ii) _Mn/_ log _n_ → 1 a.s. 

**2.3.19.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with distribution _F_ , let _λn_ ↑∞, and let _An_ = {max1≤ _m_ ≤ _n Xm > λn_ }. Show that _P_ ( _An_ i.o.) = 0 or 1 according as[�] _n_ ≥1[(1][ −] _F_ ( _λn_ )) _<_ ∞ or = ∞. 

_2.4 Strong Law of Large Numbers_ 

73 

**2.3.20. Kochen-Stone lemma** . Suppose[�] _P_ ( _Ak_ ) = ∞. Use Exercises 1.6.6 and 2.3.1 to show that if 

**==> picture [258 x 41] intentionally omitted <==**

then _P_ ( _An_ i.o.) ≥ _α_ . The case _α_ = 1 contains Theorem 2.3.6. 

## **2.4 Strong Law of Large Numbers** 

We are now ready to give Etemadi’s (1981) proof of 

**Theorem 2.4.1. Strong law of large numbers.** _Let X_ 1 _, X_ 2 _, . . . be pairwise independent identically distributed random variables with E_ | _Xi_ | _<_ ∞ _. Let EXi_ = _µ and Sn_ = _X_ 1 + · · · + _Xn. Then Sn/n_ → _µ a.s. as n_ →∞ _._ 

_Proof._ As in the proof of the weak law of large numbers, we begin by truncating. 

**Lemma 2.4.2.** _Let Yk_ = _Xk_ 1(| _Xk_ |≤ _k_ ) _and Tn_ = _Y_ 1 + · · · + _Yn. It is sufficient to prove that Tn/n_ → _µ a.s._ 

_Proof._[�][∞] _k_ =1 _[P]_[(][|] _[X][k]_[|] _[ > k]_[)][ ≤] �0∞ _[P]_[(][|] _[X]_[1][|] _[ > t]_[)] _[ dt]_[=] _[ E]_[|] _[X]_[1][|] _[ <]_[ ∞] so _P_ ( _Xk_ ̸= _Yk_ i.o.) = 0. This shows that | _Sn_ ( _ω_ ) − _Tn_ ( _ω_ )| ≤ _R_ ( _ω_ ) _<_ ∞ a.s. for all _n_ , from which the desired result follows. ■ 

The second step is not so intuitive, but it is an important part of this proof and the one given in Section 2.5. 

**Lemma 2.4.3.**[�][∞] _k_ =1 _[var]_[ (] _[Y][k]_[)] _[/k]_[2][≤][4] _[E]_[|] _[X]_[1][|] _[ <]_[ ∞] _[.]_ 

_Proof._ To bound the sum, we observe 

**==> picture [303 x 28] intentionally omitted <==**

so using Fubini’s theorem (since everything is ≥ 0 and the sum is just an integral with respect to counting measure on {1 _,_ 2 _, . . ._ }) 

**==> picture [253 x 73] intentionally omitted <==**

Since _E_ | _X_ 1| = �0∞ _[P]_[(][|] _[X]_[1][|] _[ > y]_[)] _[ dy]_[, we can complete the proof by showing] 

■ 

_Laws of Large Numbers_ 

74 

**Lemma 2.4.4.** _If y_ ≥ 0 _then_ 2 _y_[�] _k>y[k]_[−][2][≤][4] _[.]_ 

_Proof._ We being with the observation that if _m_ ≥ 2 then 

**==> picture [161 x 30] intentionally omitted <==**

When _y_ ≥ 1, the sum starts with _k_ = [ _y_ ] + 1 ≥ 2, so 

**==> picture [112 x 27] intentionally omitted <==**

since _y/_ [ _y_ ] ≤ 2 for _y_ ≥ 1 (the worst case being _y_ close to 2). To cover 0 ≤ _y <_ 1, we note that in this case 

**==> picture [157 x 35] intentionally omitted <==**

This establishes Lemma 2.4.4 which completes the proof of Lemma 2.4.3 and of the theorem. ■ 

The first two steps, Lemmas 2.4.2 and 2.4.3 above, are standard. Etemadi’s inspiration was that since _Xn_[+][,] _[ n]_[ ≥][1, and] _[ X] n_[−][,] _[ n]_[ ≥][1, satisfy the assumptions of the] theorem and _Xn_ = _Xn_[+][−] _[X] n_[−][, we can without loss of generality suppose] _[ X][n]_[≥][0.] As in the proof of Theorem 2.3.8, we will prove the result first for a subsequence and then use monotonicity to control the values in between. This time, however, we let _α >_ 1 and _k_ ( _n_ ) = [ _α[n]_ ]. Chebyshev’s inequality implies that if _ϵ >_ 0 

**==> picture [291 x 75] intentionally omitted <==**

where we have used Fubini’s theorem to interchange the two summations of nonnegative terms. Now _k_ ( _n_ ) = [ _α[n]_ ] and [ _α[n]_ ] ≥ _α[n] /_ 2 for _n_ ≥ 1, so summing the geometric series and noting that the first term is ≤ _m_[−][2] : 

**==> picture [219 x 25] intentionally omitted <==**

Combining our computations shows 

**==> picture [322 x 32] intentionally omitted <==**

by Lemma 2.4.3. Since _ϵ_ is arbitrary ( _Tk_ ( _n_ ) − _ETk_ ( _n_ )) _/k_ ( _n_ ) → 0 a.s. The dominated convergence theorem implies _EYk_ → _EX_ 1 as _k_ →∞, so _ETk_ ( _n_ ) _/k_ ( _n_ ) → _EX_ 1 

75 

_2.4 Strong Law of Large Numbers_ 

and we have shown _Tk_ ( _n_ ) _/k_ ( _n_ ) → _EX_ 1 a.s. To handle the intermediate values, we observe that if _k_ ( _n_ ) ≤ _m < k_ ( _n_ + 1) 

**==> picture [114 x 26] intentionally omitted <==**

(here we use _Yi_ ≥ 0), so recalling _k_ ( _n_ ) = [ _α[n]_ ], we have _k_ ( _n_ + 1) _/k_ ( _n_ ) → _α_ and 

**==> picture [360 x 45] intentionally omitted <==**

The next result shows that the strong law holds whenever _EXi_ exists. 

**Theorem 2.4.5.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EXi_[+][= ∞] _[and][ EX] i_[−] _[<]_[ ∞] _[. If][ S][n]_[=] _X_ 1 + · · · + _Xn then Sn/n_ →∞ _a.s._ 

_Proof._ Let _M >_ 0 and _Xi[M]_ = _Xi_ ∧ _M_ . The _Xi[M]_ are i.i.d. with _E_ | _Xi[M]_[|] _[ <]_[ ∞][, so if] _Si[M]_ = _X_ 1 _[M]_[+ · · · +] _[ X] n[M]_[then][Theorem][2.4.1][implies] _[S] n[M][/n]_[ →] _[EX] i[M]_[.][Since] _[X][i]_[≥] _Xi[M]_[, it follows that] 

**==> picture [155 x 17] intentionally omitted <==**

The monotone convergence theorem implies _E_ ( _Xi[M]_[)][+][↑] _[EX] i_[+][= ∞][as] _[M]_[↑∞][,] so _EXi[M]_ = _E_ ( _Xi[M]_[)][+][ −] _[E]_[(] _[X] i[M]_[)][−][↑∞][, and we have lim inf] _[n]_[→∞] _[S][n][/n]_[ ≥∞][, which] implies the desired result. ■ 

The rest of this section is devoted to applications of the strong law of large numbers. 

**Example 2.4.1. Renewal theory.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with 0 _< Xi <_ ∞. Let _Tn_ = _X_ 1 + · · · + _Xn_ and think of _Tn_ as the time of _n_ th occurrence of some event. For a concrete situation, consider a diligent janitor who replaces a light bulb the instant it burns out. Suppose the first bulb is put in at time 0 and let _Xi_ be the lifetime of the _i_ th light bulb. In this interpretation, _Tn_ is the time the _n_ th light bulb burns out and _Nt_ = sup{ _n_ : _Tn_ ≤ _t_ } is the number of light bulbs that have burned out by time _t._ 

**Theorem 2.4.6.** _If EX_ 1 = _µ_ ≤∞ _, then as t_ →∞ _,_ 

**==> picture [146 x 10] intentionally omitted <==**

_Proof._ By Theorems 2.4.1 and 2.4.5, _Tn/n_ → _µ_ a.s. From the definition of _Nt_ , it follows that _T_ ( _Nt_ ) ≤ _t < T_ ( _Nt_ + 1), so dividing through by _Nt_ gives 

**==> picture [160 x 26] intentionally omitted <==**

76 

_Laws of Large Numbers_ 

To take the limit, we note that since _Tn <_ ∞ for all _n_ , we have _Nt_ ↑∞ as _t_ →∞. The strong law of large numbers implies that for _ω_ ∈ _�_ 0 with _P_ ( _�_ 0) = 1, we have _Tn_ ( _ω_ ) _/n_ → _µ_ , _Nt_ ( _ω_ ) ↑∞, and hence 

**==> picture [161 x 26] intentionally omitted <==**

From this it follows that for _ω_ ∈ _�_ 0 that _t/Nt_ ( _ω_ ) → _µ_ a.s. 

**==> picture [8 x 8] intentionally omitted <==**

The last argument shows that if _Xn_ → _X_ ∞ a.s. and _N_ ( _n_ ) →∞ a.s. then _XN_ ( _n_ ) → _X_ ∞ a.s. We have written this out with care because the analogous result for convergence in probability is false. 

**Exercise 2.4.1.** Give an example with _Xn_ ∈{0 _,_ 1}, _Xn_ → 0 in probability, _N_ ( _n_ ) ↑ ∞ a.s., and _XN_ ( _n_ ) → 1 a.s. 

**Example 2.4.2. Empirical distribution functions** . Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with distribution _F_ and let 

**==> picture [107 x 32] intentionally omitted <==**

_Fn_ ( _x_ ) = the observed frequency of values that are ≤ _x_ , hence the name given above. The next result shows that _Fn_ converges uniformly to _F_ as _n_ →∞ _._ 

## **Theorem 2.4.7. The Glivenko-Cantelli theorem.** _As n_ →∞ _,_ 

**==> picture [137 x 18] intentionally omitted <==**

_Proof._ Fix _x_ and let _Yn_ = 1( _Xn_ ≤ _x_ ). Since the _Yn_ are i.i.d. with _EYn_ = _P_ ( _Xn_ ≤ _x_ ) = _F_ ( _x_ ), the strong law of large numbers implies that _Fn_ ( _x_ ) = _n_[−][1][ �] _[n] m_ =1 _[Y][m]_[→] _[F]_[(] _[x]_[)] a.s. In general, if _Fn_ is a sequence of nondecreasing functions that converges pointwise to a bounded and continuous limit _F_ , then sup _x_ | _Fn_ ( _x_ ) − _F_ ( _x_ )| → 0. However, the distribution function _F_ ( _x_ ) may have jumps, so we have to work a little harder. 

Again, fix _x_ and let _Zn_ = 1( _Xn<x_ ). Since the _Zn_ are i.i.d. with _EZn_ = _P_ ( _Xn < x_ ) = _F_ ( _x_ −) = lim _y_ ↑ _x F_ ( _y_ ), the strong law of large numbers implies that _Fn_ ( _x_ −) = _n_[−][1][ �] _[n] m_ =1 _[Z][m]_[→] _[F]_[(] _[x]_[−][)][a.s.][For][1][ ≤] _[j]_[≤] _[k]_[ −][1][let] _[x][j,k]_[=][ inf][{] _[y]_[:] _[ F]_[(] _[y]_[)][ ≥] _[j/k]_[}][.] The pointwise convergence of _Fn_ ( _x_ ) and _Fn_ ( _x_ −) imply that we can pick _Nk_ ( _ω_ ) so that if _n_ ≥ _Nk_ ( _ω_ ), then 

**==> picture [289 x 14] intentionally omitted <==**

for 1 ≤ _j_ ≤ _k_ − 1. If we let _x_ 0 _,k_ = −∞ and _xk,k_ = ∞, then the last two inequalities hold for _j_ = 0 or _k_ . If _x_ ∈ ( _xj_ −1 _,k, xj,k_ ) with 1 ≤ _j_ ≤ _k_ and _n_ ≥ _Nk_ ( _ω_ ), then using 

_2.4 Strong Law of Large Numbers_ 

77 

the monotonicity of _Fn_ and _F_ , and _F_ ( _xj,k_ −) − _F_ ( _xj_ −1 _,k_ ) ≤ _k_[−][1] , we have 

**==> picture [360 x 55] intentionally omitted <==**

**Example 2.4.3. Shannon’s theorem** . Let _X_ 1 _, X_ 2 _, . . ._ ∈{1 _, . . . , r_ } be independent with _P_ ( _Xi_ = _k_ ) = _p_ ( _k_ ) _>_ 0 for 1 ≤ _k_ ≤ _r_ . Here we are thinking of 1 _, . . . , r_ as the letters of an alphabet, and _X_ 1 _, X_ 2 _, . . ._ are the successive letters produced by an information source. In this i.i.d. case, it is the proverbial monkey at a typewriter. Let _πn_ ( _ω_ ) = _p_ ( _X_ 1( _ω_ )) · · · _p_ ( _Xn_ ( _ω_ )) be the probability of the realization we observed in the first _n_ trials. Since log _πn_ ( _ω_ ) is a sum of independent random variables, it follows from the strong law of large numbers that 

**==> picture [214 x 31] intentionally omitted <==**

The constant _H_ is called the **entropy** of the source and is a measure of how random it is. The last result is the **asymptotic equipartition property** : If _ϵ >_ 0, then as _n_ →∞, 

**==> picture [242 x 11] intentionally omitted <==**

## _**Exercises**_ 

**2.4.2. Lazy janitor.** Suppose the _i_ th light bulb burns for an amount of time _Xi_ and then remains burned out for time _Yi_ before being replaced. Suppose the _Xi, Yi_ are positive and independent with the _X_ ’s having distribution _F_ and the _Y_ ’s having distribution _G_ , both of which have finite mean. Let _Rt_ be the amount of time in [0 _, t_ ] that we have a working light bulb. Show that _Rt /t_ → _EXi/_ ( _EXi_ + _EYi_ ) almost surely. 

**2.4.3.** Let _X_ 0 = (1 _,_ 0) and define _Xn_ ∈ **R**[2] inductively by declaring that _Xn_ +1 is chosen at random from the ball of radius | _Xn_ | centered at the origin, i.e., _Xn_ +1 _/_ | _Xn_ | is uniformly distributed on the ball of radius 1 and independent of _X_ 1 _, . . . , Xn_ . Prove that _n_[−][1] log | _Xn_ | → _c_ a.s. and compute _c._ 

**2.4.4. Investment problem.** We assume that at the beginning of each year you can buy bonds for $1 that are worth $ _a_ at the end of the year or stocks that are worth a random amount _V_ ≥ 0. If you always invest a fixed proportion _p_ of your wealth in bonds, then your wealth at the end of year _n_ + 1 is _Wn_ +1 = ( _ap_ + (1 − _p_ ) _Vn_ ) _Wn_ . Suppose _V_ 1 _, V_ 2 _, . . ._ are i.i.d. with _EVn_[2] _[<]_[ ∞][and] _[E]_[(] _[V] n_[ −][2][)] _[ <]_[ ∞][.][(i)][Show][that] _n_[−][1] log _Wn_ → _c_ ( _p_ ) a.s. (ii) Show that _c_ ( _p_ ) is concave. (Use Theorem A.5.1 in the Appendix to justify differentiating under the expected value.) (iii) By investigating _c_[′] (0) and _c_[′] (1), give conditions on _V_ that guarantee that the optimal choice of _p_ 

_Laws of Large Numbers_ 

78 

is in (0,1). (iv) Suppose _P_ ( _V_ = 1) = _P_ ( _V_ = 4) = 1 _/_ 2. Find the optimal _p_ as a function of _a_ . 

## **2.5 Convergence of Random Series*** 

In this section, we will pursue a second approach to the strong law of large numbers based on the convergence of random series. This approach has the advantage that it leads to estimates on the rate of convergence under moment assumptions, Theorems 2.5.7 and 2.5.8, and to a negative result for the infinite mean case, Theorem 2.5.9, which is stronger than the one in Theorem 2.3.7. The first two results in this section are of considerable interest in their own right, although we will see more general versions in Lemma 3.1.1 and Theorem 3.4.2. 

To state the first result, we need some notation. Let _Fn_[′][=] _[ σ]_[(] _[X][n][, X][n]_[+][1] _[, . . .]_[)][ =][ the] future after time _n_ = the smallest _σ_ -field with respect to which all the _Xm_ , _m_ ≥ _n_ are measurable. Let _T_ = ∩ _nFn_[′][= the remote future, or] **[ tail]** _[ σ]_ **[-field.]**[ Intuitively,] _[ A]_[ ∈] _[T]_ if and only if changing a finite number of values does not affect the occurrence of the event. As usual, we turn to examples to help explain the definition. 

**Example 2.5.1.** If _Bn_ ∈ _R_ then { _Xn_ ∈ _Bn_ i.o.} ∈ _T_ . If we let _Xn_ = 1 _An_ and _Bn_ = {1}, this example becomes { _An_ i.o.}. 

**Example 2.5.2.** Let _Sn_ = _X_ 1 + · · · + _Xn_ . It is easy to check that 

{lim _n_ →∞ _Sn_ exists } ∈ _T_ , 

{lim sup _n_ →∞ _Sn >_ 0} ̸∈ _T_ , 

{lim sup _n_ →∞ _Sn/cn > x_ } ∈ _T_ if _cn_ →∞ 

The next result shows that all examples are trivial. 

**Theorem 2.5.1. Kolmogorov’s 0-1 law.** _If X_ 1 _, X_ 2 _, . . . are independent and A_ ∈ _T , then P_ ( _A_ ) = 0 _or 1._ 

_Proof._ We will show that _A_ is independent of itself, that is, _P_ ( _A_ ∩ _A_ ) = _P_ ( _A_ ) _P_ ( _A_ ), so _P_ ( _A_ ) = _P_ ( _A_ )[2] , and hence _P_ ( _A_ ) = 0 or 1. We will sneak up on this conclusion in two steps: 

- (a) _A_ ∈ _σ_ ( _X_ 1 _, . . . , Xk_ ) and _B_ ∈ _σ_ ( _Xk_ +1 _, Xk_ +2 _, . . ._ ) are independent. 

_Proof of (a)._ If _B_ ∈ _σ_ ( _Xk_ +1 _, . . . , Xk_ + _j_ ) for some _j_ , this follows from Theorem 2.1.5. Since _σ_ ( _X_ 1 _, . . . , Xk_ ) and ∪ _j σ_ ( _Xk_ +1 _, . . . , Xk_ + _j_ ) are _π_ -systems that contain _�_ (a) follows from Theorem 2.1.3. 

- (b) _A_ ∈ _σ_ ( _X_ 1 _, X_ 2 _, . . ._ ) and _B_ ∈ _T_ are independent. 

_Proof of (b)._ Since _T_ ⊂ _σ_ ( _Xk_ +1 _, Xk_ +2 _, . . ._ ), if _A_ ∈ _σ_ ( _X_ 1 _, . . . , Xk_ ) for some _k_ , this follows from (a). ∪ _kσ_ ( _X_ 1 _, . . . , Xk_ ) and _T_ are _π_ -systems that contain _�_ , so (b) follows from Theorem 2.1.3. 

_2.5 Convergence of Random Series_ 

79 

Since _T_ ⊂ _σ_ ( _X_ 1 _, X_ 2 _, . . ._ ), (b) implies an _A_ ∈ _T_ is independent of itself, and Theorem 2.5.1 follows. ■ 

If _A_ 1 _, A_ 2 _, . . ._ are independent, then Theorem 2.5.1 implies _P_ ( _An_ i.o.) = 0 or 1. Applying Theorem 2.5.1 to Example 2.5.2 gives _P_ (lim _n_ →∞ _Sn_ exists) = 0 or 1. The next result will help us prove the probability is 1 in certain situations. 

**Theorem 2.5.2. Kolmogorov’s maximal inequality.** _Suppose X_ 1 _, . . . , Xn are independent with EXi_ = 0 _and var_ ( _Xi_ ) _<_ ∞ _. If Sn_ = _X_ 1 + · · · + _Xn, then_ 

**==> picture [156 x 28] intentionally omitted <==**

**Remark.** Under the same hypotheses, Chebyshev’s inequality (Theorem 1.6.4) gives only 

**==> picture [120 x 13] intentionally omitted <==**

_Proof._ Let _Ak_ = {| _Sk_ | ≥ _x_ but | _Sj_ | _< x_ for _j < k_ }, that is, we break things down according to the time that | _Sk_ | first exceeds _x_ . Since the _Ak_ are disjoint and ( _Sn_ − _Sk_ )[2] ≥ 0, 

**==> picture [301 x 71] intentionally omitted <==**

_Sk_ 1 _Ak_ ∈ _σ_ ( _X_ 1 _, . . . , Xk_ ) and _Sn_ − _Sk_ ∈ _σ_ ( _Xk_ +1 _, . . . , Xn_ ) are independent by Theorem 2.1.6, so using Theorem 2.1.9 and _E_ ( _Sn_ − _Sk_ ) = 0 shows 

**==> picture [250 x 25] intentionally omitted <==**

Now, using the fact that | _Sk_ | ≥ _x_ on _Ak_ and the _Ak_ are disjoint, 

**==> picture [320 x 32] intentionally omitted <==**

**Exercise 2.5.1.** Suppose _X_ 1 _, X_ 2 _, . . ._ are i.i.d. with _EXi_ = 0, var ( _Xi_ ) = _C <_ ∞. Use Theorem 2.5.2 with _n_ = _m[α]_ where _α_ (2 _p_ − 1) _>_ 1 to conclude that if _Sn_ = _X_ 1 + · · · + _Xn_ and _p >_ 1 _/_ 2, then _Sn/n[p]_ → 0 almost surely. 

We turn now to our results on convergence of series. To state them, we need a definition. We say that[�][∞] _n_ =1 _[a][n]_[ converges if lim] _[N]_[→∞] � _Nn_ =1 _[a][n]_[ exists.] 

_Laws of Large Numbers_ 

80 

**Theorem 2.5.3.** _Suppose X_ 1 _, X_ 2 _, . . . are independent and have EXn_ = 0 _. If_ 

**==> picture [83 x 32] intentionally omitted <==**

_then with probability one_[�][∞] _n_ =1 _[X][n]_[(] _[ω]_[)] _[ converges.]_ 

_Proof._ Let _SN_ =[�] _[N] n_ =1 _[X][n]_[. From Theorem][ 2.5.2][, we get] 

**==> picture [320 x 34] intentionally omitted <==**

Letting _N_ →∞ in the last result, we get 

**==> picture [299 x 33] intentionally omitted <==**

If we let _wM_ = sup _m,n_ ≥ _M_ | _Sm_ − _Sn_ | then _wM_ ↓ as _M_ ↑ and 

**==> picture [209 x 27] intentionally omitted <==**

as _M_ →∞ so _wM_ ↓ 0 almost surely. But _wM_ ( _ω_ ) ↓ 0 implies _Sn_ ( _ω_ ) is a Cauchy sequence and hence lim _n_ →∞ _Sn_ ( _ω_ ) exists, so the proof is complete. ■ 

**Example 2.5.3.** Let _X_ 1 _, X_ 2 _, . . ._ be independent with 

**==> picture [176 x 11] intentionally omitted <==**

_EXn_ = 0 and var ( _Xn_ ) = _n_[−][2] _[α]_ so if _α >_ 1 _/_ 2 it follows from Theorem 2.5.3 that � _Xn_ converges. Theorem 2.5.4 below shows that _α >_ 1 _/_ 2 is also necessary for this conclusion. Notice that there is absolute convergence, that is,[�] | _Xn_ | _<_ ∞, if and only if _α >_ 1. 

Theorem 2.5.3 is sufficient for all of our applications, but our treatment would not be complete if we did not mention the last word on convergence of random series. 

**Theorem 2.5.4. Kolmogorov’s three-series theorem.** _Let X_ 1 _, X_ 2 _, . . . be independent. Let A >_ 0 _and let Yi_ = _Xi_ 1(| _Xi_ |≤ _A_ ) _. In order that_[�][∞] _n_ =1 _[X][n][converges a.s., it] is necessary and sufficient that_ 

**==> picture [355 x 31] intentionally omitted <==**

_Proof._ We will prove the necessity in Example 3.4.7 as an application of the central limit theorem. To prove the sufficiency, let _µn_ = _EYn_ . (iii) and Theorem 2.5.3 imply that[�][∞] _n_ =1[(] _[Y][n]_[ −] _[µ][n]_[) converges a.s. Using (ii) now gives that][ �][∞] _n_ =1 _[Y][n]_ 

_2.5 Convergence of Random Series_ 

81 

converges a.s. (i) and the Borel-Cantelli lemma imply _P_ ( _Xn_ ̸= _Yn_ i.o.) = 0, so �∞ _n_ =1 _[X][n]_[ converges a.s.] ■ 

The link between convergence of series and the strong law of large numbers is provided by 

**Theorem 2.5.5. Kronecker’s lemma.** _If an_ ↑∞ _and_[�][∞] _n_ =1 _[x][n][/a][n][ converges then]_ 

**==> picture [72 x 31] intentionally omitted <==**

_Proof._ Let _a_ 0 = 0, _b_ 0 = 0, and for _m_ ≥ 1, let _bm_ =[�] _[m] k_ =1 _[x][k][/a][k]_[.][Then] _[x][m]_[=] _am_ ( _bm_ − _bm_ −1) and so 

**==> picture [256 x 114] intentionally omitted <==**

(Recall _a_ 0 = 0 _._ ) By hypothesis, _bn_ → _b_ ∞ as _n_ →∞. Since _am_ − _am_ −1 ≥ 0, the last sum is an average of _b_ 0 _, . . . , bn_ . Intuitively, if _ϵ >_ 0 and _M <_ ∞ are fixed and _n_ is large, the average assigns mass ≥ 1 − _ϵ_ to the _bm_ with _m_ ≥ _M_ , so 

**==> picture [129 x 31] intentionally omitted <==**

To argue formally, let _B_ = sup | _bn_ |, pick _M_ so that | _bm_ − _b_ ∞| _< ϵ/_ 2 for _m_ ≥ _M_ , then pick _N_ so that _aM /an < ϵ/_ 4 _B_ for _n_ ≥ _N_ . Now if _n_ ≥ _N_ , we have 

**==> picture [318 x 81] intentionally omitted <==**

proving the desired result since _ϵ_ is arbitrary. 

**Theorem 2.5.6. The strong law of large numbers.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. random variables with E_ | _Xi_ | _<_ ∞ _. Let EXi_ = _µ and Sn_ = _X_ 1 + · · · + _Xn. Then Sn/n_ → _µ a.s. as n_ →∞ _._ 

_Proof._ Let _Yk_ = _Xk_ 1(| _Xk_ |≤ _k_ ) and _Tn_ = _Y_ 1 + · · · + _Yn_ . By (a) in the proof of Theorem 2.4.1 it suffices to show that _Tn/n_ → _µ_ . Let _Zk_ = _Yk_ − _EYk_ , so _EZk_ = 0. 

_Laws of Large Numbers_ 

82 

Now var ( _Zk_ ) = var ( _Yk_ ) ≤ _EYk_[2][and (b) in the proof of Theorem][ 2.4.1][ imply] 

**==> picture [165 x 32] intentionally omitted <==**

Applying Theorem 2.5.3 now, we conclude that[�][∞] _k_ =1 _[Z][k][/k]_[converges][a.s.,][so] Theorem 2.5.5 implies 

**==> picture [296 x 31] intentionally omitted <==**

The dominated convergence theorem implies _EYk_ → _µ_ as _k_ →∞. From this, it follows easily that _n_[−][1][ �] _[n] k_ =1 _[EY][k]_[→] _[µ]_[ and hence] _[ T][n][/n]_[ →] _[µ]_[.] ■ 

## **2.5.1** _**Rates of Convergence**_ 

As mentioned earlier, one of the advantages of the random series proof is that it provides estimates on the rate of convergence of _Sn/n_ → _µ_ . By subtracting _µ_ from each random variable, we can and will suppose without loss of generality that _µ_ = 0. 

**Theorem 2.5.7.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. random variables with EXi_ = 0 _and EXi_[2][=] _[ σ]_[ 2] _[<]_[ ∞] _[. Let][ S][n]_[=] _[ X]_[1][ + · · · +] _[ X][n][. If][ ϵ][>]_[ 0] _[ then]_ 

**==> picture [138 x 13] intentionally omitted <==**

**Remark.** Kolmogorov’s test, Theorem 8.8.2, will show that 

**==> picture [190 x 21] intentionally omitted <==**

so the last result is not far from the best possible. 

**==> picture [241 x 13] intentionally omitted <==**

**==> picture [239 x 34] intentionally omitted <==**

so applying Theorem 2.5.3 we get[�][∞] _n_ =1 _[X][n][/a][n]_[converges][a.s.,][and][the][indicated] result follows from Theorem 2.5.5. ■ 

The next result, due to Marcinkiewicz and Zygmund, treats the situation in which _EX_[2] _[<]_[ ∞][for some 1] _[ < p][<]_[ 2.] _i_[= ∞][but] _[ E]_[|] _[X][i]_[|] _[p]_ 

**Theorem 2.5.8.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EX_ 1 = 0 _and E_ | _X_ 1| _[p] <_ ∞ _where_ 1 _< p <_ 2 _. If Sn_ = _X_ 1 + · · · + _Xn then Sn/n_[1] _[/p]_ → 0 _a.s._ 

_2.5 Convergence of Random Series_ 

83 

_Proof._ Let _Yk_ = _Xk_ 1(| _Xk_ |≤ _k_ 1 _/p_ ) and _Tn_ = _Y_ 1 + · · · + _Yn_ . 

**==> picture [238 x 32] intentionally omitted <==**

so the Borel-Cantelli lemma implies _P_ ( _Yk_ ̸= _Xk_ i.o.) = 0, and it suffices to show _Tn/n_[1] _[/p]_ → 0. Using var ( _Ym_ ) ≤ _E_ ( _Ym_[2][), Lemma][ 2.2.8][ with] _[ p]_[=][ 2,] _[ P]_[(][|] _[Y][m]_[|] _[ > y]_[)][ ≤] _P_ (| _X_ 1| _> y_ ), and Fubini’s theorem (everything is ≥ 0), we have 

**==> picture [262 x 111] intentionally omitted <==**

To bound the integral, we note that for _n_ ≥ 2 comparing the sum with the integral of _x_[−][2] _[/p]_ 

**==> picture [193 x 31] intentionally omitted <==**

∞ when _y_ ∈ [( _n_ − 1)[1] _[/p] , n_[1] _[/p]_ ]. Since _E_ | _Xi_ | _[p]_ = �0 _[px][p]_[−][1] _[P]_[(][|] _[X][i]_[|] _[ > x]_[)] _[ dx][<]_[ ∞][,][it] follows that 

**==> picture [109 x 32] intentionally omitted <==**

If we let _µm_ = _EYm_ and apply Theorem 2.5.3 and Theorem 2.5.5, it follows that 

**==> picture [142 x 31] intentionally omitted <==**

To estimate _µm_ , we note that since _EXm_ = 0, _µm_ = − _E_ ( _Xi_ ; | _Xi_ | _> m_[1] _[/p]_ ), so 

**==> picture [278 x 52] intentionally omitted <==**

Now[�] _[n] m_ =1 _[m]_[−][1][+][1] _[/p]_[≤] _[Cn]_[1] _[/p]_[and] _[E]_[(][|] _[X][i]_[|] _[p]_[;][ |] _[X][i]_[|] _[ > m]_[1] _[/p]_[)][ →][0][as] _[m]_[ →∞][,][so] _n_[−][1] _[/p]_[ �] _[n] m_ =1 _[µ][m]_[→][0, and the desired result follows.] ■ 

**Exercise 2.5.2.** The converse of the last result is much easier. Let _p >_ 0. If _Sn/n_[1] _[/p]_ → 0 a.s., then _E_ | _X_ 1| _[p] <_ ∞. 

_Laws of Large Numbers_ 

84 

**2.5.2** _**Infinite Mean**_ 

The St. Petersburg game, discussed in Example 2.2.7 and Exercise 2.3.17, is a situation in which _EXi_ = ∞, _Sn/n_ log2 _n_ → 1 in probability but 

**==> picture [135 x 18] intentionally omitted <==**

The next result, due to Feller (1946), shows that when _E_ | _X_ 1| = ∞, _Sn/an_ cannot converge almost surely to a nonzero limit. In Theorem 2.3.7 we considered the special case _an_ = _n_ . 

**Theorem 2.5.9.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with E_ | _X_ 1| = ∞ _and let Sn_ = _X_ 1 + · · · + _Xn. Let an be a sequence of positive numbers with an/n increasing. Then_ lim sup _n_ →∞ | _Sn_ | _/an_ = 0 _or_ ∞ _according as_[�] _n[P]_[(][|] _[X]_[1][| ≥] _[a][n]_[)] _[ <]_[ ∞] _[or]_[ = ∞] _[.]_ 

_Proof._ Since _an/n_ ↑, _akn_ ≥ _kan_ for any integer _k_ . Using this and _an_ ↑, 

**==> picture [281 x 31] intentionally omitted <==**

The last observation shows that if the sum is infinite, lim sup _n_ →∞ | _Xn_ | _/an_ = ∞. Since max{| _Sn_ −1| _,_ | _Sn_ |} ≥| _Xn_ | _/_ 2, it follows that lim sup _n_ →∞ | _Sn_ | _/an_ = ∞. To prove the other half, we begin with the identity 

**==> picture [292 x 32] intentionally omitted <==**

To see this, write _m_ =[�] _[m] n_ =1[1][and][then][use][Fubini’s][theorem.][We][now][let] _[Y][n]_[=] _Xn_ 1(| _Xn_ | _<an_ ), and _Tn_ = _Y_ 1 + · · · + _Yn_ . When the sum is finite, _P_ ( _Yn_ ̸= _Xn_ i.o.) = 0, and it suffices to investigate the behavior of the _Tn_ . To do this, we let _a_ 0 = 0 and compute 

**==> picture [217 x 112] intentionally omitted <==**

Since _an_ ≥ _nam/m_ , we have[�][∞] _n_ = _m[a] n_[−][2] ≤ ( _m_[2] _/am_[2][)][ �][∞] _n_ = _m[n]_[−][2][≤] _[Cma] m_[−][2][, so] 

**==> picture [121 x 32] intentionally omitted <==**

Using (∗) now, we conclude[�][∞] _n_ =1[var (] _[Y][n][/a][n]_[)] _[ <]_[ ∞][.] 

85 

_2.5 Convergence of Random Series_ 

The last step is to show _ETn/an_ → 0. To begin, we note that if _E_ | _Xi_ | = ∞, �∞ _n_ =1 _[P]_[(][|] _[X][i]_[|] _[ > a][n]_[)] _[ <]_[ ∞][,][and] _[a][n][/n]_[ ↑][we][must][have] _[a][n][/n]_[ ↑∞][.][To][estimate] _ETn/an_ now, we observe that 

**==> picture [234 x 64] intentionally omitted <==**

where the last inequality holds for any fixed _N_ . Since _an/n_ →∞, the first term converges to 0. Since _m/am_ ↓, the second is 

**==> picture [176 x 73] intentionally omitted <==**

(∗) shows that the sum is finite, so it is small if _N_ is large and the desired result follows. ■ 

## _**Exercises**_ 

**2.5.3.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. standard normals. Show that for any _t_ 

**==> picture [152 x 31] intentionally omitted <==**

We will see this series again at the end of Section 8.1. 

**2.5.4.** Let _X_ 1 _, X_ 2 _, . . ._ be independent with _EXn_ = 0, var ( _Xn_ ) = _σn_[2][. (i) Show that] if[�] _n[σ]_[ 2] _n[/n]_[2] _[<]_[ ∞][then][�] _n[X][n][/n]_[converges][a.s.][and][hence] _[n]_[−][1][ �] _[n] m_ =1 _[X][m]_[→][0] a.s. (ii) Suppose[�] _σn_[2] _[/n]_[2][= ∞][and][without][loss][of][generality][that] _[σ]_[ 2] _n_[≤] _[n]_[2][for] all _n_ . Show that there are independent random variables _Xn_ with _EXn_ = 0 and var ( _Xn_ ) ≤ _σn_[2][so that] _[ X][n][/n]_[ and hence] _[ n]_[−][1][ �] _m_ ≤ _n[X][m]_[ does not converge to 0 a.s.] 

**2.5.5.** Let _Xn_ ≥ 0 be independent for _n_ ≥ 1. The following are equivalent: (i)[�][∞] _n_ =1 _[X][n][<]_[ ∞][a.s.][(ii)][ �][∞] _n_ =1[[] _[P]_[ (] _[X][n][>]_[ 1)][ +] _[ E]_[(] _[X][n]_[1][(] _[X] n_[≤][1)][)]] _[ <]_[ ∞] (iii)[�][∞] _n_ =1 _[E]_[(] _[X][n][/]_[(1][ +] _[ X][n]_[))] _[ <]_[ ∞][.] 

**2.5.6.** Let _ψ_ ( _x_ ) = _x_[2] when | _x_ | ≤ 1 and = | _x_ | when | _x_ | ≥ 1. Show that if _X_ 1 _, X_ 2 _, . . ._ are independent with _EXn_ = 0 and[�][∞] _n_ =1 _[Eψ]_[(] _[X][n]_[)] _[ <]_[ ∞][,][then] ∞ � _n_ =1 _[X][n]_[ converges a.s.] 

**2.5.7.** Let _Xn_ be independent. Suppose[�][∞] _n_ =1 _[E]_[|] _[X][n]_[|] _[p]_[(] _[n]_[)] _[<]_[ ∞][where 0] _[ < p]_[(] _[n]_[)][ ≤][2] for all _n_ and _EXn_ = 0 when _p_ ( _n_ ) _>_ 1. Show that[�][∞] _n_ =1 _[X][n]_[ converges a.s.] 

86 

_Laws of Large Numbers_ 

**2.5.8.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. and not ≡ 0. Then the radius of convergence of the power series[�] _n_ ≥1 _[X][n]_[(] _[ω]_[)] _[z][n]_[(i.e.,] _[r]_[(] _[ω]_[)][ =][ sup][{] _[c]_[ :][ �][|] _[X][n]_[(] _[ω]_[)][|] _[c][n][<]_[ ∞}][)][is][1][a.s.][or] 0 a.s., according as _E_ log[+] | _X_ 1| _<_ ∞ or = ∞ where log[+] _x_ = max(log _x,_ 0). 

**2.5.9.** Let _X_ 1 _, X_ 2 _, . . ._ be independent and let _Sm,n_ = _Xm_ +1 + · · · + _Xn_ . Then 

**==> picture [315 x 27] intentionally omitted <==**

**2.5.10.** Use ( _⋆_ ) to prove a theorem of P. L´evy: Let _X_ 1 _, X_ 2 _, . . ._ be independent and let _Sn_ = _X_ 1 + · · · + _Xn_ . If lim _n_ →∞ _Sn_ exists in probability, then it also exists a.s. 

**2.5.11.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. and _Sn_ = _X_ 1 + · · · + _Xn_ . Use ( _⋆_ ) to conclude that if _Sn/n_ → 0 in probability, then (max1≤ _m_ ≤ _n Sm_ ) _/n_ → 0 in probability. 

**2.5.12.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. and _Sn_ = _X_ 1 + · · · + _Xn_ . Suppose _an_ ↑∞ and _a_ (2 _[n]_ ) _/a_ (2 _[n]_[−][1] ) is bounded. (i) Use ( _⋆_ ) to show that if _Sn/a_ ( _n_ ) → 0 in probability and _S_ 2 _[n] /a_ (2 _[n]_ ) → 0 a.s., then _Sn/a_ ( _n_ ) → 0 a.s. (ii) Suppose in addition that _EX_ 1 = 0 and _EX_[2] 1 _[<]_[ ∞][. Use the previous exercise and Chebyshev’s inequality to conclude] that _Sn/n_[1] _[/]_[2] (log2 _n_ )[1] _[/]_[2][+] _[ϵ]_ → 0 a.s. 

## **2.6 Large Deviations*** 

Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. and let _Sn_ = _X_ 1 + · · · + _Xn_ . In this section, we will investigate the rate at which _P_ ( _Sn > na_ ) → 0 for _a > µ_ = _EXi_ . We will ultimately conclude that if the **moment-generating function** _ϕ_ ( _θ_ ) = _E_ exp( _θXi_ ) _<_ ∞ for some _θ >_ 0, _P_ ( _Sn_ ≥ _na_ ) → 0 exponentially rapidly and we will identify 

**==> picture [137 x 24] intentionally omitted <==**

Our first step is to prove that the limit exists. This is based on an observation that will be useful several times below. Let _πn_ = _P_ ( _Sn_ ≥ _na_ ) _._ 

**==> picture [215 x 11] intentionally omitted <==**

since _Sm_ and _Sn_ + _m_ − _Sm_ are independent. Letting _γn_ = log _πn_ transforms multiplication into addition. 

**Lemma 2.6.1.** _If γm_ + _n_ ≥ _γm_ + _γn then as n_ →∞ _, γn/n_ → sup _m γm/m._ 

_Proof._ Clearly, lim sup _γn/n_ ≤ sup _γm/m_ . To complete the proof, it suffices to prove that for any _m_ liminf _γn/n_ ≥ _γm/m_ . Writing _n_ = _km_ + _ℓ_ with 0 ≤ _ℓ< m_ and making repeated use of the hypothesis gives _γn_ ≥ _kγm_ + _γℓ_ . Dividing by _n_ = _km_ + _ℓ_ gives 

**==> picture [149 x 27] intentionally omitted <==**

_2.6 Large Deviations_ 

87 

Letting _n_ →∞ and recalling _n_ = _km_ + _ℓ_ with 0 ≤ _ℓ< m_ gives the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

Lemma 2.6.1 implies that lim _n_ →∞ _n_[1][log] _[ P]_[(] _[S][n]_[≥] _[na]_[)][ =] _[ γ]_[ (] _[a]_[)][exists][≤][0.][It][fol-] lows from the formula for the limit that 

**==> picture [226 x 13] intentionally omitted <==**

The last two observations give us some useful information about _γ_ ( _a_ ). 

**Exercise 2.6.1.** The following are equivalent: (a) _γ_ ( _a_ ) = −∞, (b) _P_ ( _X_ 1 ≥ _a_ ) = 0, and (c) _P_ ( _Sn_ ≥ _na_ ) = 0 for all _n._ 

**Exercise 2.6.2.** Use the definition to conclude that if _λ_ ∈ [0 _,_ 1] is rational, then _γ_ ( _λa_ + (1 − _λ_ ) _b_ ) ≥ _λγ_ ( _a_ ) + (1 − _λ_ ) _γ_ ( _b_ ). Use monotonicity to conclude that the last relationship holds for all _λ_ ∈ [0 _,_ 1] so _γ_ is concave and hence Lipschitz continuous on compact subsets of _γ_ ( _a_ ) _>_ −∞. 

The conclusions above are valid for any distribution. For the rest of this section, we will suppose: 

(H1) _ϕ_ ( _θ_ ) = _E_ exp( _θXi_ ) _<_ ∞ for some _θ >_ 0 

Let _θ_ + = sup{ _θ_ : _φ_ ( _θ_ ) _<_ ∞}, _θ_ − = inf{ _θ_ : _φ_ ( _θ_ ) _<_ ∞} and note that _φ_ ( _θ_ ) _<_ ∞ for _θ_ ∈ ( _θ_ − _, θ_ +). (H1) implies that _EXi_[+] _[<]_[ ∞][so] _[µ]_[ =] _[ EX]_[+][ −] _[EX]_[−][∈][[][−∞] _[,]_[ ∞][).][If] _θ >_ 0 Chebyshev’s inequality implies 

**==> picture [174 x 13] intentionally omitted <==**

or letting _κ_ ( _θ_ ) = log _ϕ_ ( _θ_ ) 

**==> picture [259 x 11] intentionally omitted <==**

Our first goal is to show: 

**==> picture [287 x 11] intentionally omitted <==**

_Proof. κ_ (0) = log _ϕ_ (0) = 0, so it suffices to show that (i) _κ_ is continuous at 0, (ii) differentiable on (0 _, θ_ +), and (iii) _κ_[′] ( _θ_ ) → _µ_ as _θ_ → 0. For then 

**==> picture [154 x 28] intentionally omitted <==**

for small _θ_ . 

Let _F_ ( _x_ ) = _P_ ( _Xi_ ≤ _x_ ). To prove (i), we note that if 0 _< θ < θ_ 0 _< θ_ − 

**==> picture [212 x 13] intentionally omitted <==**

_Laws of Large Numbers_ 

88 

so by the dominated convergence theorem as _θ_ → 0 

**==> picture [117 x 25] intentionally omitted <==**

To prove (ii) we note that if | _h_ | _< h_ 0, then 

**==> picture [157 x 28] intentionally omitted <==**

so an application of the dominated convergence theorem shows that 

**==> picture [174 x 89] intentionally omitted <==**

From the last equation, it follows that _κ_ ( _θ_ ) = log _φ_ ( _θ_ ) has _κ_[′] ( _θ_ ) = _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ). Using (∗) and the dominated convergence theorem gives (iii), and the proof is complete. ■ 

Having found an upper bound on _P_ ( _Sn_ ≥ _na_ ), it is natural to optimize it by finding the maximum of _θa_ − _κ_ ( _θ_ ): 

**==> picture [166 x 24] intentionally omitted <==**

so (assuming things are nice) the maximum occurs when _a_ = _ϕ_[′] ( _θ_ ) _/ϕ_ ( _θ_ ). To turn the parenthetical clause into a mathematical hypothesis, we begin by defining 

**==> picture [131 x 27] intentionally omitted <==**

whenever _φ_ ( _θ_ ) _<_ ∞. It follows from the proof of Lemma 2.6.2 that if _θ_ ∈ ( _θ_ − _, θ_ +), _Fθ_ is a distribution function with mean 

**==> picture [206 x 27] intentionally omitted <==**

Repeating the proof in Lemma 2.6.2, it is easy to see that if _θ_ ∈ ( _θ_ − _, θ_ +), then 

**==> picture [117 x 26] intentionally omitted <==**

So we have 

**==> picture [310 x 29] intentionally omitted <==**

since the last expression is the variance of _Fθ_ . If we assume 

(H2) the distribution _F_ is not a point mass at _µ_ 

_2.6 Large Deviations_ 

89 

then _ϕ_[′] ( _θ_ ) _/ϕ_ ( _θ_ ) is strictly increasing and _aθ_ − log _φ_ ( _θ_ ) is concave. Since we have _ϕ_[′] (0) _/ϕ_ (0) = _µ_ , this shows that for each _a > µ_ there is at most one _θa_ ≥ 0 that solves _a_ = _ϕ_[′] ( _θa_ ) _/ϕ_ ( _θa_ ), and this value of _θ_ maximizes _aθ_ − log _ϕ_ ( _θ_ ). Before discussing the existence of _θa_ , we will consider some examples. 

## **Example 2.6.1. Normal distribution.** 

**==> picture [339 x 25] intentionally omitted <==**

The integrand in the last integral is the density of a normal distribution with mean _θ_ and variance 1, so _ϕ_ ( _θ_ ) = exp( _θ_[2] _/_ 2), _θ_ ∈ (−∞ _,_ ∞). In this case, _ϕ_[′] ( _θ_ ) _/ϕ_ ( _θ_ ) = _θ_ and 

**==> picture [182 x 27] intentionally omitted <==**

is a normal distribution with mean _θ_ and variance 1. 

## **Example 2.6.2. Exponential distribution with parameter** _λ_ **.** If _θ < λ_ 

**==> picture [135 x 27] intentionally omitted <==**

_ϕ_[′] ( _θ_ ) _ϕ_ ( _θ_ ) = 1 _/_ ( _λ_ − _θ_ ) and 

**==> picture [140 x 26] intentionally omitted <==**

is an exponential distribution with parameter _λ_ − _θ_ and hence mean 1 _/_ ( _λ_ − _θ_ ). 

**Example 2.6.3. Coin flips.** _P_ ( _Xi_ = 1) = _P_ ( _Xi_ = −1) = 1 _/_ 2 

**==> picture [160 x 33] intentionally omitted <==**

_Fθ_ ({ _x_ }) _/F_ ({ _x_ }) = _e[θx] /φ_ ( _θ_ ) so 

**==> picture [270 x 13] intentionally omitted <==**

**Example 2.6.4. Perverted exponential.** Let _g_ ( _x_ ) = _Cx_[−][3] _e_[−] _[x]_ for _x_ ≥ 1, _g_ ( _x_ ) = 0 otherwise, and choose _C_ so that _g_ is a probability density. In this case, 

**==> picture [120 x 25] intentionally omitted <==**

if and only if _θ_ ≤ 1, and when _θ_ ≤ 1, we have 

**==> picture [231 x 27] intentionally omitted <==**

Recall _θ_ + = sup{ _θ_ : _ϕ_ ( _θ_ ) _<_ ∞}. In Examples 2.6.1 and 2.6.2, we have _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ) ↑∞ as _θ_ ↑ _θ_ + so we can solve _a_ = _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ) for any _a > µ_ . In 

_Laws of Large Numbers_ 

90 

Example 2.6.3, _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ) ↑ 1 as _θ_ →∞, but we cannot hope for much more since _F_ and hence _Fθ_ is supported on {−1 _,_ 1}. 

**Exercise 2.6.3.** Let _xo_ = sup{ _x_ : _F_ ( _x_ ) _<_ 1}. Show that if _xo <_ ∞ then _φ_ ( _θ_ ) _<_ ∞ for all _θ >_ 0 and _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ) → _xo_ as _θ_ ↑∞. 

Example 2.6.4 presents a problem since we cannot solve _a_ = _ϕ_[′] ( _θ_ ) _/ϕ_ ( _θ_ ) when _a >_ 2. Theorem 2.6.5 will cover this problem case, but first we will treat the cases in which we can solve the equation. 

**Theorem 2.6.3.** _Suppose in addition to (H1) and (H2) that there is a θa_ ∈ (0 _, θ_ +) _so that a_ = _ϕ_[′] ( _θa_ ) _/ϕ_ ( _θa_ ) _. Then, as n_ →∞ _,_ 

**==> picture [183 x 13] intentionally omitted <==**

_Proof._ The fact that the limsup of the left-hand side ≤ the right-hand side follows from (2.6.2). To prove the other inequality, pick _λ_ ∈ ( _θa, θ_ +), let _X_ 1 _[λ][, X]_ 2 _[λ][, . . .]_[ be] i.i.d. with distribution _Fλ_ and let _Sn[λ]_[=] _[ X]_ 1 _[λ]_[+ · · · +] _[ X] n[λ]_[.][Writing] _[dF/dF][λ]_[for][the] Radon-Nikodym derivative of the associated measures, it is immediate from the definition that _dF/dFλ_ = _e_[−] _[λx] ϕ_ ( _λ_ ). If we let _Fλ[n]_[and] _[ F][ n]_[denote the distributions] of _Sn[λ]_[and] _[ S][n]_[, then] 

**==> picture [153 x 27] intentionally omitted <==**

_Proof._ We will prove this by induction. The result holds when _n_ = 1. For _n >_ 1, we note that 

**==> picture [227 x 117] intentionally omitted <==**

where in the last two equalities we have used Theorem 1.6.9 for ( _Sn[λ]_ −1 _[, X] n[λ]_[)] and _Sn[λ]_[.] ■ 

If _ν > a_ , then the lemma and monotonicity imply 

**==> picture [344 x 26] intentionally omitted <==**

_2.6 Large Deviations_ 

91 

_Fλ_ has mean _ϕ_[′] ( _λ_ ) _/ϕ_ ( _λ_ ), so if we have _a < ϕ_[′] ( _λ_ ) _/ϕ_ ( _λ_ ) _< ν_ , then the weak law of large numbers implies 

**==> picture [152 x 12] intentionally omitted <==**

From the last conclusion and (∗) it follows that 

**==> picture [203 x 17] intentionally omitted <==**

Since _λ > θa_ and _ν > a_ are arbitrary, the proof is complete. ■ 

To get a feel for what the answers look like, we consider our examples. To prepare for the computations, we recall some important information: 

**==> picture [266 x 36] intentionally omitted <==**

**Normal distribution.** (Example 2.6.1): 

**==> picture [172 x 33] intentionally omitted <==**

**Exercise 2.6.4.** Check the last result by observing that _Sn_ has a normal distribution with mean 0 and variance _n_ , and then using Theorem 1.2.3. 

**Exponential distribution.** (Example 2.6.2) with _λ_ = 1: 

**==> picture [274 x 32] intentionally omitted <==**

With these two examples as models, the reader should be able to do 

**Exercise 2.6.5.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. Poisson with mean 1, and let _Sn_ = _X_ 1 + · · · + _Xn_ . Find lim _n_ →∞(1 _/n_ ) log _P_ ( _Sn_ ≥ _na_ ) for _a >_ 1. The answer and another proof can be found in Exercise 3.1.4. 

**Coin flips.** (Example 2.6.3). Here we take a different approach. To find the _θ_ that makes the mean of _Fθ_ = _a_ , we set _Fθ_ ({1}) = _e[θ] /_ ( _e[θ]_ + _e_[−] _[θ]_ ) = (1 + _a_ ) _/_ 2. Letting _x_ = _e[θ]_ gives 

**==> picture [233 x 12] intentionally omitted <==**

**==> picture [324 x 12] intentionally omitted <==**

**==> picture [312 x 47] intentionally omitted <==**

_Laws of Large Numbers_ 

92 

In Exercise 3.1.3, this result will be proved by a direct computation. Since the formula for _γ_ ( _a_ ) is rather ugly, the following simpler bound is useful. 

**Exercise 2.6.6.** Show that for coin flips _ϕ_ ( _θ_ ) ≤ exp( _ϕ_ ( _θ_ ) − 1) ≤ exp( _βθ_[2] ) for _θ_ ≤ 1 where _β_ =[�][∞] _n_ =1[1] _[/]_[(2] _[n]_[)!][ ≈][0] _[.]_[586, and use (][2.6.2][) to conclude that] _[ P]_[(] _[S][n]_[≥] _an_ ) ≤ exp(− _na_[2] _/_ 4 _β_ ) for all _a_ ∈ [0 _,_ 1]. It is customary to simplify this further by using _β_ ≤[�][∞] _n_ =1[2][−] _[n]_[=][ 1.] 

Turning now to the problematic values for which we cannot solve _a_ = _φ_[′] ( _θa_ ) _/φ_ ( _θa_ ), we begin by observing that if _xo_ = sup{ _x_ : _F_ ( _x_ ) _<_ 1} and _F_ is not a point mass at _xo_ , then _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ) ↑ _x_ 0 as _θ_ ↑∞ but _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ) _< x_ 0 for all _θ <_ ∞. However, the result for _a_ = _xo_ is trivial: 

**==> picture [212 x 24] intentionally omitted <==**

**Exercise 2.6.7.** Show that as _a_ ↑ _xo_ , _γ_ ( _a_ ) ↓ log _P_ ( _Xi_ = _xo_ ). 

When _xo_ = ∞, _φ_[′] ( _θ_ ) _/φ_ ( _θ_ ) ↑∞ as _θ_ ↑∞, so the only case that remains is covered by 

**Theorem 2.6.5.** _Suppose xo_ = ∞ _, θ_ + _<_ ∞ _, and ϕ_[′] ( _θ_ ) _/ϕ_ ( _θ_ ) _increases to a finite limit a_ 0 _as θ_ ↑ _θ_ + _. If a_ 0 ≤ _a <_ ∞ 

**==> picture [189 x 13] intentionally omitted <==**

_that is, γ_ ( _a_ ) _is linear for a_ ≥ _a_ 0 _._ 

_Proof._ Since (log _ϕ_ ( _θ_ ))[′] = _ϕ_[′] ( _θ_ ) _/ϕ_ ( _θ_ ), integrating from 0 to _θ_ + shows that log( _ϕ_ ( _θ_ +)) _<_ ∞. Letting _θ_ = _θ_ + in (2.6.2) shows that the limsup of the left-hand side ≤ the right-hand side. To get the other direction we will use the transformed distribution _Fλ_ , for _λ_ = _θ_ +. Letting _θ_ ↑ _θ_ + and using the dominated convergence theorem for _x_ ≤ 0 and the monotone convergence theorem for _x_ ≥ 0, we see that _Fλ_ has mean _a_ 0. From (∗) in the proof of Theorem 2.6.3, we see that if _a_ 0 ≤ _a < ν_ = _a_ + 3 _ϵ_ 

**==> picture [202 x 14] intentionally omitted <==**

and hence 

**==> picture [270 x 24] intentionally omitted <==**

_2.6 Large Deviations_ 

93 

Letting _X_ 1 _[λ][, X]_ 2 _[λ][, . . .]_[ be i.i.d. with distribution] _[ F][λ]_[ and] _[ S] n[λ]_[=] _[ X]_ 1 _[λ]_[+ · · · +] _[ X] n[λ]_[, we have] 

**==> picture [238 x 13] intentionally omitted <==**

**==> picture [224 x 44] intentionally omitted <==**

for large _n_ by the weak law of large numbers. To get a lower bound on the right-hand side of the last equation, we observe that 

**==> picture [284 x 25] intentionally omitted <==**

for if the lim sup was _<_ 0, we would have _E_ exp( _ηX_ 1 _[λ]_[)] _[ <]_[ ∞][for some] _[ η >]_[ 0 and] hence _E_ exp(( _λ_ + _η_ ) _X_ 1) _<_ ∞, contradicting the definition of _λ_ = _θ_ +. To finish the argument now, we recall that Theorem 2.6.1 implies that 

**==> picture [138 x 24] intentionally omitted <==**

exists, so our lower bound on the lim sup is good enough. ■ 

By adapting the proof of the last result, you can show that (H1) is necessary for exponential convergence: 

**Exercise 2.6.8.** Suppose _EXi_ = 0 and _E_ exp( _θXi_ ) = ∞ for all _θ >_ 0. Then 

**==> picture [161 x 24] intentionally omitted <==**

**Exercise 2.6.9.** Suppose _EXi_ = 0. Show that if _ϵ >_ 0 then 

**==> picture [198 x 15] intentionally omitted <==**

Hint: Let _Fn_ = { _Xi_ ≥ _n_ ( _a_ + _ϵ_ ) for exactly one _i_ ≤ _n_ }. 

**3** 

## Central Limit Theorems 

The first four sections of this chapter develop the central limit theorem. The last five treat various extensions and complements. We begin this chapter by considering special cases of these results that can be treated by elementary computations. 

## **3.1 The De Moivre-Laplace Theorem** 

Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _X_ 1 = 1) = _P_ ( _X_ 1 = −1) = 1 _/_ 2 and let _Sn_ = _X_ 1 + · · · + _Xn_ . In words, we are betting $1 on the flipping of a fair coin and _Sn_ is our winnings at time _n_ . If _n_ and _k_ are integers 

**==> picture [131 x 27] intentionally omitted <==**

since _S_ 2 _n_ = 2 _k_ if and only if there are _n_ + _k_ flips that are +1 and _n_ − _k_ flips that are −1 in the first 2 _n_ . The first factor gives the number of such outcomes and the second the probability of each one. **Stirling’s formula** (see Feller, Vol. I., 1968, p. 52) tells us 

**==> picture [248 x 13] intentionally omitted <==**

where _an_ ∼ _bn_ means _an/bn_ → 1 as _n_ →∞, so 

**==> picture [290 x 61] intentionally omitted <==**

and we have 

**==> picture [301 x 65] intentionally omitted <==**

94 

95 

_3.1 The De Moivre-Laplace Theorem_ 

The first two terms on the right are 

**==> picture [183 x 30] intentionally omitted <==**

A little calculus shows that: 

**Lemma 3.1.1.** _If cj_ → 0 _, aj_ →∞ _and aj cj_ → _λ then_ (1 + _cj_ ) _[a][j]_ → _e[λ] ._ 

_Proof._ As _x_ → 0, log(1 + _x_ ) _/x_ → 1, so _aj_ log(1 + _cj_ ) → _λ_ , and the desired result follows. ■ 

**Exercise 3.1.1.** Generalize the last proof to conclude that if max1≤ _j_ ≤ _n_ | _cj,n_ | → 0, _n n_ � _j_ =1 _[c][j,n]_[→] _[λ]_[, and sup] _n_ � _j_ =1[|] _[c][j,n]_[|] _[ <]_[ ∞][then][ �] _[n] j_ =1[(1][ +] _[ c][j,n]_[)][ →] _[e][λ]_[.] 

Using Lemma 3.1.1 now, we see that if 2 _k_ = _x_ √2 _n_ , that is, _k_ = _x_ ~~[√]~~ _n/_ 2, then 

**==> picture [208 x 100] intentionally omitted <==**

For this choice of _k_ , _k/n_ → 0, so 

**==> picture [152 x 30] intentionally omitted <==**

and putting things together gives: 

**Theorem 3.1.2.** _If_ 2 _k/_ √2 _n_ → _x then P_ ( _S_ 2 _n_ = 2 _k_ ) ∼ ( _πn_ )[−][1] _[/]_[2] _e_[−] _[x]_[2] _[/]_[2] _._ 

Our next step is to compute 

**==> picture [252 x 28] intentionally omitted <==**

Changing variables _m_ = _x_ ~~√~~ 2 _n_ , we have that the above is 

**==> picture [183 x 29] intentionally omitted <==**

where 2 **Z** _/_ √2 _n_ = {2 _z/_ ~~√~~ 2 _n_ : _z_ ∈ **Z** }. We have multiplied and divided by ~~√~~ 2 since the space between points in the sum is (2 _/n_ )[1] _[/]_[2] , so if _n_ is large, the sum above is 

**==> picture [104 x 28] intentionally omitted <==**

96 

_Central Limit Theorems_ 

The integrand is the density of the (standard) normal distribution, so, changing notation, we can write the last quantity as _P_ ( _a_ ≤ _χ_ ≤ _b_ ) where _χ_ is a random variable with that distribution. 

It is not hard to fill in the details to get: 

## **Theorem 3.1.3. The De Moivre-Laplace Theorem.** _If a < b then as m_ →∞ 

**==> picture [203 x 28] intentionally omitted <==**

(To remove the restriction to even integers observe _S_ 2 _n_ +1 = _S_ 2 _n_ ± 1 _._ ) The last result is a special case of the central limit theorem given in Section 3.4, so further details are left to the reader. 

## _**Exercises**_ 

The next three exercises illustrate the use of Stirling’s formula. In them, _X_ 1 _, X_ 2 _, . . ._ are i.i.d. and _Sn_ = _X_ 1 + · · · + _Xn_ . 

**3.1.2.** If the _Xi_ have a Poisson distribution with mean 1, then _Sn_ has a Poisson distribution with mean _n_ , i.e., _P_ ( _Sn_ = _k_ ) = _e_[−] _[n] n[k] /k_ ! Use Stirling’s formula to show that if ( _k_ − _n_ ) _/_[√] _n_ → _x_ then 

**==> picture [147 x 14] intentionally omitted <==**

As in the case of coin flips it follows that 

**==> picture [227 x 29] intentionally omitted <==**

but proving the last conclusion is not part of the exercise. 

In the next two examples you should begin by considering _P_ ( _Sn_ = _k_ ) when _k/n_ → _a_ and then relate _P_ ( _Sn_ = _j_ + 1) to _P_ ( _Sn_ = _j_ ) to show _P_ ( _Sn_ ≥ _k_ ) ≤ _CP_ ( _Sn_ = _k_ ). 

**3.1.3.** Suppose _P_ ( _Xi_ = 1) = _P_ ( _Xi_ = −1) = 1 _/_ 2. Show that if _a_ ∈ (0 _,_ 1) 

**==> picture [141 x 24] intentionally omitted <==**

where _γ_ ( _a_ ) =[1] 2[{][(1][ +] _[ a]_[) log(1][ +] _[ a]_[)][ +][ (1][ −] _[a]_[) log(1][ −] _[a]_[)][}] _[.]_ 

**==> picture [320 x 12] intentionally omitted <==**

**==> picture [164 x 24] intentionally omitted <==**

_3.2 Weak Convergence_ 

97 

## **3.2 Weak Convergence** 

In this section, we will define the type of convergence that appears in the central limit theorem and explore some of its properties. A sequence of distribution functions is said to **converge weakly** to a limit _F_ (written _Fn_ ⇒ _F_ ) if _Fn_ ( _y_ ) → _F_ ( _y_ ) for all _y_ that are continuity points of _F_ . A sequence of random variables _Xn_ is said to **converge weakly** or **converge in distribution** to a limit _X_ ∞ (written _Xn_ ⇒ _X_ ∞) if their distribution functions _Fn_ ( _x_ ) = _P_ ( _Xn_ ≤ _x_ ) converge weakly. To see that convergence at continuity points is enough to identify the limit, observe that _F_ is right continuous and by Exercise 1.2.3, the discontinuities of _F_ are at most a countable set. 

## **3.2.1** _**Examples**_ 

Two examples of weak convergence that we have seen earlier are: 

**Example 3.2.1.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xi_ = 1) = _P_ ( _Xi_ = −1) = 1 _/_ 2 and let _Sn_ = _X_ 1 + · · · + _Xn_ . Then Theorem 3.1.3 implies 

**==> picture [225 x 26] intentionally omitted <==**

**Example 3.2.2.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with distribution _F_ . The Glivenko-Cantelli theorem (Theorem 2.4.7) implies that for almost every _ω_ , 

**==> picture [196 x 32] intentionally omitted <==**

In the last two examples convergence occurred for all _y_ , even though in the second case the distribution function could have discontinuities. The next example shows why we restrict our attention to continuity points. 

**Example 3.2.3.** Let _X_ have distribution _F_ . Then _X_ + 1 _/n_ has distribution 

**==> picture [184 x 10] intentionally omitted <==**

As _n_ →∞, _Fn_ ( _x_ ) → _F_ ( _x_ −) = lim _y_ ↑ _x F_ ( _y_ ), so convergence only occurs at continuity points. 

**Example 3.2.4. Waiting for rare events.** Let _Xp_ be the number of trials needed to get a success in a sequence of independent trials with success probability _p_ . Then _P_ ( _Xp_ ≥ _n_ ) = (1 − _p_ ) _[n]_[−][1] for _n_ = 1 _,_ 2 _,_ 3 _, . . . ,_ and it follows from Lemma 3.1.1 that as _p_ → 0, 

**==> picture [158 x 13] intentionally omitted <==**

In words, _pXp_ converges weakly to an exponential distribution. 

_Central Limit Theorems_ 

98 

**Example 3.2.5. Birthday problem.** Let _X_ 1 _, X_ 2 _, . . ._ be independent and uniformly distributed on {1 _, . . . , N_ }, and let _TN_ = min{ _n_ : _Xn_ = _Xm_ for some _m < n_ } _._ 

**==> picture [146 x 32] intentionally omitted <==**

When _N_ = 365, this is the probability that two people in a group of size _n_ do not have the same birthday (assuming all birthdays are equally likely). Using Exercise 3.1.1, it is easy to see that 

**==> picture [208 x 13] intentionally omitted <==**

Taking _N_ = 365 and noting 22 _/_ √365 = 1 _._ 1515 and (1 _._ 1515)[2] _/_ 2 = 0 _._ 6630, this says that 

**==> picture [147 x 13] intentionally omitted <==**

This answer is 2% smaller than the true probability 0.524. 

Before giving our sixth example, we need a simple result called **Scheff´e’s theorem** . Suppose we have probability densities _fn_ , 1 ≤ _n_ ≤∞, and _fn_ → _f_ ∞ pointwise as _n_ →∞. Then for all Borel sets _B_ 

**==> picture [275 x 58] intentionally omitted <==**

by the dominated convergence theorem, the equality following from the fact that the _fn_ ≥ 0 and have integral = 1. Writing _µn_ for the corresponding measures, we have shown that the **total variation norm** 

**==> picture [187 x 18] intentionally omitted <==**

a conclusion stronger than weak convergence. (Take _B_ = (−∞ _, x_ ] _._ ) The example _µn_ = _a_ point mass at 1 _/n_ (with 1 _/_ ∞= 0) shows that we may have _µn_ ⇒ _µ_ ∞ with ∥ _µn_ − _µ_ ∞∥= 1 for all _n._ 

**Exercise 3.2.1.** Give an example of random variables _Xn_ with densities _fn_ so that _Xn_ ⇒ a uniform distribution on (0,1) but _fn_ ( _x_ ) does not converge to 1 for any _x_ ∈ [0 _,_ 1] _._ 

**Example 3.2.6. Central order statistic.** Put (2 _n_ + 1) points at random in (0,1), that is, with locations that are independent and uniformly distributed. Let _Vn_ +1 be the ( _n_ + 1)th largest point. It is easy to see that 

_3.2 Weak Convergence_ 

99 

**Lemma 3.2.1.** _Vn_ +1 _has density function_ 

**==> picture [162 x 27] intentionally omitted <==**

_Proof._ There are 2 _n_ + 1 ways to pick the observation that falls at _x_ , then we have to pick _n_ indices for observations _< x_ , which can be done in �2 _nn_ � ways. Once we have decided on the indices that will land _< x_ and _> x_ , the probability the corresponding random variables will do what we want is _x[n]_ (1 − _x_ ) _[n]_ , and the probability density that the remaining one will land at _x_ is 1. If you don’t like the previous sentence, compute the probability _X_ 1 _< x_ − _ϵ, . . . , Xn < x_ − _ϵ_ , _x_ − _ϵ < Xn_ +1 _< x_ + _ϵ_ , _Xn_ +2 _> x_ + _ϵ, . . . X_ 2 _n_ +1 _> x_ + _ϵ_ , then let _ϵ_ → 0. ■ 

To compute the density function of _Yn_ = 2( _Vn_ +1 − 1 _/_ 2) ~~√~~ 2 _n_ , we use Exercise 1.2.5, or simply change variables _x_ = 1 _/_ 2 + _y/_ 2 ~~√~~ 2 _n_ , _dx_ = _dy/_ 2 ~~√~~ 2 _n_ to get 

**==> picture [275 x 62] intentionally omitted <==**

The first factor is _P_ ( _S_ 2 _n_ = 0) for a simple random walk, so Theorem 3.1.2 and Lemma 3.1.1 imply that 

**==> picture [192 x 14] intentionally omitted <==**

Here and in what follows we write _P_ ( _Yn_ = _y_ ) for the density function of _Yn_ . Using Scheff´e’s theorem now, we conclude that _Yn_ converges weakly to a standard normal distribution. 

**Exercise 3.2.2. Convergence of maxima.** Let _X_ 1 _, X_ 2 _, . . ._ be independent with distribution _F_ , and let _Mn_ = max _m_ ≤ _n Xm_ . Then _P_ ( _Mn_ ≤ _x_ ) = _F_ ( _x_ ) _[n]_ . Prove the following limit laws for _Mn_ : 

**==> picture [274 x 11] intentionally omitted <==**

**==> picture [143 x 13] intentionally omitted <==**

(ii) If _F_ ( _x_ ) = 1 −| _x_ | _[β]_ for −1 ≤ _x_ ≤ 0 where _β >_ 0, then for _y <_ 0, 

**==> picture [139 x 13] intentionally omitted <==**

(iii) If _F_ ( _x_ ) = 1 − _e_[−] _[x]_ for _x_ ≥ 0 then for all _y_ ∈ (−∞ _,_ ∞) 

**==> picture [153 x 11] intentionally omitted <==**

The limits that appear above are called the **extreme value distributions** . The last one is called the **double exponential** or **Gumbel distribution** . Necessary and 

_Central Limit Theorems_ 

100 

sufficient conditions for ( _Mn_ − _bn_ ) _/an_ to converge to these limits were obtained by Gnedenko (1943). For a recent treatment, see Resnick (1987). 

**Exercise 3.2.3.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. and have the standard normal distribution. (i) From Theorem 1.2.3, we know 

**==> picture [182 x 27] intentionally omitted <==**

Use this to conclude that for any real number _θ_ 

**==> picture [173 x 13] intentionally omitted <==**

(ii) Show that if we define _bn_ by _P_ ( _Xi > bn_ ) = 1 _/n_ 

**==> picture [158 x 11] intentionally omitted <==**

(iii) Show that _bn_ ∼ (2 log _n_ )[1] _[/]_[2] and conclude _Mn/_ (2 log _n_ )[1] _[/]_[2] → 1 in probability. 

## **3.2.2** _**Theory**_ 

The next result is useful for proving things about weak convergence. 

**Theorem 3.2.2.** _If Fn_ ⇒ _F_ ∞ _then there are random variables Yn,_ 1 ≤ _n_ ≤∞ _, with distribution Fn so that Yn_ → _Y_ ∞ _a.s._ 

_Proof._ Let _�_ = (0 _,_ 1), _F_ = Borel sets, _P_ = Lebesgue measure, and let _Yn_ ( _x_ ) = sup{ _y_ : _Fn_ ( _y_ ) _< x_ }. By Theorem 1.2.2, _Yn_ has distribution _Fn_ . We will now show that _Yn_ ( _x_ ) → _Y_ ∞( _x_ ) for all but a countable number of _x_ . To do this, it is convenient to write _Yn_ ( _x_ ) as _Fn_[−][1][(] _[x]_[) and drop the subscript when] _[ n]_[ = ∞][. We begin by identify-] ing the exceptional set. Let _ax_ = sup{ _y_ : _F_ ( _y_ ) _< x_ }, _bx_ = inf{ _y_ : _F_ ( _y_ ) _> x_ }, and _�_ 0 = { _x_ : ( _ax, bx_ ) = ∅} where ( _ax, bx_ ) is the open interval with the indicated endpoints. _�_ − _�_ 0 is countable since the ( _ax, bx_ ) are disjoint and each nonempty interval contains a different rational number. If _x_ ∈ _�_ 0 then _F_ ( _y_ ) _< x_ for _y < F_[−][1] ( _x_ ) and _F_ ( _z_ ) _> x_ for _z > F_[−][1] ( _x_ ). To prove that _Fn_[−][1][(] _[x]_[)][ →] _[F]_[ −][1][(] _[x]_[) for] _[ x]_[∈] _[�]_[0][, there] are two things to show: 

**==> picture [146 x 14] intentionally omitted <==**

_Proof of (a)._ Let _y < F_[−][1] ( _x_ ) be such that _F_ is continuous at _y_ . Since _x_ ∈ _�_ 0, _F_ ( _y_ ) _< x_ and if _n_ is sufficiently large _Fn_ ( _y_ ) _< x_ , that is, _Fn_[−][1][(] _[x]_[)][ ≥] _[y]_[. Since this] holds for all _y_ satisfying the indicated restrictions, the result follows. 

(b) lim sup _n_ →∞ _Fn_[−][1][(] _[x]_[)][ ≤] _[F]_[ −][1][(] _[x]_[)] 

_Proof of (b)._ Let _y > F_[−][1] ( _x_ ) be such that _F_ is continuous at _y_ . Since _x_ ∈ _�_ 0, _F_ ( _y_ ) _> x_ and if _n_ is sufficiently large _Fn_ ( _y_ ) _> x_ , that is, _Fn_[−][1][(] _[x]_[)][ ≤] _[y]_[. Since this] holds for all _y_ satisfying the indicated restrictions, the result follows and we have completed the proof. ■ 

_3.2 Weak Convergence_ 

101 

Theorem 3.2.2 allows us to immediately generalize some of our earlier results. 

**Exercise 3.2.4. Fatou’s lemma.** Let _g_ ≥ 0 be continuous. If _Xn_ ⇒ _X_ ∞ then 

**==> picture [119 x 15] intentionally omitted <==**

**Exercise 3.2.5. Integration to the limit.** Suppose _g, h_ are continuous with _g_ ( _x_ ) _>_ 0, and | _h_ ( _x_ )| _/g_ ( _x_ ) → 0 as | _x_ | →∞. If _Fn_ ⇒ _F_ and � _g_ ( _x_ ) _dFn_ ( _x_ ) ≤ _C <_ ∞, then 

**==> picture [148 x 26] intentionally omitted <==**

The next result illustrates the usefulness of Theorem 3.2.2 and gives an equivalent definition of weak convergence that makes sense in any topological space. 

**Theorem 3.2.3.** _Xn_ ⇒ _X_ ∞ _if and only if for every bounded continuous function g we have Eg_ ( _Xn_ ) → _Eg_ ( _X_ ∞) _._ 

_Proof._ Let _Yn_ have the same distribution as _Xn_ and converge a.s. Since _g_ is continuous, _g_ ( _Yn_ ) → _g_ ( _Y_ ∞) a.s. and the bounded convergence theorem implies 

**==> picture [190 x 11] intentionally omitted <==**

To prove the converse, let 

**==> picture [156 x 47] intentionally omitted <==**

Since _gx,ϵ_ ( _y_ ) = 1 for _y_ ≤ _x_ , _gx,ϵ_ is continuous, and _gx,ϵ_ ( _y_ ) = 0 for _y > x_ + _ϵ_ , 

lim sup _P_ ( _Xn_ ≤ _x_ ) ≤ lim sup _Egx,ϵ_ ( _Xn_ ) = _Egx,ϵ_ ( _X_ ∞) ≤ _P_ ( _X_ ∞ ≤ _x_ + _ϵ_ ) _n_ →∞ _n_ →∞ 

Letting _ϵ_ → 0 gives lim sup _n_ →∞ _P_ ( _Xn_ ≤ _x_ ) ≤ _P_ ( _X_ ∞ ≤ _x_ ). The last conclusion is valid for any _x_ . To get the other direction, we observe 

lim inf[≤] _[x]_[)][ ≥][lim inf] _n_ →∞ _[P]_[(] _[X][n] n_ →∞ _[Eg][x]_[−] _[ϵ,ϵ]_[(] _[X][n]_[)][ =] _[ Eg][x]_[−] _[ϵ,ϵ]_[(] _[X]_[∞][)][ ≥] _[P]_[(] _[X]_[∞][≤] _[x]_[ −] _[ϵ]_[)] Letting _ϵ_ → 0 gives lim inf _n_ →∞ _P_ ( _Xn_ ≤ _x_ ) ≥ _P_ ( _X_ ∞ _< x_ ) = _P_ ( _X_ ∞ ≤ _x_ ) if _x_ is a continuity point. The results for the lim sup and the lim inf combine to give the desired result. ■ 

The next result is a trivial but useful generalization of Theorem 3.2.3. 

**Theorem 3.2.4. Continuous mapping theorem.** _Let g be a measurable function and Dg_ = { _x_ : _g is discontinuous at x_ } _. If Xn_ ⇒ _X_ ∞ _and P_ ( _X_ ∞ ∈ _Dg_ ) = 0 _then g_ ( _Xn_ ) ⇒ _g_ ( _X_ ) _. If in addition g is bounded, then Eg_ ( _Xn_ ) → _Eg_ ( _X_ ∞) _._ 

_Central Limit Theorems_ 

102 

**Remark.** _Dg_ is always a Borel set. See Exercise 1.3.6. 

_Proof._ Let _Yn_ = _d Xn_ with _Yn_ → _Y_ ∞ a.s. If _f_ is continuous, then _Df_ ◦ _g_ ⊂ _Dg_ , so _P_ ( _Y_ ∞ ∈ _Df_ ◦ _g_ ) = 0, and it follows that _f_ ( _g_ ( _Yn_ )) → _f_ ( _g_ ( _Y_ ∞) a.s. If, in addition, _f_ is bounded, then the bounded convergence theorem implies _Ef_ ( _g_ ( _Yn_ )) → _Ef_ ( _g_ ( _Y_ ∞). Since this holds for all bounded continuous functions, it follows from Theorem 3.2.3 that _g_ ( _Xn_ ) ⇒ _g_ ( _X_ ∞). 

The second conclusion is easier. Since _P_ ( _Y_ ∞ ∈ _Dg_ ) = 0, _g_ ( _Yn_ ) → _g_ ( _Y_ ∞) a.s., and the desired result follows from the bounded convergence theorem. ■ 

The next result provides a number of useful alternative definitions of weak convergence. 

**Theorem 3.2.5.** _The following statements are equivalent:_ 

_(i) Xn_ ⇒ _X_ ∞ 

_(ii) For all open sets G,_ lim inf _n_ →∞ _P_ ( _Xn_ ∈ _G_ ) ≥ _P_ ( _X_ ∞ ∈ _G_ ) _._ 

_(iii) For all closed sets K,_ lim sup _n_ →∞ _P_ ( _Xn_ ∈ _K_ ) ≤ _P_ ( _X_ ∞ ∈ _K_ ) _._ 

_(iv) For all sets A with P_ ( _X_ ∞ ∈ _∂A_ ) = 0 _,_ lim _n_ →∞ _P_ ( _Xn_ ∈ _A_ ) = _P_ ( _X_ ∞ ∈ _A_ ) _._ 

**Remark.** To help remember the directions of the inequalities in (ii) and (iii), consider the special case in which _P_ ( _Xn_ = _xn_ ) = 1. In this case, if _xn_ ∈ _G_ and _xn_ → _x_ ∞ ∈ _∂G_ , then _P_ ( _Xn_ ∈ _G_ ) = 1 for all _n_ but _P_ ( _X_ ∞ ∈ _G_ ) = 0. Letting _K_ = _G[c]_ gives an example for (iii). 

_Proof._ We will prove four things and leave it to the reader to check that we have proved the result given above. 

(i) implies (ii): Let _Yn_ have the same distribution as _Xn_ and _Yn_ → _Y_ ∞ a.s. Since _G_ is open, 

**==> picture [111 x 15] intentionally omitted <==**

so Fatou’s lemma implies 

**==> picture [147 x 15] intentionally omitted <==**

(ii) is equivalent to (iii): This follows easily from: _A_ is open if and only if _A[c]_ is closed and _P_ ( _A_ ) + _P_ ( _A[c]_ ) = 1 _._ 

(ii) and (iii) imply (iv): Let _K_ = _A_[¯] and _G_ = _A[o]_ be the closure and interior of _A_ , respectively. The boundary of _A_ , _∂A_ = _A_[¯] − _A[o]_ and _P_ ( _X_ ∞ ∈ _∂A_ ) = 0, so 

**==> picture [193 x 10] intentionally omitted <==**

_3.2 Weak Convergence_ 

103 

Using (ii) and (iii) now 

**==> picture [321 x 42] intentionally omitted <==**

(iv) implies (i): Let _x_ be such that _P_ ( _X_ ∞ = _x_ ) = 0, i.e., _x_ is a continuity point of _F_ , and let _A_ = (−∞ _, x_ ] _._ ■ 

The next result is useful in studying limits of sequences of distributions. 

**Theorem 3.2.6. Helly’s selection theorem.** _For every sequence Fn of distribution functions, there is a subsequence Fn_ ( _k_ ) _and a right continuous nondecreasing function F so that_ lim _k_ →∞ _Fn_ ( _k_ )( _y_ ) = _F_ ( _y_ ) _at all continuity points y of F ._ 

**Remark.** The limit may not be a distribution function. For example, if _a_ + _b_ + _c_ = 1 and _Fn_ ( _x_ ) = _a_ 1( _x_ ≥ _n_ ) + _b_ 1( _x_ ≥− _n_ ) + _c G_ ( _x_ ) where _G_ is a distribution function, then _Fn_ ( _x_ ) → _F_ ( _x_ ) = _b_ + _cG_ ( _x_ ), 

**==> picture [226 x 17] intentionally omitted <==**

In words, an amount of mass _a_ escapes to +∞, and mass _b_ escapes to −∞. The type of convergence that occurs in Theorem 3.2.6 is sometimes called **vague convergence** , and will be denoted here by ⇒ _v_ . 

_Proof._ The first step is a diagonal argument. Let _q_ 1 _, q_ 2 _, . . ._ be an enumeration of the rationals. Since for each _k_ , _Fm_ ( _qk_ ) ∈ [0 _,_ 1] for all _m_ , there is a sequence _mk_ ( _i_ ) →∞ that is a subsequence of _mk_ −1( _j_ ) (let _m_ 0( _j_ ) ≡ _j_ ) so that 

**==> picture [177 x 12] intentionally omitted <==**

Let _Fn_ ( _k_ ) = _Fmk_ ( _k_ ). By construction _Fn_ ( _k_ )( _q_ ) → _G_ ( _q_ ) for all rational _q_ . The function _G_ may not be right continuous, but _F_ ( _x_ ) = inf{ _G_ ( _q_ ) : _q_ ∈ **Q** _, q > x_ } is, since 

**==> picture [226 x 17] intentionally omitted <==**

**==> picture [162 x 11] intentionally omitted <==**

To complete the proof, let _x_ be a continuity point of _F_ . Pick rationals _r_ 1 _, r_ 2 _, s_ with _r_ 1 _< r_ 2 _< x < s_ so that 

**==> picture [245 x 10] intentionally omitted <==**

Since _Fn_ ( _k_ )( _r_ 2) → _G_ ( _r_ 2) ≥ _F_ ( _r_ 1), and _Fn_ ( _k_ )( _s_ ) → _G_ ( _s_ ) ≤ _F_ ( _s_ ), it follows that if _k_ is large, 

**==> picture [243 x 11] intentionally omitted <==**

which is the desired conclusion. ■ 

_Central Limit Theorems_ 

104 

The last result raises a question: When can we conclude that no mass is lost in the limit in Theorem 3.2.6? 

**Theorem 3.2.7.** _Every subsequential limit is the distribution function of a probability measure if and only if the sequence Fn is_ **tight** _, that is, for all ϵ >_ 0 _there is an Mϵ so that_ 

**==> picture [161 x 17] intentionally omitted <==**

_Proof._ Suppose the sequence is tight and _Fn_ ( _k_ ) ⇒ _v F_ . Let _r <_ − _Mϵ_ and _s > Mϵ_ be continuity points of _F_ . Since _Fn_ ( _r_ ) → _F_ ( _r_ ) and _Fn_ ( _s_ ) → _F_ ( _s_ ), we have 

**==> picture [249 x 43] intentionally omitted <==**

The last result implies lim sup _x_ →∞ 1 − _F_ ( _x_ ) + _F_ (− _x_ ) ≤ _ϵ_ . Since _ϵ_ is arbitrary, it follows that _F_ is the distribution function of a probability measure. 

To prove the converse now suppose _Fn_ is not tight. In this case, there is an _ϵ >_ 0 and a subsequence _n_ ( _k_ ) →∞ so that 

**==> picture [128 x 12] intentionally omitted <==**

for all _k_ . By passing to a further subsequence _Fn_ ( _kj_ ) we can suppose that _Fn_ ( _kj_ ) ⇒ _v F_ . Let _r <_ 0 _< s_ be continuity points of _F_ . 

**==> picture [262 x 44] intentionally omitted <==**

Letting _s_ →∞ and _r_ →−∞, we see that _F_ is not the distribution function of a probability measure. ■ 

The following sufficient condition for tightness is often useful. 

**Theorem 3.2.8.** _If there is a ϕ_ ≥ 0 _so that ϕ_ ( _x_ ) →∞ _as_ | _x_ | →∞ _and_ 

**==> picture [131 x 25] intentionally omitted <==**

_then Fn is tight._ 

_Proof._ 1 − _Fn_ ( _M_ ) + _Fn_ (− _M_ ) ≤ _C/_ inf| _x_ |≥ _M ϕ_ ( _x_ ). ■ 

The first two exercises below define metrics for convergence in distriubtion. The fact that convergence in distribution comes from a metric immediately implies 

105 

_3.2 Weak Convergence_ 

**Theorem 3.2.9.** _If each subsequence of Xn has a further subsequence that converges to X, then Xn_ ⇒ _X._ 

We will prove this again at the end of the proof of Theorem 3.3.6. 

## _**Exercises**_ 

## **3.2.6. The L´evy Metric.** Show that 

_ρ_ ( _F, G_ ) = inf{ _ϵ_ : _F_ ( _x_ − _ϵ_ ) − _ϵ_ ≤ _G_ ( _x_ ) ≤ _F_ ( _x_ + _ϵ_ ) + _ϵ_ for all _x_ } 

defines a metric on the space of distributions and _ρ_ ( _Fn, F_ ) → 0 if and only if _Fn_ ⇒ _F._ 

**3.2.7. The Ky Fan metric** on random variables is defined by 

**==> picture [198 x 10] intentionally omitted <==**

Show that if _α_ ( _X, Y_ ) = _α_ , then the corresponding distributions have L´evy distance _ρ_ ( _F, G_ ) ≤ _α_ . 

**3.2.8.** Let _α_ ( _X, Y_ ) be the metric in the previous exercise and let _β_ ( _X, Y_ ) = _E_ (| _X_ − _Y_ | _/_ (1 + | _X_ − _Y_ |)) be the metric of Exercise 2.3.8. If _α_ ( _X, Y_ ) = _a_ , then 

_a_[2] _/_ (1 + _a_ ) ≤ _β_ ( _X, Y_ ) ≤ _a_ + (1 − _a_ ) _a/_ (1 + _a_ ) 

**3.2.9.** If _Fn_ ⇒ _F_ and _F_ is continuous, then sup _x_ | _Fn_ ( _x_ ) − _F_ ( _x_ )| → 0 _._ 

**3.2.10.** If _F_ is any distribution function, there is a sequence of distribution functions of the form[�] _[n] m_ =1 _[a][n,m]_[1][(] _[x] n,m_[≤] _[x]_[)][ with] _[ F][n]_[⇒] _[F]_[. Hint: Use Theorem][ 2.4.7][.] 

**3.2.11.** Let _Xn_ , 1 ≤ _n_ ≤∞, be integer valued. Show that _Xn_ ⇒ _X_ ∞ if and only if _P_ ( _Xn_ = _m_ ) → _P_ ( _X_ ∞ = _m_ ) for all _m_ . 

**3.2.12.** Show that if _Xn_ → _X_ in probability then _Xn_ ⇒ _X_ , and that, conversely, if _Xn_ ⇒ _c_ , where _c_ is a constant, then _Xn_ → _c_ in probability. 

**3.2.13. Converging together lemma.** If _Xn_ ⇒ _X_ and _Yn_ ⇒ _c_ , where _c_ is a constant, then _Xn_ + _Yn_ ⇒ _X_ + _c_ . A useful consequence of this result is that if _Xn_ ⇒ _X_ and _Zn_ − _Xn_ ⇒ 0, then _Zn_ ⇒ _X._ 

**3.2.14.** Suppose _Xn_ ⇒ _X_ , _Yn_ ≥ 0, and _Yn_ ⇒ _c_ , where _c >_ 0 is a constant. Then _XnYn_ ⇒ _cX._ This result is true without the assumptions _Yn_ ≥ 0 and _c >_ 0. We have imposed these only to make the proof less tedious. 

**3.2.15.** Show that if _Xn_ = ( _Xn_[1] _[, . . . , X] n[n]_[) is uniformly distributed over the surface of] the sphere of radius ~~[√]~~ _n_ in **R** _[n]_ then _Xn_[1][⇒][a standard normal. Hint: Let] _[ Y]_[1] _[, Y]_[2] _[, . . .]_[ be] i.i.d. standard normals and let _Xn[i]_[=] _[ Y][i]_[(] _[n/]_[ �] _[n] m_ =1 _[Y]_[ 2] _m_[)][1] _[/]_[2] _[.]_ 

**3.2.16.** Suppose _Yn_ ≥ 0, _EYn[α]_[→][1 and] _[ EY][ β] n_[→][1 for some 0] _[ < α][< β]_[. Show that] _Yn_ → 1 in probability. 

106 

_Central Limit Theorems_ 

**3.2.17.** For each _K <_ ∞ and _y <_ 1 there is a _cy,K >_ 0 so that _EX_[2] = 1 and _EX_[4] ≤ _K_ implies _P_ (| _X_ | _> y_ ) ≥ _cy,K_ . 

## **3.3 Characteristic Functions** 

This long section is divided into five parts. The first three are required reading, the last two are optional. In the first part, we show that the characteristic function _ϕ_ ( _t_ ) = _E_ exp( _itX_ ) determines _F_ ( _x_ ) = _P_ ( _X_ ≤ _x_ ), and we give recipes for computing _F_ from _ϕ_ . In the second part, we relate weak convergence of distributions to the behavior of the corresponding characteristic functions. In the third part, we relate the behavior of _ϕ_ ( _t_ ) at 0 to the moments of _X_ . In the fourth part, we prove Polya’s criterion and use it to construct some famous and some strange examples of characteristic functions. Finally, in the fifth part, we consider the moment problem, that is, when is a distribution characterized by its moments. 

## **3.3.1** _**Definition, Inversion Formula**_ 

If _X_ is a random variable we define its **characteristic function (ch.f.)** by 

**==> picture [169 x 12] intentionally omitted <==**

The last formula requires taking the expected value of a complex-valued random variable, but as the second equality may suggest, no new theory is required. If _Z_ is complex valued, we define _EZ_ = _E_ ( Re _Z_ ) + _iE_ ( Im _Z_ ) where Re ( _a_ + _bi_ ) = _a_ is the **real part** and Im ( _a_ + _bi_ ) = _b_ is the **imaginary part** . Some other definitions we will need are: the **modulus** of the complex number _z_ = _a_ + _bi_ is | _a_ + _bi_ | = ( _a_[2] + _b_[2] )[1] _[/]_[2] , and the **complex conjugate** of _z_ = _a_ + _bi_ , _z_ ¯ = _a_ − _bi._ 

**Theorem 3.3.1.** _All characteristic functions have the following properties:_ 

_(a) ϕ_ (0) = 1 _,_ 

_(b) ϕ_ (− _t_ ) = _ϕ_ ( _t_ ) _,_ 

- _(c)_ | _ϕ_ ( _t_ )| = | _Ee[itX]_ | ≤ _E_ | _e[itX]_ | = 1 

- _(d)_ | _ϕ_ ( _t_ + _h_ ) − _ϕ_ ( _t_ )| ≤ _E_ | _e[ihX]_ − 1| _, so ϕ_ ( _t_ ) _is uniformly continuous on_ (−∞ _,_ ∞) _. (e) Ee[it]_[(] _[aX]_[+] _[b]_[)] = _e[itb] ϕ_ ( _at_ ) 

_Proof._ (a) is obvious. For (b) we note that 

**==> picture [279 x 10] intentionally omitted <==**

**==> picture [312 x 12] intentionally omitted <==**

**==> picture [236 x 32] intentionally omitted <==**

so uniform convergence follows from the bounded convergence theorem. For (e) we note _Ee[it]_[(] _[aX]_[+] _[b]_[)] = _e[itb] Ee[i]_[(] _[ta]_[)] _[X]_ = _e[itb] ϕ_ ( _at_ ). ■ 

_3.3 Characteristic Functions_ 

107 

The main reason for introducing charactersitic functions is the following: 

**Theorem 3.3.2.** _If X_ 1 _and X_ 2 _are independent and have ch.f.’s ϕ_ 1 _and ϕ_ 2 _, then X_ 1 + _X_ 2 _has ch.f. ϕ_ 1( _t_ ) _ϕ_ 2( _t_ ) _._ 

_Proof._ 

**==> picture [192 x 12] intentionally omitted <==**

since _e[itX]_[1] and _e[itX]_[2] are independent. ■ 

The next order of business is to give some examples. 

**Example 3.3.1. Coin flips.** If _P_ ( _X_ = 1) = _P_ ( _X_ = −1) = 1 _/_ 2, then 

**==> picture [135 x 13] intentionally omitted <==**

**Example 3.3.2. Poisson distribution.** If _P_ ( _X_ = _k_ ) = _e_[−] _[λ] λ[k] /k_ ! for _k_ = 0 _,_ 1 _,_ 2 _, . . . ,_ then 

**==> picture [184 x 32] intentionally omitted <==**

## **Example 3.3.3. Normal distribution** 

**==> picture [140 x 26] intentionally omitted <==**

Combining this result with (e) of Theorem 3.3.1, we see that a normal distribution with mean _µ_ and variance _σ_[2] has ch.f. exp( _iµt_ − _σ_[2] _t_[2] _/_ 2). Similar scalings can be applied to other examples, so we will often just give the ch.f. for one member of the family. 

_Physics Proof._ 

**==> picture [256 x 25] intentionally omitted <==**

The integral is 1 since the integrand is the normal density with mean _it_ and variance 1. ■ 

_Math Proof._ Now that we have cheated and figured out the answer, we can verify it by a formal calculation that gives very little insight into why it is true. Let 

**==> picture [271 x 25] intentionally omitted <==**

_Central Limit Theorems_ 

108 

since _i_ sin _tx_ is an odd function. Differentiating with respect to _t_ (referring to Theorem A.5.1 for the justification) and then integrating by parts gives 

**==> picture [216 x 56] intentionally omitted <==**

This implies _dt[d]_[{] _[ϕ]_[(] _[t]_[) exp(] _[t]_[2] _[/]_[2)][} =][ 0, so] _[ ϕ]_[(] _[t]_[) exp(] _[t]_[2] _[/]_[2)][ =] _[ ϕ]_[(0)][ =][ 1.] ■ In the next three examples, the density is 0 outside the indicated range. 

**Example 3.3.4. Uniform distribution on** ( _a, b_ ) 

**==> picture [155 x 25] intentionally omitted <==**

In the special case _a_ = − _c_ , _b_ = _c_ , the ch.f. is ( _e[itc]_ − _e_[−] _[itc]_ ) _/_ 2 _cit_ = (sin _ct_ ) _/ct_ . 

_b Proof._ Once you recall that � _a[e][λx][ dx]_[=][ (] _[e][λb]_[ −] _[e][λa]_[)] _[/λ]_[ holds for complex] _[ λ]_[, this is] immediate. ■ 

## **Example 3.3.5. Triangular distribution** 

**==> picture [151 x 25] intentionally omitted <==**

_Proof._ To see this, notice that if _X_ and _Y_ are independent and uniform on (−1 _/_ 2 _,_ 1 _/_ 2), then _X_ + _Y_ has a triangular distribution. Using Example 3.3.4 now and Theorem 3.3.2, it follows that the desired ch.f. is 

**==> picture [171 x 13] intentionally omitted <==**

Using the trig identity cos 2 _θ_ = 1 − 2 sin[2] _θ_ with _θ_ = _t/_ 2 converts the answer into the form given above. ■ 

## **Example 3.3.6. Exponential distribution** 

**==> picture [133 x 25] intentionally omitted <==**

_Proof._ Integrating gives 

**==> picture [170 x 29] intentionally omitted <==**

since exp(( _it_ − 1) _x_ ) → 0 as _x_ →∞. ■ 

For the next result we need the following fact, which follows from the fact that � _f d_ ( _µ_ + _ν_ ) = � _f dµ_ + � _f dν_ . 

_3.3 Characteristic Functions_ 

109 

**Lemma 3.3.3.** _If F_ 1 _, . . . , Fn have ch.f. ϕ_ 1 _, . . . , ϕn and λi_ ≥ 0 _have λ_ 1 + _. . ._ + _λn_ = 1 _, then_[�] _[n] i_ =1 _[λ][i][F][i][has ch.f.]_[ �] _[n] i_ =1 _[λ][i][ϕ][i][.]_ 

## **Example 3.3.7. Bilateral exponential** 

**==> picture [158 x 27] intentionally omitted <==**

_Proof._ This follows from Lemma 3.3.3 with _F_ 1 the distribution of an exponential random variable _X_ , _F_ 2 the distribution of − _X_ , and _λ_ 1 = _λ_ 2 = 1 _/_ 2. Then using (b) of Theorem 3.3.1 we see the desired ch.f. is 

**==> picture [304 x 26] intentionally omitted <==**

**Exercise 3.3.1.** Show that if _ϕ_ is a ch.f., then Re _ϕ_ and | _ϕ_ |[2] are also. 

The first issue to be settled is that the characteristic function uniquely determines the distribution. This and more is provided by 

**Theorem 3.3.4. The inversion formula.** _Let ϕ_ ( _t_ ) = � _e[itx] µ_ ( _dx_ ) _where µ is a probability measure. If a < b, then_ 

**==> picture [274 x 28] intentionally omitted <==**

**Remark.** The existence of the limit is part of the conclusion. If _µ_ = _δ_ 0, a point mass at 0, _ϕ_ ( _t_ ) ≡ 1. In this case, if _a_ = −1 and _b_ = 1, the integrand is (2 sin _t_ ) _/t_ and the integral does not converge absolutely. 

_Proof._ Let 

**==> picture [297 x 28] intentionally omitted <==**

The integrand may look bad near _t_ = 0, but if we observe that 

**==> picture [125 x 28] intentionally omitted <==**

we see that the modulus of the integrand is bounded by _b_ − _a_ . Since _µ_ is a prob− ability measure and [ _T, T_ ] is a finite interval, it follows from Fubini’s theorem, cos(− _x_ ) = cos _x_ , and sin(− _x_ ) = − sin _x_ that 

**==> picture [277 x 63] intentionally omitted <==**

_Central Limit Theorems_ 

110 

_T_ Introducing _R_ ( _θ, T_ ) = �− _T_[(sin] _[ θt]_[)] _[/t dt]_[, we can write the last result as] 

**==> picture [14 x 10] intentionally omitted <==**

**==> picture [195 x 25] intentionally omitted <==**

_T_ If we let _S_ ( _T_ ) = �0[(sin] _[ x]_[)] _[/x dx]_[, then for] _[ θ][>]_[ 0 changing variables] _[ t]_[=] _[ x/θ]_[ shows] that 

**==> picture [166 x 28] intentionally omitted <==**

while for _θ <_ 0, _R_ ( _θ, T_ ) = − _R_ (| _θ_ | _, T_ ). Introducing the function sgn _x_ , which is 1 if _x >_ 0, −1 if _x <_ 0, and 0 if _x_ = 0, we can write the last two formulas together as 

**==> picture [122 x 11] intentionally omitted <==**

As _T_ →∞, _S_ ( _T_ ) → _π/_ 2 (see Exercise 1.7.5), so we have _R_ ( _θ, T_ ) → _π_ sgn _θ_ and 

**==> picture [242 x 47] intentionally omitted <==**

| _R_ ( _θ, T_ )| ≤ 2 sup _y S_ ( _y_ ) _<_ ∞, so using the bounded convergence theorem with (∗) implies 

**==> picture [256 x 39] intentionally omitted <==**

proving the desired result. 

**Exercise 3.3.2.** (i) Imitate the proof of Theorem 3.3.4 to show that 

**==> picture [156 x 28] intentionally omitted <==**

(ii) If _P_ ( _X_ ∈ _h_ **Z** ) = 1 where _h >_ 0, then its ch.f. has _ϕ_ (2 _π/h_ + _t_ ) = _ϕ_ ( _t_ ), so 

**==> picture [217 x 30] intentionally omitted <==**

(iii) If _X_ = _Y_ + _b_ , then _E_ exp( _itX_ ) = _e[itb] E_ exp( _itY_ ). So if _P_ ( _X_ ∈ _b_ + _h_ **Z** ) = 1, the inversion formula in (ii) is valid for _x_ ∈ _b_ + _h_ **Z** . 

Two trivial consequences of the inversion formula are: 

**Exercise 3.3.3.** If _ϕ_ is real then _X_ and − _X_ have the same distribution. 

**Exercise 3.3.4.** If _Xi_ , _i_ = 1 _,_ 2 are independent and have normal distributions with mean 0 and variance _σi_[2][, then] _[ X]_[1][ +] _[ X]_[2][has a normal distribution with mean 0 and] variance _σ_ 1[2][+] _[ σ]_ 2[ 2] _[.]_ 

_3.3 Characteristic Functions_ 

111 

The inversion formula is simpler when _ϕ_ is integrable, but as the next result shows, this only happens when the underlying measure is nice. 

**Theorem 3.3.5.** _If_ � | _ϕ_ ( _t_ )| _dt <_ ∞ _, then µ has bounded continuous density_ 

**==> picture [117 x 26] intentionally omitted <==**

_Proof._ As we observed in the proof of Theorem 3.3.4 

**==> picture [186 x 28] intentionally omitted <==**

so the integral in Theorem 3.3.4 converges absolutely in this case and 

**==> picture [345 x 28] intentionally omitted <==**

The last result implies _µ_ has no point masses and 

**==> picture [207 x 96] intentionally omitted <==**

by Fubini’s theorem, so the distribution _µ_ has density function 

**==> picture [117 x 25] intentionally omitted <==**

The dominated convergence theorem implies _f_ is continuous, and the proof is complete. ■ 

**Exercise 3.3.5.** Give an example of a measure _µ_ with a density but for which � | _ϕ_ ( _t_ )| _dt_ = ∞ _._ Hint: Two of the examples above have this property. 

**Exercise 3.3.6.** Show that if _X_ 1 _, . . . , Xn_ are independent and uniformly distributed on (−1 _,_ 1), then for _n_ ≥ 2, _X_ 1 + · · · + _Xn_ has density 

**==> picture [148 x 26] intentionally omitted <==**

Although it is not obvious from the formula, _f_ is a polynomial in each interval ( _k, k_ + 1), _k_ ∈ **Z** and vanishes on [− _n, n_ ] _[c] ._ 

Theorem 3.3.5 and the next result show that the behavior of _ϕ_ at infinity is related to the smoothness of the underlying measure. 

_Central Limit Theorems_ 

112 

**Exercise 3.3.7.** Suppose _X_ and _Y_ are independent and have ch.f. _ϕ_ and distribution _µ_ . Apply Exercise 3.3.2 to _X_ − _Y_ and use Exercise 2.1.8 to get 

**==> picture [248 x 31] intentionally omitted <==**

**Remark.** The last result implies that if _ϕ_ ( _t_ ) → 0 as _t_ →∞, _µ_ has no point masses. Exercise 3.3.13 gives an example to show that the converse is false. The Riemann-Lebesgue lemma (Exercise 1.4.4) shows that if _µ_ has a density, _ϕ_ ( _t_ ) → 0 as _t_ →∞ _._ 

Applying the inversion formula Theorem 3.3.5 to the ch.f. in Examples 3.3.5 and 3.3.7 gives us two more examples of ch.f. The first one does not have an official name, so we gave it one to honor its role in the proof of Polya’s criterion; see Theorem 3.3.10. 

## **Example 3.3.8. Polya’s distribution** 

**==> picture [119 x 26] intentionally omitted <==**

_Proof._ Theorem 3.3.5 implies 

**==> picture [180 x 26] intentionally omitted <==**

**==> picture [359 x 11] intentionally omitted <==**

## **Example 3.3.9. The Cauchy distribution** 

**==> picture [102 x 27] intentionally omitted <==**

_Proof._ Theorem 3.3.5 implies 

**==> picture [138 x 26] intentionally omitted <==**

Now let _s_ = _x_ , _y_ = − _t_ and multiply each side by 2. ■ 

**Exercise 3.3.8.** Use the last result to conclude that if _X_ 1 _, X_ 2 _, . . ._ are independent and have the Cauchy distribution, then ( _X_ 1 + · · · + _Xn_ ) _/n_ has the same distribution as _X_ 1 _._ 

## **3.3.2** _**Weak Convergence**_ 

Our next step toward the central limit theorem is to relate convergence of characteristic functions to weak convergence. 

_3.3 Characteristic Functions_ 

113 

**Theorem 3.3.6. Continuity theorem.** _Let µn,_ 1 ≤ _n_ ≤∞ _be probability measures with ch.f. ϕn. (i) If µn_ ⇒ _µ_ ∞ _then ϕn_ ( _t_ ) → _ϕ_ ∞( _t_ ) _for all t. (ii) If ϕn_ ( _t_ ) _converges pointwise to a limit ϕ_ ( _t_ ) _that is continuous at 0, then the associated sequence of distributions µn is tight and converges weakly to the measure µ with characteristic function ϕ._ 

**Remark.** To see why continuity of the limit at 0 is needed in (ii), let _µn_ have a normal distribution with mean 0 and variance _n_ . In this case _ϕn_ ( _t_ ) = exp(− _nt_[2] _/_ 2) → 0 for _t_ ̸= 0, and _ϕn_ (0) = 1 for all _n_ , but the measures do not converge weakly since _µn_ ((−∞ _, x_ ]) → 1 _/_ 2 for all _x_ . 

**==> picture [360 x 85] intentionally omitted <==**

Dividing both sides by _u_ , integrating _µn_ ( _dx_ ), and using Fubini’s theorem on the left-hand side gives 

**==> picture [224 x 26] intentionally omitted <==**

To bound the right-hand side, we note that 

**==> picture [183 x 27] intentionally omitted <==**

so we have 1 − (sin _ux/ux_ ) ≥ 0. Discarding the integral over (−2 _/u,_ 2 _/u_ ) and using | sin _ux_ | ≤ 1 on the rest, the right-hand side is 

**==> picture [243 x 28] intentionally omitted <==**

Since _ϕ_ ( _t_ ) → 1 as _t_ → 0 _,_ 

**==> picture [160 x 26] intentionally omitted <==**

Pick _u_ so that the integral is _< ϵ_ . Since _ϕn_ ( _t_ ) → _ϕ_ ( _t_ ) for each _t_ , it follows from the bounded convergence theorem that for _n_ ≥ _N_ 

**==> picture [215 x 27] intentionally omitted <==**

Since _ϵ_ is arbitrary, the sequence _µn_ is tight. 

To complete the proof now we observe that if _µn_ ( _k_ ) ⇒ _µ_ , then it follows from the first sentence of the proof that _µ_ has ch.f. _ϕ_ . The last observation and tightness imply that every subsequence has a further subsequence that converges to _µ_ . I claim that this implies the whole sequence converges to _µ_ . To see this, observe 

_Central Limit Theorems_ 

114 

that we have shown that if _f_ is bounded and continuous then every subsequence of � _f dµn_ has a further subsequence that converges to � _f dµ_ , so Theorem 2.3.3 implies that the whole sequence converges to that limit. This shows � _f dµn_ → � _f dµ_ for all bounded continuous functions _f_ , so the desired result follows from Theorem 3.2.3. ■ 

**Exercise 3.3.9.** Suppose that _Xn_ ⇒ _X_ and _Xn_ has a normal distribution with mean 0 and variance _σn_[2][. Prove that] _[ σ] n_[ 2][→] _[σ]_[ 2][∈][[0] _[,]_[ ∞][)] _[.]_ 

**Exercise 3.3.10.** Show that if _Xn_ and _Yn_ are independent for 1 ≤ _n_ ≤∞, _Xn_ ⇒ _X_ ∞, and _Yn_ ⇒ _Y_ ∞, then _Xn_ + _Yn_ ⇒ _X_ ∞ + _Y_ ∞ _._ 

**Exercise 3.3.11.** Let _X_ 1 _, X_ 2 _, . . ._ be independent and let _Sn_ = _X_ 1 + · · · + _Xn_ . Let _ϕj_ be the ch.f. of _Xj_ and suppose that _Sn_ → _S_ ∞ a.s. Then _S_ ∞ has ch.f.[�][∞] _j_ =1 _[ϕ][j]_[(] _[t]_[).] 

**Exercise 3.3.12.** Using the identity sin _t_ = 2 sin( _t/_ 2) cos( _t/_ 2) repeatedly leads to (sin _t_ ) _/t_ =[�][∞] _m_ =1[cos(] _[t/]_[2] _[m]_[).][Prove][the last identity by][interpreting each side as][a] characteristic function. 

**Exercise 3.3.13.** Let _X_ 1 _, X_ 2 _, . . ._ be independent taking values 0 and 1 with probability 1 _/_ 2 each. _X_ = 2[�] _j_ ≥1 _[X][j][/]_[3] _[j]_[has][the][Cantor][distribution.][Compute][the] ch.f. _ϕ_ of _X_ and notice that _ϕ_ has the same value at _t_ = 3 _[k] π_ for _k_ = 0 _,_ 1 _,_ 2 _, . . ._ 

## **3.3.3** _**Moments and Derivatives**_ 

In the proof of Theorem 3.3.6, we derived the inequality 

**==> picture [270 x 26] intentionally omitted <==**

which shows that the smoothness of the characteristic function at 0 is related to the decay of the measure at ∞. The next result continues this theme. We leave the proof to the reader. (Use Theorem A.5.1.) 

**Exercise 3.3.14.** If � | _x_ | _[n] µ_ ( _dx_ ) _<_ ∞, then its characteristic function _ϕ_ has a continuous derivative of order _n_ given by _ϕ_[(] _[n]_[)] ( _t_ ) = � ( _ix_ ) _[n] e[itx] µ_ ( _dx_ ) _._ 

**Exercise 3.3.15.** Use the last exercise and the series expansion for _e_[−] _[t]_[2] _[/]_[2] to show that the standard normal distribution has 

**==> picture [276 x 13] intentionally omitted <==**

The result in Exercise 3.3.14 shows that if _E_ | _X_ | _[n] <_ ∞, then its characteristic function is _n_ times differentiable at 0, and _ϕ[n]_ (0) = _E_ ( _iX_ ) _[n]_ . Expanding _ϕ_ in a 

115 

_3.3 Characteristic Functions_ 

Taylor series about 0 leads to 

**==> picture [128 x 31] intentionally omitted <==**

where _o_ ( _t[n]_ ) indicates a quantity _g_ ( _t_ ) that has _g_ ( _t_ ) _/t[n]_ → 0 as _t_ → 0. For our purposes below, it will be important to have a good estimate on the error term, so we will now derive the last result. The starting point is a little calculus. 

## **Lemma 3.3.7.** 

**==> picture [277 x 34] intentionally omitted <==**

The first term on the right is the usual order of magnitude we expect in the correction term. The second is better for large | _x_ | and will help us prove the central limit theorem without assuming finite third moments. 

_Proof._ Integrating by parts gives 

**==> picture [248 x 28] intentionally omitted <==**

When _n_ = 0, this says 

**==> picture [155 x 26] intentionally omitted <==**

The left-hand side is ( _e[ix]_ − 1) _/i_ , so rearranging gives 

**==> picture [151 x 26] intentionally omitted <==**

Using the result for _n_ = 1 now gives 

**==> picture [192 x 28] intentionally omitted <==**

and iterating we arrive at 

**==> picture [13 x 11] intentionally omitted <==**

**==> picture [183 x 31] intentionally omitted <==**

To prove the result now it only remains to estimate the “error term” on the right-hand side. Since | _e[is]_ | ≤ 1 for all _s_ , 

**==> picture [274 x 28] intentionally omitted <==**

116 

_Central Limit Theorems_ 

The last estimate is good when _x_ is small. The next is designed for large _x_ . Integrating by parts 

**==> picture [220 x 26] intentionally omitted <==**

_x_ Noticing _x[n] /n_ = �0[(] _[x]_[ −] _[s]_[)] _[n]_[−][1] _[ds]_[now gives] 

**==> picture [359 x 100] intentionally omitted <==**

Combining (a), (b), and (c) we have the desired result. 

Taking expected values, using Jensen’s inequality, applying Theorem 3.3.2 to _x_ = _tX_ , gives 

**==> picture [293 x 55] intentionally omitted <==**

where in the second step we have dropped the denominators to make the bound simpler. 

In the next section, the following special case will be useful. 

**Theorem 3.3.8.** _If E_ | _X_ |[2] _<_ ∞ _, then_ 

**==> picture [173 x 13] intentionally omitted <==**

_Proof._ The error term is ≤ _t_[2] _E_ (| _t_ | · | _X_ |[3] ∧ 2| _X_ |[2] ). The variable in parentheses is smaller than 2| _X_ |[2] and converges to 0 as _t_ → 0, so the desired conclusion follows from the dominated convergence theorem. ■ 

**Remark.** The point of the estimate in (3.3.3), which involves the minimum of two terms rather than just the first one which would result from a naive application of Taylor series, is that we get the conclusion in Theorem 3.3.8 under the assumption _E_ | _X_ |[2] _<_ ∞, that is, we do not have to assume _E_ | _X_ |[3] _<_ ∞. 

**Exercise 3.3.16.** (i) Suppose that the family of measures { _µi, i_ ∈ _I_ } is tight, that is, sup _i µi_ ([− _M, M_ ] _[c]_ ) → 0 as _M_ →∞. Use (d) in Theorem 3.3.1 and (3.3.3) with _n_ = 0 to show that their ch.f.’s _ϕi_ are equicontinuous, that is, if _ϵ >_ 0 we can pick _δ >_ 0 so that if | _h_ | _< δ_ , then | _ϕi_ ( _t_ + _h_ ) − _ϕi_ ( _t_ )| _< ϵ_ . (ii) Suppose _µn_ ⇒ _µ_ ∞. Use Theorem 3.3.6 and equicontinuity to conclude that the ch.f.’s _ϕn_ → _ϕ_ ∞ uniformly 

_3.3 Characteristic Functions_ 

117 

on compact sets. [Argue directly. You don’t need to go to AA.] (iii) Give an example to show that the convergence need not be uniform on the whole real line. 

**Exercise 3.3.17.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with characteristic function _ϕ_ . (i) If _ϕ_[′] (0) = _ia_ and _Sn_ = _X_ 1 + · · · + _Xn_ then _Sn/n_ → _a_ in probability. (ii) If _Sn/n_ → _a_ in probability then _ϕ_ ( _t/n_ ) _[n]_ → _e[iat]_ as _n_ →∞ through the integers. (iii) Use (ii) and the uniform continuity established in (d) of Theorem 3.3.1 to show that ( _ϕ_ ( _h_ ) − 1) _/h_ →− _ia_ as _h_ → 0 through the positive reals. Thus the weak law holds if and only if _ϕ_[′] (0) exists. This result is due to E. J. G. Pitman (1956), with a little help from John Walsh, who pointed out that we should prove (iii). 

The last exercise in combination with Exercise 2.2.4 shows that _ϕ_[′] (0) may exist when _E_ | _X_ | = ∞. 

**Exercise 3.3.18.** 2 �0∞[(1][ −][Re] _[ ϕ]_[(] _[t]_[))] _[/]_[(] _[πt]_[2][)] _[ dt]_[=] � | _y_ | _dF_ ( _y_ ) _._ Hint: Change variables _x_ = | _y_ | _t_ in the density function of Example 3.3.8, which integrates to 1. 

The next result shows that the existence of second derivatives implies the existence of second moments. 

**Theorem 3.3.9.** _If_ lim sup _h_ ↓0{ _ϕ_ ( _h_ ) − 2 _ϕ_ (0) + _ϕ_ (− _h_ )} _/h_[2] _>_ −∞ _, then E_ | _X_ |[2] _<_ ∞ _._ 

_Proof._ ( _e[ihx]_ − 2 + _e_[−] _[ihx]_ ) _/h_[2] = −2(1 − cos _hx_ ) _/h_[2] ≤ 0 and 2(1 − cos _hx_ ) _/ h_[2] → _x_[2] as _h_ → 0, so Fatou’s lemma and Fubini’s theorem imply 

**==> picture [242 x 57] intentionally omitted <==**

which proves the desired result. ■ 

**Exercise 3.3.19.** Show that if lim _t_ ↓0( _ϕ_ ( _t_ ) − 1) _/t_[2] = _c >_ −∞ then _EX_ = 0 and _E_ | _X_ |[2] = −2 _c <_ ∞. In particular, if _ϕ_ ( _t_ ) = 1 + _o_ ( _t_[2] ), then _ϕ_ ( _t_ ) ≡ 1. 

**Exercise 3.3.20.** If _Yn_ are r.v.’s with ch.f.’s _ϕn_ , then _Yn_ ⇒ 0 if and only if there is a _δ >_ 0 so that _ϕn_ ( _t_ ) → 1 for | _t_ | ≤ _δ_ . 

**Exercise 3.3.21.** Let _X_ 1 _, X_ 2 _, . . ._ be independent. If _Sn_ =[�] _m_ ≤ _n[X][m]_[converges in] distribution, then it converges in probability (and hence a.s. by Exercise 2.5.10). Hint: The last exercise implies that if _m, n_ →∞ then _Sm_ − _Sn_ → 0 in probability. Now use Exercise 2.5.11. 

_Central Limit Theorems_ 

118 

## **3.3.4** _**Polya’s Criterion***_ 

The next result is useful for constructing examples of ch.f.’s. 

**Theorem 3.3.10. Polya’s criterion.** _Let ϕ_ ( _t_ ) _be real nonnegative and have ϕ_ (0) = 1 _, ϕ_ ( _t_ ) = _ϕ_ (− _t_ ) _, and ϕ is decreasing and convex on_ (0 _,_ ∞) _with_ 

**==> picture [139 x 17] intentionally omitted <==**

_Then there is a probability measure ν on_ (0 _,_ ∞) _, so that_ 

**==> picture [14 x 10] intentionally omitted <==**

**==> picture [133 x 28] intentionally omitted <==**

_and hence ϕ is a characteristic function._ 

**Remark.** Before we get lost in the details of the proof, the reader should note that (∗) displays _ϕ_ as a convex combination of ch.f.’s of the form given in Example 3.3.8, so an extension of Lemma 3.3.3 (to be proved below) implies that this is a ch.f. 

The assumption that lim _t_ →0 _ϕ_ ( _t_ ) = 1 is necessary because the function _ϕ_ ( _t_ ) = 1{0}( _t_ ) which is 1 at 0 and 0 otherwise, satisfies all the other hypotheses. We could allow lim _t_ →∞ _ϕ_ ( _t_ ) = _c >_ 0 by having a point mass of size _c_ at 0, but we leave this extension to the reader. 

_Proof._ Let _ϕ_[′] be the right derivative of _φ_ , that is, 

**==> picture [125 x 25] intentionally omitted <==**

Since _ϕ_ is convex, this exists and is right continuous and increasing. So we can let _µ_ be the measure on (0 _,_ ∞) with _µ_ ( _a, b_ ] = _ϕ_[′] ( _b_ ) − _ϕ_[′] ( _a_ ) for all 0 ≤ _a < b <_ ∞, and let _ν_ be the measure on (0 _,_ ∞) with _dν/dµ_ = _s_ . 

Now _ϕ_[′] ( _t_ ) → 0 as _t_ →∞ (for if _ϕ_[′] ( _t_ ) ↓− _ϵ_ we would have _ϕ_ ( _t_ ) ≤ 1 − _ϵt_ for all _t_ ), so Exercise A.4.7 implies 

**==> picture [107 x 27] intentionally omitted <==**

Integrating again and using Fubini’s theorem we have for _t_ ≥ 0 

**==> picture [238 x 61] intentionally omitted <==**

Using _ϕ_ (− _t_ ) = _ϕ_ ( _t_ ) to extend the formula to _t_ ≤ 0, we have (∗). Setting _t_ = 0 in (∗) shows _ν_ has total mass 1. 

If _ϕ_ is piecewise linear, _ν_ has a finite number of atoms, and the result follows from Example 3.3.8 and Lemma 3.3.3. To prove the general result, let _νn_ be a 

_3.3 Characteristic Functions_ 

119 

sequence of measures on (0 _,_ ∞) with a finite number of atoms that converges weakly to _ν_ (see Exercise 3.2.10) and let 

**==> picture [142 x 29] intentionally omitted <==**

Since _s_ → (1 −| _t/s_ |)[+] is bounded and continuous, _ϕn_ ( _t_ ) → _ϕ_ ( _t_ ), and the desired result follows from part (ii) of Theorem 3.3.6. ■ 

A classic application of Polya’s criterion is: 

**Exercise 3.3.22.** Show that exp(−| _t_ | _[α]_ ) is a characteristic function for 0 _< α_ ≤ 1. 

(The case _α_ = 1 corresponds to the Cauchy distribution.) The next argument, which we learned from Frank Spitzer, proves that this is true for 0 _< α_ ≤ 2. The case _α_ = 2 corresponds to a normal distribution, so that case can be safely ignored in the proof. 

**Example 3.3.10.** exp(−| _t_ | _[α]_ ) is a characteristic function for 0 _< α <_ 2. 

_Proof._ A little calculus shows that for any _β_ and | _x_ | _<_ 1 

where 

**==> picture [148 x 83] intentionally omitted <==**

**==> picture [245 x 48] intentionally omitted <==**

_cn_ ≥ 0 (here we use _α <_ 2), and[�][∞] _n_ =1 _[c][n]_[=][ 1][(take] _[t]_[=][ 0][in][the][definition][of] _ψ_ ). cos _t_ is a characteristic function (see Example 3.3.1), so an easy extension of Lemma 3.3.3 shows that _ψ_ is a ch.f. We have 1 − cos _t_ ∼ _t_[2] _/_ 2 as _t_ → 0, so 

**==> picture [150 x 13] intentionally omitted <==**

Using Lemma 3.1.1 and (ii) of Theorem 3.3.6 now, it follows that 

**==> picture [173 x 17] intentionally omitted <==**

is a ch.f. ■ 

Exercise 3.3.19 shows that exp(−| _t_ | _[α]_ ) is not a ch.f. when _α >_ 2. A reason for interest in these characteristic functions is explained by the following generalization of Exercise 3.3.8. 

_Central Limit Theorems_ 

120 

**Exercise 3.3.23.** If _X_ 1 _, X_ 2 _, . . ._ are independent and have characteristic function exp(−| _t_ | _[α]_ ), then ( _X_ 1 + · · · + _Xn_ ) _/n_[1] _[/α]_ has the same distribution as _X_ 1 _._ 

We will return to this topic in Section 3.7. Polya’s criterion can also be used to construct some “pathological examples.” 

**Exercise 3.3.24.** Let _ϕ_ 1 and _ϕ_ 2 be ch.f’s. Show that _A_ = { _t_ : _ϕ_ 1( _t_ ) = _ϕ_ 2( _t_ )} is closed, contains 0, and is symmetric about 0. Show that if _A_ is a set with these properties and _ϕ_ 1( _t_ ) = _e_[−|] _[t]_[|] , there is a _ϕ_ 2 so that { _t_ : _ϕ_ 1( _t_ ) = _ϕ_ 2( _t_ )} = _A._ 

**Example 3.3.11.** For some purposes, it is nice to have an explicit example of two ch.f.’s that agree on [−1 _,_ 1]. From Example 3.3.8, we know that (1 −| _t_ |)[+] is the ch.f. of the density (1 − cos _x_ ) _/πx_[2] . Define _ψ_ ( _t_ ) to be equal to _ϕ_ on [−1 _,_ 1] and periodic with period 2, that is, _ψ_ ( _t_ ) = _ψ_ ( _t_ + 2). The Fourier series for _ψ_ is 

**==> picture [221 x 31] intentionally omitted <==**

The right-hand side is the ch.f. of a discrete distribution with 

**==> picture [325 x 13] intentionally omitted <==**

**Exercise 3.3.25.** Find independent r.v.’s _X_ , _Y_ , and _Z_ so that _Y_ and _Z_ do not have the same distribution but _X_ + _Y_ and _X_ + _Z_ do. 

**Exercise 3.3.26.** Show that if _X_ and _Y_ are independent and _X_ + _Y_ and _X_ have the same distribution, then _Y_ = 0 a.s. 

For more curiosities, see Feller, Vol. II (1971), Section XV.2a. 

## **3.3.5** _**The Moment Problem***_ 

Suppose � _x[k] dFn_ ( _x_ ) has a limit _µk_ for each _k_ . Then the sequence of distributions is tight by Theorem 3.2.8 and every subsequential limit has the moments _µk_ by Exercise 3.2.5, so we can conclude the sequence converges weakly if there is only one distribution with these moments. It is easy to see that this is true if _F_ − is concentrated on a finite interval [ _M, M_ ] since every continuous function can be approximated uniformly on [− _M, M_ ] by polynomials. The result is false in general. 

**Counterexample 1.** Heyde (1963). Consider the **lognormal density** 

**==> picture [219 x 13] intentionally omitted <==**

and for −1 ≤ _a_ ≤ 1 let 

**==> picture [155 x 11] intentionally omitted <==**

_3.3 Characteristic Functions_ 

121 

To see that _fa_ is a density and has the same moments as _f_ 0, it suffices to show that 

**==> picture [236 x 27] intentionally omitted <==**

Changing variables _x_ = exp( _s_ + _r_ ), _s_ = log _x_ − _r_ , _ds_ = _dx/x_ the integral becomes 

**==> picture [286 x 60] intentionally omitted <==**

The two equalities holding because _r_ is an integer and the integrand is odd. From the proof, it should be clear that we could let 

**==> picture [258 x 34] intentionally omitted <==**

to get a large family of densities having the same moments as the lognormal. 

The moments of the lognormal are easy to compute. Recall that if _χ_ has the standard normal distribution, then Exercise 1.2.6 implies exp( _χ_ ) has the lognormal distribution. 

**==> picture [224 x 57] intentionally omitted <==**

since the last integrand is the density of the normal with mean _n_ and variance 1. Somewhat remarkably, there is a family of discrete random variables with these moments. Let _a >_ 0 and 

**==> picture [210 x 13] intentionally omitted <==**

where _ca_ is chosen to make the total mass 1. 

**==> picture [270 x 25] intentionally omitted <==**

**==> picture [177 x 25] intentionally omitted <==**

by the definition of _ca_ . 

The lognormal density decays like exp(−(log _x_ )[2] _/_ 2) as | _x_ | →∞. The next counterexample has more rapid decay. Since the exponential distribution, _e_[−] _[x]_ for _x_ ≥ 0, is determined by its moments (see Exercise 3.3.28 below), we cannot hope to do much better than this. 

**Counterexample 2.** Let _λ_ ∈ (0 _,_ 1) and for −1 ≤ _a_ ≤ 1 let 

**==> picture [218 x 13] intentionally omitted <==**

_Central Limit Theorems_ 

122 

where _β_ = tan( _λπ/_ 2) and 1 _/cλ_ = � exp(−| _x_ | _[λ]_ ) _dx_ . To prove that these are density functions and that for a fixed value of _λ_ they have the same moments, it suffices to show 

**==> picture [280 x 25] intentionally omitted <==**

This is clear for even _n_ since the integrand is odd. To prove the result for odd _n_ , it suffices to integrate over [0 _,_ ∞). Using the identity 

**==> picture [203 x 26] intentionally omitted <==**

with _p_ = ( _n_ + 1) _/λ_ , _q_ = 1 + _βi_ , and changing variables _t_ = _x[λ]_ , we get 

**==> picture [131 x 13] intentionally omitted <==**

**==> picture [305 x 59] intentionally omitted <==**

Since _β_ = tan( _λπ/_ 2) 

**==> picture [246 x 13] intentionally omitted <==**

The right-hand side is real since _λ <_ 1 and ( _n_ + 1) is even, so 

**==> picture [151 x 27] intentionally omitted <==**

A useful sufficient condition for a distribution to be determined by its moments is 

**Theorem 3.3.11.** _If_ lim sup _k_ →∞ _µ_[1] 2 _[/] k_[2] _[k][/]_[2] _[k]_[=] _[ r][<]_[ ∞] _[,][then][there][is][at][most][one] d.f. F with µk_ = � _x[k] dF_ ( _x_ ) _for all positive integers k._ 

## **Remark.** This is slightly stronger than **Carleman’s condition** 

**==> picture [78 x 32] intentionally omitted <==**

3.3.11. 

_Proof._ Let _F_ be any d.f. with the moments _µk_ and let _νk_ = � | _x_ | _[k] dF_ ( _x_ ). The Cauchy-Schwarz inequality implies _ν_ 2[2] _k_ +1[≤] _[µ]_[2] _[k][µ]_[2] _[k]_[+][2][, so] 

**==> picture [115 x 22] intentionally omitted <==**

_3.3 Characteristic Functions_ 

123 

Taking _x_ = _tX_ in Lemma 3.3.2 and multiplying by _e[iθX]_ , we have 

**==> picture [167 x 34] intentionally omitted <==**

Taking expected values and using Exercise 3.3.14 gives 

**==> picture [266 x 28] intentionally omitted <==**

Using the last result, the fact that _νk_ ≤ ( _r_ + _ϵ_ ) _[k] k[k]_ for large _k_ , and the trivial bound _e[k]_ ≥ _k[k] /k_ ! (expand the left-hand side in its power series), we see that for any _θ_ 

**==> picture [290 x 31] intentionally omitted <==**

Let _G_ be another distribution with the given moments and _ψ_ its ch.f. Since _ϕ_ (0) = _ψ_ (0) = 1, it follows from (∗) and induction that _ϕ_ ( _t_ ) = _ψ_ ( _t_ ) for | _t_ | ≤ _k/_ 3 _r_ for all _k_ , so the two ch.f.’s coincide and the distributions are equal. ■ 

Combining Theorem 3.3.11 with the discussion that began our consideration of the moment problem. 

**Theorem 3.3.12.** _Suppose_ � _x[k] dFn_ ( _x_ ) _has a limit µk for each k and_ 

**==> picture [100 x 22] intentionally omitted <==**

_then Fn converges weakly to the unique distribution with these moments._ 

**Exercise 3.3.27.** Let _G_ ( _x_ ) = _P_ (| _X_ | _< x_ ), _λ_ = sup{ _x_ : _G_ ( _x_ ) _<_ 1}, and _νk_ = _E_ | _X_ | _[k]_ . Show that _νk_[1] _[/k]_ → _λ_ , so the assumption of Theorem 3.3.12 holds if _λ <_ ∞ _._ 

**Exercise 3.3.28.** Suppose | _X_ | has density _Cx[α]_ exp(− _x[λ]_ ) on (0 _,_ ∞). Changing variables _y_ = _x[λ]_ , _dy_ = _λx[λ]_[−][1] _dx_ 

**==> picture [300 x 26] intentionally omitted <==**

Use the identity _�_ ( _x_ + 1) = _x�_ ( _x_ ) for _x_ ≥ 0 to conclude that the assumption of Theorem 3.3.12 is satisfied for _λ_ ≥ 1 but not for _λ <_ 1. This shows the normal ( _λ_ = 2) and gamma ( _λ_ = 1) distributions are determined by their moments. 

Our results so far have been for the so-called **Hamburger moment problem** . If we assume _a priori_ that the distribution is concentrated on [0 _,_ ∞), we have the **Stieltjes moment problem** . There is a 1-1 correspondence between _X_ ≥ 0 and symmetric distributions on **R** given by _X_ → _ξX_[2] where _ξ_ ∈{−1 _,_ 1} is independent 

_Central Limit Theorems_ 

124 

of _X_ and takes its two values with equal probability. From this we see that 

**==> picture [98 x 21] intentionally omitted <==**

is sufficient for there to be a unique distribution on [0 _,_ ∞) with the given moments. The next example shows that for nonnegative random variables, the last result is close to the best possible. 

**Counterexample 3.** Let _λ_ ∈ (0 _,_ 1 _/_ 2), _β_ = tan( _λπ_ ), −1 ≤ _a_ ≤ 1 and 

**==> picture [217 x 13] intentionally omitted <==**

**==> picture [142 x 15] intentionally omitted <==**

By imitating the calculations in Counterexample 2, it is easy to see that the _fa_ are probability densities that have the same moments. This example seems to be due to Stoyanov (1987), pp. 92–3. The special case _λ_ = 1 _/_ 4 is widely known. 

## **3.4 Central Limit Theorems** 

We are now ready for the main business of the chapter. We will first prove the central limit theorem for 

## **3.4.1** _**i.i.d. Sequences**_ 

**Theorem 3.4.1.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EXi_ = _µ, var_ ( _Xi_ ) = _σ_[2] ∈ (0 _,_ ∞) _. If Sn_ = _X_ 1 + · · · + _Xn then_ 

**==> picture [100 x 13] intentionally omitted <==**

_where χ has the standard normal distribution._ 

This notation is non-standard but convenient. To see the logic, note that the square of a normal has a chi-squared distribution. 

_Proof._ By considering _Xi_[′][=] _[ X][i]_[−] _[µ]_[,][it][suffices][to][prove][the][result][when] _[µ]_[ =][ 0.] From Theorem 3.3.8, 

**==> picture [178 x 26] intentionally omitted <==**

so 

**==> picture [189 x 29] intentionally omitted <==**

From Lemma 3.1.1 it should be clear that the last quantity → exp(− _t_[2] _/_ 2) as _n_ →∞, which with Theorem 3.3.6 completes the proof. However, Lemma 3.1.1 is a fact about real numbers, so we need to extend it to the complex case to complete the proof. 

125 

_3.4 Central Limit Theorems_ 

**Theorem 3.4.2.** _If cn_ → _c_ ∈ **C** _then_ (1 + _cn/n_ ) _[n]_ → _e[c] ._ 

_Proof._ The proof is based on two simple facts: 

**Lemma 3.4.3.** _Let z_ 1 _, . . . , zn and w_ 1 _, . . . , wn be complex numbers of modulus_ ≤ _θ. Then_ 

**==> picture [182 x 34] intentionally omitted <==**

_Proof._ The result is true for _n_ = 1. To prove it for _n >_ 1 observe that 

**==> picture [324 x 75] intentionally omitted <==**

and use induction. 

**==> picture [9 x 8] intentionally omitted <==**

**Lemma 3.4.4.** _If b is a complex number with_ | _b_ | ≤ 1 _then_ | _e[b]_ − (1 + _b_ )| ≤| _b_ |[2] _._ 

_Proof. e[b]_ − (1 + _b_ ) = _b_[2] _/_ 2! + _b_[3] _/_ 3! + _b_[4] _/_ 4! + _. . . ,_ so if | _b_ | ≤ 1, then 

**==> picture [294 x 25] intentionally omitted <==**

_Proof of Theorem 3.4.2._ Let _zm_ = (1 + _cn/n_ ), _wm_ = exp( _cn/n_ ), and _γ >_ | _c_ |. For large _n_ , | _cn_ | _< γ_ . Since 1 + _γ/n_ ≤ exp( _γ/n_ ), it follows from Lemmas 3.4.3 and 3.4.4 that 

**==> picture [238 x 26] intentionally omitted <==**

as _n_ →∞. 

**==> picture [9 x 8] intentionally omitted <==**

To get a feel for what the central limit theorem says, we will look at some concrete cases. 

**Example 3.4.1. Roulette.** A roulette wheel has slots numbered 1–36 (18 red and 18 black) and two slots numbered 0 and 00 that are painted green. Players can bet $1 that the ball will land in a red (or black) slot and win $1 if it does. If we let _Xi_ be the winnings on the _i_ th play, then _X_ 1 _, X_ 2 _, . . ._ are i.i.d. with _P_ ( _Xi_ = 1) = 18 _/_ 38 and _P_ ( _Xi_ = −1) = 20 _/_ 38 _._ 

**==> picture [327 x 13] intentionally omitted <==**

126 

_Central Limit Theorems_ 

We are interested in 

**==> picture [166 x 28] intentionally omitted <==**

Taking _n_ = 361 = 19[2] and replacing _σ_ by 1 to keep computations simple, 

**==> picture [116 x 27] intentionally omitted <==**

So the central limit theorem and our table of the normal distribution in the back of the book tells us that 

**==> picture [214 x 11] intentionally omitted <==**

In words, after 361 spins of the roulette wheel, the casino will have won $19 of your money on the average, but there is a probability of about 0.16 that you will be ahead. 

**Example 3.4.2. Coin flips.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xi_ = 0) = _P_ ( _Xi_ = 1) = 1 _/_ 2. If _Xi_ = 1 indicates that a heads occured on the _i_ th toss, then _Sn_ = _X_ 1 + · · · + _Xn_ is the total number of heads at time _n_ . 

**==> picture [292 x 13] intentionally omitted <==**

So the central limit theorem tells us ( _Sn_ − _n/_ 2) _/_[√] _n/_ 4 ⇒ _χ_ . Our table of the normal distribution tells us that 

**==> picture [153 x 11] intentionally omitted <==**

so _P_ (| _χ_ | ≤ 2) = 1 − 2(0 _._ 0227) = 0 _._ 9546, or plugging into the central limit theorem 

**==> picture [311 x 14] intentionally omitted <==**

Taking _n_ = 10,000, this says that 95% of the time the number of heads will be between 4900 and 5100. 

**Example 3.4.3. Normal approximation to the binomial.** Let _X_ 1 _, X_ 2 _, . . ._ and _Sn_ be as in the previous example. To estimate _P_ ( _S_ 16 = 8) using the central limit theorem, we regard 8 as the interval [7 _._ 5 _,_ 8 _._ 5]. Since _µ_ = 1 _/_ 2, and _σ_[√] _n_ = 2 for _n_ = 16 

**==> picture [293 x 46] intentionally omitted <==**

Even though _n_ is small, this agrees well with the exact probability 

**==> picture [173 x 27] intentionally omitted <==**

_3.4 Central Limit Theorems_ 

127 

The computations above motivate the **histogram correction** , which is important in using the normal approximation for small _n_ . For example, if we are going to approximate _P_ ( _S_ 16 ≤ 11), then we regard this probability as _P_ ( _S_ 16 ≤ 11 _._ 5). One obvious reason for doing this is to get the same answer if we regard _P_ ( _S_ 16 ≤ 11) = 1 − _P_ ( _S_ 16 ≥ 12). 

**Exercise 3.4.1.** Suppose you roll a die 180 times. Use the normal approximation (with the histogram correction) to estimate the probability that you will get fewer than 25 sixes. 

**Example 3.4.4. Normal approximation to the Poisson.** Let _Zλ_ have a Poisson distribution with mean _λ_ . If _X_ 1 _, X_ 2 _, . . ._ are independent and have Poisson distributions with mean 1, then _Sn_ = _X_ 1 + · · · + _Xn_ has a Poisson distribution with mean _n_ . Since var ( _Xi_ ) = 1, the central limit theorem implies 

**==> picture [145 x 13] intentionally omitted <==**

To deal with values of _λ_ that are not integers, let _N_ 1 _, N_ 2 _, N_ 3 be independent Poisson with means [ _λ_ ], _λ_ − [ _λ_ ], and [ _λ_ ] + 1 − _λ_ . If we let _S_ [ _λ_ ] = _N_ 1, _Zλ_ = _N_ 1 + _N_ 2 and _S_ [ _λ_ ]+1 = _N_ 1 + _N_ 2 + _N_ 3 then _S_ [ _λ_ ] ≤ _Zλ_ ≤ _S_ [ _λ_ ]+1 and using the limit theorem for the _Sn_ it follows that 

**==> picture [149 x 13] intentionally omitted <==**

**Example 3.4.5. Pairwise independence** is good enough for the strong law of large numbers (see Theorem 2.4.1). It is not good enough for the central limit theorem. Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. with _P_ ( _ξi_ = 1) = _P_ ( _ξi_ = −1) = 1 _/_ 2. We will arrange things so that for _n_ ≥ 1, 

**==> picture [267 x 34] intentionally omitted <==**

To do this we let _X_ 1 = _ξ_ 1, _X_ 2 = _ξ_ 1 _ξ_ 2, and for _m_ = 2 _[n]_[−][1] + _j_ , 0 _< j_ ≤ 2 _[n]_[−][1] , _n_ ≥ 2 let _Xm_ = _Xj ξn_ +1 _._ Each _Xm_ is a product of a different set of _ξj_ ’s, so they are pairwise independent. 

## _**Exercises**_ 

**3.4.2.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _EXi_ = 0, 0 _<_ var ( _Xi_ ) _<_ ∞, and let _Sn_ = _X_ 1 + · · · + _Xn_ . (a) Use the central limit theorem and Kolmogorov’s zero-one law to conclude that limsup _Sn/_ ~~[√]~~ _n_ = ∞ a.s. (b) Use an argument by contradiction to show that _Sn/_[√] _n_ does not converge in probability. Hint: Consider _n_ = _m_ !. 

**3.4.3.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. and let _Sn_ = _X_ 1 + · · · + _Xn_ . Assume that _Sn/_ ~~√~~ _n_ ⇒ a limit and conclude that _EXi_[2] _[<]_[ ∞][. Sketch: Suppose] _[ EX] i_[2][= ∞][. Let] _[ X]_ 1[′] _[,] X_ 2[′] _[, . . .]_[ be][an][independent][copy][of][the][original][sequence.][Let] _[Y][i]_[=] _[ X][i]_[−] _[X] i_[′][,] 

_Central Limit Theorems_ 

128 

_Ui_ = _Yi_ 1(| _Yi_ |≤ _A_ ), _Vi_ = _Yi_ 1(| _Yi_ | _>A_ ), and observe that for any _K_ 

**==> picture [263 x 75] intentionally omitted <==**

for large _n_ if _A_ is large enough. Since _K_ is arbitrary, this is a contradiction. 

**3.4.4.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _Xi_ ≥ 0, _EXi_ = 1, and var ( _Xi_ ) = _σ_[2] ∈ (0 _,_ ∞). Show that 2([√] _Sn_ − ~~[√]~~ _n_ ) ⇒ _σχ_ . 

**3.4.5. Self-normalized sums.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _EXi_ = 0 and _EXi_[2][=] _σ_[2] ∈ (0 _,_ ∞). Then 

**==> picture [131 x 36] intentionally omitted <==**

**3.4.6. Random index central limit theorem.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _EXi_ = 0 and _EXi_[2][=] _[ σ]_[ 2][∈][(0] _[,]_[ ∞][), and let] _[ S][n]_[=] _[ X]_[1][ + · · · +] _[ X][n]_[. Let] _[ N][n]_[be a sequence of] nonnegative integer-valued random variables and _an_ a sequence of integers with _an_ →∞ and _Nn/an_ → 1 in probability. Show that 

**==> picture [72 x 12] intentionally omitted <==**

Hint: Use Kolmogorov’s inequality (Theorem 2.5.2) to conclude that if _Yn_ = _SNn/σ_[√] _an_ and _Zn_ = _San/σ_[√] _an_ , then _Yn_ − _Zn_ → 0 in probability. 

**3.4.7. A central limit theorem in renewal theory.** Let _Y_ 1 _, Y_ 2 _, . . ._ be i.i.d. positive random variables with _EYi_ = _µ_ and var ( _Yi_ ) = _σ_[2] ∈ (0 _,_ ∞). Let _Sn_ = _Y_ 1 + · · · + _Yn_ and _Nt_ = sup{ _m_ : _Sm_ ≤ _t_ }. Apply the previous exercise to _Xi_ = _Yi_ − _µ_ to prove that as _t_ →∞, 

**==> picture [122 x 13] intentionally omitted <==**

**3.4.8. A second proof of the renewal CLT.** Let _Y_ 1 _, Y_ 2 _, . . ._ , _Sn_ , and _Nt_ be as in the last exercise. Let _u_ = [ _t/µ_ ], _Dt_ = _Su_ − _t_ . Use Kolmogorov’s inequality to show 

_P_ (| _Su_ + _m_ − ( _Su_ + _mµ_ )| _> t_[2] _[/]_[5] for some _m_ ∈ [− _t_[3] _[/]_[5] _, t_[3] _[/]_[5] ]) → 0 as _t_ →∞ Conclude | _Nt_ − ( _t_ − _Dt_ ) _/µ_ | _/ t_[1] _[/]_[2] → 0 in probability, and then obtain the result in the previous exercise. 

Our next step is to generalize the central limit theorem to: 

_3.4 Central Limit Theorems_ 

129 

**3.4.2** _**Triangular Arrays**_ 

**Theorem 3.4.5. The Lindeberg-Feller theorem.** _For each n, let Xn,m,_ 1 ≤ _m_ ≤ _n, be independent random variables with EXn,m_ = 0 _. Suppose_ 

_(i)_[�] _[n] m_ =1 _[EX] n,m_[2][→] _[σ]_[ 2] _[>]_[ 0] _n (ii) For all ϵ >_ 0 _,_ lim _n_ →∞ � _m_ =1 _[E]_[(][|] _[X][n,m]_[|][2][;][ |] _[X][n,m]_[|] _[ > ϵ]_[)][ =][ 0] _[.] Then Sn_ = _Xn,_ 1 + · · · + _Xn,n_ ⇒ _σχ as n_ →∞ _._ 

**Remarks.** In words, the theorem says that a sum of a large number of small independent effects has approximately a normal distribution. To see that Theorem 3.4.5 contains our first central limit theorem, let _Y_ 1 _, Y_ 2 _. . ._ be i.i.d. with _EYi_ = 0 and _EYi_[2][=] _[ σ]_[ 2][∈][(0] _[,]_[ ∞][), and let] _[ X][n,m]_[=] _[ Y][m][/n]_[1] _[/]_[2][. Then][ �] _[n] m_ =1 _[EX] n,m_[2][=] _[ σ]_[ 2][ and if] _ϵ >_ 0 

**==> picture [266 x 51] intentionally omitted <==**

by the dominated convergence theorem since _EY_ 1[2] _[<]_[ ∞] _[.]_ 

_Proof._ Let _ϕn,m_ ( _t_ ) = _E_ exp( _itXn,m_ ), _σn,m_[2][=] _[ EX] n,m_[2][. By Theorem][ 3.3.6][, it suffices] to show that 

**==> picture [130 x 32] intentionally omitted <==**

Let _zn,m_ = _ϕn,m_ ( _t_ ) and _wn,m_ = (1 − _t_[2] _σn,m_[2] _[/]_[2). By (][3.3.3][)] 

**==> picture [316 x 53] intentionally omitted <==**

Summing _m_ = 1 to _n_ , letting _n_ →∞, and using (i) and (ii) gives 

**==> picture [150 x 32] intentionally omitted <==**

Since _ϵ >_ 0 is arbitrary, it follows that the sequence converges to 0. Our next step is to use Lemma 3.4.3 with _θ_ = 1 to get 

**==> picture [174 x 34] intentionally omitted <==**

To check the hypotheses of Lemma 3.4.3, note that since _ϕn,m_ is a ch.f. | _ϕn,m_ ( _t_ )| ≤ 1 for all _n, m_ . For the terms in the second product we note that 

**==> picture [162 x 15] intentionally omitted <==**

_Central Limit Theorems_ 

130 

and _ϵ_ is arbitrary so (ii) implies sup _m σn,m_[2][→][0][and][thus][if] _[n]_[is][large][1][ ≥][1][ −] _t_[2] _σ_[2] _n,m[/]_[2] _[ >]_[ −][1 for all] _[ m]_[.] To complete the proof now, we apply Exercise 3.1.1 with _cm,n_ = − _t_[2] _σn,m_[2] _[/]_[2. We] have just shown sup _m σn,m_[2][→][0. (i) implies] 

**==> picture [94 x 32] intentionally omitted <==**

**==> picture [359 x 14] intentionally omitted <==**

**Example 3.4.6. Cycles in a random permutation and record values.** Continuing the analysis of Examples 2.2.4 and 2.3.2,let _Y_ 1 _, Y_ 2 _, . . ._ be independent with _P_ ( _Ym_ = 1) = 1 _/m_ , and _P_ ( _Ym_ = 0) = 1 − 1 _/m_ . _EYm_ = 1 _/m_ and var ( _Ym_ ) = 1 _/m_ − 1 _/m_[2] . So if _Sn_ = _Y_ 1 + · · · + _Yn_ then _ESn_ ∼ log _n_ and var ( _Sn_ ) ∼ log _n_ . Let 

**==> picture [139 x 14] intentionally omitted <==**

**==> picture [223 x 14] intentionally omitted <==**

**==> picture [143 x 31] intentionally omitted <==**

since the sum is 0 as soon as (log _n_ )[−][1] _[/]_[2] _< ϵ_ . Applying Theorem 3.4.5 now gives 

**==> picture [142 x 34] intentionally omitted <==**

Observing that 

**==> picture [170 x 34] intentionally omitted <==**

_n_ shows ��log _n_ − � _m_ =1[1] _[/m]_ �� ≤ 1 and the conclusion can be written as 

**==> picture [124 x 13] intentionally omitted <==**

**Example 3.4.7. The converse of the three series theorem.** Recall the setup of Theorem 2.5.4. Let _X_ 1 _, X_ 2 _, . . ._ be independent, let _A >_ 0, and let _Ym_ = _N Xm_ 1(| _Xm_ |≤ _A_ ). In order that[�][∞] _n_ =1 _[X][n]_[converges][(i.e.,][lim] _[N]_[→∞] � _n_ =1 _[X][n]_[exists)][it] is necessary that 

**==> picture [347 x 32] intentionally omitted <==**

_Proof._ The necessity of the first condition is clear. For if that sum is infinite, _P_ (| _Xn_ | _> A_ i.o.) _>_ 0 and lim _n_ →∞ � _nm_ =1 _[X][m]_[cannot][exist.][Suppose][next][that][the] 

_3.4 Central Limit Theorems_ 

131 

sum in (i) is finite but the sum in (iii) is infinite. Let 

**==> picture [230 x 32] intentionally omitted <==**

_EXn,m_ = 0,[�] _[n] m_ =1 _[EX] n,m_[2][=][ 1, and for any] _[ ϵ][>]_[ 0] 

**==> picture [142 x 32] intentionally omitted <==**

since the sum is 0 as soon as 2 _A/cn_[1] _[/]_[2] _< ϵ_ . Applying Theorem 3.4.5 now gives that if _Sn_ = _Xn,_ 1 + · · · + _Xn,n_ then _Sn_ ⇒ _χ_ . Now 

(i) if lim _n_ →∞ � _nm_ =1 _[X][m]_[ exists, lim] _[n]_[→∞] � _nm_ =1 _[Y][m]_[ exists.] (ii) if we let _Tn_ = ([�] _m_ ≤ _n[Y][m]_[)] _[/c] n_[1] _[/]_[2] then _Tn_ ⇒ 0. 

The last two results and Exercise 3.2.13 imply ( _Sn_ − _Tn_ ) ⇒ _χ_ . Since 

**==> picture [138 x 34] intentionally omitted <==**

is not random, this is absurd. 

Finally, assume the series in (i) and (iii) are finite. Theorem 2.5.3 implies that lim _n_ →∞ � _nm_ =1[(] _[Y][m]_[ −] _[EY][m]_[)][exists,][so][if][lim] _[n]_[→∞] � _nm_ =1 _[X][m]_[and][hence] lim _n_ →∞ � _nm_ =1 _[Y][m]_[ does, taking differences shows that (ii) holds.] ■ 

**Example 3.4.8. Infinite variance.** Suppose _X_ 1 _, X_ 2 _, . . ._ are i.i.d. and have _P_ ( _X_ 1 _> x_ ) = _P_ ( _X_ 1 _<_ − _x_ ) and _P_ (| _X_ 1| _> x_ ) = _x_[−][2] for _x_ ≥ 1. 

**==> picture [176 x 27] intentionally omitted <==**

but it turns out that when _Sn_ = _X_ 1 + · · · + _Xn_ is suitably normalized it converges to a normal distribution. Let 

**==> picture [122 x 12] intentionally omitted <==**

The truncation level _cn_ = _n_[1] _[/]_[2] log log _n_ is chosen large enough to make 

**==> picture [186 x 31] intentionally omitted <==**

However, we want the variance of _Yn,m_ to be as small as possible, so we keep the truncation close to the lowest possible level. 

Our next step is to show _EYn,m_[2][∼][log] _[ n]_[.][For][this][we][need][upper][and][lower] bounds. Since _P_ (| _Yn,m_ | _> x_ ) ≤ _P_ (| _X_ 1| _> x_ ) and is 0 for _x > cn_ , we have 

**==> picture [261 x 45] intentionally omitted <==**

_Central Limit Theorems_ 

132 

In the other direction, we observe _P_ (| _Yn,m_ | _> x_ ) = _P_ (| _X_ 1| _> x_ ) − _P_ (| _X_ 1| _> cn_ ) and the right-hand side is ≥ (1 − (log log _n_ )[−][2] ) _P_ (| _X_ 1| _> x_ ) when _x_ ≤ ~~[√]~~ _n_ so 

**==> picture [217 x 29] intentionally omitted <==**

If _Sn_[′][=] _[ Y][n,]_[1][ + · · · +] _[ Y][n,n]_[then][var (] _[S] n_[′][)][ ∼] _[n]_[ log] _[ n]_[,][so][we][apply][Theorem][3.4.5] to _Xn,m_ = _Yn,m/_ ( _n_ log _n_ )[1] _[/]_[2] . Things have been arranged so that (i) is satisfied. Since | _Yn,m_ | ≤ _n_[1] _[/]_[2] log log _n_ , the sum in (ii) is 0 for large _n_ , and it follows that _Sn_[′] _[/]_[(] _[n]_[ log] _[ n]_[)][1] _[/]_[2][⇒] _[χ]_[. Since the choice of] _[ c][n]_[ guarantees] _[ P]_[(] _[S][n]_[̸=] _[ S] n_[′][)][ →][0, the same] result holds for _Sn._ 

**Remark.** In Section 3.6, we will see that if we replace _P_ (| _X_ 1| _> x_ ) = _x_[−][2] in Example 3.4.8 by _P_ (| _X_ 1| _> x_ ) = _x_[−] _[α]_ where 0 _< α <_ 2, then _Sn/n_[1] _[/α]_ ⇒ to a limit which is not _χ_ . The last word on convergence to the normal distribution is the next result, due to L´evy. 

**Theorem 3.4.6.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. and Sn_ = _X_ 1 + · · · + _Xn. In order that there exist constants an and bn >_ 0 _so that_ ( _Sn_ − _an_ ) _/bn_ ⇒ _χ, it is necessary and sufficient that_ 

**==> picture [182 x 13] intentionally omitted <==**

A proof can be found in Gnedenko and Kolmogorov (1954), a reference that contains the last word on many results about sums of independent random variables. 

## _**Exercises**_ 

In the next five problems _X_ 1 _, X_ 2 _, . . ._ are independent and _Sn_ = _X_ 1 + · · · + _Xn_ . 

**3.4.9.** Suppose _P_ ( _Xm_ = _m_ ) = _P_ ( _Xm_ = − _m_ ) = _m_[−][2] _/_ 2, and for _m_ ≥ 2 

**==> picture [196 x 13] intentionally omitted <==**

Show that var ( _Sn_ ) _/n_ → 2 but _Sn/_[√] _n_ ⇒ _χ_ . The trouble here is that _Xn,m_ = _Xm/_ ~~[√]~~ _n_ does not satisfy (ii) of Theorem 3.4.5. 

**3.4.10.** Show that if | _Xi_ | ≤ _M_ and[�] _n_[var (] _[X][n]_[)][ = ∞][, then] 

**==> picture [124 x 14] intentionally omitted <==**

**3.4.11.** Suppose _EXi_ = 0, _EXi_[2][=][ 1, and] _[ E]_[|] _[X][i]_[|][2][+] _[δ]_[≤] _[C]_[ for some 0] _[ < δ, C][<]_[ ∞][.] Show that _Sn/_ ~~[√]~~ _n_ ⇒ _χ_ . 

_3.4 Central Limit Theorems_ 

133 

**3.4.12.** Prove **Lyapunov’s Theorem.** Let _αn_ = { var ( _Sn_ )}[1] _[/]_[2] . If there is a _δ >_ 0 so that 

**==> picture [182 x 31] intentionally omitted <==**

then ( _Sn_ − _ESn_ ) _/αn_ ⇒ _χ_ . Note that the previous exercise is a special case of this result. 

**3.4.13.** Suppose _P_ ( _Xj_ = _j_ ) = _P_ ( _Xj_ = − _j_ ) = 1 _/_ 2 _j[β]_ and _P_ ( _Xj_ = 0) = 1 − _j_[−] _[β]_ where _β >_ 0. Show that (i) if _β >_ 1 then _Sn_ → _S_ ∞ a.s., (ii) if _β <_ 1 then _Sn/n_[(3][−] _[β]_[)] _[/]_[2] ⇒ _cχ_ , (iii) if _β_ = 1 then _Sn/n_ ⇒ℵ where 

**==> picture [207 x 29] intentionally omitted <==**

## **3.4.3** _**Prime Divisors (Erd¨os-Kac)***_ 

Our aim here is to prove that an integer picked at random from {1 _,_ 2 _, . . . , n_ } has about 

**==> picture [116 x 13] intentionally omitted <==**

prime divisors. Since exp( _e_[4] ) = 5 _._ 15 × 10[23] , this result does not apply to most numbers we encounter in “everyday life.” The first step in deriving this result is to give a 

_Second proof of Theorem 3.4.5._ The first step is to let 

**==> picture [146 x 31] intentionally omitted <==**

and observe 

**Lemma 3.4.7.** _hn_ ( _ϵ_ ) → 0 _for each fixed ϵ >_ 0 _so we can pick ϵn_ → 0 _so that hn_ ( _ϵn_ ) → 0 _._ 

_Proof._ Let _Nm_ be chosen so that _hn_ (1 _/m_ ) ≤ 1 _/m_ for _n_ ≥ _Nm_ and _m_ → _Nm_ is increasing. Let _ϵn_ = 1 _/m_ for _Nm_ ≤ _n < Nm_ +1, and = 1 for _n < N_ 1. When _Nm_ ≤ _n < Nm_ +1, _ϵn_ = 1 _/m_ , so | _hn_ ( _ϵn_ )| = | _hn_ (1 _/m_ )| ≤ 1 _/m_ , and the desired result follows. ■ 

Let _Xn,m_[′][=] _[ X][n,m]_[1][(][|] _[X] n,m_[|] _[>ϵ] n_[)][,] _Yn,m_ = _Xn,m_ 1(| _Xn,m_ |≤ _ϵn_ ), and _Zn,m_ = _Yn,m_ − _EYn,m_ . Clearly | _Zn,m_ | ≤ 2 _ϵn_ . Using _Xn,m_ = _Xn,m_[′][+] _[ Y][n,m]_[,] _[Z][n,m]_[=] _[ Y][n,m]_[ −] _[EY][n,m]_[,] _EYn,m_ = − _EXn,m_[′][,][the][variance][of][the][sum][is][the][sum][of][the][variances,][and] 

_Central Limit Theorems_ 

134 

var ( _W_ ) ≤ _EW_[2] , we have 

**==> picture [337 x 75] intentionally omitted <==**

as _n_ →∞, by the choice of _ϵn_ . 

Let _Sn_ =[�] _[n] m_ =1 _[X][n,m]_[and] _[T][n]_[=][ �] _[n] m_ =1 _[Z][n,m]_[.][The][last][computation][shows] _[S][n]_[ −] _Tn_ → 0 in _L_[2] and hence in probability by Lemma 2.2.2. Thus, by Exercise 3.2.13, it suffices to show _Tn_ ⇒ _σχ_ . (i) implies _ESn_[2][→] _[σ]_[ 2][.][We][have][just][shown][that] _E_ ( _Sn_ − _Tn_ )[2] → 0, so the triangle inequality for the _L_[2] norm implies _ETn_[2][→] _[σ]_[ 2][.] To compute higher moments, we observe 

**==> picture [192 x 33] intentionally omitted <==**

where[�] _ri_[extends over all] _[ k]_[-tuples of positive integers with] _[ r]_[1][ + · · · +] _[ r][k]_[=] _[ r]_[ and] � _ij_[extends over all] _[ k]_[-tuples of distinct integers with 1][ ≤] _[i]_[≤] _[n]_[. If we let] 

**==> picture [168 x 27] intentionally omitted <==**

then 

**==> picture [183 x 32] intentionally omitted <==**

To evaluate the limit of _ETn[r]_[we observe:] 

(a) If some _rj_ = 1, then _An_ ( _r_ 1 _, . . . rk_ ) = 0 since _EZn,ij_ = 0 _._ (b) If all _rj_ = 2, then 

**==> picture [204 x 37] intentionally omitted <==**

To argue the other inequality, we note that for any 1 ≤ _a < b_ ≤ _k_ we can estimate the sum over all the _i_ 1 _, . . . , ik_ with _ia_ = _ib_ by replacing _EZn,i_[2] _a_[by] _k_ (2 _ϵn_ )[2] to get (the factor �2� giving the number of ways to pick 1 ≤ _a < b_ ≤ _k_ ) 

**==> picture [335 x 38] intentionally omitted <==**

(c) If all the _ri_ ≥ 2 but some _rj >_ 2 then using 

**==> picture [125 x 16] intentionally omitted <==**

135 

_3.4 Central Limit Theorems_ 

we have 

**==> picture [196 x 47] intentionally omitted <==**

When _r_ is odd, some _rj_ must be = 1 or ≥ 3 so _ETn[r]_[→][0][by][(a)][and][(c).][If] _r_ = 2 _k_ is even, (a)–(c) imply 

**==> picture [128 x 26] intentionally omitted <==**

and the result follows from Theorem 3.3.12. 

**==> picture [9 x 8] intentionally omitted <==**

Turning to the result for prime divisors, let _Pn_ denote the uniform distribution on {1 _, . . . , n_ }. If _P_ ∞( _A_ ) ≡ lim _Pn_ ( _A_ ) exists, the limit is called the density of _A_ ⊂ **Z** . Let _Ap_ be the set of integers divisible by _p_ . Clearly, if _p_ is a prime _P_ ∞( _Ap_ ) = 1 _/p_ and _q_ ̸= _p_ is another prime 

**==> picture [186 x 12] intentionally omitted <==**

Even though _P_ ∞ is not a probability measure (since _P_ ({ _i_ }) = 0 for all _i_ ), we can interpret this as saying that the events of being divisible by _p_ and _q_ are independent. Let _δp_ ( _n_ ) = 1 if _n_ is divisible by _p_ , and = 0 otherwise, and 

**==> picture [248 x 26] intentionally omitted <==**

this and future sums on _p_ being over the primes. Intuitively, the _δp_ ( _n_ ) behave like _X_ that are i.i.d. with _p_ 

**==> picture [222 x 12] intentionally omitted <==**

The mean and variance of[�] _p_ ≤ _n[X][p]_[are] 

**==> picture [154 x 25] intentionally omitted <==**

respectively. It is known that 

**==> picture [242 x 26] intentionally omitted <==**

(see Hardy and Wright, 1959, Chapter XXII), while anyone can see[�] _p_[1] _[/p]_[2] _[<]_[ ∞][,] so applying Theorem 3.4.5 to _Xp_ and making a small leap of faith gives us: 

**Theorem 3.4.8. Erd¨os-Kac central limit theorem.** _As n_ →∞ 

**==> picture [274 x 14] intentionally omitted <==**

136 

_Central Limit Theorems_ 

_Proof._ We begin by showing that we can ignore the primes “near” _n_ . Let 

**==> picture [109 x 33] intentionally omitted <==**

log log _αn_ = log log _n_ − log log log _n_ 

The sequence _αn_ has two nice properties: 

**==> picture [207 x 20] intentionally omitted <==**

_Proof of (a)._ By (∗) 

**==> picture [193 x 46] intentionally omitted <==**

**==> picture [102 x 11] intentionally omitted <==**

(b) If _ϵ >_ 0, then _αn_ ≤ _n[ϵ]_ for large _n_ and hence _αn[r][/n]_[ →][0 for all] _[ r][<]_[ ∞] _[.]_ 

**==> picture [8 x 8] intentionally omitted <==**

_Proof of (b)._ 1 _/_ log log _n_ → 0 as _n_ →∞. 

Let _gn_ ( _m_ ) =[�] _p_ ≤ _αn[δ][p]_[(] _[m]_[) and let] _[ E][n]_[ denote expected value w.r.t.] _[ P][n][.]_ 

**==> picture [261 x 34] intentionally omitted <==**

so by (a) it is enough to prove the result for _gn_ . Let 

**==> picture [60 x 26] intentionally omitted <==**

where the _Xp_ are the independent random variables introduced above. Let _bn_ = _ESn_ and _an_[2][=][var (] _[S][n]_[). (a) tells us that] _[ b][n]_[ and] _[ a] n_[2][are both] 

**==> picture [121 x 13] intentionally omitted <==**

**==> picture [180 x 11] intentionally omitted <==**

An application of Theorem 3.4.5 shows ( _Sn_ − _bn_ ) _/an_ ⇒ _χ_ , and since | _Xp_ | ≤ 1 it follows from the second proof of Theorem 3.4.5 that 

**==> picture [162 x 11] intentionally omitted <==**

Using notation from that proof (and replacing _ij_ by _pj_ ) 

**==> picture [209 x 33] intentionally omitted <==**

_3.4 Central Limit Theorems_ 

137 

Since _Xp_ ∈{0 _,_ 1}, the summand is 

**==> picture [138 x 12] intentionally omitted <==**

A little thought reveals that 

**==> picture [152 x 24] intentionally omitted <==**

The two moments differ by ≤ 1 _/n_ , so 

**==> picture [208 x 71] intentionally omitted <==**

by (b). Now 

**==> picture [174 x 71] intentionally omitted <==**

so subtracting and using our bound on | _E_ ( _Sn[r]_[)][ −] _[E][n]_[(] _[g] n[r]_[)][|][ with] _[ r]_[=] _[ m]_ 

**==> picture [323 x 31] intentionally omitted <==**

since _bn_ ≤ _αn_ . This is more than enough to conclude that 

**==> picture [117 x 11] intentionally omitted <==**

and the desired result follows from Theorem 3.3.12. 

■ 

## **3.4.4** _**Rates of Convergence (Berry-Esseen)***_ 

**Theorem 3.4.9.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EXi_ = 0 _, EXi_[2][=] _[ σ]_[ 2] _[, and][ E]_[|] _[X][i]_[|][3][=] _ρ <_ ∞ _. If Fn_ ( _x_ ) _is the distribution of_ ( _X_ 1 + · · · + _Xn_ ) _/σ_[√] _n and N_ ( _x_ ) _is the standard normal distribution, then_ 

**==> picture [128 x 13] intentionally omitted <==**

**Remarks.** The reader should note that the inequality holds for all _n_ and _x_ , but since _ρ_ ≥ _σ_[3] , it only has nontrivial content for _n_ ≥ 10. It is easy to see that the rate cannot be faster than _n_[−][1] _[/]_[2] . When _P_ ( _Xi_ = 1) = _P_ ( _Xi_ = −1) = 1 _/_ 2 _,_ symmetry and (1.4) imply 

**==> picture [266 x 24] intentionally omitted <==**

_Central Limit Theorems_ 

138 

The constant 3 is not the best known (van Beek, 1972, gets 0.8), but as Feller brags, “our streamlined method yields a remarkably good bound even though it avoids the usual messy numerical calculations.” The hypothesis _E_ | _X_ |[3] is needed to get the rate _n_[−][1] _[/]_[2] . Heyde (1967) has shown that for 0 _< δ <_ 1 

**==> picture [165 x 32] intentionally omitted <==**

if and only if _E_ | _X_ |[2][+] _[δ] <_ ∞. For this and more on rates of convergence, see Hall (1982). 

_Proof._ Since neither side of the inequality is affected by scaling, we can suppose without loss of generality that _σ_[2] = 1. The first phase of the argument is to derive an inequality, Lemma 3.4.11, that relates the difference between the two distributions to the distance between their ch.f.’s. Polya’s density (see Example 3.3.8 and use (e) of Theorem 3.3.1) 

**==> picture [94 x 24] intentionally omitted <==**

has ch.f. _ωL_ ( _θ_ ) = (1 −| _θ/L_ |)[+] for | _θ_ | ≤ _L_ . We will use _HL_ for its distribution function. We will convolve the distributions under consideration with _HL_ to get ch.f. that have compact support. The first step is to show that convolution with _HL_ does not reduce the difference between the distributions too much. 

**Lemma 3.4.10.** _Let F and G be distribution functions with G_[′] ( _x_ ) ≤ _λ <_ ∞ _. Let �_ ( _x_ ) = _F_ ( _x_ ) − _G_ ( _x_ ) _, η_ = sup | _�_ ( _x_ )| _, �L_ = _�_ ∗ _HL, and ηL_ = sup | _�L_ ( _x_ )| _. Then_ 

**==> picture [169 x 24] intentionally omitted <==**

_Proof. �_ goes to 0 at ±∞, _G_ is continuous, and _F_ is a d.f., so there is an _x_ 0 with _�_ ( _x_ 0) = _η_ or _�_ ( _x_ 0−) = − _η_ . By looking at the d.f.’s of (−1) times the r.v.’s in the second case, we can suppose without loss of generality that _�_ ( _x_ 0) = _η_ . Since _G_[′] ( _x_ ) ≤ _λ_ and _F_ is nondecreasing, _�_ ( _x_ 0 + _s_ ) ≥ _η_ − _λs_ . Letting _δ_ = _η/_ 2 _λ_ , and _t_ = _x_ 0 + _δ_ , we have 

**==> picture [170 x 34] intentionally omitted <==**

To estimate the convolution _�L_ , we observe 

**==> picture [221 x 26] intentionally omitted <==**

_3.4 Central Limit Theorems_ 

139 

Looking at (− _δ, δ_ ) and its complement separately and noticing that symmetry _δ_ implies �− _δ[xh][L]_[(] _[x]_[)] _[ dx]_[=][ 0, we have] 

**==> picture [325 x 44] intentionally omitted <==**

which proves the lemma. 

**Lemma 3.4.11.** _Let K_ 1 _and K_ 2 _be d.f. with mean 0 whose ch.f. κi are integrable_ 

**==> picture [227 x 25] intentionally omitted <==**

_Proof._ Since the _κi_ are integrable, the inversion formula, Theorem 3.3.4, implies that the density _ki_ ( _x_ ) has 

**==> picture [135 x 25] intentionally omitted <==**

Subtracting the last expression with _i_ = 2 from the one with _i_ = 1, then integrating from _a_ to _x_ and letting _�K_ = _K_ 1 − _K_ 2 gives 

**==> picture [269 x 58] intentionally omitted <==**

the application of Fubini’s theorem being justified since the _κi_ are integrable in _t_ and we are considering a bounded interval in _y_ . 

The factor 1 _/it_ could cause problems near zero, but we have supposed that the _Ki_ have mean 0, so {1 − _κi_ ( _t_ )} _/t_ → 0 by Exercise 3.3.14, and hence ( _κ_ 1( _t_ ) − _κ_ 2( _t_ )) _/it_ is bounded and continuous. The factor 1 _/it_ improves the integrability for large _t_ so ( _κ_ 1( _t_ ) − _κ_ 2( _t_ )) _/it_ is integrable. Letting _a_ →−∞ and using the Riemann-Lebesgue lemma (Exercise 1.4.4) proves the result. ■ 

Let _ϕF_ and _ϕG_ be the ch.f.’s of _F_ and _G._ Applying Lemma 3.4.11 to _FL_ = _F_ ∗ _HL_ and _GL_ = _G_ ∗ _HL_ , gives 

**==> picture [249 x 60] intentionally omitted <==**

because | _ωL_ ( _t_ )| ≤ 1. Using Lemma 3.4.10 now, we have 

**==> picture [231 x 28] intentionally omitted <==**

_Central Limit Theorems_ 

140 

where _λ_ = sup _x G_[′] ( _x_ ). Plugging in _F_ = _Fn_ and _G_ = _N_ gives 

**==> picture [319 x 27] intentionally omitted <==**

and it remains to estimate the right-hand side. This phase of the argument is fairly routine, but there is a fair amount of algebra. To save the reader from trying to improve the inequalities along the way in hopes of getting a better bound, we would like to observe that we have used the fact that _C_ = 3 to get rid of the cases _n_ ≤ 9, and we use _n_ ≥ 10 in (e). 

To estimate the second term in (3.4.1), we observe that 

**==> picture [288 x 20] intentionally omitted <==**

For the first, we observe that if | _α_ | _,_ | _β_ | ≤ _γ_ 

**==> picture [311 x 33] intentionally omitted <==**

Using (3.3.3) now gives (recall we are supposing _σ_[2] = 1) 

(c) | _ϕ_ ( _t_ ) − 1 + _t_[2] _/_ 2| ≤ _ρ_ | _t_ |[3] _/_ 6 

so if _t_[2] ≤ 2 

(d) | _ϕ_ ( _t_ )| ≤ 1 − _t_[2] _/_ 2 + _ρ_ | _t_ |[3] _/_ 6 

Let _L_ = 4 ~~[√]~~ _n/_ 3 _ρ_ . If | _θ_ | ≤ _L_ , then by (d) and the fact _ρ_ | _θ_ | _/_ ~~[√]~~ _n_ ≤ 4 _/_ 3 

**==> picture [172 x 13] intentionally omitted <==**

**==> picture [153 x 13] intentionally omitted <==**

since 1 − _x_ ≤ _e_[−] _[x]_ . We will now apply (b) with 

**==> picture [277 x 13] intentionally omitted <==**

Since we are supposing _n_ ≥ 10 

(e) _γ[n]_[−][1] ≤ exp(− _θ_[2] _/_ 4) 

For the other part of (b), we write 

**==> picture [309 x 13] intentionally omitted <==**

To bound the first term on the right-hand side, observe that (c) implies 

**==> picture [178 x 13] intentionally omitted <==**

For the second term, note that if 0 _< x <_ 1, then we have an alternating series with decreasing terms, so 

**==> picture [191 x 28] intentionally omitted <==**

_3.5 Local Limit Theorems_ 

141 

Taking _x_ = _θ_[2] _/_ 2 _n_ , it follows that for | _θ_ | ≤ _L_ ≤ √2 _n_ 

**==> picture [172 x 13] intentionally omitted <==**

Combining this with our estimate on the first term gives 

(f) _n_ | _α_ − _β_ | ≤ _ρ_ | _θ_ |[3] _/_ 6 _n_[1] _[/]_[2] + _θ_[4] _/_ 8 _n_ 

Using (f) and (e) in (b), gives 

**==> picture [275 x 63] intentionally omitted <==**

since _ρ/_ ~~[√]~~ _n_ = 4 _/_ 3 _L_ , and 1 _/n_ = 1 _/_ ~~[√]~~ _n_ · 1 _/_[√] _n_ ≤ 4 _/_ 3 _L_ · 1 _/_ 3 since _ρ_ ≥ 1 and _n_ ≥ 10. Using the last result and (a) in Lemma 3.4.11 gives 

**==> picture [274 x 29] intentionally omitted <==**

Recalling _L_ = 4[√] _n/_ 3 _ρ_ , we see that the last result is of the form | _Fn_ ( _x_ ) − _N_ ( _x_ )| ≤ _Cρ/_ ~~[√]~~ _n_ . To evaluate the constant, we observe 

**==> picture [160 x 25] intentionally omitted <==**

and writing _x_[3] = 2 _x_[2] · _x/_ 2 and integrating by parts 

**==> picture [231 x 55] intentionally omitted <==**

This gives us 

**==> picture [325 x 43] intentionally omitted <==**

For the last step, you have to get out your calculator or trust Feller. 

## **3.5 Local Limit Theorems*** 

In Section 3.1 we saw that if _X_ 1 _, X_ 2 _, . . ._ are i.i.d. with _P_ ( _X_ 1 = 1) = _P_ ( _X_ 1 = −1) = 1 _/_ 2 and _kn_ is a sequence of integers with 2 _kn/_ (2 _n_ )[1] _[/]_[2] → _x_ , then 

**==> picture [169 x 13] intentionally omitted <==**

In this section, we will prove two theorems that generalize the last result. We begin with two definitions. A random variable _X_ has a **lattice distribution** if there are constants _b_ and _h >_ 0 so that _P_ ( _X_ ∈ _b_ + _h_ **Z** ) = 1, where _b_ + _h_ **Z** = { _b_ + _hz_ : _z_ ∈ **Z** }. 

_Central Limit Theorems_ 

142 

The largest _h_ for which the last statement holds is called the **span** of the distribution. 

**Example 3.5.1.** If _P_ ( _X_ = 1) = _P_ ( _X_ = −1) = 1 _/_ 2, then _X_ has a lattice distribution with span 2. When _h_ is 2, one possible choice is _b_ = −1 _._ 

The next result relates the last definition to the characteristic function. To check (ii) in its statement, note that in the last example _E_ ( _e[itX]_ ) = cos _t_ has | cos( _t_ )| = 1 when _t_ = _nπ_ . 

**Theorem 3.5.1.** _Let ϕ_ ( _t_ ) = _Ee[itX] . There are only three possibilities._ 

- _(i)_ | _ϕ_ ( _t_ )| _<_ 1 _for all t_ ̸= 0 _._ 

_(ii) There is a λ >_ 0 _so that_ | _ϕ_ ( _λ_ )| = 1 _and_ | _ϕ_ ( _t_ )| _<_ 1 _for_ 0 _< t < λ. In this case, X has a lattice distribution with span_ 2 _π/λ._ 

_(iii)_ | _ϕ_ ( _t_ )| = 1 _for all t. In this case, X_ = _b a.s. for some b._ 

_Proof._ We begin with (ii). It suffices to show that | _ϕ_ ( _t_ )| = 1 if and only if _P_ ( _X_ ∈ _b_ + (2 _π/t_ ) **Z** ) = 1 for some _b_ . First, if _P_ ( _X_ ∈ _b_ + (2 _π/t_ ) **Z** ) = 1, then 

**==> picture [253 x 25] intentionally omitted <==**

Conversely, if | _ϕ_ ( _t_ )| = 1, then there is equality in the inequality | _Ee[itX]_ | ≤ _E_ | _e[itX]_ |, so by Exercise 1.6.1 the distribution of _e[itX]_ must be concentrated at some point _e[itb]_ , and _P_ ( _X_ ∈ _b_ + (2 _π/t_ ) **Z** ) = 1 _._ 

To prove trichotomy now, we suppose that (i) and (ii) do not hold, that is, there is a sequence _tn_ ↓ 0 so that | _ϕ_ ( _tn_ )| = 1. The first paragraph shows that there is a _bn_ so that _P_ ( _X_ ∈ _bn_ + (2 _π/tn_ ) **Z** ) = 1. Without loss of generality, we can pick _bn_ ∈ (− _π/tn_ , _π/tn_ ]. As _n_ →∞, _P_ ( _X_ ∈ _/_ (− _π/tn, π/tn_ ]) → 0, so it follows that _P_ ( _X_ = _bn_ ) → 1. This is only possible if _bn_ = _b_ for _n_ ≥ _N_ , and _P_ ( _X_ = _b_ ) = 1 _._ ■ 

We call the three cases in Theorem 3.5.1 (i) **nonlattice** , (ii) **lattice** , and (iii) **degenerate** . The reader should notice that this means that lattice random variables are by definition nondegenerate. Before we turn to the main business of this section, we would like to introduce one more special case. If _X_ is a lattice distribution and we can take _b_ = 0, i.e., _P_ ( _X_ ∈ _h_ **Z** ) = 1, then _X_ is said to be **arithmetic** . In this case, if _λ_ = 2 _π/h_ then _ϕ_ ( _λ_ ) = 1 and _ϕ_ is periodic: _ϕ_ ( _t_ + _λ_ ) = _ϕ_ ( _t_ ) _._ 

Our first local limit theorem is for the lattice case. Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _EXi_ = 0, _EXi_[2][=] _[ σ]_[ 2][∈][(0] _[,]_[ ∞][), and having a common lattice distribution with span] _h_ . If _Sn_ = _X_ 1 + · · · + _Xn_ and _P_ ( _Xi_ ∈ _b_ + _h_ **Z** ) = 1 then _P_ ( _Sn_ ∈ _nb_ + _h_ **Z** ) = 1. We put 

**==> picture [287 x 12] intentionally omitted <==**

and 

**==> picture [240 x 13] intentionally omitted <==**

_3.5 Local Limit Theorems_ 

143 

**Theorem 3.5.2.** _Under the hypotheses above, as n_ →∞ 

**==> picture [128 x 29] intentionally omitted <==**

**Remark.** To explain the statement, note that if we followed the approach in Example 3.4.3, then we would conclude that for _x_ ∈ _Ln_ , 

**==> picture [172 x 30] intentionally omitted <==**

_Proof._ Let _Y_ be a random variable with _P_ ( _Y_ ∈ _a_ + _θ_ **Z** ) = 1 and _ψ_ ( _t_ ) = _E_ exp( _itY_ ). It follows from part (iii) of Exercise 3.3.2 that 

**==> picture [167 x 29] intentionally omitted <==**

Using this formula with _θ_ = _h/_[√] _n_ , _ψ_ ( _t_ ) = _E_ exp( _itSn/_ ~~[√]~~ _n_ ) = _ϕ[n]_ ( _t/_ ~~[√]~~ _n_ ), and then multiplying each side by 1 _/θ_ gives 

**==> picture [192 x 31] intentionally omitted <==**

Using the inversion formula, Theorem 3.3.5, for _n_ ( _x_ ), which has ch.f. exp(− _σ_[2] _t_[2] _/_ 2), gives 

**==> picture [161 x 26] intentionally omitted <==**

Subtracting the last two equations gives (recall _π >_ 1, | _e_[−] _[itx]_ | ≤ 1) 

**==> picture [275 x 65] intentionally omitted <==**

The right-hand side is independent of _x_ , so to prove Theorem 3.5.2 it suffices to show that it approaches 0. The second integral clearly → 0. To estimate the first integral, we observe that _ϕ[n]_ ( _t/_ ~~[√]~~ _n_ ) → exp(− _σ_[2] _t_[2] _/_ 2), so the integrand goes to 0 and it is now just a question of “applying the dominated convergence theorem.” 

To do this, we will divide the integral into three pieces. The bounded convergence theorem implies that for any _A <_ ∞ the integral over (− _A, A_ ) approaches 0. To estimate the integral over (− _A, A_ ) _[c]_ , we observe that since _EXi_ = 0 and _EXi_[2][=] _[ σ]_[ 2][,] formula (3.3.3) and the triangle inequality imply that 

**==> picture [236 x 25] intentionally omitted <==**

The last expected value → 0 as _u_ → 0. This means we can pick _δ >_ 0 so that if | _u_ | _< δ_ , it is ≤ _σ_[2] _/_ 2 and hence 

**==> picture [284 x 13] intentionally omitted <==**

_Central Limit Theorems_ 

144 

since 1 − _x_ ≤ _e_[−] _[x]_ . Applying the last result to _u_ = _t/_ ~~[√]~~ _n_ , we see that for _t_ ≤ _δ_ ~~[√]~~ _n_ 

(∗) | _ϕ_ ( _t/_[√] _n_ ) _[n]_ | ≤ exp(− _σ_[2] _t_[2] _/_ 4) 

So the integral over (− _δ_ ~~[√]~~ _n, δ_ ~~[√]~~ _n_ ) − (− _A, A_ ) is smaller than 

**==> picture [109 x 28] intentionally omitted <==**

which is small if _A_ is large. 

To estimate the rest of the integral we observe that since _X_ has span _h_ , Theorem 3.5.1 implies | _ϕ_ ( _u_ )| ̸= 1 for _u_ ∈ [ _δ, π/h_ ]. _ϕ_ is continuous, so there is an _η <_ 1 so that | _ϕ_ ( _u_ )| ≤ _η <_ 1 for | _u_ | ∈ [ _δ, π/h_ ]. Letting _u_ = _t/_ ~~[√]~~ _n_ again, we see that the integral over [− _π_[√] _n/ h, π_[√] _n/ h_ ] − (− _δ_[√] _n, δ_ ~~[√]~~ _n_ ) is smaller than 

**==> picture [144 x 31] intentionally omitted <==**

which → 0 as _n_ →∞. This completes the proof. ■ 

We turn now to the nonlattice case. Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _EXi_ = 0, _EX_[2][∈][(0] _[,]_[ ∞][),][and][having][a][common][characteristic][function] _[ϕ]_[(] _[t]_[)][that] _i_[=] _[ σ]_[ 2] has | _ϕ_ ( _t_ )| _<_ 1 for all _t_ ̸= 0. Let _Sn_ = _X_ 1 + · · · + _Xn_ and _n_ ( _x_ ) = (2 _πσ_[2] )[−][1] _[/]_[2] exp(− _x_[2] _/_ 2 _σ_[2] ) _._ 

**Theorem 3.5.3.** _Under the hypotheses above, if xn/_[√] _n_ → _x and a < b,_ 

**==> picture [197 x 12] intentionally omitted <==**

**Remark.** The proof of this result has to be a little devious because the assumption above does not give us much control over the behavior of _ϕ_ . For a bad example, let _q_ 1 _, q_ 2 _, . . ._ be an enumeration of the positive rationals that has _qn_ ≤ _n_ . Suppose 

**==> picture [167 x 13] intentionally omitted <==**

In this case _EX_ = 0, _EX_[2] _<_ ∞, and the distribution is nonlattice. However, the characteristic function has lim sup _t_ →∞ | _ϕ_ ( _t_ )| = 1 _._ 

_Proof._ To tame bad ch.f.’s, we use a trick. Let _δ >_ 0 

**==> picture [105 x 26] intentionally omitted <==**

be the density of the Polya’s distribution and let _hθ_ ( _x_ ) = _e[iθx] h_ 0( _x_ ). If we introduce the Fourier transform 

**==> picture [97 x 25] intentionally omitted <==**

145 

_3.5 Local Limit Theorems_ 

then it follows from Example 3.3.8 that 

**==> picture [143 x 34] intentionally omitted <==**

and it is easy to see that _h_[ˆ] _θ_ ( _u_ ) = _h_[ˆ] 0( _u_ + _θ_ ). We will show that for any _θ_ 

## (a) 

**==> picture [168 x 25] intentionally omitted <==**

Before proving (a), we will show it implies Theorem 3.5.3. Let 

**==> picture [244 x 12] intentionally omitted <==**

where | _A_ | = the Lebesgue measure of _A_ . Let 

**==> picture [268 x 26] intentionally omitted <==**

Finally, define probability measures by 

**==> picture [280 x 26] intentionally omitted <==**

Taking _θ_ = 0 in (a) we see _αn_ → _α_ and so (a) implies 

## (b) 

**==> picture [132 x 26] intentionally omitted <==**

Since this holds for all _θ_ , it follows from Theorem 3.3.6 that _νn_ ⇒ _ν_ . Now if | _a_ | _,_ | _b_ | _<_ 2 _π/δ_ , then the function 

**==> picture [104 x 26] intentionally omitted <==**

is bounded and continuous a.s. with respect to _ν_ so it follows from Theorem 3.2.4 that 

**==> picture [136 x 25] intentionally omitted <==**

Since _αn_ → _α_ , this implies 

**==> picture [196 x 12] intentionally omitted <==**

which is the conclusion of Theorem 3.5.3. 

Turning now to the proof of (a), the inversion formula, Theorem 3.3.5, implies 

**==> picture [130 x 26] intentionally omitted <==**

Recalling the definition of _hθ_ , using the last result, and changing variables _u_ = _v_ + _θ_ , we have 

**==> picture [202 x 57] intentionally omitted <==**

146 

_Central Limit Theorems_ 

since _h_[ˆ] _θ_ ( _v_ ) = _h_[ˆ] 0( _v_ + _θ_ ). Letting _Fn_ be the distribution of _Sn_ − _xn_ and integrating gives 

**==> picture [213 x 56] intentionally omitted <==**

by Fubini’s theorem. (Recall that _h_[ˆ] _θ_ ( _u_ ) has compact support and _Fn_ is a distribution function.) Using (e) of Theorem 3.3.1, we see that the last expression 

**==> picture [134 x 26] intentionally omitted <==**

To take the limit as _n_ →∞ of this integral, let [− _M, M_ ] be an interval with ˆ _hθ_ ( _u_ ) = 0 for _u_ ∈ _/_ [− _M, M_ ]. By (∗) above, we can pick _δ_ so that for | _u_ | _< δ_ 

(c) 

**==> picture [106 x 13] intentionally omitted <==**

Let _I_ = [− _δ, δ_ ] and _J_ = [− _M, M_ ] − _I_ . Since | _ϕ_ ( _u_ )| _<_ 1 for _u_ ̸= 0 and _ϕ_ is continuous, there is a constant _η <_ 1 so that | _ϕ_ ( _u_ )| ≤ _η <_ 1 for _u_ ∈ _J_ . Since | _h_[ˆ] _θ_ ( _u_ )| ≤ 1, this implies that 

**==> picture [223 x 28] intentionally omitted <==**

as _n_ →∞. For the integral over _I_ , change variables _u_ = _t/_ ~~[√]~~ _n_ to get 

**==> picture [184 x 31] intentionally omitted <==**

The central limit theorem implies _ϕ_ (− _t/_ ~~[√]~~ _n_ ) _[n]_ → exp(− _σ_[2] _t_[2] _/_ 2). Using (c) now and the dominated convergence theorem gives (recall _xn/_[√] _n_ → _x_ ) 

**==> picture [284 x 59] intentionally omitted <==**

by the inversion formula, Theorem 3.3.5, and the definition of _h_[ˆ] _θ_ (0). This proves (a) and completes the proof of Theorem 3.5.3. ■ 

## **3.6 Poisson Convergence** 

## **3.6.1** _**The Basic Limit Theorem**_ 

Our first result is sometimes facetiously called the “weak law of small numbers” or the “law of rare events.” These names derive from the fact that the Poisson appears as the limit of a sum of indicators of events that have small probabilities. 

_3.6 Poisson Convergence_ 

147 

**Theorem 3.6.1.** _For each n, let Xn,m,_ 1 ≤ _m_ ≤ _n be independent random variables with P_ ( _Xn,m_ = 1) = _pn,m, P_ ( _Xn,m_ = 0) = 1 − _pn,m. Suppose_ 

_(i)_[�] _[n] m_ =1 _[p][n,m]_[→] _[λ]_[ ∈][(0] _[,]_[ ∞][)] _[,][ and] (ii)_ max1≤ _m_ ≤ _n pn,m_ → 0 _._ 

_If Sn_ = _Xn,_ 1 + · · · + _Xn,n then Sn_ ⇒ _Z where Z is Poisson_ ( _λ_ ) _._ 

Here Poisson( _λ_ ) is shorthand for Poisson distribution with mean _λ_ , that is, 

**==> picture [101 x 13] intentionally omitted <==**

Note that in the spirit of the Lindeberg-Feller theorem, no single term contributes very much to the sum. In contrast to that theorem, the contributions, when positive, are not small. 

_First proof._ Let _ϕn,m_ ( _t_ ) = _E_ (exp( _itXn,m_ )) = (1 − _pn,m_ ) + _pn,me[it]_ and let _Sn_ = _Xn,_ 1 + · · · + _Xn,n_ . Then 

**==> picture [167 x 31] intentionally omitted <==**

Let 0 ≤ _p_ ≤ 1. | exp( _p_ ( _e[it]_ − 1))| = exp( _p_ Re ( _e[it]_ − 1)) ≤ 1 and |1 + _p_ ( _e[it]_ − 1)| ≤ 1 since it is on the line segment connecting 1 to _e[it]_ . Using Lemma 3.4.3 with _θ_ = 1 and then Lemma 3.4.4, which is valid when max _m pn,m_ ≤ 1 _/_ 2 since | _e[it]_ − 1| ≤ 2, 

**==> picture [238 x 114] intentionally omitted <==**

Using | _e[it]_ − 1| ≤ 2 again, it follows that the last expression 

**==> picture [144 x 32] intentionally omitted <==**

by assumptions (i) and (ii). The last conclusion and[�] _[n] m_ =1 _[p][n,m]_[→] _[λ]_[ imply] 

**==> picture [138 x 12] intentionally omitted <==**

To complete the proof now, we consult Example 3.3.2 for the ch.f. of the Poisson distribution and apply Theorem 3.3.6. ■ 

We will now consider some concrete situations in which Theorem 3.6.1 can be applied. In each case we are considering a situation in which _pn,m_ = _c/n_ , so we approximate the distribution of the sum by a Poisson with mean _c_ . 

_Central Limit Theorems_ 

148 

**Example 3.6.1.** In a calculus class with 400 students, the number of students who have their birthday on the day of the final exam has approximately a Poisson distribution with mean 400 _/_ 365 = 1 _._ 096. This means that the probability no one was born on that date is about _e_[−][1] _[.]_[096] = 0 _._ 334. Similar reasoning shows that the number of babies born on a given day or the number of people who arrive at a bank between 1:15 and 1:30 should have a Poisson distribution. 

**Example 3.6.2.** Suppose we roll two dice 36 times. The probability of “double ones” (one on each die) is 1 _/_ 36, so the number of times this occurs should have approximately a Poisson distribution with mean 1. Comparing the Poisson approximation with exact probabilities shows that the agreement is good even though the number of trials is small. 

|is small.|||||
|---|---|---|---|---|
|_k_|0|1|2|3|
|Poisson|0.3678|0.3678|0.1839|0.0613|
|exact|0.3627|0.3730|0.1865|0.0604|



After we give the second proof of Theorem 3.6.1, we will discuss rates of convergence. Those results will show that for large _n_ the largest discrepancy occurs for _k_ = 1 and is about 1 _/_ 2 _en_ ( = 0 _._ 0051 in this case). 

**Example 3.6.3.** Let _ξn,_ 1 _, . . . , ξn,n_ be independent and uniformly distributed over [− _n, n_ ]. Let _Xn,m_ = 1 if _ξn,m_ ∈ ( _a, b_ ), = 0 otherwise. _Sn_ is the number of points that land in ( _a, b_ ). _pn,m_ = ( _b_ − _a_ ) _/_ 2 _n_ so[�] _m[p][n,m]_[=][ (] _[b]_[ −] _[a]_[)] _[/]_[2.][This][shows][that] (i) and (ii) in Theorem 3.6.1 hold, and we conclude that _Sn_ ⇒ _Z_ , a Poisson r.v. with mean ( _b_ − _a_ ) _/_ 2. A two-dimensional version of the last theorem might explain why the statistics of flying bomb hits in the South of London during World War II fit a Poisson distribution. As Feller, Vol. I (1968), pp. 160–161 reports, the area was divided into 576 areas of 1/4 square kilometers each. The total number of hits was 537 for an average of 0.9323 per cell. The following table compares _Nk_ the number of cells with _k_ hits with the predictions of the Poisson approximation. 

|_k_|0|1|2|3|4|≥5|
|---|---|---|---|---|---|---|
|_Nk_|229|211|93|35|7|1|
|Poisson|226.74|211.39|98.54|30.62|7.14|1.57|



For other observations fitting a Poisson distribution, see Feller, Vol. I (1968), Section VI.7. 

Our second proof of Theorem 3.6.1 requires a little more work but provides information about the rate of convergence. We begin by defining the **total variation distance** between two measures on a countable set _S._ 

**==> picture [234 x 29] intentionally omitted <==**

_3.6 Poisson Convergence_ 

149 

The first equality is a definition. To prove the second, note that for any _A_ 

**==> picture [322 x 24] intentionally omitted <==**

and there is equality when _A_ = { _z_ : _µ_ ( _z_ ) ≥ _ν_ ( _z_ )} _._ 

**Exercise 3.6.1.** Show that (i) _d_ ( _µ, ν_ ) = ∥ _µ_ − _ν_ ∥ defines a metric on probability measures on **Z** and (ii) ∥ _µn_ − _µ_ ∥→ 0 if and only if _µn_ ( _x_ ) → _µ_ ( _x_ ) for each _x_ ∈ **Z** , which by Exercise 3.2.11 is equivalent to _µn_ ⇒ _µ._ 

**Exercise 3.6.2.** Show that ∥ _µ_ − _ν_ ∥≤ 2 _δ_ if and only if there are random variables _X_ and _Y_ with distributions _µ_ and _ν_ so that _P_ ( _X_ ̸= _Y_ ) ≤ _δ._ 

The next three lemmas are the keys to our second proof. 

**Lemma 3.6.2.** _If µ_ 1 × _µ_ 2 _denotes the product measure on_ **Z** × **Z** _that has_ ( _µ_ 1 × _µ_ 2)( _x, y_ ) = _µ_ 1( _x_ ) _µ_ 2( _y_ ) _, then_ 

**==> picture [214 x 10] intentionally omitted <==**

_Proof._ 2∥ _µ_ 1 × _µ_ 2 − _ν_ 1 × _ν_ 2∥=[�] _x,y_[|] _[µ]_[1][(] _[x]_[)] _[µ]_[2][(] _[y]_[)][ −] _[ν]_[1][(] _[x]_[)] _[ν]_[2][(] _[y]_[)][|] 

**==> picture [293 x 80] intentionally omitted <==**

which gives the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

**Lemma 3.6.3.** _If µ_ 1 ∗ _µ_ 2 _denotes the convolution of µ_ 1 _and µ_ 2 _, that is,_ 

**==> picture [150 x 25] intentionally omitted <==**

_then_ ∥ _µ_ 1 ∗ _µ_ 2 − _ν_ 1 ∗ _ν_ 2∥≤∥ _µ_ 1 × _µ_ 2 − _ν_ 1 × _ν_ 2∥ 

**==> picture [352 x 75] intentionally omitted <==**

which gives the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

150 

_Central Limit Theorems_ 

**Lemma 3.6.4.** _Let µ be the measure with µ_ (1) = _p and µ_ (0) = 1 − _p. Let ν be a Poisson distribution with mean p. Then_ ∥ _µ_ − _ν_ ∥≤ _p_[2] _._ 

**==> picture [291 x 32] intentionally omitted <==**

Since 1 − _x_ ≤ _e_[−] _[x]_ ≤ 1 for _x_ ≥ 0, the above 

**==> picture [217 x 31] intentionally omitted <==**

which gives the desired result. 

**==> picture [8 x 8] intentionally omitted <==**

_Second proof of Theorem 3.6.1._ Let _µn,m_ be the distribution of _Xn,m_ . Let _µn_ be the distribution of _Sn_ . Let _νn,m_ , _νn_ , and _ν_ be Poisson distributions with means _pn,m_ , _λn_ =[�] _m_ ≤ _n[p][n,m]_[, and] _[ λ]_[, respectively. Since] _[ µ][n]_[=] _[ µ][n,]_[1][ ∗· · · ∗] _[µ][n,n]_[ and] _[ ν][n]_[=] _νn,_ 1 ∗· · · ∗ _νn,n_ , Lemmas 3.6.3, 3.6.2, and 3.6.4 imply 

**==> picture [280 x 32] intentionally omitted <==**

Using the definition of total variation distance now gives 

**==> picture [142 x 31] intentionally omitted <==**

Assumptions (i) and (ii) imply that the right-hand side → 0. Since _νn_ ⇒ _ν_ as _n_ →∞, the result follows. ■ 

**Remark.** The proof above is due to Hodges and Le Cam (1960). By different methods, C. Stein (1987) (see (43) on p. 89) has proved 

**==> picture [185 x 31] intentionally omitted <==**

**Rates of convergence.** When _pn,m_ = 1 _/n_ , (3.6.1) becomes 

**==> picture [122 x 18] intentionally omitted <==**

To assess the quality of this bound, we will compare the Poisson and binomial probabilities for _k_ successes. 

**==> picture [103 x 9] intentionally omitted <==**

**==> picture [264 x 67] intentionally omitted <==**

151 

_3.6 Poisson Convergence_ 

Since (1 − _x_ ) ≤ _e_[−] _[x]_ , we have _µn_ (0) − _νn_ (0) ≤ 0. Expanding 

**==> picture [146 x 26] intentionally omitted <==**

gives 

**==> picture [312 x 27] intentionally omitted <==**

So 

**==> picture [310 x 34] intentionally omitted <==**

and it follows that 

**==> picture [120 x 33] intentionally omitted <==**

For _k_ ≥ 3, using (1 − 2 _/n_ ) ≤ (1 − 1 _/n_ )[2] and (1 − _x_ ) ≤ _e_[−] _[x]_ shows _µn_ ( _k_ ) − _νn_ ( _k_ ) ≤ 0, so 

**==> picture [134 x 18] intentionally omitted <==**

There is a large literature on Poisson approximations for dependent events. Here we consider 

## **3.6.2** _**Two Examples with Dependence**_ 

**Example 3.6.4. Matching.** Let _π_ be a random permutation of {1 _,_ 2 _, . . . , n_ }, let _Xn,m_ = 1 if _m_ is a fixed point (0 otherwise), and let _Sn_ = _Xn,_ 1 + · · · + _Xn,n_ be the number of fixed points. We want to compute _P_ ( _Sn_ = 0). (For a more exciting story, consider men checking hats or wives swapping husbands.) Let _An,m_ = { _Xn,m_ = 1}. The inclusion-exclusion formula implies 

**==> picture [266 x 92] intentionally omitted <==**

since the number of permutations with _k_ specified fixed points is ( _n_ − _k_ )! Canceling some factorials gives 

**==> picture [259 x 32] intentionally omitted <==**

152 

_Central Limit Theorems_ 

Recognizing the second sum as the first _n_ + 1 terms in the expansion of _e_[−][1] gives 

**==> picture [333 x 75] intentionally omitted <==**

a much better rate of convergence than 1 _/n_ . To compute the other probabilities, we observe that by considering the locations of the fixed points 

**==> picture [247 x 57] intentionally omitted <==**

**Example 3.6.5. Occupancy problem.** Suppose that _r_ balls are placed at random into _n_ boxes. It follows from the Poisson approximation to the binomial that if _n_ →∞ and _r/n_ → _c_ , then the number of balls in a given box will approach a Poisson distribution with mean _c_ . The last observation should explain why the fraction of empty boxes approached _e_[−] _[c]_ in Example 2.2.5. Here we will show: 

**Theorem 3.6.5.** _If ne_[−] _[r/n]_ → _λ_ ∈ [0 _,_ ∞) _the number of empty boxes approaches a Poisson distribution with mean λ._ 

_Proof._ To see where the answer comes from, notice that in the Poisson approximation the probability that a given box is empty is _e_[−] _[r/n]_ ≈ _λ/n_ , so if the occupancy of the various boxes were independent, the result would follow from Theorem 3.6.1. To prove the result, we begin by observing 

**==> picture [208 x 28] intentionally omitted <==**

If we let _pm_ ( _r, n_ ) = the probability exactly _m_ boxes are empty when _r_ balls are put in _n_ boxes, then _P_ ( no empty box ) = 1 − _P_ (at least one empty box). So by inclusion-exclusion 

(a) 

**==> picture [158 x 32] intentionally omitted <==**

By considering the locations of the empty boxes 

(b) 

**==> picture [178 x 28] intentionally omitted <==**

To evaluate the limit of _pm_ ( _r, n_ ) we begin by showing that if _ne_[−] _[r/n]_ → _λ_ then 

(c) 

**==> picture [119 x 27] intentionally omitted <==**

153 

_3.6 Poisson Convergence_ 

One half of this is easy. Since (1 − _x_ ) ≤ _e_[−] _[x]_ and _ne_[−] _[r/n]_ → _λ_ 

## (d) 

**==> picture [176 x 28] intentionally omitted <==**

_n_ For the other direction, observe � _m_ � ≥ ( _n_ − _m_ ) _[m] /m_ ! so 

**==> picture [172 x 27] intentionally omitted <==**

Now (1 − _m/n_ ) _[m]_ → 1 as _n_ →∞ and 1 _/m_ ! is a constant. To deal with the rest, we note that if 0 ≤ _t_ ≤ 1 _/_ 2 then 

**==> picture [152 x 13] intentionally omitted <==**

**==> picture [201 x 26] intentionally omitted <==**

so we have 

**==> picture [222 x 22] intentionally omitted <==**

Our assumption _ne_[−] _[r/n]_ → _λ_ means 

**==> picture [126 x 11] intentionally omitted <==**

so _r_ ( _m/n_ )[2] → 0. Multiplying the last display by _m/n_ and rearranging gives _m_ log _n_ − _rm/n_ → _m_ log _λ_ . Combining the last two results shows 

**==> picture [116 x 22] intentionally omitted <==**

and (c) follows. From (a), (c), and the dominated convergence theorem (using (d) to get the domination), we get 

**==> picture [246 x 16] intentionally omitted <==**

For fixed _m_ , ( _n_ − _m_ ) _e_[−] _[r/]_[(] _[n]_[−] _[m]_[)] → _λ_ , so it follows from (e) that _p_ 0( _r, n_ − _m_ ) → _e_[−] _[λ]_ . Combining this with (b) and (c) completes the proof. ■ 

**Example 3.6.6. Coupon collector’s problem.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. uniform on {1 _,_ 2 _, . . . , n_ } and _Tn_ = inf{ _m_ : { _X_ 1 _, . . . Xm_ } = {1 _,_ 2 _, . . . , n_ }}. Since _Tn_ ≤ _m_ if and only if _m_ balls fill up all _n_ boxes, it follows from Theorem 3.6.5 that 

**==> picture [162 x 11] intentionally omitted <==**

_Proof._ If _r_ = _n_ log _n_ + _nx_ then _ne_[−] _[r/n]_ → _e_[−] _[x]_ . ■ 

Note that _Tn_ is the sum of _n_ independent random variables (see Example 2.2.3), but _Tn_ does not converge to the normal distribution. The problem is that the last few terms in the sum are of order _n_ , so the hypotheses of the Lindeberg-Feller theorem 

154 

_Central Limit Theorems_ 

For a concrete instance of the previous result consider: What is the probability that in a village of 2190 (= 6 · 365) people all birthdays are represented? Do you think the answer is much different for 1825 (= 5 · 365) people? 

_Solution._ Here _n_ = 365, so 365 log 365 = 2153, and 

**==> picture [230 x 11] intentionally omitted <==**

**==> picture [199 x 13] intentionally omitted <==**

**==> picture [260 x 31] intentionally omitted <==**

As we observed in Example 2.2.3, if we let 

**==> picture [152 x 12] intentionally omitted <==**

then _τ_ 1 _[n]_[=][ 1][and][for][2][ ≤] _[k]_[≤] _[n]_[,] _[τ] k[ n]_[−] _[τ] k[ n]_ −1[are][independent][and][have][a][geometric] distribution with parameter 1 − ( _k_ − 1) _/n_ . 

**Exercise 3.6.3.** Suppose _k/n_[1] _[/]_[2] → _λ_ ∈ [0 _,_ ∞) and show that _τk[n]_[−] _[k]_[⇒] Poisson( _λ_[2] _/_ 2) _._ Hint: This is easy if you use Theorem 3.6.6 below. 

**Exercise 3.6.4.** Let _µn,k_ = _Eτk[n]_[and] _[ σ] n,k_[ 2][=][var (] _[τ][ n] k_[). Suppose] _[ k/n]_[ →] _[a]_[∈][(0] _[,]_[ 1),] and use the Lindeberg-Feller theorem to show ( _τk[n]_[−] _[µ][n,k]_[)] _[/]_[√] _n_ ⇒ _σχ._ 

The last result is true when _k/n_[1] _[/]_[2] →∞ and _n_ − _k_ →∞; see Baum and Billingsley (1966). Results for _k_ = _n_ − _j_ can be obtained from Theorem 3.6.5, so we have examined all the possibilities. 

## **3.6.3** _**Poisson Processes**_ 

Theorem 3.6.1 generalizes trivially to give the following result. 

**Theorem 3.6.6.** _Let Xn,m,_ 1 ≤ _m_ ≤ _n be independent nonnegative integer valued random variables with P_ ( _Xn,m_ = 1) = _pn,m, P_ ( _Xn,m_ ≥ 2) = _ϵn,m._ 

_(i)_[�] _[n] m_ =1 _[p][n,m]_[→] _[λ]_[ ∈][(0] _[,]_[ ∞][)] _[,]_ 

_(ii)_ max1≤ _m_ ≤ _n pn,m_ → 0 _, and_ 

_(iii)_[�] _[n] m_ =1 _[ϵ][n,m]_[→][0] _[.] If Sn_ = _Xn,_ 1 + · · · + _Xn,n then Sn_ ⇒ _Z where Z is Poisson_ ( _λ_ ) _._ 

_Proof._ Let _Xn,m_[′][=][ 1][if] _[X][n,m]_[=][ 1,][and][0][otherwise.][Let] _[S] n_[′][=] _[ X] n,_[′] 1[+ · · · +] _[ X] n,n_[′][.] (i)–(ii) and Theorem 3.6.1 imply _Sn_[′][⇒] _[Z]_[, (iii) tells us] _[P]_[(] _[S][n]_[̸=] _[ S] n_[′][)][ →][0, and the] result follows from the converging together lemma, Exercise 3.2.13. ■ 

155 

_3.6 Poisson Convergence_ 

The next result, which uses Theorem 3.6.6, explains why the Poisson distribution comes up so frequently in applications. Let _N_ ( _s, t_ ) be the number of arrivals at a bank or an ice cream parlor in the time interval ( _s, t_ ]. Suppose 

(i) the numbers of arrivals in disjoint intervals are independent, 

(ii) the distribution of _N_ ( _s, t_ ) only depends on _t_ − _s,_ 

(iii) _P_ ( _N_ (0 _, h_ ) = 1) = _λh_ + _o_ ( _h_ ), and 

(iv) _P_ ( _N_ (0 _, h_ ) ≥ 2) = _o_ ( _h_ ) _._ 

Here, the two _o_ ( _h_ ) stand for functions _g_ 1( _h_ ) and _g_ 2( _h_ ) with _gi_ ( _h_ ) _/h_ → 0 as _h_ → 0 _._ 

**Theorem 3.6.7.** _If (i)–(iv) hold, then N_ (0 _, t_ ) _has a Poisson distribution with mean λt._ 

_Proof._ Let _Xn,m_ = _N_ (( _m_ − 1) _t/n, mt/n_ ) for 1 ≤ _m_ ≤ _n_ and apply Theorem 3.6.6. ■ 

A family of random variables _Nt_ , _t_ ≥ 0 satisfying 

(i) if 0 = _t_ 0 _< t_ 1 _<_ · · · _< tn_ , _N_ ( _tk_ ) − _N_ ( _tk_ −1), 1 ≤ _k_ ≤ _n_ are independent, (ii) _N_ ( _t_ ) − _N_ ( _s_ ) is Poisson( _λ_ ( _t_ − _s_ )) _,_ 

is called a **Poisson process with rate** _λ_ . To understand how _Nt_ behaves, it is useful to have another method to construct it. Let _ξ_ 1, _ξ_ 2 _, . . ._ be independent random variables with _P_ ( _ξi > t_ ) = _e_[−] _[λt]_ for _t_ ≥ 0. Let _Tn_ = _ξ_ 1 + · · · + _ξn_ and _Nt_ = sup{ _n_ : _Tn_ ≤ _t_ } where _T_ 0 = 0. In the language of renewal theory (see Theorem 2.4.6), _Tn_ is the time of the nth arrival and _Nt_ is the number of arrivals by time _t_ . To check that _Nt_ is a Poisson process, we begin by recalling (see Theorem 2.1.12): 

**==> picture [145 x 27] intentionally omitted <==**

that is, the distribution of _Tn_ has a density given by the right-hand side. Now 

**==> picture [140 x 12] intentionally omitted <==**

and for _n_ ≥ 1 

**==> picture [305 x 61] intentionally omitted <==**

The last two formulas show that _Nt_ has a Poisson distribution with mean _λt_ . To check that the number of arrivals in disjoint intervals is independent, we observe 

**==> picture [252 x 10] intentionally omitted <==**

156 

_Central Limit Theorems_ 

To compute the numerator, we observe 

**==> picture [284 x 61] intentionally omitted <==**

The denominator is _P_ ( _Nt_ = _n_ ) = _e_[−] _[λt]_ ( _λt_ ) _[n] /n_ !, so 

**==> picture [199 x 13] intentionally omitted <==**

or, rewriting things, _P_ ( _Tn_ +1 − _t_ ≥ _s_ | _Nt_ = _n_ ) = _e_[−] _[λs]_ . Let _T_ 1[′][=] _[ T][N]_[(] _[t]_[)][+][1][ −] _[t]_[,][and] _Tk_[′][=] _[ T][N]_[(] _[t]_[)][+] _[k]_[ −] _[T][N]_[(] _[t]_[)][+] _[k]_[−][1][for] _[k]_[≥][2.][The][last][computation][shows][that] _[T]_[ ′] 1[is][inde-] pendent of _Nt_ . If we observe that 

**==> picture [251 x 54] intentionally omitted <==**

then it follows that 

(a) _T_ 1[′] _[, T]_[ ′] 2 _[, . . .]_[ are i.i.d. and independent of] _[ N][t][.]_ 

The last observation shows that the arrivals after time _t_ are independent of _Nt_ and have the same distribution as the original sequence. From this it follows easily that 

(b) If 0 = _t_ 0 _< t_ 1 _. . . < tn_ then _N_ ( _ti_ ) − _N_ ( _ti_ −1), _i_ = 1 _, . . . , n_ are independent. 

To see this, observe that the vector ( _N_ ( _t_ 2) − _N_ ( _t_ 1) _, . . . , N_ ( _tn_ ) − _N_ ( _tn_ −1)) is _σ_ ( _Tk_[′] _[, k]_[≥][1) measurable and hence is independent of] _[ N]_[(] _[t]_[1][). Then use induction to] conclude 

**==> picture [342 x 31] intentionally omitted <==**

**Remark.** The key to the proof of (a) is the lack of memory property of the exponential distribution: 

(∗) _P_ ( _T > t_ + _s_ | _T > t_ ) = _P_ ( _T > s_ ) 

which implies that the location of the first arrival after _t_ is independent of what occurred before time _t_ and has an exponential distribution. 

**Exercise 3.6.5.** Show that if _P_ ( _T >_ 0) = 1 and (∗) holds, then there is a _λ >_ 0 so that _P_ ( _T > t_ ) = _e_[−] _[λt]_ for _t_ ≥ 0. Hint: First show that this holds for _t_ = _m_ 2[−] _[n] ._ 

**Exercise 3.6.6.** Show that (iii) and (iv) in Theorem 3.6.7 can be replaced by 

(v) If _Ns_ − = lim _r_ ↑ _s Nr_ then _P_ ( _Ns_ − _Ns_ − ≥ 2 for some _s_ ) = 0 _._ 

157 

_3.6 Poisson Convergence_ 

That is, if (i), (ii), and (v) hold, then there is a _λ_ ≥ 0 so that _N_ (0 _, t_ ) has a Poisson distribution with mean _λt_ . Prove this by showing: (a) If _u_ ( _s_ ) = _P_ ( _Ns_ = 0) then (i) and (ii) imply _u_ ( _r_ ) _u_ ( _s_ ) = _u_ ( _r_ + _s_ ). It follows that _u_ ( _s_ ) = _e_[−] _[λs]_ for some _λ_ ≥ 0, so (iii) holds. (b) If _v_ ( _s_ ) = _P_ ( _Ns_ ≥ 2) and _An_ = { _Nk/n_ − _N_ ( _k_ −1) _/n_ ≥ 2 for some _k_ ≤ _n_ } then (v) implies _P_ ( _An_ ) → 0 as _n_ →∞ and (iv) holds. 

**Exercise 3.6.7.** Let _Tn_ be the time of the _n_ th arrival in a rate _λ_ Poisson process. Let _U_ 1 _, U_ 2 _, . . . , Un_ be independent uniform on (0,1) and let _Vk[n]_[be][the] _k_ th smallest number in { _U_ 1 _, . . . , Un_ }. Show that the vectors ( _V_ 1 _[n][, . . . , V] n[ n]_[)][and] ( _T_ 1 _/Tn_ +1 _, . . . , Tn/Tn_ +1) have the same distribution. 

**Spacings.** The last result can be used to study the spacings between the order statistics of i.i.d. uniforms. We use notation of Exercise 3.6.7 in the next four exercises, taking _λ_ = 1 and letting _V_ 0 _[n]_[=][ 0, and] _[ V] n[ n]_ +1[=][ 1.] 

**Exercise 3.6.8.** Smirnov (1949) _nVk[n]_[⇒] _[T][k]_[.] 

**==> picture [340 x 14] intentionally omitted <==**

**Exercise 3.6.10.** ( _n/_ log _n_ ) max1≤ _m_ ≤ _n_ +1 _Vm[n]_[−] _[V] m[ n]_ −1[→][1 in probability.] 

**==> picture [259 x 13] intentionally omitted <==**

For the rest of the section, we concentrate on the Poisson process itself. 

**Exercise 3.6.12. Thinning.** Let _N_ have a Poisson distribution with mean _λ_ and let _X_ 1 _, X_ 2 _, . . ._ be an independent i.i.d. sequence with _P_ ( _Xi_ = _j_ ) = _pj_ for _j_ = 0 _,_ 1 _, . . . , k_ . Let _Nj_ = |{ _m_ ≤ _N_ : _Xm_ = _j_ }|. Show that _N_ 0 _, N_ 1 _, . . . , Nk_ are independent and _Nj_ has a Poisson distribution with mean _λpj_ . 

In the important special case _Xi_ ∈{0 _,_ 1}, the result says that if we thin a Poisson process by flipping a coin with probability _p_ of heads to see if we keep the arrival, then the result is a Poisson process with rate _λp._ 

**Exercise 3.6.13. Poissonization and the occupancy problem.** If we put a Poisson number of balls with mean _r_ in _n_ boxes and let _Ni_ be the number of balls in box _i_ , then the last exercise implies _N_ 1 _, . . . , Nn_ are independent and have a Poisson distribution with mean _r/n_ . Use this observation to prove Theorem 3.6.5. Hint: If _r_ = _n_ log _n_ − (log _λ_ ) _n_ + _o_ ( _n_ ) and _si_ = _n_ log _n_ − (log _µi_ ) _n_ with _µ_ 2 _< λ < µ_ 1, then the normal approximation to the Poisson tells us _P_ (Poisson( _s_ 1) _< r <_ Poisson( _s_ 2)) → 1 as _n_ →∞ _._ 

**Example 3.6.7. Compound Poisson process.** At the arrival times _T_ 1 _, T_ 2 _, . . ._ of a Poisson process with rate _λ_ , groups of customers of size _ξ_ 1 _, ξ_ 2 _, . . ._ arrive at an 

158 

_Central Limit Theorems_ 

ice cream parlor. Suppose the _ξi_ are i.i.d. and independent of the _Tj_[′] _[s]_[.][This][is][a] **compound Poisson process** . The result of Exercise 3.6.12 shows that _Nt[k]_[=][the] number of groups of size _k_ to arrive in [0 _, t_ ] are independent Poisson’s with mean _pkλt._ 

**Example 3.6.8. A Poisson process on a measure space** ( _S, S, µ_ ) is a random map _m_ : _S_ →{0 _,_ 1 _, . . ._ } that for each _ω_ is a measure on _S_ and has the following property: if _A_ 1 _, . . . , An_ are disjoint sets with _µ_ ( _Ai_ ) _<_ ∞, then _m_ ( _A_ 1) _, . . . , m_ ( _An_ ) are independent and have Poisson distributions with means _µ_ ( _Ai_ ). _µ_ is called the **mean measure** of the process. Exercise 3.6.12 implies that if _µ_ ( _S_ ) _<_ ∞ we can construct _m_ by the following recipe: let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. elements of _S_ with distribution _ν_ (·) = _µ_ (·) _/µ_ ( _S_ ), let _N_ be an independent Poisson random variable with mean _µ_ ( _S_ ), and let _m_ ( _A_ ) = |{ _j_ ≤ _N_ : _Xj_ ∈ _A_ }|. To extend the construction to infinite measure spaces, e.g., _S_ = **R** _[d]_ , _S_ = Borel sets, _µ_ = Lebesgue measure, divide the space up into disjoint sets of finite measure and put independent Poisson processes on each set. 

## **3.7 Stable Laws*** 

Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. and _Sn_ = _X_ 1 + · · · + _Xn_ . Theorem 3.4.1 showed that if _EXi_ = _µ_ and var ( _Xi_ ) = _σ_[2] ∈ (0 _,_ ∞), then 

**==> picture [102 x 13] intentionally omitted <==**

In this section, we will investigate the case _EX_ 1[2][= ∞][and][give][necessary][and] sufficient conditions for the existence of constants _an_ and _bn_ so that 

**==> picture [207 x 11] intentionally omitted <==**

We begin with an example. Suppose the distribution of _Xi_ has 

**==> picture [288 x 11] intentionally omitted <==**

where 0 _< α <_ 2. If _ϕ_ ( _t_ ) = _E_ exp( _itX_ 1), then 

**==> picture [292 x 61] intentionally omitted <==**

Changing variables _tx_ = _u_ , _dx_ = _du/t_ , the last integral becomes 

**==> picture [214 x 26] intentionally omitted <==**

As _u_ → 0, 1 − cos _u_ ∼ _u_[2] _/_ 2. So (1 − cos _u_ ) _/u[α]_[+][1] ∼ _u_[−] _[α]_[+][1] _/_ 2, which is integrable, since _α <_ 2 implies − _α_ + 1 _>_ −1. If we let 

**==> picture [135 x 26] intentionally omitted <==**

159 

_3.7 Stable Laws_ 

and observe (3.7.1) implies _ϕ_ ( _t_ ) = _ϕ_ (− _t_ ), then the results above show 

**==> picture [241 x 11] intentionally omitted <==**

Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with the distribution given in (3.7.1) and let _Sn_ = _X_ 1 + · · · + _Xn_ . 

**==> picture [253 x 13] intentionally omitted <==**

As _n_ →∞, _n_ (1 − _ϕ_ ( _t/n_[1] _[/α]_ )) → _C_ | _t_ | _[α]_ , so it follows from Theorem 3.4.2 that 

**==> picture [150 x 13] intentionally omitted <==**

From part (ii) of Theorem 3.3.6, it follows that the expression on the right is the characteristic function of some _Y_ and 

**==> picture [210 x 13] intentionally omitted <==**

To prepare for our general result, we will now give another proof of (3.7.3). If 0 _< a < b_ and _an_[1] _[/α] >_ 1, then 

**==> picture [201 x 24] intentionally omitted <==**

so it follows from Theorem 3.6.1 that 

**==> picture [234 x 13] intentionally omitted <==**

where _N_ ( _a, b_ ) has a Poisson distribution with mean ( _a_[−] _[α]_ − _b_[−] _[α]_ ) _/_ 2. An easy extension of the last result shows that if _A_ ⊂ **R** − (− _δ, δ_ ) and _δn_[1] _[/α] >_ 1, then 

**==> picture [170 x 26] intentionally omitted <==**

so _Nn_ ( _A_ ) ≡|{ _m_ ≤ _n_ : _Xm/n_[1] _[/α]_ ∈ _A_ }| ⇒ _N_ ( _A_ ), where _N_ ( _A_ ) has a Poisson distribution with mean 

**==> picture [128 x 25] intentionally omitted <==**

The limiting family of random variables _N_ ( _A_ ) is called a **Poisson process on** (−∞ _,_ ∞) **with mean measure** _µ_ . (See Example 3.6.8 for more on this process.) Notice that for any _ϵ >_ 0, _µ_ ( _ϵ,_ ∞) = _ϵ_[−] _[α] /_ 2 _<_ ∞, so _N_ ( _ϵ,_ ∞) _<_ ∞. 

The last paragraph describes the limiting behavior of the random set 

**==> picture [134 x 13] intentionally omitted <==**

To describe the limit of _Sn/n_[1] _[/α]_ , we will “sum up the points.” Let _ϵ >_ 0 and 

**==> picture [143 x 13] intentionally omitted <==**

**==> picture [189 x 26] intentionally omitted <==**

_In_ ( _ϵ_ ) = the indices of the “big terms,” that is, those _> ϵn_[1] _[/α]_ in magnitude. _S_[ˆ] _n_ ( _ϵ_ ) is the sum of the big terms, and _S_[¯] _n_ ( _ϵ_ ) is the rest of the sum. The first thing we will 

160 

_Central Limit Theorems_ 

do is show that the contribution of _S_[¯] _n_ ( _ϵ_ ) is small if _ϵ_ is. Let 

**==> picture [107 x 13] intentionally omitted <==**

Symmetry implies _EX_[¯] _m_ ( _ϵ_ ) = 0, so _E_ ( _S_[¯] _n_ ( _ϵ_ )[2] ) = _nEX_[¯] 1( _ϵ_ )[2] _._ 

**==> picture [313 x 61] intentionally omitted <==**

where we have used _α <_ 2 in computing the integral and _α >_ 0 in the final inequality. From this it follows that 

**==> picture [235 x 26] intentionally omitted <==**

To compute the limit of _S_[ˆ] _n_ ( _ϵ_ ) _/n_[1] _[/α]_ , we observe that | _In_ ( _ϵ_ )| has a binomial distribution with success probability _p_ = _ϵ_[−] _[α] /n_ . Given | _In_ ( _ϵ_ )| = _m_ , _S_[ˆ] _n_ ( _ϵ_ ) _/n_[1] _[/α]_ is the sum of _m_ independent random variables with a distribution _Fn[ϵ]_[that is symmetric] about 0 and has 

**==> picture [315 x 13] intentionally omitted <==**

The last distribution is the same as that of _ϵX_ 1, so if _ϕ_ ( _t_ ) = _E_ exp( _itX_ 1), the distribution _Fn[ϵ]_[has][characteristic][function] _[ϕ]_[(] _[ϵt]_[).][Combining][the][observations][in] this paragraph gives 

**==> picture [288 x 31] intentionally omitted <==**

Writing 

**==> picture [208 x 27] intentionally omitted <==**

noting (1 − _ϵ_[−] _[α] /n_ ) _[n]_ ≤ exp(− _ϵ_[−] _[α]_ ) and using the dominated convergence theorem 

**==> picture [305 x 52] intentionally omitted <==**

To get (3.7.3) now, we use the following generalization of Lemma 3.4.7. 

**Lemma 3.7.1.** _If hn_ ( _ϵ_ ) → _g_ ( _ϵ_ ) _for each ϵ >_ 0 _and g_ ( _ϵ_ ) → _g_ (0) _as ϵ_ → 0 _, then we can pick ϵn_ → 0 _so that hn_ ( _ϵn_ ) → _g_ (0) _._ 

_Proof._ Let _Nm_ be chosen so that | _hn_ (1 _/m_ ) − _g_ (1 _/m_ )| ≤ 1 _/m_ for _n_ ≥ _Nm_ and _m_ → _Nm_ is increasing. Let _ϵn_ = 1 _/m_ for _Nm_ ≤ _n < Nm_ +1 and = 1 for _n < N_ 1. 

161 

_3.7 Stable Laws_ 

When _Nm_ ≤ _n < Nm_ +1, _ϵn_ = 1 _/m_ , so it follows from the triangle inequality and the definition of _ϵn_ that 

**==> picture [258 x 31] intentionally omitted <==**

When _n_ →∞, we have _m_ →∞ and the result follows. ■ 

Let _hn_ ( _ϵ_ ) = _E_ exp( _itS_[ˆ] _n_ ( _ϵ_ ) _/n_[1] _[/α]_ ) and _g_ ( _ϵ_ ) = exp(− _ϵ_[−] _[α]_ {1 − _ϕ_ ( _ϵt_ )}). (3.7.2) implies 1 − _ϕ_ ( _t_ ) ∼ _C_ | _t_ | _[α]_ as _t_ → 0, so 

**==> picture [145 x 12] intentionally omitted <==**

and Lemma 3.7.1 implies we can pick _ϵn_ → 0 with _hn_ ( _ϵn_ ) → exp(− _C_ | _t_ | _[α]_ ). Introducing _Y_ with _E_ exp( _itY_ ) = exp(− _C_ | _t_ | _[α]_ ), it follows that _S_[ˆ] _n_ ( _ϵn_ ) _/n_[1] _[/α]_ ⇒ _Y_ . If _ϵn_ → 0, then (3.7.4) implies 

**==> picture [76 x 13] intentionally omitted <==**

and (3.7.3) follows from the converging together lemma, Exercise 3.2.13. ■ 

Once we give one final definition, we will state and prove the general result alluded to above. _L_ is said to be **slowly varying** , if 

**==> picture [159 x 15] intentionally omitted <==**

**Exercise 3.7.1.** Show that _L_ ( _t_ ) = log _t_ is slowly varying but _t[ϵ]_ is not if _ϵ_ ̸= 0. 

**Theorem 3.7.2.** _Suppose X_ 1 _, X_ 2 _, . . . are i.i.d. with a distribution that satisfies (i)_ lim _x_ →∞ _P_ ( _X_ 1 _> x_ ) _/P_ (| _X_ 1| _> x_ ) = _θ_ ∈ [0 _,_ 1] _(ii) P_ (| _X_ 1| _> x_ ) = _x_[−] _[α] L_ ( _x_ ) 

_where α <_ 2 _and L is slowly varying. Let Sn_ = _X_ 1 + · · · + _Xn_ 

**==> picture [284 x 13] intentionally omitted <==**

**==> picture [327 x 11] intentionally omitted <==**

**Remark.** This is not much of a generalization of the example, but the conditions are necessary for the existence of constants _an_ and _bn_ so that ( _Sn_ − _bn_ ) _/an_ ⇒ _Y_ , where _Y_ is nondegenerate. Proofs of necessity can be found in Chapter 9 of Breiman (1968) or in Gnedenko and Kolmogorov (1954). (3.7.11) gives the ch.f. of _Y_ . The reader has seen the main ideas in the second proof of (3.7.3) and so can skip to that point without much loss. 

_Proof._ It is not hard to see that (ii) implies 

_nP_ (| _X_ 1| _> an_ ) → 1 (3.7.6) 

162 

_Central Limit Theorems_ 

To prove this, note that _nP_ (| _X_ 1| _> an_ ) ≤ 1 and let _ϵ >_ 0. Taking _x_ = _an/_ (1 + _ϵ_ ) and _t_ = 1 + 2 _ϵ_ , (ii) implies 

**==> picture [328 x 27] intentionally omitted <==**

proving (3.7.6) since _ϵ_ is arbitrary. Combining (3.7.6) with (i) and (ii) gives 

**==> picture [260 x 11] intentionally omitted <==**

so |{ _m_ ≤ _n_ : _Xm > xan_ }| ⇒ Poisson( _θx_[−] _[α]_ ). The last result leads, as before, to the conclusion that _Xn_ = { _Xm/an_ : 1 ≤ _m_ ≤ _n_ } converges to a Poisson process on (−∞ _,_ ∞) with mean measure 

**==> picture [289 x 27] intentionally omitted <==**

To sum up the points, let _In_ ( _ϵ_ ) = { _m_ ≤ _n_ : | _Xm_ | _> ϵan_ } 

**==> picture [206 x 26] intentionally omitted <==**

**==> picture [101 x 11] intentionally omitted <==**

**==> picture [294 x 31] intentionally omitted <==**

If we let _X_[¯] _m_ ( _ϵ_ ) = _Xm_ 1(| _Xm_ |≤ _ϵan_ ), then 

**==> picture [228 x 13] intentionally omitted <==**

**==> picture [247 x 58] intentionally omitted <==**

We would like to use (3.7.7) and (ii) to conclude 

and hence 

**==> picture [284 x 79] intentionally omitted <==**

To justify interchanging the limit and the integral and complete the proof of (3.7.8), we show the following (take _δ <_ 2 − _α_ ): 

**Lemma 3.7.3.** _For any δ >_ 0 _there is C so that for all t_ ≥ _t_ 0 _and y_ ≤ 1 

**==> picture [167 x 13] intentionally omitted <==**

163 

_3.7 Stable Laws_ 

_Proof._ (ii) implies that as _t_ →∞ 

**==> picture [152 x 11] intentionally omitted <==**

so for _t_ ≥ _t_ 0 we have 

**==> picture [157 x 13] intentionally omitted <==**

Iterating and stopping the first time _t/_ 2 _[m] < t_ 0, we have for all _n_ ≥ 1 

**==> picture [180 x 13] intentionally omitted <==**

where _C_ = 1 _/P_ (| _X_ 1| _> t_ 0). Applying the last result to the first _n_ with 1 _/_ 2 _[n] < y_ and noticing _y_ ≤ 1 _/_ 2 _[n]_[−][1] , we have 

**==> picture [188 x 13] intentionally omitted <==**

which proves the lemma. 

**==> picture [9 x 8] intentionally omitted <==**

To compute the limit of _S_[ˆ] _n_ ( _ϵ_ ), we observe that | _In_ ( _ϵ_ )| ⇒ Poisson( _ϵ_[−] _[α]_ ). Given | _In_ ( _ϵ_ )| = _m_ , _S_[ˆ] _n_ ( _ϵ_ ) _/an_ is the sum of _m_ independent random variables with distribution _Fn[ϵ]_[that has] 

**==> picture [279 x 32] intentionally omitted <==**

for _x_ ≥ _ϵ_ . If we let _ψn[ϵ]_[(] _[t]_[)][denote][the][characteristic][function][of] _[F][ ϵ] n_[,][then][Theo-] rem 3.3.6 implies 

**==> picture [340 x 27] intentionally omitted <==**

as _n_ →∞. So repeating the proof of (3.7.5) gives 

**==> picture [198 x 13] intentionally omitted <==**

**==> picture [183 x 61] intentionally omitted <==**

∞ where we have used _ϵ_[−] _[α]_ = � _ϵ αx_[−][(] _[α]_[+][1)] _dx_ . To bring in 

**==> picture [115 x 11] intentionally omitted <==**

we observe that (3.7.7) implies _nP_ ( _xan < Xm_ ≤ _yan_ ) → _θ_ ( _x_[−] _[α]_ − _y_[−] _[α]_ ). So 

**==> picture [276 x 28] intentionally omitted <==**

164 

_Central Limit Theorems_ 

From this it follows that _E_ exp( _it_ { _S_[ˆ] _n_ ( _ϵ_ ) − _n_ ˆ _µ_ ( _ϵ_ )} _/an_ ) → 

**==> picture [300 x 130] intentionally omitted <==**

The last expression is messy, but _e[itx]_ − 1 − _itx_ ∼− _t_[2] _x_[2] _/_ 2 as _t_ → 0, so we need to subtract the _itx_ to make 

**==> picture [236 x 28] intentionally omitted <==**

To reduce the number of integrals from four to two, we can write the limit as _ϵ_ → 0 of the right-hand side of (3.7.9) as 

**==> picture [359 x 94] intentionally omitted <==**

**Exercise 3.7.2.** Show that when _α <_ 1, centering is unnecessary, that is, we can let _bn_ = 0. 

By doing some calculus (see Breiman, 1968, pp. 204–206) one can rewrite (3.7.10) as 

**==> picture [262 x 11] intentionally omitted <==**

where −1 ≤ _κ_ ≤ 1, ( _κ_ = 2 _θ_ − 1) and 

**==> picture [148 x 34] intentionally omitted <==**

The reader should note that while we have assumed 0 _< α <_ 2 throughout the developments above, if we set _α_ = 2 then the term with _κ_ vanishes and (3.7.11) reduces to the characteristic function of the normal distribution with mean _c_ and variance 2 _b_ . 

The distributions whose characteristic functions are given in (3.7.11) are called **stable laws** . _α_ is commonly called the **index** . When _α_ = 1 _, c_ = 0, and _κ_ = 0, we 

165 

_3.7 Stable Laws_ 

have the Cauchy distribution. Apart from the Cauchy and the normal, there is only one other case in which the density is known: When _α_ = 1 _/_ 2, _κ_ = 1, _c_ = 0, and _b_ = 1, the density is 

**==> picture [259 x 13] intentionally omitted <==**

One can calculate the ch.f. and verify our claim. However, later (see Section 7.4) we will be able to check the claim without effort, so we leave the somewhat tedious calculation to the reader. 

We are now finally ready to treat some examples. 

**Example 3.7.1.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with a density that is symmetric about 0, and continuous and positive at 0. We claim that 

**==> picture [275 x 27] intentionally omitted <==**

To verify this, note that 

**==> picture [274 x 30] intentionally omitted <==**

as _x_ →∞. A similar calculation shows _P_ (1 _/Xi <_ − _x_ ) ∼ _f_ (0) _/x_ , so in (i) in Theorem 3.7.2 holds with _θ_ = 1 _/_ 2, and (ii) holds with _α_ = 1. The scaling constant _an_ ∼ 2 _f_ (0) _n_ , whereas the centering constant vanishes because we have supposed the distribution of _X_ is symmetric about 0. 

**Remark.** Readers who want a challenge should try to drop the symmetry assumption, assuming for simplicity that _f_ is differentiable at 0. 

**Example 3.7.2.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xi_ = 1) = _P_ ( _Xi_ = −1) = 1 _/_ 2, let _Sn_ = _X_ 1 + · · · + _Xn_ , and let _τ_ = inf{ _n_ ≥ 1 : _Sn_ = 1}. In Chapter 4 (see the discussion after (4.3.2)) we will show 

**==> picture [171 x 13] intentionally omitted <==**

Let _τ_ 1 _, τ_ 2 _, . . ._ be independent with the same distribution as _τ_ , and let _Tn_ = _τ_ 1 + · · · + _τn_ . Results in Section 4.1 imply that _Tn_ has the same distribution as the _n_ th time _Sm_ hits 0. We claim that _Tn/n_[2] converges to the stable law with _α_ = 1 _/_ 2, _κ_ = 1 and note that this is the key to the derivation of (3.7.12). To prove the claim, note that in (i) in Theorem 3.7.2 holds with _θ_ = 1 and (ii) holds with _α_ = 1 _/_ 2. The scaling constant _an_ ∼ _Cn_[2] . Since _α <_ 1, Exercise 3.7.2 implies the centering constant is unnecessary. 

**Example 3.7.3.** Assume _n_ objects _Xn,_ 1 _, . . . , Xn,n_ are placed independently and at random in [− _n, n_ ]. Let 

**==> picture [130 x 32] intentionally omitted <==**

166 

_Central Limit Theorems_ 

be the net force exerted on 0. We will now show that if _p >_ 1 _/_ 2, then 

**==> picture [151 x 18] intentionally omitted <==**

To do this, it is convenient to let _Xn,m_ = _nYm_ where the _Yi_ are i.i.d. on [−1 _,_ 1]. Then 

**==> picture [131 x 32] intentionally omitted <==**

Letting _Zm_ = sgn ( _Ym_ ) _/_ | _Ym_ | _[p]_ , _Zm_ is symmetric about 0 with _P_ (| _Zm_ | _> x_ ) = _P_ (| _Ym_ | _< x_[−][1] _[/p]_ ), so (i) in Theorem 3.7.2 holds with _θ_ = 1 _/_ 2 and (ii) holds with _α_ = 1 _/p_ . The scaling constant _an_ ∼ _Cn[p]_ and the centering constant is 0 by symmetry. 

**Exercise 3.7.3.** Show that (i) If _p <_ 1 _/_ 2 then _Fn/n_[1] _[/]_[2][−] _[p]_ ⇒ _cχ_ . (ii) If _p_ = 1 _/_ 2 then _Fn/_ (log _n_ )[1] _[/]_[2] ⇒ _cχ_ . 

**Example 3.7.4.** In the examples above, we have had _bn_ = 0. To get a feel for the centering constants, consider _X_ 1 _, X_ 2 _, . . ._ i.i.d. with 

**==> picture [229 x 10] intentionally omitted <==**

where 0 _< α <_ 2. In this case _an_ = _n_[1] _[/α]_ and 

**==> picture [230 x 47] intentionally omitted <==**

When _α <_ 1 the centering is the same size as the scaling and can be ignored. When _α >_ 1, _bn_ ∼ _nµ_ where _µ_ = _EXi_ . 

Our next result explains the name **stable laws** . A random variable _Y_ is said to have a **stable law** if for every integer _k >_ 0 there are constants _ak_ and _bk_ so that if _Y_ 1 _, . . . , Yk_ are i.i.d. and have the same distribution as _Y_ , then ( _Y_ 1 + · · · + _Yk_ − _bk_ ) _/ak_ = _d Y_ . The last definition makes half of the next result obvious. 

**Theorem 3.7.4.** _Y is the limit of_ ( _X_ 1 + · · · + _Xk_ − _bk_ ) _/ak for some i.i.d. sequence Xi if and only if Y has a stable law._ 

_Proof._ If _Y_ has a stable law, we can take _X_ 1 _, X_ 2 _, . . ._ i.i.d. with distribution _Y_ . To go the other way, let 

**==> picture [139 x 10] intentionally omitted <==**

167 

_3.7 Stable Laws_ 

and _Sn[j]_[=] _[ X]_ ( _j_ −1) _n_ +1[+ · · · +] _[ X] jn_[. A little arithmetic shows] 

**==> picture [294 x 53] intentionally omitted <==**

The first _k_ terms on the right-hand side ⇒ _Y_ 1 + · · · + _Yk_ as _n_ →∞ where _Y_ 1 _, . . . , Yk_ are independent and have the same distribution as _Y_ , and _Znk_ ⇒ _Y_ . Taking _Wn_ = _Znk_ and 

gives the desired result. 

**==> picture [241 x 42] intentionally omitted <==**

**Theorem 3.7.5. Convergence of types theorem.** _If Wn_ ⇒ _W and there are constants αn >_ 0 _, βn so that Wn_[′][=] _[ α][n][W][n]_[ +] _[ β][n]_[⇒] _[W]_[ ′] _[ where][ W][and][ W]_[ ′] _[ are nondegen-] erate, then there are constants α and β so that αn_ → _α and βn_ → _β._ 

_Proof._ Let _ϕn_ ( _t_ ) = _E_ exp( _itWn_ ) _._ 

_ψn_ ( _t_ ) = _E_ exp( _it_ ( _αnWn_ + _βn_ )) = exp( _itβn_ ) _ϕn_ ( _αnt_ ) 

If _ϕ_ and _ψ_ are the characteristic functions of _W_ and _W_[′] , then 

**==> picture [296 x 11] intentionally omitted <==**

Take a subsequence _αn_ ( _m_ ) that converges to a limit _α_ ∈ [0 _,_ ∞]. Our first step is to observe _α_ = 0 is impossible. If this happens, then using the uniform convergence proved in Exercise 3.3.16 

**==> picture [234 x 10] intentionally omitted <==**

| _ψ_ ( _t_ )| ≡ 1, and the limit is degenerate by Theorem 3.5.1. Letting _t_ = _u/αn_ and interchanging the roles of _ϕ_ and _ψ_ shows _α_ = ∞ is impossible. If _α_ is a subsequential limit, then arguing as in (b) gives | _ψ_ ( _t_ )| = | _ϕ_ ( _αt_ )|. If there are two subsequential limits _α_[′] _< α_ , using the last equation for both limits implies | _ϕ_ ( _u_ )| = | _ϕ_ ( _uα_[′] _/α_ )|. Iterating gives | _ϕ_ ( _u_ )| = | _ϕ_ ( _u_ ( _α_[′] _/α_ ) _[k]_ )| → 1 as _k_ →∞, contradicting our assumption that _W_[′] is nondegenerate, so _αn_ → _α_ ∈ [0 _,_ ∞) _._ 

To conclude that _βn_ → _β_ now, we observe that (ii) of Exercise 3.3.16 implies _ϕn_ → _ϕ_ uniformly on compact sets so _ϕn_ ( _αnt_ ) → _ϕ_ ( _αt_ ). If _δ_ is small enough so that | _ϕ_ ( _αt_ )| _>_ 0 for | _t_ | ≤ _δ_ , it follows from (a) and another use of Exercise 3.3.16 that 

**==> picture [133 x 26] intentionally omitted <==**

uniformly on [− _δ, δ_ ]. exp( _itβn_ ) is the ch.f. of a point mass at _βn_ . Using (3.3.1) now as in the proof of Theorem 3.3.6, it follows that the sequence of distributions 

168 

_Central Limit Theorems_ 

that are point masses at _βn_ is tight, that is, _βn_ is bounded. If _βnm_ → _β_ , then exp( _itβ_ ) = _ψ_ ( _t_ ) _/ϕ_ ( _αt_ ) for | _t_ | ≤ _δ_ , so there can only be one subsequential limit. ■ 

Theorem 3.7.4 justifies calling the distributions with characteristic functions given by (3.7.11) or (3.7.10) stable laws. To complete the story, we should mention that these are the only stable laws. Again, see Chapter 9 of Breiman (1968) or Gnedenko and Kolmogorov (1954). The next example shows that it is sometimes useful to know what all the possible limits are. 

**Example 3.7.5. The Holtsmark distribution.** ( _α_ = 3 _/_ 2, _κ_ = 0). Suppose stars are distributed in space according to a Poisson process with density _t_ and their masses are i.i.d. Let _Xt_ be the _x_ -component of the gravitational force at 0 when the density is _t_ . A change of density 1 → _t_ corresponds to a change of length 1 → _t_[−][1] _[/]_[3] , and gravitational attraction follows an inverse square law, so 

**==> picture [207 x 15] intentionally omitted <==**

If we imagine thinning the Poisson process by rolling an _n_ -sided die, then Exercise 3.6.12 implies 

**==> picture [106 x 17] intentionally omitted <==**

where the random variables on the right-hand side are independent and have the same distribution as _Xt/n_ . It follows from Theorem 3.7.4 that _Xt_ has a stable law. The scaling property (3.7.13) implies _α_ = 3 _/_ 2. Since _Xt_ = _d_ − _Xt_ , _κ_ = 0 _._ 

## _**Exercises**_ 

**3.7.4.** Let _Y_ be a stable law with _κ_ = 1. Use the limit theorem Theorem 3.7.2 to conclude that _Y_ ≥ 0 if _α <_ 1. 

**3.7.5.** Let _X_ be symmetric stable with index _α_ . (i) Use (3.3.1) to show that _E_ | _X_ | _[p] <_ ∞ for _p < α_ . (ii) Use the second proof of (3.7.3) to show that _P_ (| _X_ | ≥ _x_ ) ≥ _Cx_[−] _[α]_ , so _E_ | _X_ | _[α]_ = ∞. 

**3.7.6.** Let _Y, Y_ 1 _, Y_ 2 _, . . ._ be independent and have a stable law with index _α_ . Theorem 3.7.4 implies there are constants _αk_ and _βk_ so that _Y_ 1 + · · · + _Yk_ and _αkY_ + _βk_ have the same distribution. Use the proof of Theorem 3.7.4, Theorem 3.7.2, and Exercise 3.7.2 to conclude that (i) _αk_ = _k_[1] _[/α]_ , (ii) if _α <_ 1 then _βk_ = 0. 

**3.7.7.** Let _Y_ be a stable law with index _α <_ 1 and _κ_ = 1. Exercise 3.7.4 implies that _Y_ ≥ 0, so we can define its Laplace transform _ψ_ ( _λ_ ) = _E_ exp(− _λY_ ). The previous exercise implies that for any integer _n_ ≥ 1 we have _ψ_ ( _λ_ ) _[n]_ = _ψ_ ( _n_[1] _[/α] λ_ ). Use this to conclude _E_ exp(− _λY_ ) = exp(− _cλ[α]_ ). 

169 

_3.8 Infinitely Divisible Distributions_ 

**3.7.8.** (i) Show that if _X_ is symmetric stable with index _α_ and _Y_ ≥ 0 is an independent stable with index _β <_ 1, then _XY_[1] _[/α]_ is symmetric stable with index _αβ_ . (ii) Let _W_ 1 and _W_ 2 be independent standard normals. Check that 1 _/W_ 2[2][has][the] density given in (3.7.12) and use this to conclude that _W_ 1 _/W_ 2 has a Cauchy distribution. 

## **3.8 Infinitely Divisible Distributions*** 

In the last section, we identified the distributions that can appear as the limit of normalized sums of i.i.d.r.v.’s. In this section, we will describe those that are limits of sums 

(∗) _Sn_ = _Xn,_ 1 + · · · + _Xn,n_ 

where the _Xn,m_ are i.i.d. Note the verb “describe.” We will prove almost nothing in this section, just state some of the most important facts to bring the reader up to cocktail-party literacy. 

A sufficient condition for _Z_ to be a limit of sums of the form (∗) is that _Z_ has an **infinitely divisible distribution** , that is, for each _n_ there is an i.i.d. sequence _Yn,_ 1 _, . . . , Yn,n_ so that 

**==> picture [98 x 16] intentionally omitted <==**

Our first result shows that this condition is also necessary. 

**Theorem 3.8.1.** _Z is a limit of sums of type_ (∗) _if and only if Z has an infinitely divisible distribution._ 

_Proof._ As remarked above, we only have to prove necessity. Write 

**==> picture [294 x 13] intentionally omitted <==**

The random variables _Yn_ and _Yn_[′][are independent and have the same distribution. If] _Sn_ ⇒ _Z_ , then the distributions of _Yn_ are a tight sequence since 

**==> picture [233 x 14] intentionally omitted <==**

and similarly _P_ ( _Yn <_ − _y_ )[2] ≤ _P_ ( _S_ 2 _n <_ −2 _y_ ). If we take a subsequence _nk_ so that _Ynk_ ⇒ _Y_ (and hence _Yn_[′] _k_[⇒] _[Y]_[ ′][), then] _[ Z]_[=] _[d][Y]_[+] _[ Y]_[ ′][. A similar argument shows that] _Z_ can be divided into _n >_ 2 pieces, and the proof is complete. ■ 

With Theorem 3.8.1 established, we turn now to examples. In the first three cases, the distribution is infinitely divisible because it is a limit of sums of the form (∗). The number gives the relevant limit theorem. 

**Example 3.8.1. Normal distribution.** Theorem 3.4.1 

_Central Limit Theorems_ 

170 

**Example 3.8.2. Stable laws.** Theorem 3.7.2 

**Example 3.8.3. Poisson distribution.** Theorem 3.6.1 

**Example 3.8.4. Compound Poisson distribution.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. and _N_ ( _λ_ ) be an independent Poisson r.v. with mean _λ_ . Then _Z_ = _ξ_ 1 + · · · + _ξN_ ( _λ_ ) has an infinitely divisible distribution. (Let _Xn,j_ = _d ξ_ 1 + · · · + _ξN_ ( _λ/n_ ) _._ ) For developments below, we would like to observe that if _ϕ_ ( _t_ ) = _E_ exp( _itξi_ ) then 

**==> picture [294 x 31] intentionally omitted <==**

**Exercise 3.8.1.** Show that the gamma distribution is infinitely divisible. 

The next two exercises give examples of distributions that are not infinitely divisible. 

**Exercise 3.8.2.** Show that the distribution of a bounded r.v. _Z_ is infinitely divisible if and only if _Z_ is constant. Hint: Show var ( _Z_ ) = 0. 

**Exercise 3.8.3.** Show that if _µ_ is infinitely divisible, its ch.f. _ϕ_ never vanishes. Hint: Look at _ψ_ = | _ϕ_ |[2] , which is also infinitely divisible; to avoid taking _n_ th roots of complex numbers, then use Exercise 3.3.20. 

Example 2.8.4 is a son of 2.8.3 but a father of 2.8.1 and 2.8.2. To explain this remark, we observe that if _ξ_ = _ϵ_ and − _ϵ_ with probability 1 _/_ 2 each then _ϕ_ ( _t_ ) = ( _e[iϵt]_ + _e_[−] _[iϵt]_ ) _/_ 2 = cos( _ϵt_ ). So if _λ_ = _ϵ_[−][2] , then (3.8.1) implies 

**==> picture [239 x 13] intentionally omitted <==**

as _ϵ_ → 0. In words, the normal distribution is a limit of compound Poisson distributions. To see that stable laws are also a special case (using the notation from the proof of Theorem 3.7.2), let 

**==> picture [136 x 65] intentionally omitted <==**

If _ϵn_ → 0 then _S_[¯] _n_ ( _ϵn_ ) _/an_ ⇒ 0. If _ϵ_ is fixed then as _n_ →∞ we have | _In_ ( _ϵ_ )| ⇒ Poisson( _ϵ_[−] _[α]_ ) and _S_[ˆ] _n_ ( _ϵ_ ) _/an_ ⇒ a compound Poisson distribution: 

**==> picture [199 x 13] intentionally omitted <==**

Combining the last two observations and using the proof of Theorem 3.7.2 shows that stable laws are limits of compound Poisson distributions. The 

_3.8 Infinitely Divisible Distributions_ 

171 

formula (3.7.10) for the limiting ch.f. 

**==> picture [324 x 62] intentionally omitted <==**

helps explain: 

**Theorem 3.8.2. L´evy-Khinchin theorem.** _Z has an infinitely divisible distribution if and only if its characteristic function has_ 

**==> picture [248 x 28] intentionally omitted <==**

_x_[2] _where µ is a measure with µ_ ({0}) = 0 _and_ � 1+ _x_[2] _[µ]_[(] _[dx]_[)] _[ <]_[ ∞] _[.]_ 

For a proof, see Breiman (1968), Section 9.5., or Feller II (1971), Section XVII.2. _µ_ is called the **L´evy measure** of the distribution. Comparing with (3.8.2) and recalling the proof of Theorem 3.7.2 suggests the following interpretation of _µ_ : If _σ_[2] = 0 then _Z_ can be built up by making a Poisson process on **R** with mean measure _µ_ and then summing up the points. As in the case of stable laws, we have to sum the points in [− _ϵ, ϵ_ ] _[c]_ , subtract an appropriate constant, and let _ϵ_ → 0 _._ 

**Exercise 3.8.4.** What is the L´evy measure for the limit ℵ in part (iii) of Exercise 3.4.13? 

The theory of infinitely divisible distributions is simpler in the case of finite variance. In this case, we have: 

**Theorem 3.8.3. Kolmogorov’s theorem.** _Z has an infinitely divisible distribution with mean 0 and finite variance if and only if its ch.f. has_ 

**==> picture [174 x 25] intentionally omitted <==**

_Here the integrand is_ − _t_[2] _/_ 2 _at 0, ν is called the_ **canonical measure** _, and var_ ( _Z_ ) = _ν_ ( **R** ) _._ 

To explain the formula, note that if _Zλ_ has a Poisson distribution with mean _λ_ , 

**==> picture [200 x 13] intentionally omitted <==**

so the measure for _Z_ = _x_ ( _Zλ_ − _λ_ ) has _ν_ ({ _x_ }) = _λx_[2] _._ 

_Central Limit Theorems_ 

172 

## **3.9 Limit Theorems in R** _[d]_ 

Let _X_ = ( _X_ 1 _, . . . , Xd_ ) be a random vector. We define its **distribution function** by _F_ ( _x_ ) = _P_ ( _X_ ≤ _x_ ). Here _x_ ∈ **R** _[d]_ , and _X_ ≤ _x_ means _Xi_ ≤ _xi_ for _i_ = 1 _, . . . , d_ . As in one dimension, _F_ has three obvious properties: 

(i) It is nondecreasing, that is, if _x_ ≤ _y_ then _F_ ( _x_ ) ≤ _F_ ( _y_ ) _._ (ii) lim _x_ →∞ _F_ ( _x_ ) = 1 _,_ lim _xi_ →−∞ _F_ ( _x_ ) = 0. (iii) _F_ is right continuous, that is, lim _y_ ↓ _x F_ ( _y_ ) = _F_ ( _x_ ) _._ 

Here _x_ →∞ means each coordinate _xi_ goes to ∞, _xi_ →−∞ means we let _xi_ → −∞ keeping the other coordinates fixed, and _y_ ↓ _x_ means each coordinate _yi_ ↓ _xi_ . 

As discussed in Section 1.1, an additional condition is needed to guarantee that _F_ is the distribution function of a probability measure. Let 

**==> picture [131 x 30] intentionally omitted <==**

_V_ = the vertices of the rectangle _A_ . If _v_ ∈ _V_ , let 

**==> picture [120 x 16] intentionally omitted <==**

The inclusion-exclusion formula implies 

**==> picture [132 x 24] intentionally omitted <==**

So if we use _�AF_ to denote the right-hand side, we need 

(iv) _�AF_ ≥ 0 for all rectangles _A_ . 

The last condition guarantees that the measure assigned to each rectangle is ≥ 0. At this point we have defined the measure on the semialgebra _Sd_ defined in Example 1.1.3. Theorem 1.1.6 now implies that there is a unique probability measure with distribution _F._ 

**Exercise 3.9.1.** If _F_ is the distribution of ( _X_ 1 _, . . . , Xd_ ), then _Fi_ ( _x_ ) = _P_ ( _Xi_ ≤ _x_ ) are its **marginal distributions** . How can they be obtained from _F_ ? 

**Exercise 3.9.2.** Let _F_ 1 _, . . . , Fd_ be distributions on **R** . Show that for any _α_ ∈ [−1 _,_ 1] 

**==> picture [233 x 34] intentionally omitted <==**

is a d.f. with the given marginals. The case _α_ = 0 corresponds to independent r.v.’s. 

**Exercise 3.9.3.** A distribution _F_ is said to have a **density** _f_ if 

**==> picture [207 x 26] intentionally omitted <==**

Show that if _f_ is continuous, _∂[k] F/∂x_ 1 _. . . ∂xk_ = _f._ 

_3.9 Limit Theorems in_ **R** _[d]_ 

173 

If _Fn_ and _F_ are distribution functions on **R** _[d]_ , we say that _Fn_ **converges weakly** to _F_ , and write _Fn_ ⇒ _F_ , if _Fn_ ( _x_ ) → _F_ ( _x_ ) at all continuity points of _F_ . Our first task is to show that there are enough continuity points for this to be a sensible definition. For a concrete example, consider 

**==> picture [161 x 47] intentionally omitted <==**

_F_ is the distribution function of (0 _, Y_ ) where _Y_ is uniform on (0,1). Notice that this distribution has no atoms, but _F_ is discontinuous at (0 _, y_ ) when _y >_ 0 _._ 

Keeping the last example in mind, observe that if _xn < x_ , that is, _xn,i < xi_ for all coordinates _i_ , and _xn_ ↑ _x_ as _n_ →∞ then 

_F_ ( _x_ ) − _F_ ( _xn_ ) = _P_ ( _X_ ≤ _x_ ) − _P_ ( _X_ ≤ _xn_ ) ↓ _P_ ( _X_ ≤ _x_ ) − _P_ ( _X < x_ ) 

In _d_ = 2, the last expression is the probability _X_ lies in 

**==> picture [164 x 10] intentionally omitted <==**

Let _Hc[i]_[= {] _[x]_[:] _[ x][i]_[=] _[ c]_[}][ be the hyperplane where the] _[ i]_[th coordinate is] _[ c]_[. For each] _[ i]_[,] the _Hc[i]_[are][disjoint][so] _[D][i]_[= {] _[c]_[ :] _[ P]_[(] _[X]_[∈] _[H][ i] c_[)] _[ >]_[ 0][}][is][at][most][countable.][It][is][easy] to see that if _x_ has _xi_ ∈ _/ D[i]_ for all _i_ then _F_ is continuous at _x_ . This gives us more than enough points to reconstruct _F._ 

As in Section 3.2, it will be useful to have several equivalent definitions of weak convergence. In Chapter 8, we will need to know that this is valid for an arbitrary metric space ( _S, ρ_ ), so we will prove the result in that generality and insert another equivalence that will be useful there. _f_ is said to be **Lipschitz continuous** if there is a constant _C_ so that | _f_ ( _x_ ) − _f_ ( _y_ )| ≤ _Cρ_ ( _x, y_ ). 

**Theorem 3.9.1.** _The following statements are equivalent to Xn_ ⇒ _X_ ∞ _._ 

_(i) Ef_ ( _Xn_ ) → _Ef_ ( _X_ ∞) _for all bounded continuous f._ 

_(ii) Ef_ ( _Xn_ ) → _Ef_ ( _X_ ∞) _for all bounded Lipschitz continuous f._ 

_(iii) For all closed sets K,_ lim sup _n_ →∞ _P_ ( _Xn_ ∈ _K_ ) ≤ _P_ ( _X_ ∞ ∈ _K_ ) _._ 

_(iv) For all open sets G,_ lim inf _n_ →∞ _P_ ( _Xn_ ∈ _G_ ) ≥ _P_ ( _X_ ∞ ∈ _G_ ) _._ 

_(v) For all sets A with P_ ( _X_ ∞ ∈ _∂A_ ) = 0 _,_ lim _n_ →∞ _P_ ( _Xn_ ∈ _A_ ) = _P_ ( _X_ ∞ ∈ _A_ ) _._ 

_(vi) Let Df_ = _the set of discontinuities of f . For all bounded functions f with P_ ( _X_ ∞ ∈ _Df_ ) = 0 _, we have Ef_ ( _Xn_ ) → _Ef_ ( _X_ ∞) _._ 

_Proof._ We will begin by showing that (i)–(vi) are equivalent. 

## _(i) implies (ii):_ Trivial. 

_(ii) implies (iii):_ Let _ρ_ ( _x, K_ ) = inf{ _ρ_ ( _x, y_ ) : _y_ ∈ _K_ }, _ϕj_ ( _r_ ) = (1 − _jr_ )[+] , and _fj_ ( _x_ ) = _ϕj_ ( _ρ_ ( _x, K_ )). _fj_ is Lipschitz continuous, has values in [0,1], and ↓ 1 _K_ ( _x_ ) as _j_ ↑∞. So 

lim sup _P_ ( _Xn_ ∈ _K_ ) ≤ lim[↑∞] _n_ →∞ _n_ →∞ _[Ef][j]_[(] _[X][n]_[)][ =] _[ Ef][j]_[(] _[X]_[∞][)][ ↓] _[P]_[(] _[X]_[∞][∈] _[K]_[) as] _[ j]_ 

_Central Limit Theorems_ 

174 

_(iii) is equivalent to (iv):_ As in the proof of Theorem 3.2.5, this follows easily from two facts: _A_ is open if and only if _A[c]_ is closed; _P_ ( _A_ ) + _P_ ( _A[c]_ ) = 1 _._ 

_(iii) and (iv) imply (v):_ Let _K_ = _A_[¯] , _G_ = _A[o]_ , and reason as in the proof of Theorem 3.2.5. 

_(v) implies (vi):_ Suppose | _f_ ( _x_ )| ≤ _K_ and pick _α_ 0 _< α_ 1 _<_ · · · _< αℓ_ so that _P_ ( _f_ ( _X_ ∞) = _αi_ ) = 0 for 0 ≤ _i_ ≤ _ℓ_ , _α_ 0 _<_ − _K < K < αℓ_ , and _αi_ − _αi_ −1 _< ϵ_ . This is always possible since { _α_ : _P_ ( _f_ ( _X_ ∞) = _α_ ) _>_ 0} is a countable set. Let _Ai_ = { _x_ : _αi_ −1 _< f_ ( _x_ ) ≤ _αi_ }. _∂Ai_ ⊂{ _x_ : _f_ ( _x_ ) ∈{ _αi_ −1 _, αi_ }} ∪ _Df_ , so _P_ ( _X_ ∞ ∈ _∂Ai_ ) = 0, and it follows from (v) that 

**==> picture [183 x 34] intentionally omitted <==**

The definition of the _αi_ implies 

**==> picture [247 x 33] intentionally omitted <==**

Since _ϵ_ is arbitrary, it follows that _Ef_ ( _Xn_ ) → _Ef_ ( _X_ ∞) _._ 

_(vi) implies (i):_ Trivial. 

It remains to show that the six conditions are equivalent to weak convergence (⇒) _._ 

_(v) implies_ (⇒) : If _F_ is continuous at _x_ , then _A_ = (−∞ _, x_ 1] × · · · × (−∞ _, xd_ ] has _µ_ ( _∂A_ ) = 0, so _Fn_ ( _x_ ) = _P_ ( _Xn_ ∈ _A_ ) → _P_ ( _X_ ∞ ∈ _A_ ) = _F_ ( _x_ ) _._ 

(⇒) _implies (iv):_ Let _D[i]_ = { _c_ : _P_ ( _X_ ∞ ∈ _Hc[i]_[)] _[ >]_[ 0][}][ where] _[ H] c[ i]_[= {] _[x]_[:] _[ x][i]_[=] _[ c]_[}][. We] say a rectangle _A_ = ( _a_ 1 _, b_ 1] × · · · × ( _ad, bd_ ] is good if _ai_ , _bi_ ∈ _/ D[i]_ for all _i_ . (⇒) implies that for all good rectangles _P_ ( _Xn_ ∈ _A_ ) → _P_ ( _X_ ∞ ∈ _A_ ). This is also true for _B_ that are a finite disjoint union of good rectangles. Now any open set _G_ is an increasing limit of _Bk_ ’s that are a finite disjoint union of good rectangles, so 

lim inf[∈] _[G]_[)][ ≥][lim inf][∈] _[B][k]_[)][ =] _[ P]_[(] _[X]_[∞][∈] _[B][k]_[)][ ↑] _[P]_[(] _[X]_[∞][∈] _[G]_[)] _n_ →∞ _[P]_[(] _[X][n] n_ →∞ _[P]_[(] _[X][n]_ as _k_ →∞. The proof is complete. ■ 

**Remark.** In Section 3.2, we proved that (i)–(v) are consequences of weak convergence by constructing r.v.’s with the given distributions so that _Xn_ → _X_ ∞ a.s. This can be done in **R** _[d]_ (or any complete separable metric space), but the construction is rather messy. See Billingsley (1979), pp. 337–340, for a proof in **R** _[d] ._ 

**Exercise 3.9.4.** Let _Xn_ be random vectors. Show that if _Xn_ ⇒ _X_ , then the coordinates _Xn,i_ ⇒ _Xi._ 

A sequence of probability measures _µn_ is said to be **tight** if for any _ϵ >_ 0, there is an _M_ so that lim inf _n_ →∞ _µn_ ([− _M, M_ ] _[d]_ ) ≥ 1 − _ϵ._ 

_3.9 Limit Theorems in_ **R** _[d]_ 

175 

**Theorem 3.9.2.** _If µn is tight, then there is a weakly convergent subsequence._ 

_Proof._ Let _Fn_ be the associated distribution functions, and let _q_ 1 _, q_ 2 _, . . ._ be an enumeration of **Q** _[d]_ = the points in **R** _[d]_ with rational coordinates. By a diagonal argument like the one in the proof of Theorem 3.2.6, we can pick a subsequence so that _Fn_ ( _k_ )( _q_ ) → _G_ ( _q_ ) for all _q_ ∈ **Q** _[d]_ . Let 

**==> picture [155 x 13] intentionally omitted <==**

where _q > x_ means _qi > xi_ for all _i_ . It is easy to see that _F_ is right continuous. To check that it is a distribution function, we observe that if _A_ is a rectangle with vertices in **Q** _[d]_ , then _�AFn_ ≥ 0 for all _n_ , so _�AG_ ≥ 0, and taking limits we see that the last conclusion holds for _F_ for all rectangles _A_ . Tightness implies that _F_ has properties (i) and (ii) of a distribution _F_ . We leave it to the reader to check that _Fn_ ⇒ _F_ . The proof of Theorem 3.2.6 works if you read inequalities such as _r_ 1 _< r_ 2 _< x < s_ as the corresponding relations between vectors. ■ 

The **characteristic function** of ( _X_ 1 _, . . . , Xd_ ) is _ϕ_ ( _t_ ) = _E_ exp( _it_ · _X_ ) where _t_ · _X_ = _t_ 1 _X_ 1 + · · · + _tdXd_ is the usual dot product of two vectors. 

**Theorem 3.9.3. Inversion formula.** _If A_ = [ _a_ 1 _, b_ 1] × · · · × [ _ad, bd_ ] _with µ_ ( _∂A_ ) = 0 _then_ 

**==> picture [202 x 35] intentionally omitted <==**

_where ψj_ ( _s_ ) = (exp(− _isaj_ ) − exp(− _isbj_ )) _/is._ 

_Proof._ Fubini’s theorem implies 

**==> picture [180 x 35] intentionally omitted <==**

**==> picture [179 x 35] intentionally omitted <==**

It follows from the proof of Theorem 3.3.4 that 

**==> picture [244 x 28] intentionally omitted <==**

so the desired conclusion follows from the bounded convergence theorem. ■ 

**Exercise 3.9.5.** Let _ϕ_ be the ch.f. of a distribution _F_ on **R** . What is the distribution on **R** _[d]_ that corresponds to the ch.f. _ψ_ ( _t_ 1 _, . . . , td_ ) = _ϕ_ ( _t_ 1 + · · · + _td_ )? 

176 

_Central Limit Theorems_ 

**Exercise 3.9.6.** Show that random variables _X_ 1 _, . . . , Xk_ are independent if and only if 

**==> picture [107 x 35] intentionally omitted <==**

**Theorem 3.9.4. Convergence theorem.** _Let Xn,_ 1 ≤ _n_ ≤∞ _be random vectors with ch.f. ϕn. A necessary and sufficient condition for Xn_ ⇒ _X_ ∞ _is that ϕn_ ( _t_ ) → _ϕ_ ∞( _t_ ) _._ 

_Proof._ exp( _it_ · _x_ ) is bounded and continuous, so if _Xn_ ⇒ _X_ ∞ then _ϕn_ ( _t_ ) → _ϕ_ ∞( _t_ ). To prove the other direction it suffices, as in the proof of Theorem 3.3.6, to prove that the sequence is tight. To do this, we observe that if we fix _θ_ ∈ **R** _[d]_ , then for all _s_ ∈ **R** , _ϕn_ ( _sθ_ ) → _ϕ_ ∞( _sθ_ ), so it follows from Theorem 3.3.6 that the distributions of _θ_ · _Xn_ are tight. Applying the last observation to the _d_ unit vectors _e_ 1 _, . . . , ed_ shows that the distributions of _Xn_ are tight and completes the proof. ■ 

**Remark.** As before, if _ϕn_ ( _t_ ) → _ϕ_ ∞( _t_ ) with _ϕ_ ∞( _t_ ) continuous at 0, then _ϕ_ ∞( _t_ ) is the ch.f. of some _X_ ∞ and _Xn_ ⇒ _X_ ∞ _._ 

Theorem 3.9.4 has an important corollary. 

**Theorem 3.9.5. Cram´er-Wold device.** _A sufficient condition for Xn_ ⇒ _X_ ∞ _is that θ_ · _Xn_ ⇒ _θ_ · _X_ ∞ _for all θ_ ∈ **R** _[d] ._ 

_Proof._ The indicated condition implies _E_ exp( _iθ_ · _Xn_ ) → _E_ exp( _iθ_ · _X_ ∞) for all _θ_ ∈ **R** _[d] ._ ■ 

Theorem 3.9.5 leads immediately to 

**Theorem 3.9.6. The central limit theorem in R** _[d]_ **.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. random vectors with EXn_ = _µ, and finite covariances_ 

**==> picture [147 x 12] intentionally omitted <==**

_If Sn_ = _X_ 1 + · · · + _Xn then_ ( _Sn_ − _nµ_ ) _/n_[1] _[/]_[2] ⇒ _χ, where χ has a multivariate normal distribution with mean 0 and covariance �, that is,_ 

**==> picture [196 x 40] intentionally omitted <==**

_Proof._ By considering _Xn_[′][=] _[ X][n]_[ −] _[µ]_[,][we][can][suppose][without][loss][of][generality] that _µ_ = 0. Let _θ_ ∈ **R** _[d]_ . _θ_ · _Xn_ is a random variable with mean 0 and variance 

**==> picture [270 x 31] intentionally omitted <==**

_3.9 Limit Theorems in_ **R** _[d]_ 

177 

so it follows from the one-dimensional central limit theorem and Theorem 3.9.5 that _Sn/n_[1] _[/]_[2] ⇒ _χ_ where 

**==> picture [360 x 58] intentionally omitted <==**

To illustrate the use of Theorem 3.9.6, we consider two examples. In each _e_ 1 _, . . . , ed_ are the _d_ unit vectors. 

**Example 3.9.1. Simple random walk on Z** _[d]_ **.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with 

_P_ ( _Xn_ = + _ei_ ) = _P_ ( _Xn_ = − _ei_ ) = 1 _/_ 2 _d_ for _i_ = 1 _, . . . , d_ 

_EXn[i]_[=][ 0 and if] _[ i]_[̸=] _[ j]_[then] _[ EX] n[i][X] n[j]_[=][ 0 since both components cannot be nonzero] simultaneously. So the covariance matrix is _�ij_ = (1 _/_ 2 _d_ ) _I._ 

**Example 3.9.2.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xn_ = _ei_ ) = 1 _/_ 6 for _i_ = 1 _,_ 2 _, . . . ,_ 6. In words, we are rolling a die and keeping track of the numbers that come up. _EXn,i_ = 1 _/_ 6 and _EXn,iXn,j_ = 0 for _i_ ̸= _j_ , so _�ij_ = (1 _/_ 6)(5 _/_ 6) when _i_ = _j_ and = −(1 _/_ 6)[2] when _i_ ̸= _j_ . In this case, the limiting distribution is concentrated on { _x_ :[�] _i[x][i]_[=][ 0][}][.] 

Our treatment of the central limit theorem would not be complete without some discussion of the multivariate normal distribution. We begin by observing that _�ij_ = _�ji_ , and if _EXi_ = 0 and _EXiXj_ = _�i,j_ , 

**==> picture [166 x 37] intentionally omitted <==**

so _�_ is symmetric and nonnegative definite. A well-known result implies that there is an orthogonal matrix _U_ (i.e., one with _U[t] U_ = _I_ , the identity matrix) so that _�_ = _U[t] V U_ , where _V_ ≥ 0 is a diagonal matrix. Let _W_ be the nonnegative diagonal matrix with _W_[2] = _V_ . If we let _A_ = _WU_ , then _�_ = _A[t] A_ . Let _Y_ be a _d_ -dimensional vector whose components are independent and have normal distributions with mean 0 and variance 1. If we view vectors as 1 × _d_ matrices and let _χ_ = _YA_ , then _χ_ has the desired normal distribution. To check this, observe that 

**==> picture [115 x 26] intentionally omitted <==**

has a normal distribution with mean 0 and variance 

**==> picture [309 x 37] intentionally omitted <==**

so _E_ (exp( _iθ_ · _χ_ )) = exp(−( _θ�θ[t]_ ) _/_ 2). 

_Central Limit Theorems_ 

178 

If the covariance matrix has rank _d_ , we say that the normal distribution is **nondegenerate.** In this case, its density function is given by 

**==> picture [199 x 40] intentionally omitted <==**

The joint distribution in degenerate cases can be computed by using a linear transformation to reduce to the nondegenerate case. For instance, in Example 3.9.2 we can look at the distribution of ( _X_ 1 _, . . . , X_ 5). 

**Exercise 3.9.7.** Suppose ( _X_ 1 _, . . . , Xd_ ) has a multivariate normal distribution with mean vector _θ_ and covariance _�_ . Show _X_ 1 _, . . . , Xd_ are independent if and only if _�ij_ = 0 for _i_ ̸= _j_ . In words, uncorrelated random variables with a joint normal distribution are independent. 

**Exercise 3.9.8.** Show that ( _X_ 1 _, . . . , Xd_ ) has a multivariate normal distribution with mean vector _θ_ and covariance _�_ if and only if every linear combination _c_ 1 _X_ 1 + · · · + _cdXd_ has a normal distribution with mean _cθ[t]_ and variance _c�c[t] ._ 

**4** 

## Random Walks 

Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. taking values in **R** _[d]_ and let _Sn_ = _X_ 1 + · · · + _Xn_ . _Sn_ is a **random walk** . In the previous chapter, we were primarily concerned with the distribution of _Sn_ . In this one, we will look at properties of the sequence _S_ 1( _ω_ ) _, S_ 2( _ω_ ) _, . . ._ For example, does the last sequence return to (or near) 0 infinitely often? The first section introduces stopping times, a concept that will be very important in this and the next two chapters. After the first section is completed, the remaining three can be read in any order or skipped without much loss. The second section is not starred since it contains some basic facts about random walks. 

## **4.1 Stopping Times** 

Most of the results in this section are valid for i.i.d. _X_ ’s taking values in some nice measurable space ( _S, S_ ) and will be proved in that generality. For several reasons, it is convenient to use the special probability space from the proof of Kolmogorov’s extension theorem: 

**==> picture [215 x 71] intentionally omitted <==**

So, throughout this section, we will suppose (without loss of generality) that our random variables are constructed on this special space. 

Before taking up our main topic, we will prove a 0-1 law that, in the i.i.d. case, generalizes Kolmogorov’s. To state the new 0-1 law, we need two definitions. A **finite permutation** of **N** = {1 _,_ 2 _, . . ._ } is a map _π_ from **N** onto **N** so that _π_ ( _i_ ) ̸= _i_ for only finitely many _i_ . If _π_ is a finite permutation of **N** and _ω_ ∈ _S_ **[N]** , we define ( _πω_ ) _i_ = _ωπ_ ( _i_ ). In words, the coordinates of _ω_ are rearranged according to _π_ . Since _Xi_ ( _ω_ ) = _ωi_ , this is the same as rearranging the random variables. An event _A_ is **permutable** if _π_[−][1] _A_ ≡{ _ω_ : _πω_ ∈ _A_ } is equal to _A_ for any finite permutation _π_ , or in other words, if its occurrence is not affected by rearranging finitely many of 

179 

_Random Walks_ 

180 

the random variables. The collection of permutable events is a _σ_ -field. It is called the **exchangeable** _σ_ -field and denoted by _E._ 

To see the reason for interest in permutable events, suppose _S_ = **R** and let _Sn_ ( _ω_ ) = _X_ 1( _ω_ ) + · · · + _Xn_ ( _ω_ ). Two examples of permutable events are 

(i) { _ω_ : _Sn_ ( _ω_ ) ∈ _B_ i.o.} 

(ii) { _ω_ : lim sup _n_ →∞ _Sn_ ( _ω_ ) _/cn_ ≥ 1} 

In each case, the event is permutable because _Sn_ ( _ω_ ) = _Sn_ ( _πω_ ) for large _n_ . The list of examples can be enlarged considerably by observing: 

(iii) All events in the tail _σ_ -field _T_ are permutable. 

To see this, observe that if _A_ ∈ _σ_ ( _Xn_ +1 _, Xn_ +2 _, . . ._ ), then the occurrence of _A_ is unaffected by a permutation of _X_ 1 _, . . . , Xn_ . (i) shows that the converse of (iii) is false. The next result shows that for an i.i.d. sequence, there is no difference between _E_ and _T_ . They are both trivial. 

**Theorem 4.1.1. Hewitt-Savage 0-1 law.** _If X_ 1 _, X_ 2 _, . . . are i.i.d. and A_ ∈ _E then P_ ( _A_ ) ∈{0 _,_ 1} _._ 

_Proof._ Let _A_ ∈ _E_ . As in the proof of Kolmogorov’s 0-1 law, we will show that _A_ is independent of itself, that is, _P_ ( _A_ ) = _P_ ( _A_ ∩ _A_ ) = _P_ ( _A_ ) _P_ ( _A_ ) so _P_ ( _A_ ) ∈{0 _,_ 1}. Let _An_ ∈ _σ_ ( _X_ 1 _, . . . , Xn_ ) so that 

(a) _P_ ( _An�A_ ) → 0 

Here _A�B_ = ( _A_ − _B_ ) ∪ ( _B_ − _A_ ) is the symmetric difference. The existence of the _An_ ’s is proved in part ii of Lemma A.2.1. _An_ can be written as { _ω_ : ( _ω_ 1 _, . . . , ωn_ ) ∈ _Bn_ } with _Bn_ ∈ _S[n]_ . Let 

**==> picture [162 x 47] intentionally omitted <==**

Observing that _π_[2] is the identity (so we don’t have to worry about whether to write _π_ or _π_[−][1] ) and the coordinates are i.i.d. (so the permuted coordinates are) gives 

(b) _P_ ( _ω_ : _ω_ ∈ _An�A_ ) = _P_ ( _ω_ : _πω_ ∈ _An�A_ ) 

Now { _ω_ : _πω_ ∈ _A_ } = { _ω_ : _ω_ ∈ _A_ }, since _A_ is permutable, and 

**==> picture [201 x 10] intentionally omitted <==**

If we use _A_[′] _n_[to denote the last event then we have] 

**==> picture [266 x 12] intentionally omitted <==**

Combining (b) and (c) gives 

**==> picture [233 x 12] intentionally omitted <==**

_4.1 Stopping Times_ 

181 

It is easy to see that 

**==> picture [130 x 10] intentionally omitted <==**

so (d) implies _P_ ( _An_ ) _, P_ ( _A_[′] _n_[)][ →] _[P]_[(] _[A]_[).][Now] _[A]_[ −] _[C]_[⊂][(] _[A]_[ −] _[B]_[)][ ∪][(] _[B]_[ −] _[C]_[)][and,] with a similar inequality for _C_ − _A_ , implies _A�C_ ⊂ ( _A�B_ ) ∪ ( _B�C_ ). The last inequality, (d), and (a) imply 

**==> picture [193 x 12] intentionally omitted <==**

The last result implies 

**==> picture [230 x 32] intentionally omitted <==**

so _P_ ( _An_ ∩ _A_[′] _n_[)][ →] _[P]_[(] _[A]_[)] _[.]_[ But] _[ A][n]_[ and] _[ A]_[′] _n_[are independent, so] 

**==> picture [172 x 13] intentionally omitted <==**

This shows _P_ ( _A_ ) = _P_ ( _A_ )[2] and proves Theorem 4.1.1. 

■ 

A typical application of Theorem 4.1.1 is 

**Theorem 4.1.2.** _For a random walk on_ **R** _, there are only four possibilities, one of which has probability 1._ 

_(i) Sn_ = 0 _for all n._ 

_(ii) Sn_ →∞ _._ 

_(iii) Sn_ →−∞ _._ 

_(iv)_ −∞= lim inf _Sn <_ lim sup _Sn_ = ∞ _._ 

_Proof._ Theorem 4.1.1 implies lim sup _Sn_ is a constant _c_ ∈ [−∞ _,_ ∞]. Let _Sn_[′][=] _Sn_ +1 − _X_ 1. Since _Sn_[′][has][the][same][distribution][as] _[S][n]_[,][it][follows][that] _[c]_[ =] _[ c]_[ −] _[X]_[1][.] If _c_ is finite, subtracting _c_ from both sides we conclude _X_ 1 ≡ 0 and (i) occurs. Turning the last statement around, we see that if _X_ 1 ̸≡ 0, then _c_ = −∞ or ∞. The same analysis applies to the liminf. Discarding the impossible combination lim sup _Sn_ = −∞ and lim inf _Sn_ = +∞, we have proved the result. ■ 

**Exercise 4.1.1. Symmetric random walk.** Let _X_ 1 _, X_ 2 _, . . ._ ∈ **R** be i.i.d. with a distribution that is symmetric about 0 and nondegenerate (i.e., _P_ ( _Xi_ = 0) _<_ 1). Show that we are in case (iv) of Theorem 4.1.2. 

**Exercise 4.1.2.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _EXi_ = 0 and _EXi_[2][=] _[ σ]_[ 2][∈][(0] _[,]_[ ∞][).] Use the central limit theorem to conclude that we are in case (iv) of Theorem 4.1.2. Later in Exercise 4.1.11 you will show that _EXi_ = 0 and _P_ ( _Xi_ = 0) _<_ 1 is 

_Random Walks_ 

182 

The special case in which _P_ ( _Xi_ = 1) = _P_ ( _Xi_ = −1) = 1 _/_ 2 is called **simple random walk** . Since a simple random walk cannot skip over any integers, it follows from either exercise above that with probability 1 it visits every integer infinitely many times. 

Let _Fn_ = _σ_ ( _X_ 1 _, . . . , Xn_ ) = the information known at time _n_ . A random variable _N_ taking values in {1 _,_ 2 _, . . ._ } ∪{∞} is said to be a **stopping time** or an **optional random variable** if for every _n <_ ∞, { _N_ = _n_ } ∈ _Fn_ . If we think of _Sn_ as giving the (logarithm of the) price of a stock at time _n_ , and _N_ as the time we sell it, then the last definition says that the decision to sell at time _n_ must be based on the information known at that time. The last interpretation gives one explanation for the second name. _N_ is a time at which we can exercise an option to buy a stock. Chung prefers the second name because _N_ is “usually rather a momentary pause after which the process proceeds again: time marches on!” 

The canonical example of a stopping time is _N_ = inf{ _n_ : _Sn_ ∈ _A_ }, the **hitting time of A** . To check that this is a stopping time, we observe that 

**==> picture [230 x 11] intentionally omitted <==**

Two concrete examples of hitting times that have appeared above are 

**Example 4.1.1.** _N_ = inf{ _k_ : | _Sk_ | ≥ _x_ } from the proof of Theorem 2.5.2. 

**Example 4.1.2.** If the _Xi_ ≥ 0 and _Nt_ = sup{ _n_ : _Sn_ ≤ _t_ } is the random variable that first appeared in Example 2.4.1, then _Nt_ + 1 = inf{ _n_ : _Sn > t_ } is a stopping time. 

The next result allows us to construct new examples from the old ones. 

**Exercise 4.1.3.** If _S_ and _T_ are stopping times, then _S_ ∧ _T_ and _S_ ∨ _T_ are stopping times. Since constant times are stopping times, it follows that _S_ ∧ _n_ and _S_ ∨ _n_ are stopping times. 

**Exercise 4.1.4.** Suppose _S_ and _T_ are stopping times. Is _S_ + _T_ a stopping time? Give a proof or a counterexample. 

Associated with each stopping time _N_ is a _σ_ -field _FN_ = the information known at time _N_ . Formally, _FN_ is the collection of sets _A_ that have _A_ ∩{ _N_ = _n_ } ∈ _Fn_ for all _n <_ ∞, that is, when _N_ = _n_ , _A_ must be measurable with respect to the information known at time _n_ . Trivial but important examples of sets in _FN_ are { _N_ ≤ _n_ }, that is, _N_ is measurable with respect to _FN_ . 

**Exercise 4.1.5.** Show that if _Yn_ ∈ _Fn_ and _N_ is a stopping time, _YN_ ∈ _FN_ . As a corollary of this result, we see that if _f_ : _S_ → **R** is measurable, _Tn_ =[�] _m_ ≤ _n[f]_[ (] _[X][m]_[),] and _Mn_ = max _m_ ≤ _n Tm_ , then _TN_ and _MN_ ∈ _FN_ . An important special case is _S_ = **R** , _f_ ( _x_ ) = _x._ 

_4.1 Stopping Times_ 

183 

**Exercise 4.1.6.** Show that if _M_ ≤ _N_ are stopping times, then _FM_ ⊂ _FN ._ 

**Exercise 4.1.7.** Show that if _L_ ≤ _M_ and _A_ ∈ _FL_ , then 

**==> picture [172 x 34] intentionally omitted <==**

Our first result about _FN_ is 

**Theorem 4.1.3.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d., Fn_ = _σ_ ( _X_ 1 _, . . . , Xn_ ) _and N be a stopping time with P_ ( _N <_ ∞) _>_ 0 _. Conditional on_ { _N <_ ∞} _,_ { _XN_ + _n, n_ ≥ 1} _is independent of FN and has the same distribution as the original sequence._ 

_Proof._ By Theorem A.1.5, it is enough to show that if _A_ ∈ _FN_ and _Bj_ ∈ _S_ for 1 ≤ _j_ ≤ _k_ , then 

**==> picture [312 x 35] intentionally omitted <==**

where _µ_ ( _B_ ) = _P_ ( _Xi_ ∈ _B_ ). The method (“divide and conquer”) is one that we will see many times below. We break things down according to the value of _N_ in order to replace _N_ by _n_ and reduce to the case of a fixed time. 

**==> picture [346 x 54] intentionally omitted <==**

since _A_ ∩{ _N_ = _n_ } ∈ _Fn_ and that _σ_ -field is independent of _Xn_ +1 _, . . . , Xn_ + _k_ . Summing over _n_ now gives the desired result. ■ 

To delve further into properties of stopping times, we recall that we have supposed _�_ = _S_ **[N]** and define the **shift** _θ_ : _�_ → _�_ by 

**==> picture [166 x 11] intentionally omitted <==**

In words, we drop the first coordinate and shift the others one place to the left. The iterates of _θ_ are defined by composition. Let _θ_[1] = _θ_ , and for _k_ ≥ 2, let _θ[k]_ = _θ_ ◦ _θ[k]_[−][1] . Clearly, ( _θ[k] ω_ )( _n_ ) = _ω_ ( _n_ + _k_ ), _n_ = 1 _,_ 2 _, . . ._ To extend the last definition to stopping times, we let 

**==> picture [129 x 34] intentionally omitted <==**

Here _�_ is an extra point that we add to _�_ . According to the only joke in Blumenthal and Getoor (1968), _�_ is a “cemetery or heaven depending upon your point of view.” Seriously, _�_ is a convenience in making definitions like the next one. 

_Random Walks_ 

184 

**Example 4.1.3. Returns to 0.** For a concrete example of the use of _θ_ , suppose _S_ = **R** _[d]_ and let 

**==> picture [155 x 10] intentionally omitted <==**

where inf ∅= ∞, and we set _τ_ ( _�_ ) = ∞. If we let _τ_ 2( _ω_ ) = _τ_ ( _ω_ ) + _τ_ ( _θ[τ] ω_ ), then on { _τ <_ ∞} _,_ 

**==> picture [202 x 31] intentionally omitted <==**

**==> picture [226 x 11] intentionally omitted <==**

So _τ_ 2 is the time of the second visit to 0 (and thanks to the conventions _θ_[∞] _ω_ = _�_ and _τ_ ( _�_ ) = ∞, this is true for all _ω_ ). The last computation generalizes easily to show that if we let 

**==> picture [128 x 11] intentionally omitted <==**

then _τn_ is the time of the _n_ th visit to 0. 

If we have any stopping time _T_ , we can define its iterates by _T_ 0 = 0 and 

_Tn_ ( _ω_ ) = _Tn_ −1( _ω_ ) + _T_ ( _θ[T][n]_[−][1] _ω_ ) for _n_ ≥ 1 

If we assume _P_ = _µ_ × _µ_ × _. . ._ then 

**==> picture [240 x 11] intentionally omitted <==**

_Proof._ We will prove this by induction. The result is trivial when _n_ = 1. Suppose now that it is valid for _n_ − 1. Applying Theorem 4.1.3 to _N_ = _Tn_ −1, we see that _T_ ( _θ[T][n]_[−][1] ) _<_ ∞ is independent of _Tn_ −1 _<_ ∞ and has the same probability as _T <_ ∞, so 

**==> picture [249 x 33] intentionally omitted <==**

by the induction hypothesis. 

**==> picture [8 x 8] intentionally omitted <==**

Letting _tn_ = _T_ ( _θ[T][n]_[−][1] ), we can extend Theorem 4.1.3 to 

**==> picture [311 x 11] intentionally omitted <==**

**==> picture [123 x 11] intentionally omitted <==**

_are independent and identically distributed._ 

_Proof._ It is clear from Theorem 4.1.3 that _Vn_ and _V_ 1 have the same distribution. The independence follows from Theorem 4.1.3 and induction since _V_ 1 _, . . . , Vn_ −1 ∈ _F_ ( _Tn_ −1). ■ 

185 

_4.1 Stopping Times_ 

**Example 4.1.4. Ladder variables.** Let _α_ ( _ω_ ) = inf{ _n_ : _ω_ 1 + · · · + _ωn >_ 0} where inf ∅= ∞, and set _α_ ( _�_ ) = ∞. Let _α_ 0 = 0 and let 

**==> picture [132 x 11] intentionally omitted <==**

for _k_ ≥ 1. At time _αk_ , the random walk is at a record high value. 

The next three exercises investigate these times. 

**Exercise 4.1.8.** (i) If _P_ ( _α <_ ∞) _<_ 1 then _P_ (sup _Sn <_ ∞) = 1 _._ (ii) If _P_ ( _α <_ ∞) = 1, then _P_ (sup _Sn_ = ∞) = 1 _._ 

**Exercise 4.1.9.** Let _β_ = inf{ _n_ : _Sn <_ 0}. Prove that the four possibilities in Theorem 4.1.2 correspond to the four combinations of _P_ ( _α <_ ∞) _<_ 1 or = 1, and _P_ ( _β <_ ∞) _<_ 1 or = 1. 

**Exercise 4.1.10.** Let _S_ 0 = 0, _β_[¯] = inf{ _n_ ≥ 1 : _Sn_ ≤ 0} and 

**==> picture [306 x 12] intentionally omitted <==**

(i) Show 1 =[�] _[n] m_ =0 _[P]_[(] _[A] m[n]_[)][ =][ �] _[n] m_ =0 _[P]_[(] _[α][> m]_[)] _[P]_[( ¯] _[β][> n]_[ −] _[m]_[).] (ii) Let _n_ →∞ and conclude _Eα_ = 1 _/P_ ( _β_[¯] = ∞). 

**Exercise 4.1.11.** (i) Combine the last exercise with the proof of (ii) in Exercise 4.1.8 to conclude that if _EXi_ = 0, then _P_ ( _β_[¯] = ∞) = 0. (ii) Show that if we assume in addition that _P_ ( _Xi_ = 0) _<_ 1, then _P_ ( _β_ = ∞) = 0, and Exercise 4.1.9 implies we are in case (iv) of Theorem 4.1.2. 

A famous result about stopping times for random walks is: 

**Theorem 4.1.5. Wald’s equation.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with E_ | _Xi_ | _<_ ∞ _. If N is a stopping time with EN <_ ∞ _, then ESN_ = _EX_ 1 _EN._ 

_Proof._ First suppose the _Xi_ ≥ 0 _._ 

**==> picture [294 x 32] intentionally omitted <==**

Since the _Xi_ ≥ 0, we can interchange the order of summation (i.e., use Fubini’s theorem) to conclude that the last expression 

**==> picture [225 x 32] intentionally omitted <==**

186 

_Random Walks_ 

Now { _N_ ≥ _m_ } = { _N_ ≤ _m_ − 1} _[c]_ ∈ _Fm_ −1 and is independent of _Xm_ , so the last expression 

**==> picture [154 x 31] intentionally omitted <==**

To prove the result in general, we run the last argument backwards. If we have _EN <_ ∞ then 

**==> picture [250 x 32] intentionally omitted <==**

The last formula shows that the double sum converges absolutely in one order, so Fubini’s theorem gives 

**==> picture [226 x 32] intentionally omitted <==**

Using the independence of { _N_ ≥ _m_ } ∈ _Fm_ −1 and _Xm_ , and rewriting the last identity, it follows that 

**==> picture [124 x 31] intentionally omitted <==**

Since the left-hand side is _EN EX_ 1, the proof is complete. 

**==> picture [8 x 8] intentionally omitted <==**

**Exercise 4.1.12.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. uniform on (0,1), let _Sn_ = _X_ 1 + · · · + _Xn_ , and let _T_ = inf{ _n_ : _Sn >_ 1}. Show that _P_ ( _T > n_ ) = 1 _/n_ !, so _ET_ = _e_ and _EST_ = _e/_ 2 _._ 

**Example 4.1.5. Simple random walk.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _Xi_ = 1) = 1 _/_ 2 and _P_ ( _Xi_ = −1) = 1 _/_ 2. Let _a <_ 0 _< b_ be integers and let _N_ = inf{ _n_ : _Sn_ ̸∈ ( _a, b_ )}. To apply Theorem 4.1.5, we have to check that _EN <_ ∞. To do this, we observe that if _x_ ∈ ( _a, b_ ), then 

**==> picture [139 x 13] intentionally omitted <==**

since _b_ − _a_ steps of size +1 in a row will take us out of the interval. Iterating the last inequality, it follows that 

**==> picture [157 x 15] intentionally omitted <==**

so _EN <_ ∞. Applying Theorem 4.1.5 now gives _ESN_ = 0 or 

**==> picture [145 x 11] intentionally omitted <==**

Since _P_ ( _SN_ = _b_ ) + _P_ ( _SN_ = _a_ ) = 1, it follows that ( _b_ − _a_ ) _P_ ( _SN_ = _b_ ) = − _a_ , so 

**==> picture [205 x 24] intentionally omitted <==**

_4.1 Stopping Times_ 

187 

Letting _Ta_ = inf{ _n_ : _Sn_ = _a_ }, we can write the last conclusion as 

**==> picture [264 x 24] intentionally omitted <==**

Setting _b_ = _M_ and letting _M_ →∞ gives 

**==> picture [146 x 10] intentionally omitted <==**

for all _a <_ 0. From symmetry (and the fact that _T_ 0 ≡ 0), it follows that 

**==> picture [251 x 11] intentionally omitted <==**

Our final fact about _Tx_ is that _ETx_ = ∞ for _x_ ̸= 0. To prove this, note that if _ETx <_ ∞ then Theorem 4.1.5 would imply 

**==> picture [120 x 11] intentionally omitted <==**

In Section 4.3, we will compute the distribution of _T_ 1 and show that 

**==> picture [93 x 13] intentionally omitted <==**

**Exercise 4.1.13. Asymmetric simple random walk.** Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _P_ ( _X_ 1 = 1) = _p >_ 1 _/_ 2 and _P_ ( _X_ 1 = −1) = 1 − _p_ , and let _Sn_ = _X_ 1 + · · · + _Xn._ Let _α_ = inf{ _m_ : _Sm >_ 0} and _β_ = inf{ _n_ : _Sn <_ 0}. 

(i) Use Exercise 4.1.9 to conclude that _P_ ( _α <_ ∞) = 1 and _P_ ( _β <_ ∞) _<_ 1 _._ 

(ii) If _Y_ = inf _Sn_ , then _P_ ( _Y_ ≤− _k_ ) = _P_ ( _β <_ ∞) _[k] ._ 

(iii) Apply Wald’s equation to _α_ ∧ _n_ and let _n_ →∞ to get _Eα_ = 1 _/EX_ 1 = 

1 _/_ (2 _p_ − 1) _._ Comparing with Exercise 4.1.10 shows _P_ ( _β_[¯] = ∞) = 2 _p_ − 1 _._ 

**Exercise 4.1.14. An optimal stopping problem.** Let _Xn_ , _n_ ≥ 1 be i.i.d. with _EX_[+] 1 _[<]_[ ∞][and let] 

**==> picture [93 x 17] intentionally omitted <==**

That is, we are looking for a large value of _X_ , but we have to pay _c >_ 0 for each observation. (i) Let _T_ = inf{ _n_ : _Xn > a_ }, _p_ = _P_ ( _Xn > a_ ), and compute _EYT_ . (ii) Let _α_ (possibly _<_ 0) be the unique solution of _E_ ( _X_ 1 − _α_ )[+] = _c_ . Show that _EYT_ = _α_ in this case and use the inequality 

**==> picture [136 x 31] intentionally omitted <==**

for _n_ ≥ 1 to conclude that if _τ_ ≥ 1 is a stopping time with _Eτ <_ ∞, then _EYτ_ ≤ _α_ . The analysis above assumes that you have to play at least once. If the optimal _α <_ 0, then you shouldn’t play at all. 

**Theorem 4.1.6. Wald’s second equation.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EXn_ = 0 _and EXn_[2][=] _[ σ]_[ 2] _[<]_[ ∞] _[. If][ T][is a stopping time with][ ET][<]_[ ∞] _[, then][ ES] T_[2][=] _[ σ]_[ 2] _[ET][ .]_ 

_Random Walks_ 

188 

_Proof._ Using the definitions and then taking expected value 

**==> picture [195 x 36] intentionally omitted <==**

since _EXn_ = 0 and _Xn_ is independent of _Sn_ −1 and 1( _T_ ≥ _n_ ) ∈ _Fn_ −1. [The expectation of _Sn_ −1 _Xn_ exists since both random variables are in _L_[2] .] From the last equality and induction we get 

**==> picture [124 x 31] intentionally omitted <==**

**==> picture [179 x 32] intentionally omitted <==**

The second equality follows from the first applied to _Xm_ +1 _, Xm_ +2 _, . . ._ . The second equality implies that _ST_ ∧ _n_ is a Cauchy sequence in _L_[2] , so letting _n_ →∞ in the first, it follows that _EST_[2][=] _[ σ]_[ 2] _[ET]_[ .] ■ 

**Example 4.1.6. Simple random walk, II.** Continuing Example 4.1.5 we investigate _N_ = inf{ _Sn_ ̸∈ ( _a, b_ )}. We have shown that _EN <_ ∞. Since _σ_[2] = 1, it follows from Theorem 4.1.6 and (4.1.2) that 

**==> picture [193 x 24] intentionally omitted <==**

If _b_ = _L_ and _a_ = − _L_ , _EN_ = _L_[2] . 

An amusing consequence of Theorem 4.1.6 is 

**Theorem 4.1.7.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EXn_ = 0 _and EXn_[2][=][ 1] _[,][and][let] Tc_ = inf{ _n_ ≥ 1 : | _Sn_ | _> cn_[1] _[/]_[2] } _._ 

**==> picture [114 x 34] intentionally omitted <==**

_Proof._ One half of this is easy. If _ETc <_ ∞ then, the previous exercise implies _ETc_ = _E_ ( _ST_[2] _c_[)] _[ > c]_[2] _[ET][c]_[,][a][contradiction][if] _[c]_[ ≥][1.][To][prove][the][other][direction,] we let _τ_ = _Tc_ ∧ _n_ and observe _Sτ_[2] −1[≤] _[c]_[2][(] _[τ]_[−][1),][so][using][the][Cauchy-Schwarz] inequality 

_Eτ_ = _ESτ_[2][=] _[ ES] τ_[2] −1[+][ 2] _[E]_[(] _[S][τ]_[−][1] _[X][τ]_[)][ +] _[ EX] τ_[2] ≤ _c_[2] _Eτ_ + 2 _c_ ( _Eτ EXτ_[2][)][1] _[/]_[2][ +] _[ EX] τ_[2] To complete the proof now, we will show 

**Lemma 4.1.8.** _If T is a stopping time with ET_ = ∞ _, then_ 

**==> picture [105 x 14] intentionally omitted <==**

_4.2 Recurrence_ 

189 

Theorem 4.1.7 follows, for if _ϵ <_ 1 − _c_[2] and _n_ is large, we will have _Eτ_ ≤ ( _c_[2] + _ϵ_ ) _Eτ_ , a contradiction. 

## _Proof._ We begin by writing 

**==> picture [332 x 33] intentionally omitted <==**

The first term is ≤ _ϵE_ ( _T_ ∧ _n_ ). To bound the second, choose _N_ ≥ 1 so that for _n_ ≥ _N_ 

**==> picture [115 x 33] intentionally omitted <==**

This is possible since the dominated convergence theorem implies _E_ ( _Xj_[2][;] _[ X] j_[2] _[>] ϵj_ ) → 0 as _j_ →∞. For the first part of the sum, we use a trivial bound 

**==> picture [186 x 34] intentionally omitted <==**

To bound the remainder of the sum, we note (i) _Xj_[2][≥][0; (ii)][ {] _[T]_[∧] _[n]_[ ≥] _[j]_[}][ is][ ∈] _[F][j]_[−][1] and hence is independent of _Xj_[2][1] ( _Xj_[2] _[>ϵj]_[)][,][(iii)][use][some][trivial][arithmetic,][(iv)][use] Fubini’s theorem and enlarge the range of _j_ , (v) use the choice of _N_ and a trivial inequality 

**==> picture [359 x 118] intentionally omitted <==**

Combining our estimates shows 

**==> picture [144 x 14] intentionally omitted <==**

Letting _n_ →∞ and noting _E_ ( _T_ ∧ _n_ ) →∞, we have 

**==> picture [139 x 20] intentionally omitted <==**

where _ϵ_ is arbitrary. 

**==> picture [9 x 7] intentionally omitted <==**

## **4.2 Recurrence** 

Throughout this section, _Sn_ will be a random walk, that is, _Sn_ = _X_ 1 + · · · + _Xn_ where _X_ 1 _, X_ 2 _, . . ._ are i.i.d., and we will investigate the question mentioned at the 

_Random Walks_ 

190 

beginning of the chapter. Does the sequence _S_ 1( _ω_ ) _, S_ 2( _ω_ ) _, . . ._ return to (or near) 0 infinitely often? The answer to the last question is either Yes or No, and the random walk is called recurrent or transient accordingly. We begin with some definitions that formulate the question precisely and a result that establishes a dichotomy between the two cases. 

The number _x_ ∈ **R** _[d]_ is said to be a **recurrent value** for the random walk _Sn_ if for every _ϵ >_ 0, _P_ (∥ _Sn_ − _x_ ∥ _< ϵ_ i.o.) = 1 _._ Here ∥ _x_ ∥= sup | _xi_ |. The reader will see the reason for this choice of norm in the proof of Lemma 4.2.5. The Hewitt-Savage 0-1 law, Theorem 4.1.1, implies that if the last probability is _<_ 1, it is 0. Our first result shows that to know the set of recurrent values, it is enough to check _x_ = 0. A number _x_ is said to be a **possible value** of the random walk if for any _ϵ >_ 0, there is an _n_ so that _P_ (∥ _Sn_ − _x_ ∥ _< ϵ_ ) _>_ 0 _._ 

**Theorem 4.2.1.** _The set V of recurrent values is either_ ∅ _or a closed subgroup of_ **R** _[d] . In the second case, V_ = _U, the set of possible values._ 

_Proof._ Suppose _V_ ̸= ∅. It is clear that _V[c]_ is open, so _V_ is closed. To prove that _V_ is a group, we will first show that 

(∗) if _x_ ∈ _U_ and _y_ ∈ _V_ then _y_ − _x_ ∈ _V_ . 

This statement has been formulated so that once it is established, the result follows easily. Let 

**==> picture [183 x 11] intentionally omitted <==**

If _y_ − _x_ ∈ _/ V_ , there is an _ϵ >_ 0 and _m_ ≥ 1 so that _p_ 2 _ϵ,m_ ( _y_ − _x_ ) _>_ 0. Since _x_ ∈ _U_ , there is a _k_ so that _P_ (∥ _Sk_ − _x_ ∥ _< ϵ_ ) _>_ 0. Since 

**==> picture [284 x 12] intentionally omitted <==**

and is independent of {∥ _Sk_ − _x_ ∥ _< ϵ_ }, it follows that 

**==> picture [211 x 12] intentionally omitted <==**

contradicting _y_ ∈ _V_ , so _y_ − _x_ ∈ _V_ . 

To conclude that _V_ is a group when _V_ ̸= ∅, let _q, r_ ∈ _V_ , and observe: (i) taking _x_ = _y_ = _r_ in (∗) shows 0 ∈ _V_ , (ii) taking _x_ = _r_ , _y_ = 0 shows − _r_ ∈ _V_ , and (iii) taking _x_ = − _r_ , _y_ = _q_ shows _q_ + _r_ ∈ _V_ . To prove that _V_ = _U_ now, observe that if _u_ ∈ _U_ taking _x_ = _u_ , _y_ = 0 shows − _u_ ∈ _V_ , and since _V_ is a group, it follows that _u_ ∈ _V_ . ■ 

If _V_ = ∅, the random walk is said to be **transient** ; otherwise it is called **recurrent** . Before plunging into the technicalities needed to treat a general random walk, we begin by analyzing the special case Polya considered in 1921. Legend has it that Polya thought of this problem while wandering around in a park near Z¨urich when he noticed that he kept encountering the same young couple. History does not record what the young couple thought. 

_4.2 Recurrence_ 

191 

**Example 4.2.1. Simple random walk on Z** _**[d]**_ **.** 

**==> picture [164 x 12] intentionally omitted <==**

for each of the _d_ unit vectors _ej_ . To analyze this case, we begin with a result that is valid for any random walk. Let _τ_ 0 = 0 and _τn_ = inf{ _m > τn_ −1 : _Sm_ = 0} be the time of the _n_ th return to 0. From (4.1.1), it follows that 

**==> picture [122 x 11] intentionally omitted <==**

a fact that leads easily to: 

**Theorem 4.2.2.** _For any random walk, the following are equivalent: (i) P_ ( _τ_ 1 _<_ ∞) = 1 _, (ii) P_ ( _Sm_ = 0 _i.o._ ) = 1 _, and (iii)_[�][∞] _m_ =0 _[P]_[(] _[S][m]_[=][ 0)][ = ∞] _[.]_ 

_Proof._ If _P_ ( _τ_ 1 _<_ ∞) = 1, then _P_ ( _τn <_ ∞) = 1 for all _n_ and _P_ ( _Sm_ = 0 i.o.) = 1. Let 

**==> picture [135 x 31] intentionally omitted <==**

be the number of visits to 0, counting the visit at time 0. Taking expected value and using Fubini’s theorem to put the expected value inside the sum: 

**==> picture [191 x 72] intentionally omitted <==**

The second equality shows that (ii) implies (iii) and, in combination with the last two, shows that if (i) is false, then (iii) is false (i.e., (iii) implies (i)). ■ 

**Theorem 4.2.3.** _Simple random walk is recurrent in d_ ≤ 2 _and transient in d_ ≥ 3 _._ 

To steal a joke from Kakutani (UCLA colloquium talk): “A drunk man will eventually find his way home, but a drunk bird may get lost forever.” 

_Proof._ Let _ρd_ ( _m_ ) = _P_ ( _Sm_ = 0). _ρd_ ( _m_ ) is 0 if _m_ is odd. From Theorem 3.1.3, we get _ρ_ 1(2 _n_ ) ∼ ( _πn_ )[−][1] _[/]_[2] as _n_ →∞. This and Theorem 4.2.2 gives the result in one dimension. Our next step is 

_Simple random walk is recurrent in two dimensions._ Note that in order for _S_ 2 _n_ = 0, we must for some 0 ≤ _m_ ≤ _n_ have _m_ up steps, _m_ down steps, _n_ − _m_ to the left, 

_Random Walks_ 

192 

and _n_ − _m_ to the right, so 

**==> picture [287 x 71] intentionally omitted <==**

To see the next-to-last equality, consider choosing _n_ students from a class with _n_ boys and _n_ girls and observe that for some 0 ≤ _m_ ≤ _n_ , you must choose _m_ boys and _n_ − _m_ girls. Using the asymptotic formula _ρ_ 1(2 _n_ ) ∼ ( _πn_ )[−][1] _[/]_[2] , we get _ρ_ 2(2 _n_ ) ∼ ( _πn_ )[−][1] . Since[�] _n_[−][1] = ∞, the result follows from Theorem 4.2.2. 

**Remark.** For a direct proof of _ρ_ 2(2 _n_ ) = _ρ_ 1(2 _n_ )[2] , note that if _Tn_[1][and] _[T]_[ 2] _n_[are] independent, one-dimensional random walks, then _Tn_ jumps from _x_ to _x_ + (1 _,_ 1), _x_ + (1 _,_ −1), _x_ + (−1 _,_ 1), and _x_ + (−1 _,_ −1) with equal probability, so rotating _Tn_ by 45 degrees and dividing by ~~√~~ 2 gives _Sn._ 

_Simple random walk is transient in three dimensions._ Intuitively, this holds since the probability of being back at 0 after 2 _n_ steps is ∼ _cn_[−][3] _[/]_[2] , and this is summable. We will not compute the probability exactly but will get an upper bound of the right order of magnitude. Again, since the number of steps in the directions ± _ei_ must be equal for _i_ = 1 _,_ 2 _,_ 3, 

**==> picture [221 x 106] intentionally omitted <==**

where in the last inequality we have used the fact that if _aj,k_ are ≥ 0 and sum to 1, then[�] _j,k[a] j,k_[2][≤][max] _[j,k][ a][j,k]_[. Our last step is to show] 

**==> picture [155 x 26] intentionally omitted <==**

To do this, we note that (a) if any of the numbers _j_ , _k_ or _n_ − _j_ − _k_ is _<_ [ _n/_ 3], increasing the smallest number and decreasing the largest number decreases the denominator (since _x_ (1 − _x_ ) is maximized at 1/2), so the maximum occurs when all three numbers are as close as possible to _n/_ 3; (b) Stirling’s formula implies 

**==> picture [295 x 27] intentionally omitted <==**

Taking _j_ and _k_ within 1 of _n/_ 3 the first term on the right is ≤ _C_ 3 _[n]_ , and the desired result follows. 

_4.2 Recurrence_ 

193 

_Simple random walk is transient in d > 3._ Let _Tn_ = ( _Sn_[1] _[, S] n_[2] _[, S] n_[3][),] _[N]_[(0)][ =][ 0][and] _N_ ( _n_ ) = inf{ _m > N_ ( _n_ − 1) : _Tm_ ̸= _TN_ ( _n_ −1)}. It is easy to see that _TN_ ( _n_ ) is a threedimensional simple random walk. Since _TN_ ( _n_ ) returns infinitely often to 0 with probability 0 and the first three coordinates are constant in between the _N_ ( _n_ ), _Sn_ is transient. ■ 

**Remark.** Let _πd_ = _P_ ( _Sn_ = 0 for some _n_ ≥ 1) be the probability that simple random walk on **Z** _[d]_ returns to 0. The last display in the proof of Theorem 4.2.2 implies 

**==> picture [238 x 31] intentionally omitted <==**

In _d_ = 3, _P_ ( _S_ 2 _n_ = 0) ∼ _Cn_[−][3] _[/]_[2] so[�][∞] _n_ = _N[P]_[(] _[S]_[2] _[n]_[=][ 0)][ ∼] _[C]_[′] _[N]_[−][1] _[/]_[2][,][and][the][series] converges rather slowly. For example, if we want to compute the return probability to five decimal places, we would need 10[10] terms. At the end of the section, we will give another formula that leads very easily to accurate results. 

The rest of this section is devoted to proving the following facts about random walks: 

- r _Sn_ is recurrent in _d_ = 1 if _Sn/n_ → 0 in probability. 

- r _Sn_ is recurrent in _d_ = 2 if _Sn/n_ 1 _/_ 2 ⇒ a nondegenerate normal distribution. 

- r _Sn_ is transient in _d_ ≥ 3 if it is “truly three-dimensional.” 

To prove the last result, we will give a necessary and sufficient condition for recurrence. 

The first step in deriving these results is to generalize Theorem 4.2.2. 

**Lemma 4.2.4.** _If_[�][∞] _n_ =1 _[P]_[(][∥] _[S][n]_[∥] _[< ϵ]_[)] _[ <]_[ ∞] _[, then][ P]_[(][∥] _[S][n]_[∥] _[< ϵ][i.o.]_[)][ =][ 0] _[.] If_[�][∞] _n_ =1 _[P]_[(][∥] _[S][n]_[∥] _[< ϵ]_[)][ = ∞] _[then][ P]_[(][∥] _[S][n]_[∥] _[<]_[ 2] _[ϵ][i.o.]_[)][ =][ 1] _[.]_ 

_Proof._ The first conclusion follows from the Borel-Cantelli lemma. To prove the second, let _F_ = {∥ _Sn_ ∥ _< ϵ_ i.o.} _[c]_ . Breaking things down according to the last time ∥ _Sn_ ∥ _< ϵ_ , 

**==> picture [274 x 112] intentionally omitted <==**

_Random Walks_ 

194 

where _ρδ,k_ = _P_ (∥ _Sn_ ∥≥ _δ_ for all _n_ ≥ _k_ ). Since _P_ ( _F_ ) ≤ 1, and 

**==> picture [103 x 32] intentionally omitted <==**

it follows that _ρ_ 2 _ϵ,_ 1 = 0. To extend this conclusion to _ρ_ 2 _ϵ,k_ with _k_ ≥ 2, let 

**==> picture [208 x 10] intentionally omitted <==**

Since any _ω_ can be in at most _k_ of the _Am_ , repeating the argument above gives 

**==> picture [179 x 31] intentionally omitted <==**

So _ρ_ 2 _ϵ,k_ = _P_ (∥ _Sn_ ∥≥ 2 _ϵ_ for all _j_ ≥ _k_ ) = 0, and since _k_ is arbitrary, the desired conclusion follows. ■ 

Our second step is to show that the convergence or divergence of the sums in Lemma 4.2.4 is independent of _ϵ_ . The previous proof works for any norm. For the next one, we need ∥ _x_ ∥= sup _i_ | _xi_ |. 

**Lemma 4.2.5.** _Let m be an integer_ ≥ 2 _._ 

**==> picture [201 x 32] intentionally omitted <==**

_Proof._ We begin by observing 

**==> picture [225 x 31] intentionally omitted <==**

where the inner sum is over _k_ ∈{− _m, . . . , m_ − 1} _[d]_ . If we let 

**==> picture [157 x 13] intentionally omitted <==**

then breaking things down according to the value of _Tk_ and using Fubini’s theorem gives 

**==> picture [287 x 72] intentionally omitted <==**

Since { _Tk_ = _ℓ_ } and {∥ _Sn_ − _Sℓ_ ∥ _< ϵ_ } are independent, the last sum 

**==> picture [245 x 33] intentionally omitted <==**

Since there are (2 _m_ ) _[d]_ values of _k_ in {− _m, . . . , m_ − 1} _[d]_ , the proof is complete. ■ 

195 

_4.2 Recurrence_ 

Combining Lemmas 4.2.4 and 4.2.5 gives: 

**Theorem 4.2.6.** _The convergence (resp. divergence) of_[�] _n[P]_[(][∥] _[S][n]_[∥] _[< ϵ]_[)] _[for][a] single value of ϵ >_ 0 _is sufficient for transience (resp. recurrence)._ 

In _d_ = 1, if _EXi_ = _µ_ ̸= 0, then the strong law of large numbers implies _Sn/n_ → _µ_ , so | _Sn_ | →∞ and _Sn_ is transient. As a converse, we have 

**Theorem 4.2.7. Chung-Fuchs theorem.** _Suppose d_ = 1 _. If the weak law of large numbers holds in the form Sn/n_ → 0 _in probability, then Sn is recurrent._ 

_Proof._ Let _un_ ( _x_ ) = _P_ (| _Sn_ | _< x_ ) for _x >_ 0. Lemma 4.2.5 implies 

**==> picture [206 x 33] intentionally omitted <==**

for any _A <_ ∞ since _un_ ( _x_ ) ≥ 0 and is increasing in _x_ . By hypothesis _un_ ( _n/A_ ) → 1, so letting _m_ →∞ and noticing the right-hand side is _A/_ 2 times the average of the _Am_ terms 

**==> picture [75 x 32] intentionally omitted <==**

Since _A_ is arbitrary, the sum must be ∞, and the desired conclusion follows from Theorem 4.2.6. ■ 

**Theorem 4.2.8.** _If Sn is a random walk in_ **R**[2] _and Sn/n_[1] _[/]_[2] ⇒ _a nondegenerate normal distribution, then Sn is recurrent._ 

**Remark.** The conclusion is also true if the limit is degenerate, but in that case the random walk is essentially one- (or zero)-dimensional, and the result follows from the Chung-Fuchs theorem. 

_Proof._ Let _u_ ( _n, m_ ) = _P_ (∥ _Sn_ ∥ _< m_ ). Lemma 4.2.5 implies 

**==> picture [152 x 31] intentionally omitted <==**

If _m/_ ~~[√]~~ _n_ → _c_ , then 

**==> picture [117 x 27] intentionally omitted <==**

196 

_Random Walks_ 

where _n_ ( _x_ ) is the density of the limiting normal distribution. If we use _ρ_ ( _c_ ) to denote the right-hand side and let _n_ = [ _θm_[2] ], it follows that _u_ ([ _θm_[2] ] _, m_ ) → _ρ_ ( _θ_[−][1] _[/]_[2] ). If we write 

**==> picture [174 x 32] intentionally omitted <==**

let _m_ →∞, and use Fatou’s lemma, we get 

**==> picture [224 x 32] intentionally omitted <==**

Since the normal density is positive and continuous at 0, 

**==> picture [155 x 27] intentionally omitted <==**

as _c_ → 0. So _ρ_ ( _θ_[−][1] _[/]_[2] ) ∼ 4 _n_ (0) _/θ_ as _θ_ →∞, the integral diverges, and backtracking to the first inequality in the proof, it follows that[�][∞] _n_ =0 _[u]_[(] _[n,]_[ 1)][ = ∞][, proving] the result. ■ 

We come now to the promised necessary and sufficient condition for recurrence. Here _φ_ = _E_ exp( _it_ · _Xj_ ) is the ch.f. of one step of the random walk. 

**Theorem 4.2.9.** _Let δ >_ 0 _. Sn is recurrent if and only if_ 

**==> picture [130 x 28] intentionally omitted <==**

We will prove a weaker result: 

**Theorem 4.2.10.** _Let δ >_ 0 _. Sn is recurrent if and only if_ 

**==> picture [152 x 27] intentionally omitted <==**

**Remark.** Half of the work needed to get the first result from the second is trivial. 

**==> picture [213 x 26] intentionally omitted <==**

so Fatou’s lemma shows that if the integral is infinite, the walk is recurrent. The other direction is rather difficult: the second result is in Chung and Fuchs (1951), but a proof of the first result had to wait for Ornstein (1969) and Stone (1969) to solve the problem independently. Their proofs use a trick to reduce to the case where the increments have a density and then a second trick to deal with that case, so we will not give the details here. The reader can consult either of the sources cited or Port and Stone (1969), where the result is demonstrated for random walks on Abelian groups. 

_4.2 Recurrence_ 

197 

_Proof._ The first ingredient in the solution is the 

**Lemma 4.2.11. Parseval relation.** _Let µ and ν be probability measures on_ **R** _[d] with ch.f.’s ϕ and ψ._ 

**==> picture [136 x 25] intentionally omitted <==**

_Proof._ Since _e[it]_[·] _[x]_ is bounded, Fubini’s theorem implies 

**==> picture [350 x 25] intentionally omitted <==**

Our second ingredient is a little calculus. 

**==> picture [233 x 12] intentionally omitted <==**

_Proof._ It suffices to prove the result for _x >_ 0. If _z_ ≤ _π/_ 3, then cos _z_ ≥ 1 _/_ 2, 

**==> picture [190 x 60] intentionally omitted <==**

which proves the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

From Example 3.3.5, we see that the density 

**==> picture [197 x 24] intentionally omitted <==**

has ch.f. 2(1 − cos _δt_ ) _/_ ( _δt_ )[2] . Let _µn_ denote the distribution of _Sn_ . Using Lemma 4.2.12 (note _π/_ 3 ≥ 1) and then Lemma 4.2.11, we have 

**==> picture [220 x 75] intentionally omitted <==**

Our next step is to sum from 0 to ∞. To be able to interchange the sum and the integral, we first multiply by _r[n]_ , where _r <_ 1: 

**==> picture [267 x 33] intentionally omitted <==**

_Random Walks_ 

198 

Symmetry dictates that the integral on the right is real, so we can take the real part without affecting its value. Letting _r_ ↑ 1 and using ( _δ_ −| _x_ |) _/δ_ ≤ 1 

**==> picture [253 x 32] intentionally omitted <==**

and using Theorem 4.2.6 gives half of Theorem 4.2.10. 

To prove the other direction, we begin by noting that Example 3.3.8 shows that the density (1 − cos( _x/δ_ )) _/πx_[2] _/δ_ has ch.f. 1 −| _δt_ | when | _t_ | ≤ 1 _/δ_ , 0 otherwise. Using 1 ≥[�] _[d] i_ =1[(1][ −|] _[δx][i]_[|][) and then Lemma][ 4.2.11][,] 

**==> picture [225 x 75] intentionally omitted <==**

Multiplying by _r[n]_ and summing gives 

**==> picture [254 x 33] intentionally omitted <==**

The last integral is real, so its value is unaffected if we integrate only the real part of the integrand. If we do this and apply Lemma 4.2.12, we get 

**==> picture [252 x 31] intentionally omitted <==**

Letting _r_ ↑ 1 and using Theorem 4.2.6 now completes the proof of Theorem 4.2.10. ■ 

We will now consider some examples. Our goal in _d_ = 1 and _d_ = 2 is to convince you that the conditions in Theorems 4.2.7 and 4.2.8 are close to the best possible. 

_d_ = _1._ Consider the symmetric stable laws that have ch.f. _ϕ_ ( _t_ ) = exp(−| _t_ | _[α]_ ). To avoid using facts that we have not proved, we will obtain our conclusions from Theorem 4.2.10. It is not hard to use that form of the criterion in this case since 

**==> picture [189 x 31] intentionally omitted <==**

From this, it follows that the corresponding random walk is transient for _α <_ 1 and recurrent for _α_ ≥ 1. The case _α >_ 1 is covered by Theorem 4.2.7 since these random walks have mean 0. The result for _α_ = 1 is new because the Cauchy distribution does not satisfy _Sn/n_ → 0 in probability. The random walks with _α <_ 1 are interesting because Theorem 4.1.2 implies (see Exercise 4.1.1) 

**==> picture [161 x 11] intentionally omitted <==**

but _P_ (| _Sn_ | _< M_ i.o.) = 0 for any _M <_ ∞. 

_4.2 Recurrence_ 

199 

**Remark.** The stable law examples are misleading in one respect. Shepp (1964) proved that recurrent random walks may have arbitrarily large tails. To be precise, given a function _ϵ_ ( _x_ ) ↓ 0 as _x_ ↑∞, there is a recurrent random walk with _P_ (| _X_ 1| ≥ _x_ ) ≥ _ϵ_ ( _x_ ) for large _x_ . 

_d_ = _2._ Let _α <_ 2, and let _ϕ_ ( _t_ ) = exp(−| _t_ | _[α]_ ) where | _t_ | = ( _t_ 1[2][+] _[ t]_ 2[2][)][1] _[/]_[2][.] _[ϕ]_[is][the] characteristic function of a random vector ( _X_ 1 _, X_ 2) that has two nice properties: 

(i) the distribution of ( _X_ 1 _, X_ 2) is invariant under rotations, 

(ii) _X_ 1 and _X_ 2 have symmetric stable laws with index _α._ 

Again, 1 − _rϕ_ ( _t_ ) ↓ 1 − exp(−| _t_ | _[α]_ ) as _r_ ↑ 1 and 1 − exp(−| _t_ | _[α]_ ) ∼| _t_ | _[α]_ as _t_ → 0. Changing to polar coordinates and noticing 

**==> picture [98 x 28] intentionally omitted <==**

when 1 − _α >_ −1 shows that the random walks with ch.f. exp(−| _t_ | _[α]_ ), _α <_ 2 are transient. When _p < α_ , we have _E_ | _X_ 1| _[p] <_ ∞ by Exercise 3.7.5, so these examples show that Theorem 4.2.8 is reasonably sharp. 

_δ d_ ≥ _3._ The integral �0 _[dx x][d]_[−][1] _[ x]_[−][2] _[<]_[ ∞][, so if a random walk is recurrent in] _[ d]_[≥][3,] its ch.f. must → 1 faster than _t_[2] . In Exercise 3.3.19, we observed that (in one dimension) if _ϕ_ ( _r_ ) = 1 + _o_ ( _r_[2] ), then _ϕ_ ( _r_ ) ≡ 1. By considering _ϕ_ ( _rθ_ ) where _r_ is real and _θ_ is a fixed vector, the last conclusion generalizes easily to **R** _[d]_ , _d >_ 1, and suggests that once we exclude walks that stay on a plane through 0, no threedimensional random walks are recurrent. 

A random walk in **R**[3] is **truly three-dimensional** if the distribution of _X_ 1 has _P_ ( _X_ 1 · _θ_ ̸= 0) _>_ 0 for all _θ_ ̸= 0 _._ 

**Theorem 4.2.13.** _No truly three-dimensional random walk is recurrent._ 

_Proof._ We will deduce the result from Theorem 4.2.10. We begin with some ¯ arithmetic. If _z_ is complex, the conjugate of 1 − _z_ is 1 − _z_ , so 

**==> picture [232 x 26] intentionally omitted <==**

If _z_ = _a_ + _bi_ with _a_ ≤ 1, then using the previous formula and dropping the _b_[2] from the denominator, 

**==> picture [159 x 26] intentionally omitted <==**

Taking _z_ = _rφ_ ( _t_ ) and supposing for the second inequality that 0 ≤ Re _φ_ ( _t_ ) ≤ 1, we have 

**==> picture [289 x 26] intentionally omitted <==**

_Random Walks_ 

200 

The last calculation shows that it is enough to estimate 

**==> picture [293 x 30] intentionally omitted <==**

by Lemma 4.2.12. Writing _t_ = _ρθ_ where _θ_ ∈ _S_ = { _x_ : | _x_ | = 1} gives 

(b) 

**==> picture [201 x 30] intentionally omitted <==**

Fatou’s lemma implies that if we let _ρ_ → 0 and _θ_ ( _ρ_ ) → _θ_ , then 

**==> picture [312 x 28] intentionally omitted <==**

I claim that this implies that for _ρ < ρ_ 0 

**==> picture [261 x 27] intentionally omitted <==**

To get the last conclusion, observe that if it is false, then for _ρ_ = 1 _/n_ there is a _θn_ so that 

**==> picture [143 x 28] intentionally omitted <==**

All the _θn_ lie in _S_ , a compact set, so if we pick a convergent subsequence, we contradict (c). Combining (b) and (d) gives 

**==> picture [111 x 13] intentionally omitted <==**

Using the last result and (a) then changing to polar coordinates, we see that if _δ_ is small (so Re _φ_ ( _y_ ) ≥ 0 on (− _δ, δ_ ) _[d]_ ) 

**==> picture [284 x 64] intentionally omitted <==**

when _d >_ 2, so the desired result follows from Theorem 4.2.10. ■ 

**Remark.** The analysis becomes much simpler when we consider random walks on **Z** _[d]_ . The inversion formula given in Exercise 3.3.2 implies 

**==> picture [165 x 27] intentionally omitted <==**

Multiplying by _r[n]_ and summing gives 

**==> picture [214 x 32] intentionally omitted <==**

_4.3 Visits to 0, Arcsine Laws_ 

201 

3 In the case of simple random walk in _d_ = 3, _φ_ ( _t_ ) =[1] 3 � _j_ =1[cos] _[ t][j]_[is real.] 

**==> picture [173 x 58] intentionally omitted <==**

So, using the monotone and bounded convergence theorems 

**==> picture [259 x 37] intentionally omitted <==**

This integral was first evaluated by Watson in 1939 in terms of elliptic integrals, which could be found in tables. Glasser and Zucker (1977) showed that it was 

(√6 _/_ 32 _π_[3] ) _�_ (1 _/_ 24) _�_ (5 _/_ 24) _�_ (7 _/_ 24) _�_ (11 _/_ 24) = 1 _._ 516386059137 _. . ._ so it follows from (4.2.1) that 

**==> picture [117 x 11] intentionally omitted <==**

For numerical results in 4 ≤ _d_ ≤ 9, see Kondo and Hara (1987). 

## **4.3 Visits to 0, Arcsine Laws*** 

In the last section, we took a broad look at the recurrence of random walks. In this section, we will take a deep look at one example: simple random walk (on **Z** ). To steal a line from Chung, “We shall treat this by combinatorial methods as an antidote to the analytic skulduggery above.” The developments here follow Chapter III of Feller, vol. I. To facilitate discussion, we will think of the sequence _S_ 1 _, S_ 2 _, . . . , Sn_ as being represented by a polygonal line with segments ( _k_ − 1 _, Sk_ −1) → ( _k, Sk_ ). A **path** is a polygonal line that is a possible outcome of simple random walk. To count the number of paths from (0,0) to ( _n, x_ ), it is convenient to introduce _a_ and _b_ defined as follows: _a_ = ( _n_ + _x_ ) _/_ 2 is the number of positive steps in the path and _b_ = ( _n_ − _x_ ) _/_ 2 is the number of negative steps. Notice that _n_ = _a_ + _b_ and _x_ = _a_ − _b_ . If − _n_ ≤ _x_ ≤ _n_ and _n_ − _x_ is even, the _a_ and _b_ defined above are nonnegative integers, and the number of paths from (0,0) to ( _n, x_ ) is 

**==> picture [208 x 28] intentionally omitted <==**

Otherwise, the number of paths is 0. 

**Theorem 4.3.1. Reflection principle.** _If x, y >_ 0 _, then the number of paths from_ (0 _, x_ ) _to_ ( _n, y_ ) _that are 0 at some time is equal to the number of paths from_ (0 _,_ − _x_ ) _to_ ( _n, y_ ) _._ 

_Random Walks_ 

202 

**==> picture [244 x 80] intentionally omitted <==**

**----- Start of picture text -----**<br>
� ( n, y )<br>�<br>� [�@] @� [�@] � [�@] @�<br>(0 , x ) @<br>�<br>@<br>�<br>�@<br>(0 ,  − x ) � K @�<br>@@��@@�<br>**----- End of picture text -----**<br>


Figure 4.1. Reflection principle. 

_Proof._ Suppose (0 _, s_ 0) _,_ (1 _, s_ 1) _, . . . ,_ ( _n, sn_ ) is a path from (0 _, x_ ) to ( _n, y_ ). Let _K_ = inf{ _k_ : _sk_ = 0}. Let _sk_[′][= −] _[s][k]_[for] _[k]_[≤] _[K]_[,] _[s] k_[′][=] _[ s][k]_[for] _[K]_[≤] _[k]_[≤] _[n]_[.][Then][(] _[k, s] k_[′][),] 0 ≤ _k_ ≤ _n_ , is a path from (0 _,_ − _x_ ) to ( _n, y_ ). Conversely, if (0 _, t_ 0) _,_ (1 _, t_ 1) _, . . . ,_ ( _n, tn_ ) is a path from (0 _,_ − _x_ ) to ( _n, y_ ), then it must cross 0. Let _K_ = inf{ _k_ : _tk_ = 0}. Let _t_[′][≤] _[K]_[,] _[ t]_[′][≤] _[k]_[≤] _[n]_[. Then (] _[k, t]_[′][≤] _[n]_[, is a path from] _k_[= −] _[t][k]_[ for] _[ k] k_[=] _[ t][k]_[ for] _[ K] k_[), 0][ ≤] _[k]_ (0 _,_ − _x_ ) to ( _n, y_ ) that is 0 at time _K_ . The last two observations set up a one-toone correspondence between the two classes of paths, so their numbers must be equal. ■ 

From Theorem 4.3.1 we get a result first proved in 1878. 

**Theorem 4.3.2. Ballot theorem.** _Suppose that in an election candidate A gets α votes, and candidate B gets β votes where β < α. The probability that throughout the counting A always leads B is_ ( _α_ − _β_ ) _/_ ( _α_ + _β_ ) _._ 

_Proof._ Let _x_ = _α_ − _β_ , _n_ = _α_ + _β_ . Clearly, there are as many such outcomes as there are paths from (1,1) to ( _n, x_ ) that are never 0. The reflection principle implies that the number of paths from (1,1) to ( _n, x_ ) that are 0 at some time the number of paths from (1,−1) to ( _n, x_ ), so by (4.3.1) the number of paths from (1,1) to ( _n, x_ ) that are never 0 is 

**==> picture [284 x 91] intentionally omitted <==**

since _n_ = _α_ + _β_ , this proves the desired result. 

**==> picture [8 x 8] intentionally omitted <==**

Using the ballot theorem, we can compute the distribution of the time to hit 0 for simple random walk. 

**Lemma 4.3.3.** _P_ ( _S_ 1 ̸= 0 _, . . . , S_ 2 _n_ ̸= 0) = _P_ ( _S_ 2 _n_ = 0) _._ 

_4.3 Visits to 0, Arcsine Laws_ 

203 

_Proof. P_ ( _S_ 1 _>_ 0 _, . . . , S_ 2 _n >_ 0) =[�][∞] _r_ =1 _[P]_[(] _[S]_[1] _[ >]_[0] _[, . . . , S]_[2] _[n]_[−][1] _[ >]_[0] _[, S]_[2] _[n]_[=][ 2] _[r]_[).][From] the proof of Theorem 4.3.2, we see that the number of paths from (0,0) to (2 _n,_ 2 _r_ ) that are never 0 at positive times (= the number of paths from (1,1) to (2 _n,_ 2 _r_ ) that are never 0) is 

**==> picture [106 x 11] intentionally omitted <==**

If we let _pn,x_ = _P_ ( _Sn_ = _x_ ), then this implies 

**==> picture [295 x 75] intentionally omitted <==**

Summing from _r_ = 1 to ∞ gives 

Symmetry implies _P_ ( _S_ 1 _<_ 0 _, . . . , S_ 2 _n <_ 0) = (1 _/_ 2) _P_ ( _S_ 2 _n_ = 0), and the proof is complete. ■ 

Let _R_ = inf{ _m_ ≥ 1 : _Sm_ = 0}. Combining Lemma 4.3.2 with Theorem 3.1.2 gives 

**==> picture [270 x 13] intentionally omitted <==**

Since _P_ ( _R > x_ ) _/ P_ (| _R_ | _> x_ ) = 1, it follows from Theorem 3.7.4 that _R_ is in the domain of attraction of the stable law with _α_ = 1 _/_ 2 and _κ_ = 1. This implies that if _Rn_ is the time of the _n_ th return to 0 then _Rn/n_[2] ⇒ _Y_ , the indicated stable law. In Example 3.7.2, we considered _τ_ = _T_ 1 where _Tx_ = inf{ _n_ : _Sn_ = _x_ }. Since _S_ 1 ∈{−1 _,_ 1} and _T_ 1 = _d T_ −1, _R_ = _d_ 1 + _T_ 1, and it follows that _Tn/n_[2] ⇒ _Y_ , the same stable law. In Example 8.6.6, we will use this observation to show that the limit has the same distribution as the hitting time of 1 for Brownian motion, which has a density given in (8.4.8). 

This completes our discussion of visits to 0. We turn now to the arcsine laws. 

**==> picture [131 x 11] intentionally omitted <==**

It is remarkably easy to compute the distribution of _L_ 2 _n._ 

**Lemma 4.3.4.** _Let u_ 2 _m_ = _P_ ( _S_ 2 _m_ = 0) _. Then P_ ( _L_ 2 _n_ = 2 _k_ ) = _u_ 2 _ku_ 2 _n_ −2 _k._ 

_Proof. P_ ( _L_ 2 _n_ = 2 _k_ ) = _P_ ( _S_ 2 _k_ = 0 _, S_ 2 _k_ +1 ̸= 0 _, . . . , S_ 2 _n_ ̸= 0), so the desired result follows from Lemma 4.3.3. ■ 

**Theorem 4.3.5. Arcsine law for the last visit to 0.** _For_ 0 _< a < b <_ 1 _,_ 

**==> picture [220 x 28] intentionally omitted <==**

_Random Walks_ 

204 

To see the reason for the name, substitute _y_ = _x_[1] _[/]_[2] , _dy_ = (1 _/_ 2) _x_[−][1] _[/]_[2] _dx_ in the integral to obtain 

**==> picture [246 x 31] intentionally omitted <==**

Since _L_ 2 _n_ is the time of the last zero before 2 _n_ , it is surprising that the answer is symmetric about 1/2. The symmetry of the limit distribution implies 

**==> picture [114 x 11] intentionally omitted <==**

In gambling terms, if two people were to bet $1 on a coin flip every day of the year, then with probability 1 _/_ 2, one of the players will be ahead from July 1 to the end of the year, an event that would undoubtedly cause the other player to complain about his bad luck. 

_Proof of Theorem 4.3.5._ From the asymptotic formula for _u_ 2 _n_ , it follows that if _k/n_ → _x_ , then 

**==> picture [163 x 13] intentionally omitted <==**

To get from this to the desired result, we let 2 _nan_ = the smallest even integer ≥ 2 _na_ , let 2 _nbn_ = the largest even integer ≤ 2 _nb_ , and let _fn_ ( _x_ ) = _nP_ ( _L_ 2 _n_ = _k_ ) for 2 _k/_ 2 _n_ ≤ _x <_ 2( _k_ + 1) _/_ 2 _n_ , so we can write 

**==> picture [276 x 35] intentionally omitted <==**

Our first result implies that uniformly on compact sets 

**==> picture [160 x 13] intentionally omitted <==**

The uniformity of the convergence implies 

**==> picture [166 x 19] intentionally omitted <==**

if 0 _< a_ ≤ _b <_ 1, so the bounded convergence theorem gives 

**==> picture [254 x 29] intentionally omitted <==**

The next result deals directly with the amount of time one player is ahead. 

**Theorem 4.3.6. Arcsine law for time above 0.** _Let π_ 2 _n be the number of segments_ ( _k_ − 1 _, Sk_ −1) → ( _k, Sk_ ) _that lie above the axis (i.e., in_ {( _x, y_ ) : _y_ ≥ 0}) _, and let um_ = _P_ ( _Sm_ = 0) _._ 

**==> picture [114 x 10] intentionally omitted <==**

205 

_4.3 Visits to 0, Arcsine Laws_ 

_and consequently, if_ 0 _< a < b <_ 1 _,_ 

**==> picture [219 x 28] intentionally omitted <==**

**Remark.** Since _π_ 2 _n_ = _d L_ 2 _n_ , the second conclusion follows from the proof of Theorem 4.3.5. The reader should note that the limiting density _π_[−][1] ( _x_ (1 − _x_ ))[−][1] _[/]_[2] has a minimum at _x_ = 1 _/_ 2, and →∞ as _x_ → 0 or 1. An equal division of steps between the positive and negative side is therefore the least likely possibility, and completely one-sided divisions have the highest probability. 

_Proof._ Let _β_ 2 _k,_ 2 _n_ denote the probability of interest. We will prove _β_ 2 _k,_ 2 _n_ = _u_ 2 _ku_ 2 _n_ −2 _k_ by induction. When _n_ = 1, it is clear that 

**==> picture [115 x 11] intentionally omitted <==**

For a general _n_ , first suppose _k_ = _n_ . From the proof of Lemma 4.3.3, we have 

**==> picture [225 x 105] intentionally omitted <==**

The next-to-last equality follows from the observation that if _S_ 2 _n_ −1 ≥ 0, then _S_ 2 _n_ −1 ≥ 1, and hence _S_ 2 _n_ ≥ 0. 

The last computation proves the result for _k_ = _n_ . Since _β_ 0 _,_ 2 _n_ = _β_ 2 _n,_ 2 _n_ , the result is also true when _k_ = 0. Suppose now that 1 ≤ _k_ ≤ _n_ − 1. In this case, if _R_ is the time of the first return to 0, then _R_ = 2 _m_ with 0 _< m < n_ . Letting _f_ 2 _m_ = _P_ ( _R_ = 2 _m_ ) and breaking things up according to whether the first excursion was on the positive or negative side gives 

**==> picture [238 x 34] intentionally omitted <==**

Using the induction hypothesis, it follows that 

**==> picture [257 x 33] intentionally omitted <==**

By considering the time of the first return to 0, we see 

**==> picture [236 x 33] intentionally omitted <==**

and the desired result follows. 

■ 

206 

_Random Walks_ 

Our derivation of Theorem 4.3.6 relied heavily on special properties of simple random walk. There is a closely related result due to E. Sparre-Andersen that is valid for very general random walks. However, notice that the hypothesis (ii) in the next result excludes simple random walk. 

**Theorem 4.3.7.** _Let νn_ = |{ _k_ : 1 ≤ _k_ ≤ _n, Sk >_ 0}| _. Then_ 

_(i) P_ ( _νn_ = _k_ ) = _P_ ( _νk_ = _k_ ) _P_ ( _νn_ − _k_ = 0) 

_(ii) If the distribution of X_ 1 _is symmetric and P_ ( _Sm_ = 0) = 0 _for all m_ ≥ 1 _, then_ 

**==> picture [103 x 11] intentionally omitted <==**

_where u_ 2 _m_ = 2[−][2] _[m]_[�][2] _m[m]_ � _is the probability simple random walk is 0 at time_ 2 _m. (iii) Under the hypotheses of (ii),_ 

**==> picture [303 x 28] intentionally omitted <==**

_Proof._ Taking things in reverse order, (iii) is an immediate consequence of (ii) and the proof of Theorem 4.3.5. Our next step is to show that (ii) follows from (i) by induction. When _n_ = 1, our assumptions imply _P_ ( _ν_ 1 = 0) = 1 _/_ 2 = _u_ 0 _u_ 2. If _n >_ 1 and 1 ≤ _k < n_ , then (i) and the induction hypothesis imply 

**==> picture [189 x 10] intentionally omitted <==**

since _u_ 0 = 1. To handle the cases _k_ = 0 and _k_ = _n_ , we note that Lemma 4.3.4 implies 

**==> picture [81 x 32] intentionally omitted <==**

We have[�] _[n] k_ =0 _[P]_[(] _[ν][n]_[ =] _[ k]_[)][ =][ 1 and our assumptions imply] _[ P]_[(] _[ν][n]_[ =][ 0)][ =] _[ P]_[(] _[ν][n]_[ =] _[ n]_[),] so these probabilities must be equal to _u_ 0 _u_ 2 _n._ 

The proof of (i) is tricky and requires careful definitions since we are not supposing _X_ 1 is symmetric or that _P_ ( _Sm_ = 0) = 0. Let _νn_[′][= |{] _[k]_[: 1][ ≤] _[k]_[≤] _[n]_[,] _Sk_ ≤ 0}| = _n_ − _νn._ 

**==> picture [246 x 44] intentionally omitted <==**

The first symmetry is straightforward. 

**Lemma 4.3.8.** ( _ℓn, Sn_ ) _and_ ( _n_ − _ℓ_[′] _n[, S][n]_[)] _[ have the same distribution.]_ 

_Proof._ If we let _Tk_ = _Sn_ − _Sn_ − _k_ = _Xn_ + · · · + _Xn_ − _k_ +1, then _Tk_ 0 ≤ _k_ ≤ _n_ has the same distribution as _Sk_ , 0 ≤ _k_ ≤ _n_ . Clearly, 

**==> picture [120 x 17] intentionally omitted <==**

and the set of _k_ for which the extrema are attained are the same. ■ 

_4.3 Visits to 0, Arcsine Laws_ 

207 

The second symmetry is much less obvious. 

**Lemma 4.3.9.** ( _ℓn, Sn_ ) _and_ ( _νn, Sn_ ) _have the same distribution._ ( _ℓ_[′] _n[, S][n]_[)] _[ and]_[ (] _[ν] n_[′] _[, S][n]_[)] _[ have the same distribution.]_ 

**Remark.** (i) follows from Lemma 4.3.8 and the trivial observation 

**==> picture [162 x 10] intentionally omitted <==**

so, once Lemma 4.3.9 is established, the proof of Theorem 4.3.7 will be complete. 

_Proof._ When _n_ = 1, { _ℓ_ 1 = 0} = { _S_ 1 ≤ 0} = { _ν_ 1 = 0}, and { _ℓ_[′] 1[=][ 0][} = {] _[S]_[1] _[>]_[ 0][} =] { _ν_ 1[′][=][ 0][}][. We shall prove the general case by induction, supposing that both state-] ments have been proved when _n_ is replaced by _n_ − 1. Let 

**==> picture [141 x 31] intentionally omitted <==**

On { _Sn_ ≤ 0}, we have _ℓn_ −1 = _ℓn_ , and _νn_ −1 = _νn_ , so if _F_ ( _y_ ) = _P_ ( _X_ 1 ≤ _y_ ), then for _x_ ≤ 0, 

**==> picture [320 x 57] intentionally omitted <==**

On { _Sn >_ 0}, we have _ℓ_[′] _n_ −1[=] _[ ℓ] n_[′][, and] _[ ν] n_[′] −1[=] _[ ν] n_[′][, so repeating the last computation] shows that for _x_ ≥ 0 

**==> picture [220 x 13] intentionally omitted <==**

Since ( _ℓn, Sn_ ) has the same distribution as ( _n_ − _ℓ_[′] _n[, S][n]_[) and] _[ ν] n_[′][=] _[ n]_[ −] _[ν][n]_[, it follows] that for _x_ ≥ 0 

**==> picture [181 x 11] intentionally omitted <==**

Setting _x_ = 0 in the last result and (4.3.3) and adding gives 

**==> picture [108 x 11] intentionally omitted <==**

Subtracting the last two equations and combining the result with (4.3.3) gives 

**==> picture [180 x 11] intentionally omitted <==**

for all _x_ . Since ( _ℓn, Sn_ ) has the same distribution as ( _n_ − _ℓ_[′] _n[, S][n]_[) and] _[ ν] n_[′][=] _[ n]_[ −] _[ν][n]_[,] it follows that 

**==> picture [220 x 13] intentionally omitted <==**

for all _x_ . This completes the proof of Lemma 4.3.9 and hence of Theorem 4.3.7. ■ 

_Random Walks_ 

208 

## **4.4 Renewal Theory*** 

Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. positive random variables with distribution _F_ and define a sequence of times by _T_ 0 = 0, and _Tk_ = _Tk_ −1 + _ξk_ for _k_ ≥ 1. As explained in Section 2.4, we think of _ξi_ as the lifetime of the _i_ th light bulb, and _Tk_ is the time the _k_ th bulb burns out. A second interpretation from Section 3.6 is that _Tk_ is the time of arrival of the _k_ th customer. To have a neutral terminology, we will refer to the _Tk_ as **renewals** . The term refers to the fact that the process “starts afresh” at _Tk_ , that is, { _Tk_ + _j_ − _Tk, j_ ≥ 1} has the same distribution as { _Tj_ , _j_ ≥ 1} _._ 

**==> picture [168 x 31] intentionally omitted <==**

**==> picture [125 x 10] intentionally omitted <==**

Departing slightly from the notation in Sections 2.4 and 3.6, we let _Nt_ = inf{ _k_ : _Tk > t_ }. _Nt_ is the number of renewals in [0 _, t_ ], counting the renewal at time 0 (see Figure 4.2). In Theorem 2.4.6, we showed that 

**Theorem 4.4.1.** _As t_ →∞ _, Nt /t_ → 1 _/µ a.s. where µ_ = _Eξi_ ∈ (0 _,_ ∞] _and_ 1 _/_ ∞= 0 _._ 

Our first result concerns the asymptotic behavior of _U_ ( _t_ ) = _ENt ._ 

**==> picture [198 x 11] intentionally omitted <==**

_Proof._ We will apply Wald’s equation to the stopping time _Nt_ . The first step is to show that _P_ ( _ξi >_ 0) _>_ 0 implies _ENt <_ ∞. To do this, pick _δ >_ 0 so that _P_ ( _ξi > δ_ ) = _ϵ >_ 0 and pick _K_ so that _Kδ_ ≥ _t_ . Since _K_ consecutive _ξi_[′] _[s]_[ that are] _[ > δ]_ will make _Tn > t_ , we have 

**==> picture [120 x 13] intentionally omitted <==**

and _ENt <_ ∞. If _µ <_ ∞, applying Wald’s equation now gives 

**==> picture [84 x 11] intentionally omitted <==**

so _U_ ( _t_ ) ≥ _t/µ_ . The last inequality is trivial when _µ_ = ∞, so it holds in general. 

Turning to the upper bound, we observe that if _P_ ( _ξi_ ≤ _c_ ) = 1, then repeating the last argument shows _µENt_ = _ESNt_ ≤ _t_ + _c_ , and the result holds for bounded distributions. If we let _ξ_[¯] _i_ = _ξi_ ∧ _c_ and define _T_[¯] _n_ and _N_[¯] _t_ in the obvious way then 

**==> picture [129 x 12] intentionally omitted <==**

Letting _t_ →∞ and then _c_ →∞ gives lim sup _t_ →∞ _ENt /t_ ≤ 1 _/µ_ , and the proof is complete. ■ 

**Exercise 4.4.1.** Show that _t/E_ ( _ξi_ ∧ _t_ ) ≤ _U_ ( _t_ ) ≤ 2 _t/E_ ( _ξi_ ∧ _t_ ) _._ 

_4.4 Renewal Theory_ 

209 

**Exercise 4.4.2.** Deduce Theorem 4.4.2 from Theorem 4.4.1 by showing 

**==> picture [104 x 20] intentionally omitted <==**

Hint: Use a comparison like the one in the proof of Theorem 4.4.2. 

**Exercise 4.4.3.** Customers arrive at times of a Poisson process with rate 1. If the server is occupied, they leave. (Think of a public telephone or prostitute.) If not, they enter service and require a service time with a distribution _F_ that has mean _µ_ . Show that the times at which customers enter service are a renewal process with mean _µ_ + 1, and use Theorem 4.4.1 to conclude that the asymptotic fraction of customers served is 1 _/_ ( _µ_ + 1) _._ 

To take a closer look at when the renewals occur, we let 

**==> picture [104 x 32] intentionally omitted <==**

_U_ is called the **renewal measure** . We absorb the old definition, _U_ ( _t_ ) = _ENt_ , into the new one by regarding _U_ ( _t_ ) as shorthand for _U_ ([0 _, t_ ]). This should not cause problems, since _U_ ( _t_ ) is the distribution function for the renewal measure. The asymptotic behavior of _U_ ( _t_ ) depends on whether the distribution _F_ is **arithmetic** , that is, concentrated on { _δ,_ 2 _δ,_ 3 _δ, . . ._ } for some _δ >_ 0, or **nonarithmetic** , that is, not arithmetic. We will treat the first case in Chapter 5 as an application of Markov chains, so we will restrict our attention to the second case here. 

## **Theorem 4.4.3. Blackwell’s renewal theorem.** _If F is nonarithmetic, then_ 

**==> picture [154 x 11] intentionally omitted <==**

We will prove the result in the case _µ <_ ∞ by “coupling” following Lindvall (1977) and Athreya, McDonald, and Ney (1978). To set the stage for the proof, we need a definition and some preliminary computations. If _T_ 0 ≥ 0 is independent of _ξ_ 1 _, ξ_ 2 _, . . ._ and has distribution _G_ , then _Tk_ = _Tk_ −1 + _ξk_ , _k_ ≥ 1 defines a **delayed renewal process** , and _G_ is the **delay distribution** . If we let _Nt_ = inf{ _k_ : _Tk > t_ } as before and set _V_ ( _t_ ) = _ENt_ , then breaking things down according to the value of _T_ 0 gives 

**==> picture [240 x 28] intentionally omitted <==**

The last integral, and all similar expressions below, is intended to include the contribution of any mass _G_ has at 0. If we let _U_ ( _r_ ) = 0 for _r <_ 0, then the last equation can be written as _V_ = _U_ ∗ _G_ , where ∗ denotes convolution. Applying similar reasoning to _U_ gives 

**==> picture [249 x 27] intentionally omitted <==**

_Random Walks_ 

210 

or, introducing convolution notation, 

**==> picture [105 x 12] intentionally omitted <==**

Convolving each side with _G_ (and recalling _G_ ∗ _U_ = _U_ ∗ _G_ ) gives 

**==> picture [238 x 11] intentionally omitted <==**

We know _U_ ( _t_ ) ∼ _t/µ_ . Our next step is to find a _G_ so that _V_ ( _t_ ) = _t/µ_ . Plugging what we want into (4.4.3) gives 

**==> picture [173 x 60] intentionally omitted <==**

The integration-by-parts formula is 

**==> picture [270 x 75] intentionally omitted <==**

If we let _H_ ( _y_ ) = ( _y_ − _t_ ) _/µ_ and _K_ ( _y_ ) = 1 − _F_ ( _y_ ), then 

so we have 

**==> picture [238 x 27] intentionally omitted <==**

It is comforting to note that _µ_ = �[0 _,_ ∞)[1][ −] _[F]_[(] _[y]_[)] _[ dy]_[, so the last formula defines a] probability distribution. When the delay distribution _G_ is the one given in (4.4.4), we call the result the **stationary renewal process** . Something very special happens when _F_ ( _t_ ) = 1 − exp(− _λt_ ), _t_ ≥ 0 where _λ >_ 0 (i.e., the renewal process is a rate _λ_ Poisson process). In this case, _µ_ = 1 _/λ_ so _G_ ( _t_ ) = _F_ ( _t_ ) _._ 

_Proof of Theorem 4.4.3 for µ <_ ∞ _._ Let _Tn_ be a renewal process (with _T_ 0 = 0) and _Tn_[′][be an independent stationary renewal process. Our first goal is to find] _[ J]_[and] _[ K]_[ so] that | _TJ_ − _TK_[′][|] _[ < ϵ]_[ and the increments][ {] _[T][J]_[+] _[i]_[−] _[T][J][, i]_[≥][1][}][ and][ {] _[T]_[ ′] _K_ + _i_[−] _[T]_[ ′] _K[, i]_[≥][1][}] are i.i.d. sequences independent of what has come before. 

Let _η_ 1 _, η_ 2 _, . . ._ and _η_ 1[′] _[, η]_ 2[′] _[, . . .]_[ be][i.i.d.][independent][of] _[T][n]_[and] _[T]_[ ′] _n_[,][and][take][the] values 0 and 1 with probability 1/2 each. Let _νn_ = _η_ 1 + · · · + _ηn_ and _νn_[′][=][ 1][ +] _η_ 1[′][+ · · · +] _[ η] n_[′][,] _[ S][n]_[=] _[ T][ν] n_[and] _[ S] n_[′][=] _[ T]_[ ′] _νn_[′][. The increments of] _[ S][n]_[ −] _[S] n_[′][are 0 with prob-] ability at least 1/4, and the support of their distribution is symmetric and contains the support of the _ξk_ , so if the distribution of the _ξk_ is nonarithmetic, the random walk _Sn_ − _Sn_[′][is][irreducible.][Since][the][increments][of] _[S][n]_[ −] _[S] n_[′][have][mean] 0, _N_ = inf{ _n_ : | _Sn_ − _Sn_[′][|] _[ < ϵ]_[}][has] _[P]_[(] _[N][<]_[ ∞][)][ =][ 1,][and][we][can][let] _[J]_[=] _[ ν][N]_[and] _K_ = _ν_[′] _N_[. Let (see Figure 4.3 for a picture)] 

**==> picture [349 x 53] intentionally omitted <==**

_4.4 Renewal Theory_ 

211 

**==> picture [192 x 45] intentionally omitted <==**

**----- Start of picture text -----**<br>
T 0 T 1 T 2 TJ TJ [′′] +1 TJ [′′] +2<br>• • • • • • • •<br>• • • • • • •<br>T [′] T [′] T [′] T [′] T [′]<br>1 2 K K +1 K +2<br>**----- End of picture text -----**<br>


Figure 4.3. Coupling of renewal processes. 

It is easy to see from the construction that _Tn_ and _Tn_[′′][have the same distribution.] If we let 

_N_[′] [ _s, t_ ] = |{ _n_ : _Tn_[′][∈][[] _[s, t]_[]][}|] and _N_[′′] [ _s, t_ ] = |{ _n_ : _Tn_[′′][∈][[] _[s, t]_[]][}|] be the number of renewals in [ _s, t_ ] in the two processes, then on { _TJ_ ≤ _t_ } 

**==> picture [338 x 34] intentionally omitted <==**

To relate the expected number of renewals in the two processes, we observe that even if we condition on the location of all the renewals in [0 _, s_ ], the expected number of renewals in [ _s, s_ + _t_ ] is at most _U_ ( _t_ ), since the worst thing that could happen is to have a renewal at time _s_ . Combining the last two observations, we see that if _ϵ < h/_ 2 (so [ _t_ + _ϵ, t_ + _h_ − _ϵ_ ] has positive length) 

**==> picture [289 x 11] intentionally omitted <==**

**==> picture [127 x 26] intentionally omitted <==**

since _EN_[′] [ _t_ + _ϵ, t_ + _h_ − _ϵ_ ] = ( _h_ − 2 _ϵ_ ) _/µ_ and { _TJ > t_ } is determined by the renewals of _T_ in [0 _, t_ ] and the renewals of _T_[′] in [0 _, t_ + _ϵ_ ]. For the other direction, we observe 

**==> picture [330 x 45] intentionally omitted <==**

The desired result now follows from the fact that _P_ ( _TJ > t_ ) → 0 and _ϵ < h/_ 2 is arbitrary. ■ 

_Proof of Theorem 4.4.3 for µ_ = ∞ _._ In this case, there is no stationary renewal process, so we have to resort to other methods. Let 

**==> picture [196 x 17] intentionally omitted <==**

for some sequence _tk_ →∞. We want to prove that _β_ = 0, for then by addition the previous conclusion holds with 1 replaced by any integer _n_ and, by monotonicity, with _n_ replaced by any _h < n_ , and this gives us the result in Theorem 4.4.3. Fix _i_ and let 

**==> picture [198 x 27] intentionally omitted <==**

_Random Walks_ 

212 

By considering the location of _Ti_ we get 

**==> picture [309 x 33] intentionally omitted <==**

Since _β_ is the lim sup, we must have 

**==> picture [261 x 18] intentionally omitted <==**

We want to conclude from (a) and (b) that 

**==> picture [259 x 16] intentionally omitted <==**

To do this, we observe that by considering the location of the first renewal in ( _j_ − 1 _, j_ ] 

(d) 0 ≤ _ak,j_ ≤ _U_ (1) _P_ ( _Ti_ ∈ ( _j_ − 1 _, j_ ]) 

(c) is trivial when _β_ = 0, so we can suppose _β >_ 0. To argue by contradiction, suppose there exist _j_ 0 and _ϵ >_ 0 so that 

**==> picture [195 x 15] intentionally omitted <==**

Pick _kn_ →∞ so that 

**==> picture [171 x 12] intentionally omitted <==**

Using (d), we can pick _J_ ≥ _j_ 0 so that 

**==> picture [265 x 34] intentionally omitted <==**

Now an easy argument shows 

**==> picture [315 x 40] intentionally omitted <==**

by (b) and our assumption. Adding the last two results shows 

**==> picture [135 x 33] intentionally omitted <==**

which contradicts (a), and proves (c). 

Now, if _j_ − 1 _< y_ ≤ _j_ , we have 

**==> picture [203 x 11] intentionally omitted <==**

so using (c), it follows that for _j_ with _P_ ( _Ti_ ∈ ( _j_ − 1 _, j_ ]) _>_ 0, we must have 

**==> picture [146 x 15] intentionally omitted <==**

Summing over _i_ , we see that the last conclusion is true when _U_ ( _j_ − 1 _, j_ ] _>_ 0 _._ 

_4.4 Renewal Theory_ 

213 

The support of _U_ is closed under addition. (If _x_ is in the support of _F[m]_[∗] and _y_ is in the support of _F[n]_[∗] , then _x_ + _y_ is in the support of _F_[(] _[m]_[+] _[n]_[)][∗] _._ ) We have assumed _F_ is nonarithmetic, so _U_ ( _j_ − 1 _, j_ ] _>_ 0 for _j_ ≥ _j_ 0. Letting _rk_ = _tk_ − _j_ 0 and considering the location of the last renewal in [0 _, rk_ ] and the index of the _Ti_ gives 

**==> picture [296 x 72] intentionally omitted <==**

Since lim inf _k_ →∞ _U_ ( _rk_ − 2 _n, rk_ + 2 − 2 _n_ ] ≥ _β_ and 

**==> picture [130 x 31] intentionally omitted <==**

_β_ must be 0, and the proof is complete. ■ 

**Remark.** Following Lindvall (1977), we have based the proof for _µ_ = ∞ on part of Feller’s (1961) proof of the discrete renewal theorem (i.e., for arithmetic distributions). See Freedman (1971b), pp. 22–25, for an account of Feller’s proof. Purists can find a proof that does everything by coupling in Thorisson (1987). 

Our next topic is the **renewal equation** : _H_ = _h_ + _H_ ∗ _F_ . Two cases we have seen in (4.4.2) and (4.4.3) are: 

**==> picture [241 x 15] intentionally omitted <==**

**==> picture [281 x 15] intentionally omitted <==**

The last equation is valid for an arbitrary delay distribution. If we let _G_ be the distribution in (4.4.4) and subtract the last two equations, we get 

**Example 4.4.3.** _H_ ( _t_ ) = _U_ ( _t_ ) − _t/µ_ satisfies the renewal equation with _h_ ( _t_ ) = _µ_ 1 � _t_ ∞ 1 − _F_ ( _s_ ) _ds_ . 

Last but not least, we have an example that is a typical application of the renewal equation. 

**Example 4.4.4.** Let _x >_ 0 be fixed, and let _H_ ( _t_ ) = _P_ ( _TN_ ( _t_ ) − _t > x_ ). By considering the value of _T_ 1, we get 

**==> picture [200 x 27] intentionally omitted <==**

_Random Walks_ 

214 

The examples above should provide motivation for: 

**Theorem 4.4.4.** _If h is bounded then the function_ 

**==> picture [118 x 27] intentionally omitted <==**

_is the unique solution of the renewal equation that is bounded on bounded intervals._ 

_Proof._ Let _Un_ ( _A_ ) =[�] _[n] m_ =0 _[P]_[(] _[T][m]_[∈] _[A]_[) and] 

**==> picture [215 x 31] intentionally omitted <==**

Here, _F[m]_[∗] is the distribution of _Tm_ , and we have extended the definition of _h_ by setting _h_ ( _r_ ) = 0 for _r <_ 0. From the last expression, it should be clear that 

**==> picture [89 x 10] intentionally omitted <==**

The fact that _U_ ( _t_ ) _<_ ∞ implies _U_ ( _t_ ) − _Un_ ( _t_ ) → 0. Since _h_ is bounded, 

**==> picture [170 x 11] intentionally omitted <==**

and _Hn_ ( _t_ ) → _H_ ( _t_ ) uniformly on bounded intervals. To estimate the convolution, we note that 

**==> picture [208 x 39] intentionally omitted <==**

since _U_ − _Un_ =[�][∞] _m_ = _n_ +1 _[F][ m]_[∗][is][increasing][in] _[t]_[.][Letting] _[n]_[ →∞][in] _[H][n]_[+][1][=] _[ h]_[ +] _Hn_ ∗ _F_ , we see that _H_ is a solution of the renewal equation that is bounded on bounded intervals. 

To prove uniqueness, we observe that if _H_ 1 and _H_ 2 are two solutions, then _K_ = _H_ 1 − _H_ 2 satisfies _K_ = _K_ ∗ _F_ . If _K_ is bounded on bounded intervals, iterating gives _K_ = _K_ ∗ _F[n]_[∗] → 0 as _n_ →∞, so _H_ 1 = _H_ 2 _._ ■ 

The proof of Theorem 4.4.4 is valid when _F_ (∞) = _P_ ( _ξi <_ ∞) _<_ 1. In this case, we have a **terminating renewal process** . After a geometric number of trials with mean 1 _/_ (1 − _F_ (∞)), _Tn_ = ∞. This “trivial case” has some interesting applications. 

**Example 4.4.5. Pedestrian delay.** A chicken wants to cross a road (we won’t ask why) on which the traffic is a Poisson process with rate _λ_ . She needs one unit of time with no arrival to safely cross the road. Let _M_ = inf{ _t_ ≥ 0 : there are no arrivals in ( _t, t_ + 1]} be the waiting time until she starts to cross the street. By considering the time of the first arrival, we see that _H_ ( _t_ ) = _P_ ( _M_ ≤ _t_ ) satisfies 

**==> picture [165 x 28] intentionally omitted <==**

215 

_4.4 Renewal Theory_ 

Comparing with Example 4.4.1 and using Theorem 4.4.4, we see that 

**==> picture [100 x 32] intentionally omitted <==**

We could have gotten this answer without renewal theory by noting 

**==> picture [174 x 32] intentionally omitted <==**

The last representation allows us to compute the mean of _M_ . Let _µ_ be the mean of the interarrival time given that it is _<_ 1, and note that the lack of memory property of the exponential distribution implies 

**==> picture [247 x 28] intentionally omitted <==**

Then, by considering the number of renewals in our terminating renewal process, 

**==> picture [186 x 32] intentionally omitted <==**

since if _X_ is a geometric with success probability _e_[−] _[λ]_ , then _EM_ = _µE_ ( _X_ − 1). 

**Example 4.4.6. Cram´er’s estimates of ruin.** Consider an insurance company that collects money at rate _c_ and experiences i.i.d. claims at the arrival times of a Poisson process _Nt_ with rate 1. If its initial capital is _x_ , its wealth at time _t_ is 

**==> picture [109 x 33] intentionally omitted <==**

Here _Y_ 1 _, Y_ 2 _, . . ._ are i.i.d. with distribution _G_ and mean _µ_ . Let 

**==> picture [134 x 11] intentionally omitted <==**

be the probability of never going bankrupt starting with capital _x_ . By considering 

**==> picture [286 x 27] intentionally omitted <==**

This does not look much like a renewal equation, but with some ingenuity it can be transformed into one. Changing variables _t_ = _x_ + _cs_ , 

**==> picture [203 x 27] intentionally omitted <==**

Differentiating w.r.t. _x_ and then multiplying by _e[x/c]_ , 

**==> picture [187 x 26] intentionally omitted <==**

216 

_Random Walks_ 

Integrating _x_ from 0 to _w_ , 

(b) 

**==> picture [279 x 26] intentionally omitted <==**

Interchanging the order of integration in the double integral, letting 

**==> picture [92 x 26] intentionally omitted <==**

using _dG_ = − _d_ (1 − _G_ ), and then integrating by parts, 

**==> picture [343 x 93] intentionally omitted <==**

Plugging this into (b), we finally have a renewal equation: 

(c) 

**==> picture [193 x 27] intentionally omitted <==**

It took some cleverness to arrive at the last equation, but it is straightforward to analyze. First, we dismiss a trivial case. If _µ > c_ , 

**==> picture [164 x 34] intentionally omitted <==**

so _R_ ( _x_ ) ≡ 0. When _µ < c_ , 

**==> picture [111 x 26] intentionally omitted <==**

is a defective probability distribution with _F_ (∞) = _µ/c_ . Our renewal equation can be written as 

(d) 

**==> picture [84 x 10] intentionally omitted <==**

so comparing with Example 4.4.1 and using Theorem 4.4.4 tells us _R_ ( _w_ ) = _R_ (0) _U_ ( _w_ ). To complete the solution, we have to compute the constant _R_ (0). Letting _w_ →∞ and noticing _R_ ( _w_ ) → 1, _U_ ( _w_ ) → (1 − _F_ (∞))[−][1] = (1 − _µ/c_ )[−][1] , we have _R_ (0) = 1 − _µ/c_ . 

The basic fact about solutions of the renewal equation (in the nonterminating case) is: 

**Theorem 4.4.5. The renewal theorem.** _If F is nonarithmetic and h is directly Riemann integrable then as t_ →∞ 

**==> picture [104 x 26] intentionally omitted <==**

_4.4 Renewal Theory_ 

217 

Intuitively, this holds since Theorem 4.4.4 implies 

**==> picture [118 x 28] intentionally omitted <==**

and Theorem 4.4.3 implies _dU_ ( _s_ ) → _ds/µ_ as _s_ →∞. We will define directly Riemann integrable in a minute. We will start doing the proof and then figure out what we need to assume. 

_Proof._ Suppose 

**==> picture [117 x 31] intentionally omitted <==**

where[�][∞] _k_ =0[|] _[a][k]_[|] _[ <]_[ ∞][.][Since] _[U]_[([] _[t, t]_[+] _[ δ]_[])][ ≤] _[U]_[([0] _[, δ]_[])] _[ <]_[ ∞][,][it][follows][easily] from Theorem 4.4.3 that 

**==> picture [296 x 31] intentionally omitted <==**

(Pick _K_ so that[�] _k_ ≥ _K_[|] _[a][k]_[| ≤] _[ϵ/]_[2] _[U]_[([0] _[, δ]_[]) and then] _[ T]_[so that] 

**==> picture [205 x 22] intentionally omitted <==**

for _t_ ≥ _T_ and 0 ≤ _k < K._ ) If _h_ is an arbitrary function on [0 _,_ ∞), we let 

**==> picture [185 x 72] intentionally omitted <==**

be upper and lower Riemann sums approximating the integral of _h_ over [0 _,_ ∞). Comparing _h_ with the obvious upper and lower bounds that are constant on [ _kδ,_ ( _k_ + 1) _δ_ ) and using the result for the special case, 

**==> picture [292 x 27] intentionally omitted <==**

If _I[δ]_ and _Iδ_ both approach the same finite limit _I_ as _δ_ → 0, then _h_ is said to be **directly Riemann integrable** , and it follows that 

**==> picture [240 x 27] intentionally omitted <==**

**Remark.** The word “direct” in the name refers to the fact that although the Riemann integral over [0 _,_ ∞) is usually defined as the limit of integrals over [0 _, a_ ], we are approximating the integral over [0 _,_ ∞) directly. 

In checking the new hypothesis in Theorem 4.4.5, the following result is useful. 

∞ **Lemma 4.4.6.** _If h_ ( _x_ ) ≥ 0 _is decreasing with h_ (0) _<_ ∞ _and_ �0 _[h]_[(] _[x]_[)] _[ dx][<]_[ ∞] _[,] then h is directly Riemann integrable._ 

_Random Walks_ 

218 

_Proof._ Because _h_ is decreasing, _I[δ]_ =[�][∞] _k_ =0 _[δh]_[(] _[kδ]_[)][and] _[I][δ]_[=][ �][∞] _k_ =0 _[δh]_[((] _[k]_[ +][ 1)] _[δ]_[).] So 

**==> picture [165 x 26] intentionally omitted <==**

proving the desired result. 

**==> picture [8 x 8] intentionally omitted <==**

The last result suffices for all our applications, so we leave it to the reader to do. 

**Exercise 4.4.4.** If _h_ ≥ 0 is continuous, then _h_ is directly Riemann integrable if and only if _I[δ] <_ ∞ for some _δ >_ 0 (and hence for all _δ >_ 0). 

Returning now to our examples, we skip the first two because, in those cases, _h_ ( _t_ ) → 1 as _t_ →∞, so _h_ is not integrable in any sense. 

**Example 4.4.7. Continuation of Example 4.4.3.** _h_ ( _t_ ) = _µ_[1] �[ _t,_ ∞)[1][ −] _[F]_[(] _[s]_[)] _[ ds]_[.] _[h]_ is decreasing, _h_ (0) = 1, and 

**==> picture [326 x 59] intentionally omitted <==**

So, if _ν_ ≡ _E_ ( _ξi_[2][)] _[ <]_[ ∞][,][it][follows][from][Lemma][4.4.6][,][Theorem][4.4.5][,][and][the] formula in Example 4.4.3 that 

**==> picture [173 x 13] intentionally omitted <==**

When the renewal process is a rate _λ_ Poisson process, that is, _P_ ( _ξi > t_ ) = _e_[−] _[λt]_ , _N_ ( _t_ ) − 1 has a Poisson distribution with mean _λt_ , so _U_ ( _t_ ) = 1 + _λt_ . According to Feller, Vol. II (1971), p. 385, if the _ξi_ are uniform on (0,1), then 

**==> picture [235 x 31] intentionally omitted <==**

As he says, the exact expression “reveals little about the nature of _U_ . The asymptotic formula 0 ≤ _U_ ( _t_ ) − 2 _t_ → 2 _/_ 3 is much more interesting.” 

**Example 4.4.8. Continuation of Example 4.4.4.** _h_ ( _t_ ) = 1 − _F_ ( _t_ + _x_ ). Again, _h_ is decreasing, but this time _h_ (0) ≤ 1 and the integral of _h_ is finite when _µ_ = _E_ ( _ξi_ ) _<_ ∞. Applying Lemma 4.4.6 and Theorem 4.4.5 now gives 

**==> picture [256 x 26] intentionally omitted <==**

so (when _µ <_ ∞) the distribution of the **residual waiting time** _TN_ ( _t_ ) − _t_ converges to the delay distribution that produces the stationary renewal process. This fact also follows from our proof of 4.4.3. 

_4.4 Renewal Theory_ 

219 

Using the method employed to study Example 4.4.4, one can analyze various other aspects of the asymptotic behavior of renewal processes. To avoid repeating ourselves: 

_We assume throughout that F is nonarithmetic, and in problems where the mean appears we assume it is finite._ 

**Exercise 4.4.5.** Let _At_ = _t_ − _TN_ ( _t_ )−1 be the “age” at time _t_ , that is, the amount of time since the last renewal. If we fix _x >_ 0, then _H_ ( _t_ ) = _P_ ( _At > x_ ) satisfies the renewal equation 

**==> picture [226 x 27] intentionally omitted <==**

so _P_ ( _At > x_ ) → _µ_[1] �( _x,_ ∞)[(1][ −] _[F]_[(] _[t]_[))] _[dt]_[, which is the limit distribution for the resid-] ual lifetime _Bt_ = _TN_ ( _t_ ) − _t_ . 

**Remark.** The last result can be derived from Example 4.4.4 by noting that if _t > x_ , then _P_ ( _At_ ≥ _x_ ) = _P_ ( _Bt_ − _x > x_ ) = _P_ ( no renewal in ( _t_ − _x, t_ ]). To check the placement of the strict inequality, recall that _Nt_ = inf{ _k_ : _Tk > t_ }, so we always have _As_ ≥ 0 and _Bs >_ 0 _._ 

**Exercise 4.4.6.** Use the renewal equation in the last problem and Theorem 4.4.4 to conclude that if _T_ is a rate _λ_ Poisson process _At_ has the same distribution as _ξi_ ∧ _t._ 

**==> picture [299 x 11] intentionally omitted <==**

**==> picture [194 x 28] intentionally omitted <==**

**Exercise 4.4.8. Alternating renewal process.** Let _ξ_ 1 _, ξ_ 2 _, . . . >_ 0 be i.i.d. with distribution _F_ 1, and let _η_ 1 _, η_ 2 _, . . . >_ 0 be i.i.d. with distribution _F_ 2. Let _T_ 0 = 0, and for _k_ ≥ 1, let _Sk_ = _Tk_ −1 + _ξk_ and _Tk_ = _Sk_ + _ηk_ . In words, we have a machine that works for an amount of time _ξk_ , breaks down, and then requires _ηk_ units of time to be repaired. Let _F_ = _F_ 1 ∗ _F_ 2, and let _H_ ( _t_ ) be the probability the machine is working at time _t_ . Show that if _F_ is nonarithmetic then, as _t_ →∞ 

**==> picture [102 x 11] intentionally omitted <==**

where _µi_ is the mean of _Fi._ 

**Exercise 4.4.9.** Write a renewal equation for _H_ ( _t_ ) = _P_ (number of renewals in [0 _, t_ ] is odd) and use the renewal theorem to show that _H_ ( _t_ ) → 1 _/_ 2 _._ Note: This is a special case of the previous exercise. 

_Random Walks_ 

220 

**Exercise 4.4.10. Renewal densities.** Show that if _F_ ( _t_ ) has a directly Riemann integrable density function _f_ ( _t_ ), then the _V_ = _U_ − 1[0 _,_ ∞) has a density _v_ that 

**==> picture [145 x 27] intentionally omitted <==**

Use the renewal theorem to conclude that if _f_ is directly Riemann integrable, then _v_ ( _t_ ) → 1 _/µ_ as _t_ →∞ _._ 

Finally, we have an example that would have been given right after Theorem 4.4.1 but was delayed because we had not yet defined a delayed renewal process. 

**Example 4.4.9. Patterns in coin tossing.** Let _Xn_ , _n_ ≥ 1 take values _H_ and _T_ with probability 1 _/_ 2 each. Let _T_ 0 = 0 and _Tm_ = inf{ _n > Tm_ −1 : ( _Xn, . . . , Xn_ + _k_ −1) = ( _i_ 1 _, . . . , ik_ )}, where ( _i_ 1 _, . . . , ik_ ) is some pattern of heads and tails. It is easy to see that the _Tj_ form a delayed renewal process, that is, _tj_ = _Tj_ − _Tj_ −1 are independent for _j_ ≥ 1 and identically distributed for _j_ ≥ 2. To see that the distribution of _t_ 1 may be different, let ( _i_ 1 _, i_ 2 _, i_ 3) = ( _H, H, H_ ). In this case, _P_ ( _t_ 1 = 1) = 1 _/_ 8, _P_ ( _t_ 2 = 1) = 1 _/_ 2 _._ 

## **Exercise 4.4.11.** 

(i) Show that for any pattern of length _k_ , _Etj_ = 2 _[k]_ for _j_ ≥ 2. 

(ii) Compute _Et_ 1 when the pattern is HH, and when it is HT. Hint: For HH, observe 

_Et_ 1 = _P_ ( _HH_ ) + _P_ ( _HT_ ) _E_ ( _t_ 1 + 2) + _P_ ( _T_ ) _E_ ( _t_ 1 + 1) 

**5** 

## Martingales 

A martingale _Xn_ can be thought of as the fortune at time _n_ of a player who is betting on a fair game; submartingales (supermartingales) as the outcome of betting on a favorable (unfavorable) game. There are two basic facts about martingales. The first is that you cannot make money betting on them (see Theorem 5.2.5), and in particular if you choose to stop playing at some bounded time _N_ , then your expected winnings _EXN_ are equal to your initial fortune _X_ 0. (We are supposing for the moment that _X_ 0 is not random.) Our second fact, Theorem 5.2.8, concerns submartingales. To use a heuristic we learned from Mike Brennan, “They are the stochastic analogues of nondecreasing sequences and so if they are bounded above (to be precise, sup _n EXn_[+] _[<]_[ ∞][)][they][converge][almost][surely.”][As][the][material][in] Section 5.3 shows, this result has diverse applications. Later sections give sufficient conditions for martingales to converge in _L[p]_ , _p >_ 1 (Section 5.4) and in _L_[1] (Section 5.5); consider martingales indexed by _n_ ≤ 0 (Section 5.6); and give sufficient conditions for _EXN_ = _EX_ 0 to hold for unbounded stopping times (Section 5.7). The last result is quite useful for studying the behavior of random walks and other systems. 

## **5.1 Conditional Expectation** 

We begin with a definition that is important for this chapter and the next one. After giving the definition, we will consider several examples to explain it. Given are a probability space ( _�, Fo, P_ ), a _σ_ -field _F_ ⊂ _Fo_ , and a random variable _X_ ∈ _Fo_ with _E_ | _X_ | _<_ ∞. We define the **conditional expectation of** _X_ **given** _F_ , _E_ ( _X_ | _F_ ), to be any random variable _Y_ that has 

(i) _Y_ ∈ _F_ , that is, is _F_ measurable, and (ii) for all _A_ ∈ _F_ , � _A[X dP]_[=] � _A[Y][dP]_[ .] 

Any _Y_ satisfying (i) and (ii) is said to be a **version of** _E_ ( _X_ | _F_ ). The first thing to be settled is that the conditional expectation exists and is unique. We tackle the second claim first, but start with a technical point. 

221 

_Martingales_ 

222 

**Lemma 5.1.1.** _If Y satisfies (i) and (ii), then it is integrable._ 

_Proof._ Letting _A_ = { _Y >_ 0} ∈ _F_ , using (ii) twice, and then adding 

**==> picture [268 x 73] intentionally omitted <==**

So we have _E_ | _Y_ | ≤ _E_ | _X_ |. 

**Uniqueness.** If _Y_[′] also satisfies (i) and (ii), then 

**==> picture [202 x 76] intentionally omitted <==**

Taking _A_ = { _Y_ − _Y_[′] ≥ _ϵ >_ 0}, we see 

so _P_ ( _A_ ) = 0. Since this holds for all _ϵ_ , we have _Y_ ≤ _Y_[′] a.s., and interchanging the roles of _Y_ and _Y_[′] , we have _Y_ = _Y_[′] a.s. Technically, all equalities such as _Y_ = _E_ ( _X_ | _F_ ) should be written as _Y_ = _E_ ( _X_ | _F_ ) a.s., but we have ignored this point in previous chapters and will continue to do so. 

**Exercise 5.1.1.** Generalize the last argument to show that if _X_ 1 = _X_ 2 on _B_ ∈ _F_ then _E_ ( _X_ 1| _F_ ) = _E_ ( _X_ 2| _F_ ) a.s. on _B_ . 

**Existence.** To start, we recall _ν_ is said to be **absolutely continuous with respect to** _µ_ (abbreviated _ν << µ_ ) if _µ_ ( _A_ ) = 0 implies _ν_ ( _A_ ) = 0, and we use Theorem A.4.6: 

**Radon-Nikodym theorem.** Let _µ_ and _ν_ be _σ_ -finite measures on ( _�, F_ ). If _ν << µ_ , there is a function _f_ ∈ _F_ so that for all _A_ ∈ _F_ , 

**==> picture [74 x 26] intentionally omitted <==**

_f_ is usually denoted _dν/dµ_ and called the **Radon-Nikodym derivative** . 

The last theorem easily gives the existence of conditional expectation. Suppose first that _X_ ≥ 0. Let _µ_ = _P_ and 

**==> picture [131 x 26] intentionally omitted <==**

The dominated convergence theorem implies _ν_ is a measure (see Exercise 1.5.4), and the definition of the integral implies _ν << µ_ . The Radon- Nikodym derivative _dν/dµ_ ∈ _F_ and for any _A_ ∈ _F_ has 

**==> picture [136 x 26] intentionally omitted <==**

_5.1 Conditional Expectation_ 

223 

Taking _A_ = _�_ , we see that _dν/dµ_ ≥ 0 is integrable, and we have shown that _dν/dµ_ is a version of _E_ ( _X_ | _F_ ) _._ 

To treat the general case now, write _X_ = _X_[+] − _X_[−] , let _Y_ 1 = _E_ ( _X_[+] | _F_ ) and _Y_ 2 = _E_ ( _X_[−] | _F_ ). Now _Y_ 1 − _Y_ 2 ∈ _F_ is integrable, and for all _A_ ∈ _F_ we have 

**==> picture [233 x 57] intentionally omitted <==**

This shows _Y_ 1 − _Y_ 2 is a version of _E_ ( _X_ | _F_ ) and completes the proof. 

**==> picture [9 x 8] intentionally omitted <==**

## **5.1.1** _**Examples**_ 

Intuitively, we think of _F_ as describing the information we have at our disposal – for each _A_ ∈ _F_ , we know whether or not _A_ has occurred. _E_ ( _X_ | _F_ ) is then our “best guess” of the value of _X_ given the information we have. Some examples should help to clarify this and connect _E_ ( _X_ | _F_ ) with other definitions of conditional expectation. 

**Example 5.1.1.** If _X_ ∈ _F_ , then _E_ ( _X_ | _F_ ) = _X_ ; that is, if we know _X_ , then our “best guess” is _X_ itself. Since _X_ always satisfies (ii), the only thing that can keep _X_ from being _E_ ( _X_ | _F_ ) is condition (i). A special case of this example is _X_ = _c_ , where _c_ is a constant. 

**Example 5.1.2.** At the other extreme from perfect information is no information. Suppose _X_ is independent of _F_ , that is, for all _B_ ∈ _R_ and _A_ ∈ _F_ , 

**==> picture [160 x 11] intentionally omitted <==**

We claim that, in this case, _E_ ( _X_ | _F_ ) = _EX_ ; that is, if you don’t know anything about _X_ , then the best guess is the mean _EX_ . To check the definition, note that _EX_ ∈ _F_ so (i). To verify (ii), we observe that if _A_ ∈ _F_ , then since _X_ and 1 _A_ ∈ _F_ are independent, Theorem 2.1.9 implies 

**==> picture [205 x 25] intentionally omitted <==**

The reader should note that here and in what follows the game is “guess and verify.” We come up with a formula for the conditional expectation and then check that it satisfies (i) and (ii). 

**Example 5.1.3.** In this example, we relate the new definition of conditional expectation to the first one taught in an undergraduate probability course. Suppose _�_ 1 _, �_ 2 _, . . ._ is a finite or infinite partition of _�_ into disjoint sets, each of which has 

_Martingales_ 

224 

positive probability, and let _F_ = _σ_ ( _�_ 1 _, �_ 2 _, . . ._ ) be the _σ_ -field generated by these sets. Then 

**==> picture [131 x 26] intentionally omitted <==**

In words, the information in _�i_ tells us which element of the partition our outcome lies in, and given this information, the best guess for _X_ is the average value of _X_ over _�i_ . To prove our guess is correct, observe that the proposed formula is constant on each _�i_ , so it is measurable with respect to _F_ . To verify (ii), it is enough to check the equality for _A_ = _�i_ , but this is trivial: 

**==> picture [188 x 27] intentionally omitted <==**

A degenerate but important special case is _F_ = {∅ _, �_ }, the trivial _σ_ -field. In this case, _E_ ( _X_ | _F_ ) = _EX._ 

To continue the connection with undergraduate notions, let 

**==> picture [125 x 31] intentionally omitted <==**

and observe that in the last example _P_ ( _A_ | _F_ ) = _P_ ( _A_ | _�i_ ) on _�i._ 

**Exercise 5.1.2. Bayes’ formula.** Let _G_ ∈ _G_ and show that 

**==> picture [194 x 27] intentionally omitted <==**

When _G_ is the _σ_ -field generated by a partition, this reduces to the usual Bayes’ formula 

**==> picture [226 x 35] intentionally omitted <==**

The definition of conditional expectation given a _σ_ -field contains conditioning on a random variable as a special case. We define 

**==> picture [101 x 11] intentionally omitted <==**

where _σ_ ( _Y_ ) is the _σ_ -field generated by _Y_ . 

**Example 5.1.4.** To continue making connection with definitions of conditional expectation from undergraduate probability, suppose _X_ and _Y_ have joint density _f_ ( _x, y_ ), that is, 

**==> picture [217 x 26] intentionally omitted <==**

225 

_5.1 Conditional Expectation_ 

and suppose for simplicity that � _f_ ( _x, y_ ) _dx >_ 0 for all _y_ . We claim that in this case, if _E_ | _g_ ( _X_ )| _<_ ∞ then _E_ ( _g_ ( _X_ )| _Y_ ) = _h_ ( _Y_ ), where 

**==> picture [189 x 27] intentionally omitted <==**

To “guess” this formula, note that treating the probability densities _P_ ( _Y_ = _y_ ) as if they were real probabilities 

**==> picture [246 x 27] intentionally omitted <==**

so, integrating against the conditional probability density, we have 

**==> picture [208 x 25] intentionally omitted <==**

To “verify” the proposed formula now, observe _h_ ( _Y_ ) ∈ _σ_ ( _Y_ ) so (i) holds. To check (ii), observe that if _A_ ∈ _σ_ ( _Y_ ) then _A_ = { _ω_ : _Y_ ( _ω_ ) ∈ _B_ } for some _B_ ∈ _R_ , so 

**==> picture [293 x 45] intentionally omitted <==**

**Remark.** To drop the assumption that � _f_ ( _x, y_ ) _dx >_ 0, define _h_ by 

**==> picture [175 x 25] intentionally omitted <==**

(i.e., _h_ can be anything where � _f_ ( _x, y_ ) _dx_ = 0), and observe that this is enough for the proof. 

**Example 5.1.5.** Suppose _X_ and _Y_ are independent. Let _ϕ_ be a function with _E_ | _ϕ_ ( _X, Y_ )| _<_ ∞ and let _g_ ( _x_ ) = _E_ ( _ϕ_ ( _x, Y_ )). We will now show that 

**==> picture [100 x 11] intentionally omitted <==**

_Proof._ It is clear that _g_ ( _X_ ) ∈ _σ_ ( _X_ ). To check (ii), note that if _A_ ∈ _σ_ ( _X_ ), then _A_ = { _X_ ∈ _C_ }, so using the change of variables formula (Theorem 1.6.9) and the fact that the distribution of ( _X, Y_ ) is product measure (Theorem 2.1.7), then the definition of _g_ , and change of variables again, 

**==> picture [233 x 88] intentionally omitted <==**

which proves the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

226 

_Martingales_ 

**Example 5.1.6. Borel’s paradox.** Let _X_ be a randomly chosen point on the earth, let _θ_ be its longitude, and _ϕ_ be its latitude. It is customary to take _θ_ ∈ [0 _,_ 2 _π_ ) and _ϕ_ ∈ (− _π/_ 2 _, π/_ 2] but we can equally well take _θ_ ∈ [0 _, π_ ) and _ϕ_ ∈ (− _π, π_ ]. In words, the new longitude specifies the great circle on which the point lies and then _ϕ_ gives the angle. 

At first glance it might seem that if _X_ is uniform on the globe, then _θ_ and the angle _ϕ_ on the great circle should both be uniform over their possible values. _θ_ is uniform, but _ϕ_ is not. The paradox completely evaporates once we realize that in the new or in the traditional formulation _ϕ_ is independent of _θ_ , so the conditional distribution is the unconditional one, which is not uniform since there is more land near the equator than near the North Pole. 

## **5.1.2** _**Properties**_ 

Conditional expectation has many of the same properties that ordinary expectation does. 

**Theorem 5.1.2.** _(a) Conditional expectation is linear:_ 

**==> picture [265 x 10] intentionally omitted <==**

**==> picture [81 x 10] intentionally omitted <==**

**==> picture [225 x 10] intentionally omitted <==**

**==> picture [206 x 11] intentionally omitted <==**

**==> picture [225 x 11] intentionally omitted <==**

**Remark.** By applying the last result to _Y_ 1 − _Yn_ , we see that if _Yn_ ↓ _Y_ and we have _E_ | _Y_ 1| _, E_ | _Y_ | _<_ ∞, then _E_ ( _Yn_ | _F_ ) ↓ _E_ ( _Y_ | _F_ ). 

_Proof._ To prove (a), we need to check that the right-hand side is a version of the left. It clearly is _F_ -measurable. To check (ii), we observe that if _A_ ∈ _F_ , then by linearity of the integral and the defining properties of _E_ ( _X_ | _F_ ) and _E_ ( _Y_ | _F_ ), 

**==> picture [321 x 57] intentionally omitted <==**

which proves (5.1.1). Using the definition 

**==> picture [253 x 26] intentionally omitted <==**

Letting _A_ = { _E_ ( _X_ | _F_ ) − _E_ ( _Y_ | _F_ ) ≥ _ϵ >_ 0}, we see that the indicated set has probability 0 for all _ϵ >_ 0, and we have proved (5.1.2). 

_5.1 Conditional Expectation_ 

227 

Let _Yn_ = _X_ − _Xn_ . It suffices to show that _E_ ( _Yn_ | _F_ ) ↓ 0. Since _Yn_ ↓, (5.1.2) implies _Zn_ ≡ _E_ ( _Yn_ | _F_ ) ↓ a limit _Z_ ∞. If _A_ ∈ _F_ , then 

**==> picture [98 x 26] intentionally omitted <==**

Letting _n_ →∞, noting _Yn_ ↓ 0, and using the dominated convergence theorem gives that � _A[Z]_[∞] _[dP]_[=][ 0 for all] _[ A]_[ ∈] _[F]_[, so] _[ Z]_[∞][≡][0] _[.]_ ■ 

**Exercise 5.1.3.** Prove **Chebyshev’s inequality.** If _a >_ 0, then 

**==> picture [136 x 13] intentionally omitted <==**

**Exercise 5.1.4.** Suppose _X_ ≥ 0 and _EX_ = ∞. (There is nothing to prove when _EX <_ ∞ _._ ) Show there is a unique _F_ -measurable _Y_ with 0 ≤ _Y_ ≤∞ so that 

**==> picture [161 x 25] intentionally omitted <==**

Hint: Let _XM_ = _X_ ∧ _M_ , _YM_ = _E_ ( _XM_ | _F_ ), and let _M_ →∞. 

**Theorem 5.1.3.** _If ϕ is convex and E_ | _X_ | _, E_ | _ϕ_ ( _X_ )| _<_ ∞ _, then_ 

**==> picture [238 x 11] intentionally omitted <==**

_Proof._ If _ϕ_ is linear, the result is trivial, so we will suppose _ϕ_ is not linear. We do this so that if we let _S_ = {( _a, b_ ) : _a, b_ ∈ **Q** _, ax_ + _b_ ≤ _ϕ_ ( _x_ ) for all _x_ }, then _ϕ_ ( _x_ ) = sup{ _ax_ + _b_ : ( _a, b_ ) ∈ _S_ }. See the proof of Theorem 1.6.2 for more details. If _ϕ_ ( _x_ ) ≥ _ax_ + _b_ , then (5.1.2) and (5.1.1) imply 

**==> picture [155 x 11] intentionally omitted <==**

Taking the sup over ( _a, b_ ) ∈ _S_ gives 

**==> picture [142 x 11] intentionally omitted <==**

which proves the desired result. ■ 

**Remark.** Here we have written a.s. by the inequalities to stress that there is an exceptional set for each _a, b_ , so we have to take the sup over a countable set. 

**Exercise 5.1.5.** Imitate the proof in the remark after Theorem 1.5.2 to prove the conditional Cauchy-Schwarz inequality. 

**==> picture [139 x 13] intentionally omitted <==**

**Theorem 5.1.4.** _Conditional expectation is a contraction in L[p] , p_ ≥ 1 _._ 

_Proof._ (5.1.4) implies | _E_ ( _X_ | _F_ )| _[p]_ ≤ _E_ (| _X_ | _[p]_ | _F_ ). Taking expected values gives 

_E_ (| _E_ ( _X_ | _F_ )| _[p]_ ) ≤ _E_ ( _E_ (| _X_ | _[p]_ | _F_ )) = _E_ | _X_ | _[p]_ ■ 

_Martingales_ 

228 

In the last equality, we have used an identity that is an immediate consequence of the definition (use property (ii) in the definition with _A_ = _�_ ). 

**==> picture [224 x 10] intentionally omitted <==**

Conditional expectation also has properties, like (5.1.5), that have no analogue for “ordinary” expectation. 

**Theorem 5.1.5.** _If F_ ⊂ _G and E_ ( _X_ | _G_ ) ∈ _F, then E_ ( _X_ | _F_ ) = _E_ ( _X_ | _G_ ) _._ 

_Proof._ By assumption, _E_ ( _X_ | _G_ ) ∈ _F_ . To check the other part of the definition, we note that if _A_ ∈ _F_ ⊂ _G_ , then 

**==> picture [237 x 26] intentionally omitted <==**

**Theorem 5.1.6.** _If F_ 1 ⊂ _F_ 2 _, then (i) E_ ( _E_ ( _X_ | _F_ 1)| _F_ 2) = _E_ ( _X_ | _F_ 1) _, (ii) E_ ( _E_ ( _X_ | _F_ 2)| _F_ 1) = _E_ ( _X_ | _F_ 1) _._ 

In words, the smaller _σ_ -field always wins. As the proof will show, the first equality is trivial. The second is easy to prove, but in combination with Theorem 5.1.7 is a powerful tool for computing conditional expectations. I have seen it used several times to prove results that are false. 

_Proof._ Once we notice that _E_ ( _X_ | _F_ 1) ∈ _F_ 2, (i) follows from Example 5.1.1. To prove (ii), notice that _E_ ( _X_ | _F_ 1) ∈ _F_ 1, and if _A_ ∈ _F_ 1 ⊂ _F_ 2, then 

**==> picture [284 x 26] intentionally omitted <==**

**Exercise 5.1.6.** Give an example on _�_ = { _a, b, c_ } in which 

**==> picture [157 x 11] intentionally omitted <==**

The next result shows that for conditional expectation with respect to _F_ , random variables _X_ ∈ _F_ are like constants. They can be brought outside the “integral.” 

**Theorem 5.1.7.** _If X_ ∈ _F and E_ | _Y_ | _, E_ | _XY_ | _<_ ∞ _, then_ 

**==> picture [107 x 10] intentionally omitted <==**

_Proof._ The right-hand side ∈ _F_ , so we have to check (ii). To do this, we use the usual four-step procedure. First, suppose _X_ = 1 _B_ with _B_ ∈ _F_ . In this case, if _A_ ∈ _F_ , 

**==> picture [296 x 26] intentionally omitted <==**

_5.1 Conditional Expectation_ 

229 

so (ii) holds. The last result extends to simple _X_ by linearity. If _X, Y_ ≥ 0, let _Xn_ be simple random variables that ↑ _X_ , and use the monotone convergence theorem to conclude that 

**==> picture [135 x 26] intentionally omitted <==**

To prove the result in general, split _X_ and _Y_ into their positive and negative parts. ■ 

**Exercise 5.1.7.** Show that when _E_ | _X_ |, _E_ | _Y_ |, and _E_ | _XY_ | are finite, each statement implies the next one, and give examples with _X, Y_ ∈{−1 _,_ 0 _,_ 1} a.s. that show the reverse implications are false: (i) _X_ and _Y_ are independent, (ii) _E_ ( _Y_ | _X_ ) = _EY_ , (iii) _E_ ( _XY_ ) = _EXEY_ . 

**==> picture [154 x 84] intentionally omitted <==**

Figure 5.1. Conditional expectation as projection in _L_[2] . 

**Theorem 5.1.8.** _Suppose EX_[2] _<_ ∞ _. E_ ( _X_ | _F_ ) _is the variable Y_ ∈ _F that minimizes the “mean square error” E_ ( _X_ − _Y_ )[2] _._ 

**Remark.** This result gives a “geometric interpretation” of _E_ ( _X_ | _F_ ) (see Figure 5.1). _L_[2] ( _Fo_ ) = { _Y_ ∈ _Fo_ : _EY_[2] _<_ ∞} is a Hilbert space, and _L_[2] ( _F_ ) is a closed subspace. In this case, _E_ ( _X_ | _F_ ) is the projection of _X_ onto _L_[2] ( _F_ ). That is, the point in the subspace closest to _X_ . 

_Proof._ We begin by observing that if _Z_ ∈ _L_[2] ( _F_ ), then Theorem 5.1.7 implies 

**==> picture [104 x 10] intentionally omitted <==**

( _E_ | _XZ_ | _<_ ∞ by the Cauchy-Schwarz inequality.) Taking expected values gives 

**==> picture [184 x 11] intentionally omitted <==**

or, rearranging, 

**==> picture [186 x 13] intentionally omitted <==**

If _Y_ ∈ _L_[2] ( _F_ ) and _Z_ = _E_ ( _X_ | _F_ ) − _Y_ , then 

**==> picture [294 x 13] intentionally omitted <==**

_Martingales_ 

230 

since the cross-product term vanishes. From the last formula, it is easy to see _E_ ( _X_ − _Y_ )[2] is minimized when _Z_ = 0. ■ 

**Exercise 5.1.8.** Show that if _G_ ⊂ _F_ and _EX_[2] _<_ ∞, then 

**==> picture [313 x 12] intentionally omitted <==**

Dropping the second term on the left, we get an inequality that says geometrically, the larger the subspace, the closer the projection is, or statistically, more information means a smaller mean square error. An important special case occurs when _G_ = {∅ _, �_ }. 

**Exercise 5.1.9.** Let var ( _X_ | _F_ ) = _E_ ( _X_[2] | _F_ ) − _E_ ( _X_ | _F_ )[2] . Show that 

**==> picture [183 x 10] intentionally omitted <==**

**Exercise 5.1.10.** Let _Y_ 1 _, Y_ 2 _, . . ._ be i.i.d. with mean _µ_ and variance _σ_[2] , _N_ an independent positive integer valued r.v. with _EN_[2] _<_ ∞ and _X_ = _Y_ 1 + · · · + _YN_ . Show that var ( _X_ ) = _σ_[2] _EN_ + _µ_[2] var ( _N_ ) _._ To understand and help remember the formula, think about the two special cases in which _N_ or _Y_ is constant. 

**Exercise 5.1.11.** Show that if _X_ and _Y_ are random variables with _E_ ( _Y_ | _G_ ) = _X_ and _EY_[2] = _EX_[2] _<_ ∞, then _X_ = _Y_ a.s. 

**Exercise 5.1.12.** The result in the last exercise implies that if _EY_[2] _<_ ∞ and _E_ ( _Y_ | _G_ ) has the same distribution as _Y_ , then _E_ ( _Y_ | _G_ ) = _Y_ a.s. Prove this under the assumption _E_ | _Y_ | _<_ ∞. Hint: The trick is to prove that sgn ( _X_ ) = sgn ( _E_ ( _X_ | _G_ )) a.s., and then take _X_ = _Y_ − _c_ to get the desired result. 

## **5.1.3** _**Regular Conditional Probabilities***_ 

Let ( _�, F, P_ ) be a probability space, _X_ : ( _�, F_ ) → ( _S, S_ ) a measurable map, and _G_ a _σ_ -field ⊂ _F_ . _µ_ : _�_ × _S_ → [0 _,_ 1] is said to be a **regular conditional distribution** for _X_ given _G_ if 

(i) For each _A_ , _ω_ → _µ_ ( _ω, A_ ) is a version of _P_ ( _X_ ∈ _A_ | _G_ ) _._ (ii) For a.e. _ω_ , _A_ → _µ_ ( _ω, A_ ) is a probability measure on ( _S, S_ ) _._ 

When _S_ = _�_ and _X_ is the identity map, _µ_ is called a **regular conditional probability** . 

**Exercise 5.1.13. Continuation of Example 1.4.** Suppose _X_ and _Y_ have a joint density _f_ ( _x, y_ ) _>_ 0. Let 

**==> picture [185 x 27] intentionally omitted <==**

Show that _µ_ ( _Y_ ( _ω_ ) _, A_ ) is a r.c.d. for _X_ given _σ_ ( _Y_ ) _._ 

_5.1 Conditional Expectation_ 

231 

Regular conditional distributions are useful because they allow us to simultaneously compute the conditional expectation of all functions of _X_ and to generalize properties of ordinary expectation in a more straightforward way. 

**Exercise 5.1.14.** Let _µ_ ( _ω, A_ ) be a r.c.d. for _X_ given _F_ , and let _f_ : ( _S, S_ ) → ( **R** _, R_ ) have _E_ | _f_ ( _X_ )| _<_ ∞. Start with simple functions and show that 

**==> picture [167 x 26] intentionally omitted <==**

**Exercise 5.1.15.** Use regular conditional probability to get the conditional H¨older inequality from the unconditional one, that is, show that if _p_ , _q_ ∈ (1 _,_ ∞) with 1 _/p_ + 1 _/q_ = 1 then 

**==> picture [179 x 13] intentionally omitted <==**

Unfortunately, r.c.d.’s do not always exist. The first example was due to Dieudonn´e (1948). See Doob (1953), p. 624, or Faden (1985) for more recent developments. Without going into the details of the example, it is easy to see the source of the problem. If _A_ 1 _, A_ 2 _, . . ._ are disjoint, then (5.1.1) and (5.1.3) imply 

**==> picture [192 x 24] intentionally omitted <==**

but if _S_ contains enough countable collections of disjoint sets, the exceptional sets may pile up. Fortunately, 

**Theorem 5.1.9.** _r.c.d.’s exist if_ ( _S, S_ ) _is nice._ 

_Proof._ By definition, there is a 1-1 map _ϕ_ : _S_ → **R** so that _ϕ_ and _ϕ_[−][1] are measurable. Using monotonicity (5.1.2) and throwing away a countable collection of null sets, we find there is a set _�o_ with _P_ ( _�o_ ) = 1 and a family of random variables _G_ ( _q, ω_ ), _q_ ∈ **Q** so that _q_ → _G_ ( _q, ω_ ) is nondecreasing and _ω_ → _G_ ( _q, ω_ ) is a version of _P_ ( _ϕ_ ( _X_ ) ≤ _q_ | _G_ ). Let _F_ ( _x, ω_ ) = inf{ _G_ ( _q, ω_ ) : _q > x_ }. The notation may remind the reader of the proof of Theorem 3.2.6. The argument given there shows _F_ is a distribution function. Since _G_ ( _qn, ω_ ) ↓ _F_ ( _x, ω_ ), the remark after Theorem 5.1.2 implies that _F_ ( _x, ω_ ) is a version of _P_ ( _ϕ_ ( _X_ ) ≤ _x_ | _G_ ) _._ 

Now, for each _ω_ ∈ _�o_ , there is a unique measure _ν_ ( _ω,_ ·) on ( **R** _, R_ ) so that _ν_ ( _ω,_ (−∞ _, x_ ]) = _F_ ( _x, ω_ ). To check that for each _B_ ∈ _R_ , _ν_ ( _ω, B_ ) is a version of _P_ ( _ϕ_ ( _X_ ) ∈ _B_ | _G_ ), we observe that the class of _B_ for which this statement is true (this includes the measurability of _ω_ → _ν_ ( _ω, B_ )) is a _λ_ -system that contains all sets of the form ( _a_ 1 _, b_ 1] ∪· · · ( _ak, bk_ ] where −∞≤ _ai < bi_ ≤∞, so the desired result follows from the _π_ − _λ_ theorem. To extract the desired r.c.d., notice that if _A_ ∈ _S_ and _B_ = _ϕ_ ( _A_ ), then _B_ = ( _ϕ_[−][1] )[−][1] ( _A_ ) ∈ _R_ , and set _µ_ ( _ω, A_ ) = _ν_ ( _ω, B_ ) _._ ■ 

The following generalization of Theorem 5.1.9 will be needed in Section 6.1. 

_Martingales_ 

232 

**Exercise 5.1.16.** Suppose _X_ and _Y_ take values in a nice space ( _S, S_ ) and _G_ = _σ_ ( _Y_ ). There is a function _µ_ : _S_ × _S_ → [0 _,_ 1] so that (i) for each A, _µ_ ( _Y_ ( _ω_ ) _, A_ ) is a version of _P_ ( _X_ ∈ _A_ | _G_ ) 

(ii) for a.e. _ω_ , _A_ → _µ_ ( _Y_ ( _ω_ ) _, A_ ) is a probability measure on ( _S, S_ ) _._ 

## **5.2 Martingales, Almost Sure Convergence** 

In this section we will define martingales and their cousins supermartingales and submartingales, and take the first steps in developing their theory. Let _Fn_ be a **filtration** , that is, an increasing sequence of _σ_ -fields. A sequence _Xn_ is said to be **adapted** to _Fn_ if _Xn_ ∈ _Fn_ for all _n_ . If _Xn_ is sequence with 

(i) _E_ | _Xn_ | _<_ ∞, 

(ii) _Xn_ is adapted to _Fn_ , 

(iii) _E_ ( _Xn_ +1| _Fn_ ) = _Xn_ for all _n_ , 

then _X_ is said to be a **martingale** (with respect to _Fn_ ). If in the last definition, = is replaced by ≤ or ≥, then _X_ is said to be a **supermartingale** or **submartingale** , respectively. 

**Example 5.2.1. Simple random walk.** Consider the successive tosses of a fair coin and let _ξn_ = 1 if the _n_ th toss is heads and _ξn_ = −1 if the _n_ th toss is tails. Let _Xn_ = _ξ_ 1 + · · · + _ξn_ and _Fn_ = _σ_ ( _ξ_ 1 _, . . . , ξn_ ) for _n_ ≥ 1, _X_ 0 = 0 and _F_ 0 = {∅ _, �_ }. I claim that _Xn_ , _n_ ≥ 0, is a martingale with respect to _Fn_ . To prove this, we observe that _Xn_ ∈ _Fn_ , _E_ | _Xn_ | _<_ ∞, and _ξn_ +1 is independent of _Fn_ , so using the linearity of conditional expectation, (5.1.1), and Example 5.1.2, 

**==> picture [274 x 10] intentionally omitted <==**

Note that, in this example, _Fn_ = _σ_ ( _X_ 1 _, . . . , Xn_ ) and _Fn_ is the smallest filtration that _Xn_ is adapted to. In what follows, when the filtration is not mentioned, we will take _Fn_ = _σ_ ( _X_ 1 _, . . . , Xn_ ) _._ 

**Exercise 5.2.1.** Suppose _Xn_ is a martingale w.r.t. _Gn_ and let _Fn_ = _σ_ ( _X_ 1 _, . . . , Xn_ ). Then _Gn_ ⊃ _Fn_ and _Xn_ is a martingale w.r.t. _Fn._ 

**Example 5.2.2. Superharmonic functions.** If the coin tosses considered above have _P_ ( _ξn_ = 1) ≤ 1 _/_ 2 then the computation just completed shows _E_ ( _Xn_ +1| _Fn_ ) ≤ _Xn_ , i.e., _Xn_ is a supermartingale. In this case, _Xn_ corresponds to betting on an unfavorable game so there is nothing “super” about a supermartingale. The name comes from the fact that if _f_ is superharmonic (i.e., _f_ has continuous derivatives of order ≤ 2 and _∂_[2] _f/∂x_ 1[2][+ · · · +] _[ ∂]_[2] _[f/∂x] d_[2][≤][0), then] 

**==> picture [143 x 27] intentionally omitted <==**

_5.2 Martingales, Almost Sure Convergence_ 

233 

where _B_ ( _x, r_ ) = { _y_ : | _x_ − _y_ | ≤ _r_ } is the ball of radius _r_ , and | _B_ (0 _, r_ )| is the volume of the ball of radius _r_ . 

**Exercise 5.2.2.** Suppose _f_ is superharmonic on **R** _[d]_ . Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. uniform on _B_ (0 _,_ 1), and define _Sn_ by _Sn_ = _Sn_ −1 + _ξn_ for _n_ ≥ 1 and _S_ 0 = _x_ . Show that _Xn_ = _f_ ( _Sn_ ) is a supermartingale. 

Our first result is an immediate consequence of the definition of a supermartingale. We could take the conclusion of the result as the definition of supermartingale, 

**Theorem 5.2.1.** _If Xn is a supermartingale then for n > m, E_ ( _Xn_ | _Fm_ ) ≤ _Xm._ 

_Proof._ The definition gives the result for _n_ = _m_ + 1. Suppose _n_ = _m_ + _k_ with _k_ ≥ 2. By Theorem 5.1.2, 

**==> picture [266 x 11] intentionally omitted <==**

by the definition and (5.1.2). The desired result now follows by induction. ■ 

**Theorem 5.2.2.** _(i) If Xn is a submartingale, then for n > m, E_ ( _Xn_ | _Fm_ ) ≥ _Xm. (ii) If Xn is a martingale then for n > m, E_ ( _Xn_ | _Fm_ ) = _Xm._ 

_Proof._ To prove (i), note that − _Xn_ is a supermartingale and use (5.1.1). For (ii), observe that _Xn_ is a supermartingale and a submartingale. ■ 

**Remark.** The idea in the proof of Theorem 5.2.2 can be used many times below. To keep from repeating ourselves, we will just state the result for either supermartingales or submartingales and leave it to the reader to translate the result for the other two. 

**Theorem 5.2.3.** _If Xn is a martingale w.r.t. Fn and ϕ is a convex function with E_ | _ϕ_ ( _Xn_ )| _<_ ∞ _for all n, then ϕ_ ( _Xn_ ) _is a submartingale w.r.t. Fn. Consequently, if p_ ≥ 1 _and E_ | _Xn_ | _[p] <_ ∞ _for all n, then_ | _Xn_ | _[p] is a submartingale w.r.t. Fn._ 

_Proof._ By Jensen’s inequality and the definition, 

**==> picture [277 x 11] intentionally omitted <==**

**Theorem 5.2.4.** _If Xn is a submartingale w.r.t. Fn and ϕ is an increasing convex function with E_ | _ϕ_ ( _Xn_ )| _<_ ∞ _for all n, then ϕ_ ( _Xn_ ) _is a submartingale w.r.t. Fn. Consequently (i) If Xn is a submartingale, then_ ( _Xn_ − _a_ )[+] _is a submartingale. (ii) If Xn is a supermartingale, then Xn_ ∧ _a is a supermartingale._ 

_Martingales_ 

234 

_E_ ( _ϕ_ ( _Xn_ +1)| _Fn_ ) ≥ _ϕ_ ( _E_ ( _Xn_ +1| _Fn_ )) ≥ _ϕ_ ( _Xn_ ) ■ 

_Proof._ By Jensen’s inequality and the assumptions, 

**Exercise 5.2.3.** Give an example of a submartingale _Xn_ so that _Xn_[2][is][a][super-] martingale. Hint: _Xn_ does not have to be random. 

Let _Fn_ , _n_ ≥ 0 be a filtration. _Hn_ , _n_ ≥ 1 is said to be a **predictable sequence** if _Hn_ ∈ _Fn_ −1 for all _n_ ≥ 1. In words, the value of _Hn_ may be predicted (with certainty) from the information available at time _n_ − 1. In this section, we will be thinking of _Hn_ as the amount of money a gambler will bet at time _n_ . This can be based on the outcomes at times 1 _, . . . , n_ − 1, but not on the outcome at time _n_ ! 

Once we start thinking of _Hn_ as a gambling system, it is natural to ask how much money we would make if we used it. For concreteness, let us suppose that the game consists of flipping a coin and that for each dollar you bet, you win one dollar when the coin comes up heads and lose your dollar when the coin comes up tails. Let _Xn_ be the net amount of money you would have won at time _n_ if you had bet one dollar each time. If you bet according to a gambling system _H_ , then your winnings at time _n_ would be 

**==> picture [147 x 32] intentionally omitted <==**

since _Xm_ − _Xm_ −1 = +1 or −1 when the _m_ th toss results in a win or loss, respectively. 

Let _ξm_ = _Xm_ − _Xm_ −1. A famous gambling system called the “martingale” is defined by _H_ 1 = 1 and for _n_ ≥ 2, _Hn_ = 2 _Hn_ −1 if _ξn_ −1 = −1 and _Hn_ = 1 if _ξn_ −1 = 1. In words, we double our bet when we lose, so that if we lose _k_ times and then win, our net winnings will be −1 − 2 _. . ._ − 2 _[k]_[−][1] + 2 _[k]_ = 1. This system seems to provide us with a “sure thing” as long as _P_ ( _ξm_ = 1) _>_ 0. However, the next result says there is no system for beating an unfavorable game. 

**Theorem 5.2.5.** _Let Xn, n_ ≥ 0 _, be a supermartingale. If Hn_ ≥ 0 _is predictable and each Hn is bounded then_ ( _H_ · _X_ ) _n is a supermartingale._ 

_Proof._ Using the fact that conditional expectation is linear, ( _H_ · _X_ ) _n_ ∈ _Fn_ , _Hn_ ∈ _Fn_ −1, and (5.1.7), we have 

_E_ (( _H_ · _X_ ) _n_ +1| _Fn_ ) = ( _H_ · _X_ ) _n_ + _E_ ( _Hn_ +1( _Xn_ +1 − _Xn_ )| _Fn_ ) = ( _H_ · _X_ ) _n_ + _Hn_ +1 _E_ (( _Xn_ +1 − _Xn_ )| _Fn_ ) ≤ ( _H_ · _X_ ) _n_ since _E_ (( _Xn_ +1 − _Xn_ )| _Fn_ ) ≤ 0 and _Hn_ +1 ≥ 0 _._ ■ 

**Remark.** The same result is obviously true for submartingales and for martingales (in the last case, without the restriction _Hn_ ≥ 0) _._ 

235 

_5.2 Martingales, Almost Sure Convergence_ 

The notion of a stopping time, introduced in Section 4.1, is closely related to the concept of a gambling system. Recall that a random variable _N_ is said to be a **stopping time** if { _N_ = _n_ } ∈ _Fn_ for all _n <_ ∞. If you think of _N_ as the time a gambler stops gambling, then the condition above says that the decision to stop at time _n_ must be measurable with respect to the information he has at that time. If we let _Hn_ = 1{ _N_ ≥ _n_ }, then { _N_ ≥ _n_ } = { _N_ ≤ _n_ − 1} _[c]_ ∈ _Fn_ −1, so _Hn_ is predictable, and it follows from Theorem 5.2.5 that ( _H_ · _X_ ) _n_ = _XN_ ∧ _n_ − _X_ 0 is a supermartingale. Since the constant sequence _Yn_ = _X_ 0 is a supermartingale and the sum of two supermartingales is also, we have: 

**Theorem 5.2.6.** _If N is a stopping time and Xn is a supermartingale, then XN_ ∧ _n is a supermartingale._ 

**==> picture [180 x 72] intentionally omitted <==**

**----- Start of picture text -----**<br>
b � [•] � [•]<br>• � •<br>•<br>[•][�]<br>� [•] • •<br>• � [•][�][•][�]<br>�<br>a • [�] • [�] • [•][A] A•<br>**----- End of picture text -----**<br>


Figure 5.2. Upcrossings of ( _a, b_ ). Lines indicate increments that are included in ( _H_ · _X_ ) _n_ . In _Yn_ the points _< a_ are moved up to _a_ . 

Although you cannot make money with gambling systems, you can prove theorems with them. Suppose _Xn_ , _n_ ≥ 0, is a submartingale. Let _a < b_ , let _N_ 0 = −1, and for _k_ ≥ 1 let (see Figure 5.2 for a picture) 

**==> picture [156 x 30] intentionally omitted <==**

The _Nj_ are stopping times, and { _N_ 2 _k_ −1 _< m_ ≤ _N_ 2 _k_ } = { _N_ 2 _k_ −1 ≤ _m_ − 1} ∩{ _N_ 2 _k_ ≤ _m_ − 1} _[c]_ ∈ _Fm_ −1, so 

**==> picture [194 x 34] intentionally omitted <==**

defines a predictable sequence. _X_ ( _N_ 2 _k_ −1) ≤ _a_ and _X_ ( _N_ 2 _k_ ) ≥ _b_ , so between times _N_ 2 _k_ −1 and _N_ 2 _k_ , _Xm_ crosses from below _a_ to above _b_ . _Hm_ is a gambling system that tries to take advantage of these “upcrossings.” In stock market terms, we buy when _Xm_ ≤ _a_ and sell when _Xm_ ≥ _b_ , so every time an upcrossing is completed, we make a profit of ≥ ( _b_ − _a_ ). Finally, _Un_ = sup{ _k_ : _N_ 2 _k_ ≤ _n_ } is the number of upcrossings completed by time _n._ 

**==> picture [352 x 10] intentionally omitted <==**

**==> picture [190 x 12] intentionally omitted <==**

236 

_Martingales_ 

_Proof._ Let _Ym_ = _a_ + ( _Xm_ − _a_ )[+] . By Theorem 5.2.4, _Ym_ is a submartingale. Clearly, it upcrosses [ _a, b_ ] the same number of times that _Xm_ does, and we have ( _b_ − _a_ ) _Un_ ≤ ( _H_ · _Y_ ) _n_ , since each upcrossing results in a profit ≥ ( _b_ − _a_ ), and a final incomplete upcrossing (if there is one) makes a nonnegative contribution to the right-hand side. Let _Km_ = 1 − _Hm_ . Clearly, _Yn_ − _Y_ 0 = ( _H_ · _Y_ ) _n_ + ( _K_ · _Y_ ) _n_ , and it follows from Theorem 5.2.5 that _E_ ( _K_ · _Y_ ) _n_ ≥ _E_ ( _K_ · _Y_ )0 = 0, so _E_ ( _H_ · _Y_ ) _n_ ≤ _E_ ( _Yn_ − _Y_ 0), proving the desired inequality. ■ 

We have proved the result in its classical form, even though this is a little misleading. The key fact is that _E_ ( _K_ · _Y_ ) _n_ ≥ 0, that is, no matter how hard you try, you can’t lose money betting on a submartingale. From the upcrossing inequality, we easily get 

**Theorem 5.2.8. Martingale convergence theorem.** _If Xn is a submartingale with_ sup _EXn_[+] _[<]_[ ∞] _[, then as][ n]_[ →∞] _[,][ X][n][ converges a.s. to a limit][ X][ with][ E]_[|] _[X]_[|] _[ <]_[ ∞] _[.]_ 

_Proof._ Since ( _X_ − _a_ )[+] ≤ _X_[+] + | _a_ |, Theorem 5.2.7 implies that 

**==> picture [131 x 13] intentionally omitted <==**

As _n_ ↑∞, _Un_ ↑ _U_ the number of upcrossings of [ _a, b_ ] by the whole sequence, so if sup _EXn_[+] _[<]_[ ∞][, then] _[ EU][<]_[ ∞][and hence] _[ U][<]_[ ∞][a.s. Since the last conclusion] holds for all rational _a_ and _b_ , 

∪ _a,b_ ∈ **Q** {lim inf _Xn < a < b <_ lim sup _Xn_ } has probability 0 

and hence lim sup _Xn_ = lim inf _Xn_ a.s., that is, lim _Xn_ exists a.s. Fatou’s lemma guarantees _EX_[+] ≤ lim inf _EXn_[+] _[<]_[ ∞][,][so] _[X][<]_[ ∞][a.s.][To][see] _[X][>]_[ −∞][,][we] observe that 

**==> picture [169 x 13] intentionally omitted <==**

(since _Xn_ is a submartingale), so another application of Fatou’s lemma shows 

**==> picture [209 x 19] intentionally omitted <==**

and completes the proof. 

**==> picture [8 x 8] intentionally omitted <==**

**Remark.** To prepare for the proof of Theorem 5.6.1, the reader should note that we have shown that if the number of upcrossings of ( _a, b_ ) by _Xn_ is finite for all _a, b_ ∈ **Q** , then the limit of _Xn_ exists. 

An important special case of Theorem 5.2.8 is 

**Theorem 5.2.9.** _If Xn_ ≥ 0 _is a supermartingale, then as n_ →∞ _, Xn_ → _X a.s. and EX_ ≤ _EX_ 0 _._ 

_5.2 Martingales, Almost Sure Convergence_ 

237 

_Proof. Yn_ = − _Xn_ ≤ 0 is a submartingale with _EYn_[+][=][ 0. Since] _[ EX]_[0][≥] _[EX][n]_[, the] inequality follows from Fatou’s lemma. ■ 

In the next section, we will give several applications of the last two results. We close this one by giving two “counterexamples.” 

**Example 5.2.3.** The first shows that the assumptions of Theorem 5.2.9 (or 5.2.8) do not guarantee convergence in _L_[1] _._ Let _Sn_ be a symmetric simple random walk with _S_ 0 = 1, that is, _Sn_ = _Sn_ −1 + _ξn_ where _ξ_ 1 _, ξ_ 2 _, . . ._ are i.i.d. with _P_ ( _ξi_ = 1) = _P_ ( _ξi_ = −1) = 1 _/_ 2. Let _N_ = inf{ _n_ : _Sn_ = 0} and let _Xn_ = _SN_ ∧ _n_ . Theorem 5.2.6 implies that _Xn_ is a nonnegative martingale. Theorem 5.2.9 implies _Xn_ converges to a limit _X_ ∞ _<_ ∞ that must be ≡ 0, since convergence to _k >_ 0 is impossible. (If _Xn_ = _k >_ 0, then _Xn_ +1 = _k_ ± 1.) Since _EXn_ = _EX_ 0 = 1 for all _n_ and _X_ ∞ = 0, convergence cannot occur in _L_[1] _._ 

Example 5.2.3 is an important counterexample to keep in mind as you read the rest of this chapter. The next two are not as important. 

**Example 5.2.4.** We will now give an example of a martingale with _Xk_ → 0 in probability but not a.s. Let _X_ 0 = 0. When _Xk_ −1 = 0, let _Xk_ = 1 or −1 with probability 1 _/_ 2 _k_ and = 0 with probability 1 − 1 _/k_ . When _Xk_ −1 ̸= 0, let _Xk_ = _kXk_ −1 with probability 1 _/k_ and = 0 with probability 1 − 1 _/k_ . From the construction, _P_ ( _Xk_ = 0) = 1 − 1 _/k_ , so _Xk_ → 0 in probability. On the other hand, the second Borel-Cantelli lemma implies _P_ ( _Xk_ = 0 for _k_ ≥ _K_ ) = 0, and values in (−1 _,_ 1) −{0} are impossible, so _Xk_ does not converge to 0 a.s. 

**Exercise 5.2.4.** Give an example of a martingale _Xn_ with _Xn_ →−∞ a.s. Hint: Let _Xn_ = _ξ_ 1 + · · · + _ξn_ , where the _ξi_ are independent (but not identically distributed) with _Eξi_ = 0. 

Our final result is useful in reducing questions about submartingales to questions about martingales. 

**Theorem 5.2.10. Doob’s decomposition.** _Any submartingale Xn, n_ ≥ 0 _, can be written in a unique way as Xn_ = _Mn_ + _An, where Mn is a martingale and An is a predictable increasing sequence with A_ 0 = 0 _._ 

_Proof._ We want _Xn_ = _Mn_ + _An_ , _E_ ( _Mn_ | _Fn_ −1) = _Mn_ −1, and _An_ ∈ _Fn_ −1. So we must have 

**==> picture [220 x 30] intentionally omitted <==**

_Martingales_ 

238 

and it follows that 

**==> picture [171 x 11] intentionally omitted <==**

(b) _Mn_ = _Xn_ − _An_ 

Now _A_ 0 = 0 and _M_ 0 = _X_ 0 by assumption, so we have _An_ and _Mn_ defined for all time, and we have proved uniqueness. To check that our recipe works, we observe that _An_ − _An_ −1 ≥ 0 since _Xn_ is a submartingale and induction shows _An_ ∈ _Fn_ −1. To see that _Mn_ is a martingale, we use (b), _An_ ∈ _Fn_ −1 and (a): 

**==> picture [263 x 31] intentionally omitted <==**

which completes the proof. 

**==> picture [8 x 8] intentionally omitted <==**

**Exercise 5.2.5.** Let _Xn_ =[�] _m_ ≤ _n_[1] _[B] m_[and][suppose] _[B][n]_[∈] _[F][n]_[.][What][is][the][Doob] decomposition for _Xn_ ? 

## _**Exercises**_ 

**5.2.6.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be independent with _Eξi_ = 0 and var ( _ξm_ ) = _σm_[2] _[<]_[ ∞][, and let] _sn_[2][=][ �] _[n] m_ =1 _[σ]_[ 2] _m_[. Then] _[ S] n_[2][−] _[s] n_[2][is a martingale.] 

**5.2.7.** If _ξ_ 1 _, ξ_ 2 _, . . ._ are independent and have _Eξi_ = 0, then 

**==> picture [122 x 26] intentionally omitted <==**

is a martingale. When _k_ = 2 and _Sn_ = _ξ_ 1 + · · · + _ξn_ , 2 _Xn_[(2)][=] _[ S] n_[2][−][�] _m_ ≤ _n[ξ]_[ 2] _m[.]_ 

**5.2.8.** Generalize (i) of Theorem 5.2.4 by showing that if _Xn_ and _Yn_ are submartingales w.r.t. _Fn_ then _Xn_ ∨ _Yn_ is also. 

**5.2.9.** Let _Y_ 1 _, Y_ 2 _, . . ._ be nonnegative i.i.d. random variables with _EYm_ = 1 and _P_ ( _Ym_ = 1) _<_ 1. (i) Show that _Xn_ =[�] _m_ ≤ _n[Y][m]_[defines a martingale. (ii) Use The-] orem 5.2.9 and an argument by contradiction to show _Xn_ → 0 a.s. (iii) Use the strong law of large numbers to conclude (1 _/n_ ) log _Xn_ → _c <_ 0. 

**5.2.10.** Suppose _yn >_ −1 for all _n_ and[�] | _yn_ | _<_ ∞. Show that[�][∞] _m_ =1[(1][ +] _[ y][m]_[)] exists. 

**5.2.11.** Let _Xn_ and _Yn_ be positive integrable and adapted to _Fn_ . Suppose 

**==> picture [119 x 11] intentionally omitted <==**

with[�] _Yn <_ ∞ a.s. Prove that _Xn_ converges a.s. to a finite limit by finding a closely related supermartingale to which Theorem 5.2.9 can be applied. 

_5.3 Examples_ 

239 

**5.2.12.** Use the random walks in Exercise 5.2.2 to conclude that in _d_ ≤ 2, nonnegative superharmonic functions must be constant. The example _f_ ( _x_ ) = | _x_ |[2][−] _[d]_ shows this is false in _d >_ 2. 

**5.2.13. The switching principle.** Suppose _Xn_[1][and] _[ X] n_[2][are supermartingales with] respect to _Fn_ , and _N_ is a stopping time so that _XN_[1][≥] _[X] N_[2][. Then] 

**==> picture [216 x 34] intentionally omitted <==**

**5.2.14. Dubins’ inequality.** For every positive supermartingale _Xn_ , _n_ ≥ 0, the number of upcrossings _U_ of [ _a, b_ ] satisfies 

**==> picture [154 x 24] intentionally omitted <==**

To prove this, we let _N_ 0 = −1 and for _j_ ≥ 1, let 

**==> picture [157 x 32] intentionally omitted <==**

Let _Yn_ = 1 for 0 ≤ _n < N_ 1 and for _j_ ≥ 1, 

**==> picture [208 x 34] intentionally omitted <==**

(i) Use the switching principle in the previous exercise and induction to show that _Zn[j]_[=] _[ Y] n_ ∧ _Nj_[is][a][supermartingale.][(ii)][Use] _[EY] n_ ∧ _N_ 2 _k_[≤] _[EY]_ 0[and][let] _[n]_[ →∞][to][get] Dubins’ inequality. 

## **5.3 Examples** 

In this section, we will apply the martingale convergence theorem to generalize the second Borel-Cantelli lemma and to study Polya’s urn scheme, Radon Nikodym derivatives, and branching processes. The four topics are independent of each other and are taken up in the order indicated. 

## **5.3.1** _**Bounded Increments**_ 

Our first result shows that martingales with bounded increments either converge or oscillate between +∞ and −∞ _._ 

**Theorem 5.3.1.** _Let X_ 1 _, X_ 2 _, . . . be a martingale with_ | _Xn_ +1 − _Xn_ | ≤ _M <_ ∞ _. Let_ 

**==> picture [142 x 11] intentionally omitted <==**

**==> picture [216 x 11] intentionally omitted <==**

_Then P_ ( _C_ ∪ _D_ ) = 1 _._ 

_Martingales_ 

240 

_Proof._ Since _Xn_ − _X_ 0 is a martingale, we can without loss of generality suppose that _X_ 0 = 0. Let 0 _< K <_ ∞ and let _N_ = inf{ _n_ : _Xn_ ≤− _K_ }. _Xn_ ∧ _N_ is a martingale with _Xn_ ∧ _N_ ≥− _K_ − _M_ a.s. so applying Theorem 5.2.9 to _Xn_ ∧ _N_ + _K_ + _M_ shows lim _Xn_ exists on { _N_ = ∞}. Letting _K_ →∞, we see that the limit exists on {lim inf _Xn >_ −∞}. Applying the last conclusion to − _Xn_ , we see that lim _Xn_ exists on {lim sup _Xn <_ ∞} and the proof is complete. ■ 

**Exercise 5.3.1.** Let _Xn_ , _n_ ≥ 0, be a submartingale with sup _Xn <_ ∞. Let _ξn_ = _Xn_ − _Xn_ −1, and suppose _E_ (sup _ξn_[+][)] _[ <]_[ ∞][. Show that] _[ X][n]_[ converges a.s.] 

**Exercise 5.3.2.** Give an example of a martingale _Xn_ with sup _n_ | _Xn_ | _<_ ∞ and _P_ ( _Xn_ = _a_ i.o.) = 1 for _a_ = −1 _,_ 0 _,_ 1. This example shows that it is not enough to have sup | _Xn_ +1 − _Xn_ | _<_ ∞ in Theorem 5.3.1. 

**Exercise 5.3.3.** (Assumes familiarity with finite state Markov chains.) Fine tune the example for the previous problem so that _P_ ( _Xn_ = 0) → 1 − 2 _p_ and _P_ ( _Xn_ = −1), _P_ ( _Xn_ = 1) → _p_ , where _p_ is your favorite number in (0 _,_ 1), that is, you are asked to do this for one value of _p_ that you may choose. This example shows that a martingale can converge in distribution without converging a.s. (or in probability). 

**Exercise 5.3.4.** Let _Xn_ and _Yn_ be positive integrable and adapted to _Fn_ . Suppose _E_ ( _Xn_ +1| _Fn_ ) ≤ _Xn_ + _Yn_ , with[�] _Yn <_ ∞ a.s. Prove that _Xn_ converges a.s. to a _k_ finite limit. Hint: Let _N_ = inf _k_ � _m_ =1 _[Y][m][> M]_[,][and][stop your][supermartingale at] time _N_ . 

**Theorem 5.3.2. Second Borel-Cantelli lemma, II.** _Let Fn, n_ ≥ 0 _be a filtration with F_ 0 = {∅ _, �_ } _and An, n_ ≥ 1 _a sequence of events with An_ ∈ _Fn. Then_ 

**==> picture [165 x 34] intentionally omitted <==**

_Proof._ If we let _X_ 0 = 0 and _Xn_ =[�] _[n] m_ =1[1] _[A] m_[−] _[P]_[(] _[A][m]_[|] _[F][m]_[−][1][) for] _[ n]_[ ≥][1, then] _[ X][n]_ is a martingale with | _Xn_ − _Xn_ −1| ≤ 1. Using the notation of Theorem 5.3.1, we have 

**==> picture [275 x 72] intentionally omitted <==**

Since _P_ ( _C_ ∪ _D_ ) = 1, the result follows. 

**==> picture [8 x 8] intentionally omitted <==**

_5.3 Examples_ 

241 

**Exercise 5.3.5.** Let _pm_ ∈ [0 _,_ 1). Use the Borel-Cantelli lemmas to show that 

**==> picture [206 x 31] intentionally omitted <==**

**Exercise 5.3.6.** Show[�][∞] _n_ =2 _[P]_[(] _[A][n]_[| ∩] _[n] m_[−] =[1] 1 _[A] m[c]_[)][ = ∞][implies] _[ P]_[(][∩][∞] _m_ =1 _[A] m[c]_[)][ =][ 0] _[.]_ 

## **5.3.2** _**Polya’s Urn Scheme**_ 

An urn contains _r_ red and _g_ green balls. At each time we draw a ball out, then replace it, and add _c_ more balls of the color drawn. Let _Xn_ be the fraction of green balls after the _n_ th draw. To check that _Xn_ is a martingale, note that if there are _i_ red balls and _j_ green balls at time _n_ , then 

**==> picture [257 x 34] intentionally omitted <==**

and we have 

**==> picture [306 x 26] intentionally omitted <==**

Since _Xn_ ≥ 0, Theorem 5.2.9 implies that _Xn_ → _X_ ∞ a.s. To compute the distribution of the limit, we observe (a) the probability of getting green on the first _m_ draws then red on the next _ℓ_ = _n_ − _m_ draws is 

**==> picture [332 x 26] intentionally omitted <==**

and (b) any other outcome of the first _n_ draws with _m_ green balls drawn and _ℓ_ red balls drawn has the same probability since the denominator remains the same and the numerator is permuted. Consider the special case _c_ = 1, _g_ = 1, _r_ = 1. Let _Gn_ be the number of green balls after the _n_ th draw has been completed and the new ball has been added. It follows from (a) and (b) that 

**==> picture [205 x 27] intentionally omitted <==**

so _X_ ∞ has a uniform distribution on (0,1). 

If we suppose that _c_ = 1, _g_ = 2, and _r_ = 1, then 

**==> picture [249 x 26] intentionally omitted <==**

if _n_ →∞ and _m/n_ → _x_ . In general, the distribution of _X_ ∞ has density 

**==> picture [154 x 26] intentionally omitted <==**

This is the **beta distribution** with parameters _g/c_ and _r/c_ . In Example 5.4.5 we will see that the limit behavior changes drastically if, in addition to the _c_ balls of the color chosen, we always add one ball of the opposite color. 

_Martingales_ 

242 

## **5.3.3** _**Radon-Nikodym Derivatives**_ 

Let _µ_ be a finite measure and _ν_ a probability measure on ( _�, F_ ). Let _Fn_ ↑ _F_ be _σ_ -fields (i.e., _σ_ (∪ _Fn_ ) = _F_ ). Let _µn_ and _νn_ be the restrictions of _µ_ and _ν_ to _Fn_ . 

**Theorem 5.3.3.** _Suppose µn << νn for all n. Let Xn_ = _dµn/dνn and let X_ = lim sup _Xn. Then_ 

**==> picture [164 x 26] intentionally omitted <==**

**Remark.** _µr_ ( _A_ ) ≡ � _A[X dν]_[ is a measure] _[ << ν]_[. Since Theorem][ 5.2.9][ implies] _[ ν]_[(] _[X]_[=] ∞) = 0, _µs_ ( _A_ ) ≡ _µ_ ( _A_ ∩{ _X_ = ∞}) is singular w.r.t. _ν_ . Thus _µ_ = _µr_ + _µs_ gives the Lebesgue decomposition of _µ_ (see Theorem A.4.5), and _X_ ∞ = _dµr /dν_ , _ν_ -a.s. Here and in the proof we need to keep track of the measure to which the a.s. refers. 

## _Proof._ As the reader can probably anticipate: 

**==> picture [293 x 11] intentionally omitted <==**

_Proof._ We observe that, by definition, _Xn_ ∈ _Fn_ . Let _A_ ∈ _Fn_ . Since _Xn_ ∈ _Fn_ and _νn_ is the restriction of _ν_ to _Fn_ 

**==> picture [101 x 26] intentionally omitted <==**

Using the definition of _Xn_ and Exercise A.4.7 

**==> picture [125 x 26] intentionally omitted <==**

the last equality holding since _A_ ∈ _Fn_ and _µn_ is the restriction of _µ_ to _Fn_ . If _A_ ∈ _Fm_ −1 ⊂ _Fm_ , using the last result for _n_ = _m_ and _n_ = _m_ − 1 gives 

**==> picture [359 x 46] intentionally omitted <==**

Since _Xn_ is a nonnegative martingale, Theorem 5.2.9 implies that _Xn_ → _X ν_ - a.s. We want to check that the equality in the theorem holds. Dividing _µ_ ( _A_ ) by _µ_ ( _�_ ), we can without loss of generality suppose _µ_ is a probability measure. Let _ρ_ = ( _µ_ + _ν_ ) _/_ 2, _ρn_ = ( _µn_ + _νn_ ) _/_ 2 = the restriction of _ρ_ to _Fn_ . Let _Yn_ = _dµn/dρn_ , _Zn_ = _dνn/dρn_ . _Yn_ , _Zn_ ≥ 0 and _Yn_ + _Zn_ = 2 (by Exercise A.4.6), so _Yn_ and _Zn_ are bounded martingales with limits _Y_ and Z. As the reader can probably guess, 

**==> picture [14 x 10] intentionally omitted <==**

**==> picture [127 x 10] intentionally omitted <==**

_5.3 Examples_ 

243 

It suffices to prove the first equality. From the proof of Lemma 5.3.4, if _A_ ∈ _Fm_ ⊂ _Fn_ , 

**==> picture [130 x 26] intentionally omitted <==**

by the bounded convergence theorem. The last computation shows that 

**==> picture [184 x 26] intentionally omitted <==**

_G_ is a _π_ -system, so the _π_ − _λ_ theorem implies the equality is valid for all _A_ ∈ _F_ = _σ_ ( _G_ ) and (∗) is proved. 

It follows from Exercises A.4.8 and A.4.9 that _Xn_ = _Yn/Zn_ . At this point, the reader can probably leap to the conclusion that _X_ = _Y/Z_ . To get there carefully, note that _Y_ + _Z_ = 2 _ρ_ -a.s., so _ρ_ ( _Y_ = 0 _, Z_ = 0) = 0. Having ruled out 0 _/_ 0, we have _X_ = _Y/Z ρ_ -a.s. (Recall _X_ ≡ lim sup _Xn_ .) Let _W_ = (1 _/Z_ ) · 1( _Z>_ 0). Using (∗), then 1 = _ZW_ + 1( _Z_ =0), we have 

**==> picture [288 x 26] intentionally omitted <==**

Now (∗) implies _dν_ = _Z dρ_ , and it follows from the definitions that 

**==> picture [128 x 12] intentionally omitted <==**

the second equality holding since _ν_ ({ _Z_ = 0}) = 0. Combining things, we have 

(b) 

**==> picture [105 x 26] intentionally omitted <==**

To handle the other term, we note that (∗) implies _dµ_ = _Y dρ_ , and it follows from the definitions that { _X_ = ∞} = { _Z_ = 0} _µ_ -a.s. so 

**==> picture [138 x 26] intentionally omitted <==**

(c) 

Combining (a), (b), and (c) gives the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

**Example 5.3.1.** Suppose _Fn_ = _σ_ ( _Ik,n_ : 0 ≤ _k < Kn_ ) where for each _n_ , _Ik,n_ is a partition of _�_ , and the ( _n_ + 1)th partition is a refinement of the _n_ th. In this case, the condition _µn << νn_ is _ν_ ( _Ik,n_ ) = 0 implies _µ_ ( _Ik,n_ ) = 0, and the martingale _Xn_ = _µ_ ( _Ik,n_ ) _/ν_ ( _Ik,n_ ) on _Ik,n_ is an approximation to the Radon-Nikodym derivative. For a concrete example, consider _�_ = [0 _,_ 1), _Ik,n_ = [ _k_ 2[−] _[n] ,_ ( _k_ + 1)2[−] _[n]_ ) for 0 ≤ _k <_ 2 _[n]_ , and _ν_ = Lebesgue measure. 

**Exercise 5.3.7.** Check by direct computation that the _Xn_ in Example 5.3.1 is a martingale. Show that if we drop the condition _µn << νn_ and set _Xn_ = 0 when _ν_ ( _Ik,n_ ) = 0, then _E_ ( _Xn_ +1| _Fn_ ) ≤ _Xn._ 

**Exercise 5.3.8.** Apply Theorem 5.3.3 to Example 5.3.1 to get a “probabilistic” proof of the Radon-Nikodym theorem. To be precise, suppose _F_ is **countably** 

_Martingales_ 

244 

**generated** (i.e., there is a sequence of sets _An_ so that _F_ = _σ_ ( _An_ : _n_ ≥ 1)) and show that if _µ_ and _ν_ are _σ_ -finite measures and _µ << ν_ , then there is a function _g_ so that _µ_ ( _A_ ) = � _A[g dν]_[.] 

**Remark.** Before you object to this as circular reasoning (the Radon-Nikodym theorem was used to define conditional expectation!), observe that the conditional expectations that are needed for Example 5.3.1 have elementary definitions. 

**Kakutani dichotomy for infinite product measures.** Let _µ_ and _ν_ be measures on sequence space ( **R[N]** _, R_ **[N]** ) that make the coordinates _ξn_ ( _ω_ ) = _ωn_ independent. Let _Fn_ ( _x_ ) = _µ_ ( _ξn_ ≤ _x_ ), _Gn_ ( _x_ ) = _ν_ ( _ξn_ ≤ _x_ ). Suppose _Fn << Gn_ and let _qn_ = _dFn/dGn_ . Let _Fn_ = _σ_ ( _ξm_ : _m_ ≤ _n_ ), let _µn_ and _νn_ be the restrictions of _µ_ and _ν_ to _Fn_ , and let 

**==> picture [97 x 32] intentionally omitted <==**

Theorem 5.3.3 implies that _Xn_ → _X ν_ -a.s.[�][∞] _m_ =1[log(] _[q][m]_[)] _[ >]_[ −∞][is][a][tail][event,] so the Kolmogorov 0-1 law implies 

**==> picture [220 x 10] intentionally omitted <==**

and it follows from Theorem 5.3.3 that either _µ << ν_ or _µ_ ⊥ _ν_ . The next result gives a concrete criterion for which of the two alternatives occurs. 

**Theorem 5.3.5.** _µ << ν or µ_ ⊥ _ν, according as_[�][∞] _m_ =1 � ~~√~~ _qm dGm >_ 0 _or_ = 0 _._ 

_Proof._ Jensen’s inequality and Exercise A.4.7 imply 

**==> picture [205 x 30] intentionally omitted <==**

so the infinite product of the integrals is well defined and ≤ 1. Let 

**==> picture [79 x 25] intentionally omitted <==**

as above, and recall that _Xn_ → _X ν_ -a.s. If the infinite product is 0, then 

**==> picture [161 x 31] intentionally omitted <==**

Fatou’s lemma implies 

**==> picture [161 x 26] intentionally omitted <==**

so _X_ = 0 _ν_ -a.s., and Theorem 5.3.3 implies _µ_ ⊥ _ν_ . To prove the other direction, let _Yn_ = _Xn_[1] _[/]_[2][. Now] � _qm dGm_ = 1, so if we use _E_ to denote expected value with 

245 

_5.3 Examples_ 

respect to _ν_ , then _EYm_[2][=] _[ EX][m]_[=][ 1, so] 

**==> picture [349 x 34] intentionally omitted <==**

Now | _a_ − _b_ | = | _a_[1] _[/]_[2] − _b_[1] _[/]_[2] | · ( _a_[1] _[/]_[2] + _b_[1] _[/]_[2] ), so using Cauchy-Schwarz and the fact ( _a_ + _b_ )[2] ≤ 2 _a_[2] + 2 _b_[2] gives 

**==> picture [229 x 58] intentionally omitted <==**

From the last two equations, it follows that if the infinite product is _>_ 0, then _Xn_ converges to _X_ in _L_[1] ( _ν_ ), so _ν_ ( _X_ = 0) _<_ 1, (5.3.1) implies the probability is 0, and the desired result follows from Theorem 5.3.3. ■ 

**Bernoulli product measures.** For the next three exercises, suppose _Fn_ , _Gn_ are concentrated on {0 _,_ 1} and have _Fn_ (0) = 1 − _αn_ , _Gn_ (0) = 1 − _βn_ . 

**Exercise 5.3.9.** (i) Use Theorem 5.3.5 to find a necessary and sufficient condition for _µ << ν_ . (ii) Suppose that 0 _< ϵ_ ≤ _αn, βn_ ≤ 1 − _ϵ <_ 1. Show that in this case the condition is simply[�] ( _αn_ − _βn_ )[2] _<_ ∞. 

**Exercise 5.3.10.** Show that if[�] _αn <_ ∞ and[�] _βn_ = ∞ in the previous exercise then _µ_ ⊥ _ν_ . This shows that the condition[�] ( _αn_ − _βn_ )[2] _<_ ∞ is not sufficient for _µ << ν_ in general. 

**Exercise 5.3.11.** Suppose 0 _< αn, βn <_ 1. Show that[�] | _αn_ − _βn_ | _<_ ∞ is sufficient for _µ << ν_ in general. 

## **5.3.4** _**Branching Processes**_ 

Let _ξi[n]_[,] _[i, n]_[ ≥][1,][be][i.i.d.][nonnegative][integer-valued][random][variables.][Define][a] sequence _Zn_ , _n_ ≥ 0 by _Z_ 0 = 1 and 

**==> picture [270 x 34] intentionally omitted <==**

_Zn_ is called a **Galton-Watson process** . The idea behind the definitions is that _Zn_ is the number of individuals in the _n_ th generation, and each member of the _n_ th generation gives birth independently to an identically distributed number of children. _pk_ = _P_ ( _ξi[n]_[=] _[ k]_[) is called the] **[ offspring distribution]**[.] 

**Lemma 5.3.6.** _Let Fn_ = _σ_ ( _ξi[m]_[:] _[ i]_[≥][1] _[,]_[ 1][ ≤] _[m]_[ ≤] _[n]_[)] _[ and][ µ]_[ =] _[ Eξ] i[ m]_[∈][(0] _[,]_[ ∞][)] _[. Then] Zn/µ[n] is a martingale w.r.t. Fn._ 

246 

_Martingales_ 

_Proof._ Clearly, _Zn_ ∈ _Fn_ . 

**==> picture [171 x 31] intentionally omitted <==**

**==> picture [359 x 66] intentionally omitted <==**

by Theorem 5.1.7. Since each _ξj[n]_[+][1] is independent of _Fn_ , the last expression 

**==> picture [107 x 32] intentionally omitted <==**

Dividing both sides by _µ[n]_[+][1] now gives the desired result. 

**==> picture [8 x 8] intentionally omitted <==**

**Remark.** The reader should notice that in the proof of Lemma 5.3.6 we broke things down according to the value of _Zn_ to get rid of the random index. A simpler way of doing the last argument (that we will use in the future) is to use Exercise 5.1.1 to conclude that on { _Zn_ = _k_ } 

**==> picture [243 x 14] intentionally omitted <==**

_Zn/µ[n]_ is a nonnegative martingale, so Theorem 5.2.9 implies _Zn/µ[n]_ → a limit a.s. We begin by identifying cases when the limit is trivial. 

**Theorem 5.3.7.** _If µ <_ 1 _then Zn_ = 0 _for all n sufficiently large, so Zn/µ[n]_ → 0 _._ 

_Proof. E_ ( _Zn/µ[n]_ ) = _E_ ( _Z_ 0) = 1, so _E_ ( _Zn_ ) = _µ[n]_ . Now _Zn_ ≥ 1 on { _Zn >_ 0} so 

**==> picture [222 x 11] intentionally omitted <==**

exponentially fast if _µ <_ 1 _._ ■ 

The last answer should be intuitive. If each individual on the average gives birth to less than one child, the species will die out. The next result shows that after we exclude the trivial case in which each individual has exactly one child, the same result holds when _µ_ = 1 _._ 

**Theorem 5.3.8.** _If µ_ = 1 _and P_ ( _ξi[m]_[=][ 1)] _[ <]_[ 1] _[then][Z][n]_[=][ 0] _[for][all][n][sufficiently] large._ 

_Proof._ When _µ_ = 1, _Zn_ is itself a nonnegative martingale. Since _Zn_ is integer valued and by Theorem 5.2.9 converges to an a.s. finite limit _Z_ ∞, we must have _Zn_ = _Z_ ∞ for large _n_ . If _P_ ( _ξi[m]_[=][ 1)] _[ <]_[ 1][and] _[k][>]_[ 0,][then] _[P]_[(] _[Z][n]_[=] _[ k]_[for][all] _[n]_[ ≥] _N_ ) = 0 for any _N_ , so we must have _Z_ ∞ ≡ 0 _._ ■ 

_5.3 Examples_ 

247 

**==> picture [234 x 201] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>0.9<br>0.8<br>0.7<br>0.6<br>0.5<br>0.4<br>0.3<br>0.2<br>0.1<br>0<br>0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1<br>Figure 5.3. Generating function for Binomial(3,1/2).<br>**----- End of picture text -----**<br>


When _µ_ ≤ 1, the limit of _Zn/µ[n]_ is 0 because the branching process dies out. Our next step is to show that if _µ >_ 1, then _P_ ( _Zn >_ 0 for all _n_ ) _>_ 0 _._ For _s_ ∈ [0 _,_ 1], let _ϕ_ ( _s_ ) =[�] _k_ ≥0 _[p][k][s][k]_[where] _[p][k]_[=] _[ P]_[(] _[ξ] i[ m]_[=] _[ k]_[).] _[ϕ]_[is][the] **[generating][function]**[for] the offspring distribution _pk_ . See Figure 5.3 for an example. 

**Theorem 5.3.9.** _P_ ( _Zn_ = 0 _for some n_ ) = _ρ the unique fixed point of φ in_ [0 _,_ 1) _._ 

_Proof._ Differentiating and referring to Theorem A.5.2 for the justification gives for _s <_ 1 

**==> picture [146 x 72] intentionally omitted <==**

So _ϕ_ is increasing and convex, and lim _s_ ↑1 _ϕ_[′] ( _s_ ) =[�][∞] _k_ =1 _[kp][k]_[=] _[ µ]_[.] 

Our interest in _ϕ_ stems from the following facts. 

**==> picture [227 x 14] intentionally omitted <==**

_Proof of (a)._ If _Z_ 1 = _k_ , an event with probability _pk_ , then _Zm_ = 0 if and only if all _k_ families die out in the remaining _m_ − 1 units of time, an independent event with probability _θm[k]_ −1[. Summing over the disjoint possibilities for each] _[ k]_[ gives the] desired result. ■ 

(b) If _ϕ_[′] (1) = _µ >_ 1, there is a unique _ρ <_ 1 so that _ϕ_ ( _ρ_ ) = _ρ_ . 

_Proof of (b). ϕ_ (0) ≥ 0, _ϕ_ (1) = 1, and _ϕ_[′] (1) _>_ 1, so _ϕ_ (1 − _ϵ_ ) _<_ 1 − _ϵ_ for small _ϵ_ . The last two observations imply the existence of a fixed point. To see it is unique, observe that _µ >_ 1 implies _pk >_ 0 for some _k >_ 1, so _ϕ_[′′] ( _θ_ ) _>_ 0 for _θ >_ 0. Since 

_Martingales_ 

248 

**==> picture [217 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>0 0.05 0.1 0.15 0.2 0.25 0.3<br>**----- End of picture text -----**<br>


Figure 5.4. Iteration as in part (c) for the Binomial (3,1/2) generating function. 

_ϕ_ is strictly convex, it follows that if _ρ <_ 1 is a fixed point, then _ϕ_ ( _x_ ) _< x_ for _x_ ∈ ( _ρ,_ 1) _._ ■ 

(c) As _m_ ↑∞, _θm_ ↑ _ρ._ 

_Proof of (c). θ_ 0 = 0, _ϕ_ ( _ρ_ ) = _ρ_ , and _ϕ_ is increasing, so induction implies _θm_ is increasing and _θm_ ≤ _ρ_ . Let _θ_ ∞ = lim _θm_ . Taking limits in _θm_ = _ϕ_ ( _θm_ −1), we see _θ_ ∞ = _ϕ_ ( _θ_ ∞). Since _θ_ ∞ ≤ _ρ_ , it follows that _θ_ ∞ = _ρ._ ■ 

Combining (a)–(c) shows _P_ ( _Zn_ = 0 for some _n_ ) = lim _θn_ = _ρ <_ 1 and proves Theorem 5.3.9. ■ 

The last result shows that when _µ >_ 1, the limit of _Zn/µ[n]_ has a chance of being nonzero. The best result on this question is due to Kesten and Stigum: 

**Theorem 5.3.10.** _W_ = lim _Zn/µ[n] is not_ ≡ 0 _if and only if_[�] _pkk_ log _k <_ ∞ _._ 

For a proof, see Athreya and Ney (1972), pp. 24–29. In the next section, we will show that[�] _k_[2] _pk <_ ∞ is sufficient for a nontrivial limit. 

**Exercise 5.3.12.** Show that if _P_ (lim _Zn/µ[n]_ = 0) _<_ 1, then it is = _ρ_ , and hence 

**==> picture [194 x 12] intentionally omitted <==**

**Exercise 5.3.13.** Galton and Watson, who invented the process that bears their names, were interested in the survival of family names. Suppose each family has exactly three children but coin flips determine their sex. In the 1800s, only male children kept the family name, so following the male offspring leads to a branching process with _p_ 0 = 1 _/_ 8, _p_ 1 = 3 _/_ 8, _p_ 2 = 3 _/_ 8, _p_ 3 = 1 _/_ 8. Compute the probability _ρ_ that the family name will die out when _Z_ 0 = 1. 

_5.4 Doob’s Inequality, Convergence in L[p]_ 

249 

## **5.4 Doob’s Inequality, Convergence in** _**L[p]**_ 

We begin by proving a consequence of Theorem 5.2.6. 

**Theorem 5.4.1.** _If Xn is a submartingale and N is a stopping time with P_ ( _N_ ≤ _k_ ) = 1 _then_ 

**==> picture [95 x 10] intentionally omitted <==**

**Remark.** Let _Sn_ be a simple random walk with _S_ 0 = 1 and let _N_ = inf{ _n_ : _Sn_ = 0}. (See Example 5.2.3 for more details.) _ES_ 0 = 1 _>_ 0 = _ESN_ , so the first inequality need not hold for unbounded stopping times. In Section 5.7 we will give conditions that guarantee _EX_ 0 ≤ _EXN_ for unbounded _N._ 

_Proof._ Theorem 5.2.6 implies _XN_ ∧ _n_ is a submartingale, so it follows that 

**==> picture [155 x 10] intentionally omitted <==**

To prove the other inequality, let _Kn_ = 1{ _N<n_ } = 1{ _N_ ≤ _n_ −1}. _Kn_ is predictable, so Theorem 5.2.5 implies ( _K_ · _X_ ) _n_ = _Xn_ − _XN_ ∧ _n_ is a submartingale, and it follows that 

**==> picture [280 x 10] intentionally omitted <==**

**Exercise 5.4.1.** Show that if _j_ ≤ _k_ , then _E_ ( _Xj_ ; _N_ = _j_ ) ≤ _E_ ( _Xk_ ; _N_ = _j_ ) and sum over _j_ to get a second proof of _EXN_ ≤ _EXk_ . 

**Exercise 5.4.2.** Generalize the proof of Theorem 5.4.1 to show that if _Xn_ is a submartingale and _M_ ≤ _N_ are stopping times with _P_ ( _N_ ≤ _k_ ) = 1, then _EXM_ ≤ _EXN_ . 

**Exercise 5.4.3.** Use the stopping times from the Exercise 4.1.7 to strengthen the conclusion of the previous exercise to _E_ ( _XN_ | _FM_ ) ≥ _XM_ . 

We will see below that Theorem 5.4.1 is very useful. The first indication of this is: 

**Theorem 5.4.2. Doob’s inequality.** _Let Xm be a submartingale,_ 

**==> picture [71 x 19] intentionally omitted <==**

**==> picture [144 x 12] intentionally omitted <==**

**==> picture [116 x 13] intentionally omitted <==**

_Proof._ Let _N_ = inf{ _m_ : _Xm_ ≥ _λ_ or _m_ = _n_ }. Since _XN_ ≥ _λ_ on _A_ , 

**==> picture [128 x 10] intentionally omitted <==**

250 

_Martingales_ 

The second inequality follows from the fact that Theorem 5.4.1 implies _EXN_ ≤ _EXn_ , and we have _XN_ = _Xn_ on _A[c]_ . The second inequality is trivial, so the proof is complete. ■ 

**Example 5.4.1. Random walks.** If we let _Sn_ = _ξ_ 1 + · · · + _ξn_ where the _ξm_ are independent and have _Eξm_ = 0, _σm_[2][=] _[ Eξ]_[ 2] _m[<]_[ ∞][,][then][Theorem][5.2.3][implies] _Xn_ = _Sn_[2][is a submartingale. If we let] _[ λ]_[ =] _[ x]_[2][and apply Theorem][ 5.4.2][ to] _[ X][n]_[, we] get Kolmogorov’s maximal inequality, Theorem 2.5.2: 

**==> picture [159 x 27] intentionally omitted <==**

Using martingales, one can also prove a lower bound on the maximum that can be used instead of the central limit theorem in our proof of the necessity of the conditions in the three series theorem. (See Example 3.4.7.) 

**Exercise 5.4.4.** Suppose in addition to the conditions introduced above that | _ξm_ | ≤ _K_ and let _sn_[2][=][ �] _m_ ≤ _n[σ]_[ 2] _m_[. Exercise][ 5.2.6][ implies that] _[ S] n_[2][−] _[s] n_[2][is a martingale. Use] this and Theorem 5.4.1 to conclude 

**==> picture [188 x 27] intentionally omitted <==**

**Exercise 5.4.5.** Let _Xn_ be a martingale with _X_ 0 = 0 and _EXn_[2] _[<]_[ ∞][. Show that] 

**==> picture [182 x 27] intentionally omitted <==**

Hint: Use the fact that ( _Xn_ + _c_ )[2] is a submartingale and optimize over _c_ . 

Integrating the inequality in Theorem 5.4.2 gives: 

**Theorem 5.4.3.** _L[p]_ **maximum inequality** _. If Xn is a submartingale, then for_ 1 _< p <_ ∞ _,_ 

**==> picture [131 x 28] intentionally omitted <==**

_Consequently, if Yn is a martingale and Yn_[∗][=][ max][0][≤] _[m]_[≤] _[n]_[ |] _[Y][m]_[|] _[,]_ 

**==> picture [137 x 28] intentionally omitted <==**

_Proof._ The second inequality follows by applying the first to _Xn_ = | _Yn_ |. To prove the first we will, for reasons that will become clear in a moment, work with _X_ ¯ _n_ ∧ _M_ rather than _X_ ¯ _n_ . Since { ¯ _Xn_ ∧ _M_ ≥ _λ_ } is always { ¯ _Xn_ ≥ _λ_ } or ∅, this does not change the application of Theorem 5.4.2. Using Lemma 2.2.8, Theorem 5.4.2, 

251 

_5.4 Doob’s Inequality, Convergence in L[p]_ 

Fubini’s theorem, and a little calculus gives 

**==> picture [266 x 127] intentionally omitted <==**

If we let _q_ = _p/_ ( _p_ − 1) be the exponent conjugate to _p_ and apply H¨older’s inequality, Theorem 1.6.3, we see that the above 

**==> picture [149 x 13] intentionally omitted <==**

If we divide both sides of the last inequality by ( _E_ | _X_[¯] _n_ ∧ _M_ | _[p]_ )[1] _[/q]_ , we get 

**==> picture [165 x 28] intentionally omitted <==**

Letting _M_ →∞ and using the monotone convergence theorem gives the desired result. ■ 

**Example 5.4.2. Theorem 5.4.3 is false when p** = **1.** Again, the counterexample is provided by Example 5.2.3. Let _Sn_ be a simple random walk starting from _S_ 0 = 1, _N_ = inf{ _n_ : _Sn_ = 0}, and _Xn_ = _SN_ ∧ _n_ . Theorem 5.4.1 implies _EXn_ = _ESN_ ∧ _n_ = _ES_ 0 = 1 for all _n_ . Using hitting probabilities for simple random walk, (4.1.2) _a_ = −1, _b_ = _M_ − 1, we have 

**==> picture [111 x 23] intentionally omitted <==**

so _E_ (max _m Xm_ ) =[�][∞] _M_ =1 _[P]_[(max] _[m][ X][m]_[≥] _[M]_[)][ =][ �][∞] _M_ =1[1] _[/M]_[= ∞][. The monotone] convergence theorem implies that _E_ max _m_ ≤ _n Xm_ ↑∞ as _n_ ↑∞. 

The next result gives an extension of Theorem 5.4.2 to _p_ = 1 _._ Since this is not one of the most important results, the proof is left to the reader. 

**Theorem 5.4.4.** _Let Xn be a submartingale and_ log[+] _x_ = max(log _x,_ 0) _._ 

**==> picture [192 x 14] intentionally omitted <==**

**Remark.** The last result is almost the best possible condition for sup | _Xn_ | ∈ _L_[1] . Gundy has shown that if _Xn_ is a positive martingale that has _Xn_ +1 ≤ _CXn_ and _EX_ 0 log[+] _X_ 0 _<_ ∞, then _E_ (sup _Xn_ ) _<_ ∞ implies sup _E_ ( _Xn_ log[+] _Xn_ ) _<_ ∞. For a proof, see Neveu (1975), pp. 71–73. 

252 

_Martingales_ 

**Exercise 5.4.6.** Prove Theorem 5.4.4 by carrying out the following steps: (i) Imitate the proof of 5.4.2 but use the trivial bound _P_ ( _A_ ) ≤ 1 for _λ_ ≤ 1 to show 

**==> picture [188 x 25] intentionally omitted <==**

(ii) Use calculus to show _a_ log _b_ ≤ _a_ log _a_ + _b/e_ ≤ _a_ log[+] _a_ + _b/e_ . 

From Theorem 5.4.2, we get the following: 

**Theorem 5.4.5.** _**L[p]**_ **convergence theorem.** _If Xn is a martingale with_ sup _E_ | _Xn_ | _[p] <_ ∞ _where p >_ 1 _, then Xn_ → _X a.s. and in L[p] ._ 

_Proof._ ( _EXn_[+][)] _[p]_[≤][(] _[E]_[|] _[X][n]_[|][)] _[p]_[≤] _[E]_[|] _[X][n]_[|] _[p]_[, so it follows from the martingale conver-] gence theorem (5.2.8) that _Xn_ → _X_ a.s. The second conclusion in Theorem 5.4.3 implies 

**==> picture [177 x 28] intentionally omitted <==**

Letting _n_ →∞ and using the monotone convergence theorem implies sup | _Xn_ | ∈ _L[p]_ . Since | _Xn_ − _X_ | _[p]_ ≤ (2 sup | _Xn_ |) _[p]_ , it follows from the dominated convergence theorem that _E_ | _Xn_ − _X_ | _[p]_ → 0 _._ ■ 

The most important special case of the results in this section occurs when _p_ = 2. To treat this case, the next two results are useful. 

**Theorem 5.4.6. Orthogonality of martingale increments.** _Let Xn be a martingale with EXn_[2] _[<]_[ ∞] _[for all][ n][. If][ m]_[ ≤] _[n][ and][ Y]_[∈] _[F][m][ has][ EY]_[ 2] _[<]_[ ∞] _[, then]_ 

**==> picture [93 x 10] intentionally omitted <==**

_Proof._ The Cauchy-Schwarz inequality implies _E_ |( _Xn_ − _Xm_ ) _Y_ | _<_ ∞. Using (5.1.5), Theorem 5.1.7, and the definition of a martingale, 

_E_ (( _Xn_ − _Xm_ ) _Y_ ) = _E_ [ _E_ (( _Xn_ − _Xm_ ) _Y_ | _Fm_ )] = _E_ [ _YE_ (( _Xn_ − _Xm_ )| _Fm_ )] = 0 ■ 

**Theorem 5.4.7. Conditional variance formula.** _If Xn is a martingale with EXn_[2] _[<]_ ∞ _for all n,_ 

**==> picture [179 x 14] intentionally omitted <==**

**Remark.** This is the conditional analogue of _E_ ( _X_ − _EX_ )[2] = _EX_[2] − ( _EX_ )[2] and is proved in exactly the same way. 

253 

_5.4 Doob’s Inequality, Convergence in L[p]_ 

_Proof._ Using the linearity of conditional expectation and then Theorem 5.1.7, we have 

**==> picture [326 x 53] intentionally omitted <==**

which gives the desired result. 

**Exercise 5.4.7.** Let _Xn_ and _Yn_ be martingales with _EXn_[2] _[<]_[ ∞][and] _[ EY]_[ 2] _n[<]_[ ∞] _[.]_ 

**==> picture [234 x 32] intentionally omitted <==**

The next two results generalize Theorems 2.5.3 and 2.5.7. Let _Xn_ , _n_ ≥ 0, be a martingale and let _ξn_ = _Xn_ − _Xn_ −1 for _n_ ≥ 1 _._ 

**==> picture [322 x 13] intentionally omitted <==**

**Exercise 5.4.9.** If _bm_ ↑∞ and[�][∞] _m_ =1 _[Eξ]_[ 2] _m[/b] m_[2] _[<]_[ ∞][, then] _[ X][n][/b][n]_[→][0 a.s.] In particular, if _Eξn_[2][≤] _[K][<]_[ ∞][and][ �][∞] _m_ =1 _[b] m_[−][2] _[<]_[ ∞][, then] _[ X][n][/b][n]_[→][0 a.s.] 

**Example 5.4.3. Branching processes.** We continue the study begun at the end of the last section. Using the notation introduced there, we suppose _µ_ = _E_ ( _ξi[m]_[)] _[ >]_[ 1] and var ( _ξi[m]_[)][ =] _[ σ]_[ 2] _[<]_[ ∞][.][Let] _[X][n]_[=] _[ Z][n][/µ][n]_[.][Taking] _[m]_[ =] _[ n]_[ −][1][in][Theorem][5.4.7] and rearranging, we have 

**==> picture [208 x 14] intentionally omitted <==**

To compute the second term, we observe 

**==> picture [263 x 32] intentionally omitted <==**

It follows from Exercise 5.1.1 that on { _Zn_ −1 = _k_ } _,_ 

**==> picture [323 x 33] intentionally omitted <==**

Combining the last three equations gives 

**==> picture [250 x 14] intentionally omitted <==**

since _E_ ( _Zn_ −1 _/µ[n]_[−][1] ) = _EZ_ 0 = 1. Now _EX_ 0[2][=][ 1,][so] _[EX]_ 1[2][=][ 1][ +] _[ σ]_[ 2] _[/µ]_[2][,][and] induction gives 

**==> picture [104 x 33] intentionally omitted <==**

254 

_Martingales_ 

This shows sup _EXn_[2] _[<]_[ ∞][, so] _[ X][n]_[→] _[X]_[in] _[ L]_[2][, and hence] _[ EX][n]_[→] _[EX]_[.] _[ EX][n]_[=][ 1] for all _n_ , so _EX_ = 1 and _X_ is not ≡ 0 _._ It follows from Exercise 5.3.12 that { _X >_ 0} = { _Zn >_ 0 for all n }. 

## **5.4.1** _**Square Integrable Martingales***_ 

For the rest of this section, we will suppose 

_Xn_ is a martingale with _X_ 0 = 0 and _EXn_[2] _[<]_[ ∞][for all] _[ n]_ 

Theorem 5.2.3 implies _Xn_[2][is a submartingale. It follows from Doob’s decomposition] Theorem 5.2.10 that we can write _Xn_[2][=] _[ M][n]_[ +] _[ A][n]_[, where] _[ M][n]_[is a martingale, and] from formulas in Theorems 5.2.10 and 5.4.7 that 

**==> picture [282 x 32] intentionally omitted <==**

_An_ is called the **increasing process** associated with _Xn_ . _An_ can be thought of as a path by path measurement of the variance at time _n_ , and _A_ ∞ = lim _An_ as the total variance in the path. Theorems 5.4.9 and 5.4.10 describe the behavior of the martingale on { _An <_ ∞} and { _An_ = ∞}, respectively. The key to the proof of the first result is the following: 

**==> picture [191 x 14] intentionally omitted <==**

_Proof._ Applying the _L_[2] maximum inequality (Theorem 5.4.3) to _Xn_ gives 

**==> picture [161 x 27] intentionally omitted <==**

since _EXn_[2][=] _[ EM][n]_[ +] _[ EA][n]_[and] _[EM][n]_[=] _[ EM]_[0][=] _[ EX]_ 0[2][=][ 0.][Using][the][monotone] convergence theorem now gives the desired result. ■ 

**Theorem 5.4.9.** lim _n_ →∞ _Xn exists and is finite a.s. on_ { _A_ ∞ _<_ ∞} _._ 

_Proof._ Let _a >_ 0. Since _An_ +1 ∈ _Fn_ , _N_ = inf{ _n_ : _An_ +1 _> a_[2] } is a stopping time. Applying Theorem 5.4.8 to _XN_ ∧ _n_ and noticing _AN_ ∧ _n_ ≤ _a_[2] gives 

**==> picture [109 x 27] intentionally omitted <==**

so the _L_[2] convergence theorem, 5.4.5, implies that lim _XN_ ∧ _n_ exists and is finite a.s. Since _a_ is arbitrary, the desired result follows. ■ 

The next result is a variation on the theme of Exercise 5.4.9. 

∞ **Theorem 5.4.10.** _Let f_ ≥ 1 _be increasing with_ �0 _[f]_[ (] _[t]_[)][−][2] _[ dt][<]_[ ∞] _[.][Then] Xn/f_ ( _An_ ) → 0 _a.s. on_ { _A_ ∞ = ∞} _._ 

255 

_5.4 Doob’s Inequality, Convergence in L[p]_ 

_Proof. Hm_ = _f_ ( _Am_ )[−][1] is bounded and predictable, so Theorem 5.2.5 implies 

**==> picture [228 x 31] intentionally omitted <==**

If _Bn_ is the increasing process associated with _Yn_ , then 

**==> picture [235 x 49] intentionally omitted <==**

since _f_ ( _An_ +1) ∈ _Fn_ . Our hypotheses on _f_ imply that 

**==> picture [210 x 32] intentionally omitted <==**

so it follows from Theorem 5.4.9 that _Yn_ → _Y_ ∞, and the desired conclusion follows from Kronecker’s lemma, Theorem 2.5.5. ■ 

**Example 5.4.4.** Let _ϵ >_ 0 and _f_ ( _t_ ) = ( _t_ log[1][+] _[ϵ] t_ )[1] _[/]_[2] ∨ 1. Then _f_ satisfies the hypotheses of Theorem 5.4.10. Let _ξ_ 1 _, ξ_ 2 _, . . ._ be independent with _Eξm_ = 0 and _Eξm_[2][=] _[ σ] m_[ 2][. In this case,] _[ X][n]_[=] _[ ξ]_[1][ + · · · +] _[ ξ][n]_[ is a square integrable martingale with] _An_ = _σ_ 1[2][+ · · · +] _[ σ]_[ 2] _n_[, so if][ �][∞] _i_ =1 _[σ]_[ 2] _i_[= ∞][, Theorem][ 5.4.10][ implies] _[ X][n][/f]_[ (] _[A][n]_[)][ →][0,] generalizing Theorem 2.5.7. 

From Theorem 5.4.10 we get a result due to Dubins and Freedman (1965) that extends our two previous versions in Theorems 2.3.6 and 5.3.2. 

**Theorem 5.4.11. Second Borel-Cantelli Lemma, III.** _Suppose Bn is adapted to Fn and let pn_ = _P_ ( _Bn_ | _Fn_ −1) _. Then_ 

**==> picture [238 x 34] intentionally omitted <==**

_Proof._ Define a martingale by _X_ 0 = 0 and _Xn_ − _Xn_ −1 = 1 _Bn_ − _P_ ( _Bn_ | _Fn_ −1) for _n_ ≥ 1 so that we have 

**==> picture [199 x 34] intentionally omitted <==**

The increasing process associated with _Xn_ has 

**==> picture [240 x 35] intentionally omitted <==**

256 

_Martingales_ 

On { _A_ ∞ _<_ ∞}, _Xn_ → a finite limit by Theorem 5.4.9, so on { _A_ ∞ _<_ ∞} ∩ {[�] _m[p][m]_[= ∞}] 

**==> picture [86 x 34] intentionally omitted <==**

{ _A_ ∞ = ∞} = {[�] _m[p][m]_[(1][ −] _[p][m]_[)][ = ∞} ⊂{][�] _m[p][m]_[= ∞}][,][so][on][{] _[A]_[∞][= ∞}][the] desired conclusion follows from Theorem 5.4.10 with _f_ ( _t_ ) = _t_ ∨ 1. ■ 

**Remark.** The trivial example _Bn_ = _�_ for all _n_ shows we may have _A_ ∞ _<_ ∞ and � _pm_ = ∞ a.s. 

**Example 5.4.5. Bernard Friedman’s urn.** Consider a variant of Polya’s urn (see Section 5.3) in which we add _a_ balls of the color drawn and _b_ balls of the opposite color where _a_ ≥ 0 and _b >_ 0. We will show that if we start with _g_ green balls and _r_ red balls, where _g, r >_ 0, then the fraction of green balls _gn_ → 1 _/_ 2. Let _Gn_ and _Rn_ be the number of green and red balls after the _n_ th draw is completed. Let _Bn_ be the event that the _n_ th ball drawn is green, and let _Dn_ be the number of green balls _n_ draws. It follows from Theorem 5.4.11 that 

**==> picture [288 x 34] intentionally omitted <==**

which always holds since _gm_ ≥ _g/_ ( _g_ + _r_ + ( _a_ + _b_ ) _m_ ). At this point, the argument breaks into three cases. 

_Case 1. a_ = _b_ = _c_ . In this case, the result is trivial since we always add _c_ balls of each color. 

_Case 2. a > b_ . We begin with the observation 

**==> picture [285 x 27] intentionally omitted <==**

If limsup _n_ →∞ _gn_ ≤ _x_ then ( _⋆_ ) implies limsup _n_ →∞ _Dn/n_ ≤ _x_ and (since _a > b_ ) 

**==> picture [208 x 25] intentionally omitted <==**

The right-hand side is a linear function with slope _<_ 1 and fixed point at 1 _/_ 2, so starting with the trivial upper bound _x_ = 1 and iterating, we conclude that lim sup _gn_ ≤ 1 _/_ 2. Interchanging the roles of red and green shows lim inf _n_ →∞ _gn_ ≥ 1 _/_ 2, and the result follows. 

_Case 3. a < b_ . The result is easier to believe in this case, since we are adding more balls of the type not drawn, but is a little harder to prove. The trouble is that when _b > a_ and _Dn_ ≤ _xn_ , the right-hand side of (∗) is maximized by taking _Dn_ = 0, so 

257 

_5.4 Doob’s Inequality, Convergence in L[p]_ 

we need to also use the fact that if _rn_ is fraction of red balls, then 

**==> picture [209 x 26] intentionally omitted <==**

Combining this with the formula for _gn_ +1, it follows that if lim sup _n_ →∞ _gn_ ≤ _x_ and lim sup _n_ →∞ _rn_ ≤ _y_ , then 

**==> picture [199 x 58] intentionally omitted <==**

Starting with the trivial bounds _x_ = 1, _y_ = 1 and iterating (observe that the two upper bounds are always the same), we conclude as in Case 2 that both limsups are ≤ 1 _/_ 2 _._ ■ 

**Remark.** B. Friedman (1949) considered a number of different urn models. The result above is due to Freedman (1965), who proved the result by different methods. The proof above is due to Ornstein and comes from a remark in Freedman’s paper. 

Theorem 5.4.8 came from using Theorem 5.4.3. If we use Theorem 5.4.2 instead, we get a slightly better result. 

**==> picture [189 x 14] intentionally omitted <==**

_Proof._ As in the proof of Theorem 5.4.9 we let _a >_ 0 and let _N_ = inf{ _n_ : _An_ +1 _> a_[2] } _._ This time, however, our starting point is 

**==> picture [260 x 27] intentionally omitted <==**

_P_ ( _N <_ ∞) = _P_ ( _A_ ∞ _> a_[2] ). To bound the second term, we apply Theorem 5.4.2 to _X_[2] _N_ ∧ _m_[with] _[ λ]_[ =] _[ a]_[2][ to get] 

**==> picture [311 x 27] intentionally omitted <==**

Letting _n_ →∞ in the last inequality, substituting the result in the first one, and integrating gives 

**==> picture [346 x 27] intentionally omitted <==**

258 

_Martingales_ 

Since _P_ ( _A_ ∞ _> a_[2] ) = _P_ ( _A_[1] ∞ _[/]_[2] _[> a]_[), the first integral is] _[ EA]_[1] ∞ _[/]_[2][. For the second, we] use Lemma 2.2.8 (in the first and fourth steps), Fubini’s theorem, and calculus to get 

**==> picture [327 x 62] intentionally omitted <==**

which completes the proof. 

**==> picture [8 x 7] intentionally omitted <==**

**Exercise 5.4.10.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. with _Eξi_ = 0 and _Eξi_[2] _[<]_[ ∞][.][Let] _[S][n]_[=] _ξ_ 1 + · · · + _ξn_ . Theorem 5.4.1 implies that for any stopping time _N_ , _ESN_ ∧ _n_ = 0. Use Theorem 5.4.12 to conclude that if _EN_[1] _[/]_[2] _<_ ∞ then _ESN_ = 0. 

**Remark.** Let _ξi_ in Exercise 5.4.10 take the values ±1 with equal probability, and let _T_ = inf{ _n_ : _Sn_ = −1}. Since _ST_ = −1 does not have mean 0, it follows that _ET_[1] _[/]_[2] = ∞. If we recall from (4.3.2) that _P_ ( _T > t_ ) ∼ _Ct_[−][1] _[/]_[2] , we see that the result in Exercise 5.4.10 is almost the best possible. 

## **5.5 Uniform Integrability, Convergence in** _**L**_ **[1]** 

In this section, we will give necessary and sufficient conditions for a martingale to converge in _L_[1] . The key to this is the following definition. A collection of random variables _Xi_ , _i_ ∈ _I_ , is said to be **uniformly integrable** if 

**==> picture [161 x 28] intentionally omitted <==**

If we pick _M_ large enough so that the sup _<_ 1, it follows that 

**==> picture [114 x 18] intentionally omitted <==**

This remark will be useful several times below. 

A trivial example of a uniformly integrable family is a collection of random variables that are dominated by an integrable random variable, that is, | _Xi_ | ≤ _Y_ where _EY <_ ∞. Our first result gives an interesting example that shows that uniformly integrable families can be very large. 

**Theorem 5.5.1.** _Given a probability space_ ( _�, Fo, P_ ) _and an X_ ∈ _L_[1] _, then_ { _E_ ( _X_ | _F_ ) : _F is a σ -field_ ⊂ _Fo_ } _is uniformly integrable._ 

_Proof._ If _An_ is a sequence of sets with _P_ ( _An_ ) → 0, then the dominated convergence theorem implies _E_ (| _X_ |; _An_ ) → 0. From the last result, it follows that if _ϵ >_ 0, we can pick _δ >_ 0 so that if _P_ ( _A_ ) ≤ _δ_ then _E_ (| _X_ |; _A_ ) ≤ _ϵ_ . (If not, there are sets _An_ with _P_ ( _An_ ) ≤ 1 _/n_ and _E_ (| _X_ |; _An_ ) _> ϵ_ , a contradiction.) 

_5.5 Uniform Integrability, Convergence in L_[1] 

259 

Pick _M_ large enough so that _E_ | _X_ | _/M_ ≤ _δ_ . Jensen’s inequality and the definition of conditional expectation imply 

**==> picture [290 x 30] intentionally omitted <==**

since { _E_ (| _X_ || _F_ ) _> M_ } ∈ _F_ . Using Chebyshev’s inequality and recalling the definition of _M_ , we have 

**==> picture [248 x 11] intentionally omitted <==**

So, by the choice of _δ_ , we have 

**==> picture [203 x 10] intentionally omitted <==**

Since _ϵ_ was arbitrary, the collection is uniformly integrable. ■ 

A common way to check uniform integrability is to use: 

**Exercise 5.5.1.** Let _ϕ_ ≥ 0 be any function with _ϕ_ ( _x_ ) _/x_ →∞ as _x_ →∞, for example, _ϕ_ ( _x_ ) = _x[p]_ with _p >_ 1 or _ϕ_ ( _x_ ) = _x_ log[+] _x_ . If _Eϕ_ (| _Xi_ |) ≤ _C_ for all _i_ ∈ _I_ , then { _Xi_ : _i_ ∈ _I_ } is uniformly integrable. 

The relevance of uniform integrability to convergence in _L_[1] is explained by: 

**Theorem 5.5.2.** _If Xn_ → _X in probability, then the following are equivalent: (i)_ { _Xn_ : _n_ ≥ 0} _is uniformly integrable._ 

_(ii) Xn_ → _X in L_[1] _. (iii) E_ | _Xn_ | → _E_ | _X_ | _<_ ∞ _._ 

_Proof. (i) implies (ii)._ Let 

**==> picture [130 x 47] intentionally omitted <==**

The triangle inequality implies 

| _Xn_ − _X_ | ≤| _Xn_ − _ϕM_ ( _Xn_ )| + | _ϕM_ ( _Xn_ ) − _ϕM_ ( _X_ )| + | _ϕM_ ( _X_ ) − _X_ | Since | _ϕM_ ( _Y_ ) − _Y_ )| = (| _Y_ | − _M_ )[+] ≤| _Y_ |1(| _Y_ | _>M_ ), taking expected value gives 

_E_ | _Xn_ − _X_ | ≤ _E_ | _ϕM_ ( _Xn_ ) − _ϕM_ ( _X_ )| + _E_ (| _Xn_ |; | _Xn_ | _> M_ ) + _E_ (| _X_ |; | _X_ | _> M_ ) 

Theorem 2.3.4 implies that _ϕM_ ( _Xn_ ) → _ϕM_ ( _X_ ) in probability, so the first term → 0 by the bounded convergence theorem. (See Exercise 2.3.7.) If _ϵ >_ 0 and _M_ is large, uniform integrability implies that the second term ≤ _ϵ_ . To bound the third term, we observe that uniform integrability implies sup _E_ | _Xn_ | _<_ ∞, so Fatou’s lemma (in the form given in Exercise 2.3.6) implies _E_ | _X_ | _<_ ∞, and by making 

260 

_Martingales_ 

_M_ larger we can make the third term ≤ _ϵ_ . Combining the last three facts shows lim sup _E_ | _Xn_ − _X_ | ≤ 2 _ϵ_ . Since _ϵ_ is arbitrary, this proves (ii). 

_(ii) implies (iii)._ Jensen’s inequality implies 

**==> picture [236 x 11] intentionally omitted <==**

_(iii) implies (i)._ Let 

**==> picture [163 x 47] intentionally omitted <==**

The dominated convergence theorem implies that if _M_ is large, _E_ | _X_ | − _EψM_ (| _X_ |) ≤ _ϵ/_ 2. As in the first part of the proof, the bounded convergence theorem implies _EψM_ (| _Xn_ |) → _EψM_ (| _X_ |), so using (iii) we get that if _n_ ≥ _n_ 0 

**==> picture [232 x 30] intentionally omitted <==**

By choosing _M_ larger, we can make _E_ (| _Xn_ |; | _Xn_ | _> M_ ) ≤ _ϵ_ for 0 ≤ _n < n_ 0, so _Xn_ is uniformly integrable. ■ 

We are now ready to state the main theorems of this section. We have already done all the work, so the proofs are short. 

**Theorem 5.5.3.** _For a submartingale, the following are equivalent:_ 

_(i) It is uniformly integrable._ 

_(ii) It converges a.s. and in L_[1] _._ 

_(iii) It converges in L_[1] _._ 

_Proof. (i) implies (ii)._ Uniform integrability implies sup _E_ | _Xn_ | _<_ ∞ so the martingale convergence theorem implies _Xn_ → _X_ a.s., and Theorem 5.5.2 implies _Xn_ → _X_ in _L_[1] . _(ii) implies (iii)._ Trivial. _(iii) implies (i). Xn_ → _X_ in _L_[1] implies _Xn_ → _X_ in probability, (see Lemma 2.2.2) so this follows from Theorem 5.5.2. ■ 

Before proving the analogue of Theorem 5.5.3 for martingales, we will isolate two parts of the argument that will be useful later. 

**Lemma 5.5.4.** _If integrable random variables Xn_ → _X in L_[1] _then_ 

**==> picture [98 x 10] intentionally omitted <==**

_Proof._ | _EXm_ 1 _A_ − _EX_ 1 _A_ | ≤ _E_ | _Xm_ 1 _A_ − _X_ 1 _A_ | ≤ _E_ | _Xm_ − _X_ | → 0. ■ 

**Lemma 5.5.5.** _If a martingale Xn_ → _X in L_[1] _, then Xn_ = _E_ ( _X_ | _Fn_ ) _._ 

_5.5 Uniform Integrability, Convergence in L_[1] 

261 

_Proof._ The martingale property implies that if _m > n_ , _E_ ( _Xm_ | _Fn_ ) = _Xn_ , so if _A_ ∈ _Fn_ , _E_ ( _Xn_ ; _A_ ) = _E_ ( _Xm_ ; _A_ ). Lemma 5.5.4 implies _E_ ( _Xm_ ; _A_ ) → _E_ ( _X_ ; _A_ ), so we have _E_ ( _Xn_ ; _A_ ) = _E_ ( _X_ ; _A_ ) for all _A_ ∈ _Fn_ . Recalling the definition of conditional expectation, it follows that _Xn_ = _E_ ( _X_ | _Fn_ ). ■ 

**Theorem 5.5.6.** _For a martingale, the following are equivalent:_ 

_(i) It is uniformly integrable._ 

_(ii) It converges a.s. and in L_[1] _._ 

_(iii) It converges in L_[1] _._ 

_(iv) There is an integrable random variable X so that Xn_ = _E_ ( _X_ | _Fn_ ) _._ 

_Proof. (i) implies (ii)._ Since martingales are also submartingales, this follows from Theorem 5.5.3. _(ii) implies (iii)._ Trivial. _(iii) implies (iv)._ Follows from Lemma 5.5.5. _(iv) implies (i)._ This follows from Theorem 5.5.1. ■ 

The next result is related to Lemma 5.5.5, but goes in the other direction. 

**Theorem 5.5.7.** _Suppose Fn_ ↑ _F_ ∞ _, i.e., Fn is an increasing sequence of σ -fields and F_ ∞ = _σ_ (∪ _nFn_ ) _. As n_ →∞ _,_ 

**==> picture [174 x 13] intentionally omitted <==**

_Proof._ The first step is to note that if _m > n_ then Theorem 5.1.6 implies 

**==> picture [129 x 10] intentionally omitted <==**

so _Yn_ = _E_ ( _X_ | _Fn_ ) is a martingale. Theorem 5.5.1 implies that _Yn_ is uniformly integrable, so Theorem 5.5.6 implies that _Yn_ converges a.s. and in _L_[1] to a limit _Y_ ∞. The definition of _Yn_ and Lemma 5.5.5 imply _E_ ( _X_ | _Fn_ ) = _Yn_ = _E_ ( _Y_ ∞| _Fn_ ), and hence 

**==> picture [176 x 26] intentionally omitted <==**

Since _X_ and _Y_ ∞ are integrable, and ∪ _nFn_ is a _π_ -system, the _π_ − _λ_ theorem implies that the last result holds for all _A_ ∈ _F_ ∞. Since _Y_ ∞ ∈ _F_ ∞, it follows that _Y_ ∞ = _E_ ( _X_ | _F_ ∞) _._ ■ 

**Exercise 5.5.2.** Let _Z_ 1 _, Z_ 2 _, . . ._ be i.i.d. with _E_ | _Zi_ | _<_ ∞, let _θ_ be an independent r.v. with finite mean, and let _Yi_ = _Zi_ + _θ_ . If _Zi_ is normal(0,1), then in statistical terms we have a sample from a normal population with variance 1 and unknown mean. The distribution of _θ_ is called the **prior distribution** , and _P_ ( _θ_ ∈·| _Y_ 1 _, . . . , Yn_ ) is called the **posterior distribution** after _n_ observations. Show that _E_ ( _θ_ | _Y_ 1 _, . . . , Yn_ ) → _θ_ a.s. 

In the next two exercises, _�_ = [0 _,_ 1), _Ik,n_ = [ _k_ 2[−] _[n] ,_ ( _k_ + 1)2[−] _[n]_ ), and _Fn_ = _σ_ ( _Ik,n_ : 0 ≤ _k <_ 2 _[n]_ ) _._ 

262 

_Martingales_ 

**Exercise 5.5.3.** _f_ is said to be **Lipschitz continuous** if | _f_ ( _t_ ) − _f_ ( _s_ )| ≤ _K_ | _t_ − _s_ | for 0 ≤ _s, t <_ 1. Show that _Xn_ = ( _f_ (( _k_ + 1)2[−] _[n]_ ) − _f_ ( _k_ 2[−] _[n]_ )) _/_ 2[−] _[n]_ on _Ik,n_ defines a martingale, _Xn_ → _X_ ∞ a.s. and in _L_[1] , and 

**==> picture [135 x 28] intentionally omitted <==**

**Exercise 5.5.4.** Suppose _f_ is integrable on [0,1). _E_ ( _f_ | _Fn_ ) is a step function and → _f_ in _L_[1] . From this it follows immediately that if _ϵ >_ 0, there is a step function _g_ on [0,1] with � | _f_ − _g_ | _dx < ϵ_ . This approximation is much simpler than the bare-hands approach we used in Exercise 1.4.3, but of course we are using a lot of machinery. 

An immediate consequence of Theorem 5.5.7 is: 

**Theorem 5.5.8. L´evy’s 0-1 law.** _If Fn_ ↑ _F_ ∞ _and A_ ∈ _F_ ∞ _, then E_ (1 _A_ | _Fn_ ) → 1 _A a.s._ 

To steal a line from Chung: _“The reader is urged to ponder over the meaning of this result and judge for himself whether it is obvious or incredible.”_ We will now argue for the two points of view. 

_“It is obvious.”_ 1 _A_ ∈ _F_ ∞, and _Fn_ ↑ _F_ ∞, so our best guess of 1 _A_ given the information in _Fn_ should approach 1 _A_ (the best guess given _F_ ∞) _._ 

_“It is incredible.”_ Let _X_ 1 _, X_ 2 _, . . ._ be independent and suppose _A_ ∈ _T_ , the tail _σ_ -field. For each _n_ , _A_ is independent of _Fn_ , so _E_ (1 _A_ | _Fn_ ) = _P_ ( _A_ ). As _n_ →∞, the left-hand side converges to 1 _A_ a.s., so _P_ ( _A_ ) = 1 _A_ a.s., and it follows that _P_ ( _A_ ) ∈{0 _,_ 1}, that is, we have proved Kolmogorov’s 0-1 law. 

The last argument may not show that Theorem 5.5.8 is “too unusual or improbable to be possible,” but this and other applications of Theorem 5.5.8 below show that it is a very useful result. 

**Exercise 5.5.5.** Let _Xn_ be r.v.’s taking values in [0 _,_ ∞). Let _D_ = { _Xn_ = 0 for some _n_ ≥ 1} and assume 

**==> picture [217 x 11] intentionally omitted <==**

Use Theorem 5.5.8 to conclude that _P_ ( _D_ ∪{lim _n Xn_ = ∞}) = 1. 

**Exercise 5.5.6.** Let _Zn_ be a branching process with offspring distribution _pk_ (see the end of Section 5.3 for definitions). Use the last result to show that if _p_ 0 _>_ 0, then _P_ (lim _n Zn_ = 0 or ∞) = 1. 

_5.5 Uniform Integrability, Convergence in L_[1] 

263 

**Exercise 5.5.7.** Let _Xn_ ∈ [0 _,_ 1] be adapted to _Fn_ . Let _α_ , _β >_ 0 with _α_ + _β_ = 1 and suppose 

**==> picture [294 x 10] intentionally omitted <==**

Show _P_ (lim _n Xn_ = 0 or 1) = 1 and if _X_ 0 = _θ_ then _P_ (lim _n Xn_ = 1) = _θ._ 

A more technical consequence of Theorem 5.5.7 is: 

**Theorem 5.5.9. Dominated convergence theorem for conditional expectations.** _Suppose Yn_ → _Y a.s. and_ | _Yn_ | ≤ _Z for all n where EZ <_ ∞ _. If Fn_ ↑ _F_ ∞ _then_ 

**==> picture [130 x 11] intentionally omitted <==**

_Proof._ Let _WN_ = sup{| _Yn_ − _Ym_ | : _n, m_ ≥ _N_ }. _WN_ ≤ 2 _Z_ , so _EWN <_ ∞. Using monotonicity (5.1.2) and applying Theorem 5.5.7 to _WN_ gives 

**==> picture [254 x 18] intentionally omitted <==**

The last result is true for all _N_ and _WN_ ↓ 0 as _N_ ↑∞, so (5.1.3) implies _E_ ( _WN_ | _F_ ∞) ↓ 0, and Jensen’s inequality gives us 

**==> picture [285 x 10] intentionally omitted <==**

Theorem 5.5.7 implies _E_ ( _Y_ | _Fn_ ) → _E_ ( _Y_ | _F_ ∞) a.s. The desired result follows from the last two conclusions and the triangle inequality. ■ 

**Exercise 5.5.8.** Show that if _Fn_ ↑ _F_ ∞ and _Yn_ → _Y_ in _L_[1] , then _E_ ( _Yn_ | _Fn_ ) → _E_ ( _Y_ | _F_ ∞) in _L_[1] _._ 

**Example 5.5.1.** Suppose _X_ 1 _, X_ 2 _, . . ._ are uniformly integrable and → _X_ a.s. Theorem 5.5.2 implies _Xn_ → _X_ in _L_[1] , and combining this with Exercise 5.5.8 shows _E_ ( _Xn_ | _F_ ) → _E_ ( _X_ | _F_ ) in _L_[1] . We will now show that _E_ ( _Xn_ | _F_ ) need not converge a.s. Let _Y_ 1 _, Y_ 2 _, . . ._ and _Z_ 1 _, Z_ 2 _, . . ._ be independent r.v.’s with 

**==> picture [202 x 30] intentionally omitted <==**

Let _Xn_ = _YnZn_ . _P_ ( _Xn >_ 0) = 1 _/n_[2] so the Borel-Cantelli lemma implies _Xn_ → 0 a.s. _E_ ( _Xn_ ; | _Xn_ | ≥ 1) = _n/n_[2] , so _Xn_ is uniformly integrable. Let _F_ = _σ_ ( _Y_ 1 _, Y_ 2 _, . . ._ ). 

**==> picture [178 x 10] intentionally omitted <==**

Since _Yn_ → 0 in _L_[1] but not a.s., the same is true for _E_ ( _Xn_ | _F_ ) _._ 

264 

_Martingales_ 

## **5.6 Backwards Martingales** 

A **backwards martingale** (some authors call them reversed) is a martingale indexed by the negative integers, that is, _Xn_ , _n_ ≤ 0, adapted to an increasing sequence of _σ_ -fields _Fn_ with 

**==> picture [147 x 11] intentionally omitted <==**

Because the _σ_ -fields decrease as _n_ ↓−∞, the convergence theory for backwards martingales is particularly simple. 

**==> picture [262 x 12] intentionally omitted <==**

_Proof._ Let _Un_ be the number of upcrossings of [ _a, b_ ] by _X_ − _n, . . . , X_ 0. The upcrossing inequality, Theorem 5.2.7, implies ( _b_ − _a_ ) _EUn_ ≤ _E_ ( _X_ 0 − _a_ )[+] . Letting _n_ →∞ and using the monotone convergence theorem, we have _EU_ ∞ _<_ ∞, so by the remark after the proof of Theorem 5.2.8, the limit exists a.s. The martingale property implies _Xn_ = _E_ ( _X_ 0| _Fn_ ), so Theorem 5.5.1 implies _Xn_ is uniformly integrable and Theorem 5.5.2 tells us that the convergence occurs in _L_[1] _._ ■ 

**Exercise 5.6.1.** Show that if _X_ 0 ∈ _L[p]_ the convergence occurs in _L[p] ._ 

5.6.1. 

**Theorem 5.6.2.** _If X_ −∞ = lim _n_ →−∞ _Xn and F_ −∞ = ∩ _nFn, then X_ −∞ = _E_ ( _X_ 0| _F_ −∞) _._ 

**==> picture [324 x 11] intentionally omitted <==**

**==> picture [100 x 26] intentionally omitted <==**

Theorem 5.6.1 and Lemma 5.5.4 imply _E_ ( _Xn_ ; _A_ ) → _E_ ( _X_ −∞; _A_ ), so 

**==> picture [110 x 26] intentionally omitted <==**

for all _A_ ∈ _F_ −∞, proving the desired conclusion. ■ 

The next result is Theorem 5.5.7 backwards. 

**==> picture [301 x 11] intentionally omitted <==**

**==> picture [177 x 13] intentionally omitted <==**

_Proof. Xn_ = _E_ ( _Y_ | _Fn_ ) is a backwards martingale, so Theorem 5.6.1 and 5.6.2 imply that as _n_ ↓−∞, _Xn_ → _X_ −∞ a.s. and in _L_[1] , where 

**==> picture [304 x 11] intentionally omitted <==**

265 

_5.6 Backwards Martingales_ 

**Exercise 5.6.2.** Prove the backwards analogue of Theorem 5.5.9. Suppose _Yn_ → _Y_ −∞ a.s. as _n_ →−∞ and | _Yn_ | ≤ _Z_ a.s. where _EZ <_ ∞. If _Fn_ ↓ _F_ −∞, then _E_ ( _Yn_ | _Fn_ ) → _E_ ( _Y_ −∞| _F_ −∞) a.s. 

Even though the convergence theory for backwards martingales is easy, there are some nice applications. For the rest of the section, we return to the special space utilized in Section 4.1, so we can utilize definitions given there. That is, we suppose 

**==> picture [126 x 50] intentionally omitted <==**

Let _En_ be the _σ_ -field generated by events that are invariant under permutations that leave _n_ + 1 _, n_ + 2 _, . . ._ fixed and let _E_ = ∩ _nEn_ be the exchangeable _σ_ -field. 

**Example 5.6.1. Strong law of large numbers.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. with _E_ | _ξi_ | _<_ ∞. Let _Sn_ = _ξ_ 1 + · · · + _ξn_ , let _X_ − _n_ = _Sn/n_ , and let 

**==> picture [236 x 11] intentionally omitted <==**

To compute _E_ ( _X_ − _n_ | _F_ − _n_ −1), we observe that if _j, k_ ≤ _n_ + 1, symmetry implies _E_ ( _ξj_ | _F_ − _n_ −1) = _E_ ( _ξk_ | _F_ − _n_ −1), so 

**==> picture [218 x 65] intentionally omitted <==**

Since _X_ − _n_ = ( _Sn_ +1 − _ξn_ +1) _/n_ , it follows that 

**==> picture [252 x 11] intentionally omitted <==**

**==> picture [174 x 26] intentionally omitted <==**

The last computation shows that _X_ − _n_ is a backwards martingale, so it follows from Theorems 5.6.1 and 5.6.2 that lim _n_ →∞ _Sn/n_ = _E_ ( _X_ −1| _F_ −∞). Since _F_ − _n_ ⊂ _En_ , _F_ −∞ ⊂ _E_ . The Hewitt-Savage 0-1 law (Theorem 4.1.1) says _E_ is trivial, so we have 

**==> picture [120 x 15] intentionally omitted <==**

**Example 5.6.2. Ballot theorem.** Let { _ξj ,_ 1 ≤ _j_ ≤ _n_ } be i.i.d. nonnegative integer-valued r.v.’s, let _Sk_ = _ξ_ 1 + · · · + _ξk_ , and let _G_ = { _Sj < j_ for 1 ≤ _j_ ≤ _n_ }. Then 

**==> picture [234 x 12] intentionally omitted <==**

266 

_Martingales_ 

**Remark.** To explain the name, let _ξ_ 1 _, ξ_ 2 _, . . . , ξn_ be i.i.d. and take values 0 or 2 with probability 1 _/_ 2 each. Interpreting 0’s and 2’s as votes for candidates _A_ and _B_ , we see that _G_ = { _A_ leads _B_ throughout the counting} so if _n_ = _α_ + _β_ 

**==> picture [206 x 29] intentionally omitted <==**

the result in Theorem 4.3.2. 

_Proof._ The result is trivial when _Sn_ ≥ _n_ , so suppose _Sn < n_ . Computations in Example 5.6.1 show that _X_ − _j_ = _Sj /j_ is a martingale w.r.t. _F_ − _j_ = _σ_ ( _Sj , . . . , Sn_ ). Let _T_ = inf{ _k_ ≥− _n_ : _Xk_ ≥ 1} and set _T_ = −1 if the set is ∅. We claim that _XT_ = 1 on _G[c]_ . To check this, note that if _Sj_ +1 _< j_ + 1, then _Sj_ ≤ _Sj_ +1 ≤ _j_ . Since _G_ ⊂{ _T_ = −1} and _S_ 1 _<_ 1 implies _S_ 1 = 0, we have _XT_ = 0 on _G_ . Noting _F_ − _n_ = _σ_ ( _Sn_ ) and using Exercise 5.4.3, we see that on { _Sn < n_ }, 

**==> picture [270 x 11] intentionally omitted <==**

**Example 5.6.3. Hewitt-Savage 0-1 law.** If _X_ 1 _, X_ 2 _, . . ._ are i.i.d. and _A_ ∈ _E_ , then _P_ ( _A_ ) ∈{0 _,_ 1} _._ 

The key to the new proof is: 

**Lemma 5.6.4.** _Suppose X_ 1 _, X_ 2 _, . . . are i.i.d. and let_ 

**==> picture [150 x 30] intentionally omitted <==**

_where the sum is over all sequences of distinct integers_ 1 ≤ _i_ 1 _, . . . , ik_ ≤ _n and_ 

**==> picture [139 x 10] intentionally omitted <==**

_is the number of such sequences. If ϕ is bounded, An_ ( _ϕ_ ) → _Eϕ_ ( _X_ 1 _, . . . , Xk_ ) _a.s._ 

_Proof. An_ ( _ϕ_ ) ∈ _En_ , so 

**==> picture [250 x 50] intentionally omitted <==**

since all the terms in the sum are the same. Theorem 5.6.3 with _F_ − _m_ = _Em_ for _m_ ≥ 1 implies that 

**==> picture [204 x 11] intentionally omitted <==**

We want to show that the limit is _E_ ( _ϕ_ ( _X_ 1 _, . . . , Xk_ )). The first step is to observe that there are _k_ ( _n_ − 1) _k_ −1 terms in _An_ ( _ϕ_ ) involving _X_ 1 and _ϕ_ is bounded, so if we let 1 ∈ _i_ denote the sum over sequences that contain 1. 

**==> picture [226 x 30] intentionally omitted <==**

_5.6 Backwards Martingales_ 

267 

This shows that 

**==> picture [168 x 11] intentionally omitted <==**

Repeating the argument for 2 _,_ 3 _, . . . , k_ shows 

**==> picture [188 x 11] intentionally omitted <==**

Intuitively, if the conditional expectation of a r.v. is independent of the r.v. then (a) _E_ ( _ϕ_ ( _X_ 1 _, . . . , Xk_ )| _E_ ) = _E_ ( _ϕ_ ( _X_ 1 _, . . . , Xk_ )) 

To show this, we prove: 

(b) If _EX_[2] _<_ ∞ and _E_ ( _X_ | _G_ ) ∈ _F_ with _X_ independent of _F_ then _E_ ( _X_ | _G_ ) = _EX._ 

_Proof._ Let _Y_ = _E_ ( _X_ | _G_ ) and note that Theorem 5.1.4 implies _EY_[2] ≤ _EX_[2] _<_ ∞. By independence, _EXY_ = _EX EY_ = ( _EY_ )[2] since _EY_ = _EX_ . From the geometric interpretation of conditional expectation, Theorem 5.1.8, _E_ (( _X_ − _Y_ ) _Y_ ) = 0, so _EY_[2] = _EXY_ = ( _EY_ )[2] and var ( _Y_ ) = _EY_[2] − ( _EY_ )[2] = 0. ■ 

(a) holds for all bounded _ϕ_ , so _E_ is independent of _Gk_ = _σ_ ( _X_ 1 _, . . . , Xk_ ). Since this holds for all _k_ , and ∪ _kGk_ is a _π_ -system that contains _�_ , Theorem 2.1.2 implies that _E_ is independent of _σ_ (∪ _kGk_ ) ⊃ _E_ , and we get the usual 0-1 law punch line. If _A_ ∈ _E_ , it is independent of itself, and hence _P_ ( _A_ ) = _P_ ( _A_ ∩ _A_ ) = _P_ ( _A_ ) _P_ ( _A_ ), that is, _P_ ( _A_ ) ∈{0 _,_ 1} _._ ■ 

**Example 5.6.4. de Finetti’s Theorem.** A sequence _X_ 1 _, X_ 2 _, . . ._ is said to be **exchangeable** if for each _n_ and permutation _π_ of {1 _, . . . , n_ }, ( _X_ 1 _, . . . , Xn_ ) and ( _Xπ_ (1) _, . . . , Xπ_ ( _n_ )) have the same distribution. 

**Theorem 5.6.5. de Finetti’s Theorem.** _If X_ 1 _, X_ 2 _, . . . are exchangeable, then conditional on E, X_ 1 _, X_ 2 _, . . . are independent and identically distributed._ 

_Proof._ Repeating the first calculation in the proof of Lemma 5.6.4 and using the notation introduced there shows that for any exchangeable sequence, 

**==> picture [250 x 50] intentionally omitted <==**

since all the terms in the sum are the same. Again, Theorem 5.6.3 implies that 

**==> picture [248 x 11] intentionally omitted <==**

This time, however, _E_ may be nontrivial, so we cannot hope to show that the limit is _E_ ( _ϕ_ ( _X_ 1 _, . . . , Xk_ )). 

268 

_Martingales_ 

Let _f_ and _g_ be bounded functions on **R** _[k]_[−][1] and **R** , respectively. If we let _In,k_ be the set of all sequences of distinct integers 1 ≤ _i_ 1 _, . . . , ik_ ≤ _n_ , then 

**==> picture [256 x 104] intentionally omitted <==**

If we let _ϕ_ ( _x_ 1 _, . . . , xk_ ) = _f_ ( _x_ 1 _, . . . , xk_ −1) _g_ ( _xk_ ), note that 

**==> picture [239 x 26] intentionally omitted <==**

then rearrange, we have 

**==> picture [252 x 35] intentionally omitted <==**

where _ϕj_ ( _x_ 1 _, . . . , xk_ −1) = _f_ ( _x_ 1 _, . . . , xk_ −1) _g_ ( _xj_ ). Applying (5.6.2) to _ϕ_ , _f_ , _g_ , and all the _ϕj_ gives 

**==> picture [296 x 11] intentionally omitted <==**

It follows by induction that 

**==> picture [267 x 41] intentionally omitted <==**

When the _Xi_ take values in a nice space, there is a regular conditional distribution for ( _X_ 1 _, X_ 2 _, . . ._ ) given _E_ , and the sequence can be represented as a mixture of i.i.d. sequences. Hewitt and Savage (1956) call the sequence **presentable** in this case. For the usual measure theoretic problems, the last result is not valid when the _Xi_ take values in an arbitrary measure space. See Dubins and Freedman (1979) and Freedman (1980) for counterexamples. 

The simplest special case of Theorem 5.6.5 occurs when the _Xi_ ∈{0 _,_ 1}. In this case, 

**Theorem 5.6.6.** _If X_ 1 _, X_ 2 _, . . . are exchangeable and take values in_ {0 _,_ 1} _then there is a probability distribution on_ [0 _,_ 1] _so that_ 

**==> picture [333 x 28] intentionally omitted <==**

This result is useful for people concerned about the foundations of statistics (see Section 3.7 of Savage (1972)), since from the palatable assumption of symmetry one gets the powerful conclusion that the sequence is a mixture of i.i.d. sequences. 

269 

_5.7 Optional Stopping Theorems_ 

Theorem 5.6.6 has been proved in a variety of different ways. See Feller, Vol. II (1971), pp. 228–9, for a proof that is related to the moment problem. Diaconis and Freedman (1980) have a nice proof that starts with the trivial observation that the distribution of a finite exchangeable sequence _Xm_ , 1 ≤ _m_ ≤ _n_ has the form _p_ 0 _H_ 0 _,n_ + · · · + _pnHn,n_ where _Hm,n_ is “drawing without replacement from an urn with _m_ ones and _n_ − _m_ zeros.” If _m_ →∞ and _m/n_ → _p_ then _Hm,n_ approaches product measure with density _p_ . Theorem 5.6.6 follows easily from this, and one can get bounds on the rate of convergence. 

## _**Exercises**_ 

**5.6.3.** Prove directly from the definition that if _X_ 1 _, X_ 2 _, . . ._ ∈{0 _,_ 1} are exchangeable, 

**==> picture [240 x 27] intentionally omitted <==**

**5.6.4.** If _X_ 1 _, X_ 2 _, . . ._ ∈ **R** are exchangeable with _EXi_[2] _[<]_[ ∞][then] _[ E]_[(] _[X]_[1] _[X]_[2][)][ ≥][0] _[.]_ **5.6.5.** Use the first few lines of the proof of Lemma 5.6.4 to conclude that if _X_ 1 _, X_ 2 _, . . ._ are i.i.d. with _EXi_ = _µ_ and var ( _Xi_ ) = _σ_[2] _<_ ∞ then 

**==> picture [151 x 34] intentionally omitted <==**

## **5.7 Optional Stopping Theorems** 

In this section, we will prove a number of results that allow us to conclude that if _Xn_ is a submartingale and _M_ ≤ _N_ are stopping times, then _EXM_ ≤ _EXN_ . Example 5.2.3 shows that this is not always true, but Exercise 5.4.2 shows this is true if _N_ is bounded, so our attention will be focused on the case of unbounded _N._ 

**Theorem 5.7.1.** _If Xn is a uniformly integrable submartingale, then for any stopping time N, XN_ ∧ _n is uniformly integrable._ 

_Proof. Xn_[+][is][a][submartingale,][so][Theorem][5.4.1][implies] _[EX] N_[+] ∧ _n_[≤] _[EX] n_[+][.][Since] _Xn_[+][is uniformly integrable, it follows from the remark after the definition that] 

**==> picture [132 x 19] intentionally omitted <==**

Using the martingale convergence theorem (5.2.8) now gives _XN_ ∧ _n_ → _XN_ a.s. (here _X_ ∞ = lim _n Xn_ ) and _E_ | _XN_ | _<_ ∞. With this established, the rest is easy. We write 

**==> picture [250 x 30] intentionally omitted <==**

_Martingales_ 

270 

Since _E_ | _XN_ | _<_ ∞ and _Xn_ is uniformly integrable, if _K_ is large then each term is _< ϵ/_ 2. ■ 

From the last computation in the proof of Theorem 5.7.1, we get: 

**Theorem 5.7.2.** _If E_ | _XN_ | _<_ ∞ _and Xn_ 1( _N>n_ ) _is uniformly integrable, then XN_ ∧ _n is uniformly integrable._ 

From Theorem 5.7.1, we immediately get: 

**Theorem 5.7.3.** _If Xn is a uniformly integrable submartingale, then for any stopping time N_ ≤∞ _, we have EX_ 0 ≤ _EXN_ ≤ _EX_ ∞ _, where X_ ∞ = lim _Xn._ 

_Proof._ Theorem 5.4.1 implies _EX_ 0 ≤ _EXN_ ∧ _n_ ≤ _EXn_ . Letting _n_ →∞ and observing that Theorem 5.7.1 and 5.5.3 imply _XN_ ∧ _n_ → _XN_ and _Xn_ → _X_ ∞ in _L_[1] gives the desired result. ■ 

From Theorem 5.7.3, we get the following useful corollary. 

**Theorem 5.7.4. Optional stopping theorem.** _If L_ ≤ _M are stopping times and YM_ ∧ _n is a uniformly integrable submartingale, then EYL_ ≤ _EYM and_ 

**==> picture [74 x 10] intentionally omitted <==**

_Proof._ Use the inequality _EXN_ ≤ _EX_ ∞ in Theorem 5.7.3 with _Xn_ = _YM_ ∧ _n_ and _N_ = _L_ . To prove the second result, let _A_ ∈ _FL_ and 

**==> picture [79 x 34] intentionally omitted <==**

is a stopping time by Exercise 4.1.7. Using the first result now shows _EYN_ ≤ _EYM_ . Since _N_ = _M_ on _A[c]_ , it follows from the last inequality and the definition of conditional expectation that 

**==> picture [189 x 10] intentionally omitted <==**

Taking _Aϵ_ = { _YL_ − _E_ ( _YM_ | _FL_ ) _> ϵ_ }, we conclude _P_ ( _Aϵ_ ) = 0 for all _ϵ >_ 0 and the desired result follows. ■ 

The last result is the one we use the most (usually the first inequality with _L_ = 0). Theorem 5.7.2 is useful in checking the hypothesis. A typical application is the following generalization of Wald’s equation, Theorem 4.1.5. 

**Theorem 5.7.5.** _Suppose Xn is a submartingale and E_ (| _Xn_ +1 − _Xn_ || _Fn_ ) ≤ _B a.s. If N is a stopping time with EN <_ ∞ _, then XN_ ∧ _n is uniformly integrable and hence EXN_ ≥ _EX_ 0 _._ 

_5.7 Optional Stopping Theorems_ 

271 

**Remark.** As usual, using the last result twice shows that if _X_ is a martingale, then _EXN_ = _EX_ 0. To recover Wald’s equation, let _Sn_ be a random walk, let _µ_ = _E_ ( _Sn_ − _Sn_ −1), and apply the martingale result to _Xn_ = _Sn_ − _nµ_ . 

_Proof._ We begin by observing that 

**==> picture [185 x 32] intentionally omitted <==**

To prove uniform integrability, it suffices to show that the right-hand side has finite expectation for then | _XN_ ∧ _n_ | is dominated by an integrable r.v. Now, { _N > m_ } ∈ _Fm_ , so 

**==> picture [360 x 34] intentionally omitted <==**

Before we delve further into applications, we pause to prove one last stopping theorem that does not require uniform integrability. 

**Theorem 5.7.6.** _If Xn is a nonnegative supermartingale and N_ ≤∞ _is a stopping time, then EX_ 0 ≥ _EXN where X_ ∞ = lim _Xn, which exists by Theorem 5.2.9._ 

_Proof._ By Theorem 5.4.1, _EX_ 0 ≥ _EXN_ ∧ _n_ . The monotone convergence theorem implies 

**==> picture [174 x 15] intentionally omitted <==**

and Fatou’s lemma implies 

**==> picture [181 x 15] intentionally omitted <==**

Adding the last two lines and using our first observation, 

**==> picture [249 x 15] intentionally omitted <==**

**Exercise 5.7.1.** If _Xn_ ≥ 0 is a supermartingale, then _P_ (sup _Xn > λ_ ) ≤ _EX_ 0 _/λ_ . 

**Applications to random walks.** For the rest of the section, including all the exercises below, _ξ_ 1 _, ξ_ 2 _, . . ._ are i.i.d., _Sn_ = _ξ_ 1 + · · · + _ξn_ , and _Fn_ = _σ_ ( _ξ_ 1 _, . . . , ξn_ ). 

**Theorem 5.7.7. Asymmetric simple random walk** _refers to the special case in which P_ ( _ξi_ = 1) = _p and P_ ( _ξi_ = −1) = _q_ ≡ 1 − _p with p_ ̸= _q. Without loss of generality we assume_ 1 _/_ 2 _< p <_ 1 _. (a) If ϕ_ ( _x_ ) = {(1 − _p_ ) _/p_ } _[x] , then ϕ_ ( _Sn_ ) _is a martingale._ 

_Martingales_ 

272 

_(b) If we let Tx_ = inf{ _n_ : _Sn_ = _x_ } _, then for a <_ 0 _< b_ 

**==> picture [122 x 26] intentionally omitted <==**

_(c) If a <_ 0 _, then P_ (min _n Sn_ ≤ _a_ ) = _P_ ( _Ta <_ ∞) = {(1 − _p_ ) _/p_ }[−] _[a] ._ 

_(d) If b >_ 0 _, then P_ ( _Tb <_ ∞) = 1 _and ETb_ = _b/_ (2 _p_ − 1) _._ 

_Proof._ Since _Sn_ and _ξn_ +1 are independent, Example 5.1.5 implies that on { _Sn_ = _m_ }, 

**==> picture [263 x 63] intentionally omitted <==**

which proves (a). 

Let _N_ = _Ta_ ∧ _Tb_ . We showed in Example 4.1.5 that _N <_ ∞. Since _φ_ ( _SN_ ∧ _n_ ) is bounded, it is uniformly integrable, and Theorem 5.7.4 with _L_ = 0, _M_ = _N_ implies 

**==> picture [242 x 11] intentionally omitted <==**

Using _P_ ( _Ta < Tb_ ) + _P_ ( _Tb < Ta_ ) = 1 and solving gives (b). 

Letting _b_ →∞ and noting _φ_ ( _b_ ) → 0 gives the result in (c), since _Ta <_ ∞ if and only if _Ta < Tb_ for some _b_ . To start to prove ( _d_ ) we note that _φ_ ( _a_ ) →∞ as _a_ →−∞, so _P_ ( _Tb <_ ∞) = 1. For the second conclusion, we note that _Xn_ = _Sn_ − ( _p_ − _q_ ) _n_ is a martingale. Since _Tb_ ∧ _n_ is a bounded stopping time, Theorem 5.4.1 implies 

**==> picture [147 x 14] intentionally omitted <==**

Now _b_ ≥ _STb_ ∧ _n_ ≥ min _m Sm_ and (c) implies _E_ (inf _m Sm_ ) _>_ −∞, so the dominated convergence theorem implies _ESTb_ ∧ _n_ → _ESTb_ as _n_ →∞. The monotone convergence theorem implies _E_ ( _Tb_ ∧ _n_ ) ↑ _ETb_ , so we have _b_ = ( _p_ − _q_ ) _ETb_ . ■ 

**Remark.** The reader should study the technique in this proof of (d) because it is useful in a number of situations (e.g., the exercises below). We apply Theorem 5.4.1 to the bounded stopping time _Tb_ ∧ _n_ , then let _n_ →∞, and use appropriate convergence theorems. Here this is an alternative to showing that _XTb_ ∧ _n_ is uniformly integrable. 

## _**Exercises**_ 

**5.7.2.** Let _Sn_ be an asymmetric simple random walk with 1 _/_ 2 _< p <_ 1, and let _σ_[2] = _pq_ . Use the fact that _Xn_ = ( _Sn_ − ( _p_ − _q_ ) _n_ )[2] − _σ_[2] _n_ is a martingale to show var ( _Tb_ ) = _bσ_[2] _/_ ( _p_ − _q_ )[3] . 

**5.7.3.** Let _Sn_ be a symmetric simple random walk starting at 0, and let _T_ = inf{ _n_ : _Sn_ ∈ _/_ (− _a, a_ )} where _a_ is an integer. (i) Use the fact that _Sn_[2][−] _[n]_[ is a martingale to] 

_5.7 Optional Stopping Theorems_ 

273 

show that _ET_ = _a_[2] . (ii) Find constants _b_ and _c_ so that _Yn_ = _Sn_[4][−][6] _[nS] n_[2][+] _[ bn]_[2][ +] _[ cn]_ is a martingale, and use this to compute _ET_[2] _._ 

The last five exercises are devoted to the study of exponential martingales. 

**5.7.4.** Suppose _ξi_ is not constant. Let _ϕ_ ( _θ_ ) = _E_ exp( _θξ_ 1) _<_ ∞ for _θ_ ∈ (− _δ, δ_ ), and let _ψ_ ( _θ_ ) = log _ϕ_ ( _θ_ ) _._ (i) _Xn[θ]_[=][ exp(] _[θS][n]_[ −] _[nψ]_[(] _[θ]_[)) is a martingale. (ii)] _[ ψ]_[is strictly] convex. (iii) Show _E_ � _Xn[θ]_ → 0 and conclude that _Xn[θ]_[→][0 a.s.] 

**5.7.5.** Let _Sn_ be asymmetric simple random walk with _p_ ≥ 1 _/_ 2. Let _T_ 1 = inf{ _n_ : _Sn_ = 1}. Use the martingale of Exercise 7.4 to conclude (i) if _θ >_ 0 then 1 = _e[θ] Eϕ_ ( _θ_ )[−] _[T]_[1] , where _ϕ_ ( _θ_ ) = _pe[θ]_ + _qe_[−] _[θ]_ and _q_ = 1 − _p_ . (ii) Set _pe[θ]_ + _qe_[−] _[θ]_ = 1 _/s_ and then solve for _x_ = _e_[−] _[θ]_ to get 

**==> picture [151 x 13] intentionally omitted <==**

**5.7.6.** Suppose _ϕ_ ( _θo_ ) = _E_ exp( _θoξ_ 1) = 1 for some _θo <_ 0 and _ξi_ is not constant. It follows from the result in Exercise 5.7.4 that _Xn_ = exp( _θoSn_ ) is a martingale. Let _T_ = inf{ _n_ : _Sn_ ∈ _/_ ( _a, b_ )} and _Yn_ = _Xn_ ∧ _T_ . Use Theorem 5.7.4 to conclude that _EXT_ = 1 and _P_ ( _ST leqa_ ) ≤ exp(− _θoa_ ) _._ 

**5.7.7.** Suppose the _ξi_ are integer valued with _P_ ( _ξi <_ −1) = 0 and _EXi >_ 0. Show that _ϕ_ ( _θo_ ) = _E_ exp( _θoξ_ 1) = 1 for some _θo <_ 0. Use the martingale _Xn_ = exp( _θoSn_ ) to conclude that _P_ ( _ST_ ≤ _a_ ) = exp(− _θoa_ ). 

**5.7.8.** Let _Sn_ be the total assets of an insurance company at the end of year _n_ . In year _n_ , premiums totaling _c >_ 0 are received and claims _ζn_ are paid where _ζn_ is Normal( _µ, σ_[2] ) and _µ < c_ . To be precise, if _ξn_ = _c_ − _ζn_ then _Sn_ = _Sn_ −1 + _ξn_ . The company is ruined if its assets drop to 0 or less. Show that if _S_ 0 _>_ 0 is nonrandom, then 

**==> picture [152 x 13] intentionally omitted <==**

**5.7.9.** Let _Zn_ be a branching process with offspring distribution _pk_ , defined in part d of Section 4.3, and let _ϕ_ ( _θ_ ) =[�] _pkθ[k]_ . Suppose _ρ <_ 1 has _ϕ_ ( _ρ_ ) = _ρ_ . Show that _ρ[Z][n]_ is a martingale and use this to conclude _P_ ( _Zn_ = 0 for some _n_ ≥ 1| _Z_ 0 = _x_ ) = _ρ[x] ._ 

**6** 

## Markov Chains 

The main object of study in this chapter is (temporally homogeneous) Markov chains on a countable state space _S_ . That is, a sequence of r.v.’s _Xn_ , _n_ ≥ 0, with 

**==> picture [129 x 11] intentionally omitted <==**

where _Fn_ = _σ_ ( _X_ 0 _, . . . , Xn_ ), _p_ ( _i, j_ ) ≥ 0 and[�] _j[p]_[(] _[i, j]_[)][ =][ 1.][The][theory][focuses] on the asymptotic behavior of _p[n]_ ( _i, j_ ) ≡ _P_ ( _Xn_ = _j_ | _X_ 0 = _i_ ). The basic results are that 

**==> picture [155 x 31] intentionally omitted <==**

and under a mild assumption called aperiodicity: 

**==> picture [93 x 16] intentionally omitted <==**

In nice situations, that is, _Xn_ is irreducible and positive recurrent, the limits above are a probability distribution that is independent of the starting state _i_ . In words, the chain converges to equilibrium as _n_ →∞. One of the attractions of Markov chain theory is that these powerful conclusions come out of assumptions that are satisfied in a large number of examples. 

## **6.1** 

Let ( _S, S_ ) be a measurable space. 

A function _p_ : _S_ × _S_ → **R** is said to be a **transition probability** if: 

(i) For each _x_ ∈ _S_ , _A_ → _p_ ( _x, A_ ) is a probability measure on ( _S, S_ ) _._ (ii) For each _A_ ∈ _S_ , _x_ → _p_ ( _x, A_ ) is a measurable function. 

We say _Xn_ is a Markov chain (w.r.t. _Fn_ ) with transition probability _p_ if 

**==> picture [132 x 10] intentionally omitted <==**

274 

275 

_6.1 Definitions_ 

Given a transition probability _p_ and an **initial distribution** _µ_ on ( _S, S_ ), we can define a consistent set of finite dimensional distributions by 

**==> picture [296 x 60] intentionally omitted <==**

If we suppose that ( _S, S_ ) is nice, Kolmogorov’s extenson theorem, Theorem 2.1.14, allows us to construct a probability measure _Pµ_ on **sequence space** ( _S_[{][0] _[,]_[1] _[,...]_[}] _, S_[{][0] _[,]_[1] _[,...]_[}] ) so that the coordinate maps _Xn_ ( _ω_ ) = _ωn_ have the desired distributions. 

**Notation.** When _µ_ = _δx_ , a point mass at _x_ , we use _Px_ as an abbreviation for _Pδx_ . The measures _Px_ are the basic objects because, once they are defined, we can define the _Pµ_ (even for infinite measures _µ_ ) by 

**==> picture [112 x 25] intentionally omitted <==**

Our next step is to show 

**Theorem 6.1.1.** _Xn is a Markov chain (with respect to Fn_ = _σ_ ( _X_ 0 _, X_ 1 _, . . . , Xn_ )) _with transition probability p._ 

_Proof._ To prove this, we let _A_ = { _X_ 0 ∈ _B_ 0 _, X_ 1 ∈ _B_ 1 _, . . . , Xn_ ∈ _Bn_ }, _Bn_ +1 = _B_ , and observe that using the definition of the integral, the definition of _A_ , and the definition of _Pµ_ 

**==> picture [282 x 80] intentionally omitted <==**

We would like to assert that the last expression is 

**==> picture [88 x 26] intentionally omitted <==**

To do this, replace _p_ ( _xn, Bn_ ) by a general function _f_ ( _xn_ ). If _f_ is an indicator function, the desired equality is true. Linearity implies that it is valid for simple functions, and the bounded convergence theorem implies that it is valid for bounded measurable _f_ , for example, _f_ ( _x_ ) = _p_ ( _x, Bn_ +1). 

The collection of sets for which 

**==> picture [168 x 26] intentionally omitted <==**

276 

_Markov Chains_ 

holds is a _λ_ -system, and the collection for which it has been proved is a _π_ -system, so it follows from the _π_ − _λ_ theorem, Theorem 2.1.2, that the equality is true for all _A_ ∈ _Fn_ . This shows that 

**==> picture [132 x 11] intentionally omitted <==**

and proves the desired result. 

**==> picture [8 x 8] intentionally omitted <==**

At this point, we have shown that given a sequence of transition probabilities and an initial distribution, we can construct a Markov chain. Conversely, 

**Theorem 6.1.2.** _If Xn is a Markov chain with transition probabilities p and initial distribution µ, then the finite dimensional distributions are given by (6.1.1)._ 

_Proof._ Our first step is to show that if _Xn_ has transition probability _p_ , then for any bounded measurable _f_ 

**==> picture [261 x 25] intentionally omitted <==**

The desired conclusion is a consequence of the next result. Let _H_ = the collection of bounded functions for which the identity holds. 

**Theorem 6.1.3. Monotone class theorem.** _Let A be a π-system that contains � and let H be a collection of real-valued functions that satisfies:_ 

_(i) If A_ ∈ _A, then_ 1 _A_ ∈ _H._ 

_(ii) If f, g_ ∈ _H, then f_ + _g, and cf_ ∈ _H for any real number c. (iii) If fn_ ∈ _H are nonnegative and increase to a bounded function f , then f_ ∈ _H. Then H contains all bounded functions measurable with respect to σ_ ( _A_ ) _._ 

_Proof._ The assumption _�_ ∈ _A_ , (ii), and (iii) imply that _G_ = { _A_ : 1 _A_ ∈ _H_ } is a _λ_ -system, so by (i) and the _π_ − _λ_ theorem, Theorem 2.1.2, _G_ ⊃ _σ_ ( _A_ ). (ii) implies that _H_ contains all simple functions, and (iii) implies that _H_ contains all bounded measurable functions. ■ 

Returning to our main topic, we observe that familiar properties of conditional expectation and (6.1.2) imply 

**==> picture [278 x 117] intentionally omitted <==**

_6.2 Examples_ 

277 

The last integral is a bounded measurable function of _Xn_ −1, so it follows by induction that if _µ_ is the distribution of _X_ 0, then 

**==> picture [308 x 66] intentionally omitted <==**

that is, the finite dimensional distributions coincide with those in (6.1.1). ■ 

With Theorem 6.1.2 established, it follows that we can describe a Markov chain by giving a transition probabilities _p_ . Having done this, we can and will suppose that the random variables _Xn_ are the coordinate maps ( _Xn_ ( _ω_ ) = _ωn_ ) on sequence space 

**==> picture [128 x 13] intentionally omitted <==**

We choose this representation because it gives us two advantages in investigating the Markov chain: (i) For each initial distribution _µ_ we have a measure _Pµ_ defined by (6.1.1) that makes _Xn_ a Markov chain with _Pµ_ ( _X_ 0 ∈ _A_ ) = _µ_ ( _A_ ). (ii) We have the shift operators _θn_ defined in Section 4.1: ( _θnω_ )( _m_ ) = _ωm_ + _n._ 

## **6.2 Examples** 

Having introduced on the framework in which we will investigate things, we can finally give some more examples. 

**Example 6.2.1. Random walk.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ ∈ **R** _[d]_ be independent with distribution _µ_ . Let _X_ 0 = _x_ ∈ **R** _[d]_ and let _Xn_ = _X_ 0 + _ξ_ 1 + · · · + _ξn_ . Then _Xn_ is a Markov chain with transition probability. 

**==> picture [92 x 11] intentionally omitted <==**

where _A_ − _x_ = { _y_ − _x_ : _y_ ∈ _A_ }. 

To prove this, we will use an extension of Example 5.1.5. 

**Lemma6.2.1.** _Let X and Y take values in_ ( _S, S_ ) _. Suppose F and Y are independent. Let X_ ∈ _F, ϕ be a function with E_ | _ϕ_ ( _X, Y_ )| _<_ ∞ _and let g_ ( _x_ ) = _E_ ( _ϕ_ ( _x, Y_ )) _._ 

**==> picture [101 x 11] intentionally omitted <==**

_Proof._ Suppose first that _φ_ ( _x, y_ ) = 1 _A_ ( _x_ )1 _B_ ( _y_ ) and let _C_ ∈ _F_ . 

**==> picture [206 x 30] intentionally omitted <==**

_Markov Chains_ 

278 

since { _X_ ∈ _A_ } ∩ _C_ ∈ _F_ and { _Y_ ∈ _B_ } are independent. _g_ ( _x_ ) = 1 _A_ ( _x_ ) _P_ ( _Y_ ∈ _B_ ), so the above 

**==> picture [63 x 10] intentionally omitted <==**

We now apply the monotone class theorem, Theorem 6.1.3. Let _A_ be the subsets of _S_ × _S_ of the form _A_ × _B_ with _A, B_ ∈ _S_ . _A_ is a _π_ -system that contains _�_ . Let _H_ be the collection of _φ_ for which the result holds. We have shown (i). Properties (ii) and (iii) follow from the bounded convergence theorem which completes the proof. ■ 

To get the desired result from Lemma 6.2.1, we let _F_ = _Fn_ , _X_ = _Xn_ , _Y_ = _ξn_ +1, and _φ_ ( _x, y_ ) = 1{ _x_ + _y_ ∈ _A_ }. In this case _g_ ( _x_ ) = _µ_ ( _A_ − _x_ ) and the desired result follows. 

In the next four examples, _S_ is a countable set and _S_ = all subsets of _S_ . Let _p_ ( _i, j_ ) ≥ 0 and suppose[�] _j[p]_[(] _[i, j]_[)][ =][ 1 for all] _[ i]_[. Intuitively,] _[ p]_[(] _[i, j]_[)][ =] _[ P]_[(] _[X][n]_[+][1][=] _j_ | _Xn_ = _i_ ). From _p_ ( _i, j_ ) we can define a transition probability by 

**==> picture [93 x 26] intentionally omitted <==**

In each case, we will not be as formal in checking the Markov property, but simply give the transition probability and leave the rest to the reader. The details are much simpler because all we have to show is that 

**==> picture [254 x 10] intentionally omitted <==**

and these are elementary conditional probabilities. 

**Example 6.2.2. Branching processes.** _S_ = {0 _,_ 1 _,_ 2 _, . . ._ } 

**==> picture [120 x 34] intentionally omitted <==**

where _ξ_ 1 _, ξ_ 2 _, . . ._ are i.i.d. nonnegative integer-valued random variables. In words each of the _i_ individuals at time _n_ (or in generation _n_ ) gives birth to an independent and identically distributed number of offspring. 

To make the connection with our earlier discussion of branching processes, do: 

**Exercise 6.2.1.** Let _Zn_ be the process defined in (5.3.2). Check that _Zn_ is a Markov chain with the indicated transition probability. 

**Example 6.2.3. Renewal chain.** _S_ = {0 _,_ 1 _,_ 2 _, . . ._ }, _fk_ ≥ 0, and[�][∞] _k_ =1 _[f][k]_[=][ 1] _[.]_ 

**==> picture [138 x 50] intentionally omitted <==**

_6.2 Examples_ 

279 

To explain the definition, let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. with _P_ ( _ξm_ = _j_ ) = _fj_ , let _T_ 0 = _i_ 0 and for _k_ ≥ 1 let _Tk_ = _Tk_ −1 + _ξk_ . _Tk_ is the time of the _k_ th arrival in a renewal process that has its first arrival at time _i_ 0. Let 

**==> picture [151 x 34] intentionally omitted <==**

and let _Xn_ = inf{ _m_ − _n_ : _m_ ≥ _n_ , _Ym_ = 1}. _Ym_ = 1 if a renewal occurs at time _m_ , and _Xn_ is the amount of time until the first renewal ≥ _n_ . An example should help clarify the definition: 

**==> picture [228 x 24] intentionally omitted <==**

It is clear that if _Xn_ = _i >_ 0 then _Xn_ +1 = _i_ − 1. When _Xn_ = 0, we have _TNn_ = _n_ , where _Nn_ = inf{ _k_ : _Tk_ ≥ _n_ } is a stopping time, so Theorem 4.1.3 implies _ξNn_ +1 is independent of _σ_ ( _X_ 0 _, ξ_ 1 _, . . . , ξNn_ ) ⊃ _σ_ ( _X_ 0 _, . . . , Xn_ ). We have _p_ (0 _, j_ ) = _fj_ +1 since _ξNn_ +1 = _j_ + 1 implies _Xn_ +1 = _j_ . 

**==> picture [268 x 65] intentionally omitted <==**

Figure 6.1. Realization of the M/G/1 queue. Black dots indicate the times at which the customers enter service. 

**Example 6.2.4. M/G/1 queue.** In this model, customers arrive according to a Poisson process with rate _λ_ . (M is for Markov and refers to the fact that in a Poisson process the number of arrivals in disjoint time intervals is independent.) Each customer requires an independent amount of service with distribution _F_ . (G is for general service distribution. 1 indicates that there is one server.) Let _Xn_ be the number of customers waiting in the queue at the time the _n_ th customer enters service. To be precise, when _X_ 0 = _x_ , the chain starts with _x_ people waiting in line and customer 0 just beginning her service. 

To understand the definitions that follow, Figure 6.1 is useful. To define our Markov chain _Xn_ , let 

**==> picture [117 x 27] intentionally omitted <==**

be the probability that _k_ customers arrive during a service time. Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. with _P_ ( _ξi_ = _k_ − 1) = _ak_ . We think of _ξi_ as the net number of customers to 

_Markov Chains_ 

280 

arrive during the _i_ th service time, subtracting 1 for the customer who completed service, so we define _Xn_ by 

**==> picture [228 x 12] intentionally omitted <==**

The positive part only takes effect when _Xn_ = 0 and _ξn_ +1 = −1 (e.g., _X_ 2 = 0, _ξ_ 3 = −1) and reflects the fact that when the queue has size 0 and no one arrives during the service time, the next queue size is 0, since we do not start counting until the next customer arrives and then the queue length will be 0. 

It is easy to see that the sequence defined in (6.2.1) is a Markov chain with transition probability 

**==> picture [192 x 30] intentionally omitted <==**

The formula for _ak_ is rather complicated, and its exact form is not important, so we will simplify things by assuming only that _ak >_ 0 for all _k_ ≥ 0 and[�] _k_ ≥0 _[a][k]_[=][ 1] _[.]_ 

**==> picture [111 x 83] intentionally omitted <==**

**----- Start of picture text -----**<br>
◦ ◦<br>◦ ◦<br>◦<br>◦ ◦ ◦<br>◦<br>◦ ◦<br>◦ ◦<br>◦<br>◦<br>◦ ◦<br>◦ ◦<br>◦<br>◦ ◦ ◦<br>**----- End of picture text -----**<br>


Figure 6.2. Physical motivation for the Ehrenfest chain. 

**Example 6.2.5. Ehrenfest chain.** _S_ = {0 _,_ 1 _, . . . , r_ } 

**==> picture [115 x 55] intentionally omitted <==**

In words, there is a total of _r_ balls in two urns; _k_ in the first and _r_ − _k_ in the second. We pick one of the _r_ balls at random and move it to the other urn. See Figure 6.2 for a picture. Ehrenfest used this to model the division of air molecules between two chambers (of equal size and shape) that are connected by a small hole. For an interesting account of this chain, see Kac (1947a). 

**Example 6.2.6. Birth and death chains.** _S_ = {0 _,_ 1 _,_ 2 _, . . ._ } These chains are defined by the restriction _p_ ( _i, j_ ) = 0 when | _i_ − _j_ | _>_ 1. The fact that these processes cannot jump over any integers makes it particularly easy to compute things for them. 

_6.2 Examples_ 

281 

That should be enough examples for the moment. We conclude this section with some simple calculations. For a Markov chain on a countable state space, (6.1.1) says 

**==> picture [214 x 31] intentionally omitted <==**

When _n_ = 1 

**==> picture [176 x 25] intentionally omitted <==**

that is, the product of the row vector _µ_ with the matrix _p_ . When _n_ = 2, 

**==> picture [191 x 26] intentionally omitted <==**

that is, the second power of the matrix _p_ . Combining the two formulas and generalizing, 

**==> picture [186 x 25] intentionally omitted <==**

## _**Exercises**_ 

**6.2.2.** Suppose _S_ = {1 _,_ 2 _,_ 3} and 

**==> picture [94 x 40] intentionally omitted <==**

Compute _p_[2] (1 _,_ 2) and _p_[3] (2 _,_ 3) by considering the different ways to get from 1 to 2 in two steps and from 2 to 3 in three steps. 

**6.2.3.** Suppose _S_ = {0 _,_ 1} and 

**==> picture [103 x 28] intentionally omitted <==**

Use induction to show that 

**==> picture [248 x 27] intentionally omitted <==**

**6.2.4.** Let _ξ_ 0 _, ξ_ 1 _, . . ._ be i.i.d. ∈{ _H, T_ }, taking each value with probability 1 _/_ 2. Show that _Xn_ = ( _ξn, ξn_ +1) is a Markov chain and compute its transition probability _p_ . What is _p_[2] ? 

**6.2.5. Brother-sister mating.** In this scheme, two animals are mated, and among their direct descendants two individuals of opposite sex are selected at random. These animals are mated and the process continues. Suppose each individual can 

_Markov Chains_ 

282 

be one of three genotypes _AA_ , _Aa_ , _aa_ , and suppose that the type of the offspring is determined by selecting a letter from each parent. With these rules, the pair of genotypes in the _n_ th generation is a Markov chain with six states: 

_AA, AA AA, Aa AA, aa Aa, Aa Aa, aa aa, aa_ 

Compute its transition probability. 

**6.2.6. Bernoulli-Laplace model of diffusion.** Suppose two urns, which we will call left and right, have _m_ balls each. _b_ (which we will assume is ≤ _m_ ) balls are black, and 2 _m_ − _b_ are white. At each time, we pick one ball from each urn and interchange them. Let the state at time _n_ be the number of black balls in the left urn. Compute the transition probability. 

**6.2.7.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. ∈{1 _,_ 2 _, . . . , N_ } and taking each value with probability 1 _/N_ . Show that _Xn_ = |{ _ξ_ 1 _, . . . , ξn_ }| is a Markov chain and compute its transition probability. 

**6.2.8.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. ∈{−1 _,_ 1}, taking each value with probability 1 _/_ 2. Let _S_ 0 = 0, _Sn_ = _ξ_ 1 + · · · _ξn_ and _Xn_ = max{ _Sm_ : 0 ≤ _m_ ≤ _n_ }. Show that _Xn_ is not a Markov chain. 

**6.2.9.** Let _θ_ , _U_ 1, _U_ 2, ... be independent and uniform on (0 _,_ 1). Let _Xi_ = 1 if _Ui_ ≤ _θ_ , = −1 if _Ui > θ_ , and let _Sn_ = _X_ 1 + · · · + _Xn_ . In words, we first pick _θ_ according to the uniform distribution and then flip a coin with probability _θ_ of heads to generate a random walk. Compute _P_ ( _Xn_ +1 = 1| _X_ 1 _, . . . , Xn_ ) and conclude _Sn_ is a temporally inhomogeneous Markov chain. This is due to the fact that “ _Sn_ is a sufficient statistic for estimating _θ_ .” 

## **6.3 Extensions of the Markov Property** 

If _Xn_ is a Markov chain with transition probability _p_ , then by definition, 

**==> picture [132 x 11] intentionally omitted <==**

In this section, we will prove two extensions of the last equality in which { _Xn_ +1 ∈ _B_ } is replaced by a bounded function of the future, _h_ ( _Xn, Xn_ +1 _, . . ._ ), and _n_ is replaced by a stopping time _N_ . These results, especially the second, will be the keys to developing the theory of Markov chains. 

As mentioned in Section 6.1, we can and will suppose that the _Xn_ are the coordinate maps on sequence space 

**==> picture [127 x 13] intentionally omitted <==**

_Fn_ = _σ_ ( _X_ 0 _, X_ 1 _, . . . , Xn_ ), and for each initial distribution _µ_ we have a measure _Pµ_ defined by (6.1.1) that makes _Xn_ a Markov chain with _Pµ_ ( _X_ 0 ∈ _A_ ) = _µ_ ( _A_ ). Define the shift operators _θn_ : _�o_ → _�o_ by ( _θnω_ )( _m_ ) = _ω_ ( _m_ + _n_ ) _._ 

_6.3 Extensions of the Markov Property_ 

283 

**Theorem 6.3.1. The Markov property.** _Let Y_ : _�o_ → **R** _be bounded and measurable._ 

**==> picture [103 x 11] intentionally omitted <==**

**Remark.** Here the subscript _µ_ on the left-hand side indicates that the conditional expectation is taken with respect to _Pµ_ . The right-hand side is the function _ϕ_ ( _x_ ) = _ExY_ evaluated at _x_ = _Xn_ . To make the connection with the introduction of this section, let 

**==> picture [98 x 10] intentionally omitted <==**

We denote the function by _Y_ , a letter usually used for random variables, because that’s exactly what _Y_ is, a measurable function defined on our probability space _�o._ 

_Proof._ We begin by proving the result in a special case and then use the _π_ − _λ_ and monotone class theorems to get the general result. Let _A_ = { _ω_ : _ω_ 0 ∈ _A_ 0 _, . . . , ωm_ ∈ _Am_ } and _g_ 0 _, . . . gn_ be bounded and measurable. Applying (6.1.3) with _fk_ = 1 _Ak_ for _k < m_ , _fm_ = 1 _Amg_ 0, and _fk_ = _gk_ − _m_ for _m < k_ ≤ _m_ + _n_ gives 

**==> picture [324 x 137] intentionally omitted <==**

The collection of sets for which the last formula holds is a _λ_ -system, and the collection for which it has been proved is a _π_ -system, so using the _π_ − _λ_ theorem, Theorem 2.1.2, shows that the last identity holds for all _A_ ∈ _Fm._ 

Fix _A_ ∈ _Fm_ and let _H_ be the collection of bounded measurable _Y_ for which 

(∗) _Eµ_ ( _Y_ ◦ _θm_ ; _A_ ) = _Eµ_ ( _EXmY_ ; _A_ ) 

The last computation shows that (∗) holds when 

**==> picture [92 x 26] intentionally omitted <==**

To finish the proof, we will apply the monotone class theorem, Theorem 6.1.3. Let _A_ be the collection of sets of the form { _ω_ : _ω_ 0 ∈ _A_ 0 _, . . . , ωk_ ∈ _Ak_ }. _A_ is a _π_ -system, so taking _gk_ = 1 _Ak_ shows (i) holds. _H_ clearly has properties (ii) and (iii), so Theorem 6.1.3 implies that _H_ contains the bounded functions measurable w.r.t _σ_ ( _A_ ), and the proof is complete. ■ 

_Markov Chains_ 

284 

**Exercise 6.3.1.** Use the Markov property to show that if _A_ ∈ _σ_ ( _X_ 0 _, . . . , Xn_ ) and _B_ ∈ _σ_ ( _Xn, Xn_ +1 _, . . ._ ), then for any initial distribution _µ_ 

**==> picture [169 x 12] intentionally omitted <==**

In words, the past and future are conditionally independent given the present. Hint: Write the left-hand side as _Eµ_ ( _Eµ_ (1 _A_ 1 _B_ | _Fn_ )| _Xn_ ) _._ 

The next two results illustrate the use of Theorem 6.3.1. We will see many other applications below. 

## **Theorem 6.3.2. Chapman-Kolmogorov equation.** 

**==> picture [203 x 25] intentionally omitted <==**

_Proof. Px_ ( _Xn_ + _m_ = _z_ ) = _Ex_ ( _Px_ ( _Xn_ + _m_ = _z_ | _Fm_ )) = _Ex_ ( _PXm_ ( _Xn_ = _z_ )) by the Markov property, Theorem 6.3.1 since 1( _Xn_ = _z_ ) ◦ _θm_ = 1( _Xn_ + _m_ = _z_ ) _._ ■ 

**Theorem 6.3.3.** _Let Xn be a Markov chain and suppose_ 

**==> picture [235 x 15] intentionally omitted <==**

_Then P_ ({ _Xn_ ∈ _An i.o._ } −{ _Xn_ ∈ _Bn i.o._ }) = 0 _._ 

**Remark.** To quote Chung, “The intuitive meaning of the preceding theorem has been given by Doeblin as follows: if the chance of a pedestrian’s getting run over is greater than _δ >_ 0 each time he crosses a certain street, then he will not be crossing it indefinitely (since he will be killed first)!” 

_Proof._ Let _�n_ = { _Xn_ +1 ∈ _Bn_ +1} ∪{ _Xn_ +2 ∈ _Bn_ +2} ∪ _. . ._ 

**==> picture [123 x 10] intentionally omitted <==**

and _�_ = { _Xn_ ∈ _An_ i.o.}. Let _Fn_ = _σ_ ( _X_ 0 _, X_ 1 _, . . . , Xn_ ) and _F_ ∞ = _σ_ (∪ _Fn_ ). Using the Markov property and the dominated convergence theorem for conditional expectations, Theorem 5.5.9, 

**==> picture [201 x 11] intentionally omitted <==**

On _�_ , the left-hand side is ≥ _δ_ i.o. This is only possible if _�_ ⊂ _�_ . ■ 

**Exercise 6.3.2.** A state _a_ is called **absorbing** if _Pa_ ( _X_ 1 = _a_ ) = 1. Let _D_ = { _Xn_ = _a_ for some _n_ ≥ 1} and let _h_ ( _x_ ) = _Px_ ( _D_ ). (i) Use Theorem 6.3.3 to conclude that _h_ ( _Xn_ ) → 0 a.s. on _D[c]_ . Here a.s. means _Pµ_ a.s. for any initial distribution _µ_ . (ii) Obtain the result in Exercise 5.5.5 as a special case. 

285 

_6.3 Extensions of the Markov Property_ 

We are now ready for our second extension of the Markov property. Recall _N_ is said to be a stopping time if { _N_ = _n_ } ∈ _Fn_ . As in Chapter 4, let 

**==> picture [178 x 10] intentionally omitted <==**

be the information known at time _N_ , and let 

**==> picture [127 x 34] intentionally omitted <==**

where _�_ is an extra point that we add to _�o_ . In the next result and its applications, we will explicitly restrict our attention to { _N <_ ∞}, so the reader does not have to worry about the second part of the definition of _θN_ . 

**Theorem 6.3.4. Strong Markov property.** _Suppose that for each n, Yn_ : _�_ → **R** _is measurable and_ | _Yn_ | ≤ _M for all n. Then_ 

**==> picture [182 x 12] intentionally omitted <==**

_where the right-hand side is ϕ_ ( _x, n_ ) = _ExYn evaluated at x_ = _XN , n_ = _N._ 

_Proof._ Let _A_ ∈ _FN ._ Breaking things down according to the value of _N_ , 

**==> picture [272 x 32] intentionally omitted <==**

Since _A_ ∩{ _N_ = _n_ } ∈ _Fn_ , using Theorem 6.3.1 now converts the right side into 

**==> picture [314 x 32] intentionally omitted <==**

**Remark.** The reader should notice that the proof is trivial. All we do is break things down according to the value of _N_ , replace _N_ by _n_ , apply the Markov property, and reverse the process. This is the standard technique for proving results about stopping times. 

The next example illustrates the use of Theorem 6.3.4 and explains why we want to allow the _Y_ that we apply to the shifted path to depend on _n._ 

**Theorem 6.3.5. Reflection principle.** _Let ξ_ 1 _, ξ_ 2 _, . . . be independent and identically distributed with a distribution that is symmetric about 0. Let Sn_ = _ξ_ 1 + · · · + _ξn. If a >_ 0 _, then_ 

**==> picture [144 x 27] intentionally omitted <==**

**Remark.** First, a trivial comment: The strictness of the inequality is not important. If the result holds for _>_ , it holds for ≥ and vice versa. 

286 

_Markov Chains_ 

**==> picture [201 x 112] intentionally omitted <==**

**----- Start of picture text -----**<br>
•<br>•<br>•<br>• [XX��] y<br>a �Q • •<br>• QHH•<br>•<br>�•� [�XX���] •<br>0 • �<br>@ �<br>@�•<br>**----- End of picture text -----**<br>


Figure 6.3. Proof by picture of the reflection principle. 

A second more important one: We do the proof in two steps because that is how formulas like this are derived in practice. First, one computes intuitively and then figures out how to extract the desired formula from Theorem 6.3.4. 

_Proof in words._ First note that if _Z_ has a distribution that is symmetric about 0, then 

**==> picture [190 x 24] intentionally omitted <==**

If we let _N_ = inf{ _m_ ≤ _n_ : _Sm > a_ } (with inf ∅= ∞), then on { _N <_ ∞}, _Sn_ − _SN_ is independent of _SN_ and has _P_ ( _Sn_ − _SN_ ≥ 0) ≥ 1 _/_ 2. So (see Figure 6.3 for a picture) 

**==> picture [116 x 24] intentionally omitted <==**

_Proof._ Let _Ym_ ( _ω_ ) = 1 if _m_ ≤ _n_ and _ωn_ − _m > a_ , _Ym_ ( _ω_ ) = 0 otherwise. The definition of _Ym_ is chosen so that ( _YN_ ◦ _θN_ )( _ω_ ) = 1 if _ωn > a_ (and hence _N_ ≤ _n_ ), and = 0 otherwise. The strong Markov property implies 

**==> picture [239 x 12] intentionally omitted <==**

To evaluate the right-hand side, we note that if _y > a_ , then 

**==> picture [210 x 11] intentionally omitted <==**

So integrating over { _N_ ≤ _n_ } and using the definition of conditional expectation gives 

**==> picture [299 x 24] intentionally omitted <==**

since { _N_ ≤ _n_ } ∈ _FN_ . Recalling that _YN_ ◦ _θN_ = 1{ _Sn>a_ }, the last quantity 

**==> picture [161 x 11] intentionally omitted <==**

**==> picture [359 x 10] intentionally omitted <==**

_6.3 Extensions of the Markov Property_ 

287 

## _**Exercises**_ 

The next five exercises concern the hitting times 

**==> picture [180 x 31] intentionally omitted <==**

To keep the two definitions straight, note that the symbol _τ_ is smaller than _T_ . Some of the results below are valid for a general _S_ , but for simplicity, 

_We will suppose throughout that S is countable._ 

## **6.3.3. First entrance decomposition.** Let _Ty_ = inf{ _n_ ≥ 1 : _Xn_ = _y_ }. Show that 

**==> picture [172 x 31] intentionally omitted <==**

**==> picture [175 x 14] intentionally omitted <==**

**6.3.4.** Show that[�] _[n]_ 

**6.3.5.** Suppose that _S_ − _C_ is finite and for each _x_ ∈ _S_ − _C Px_ ( _τC <_ ∞) _>_ 0. Then there is an _N <_ ∞ and _ϵ >_ 0 so that _Py_ ( _τC > kN_ ) ≤ (1 − _ϵ_ ) _[k] ._ 

**6.3.6.** Let _h_ ( _x_ ) = _Px_ ( _τA < τB_ ). Suppose _A_ ∩ _B_ = ∅, _S_ − ( _A_ ∪ _B_ ) is finite, and _Px_ ( _τA_ ∪ _B <_ ∞) _>_ 0 for all _x_ ∈ _S_ − ( _A_ ∪ _B_ ) _._ (i) Show that 

(∗) 

**==> picture [177 x 25] intentionally omitted <==**

(ii) Show that if _h_ satisfies (∗) then _h_ ( _X_ ( _n_ ∧ _τA_ ∪ _B_ )) is a martingale. (iii) Use this and Exercise 6.3.5 to conclude that _h_ ( _x_ ) = _Px_ ( _τA < τB_ ) is the only solution of (∗) that is 1 on _A_ and 0 on _B._ 

**6.3.7.** Let _Xn_ be a Markov chain with _S_ = {0 _,_ 1 _, . . . , N_ } and suppose that _Xn_ is a martingale and _Px_ ( _τ_ 0 ∧ _τN <_ ∞) _>_ 0 for all _x_ . (i) Show that 0 and _N_ are absorbing states, that is, _p_ (0 _,_ 0) = _p_ ( _N, N_ ) = 1 _._ (ii) Show _Px_ ( _τN < τ_ 0) = _x/N._ 

## **6.3.8. Wright-Fisher model.** Suppose _S_ = {0 _,_ 1 _, . . . , N_ } and consider 

**==> picture [160 x 28] intentionally omitted <==**

Show that this chain satisfies the hypotheses of Exercise 6.3.7. 

**6.3.9.** In brother-sister mating described in Exercise 6.2.5, _AA, AA_ and _aa, aa_ are absorbing states. Show that the number of _A_ ’s in the pair is a martingale and use this to compute the probability of getting absorbed in _AA, AA_ starting from each of the states. 

_Markov Chains_ 

288 

**6.3.10.** Let _τA_ = inf{ _n_ ≥ 0 : _Xn_ ∈ _A_ } and _g_ ( _x_ ) = _ExτA_ . Suppose that _S_ − _A_ is finite and for each _x_ ∈ _S_ − _A_ , _Px_ ( _τA <_ ∞) _>_ 0. (i) Show that 

**==> picture [269 x 25] intentionally omitted <==**

(ii) Show that if _g_ satisfies (∗), _g_ ( _X_ ( _n_ ∧ _τA_ )) + _n_ ∧ _τA_ is a martingale. (iii) Use this to conclude that _g_ ( _x_ ) = _ExτA_ is the only solution of (∗) that is 0 on _A_ . 

**6.3.11.** Let _ξ_ 0 _, ξ_ 1 _, . . ._ be i.i.d. ∈{ _H, T_ }, taking each value with probability 1 _/_ 2, and let _Xn_ = ( _ξn, ξn_ +1) be the Markov chain from Exercise 6.2.4. Let _N_ 1 = inf{ _n_ ≥ 0 : ( _ξn, ξn_ +1) = ( _H, H_ )}. Use the results in the last exercise to compute _EN_ 1. [No, there is no missing subscript on _E_ , but you will need to first compute _g_ ( _x_ ).] 

**6.3.12.** Consider simple random walk _Sn_ , the Markov chain with _p_ ( _x, x_ + 1) = 1 _/_ 2, and _p_ ( _x, x_ − 1) = 1 _/_ 2. Let _τ_ = min{ _n_ : _Sn_ ̸∈ (0 _, N_ )}. Use the result from Exercise 6.3.10 to show that _Exτ_ = _x_ ( _N_ − _x_ ). 

## **6.4 Recurrence and Transience** 

In this section and the next two, we will consider only Markov chains on a countable state space. Let _Ty_[0][=][ 0, and for] _[ k]_[≥][1, let] 

**==> picture [135 x 15] intentionally omitted <==**

_Ty[k]_[is][the][time][of][the] _[k]_[th][return][to] _[y]_[.][The][reader][should][note][that] _[T]_[ 1] _y[>]_[ 0][so][any] visit at time 0 does not count. We adopt this convention so that if we let _Ty_ = _Ty_[1] and _ρxy_ = _Px_ ( _Ty <_ ∞), then 

**==> picture [186 x 15] intentionally omitted <==**

Intuitively, in order to make _k_ visits to _y_ , we first have to go from _x_ to _y_ and then return _k_ − 1 times to _y._ 

_Proof._ When _k_ = 1, the result is trivial, so we suppose _k_ ≥ 2. Let _Y_ ( _ω_ ) = 1 if _ωn_ = _y_ for some _n_ ≥ 1, _Y_ ( _ω_ ) = 0 otherwise. If _N_ = _Ty[k]_[−][1] , then _Y_ ◦ _θN_ = 1 if _Ty[k][<]_[ ∞][. The strong Markov property, Theorem][ 6.3.4][, implies] 

**==> picture [179 x 11] intentionally omitted <==**

On { _N <_ ∞}, _XN_ = _y_ , so the right-hand side is _Py_ ( _Ty <_ ∞) = _ρyy_ , and it follows that 

**==> picture [244 x 56] intentionally omitted <==**

The result now follows by induction. 

**==> picture [8 x 8] intentionally omitted <==**

_6.4 Recurrence and Transience_ 

289 

A state _y_ is said to be **recurrent** if _ρyy_ = 1 and **transient** if _ρyy <_ 1. If _y_ is recurrent, Theorem 6.4.1 implies _Py_ ( _Ty[k][<]_[ ∞][)][ =][ 1 for all] _[ k]_[, so] _[ P][y]_[(] _[X][n]_[ =] _[ y]_[i.o.)][ =][ 1.] 

**Exercise 6.4.1.** Suppose _y_ is recurrent and for _k_ ≥ 0, let _Rk_ = _Ty[k]_[be][the][time] of the _k_ th return to _y_ , and for _k_ ≥ 1 let _rk_ = _Rk_ − _Rk_ −1 be the _k_ th interarrival time. Use the strong Markov property to conclude that under _Py_ , the vectors _vk_ = ( _rk, XRk_ −1 _, . . . , XRk_ −1), _k_ ≥ 1 are i.i.d. 

If _y_ is transient and we let _N_ ( _y_ ) =[�][∞] _n_ =1[1][(] _[X] n_[=] _[y]_[)][ be the number of visits to] _[ y]_[at] positive times, then 

**==> picture [290 x 78] intentionally omitted <==**

Combining the last computation with our result for recurrent states gives a result that generalizes Theorem 4.2.2. 

**Theorem 6.4.2.** _y is recurrent if and only if EyN_ ( _y_ ) = ∞ _._ 

**Exercise 6.4.2.** Let _a_ ∈ _S_ , _fn_ = _Pa_ ( _Ta_ = _n_ ), and _un_ = _Pa_ ( _Xn_ = _a_ ). (i) Show that _un_ =[�] 1≤ _m_ ≤ _n[f][m][u][n]_[−] _[m]_[.][(ii)][Let] _[u]_[(] _[s]_[)][ =][ �] _n_ ≥0 _[u][n][s][n]_[,] _[f]_[ (] _[s]_[)][ =][ �] _n_ ≥1 _[f][n][s][n]_[,][and][show] _u_ ( _s_ ) = 1 _/_ (1 − _f_ ( _s_ )). Setting _s_ = 1 gives (6.4.1) for _x_ = _y_ = _a._ 

**Exercise 6.4.3.** Consider asymmetric simple random walk on **Z** , that is, we have _p_ ( _i, i_ + 1) = _p_ , _p_ ( _i, i_ − 1) = _q_ = 1 − _p_ . In this case, 

**==> picture [220 x 27] intentionally omitted <==**

(i) Use the Taylor series expansion for _h_ ( _x_ ) = (1 − _x_ )[−][1] _[/]_[2] to show _u_ ( _s_ ) = (1 − 4 _pqs_[2] )[−][1] _[/]_[2] and use the last exercise to conclude _f_ ( _s_ ) = 1 − (1 − 4 _pqs_[2] )[1] _[/]_[2] . (ii) Set _s_ = 1 to get the probability the random walk will return to 0 and check that this is the same as the answer given in part (c) of Theorem 5.7.7. 

The next result shows that recurrence is contagious. 

**Theorem 6.4.3.** _If x is recurrent and ρxy >_ 0 _then y is recurrent and ρyx_ = 1 _._ 

_Markov Chains_ 

290 

_Proof._ We will first show _ρyx_ = 1 by showing that if _ρxy >_ 0 and _ρyx <_ 1, then _ρxx <_ 1. Let _K_ = inf{ _k_ : _p[k]_ ( _x, y_ ) _>_ 0}. There is a sequence _y_ 1 _, . . . , yK_ −1 so that 

**==> picture [161 x 10] intentionally omitted <==**

Since _K_ is minimal, _yi_ ̸= _x_ for 1 ≤ _i_ ≤ _K_ − 1. If _ρyx <_ 1, we have 

**==> picture [275 x 12] intentionally omitted <==**

a contradiction. So _ρyx_ = 1 _._ 

To prove that _y_ is recurrent, observe that _ρyx >_ 0 implies there is an _L_ so that _p[L]_ ( _y, x_ ) _>_ 0. Now 

**==> picture [190 x 13] intentionally omitted <==**

Summing over _n_ , we see 

**==> picture [305 x 53] intentionally omitted <==**

so Theorem 6.4.2 implies _y_ is recurrent. 

**Exercise 6.4.4.** Use the strong Markov property to show that _ρxz_ ≥ _ρxyρyz._ 

The next fact will help us identify recurrent states in examples. First we need two definitions. _C_ is **closed** if _x_ ∈ _C_ and _ρxy >_ 0 implies _y_ ∈ _C_ . The name comes from the fact that if _C_ is closed and _x_ ∈ _C_ then _Px_ ( _Xn_ ∈ _C_ ) = 1 for all _n_ . _D_ is **irreducible** if _x, y_ ∈ _D_ implies _ρxy >_ 0 _._ 

**Theorem 6.4.4.** _Let C be a finite closed set. Then C contains a recurrent state. If C is irreducible then all states in C are recurrent._ 

_Proof._ In view of Theorem 6.4.3, it suffices to prove the first claim. Suppose it is false. Then for all _y_ ∈ _C_ , _ρyy <_ 1 and _ExN_ ( _y_ ) = _ρxy/_ (1 − _ρyy_ ), but this is ridiculous since it implies 

**==> picture [289 x 33] intentionally omitted <==**

The first inequality follows from the fact that _C_ is finite and the last equality from the fact that _C_ is closed. ■ 

To illustrate the use of the last result, consider: 

_6.4 Recurrence and Transience_ 

291 

**Example 6.4.1. A seven-state chain.** Consider the transition probability: 

||**1**|**2**|**3**|**4**|**5**|**6**|**7**|
|---|---|---|---|---|---|---|---|
|**1**|_._3|0|0|0|_._7|0|0|
|**2**|_._1|_._2|_._3|_._4|0|0|0|
|**3**|0|0|_._5|_._5|0|0|0|
|**4**|0|0|0|_._5|0|_._5|0|
|**5**|_._6|0|0|0|_._4|0|0|
|**6**|0|0|0|0|0|_._2|_._8|
|**7**|0|0|0|1|0|0|0|



To identify the states that are recurrent and those that are transient, we begin by drawing a graph that will contain an arc from _i_ to _j_ if _p_ ( _i, j_ ) _>_ 0 and _i_ ̸= _j_ . We do not worry about drawing the self-loops corresponding to states with _p_ ( _i, i_ ) _>_ 0 since such transitions cannot help the chain get somewhere new. 

**==> picture [151 x 61] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2 - 4 - 6<br>6 � 6<br>� �<br>�<br>� �<br>? ?� �<br>�<br>5 3 7 �<br>**----- End of picture text -----**<br>


Figure 6.4. Graph for the seven-state chain. 

In the case under consideration, we draw arcs from 1 → 5, 2 → 1, 2 → 3, 2 → 4, 3 → 4, 4 → 6, 4 → 7, 5 → 1, 6 → 4, 6 → 7, 7 → 4 (see Figure 6.4 for a picture). 

- (i) _ρ_ 21 _>_ 0 and _ρ_ 12 = 0, so 2 must be transient, or we would contradict Theorem 6.4.3. Similarly, _ρ_ 43 _>_ 0 and _ρ_ 34 = 0, so 4 must be transient 

- (ii) {1 _,_ 5} and {4 _,_ 6 _,_ 7} are irreducible closed sets, so Theorem 6.4.4 implies these states are recurrent. 

The last reasoning can be used to identify transient and recurrent states when _S_ is finite, since for _x_ ∈ _S_ either (i) there is a _y_ with _ρxy >_ 0 and _ρyx_ = 0 and _x_ must be transient, or (ii) _ρxy >_ 0 implies _ρyx >_ 0 . In case (ii), Exercise 6.4.4 implies _Cx_ = { _y_ : _ρxy >_ 0} is an irreducible closed set. (If _y, z_ ∈ _Cx_ then _ρyz_ ≥ _ρyxρxz >_ 0. If _ρyw >_ 0 then _ρxw_ ≥ _ρxyρyw >_ 0, so _w_ ∈ _Cx._ ) So Theorem 6.4.4 implies that _x_ is recurrent. 

**Exercise 6.4.5.** Show that in the Ehrenfest chain (Example 6.2.5), all states are recurrent. 

Example 6.4.1 motivates the following: 

**Theorem 6.4.5. Decomposition theorem.** _Let R_ = { _x_ : _ρxx_ = 1} _be the recurrent states of a Markov chain. R can be written as_ ∪ _iRi, where each Ri is closed and irreducible._ 

_Markov Chains_ 

292 

**Remark.** This result shows that for the study of recurrent states we can, without loss of generality, consider a single irreducible closed set. 

_Proof._ If _x_ ∈ _R_ let _Cx_ = { _y_ : _ρxy >_ 0}. By Theorem 6.4.3, _Cx_ ⊂ _R_ , and if _y_ ∈ _Cx_ then _ρyx >_ 0. From this it follows easily that either _Cx_ ∩ _Cy_ = ∅ or _Cx_ = _Cy_ . To prove the last claim, suppose _Cx_ ∩ _Cy_ ̸= ∅. If _z_ ∈ _Cx_ ∩ _Cy_ then _ρxy_ ≥ _ρxzρzy >_ 0, so if _w_ ∈ _Cy_ , we have _ρxw_ ≥ _ρxyρyw >_ 0, and it follows that _Cx_ ⊃ _Cy_ . Interchanging the roles of _x_ and _y_ gives _Cy_ ⊃ _Cx_ , and we have proved our claim. If we let _Ri_ be a listing of the sets that appear as some _Cx_ , we have the desired decomposition. ■ 

The rest of this section is devoted to examples. Specifically, we concentrate on the question: how do we tell whether a state is recurrent or transient? Reasoning based on Theorem 6.4.3 works occasionally when _S_ is infinite. 

**Example 6.4.2. Branching process.** If the probability of no children is positive, then _ρk_ 0 _>_ 0 and _ρ_ 0 _k_ = 0 for _k_ ≥ 1, so Theorem 6.4.4 implies that all states _k_ ≥ 1 are transient. The state 0 has _p_ (0 _,_ 0) = 1 and is recurrent. It is called an **absorbing state** to reflect the fact that once the chain enters 0, it remains there for all time. 

If _S_ is infinite and irreducible, all that Theorem 6.4.3 tells us is that either all the states are recurrent or all are transient, and we are left to figure out which case occurs. 

**Example 6.4.3. Renewal chain.** Since _p_ ( _i, i_ − 1) = 1 for _i_ ≥ 1, it is clear that _ρi_ 0 = 1 for all _i_ ≥ 1 and hence also for _i_ = 0, that is, 0 is recurrent. If we recall that _p_ (0 _, j_ ) = _fj_ +1 and suppose that { _k_ : _fk >_ 0} is unbounded, then _ρ_ 0 _i >_ 0 for all _i_ and all states are recurrent. If _K_ = sup{ _k_ : _fk >_ 0} _<_ ∞, then {0 _,_ 1 _, . . . , K_ − 1} is an irreducible closed set of recurrent states and all states _k_ ≥ _K_ are transient. 

## **Example 6.4.4. Birth and death chains on** {0 _,_ 1 _,_ 2 _, . . ._ } **.** Let 

**==> picture [212 x 11] intentionally omitted <==**

where _q_ 0 = 0. Let _N_ = inf{ _n_ : _Xn_ = 0}. To analyze this example, we are going to define a function _ϕ_ so that _ϕ_ ( _XN_ ∧ _n_ ) is a martingale. We start by setting _ϕ_ (0) = 0 and _ϕ_ (1) = 1. For the martingale property to hold when _Xn_ = _k_ ≥ 1, we must have 

**==> picture [188 x 11] intentionally omitted <==**

Using _rk_ = 1 − ( _pk_ + _qk_ ), we can rewrite the last equation as 

**==> picture [194 x 11] intentionally omitted <==**

**==> picture [199 x 23] intentionally omitted <==**

_6.4 Recurrence and Transience_ 

293 

Here and in what follows, we suppose that _pk, qk >_ 0 for _k_ ≥ 1. Otherwise, the chain is not irreducible. Since _ϕ_ (1) − _ϕ_ (0) = 1, iterating the last result gives 

**==> picture [178 x 33] intentionally omitted <==**

**==> picture [135 x 35] intentionally omitted <==**

if we interpret the product as 1 when _m_ = 0. Let _Tc_ = inf{ _n_ ≥ 1 : _Xn_ = _c_ }. Now I claim that: 

**Theorem 6.4.6.** _If a < x < b, then_ 

**==> picture [272 x 26] intentionally omitted <==**

_Proof._ If we let _T_ = _Ta_ ∧ _Tb_ then _ϕ_ ( _Xn_ ∧ _T_ ) is a bounded martingale and _T <_ ∞ a.s. by Theorem 6.3.3, so _ϕ_ ( _x_ ) = _Exϕ_ ( _XT_ ) by Theorem 5.7.4. Since _XT_ ∈{ _a, b_ } a.s., 

**==> picture [224 x 10] intentionally omitted <==**

and solving gives the indicated formula. 

**==> picture [9 x 8] intentionally omitted <==**

**Remark.** The answer and the proof should remind the reader of Example 4.1.5 and Theorem 5.7.7. To help remember the formula, observe that for any _α_ and _β_ , if we let _ψ_ ( _x_ ) = _αϕ_ ( _x_ ) + _β_ then _ψ_ ( _Xn_ ∧ _T_ ) is also a martingale and the answer we get using _ψ_ must be the same. The last observation explains why the answer is a ratio of differences. To help remember which one, observe that the answer is 1 if _x_ = _a_ and 0 if _x_ = _b_ . 

Letting _a_ = 0 and _b_ = _M_ in Theorem 6.4.6 gives 

**==> picture [124 x 11] intentionally omitted <==**

Letting _M_ →∞ and observing that _TM_ ≥ _M_ − _x_ , _Px_ a.s. we have proved: 

**Theorem 6.4.7.** _0 is recurrent if and only if ϕ_ ( _M_ ) →∞ _as M_ →∞ _, that is,_ 

**==> picture [114 x 33] intentionally omitted <==**

_If ϕ_ (∞) _<_ ∞ _then Px_ ( _T_ 0 = ∞) = _ϕ_ ( _x_ ) _/ϕ_ (∞) _._ 

We will now see what Theorem 6.4.7 says about some concrete cases. 

_Markov Chains_ 

294 

**Example 6.4.5. Asymmetric simple random walk.** Suppose _pj_ = _p_ and _qj_ = 1 − _p_ for _j_ ≥ 1. In this case, 

**==> picture [103 x 33] intentionally omitted <==**

From Theorem 6.4.7, it follows that 0 is recurrent if and only if _p_ ≤ 1 _/_ 2, and if _p >_ 1 _/_ 2, then 

**==> picture [194 x 27] intentionally omitted <==**

**Exercise 6.4.6.** A gambler is playing roulette and betting $1 on black each time. The probability she wins $1 is 18 _/_ 38, and the probability she loses $1 is 20 _/_ 38. (i) Calculate the probability that starting with $20 she reaches $40 before losing her money. (ii) Use the fact that _Xn_ + 2 _n/_ 38 is a martingale to calculate _E_ ( _T_ 40 ∧ _T_ 0) _._ 

**Example 6.4.6.** To probe the boundary between recurrence and transience, suppose _pj_ = 1 _/_ 2 + _ϵj_ where _ϵj_ ∼ _Cj_[−] _[α]_ as _j_ →∞, and _qj_ = 1 − _pj_ . A little arithmetic shows 

**==> picture [263 x 27] intentionally omitted <==**

Case 1. _α >_ 1. It is easy to show that if 0 _< δj <_ 1, then[�] _j_[(1][ −] _[δ][j]_[)] _[ >]_[ 0 if and] only if[�] _j[δ][j][<]_[ ∞][,][(see][Exercise][5.3.5][),][so][if] _[α][>]_[ 1,][�] _j_ ≤ _k_[(] _[q][j][/p][j]_[)][ ↓][a][positive] limit, and 0 is recurrent. 

Case 2. _α <_ 1. Using the fact that log(1 − _δ_ ) ∼− _δ_ as _δ_ → 0, we see that 

**==> picture [261 x 35] intentionally omitted <==**

so, for _k_ ≥ _K_ ,[�] _[k] j_ =1 _[q][j][/p][j]_[≤][exp(][−][2] _[Ck]_[1][−] _[α][/]_[(1][ −] _[α]_[))][and][�][∞] _k_ =0 � _kj_ =1 _pqjj[<]_[ ∞] and hence 0 is transient. 

Case 3. _α_ = 1. Repeating the argument for Case 2 shows log[�] _[k] j_ =1 _pqjj_[∼] −4 _C_ log _k_ . So, if _C >_ 1 _/_ 4, 0 is transient, and if _C <_ 1 _/_ 4, 0 is recurrent. The case _C_ = 1 _/_ 4 can go either way. 

**Example 6.4.7.** _M/G/_ 1 **queue.** Let _µ_ =[�] _kak_ be the mean number of customers who arrive during one service time. We will now show that if _µ >_ 1, the chain is transient (i.e., all states are), but if _µ_ ≤ 1, it is recurrent. For the case _µ >_ 1, we observe that if _ξ_ 1 _, ξ_ 2 _, . . ._ are i.i.d. with _P_ ( _ξm_ = _j_ ) = _aj_ +1 for _j_ ≥−1 and _Sn_ = _ξ_ 1 + · · · + _ξn_ , then _X_ 0 + _Sn_ and _Xn_ behave the same until time _N_ = inf{ _n_ : _X_ 0 + _Sn_ = 0}. When _µ >_ 1, _Eξm_ = _µ_ − 1 _>_ 0, so _Sn_ →∞ a.s., and 

295 

_6.4 Recurrence and Transience_ 

inf _Sn >_ −∞ a.s. It follows from the last observation that if _x_ is large, _Px_ ( _N <_ ∞) _<_ 1, and the chain is transient. 

To deal with the case _µ_ ≤ 1, we observe that it follows from arguments in the last paragraph that _Xn_ ∧ _N_ is a supermartingale. Let _T_ = inf{ _n_ : _Xn_ ≥ _M_ }. Since _Xn_ ∧ _N_ is a nonnegative supermartingale, using Theorem 5.7.6 at time _τ_ = _T_ ∧ _N_ , and observing _Xτ_ ≥ _M_ on { _T < N_ }, _Xτ_ = 0 on { _N < T_ } gives 

**==> picture [84 x 10] intentionally omitted <==**

Letting _M_ →∞ shows _Px_ ( _N <_ ∞) = 1, so the chain is recurrent. 

**Remark.** There is another way of seeing that the _M/G/_ 1 queue is transient when _µ >_ 1. If we consider the customers who arrive during a person’s service time to be her children, then we get a branching process. Results in Section 5.3 imply that when _µ_ ≤ 1 the branching process dies out with probability 1 (i.e., the queue becomes empty), so the chain is recurrent. When _µ >_ 1, Theorem 5.3.9 implies _Px_ ( _T_ 0 _<_ ∞) = _ρ[x]_ , where _ρ_ is the unique fixed point ∈ (0 _,_ 1) of the function _ϕ_ ( _θ_ ) =[�][∞] _k_ =0 _[a][k][θ][k]_[.] 

The next result encapsulates the techniques we used for birth and death chains and the _M/G/_ 1 queue. 

**Theorem 6.4.8.** _Suppose S is irreducible, and ϕ_ ≥ 0 _with Exϕ_ ( _X_ 1) ≤ _ϕ_ ( _x_ ) _for x_ ∈ _/ F , a finite set, and ϕ_ ( _x_ ) →∞ _as x_ →∞ _, that is,_ { _x_ : _ϕ_ ( _x_ ) ≤ _M_ } _is finite for any M <_ ∞ _, then the chain is recurrent._ 

_Proof._ Let _τ_ = inf{ _n >_ 0 : _Xn_ ∈ _F_ }. Our assumptions imply that _Yn_ = _ϕ_ ( _Xn_ ∧ _τ_ ) is a supermartingale. Let _TM_ = inf{ _n >_ 0 : _Xn_ ∈ _F_ or _ϕ_ ( _Xn_ ) _> M_ }. Since { _x_ : _ϕ_ ( _x_ ) ≤ _M_ } is finite and the chain is irreducible, _TM <_ ∞ a.s. Using Theorem 5.7.6 now, we see that 

**==> picture [160 x 12] intentionally omitted <==**

since _ϕ_ ( _XTM_ ) ≥ _M_ when _TM < τ_ . Letting _M_ →∞, we see that _Px_ ( _τ <_ ∞) = 1 for all _x_ ∈ _/ F_ . So _Py_ ( _Xn_ ∈ _F_ i.o.) = 1 for all _y_ ∈ _S_ , and since _F_ is finite, _Py_ ( _Xn_ = _z_ i.o.) = 1 for some _z_ ∈ _F._ ■ 

**Exercise 6.4.7.** Show that if we replace “ _ϕ_ ( _x_ ) →∞” by “ _ϕ_ ( _x_ ) → 0” in the last theorem and assume that _ϕ_ ( _x_ ) _>_ 0 for _x_ ∈ _F_ , then we can conclude that the chain is transient. 

**Exercise 6.4.8.** Let _Xn_ be a birth and death chain with _pj_ − 1 _/_ 2 ∼ _C/j_ as _j_ →∞ and _qj_ = 1 − _pj_ . (i) Show that if we take _C <_ 1 _/_ 4, then we can pick _α >_ 0 so that _ϕ_ ( _x_ ) = _x[α]_ satisfies the hypotheses of Theorem 6.4.8. (ii) Show that when _C >_ 1 _/_ 4, we can take _α <_ 0 and apply Exercise 6.4.7. 

296 

_Markov Chains_ 

**Remark.** An advantage of the method of Exercise 6.4.8 over that of Example 6.4.6 is that it applies if we assume _Px_ (| _X_ 1 − _x_ | ≤ _M_ ) = 1 and _Ex_ ( _X_ 1 − _x_ ) ∼ 2 _C/x._ 

**Exercise 6.4.9.** _f_ is said to be **superharmonic** if _f_ ( _x_ ) ≥[�] _y[p]_[(] _[x, y]_[)] _[f]_[ (] _[y]_[),][or] equivalently _f_ ( _Xn_ ) is a supermartingale. Suppose _p_ is irreducible. Show that _p_ is recurrent if and only if every nonnegative superharmonic function is constant. 

**Exercise 6.4.10. M/M/** ∞ **queue.** Consider a telephone system with an infinite number of lines. Let _Xn_ = the number of lines in use at time _n_ , and suppose 

**==> picture [107 x 33] intentionally omitted <==**

where the _ξn,m_ are i.i.d. with _P_ ( _ξn,m_ = 1) = _p_ and _P_ ( _ξn,m_ = 0) = 1 − _p_ , and _Yn_ is an independent i.i.d. sequence of Poisson mean _λ_ r.v.’s. In words, for each conversation we flip a coin with probability _p_ of heads to see if it continues for another minute. Meanwhile, a Poisson mean _λ_ number of conversations start between time _n_ and _n_ + 1. Use Theorem 6.4.8 with _ϕ_ ( _x_ ) = _x_ to show that the chain is recurrent for any _p <_ 1. 

## **6.5 Stationary Measures** 

A measure _µ_ is said to be a **stationary measure** if 

**==> picture [107 x 24] intentionally omitted <==**

The last equation says _Pµ_ ( _X_ 1 = _y_ ) = _µ_ ( _y_ ). Using the Markov property and induction, it follows that _Pµ_ ( _Xn_ = _y_ ) = _µ_ ( _y_ ) for all _n_ ≥ 1. If _µ_ is a probability measure, we call _µ_ a **stationary distribution** , and it represents a possible equilibrium for the chain. That is, if _X_ 0 has distribution _µ_ , then so does _Xn_ for all _n_ ≥ 1. If we stretch our imagination a little, we can also apply this interpretation when _µ_ is an infinite measure. (When the total mass is finite, we can divide by _µ_ ( _S_ ) to get a stationary distribution.) Before getting into the theory, we consider some examples. 

**Example 6.5.1. Random walk.** _S_ = **Z** _[d]_ . _p_ ( _x, y_ ) = _f_ ( _y_ − _x_ ), where _f_ ( _z_ ) ≥ 0 and � _f_ ( _z_ ) = 1. In this case, _µ_ ( _x_ ) ≡ 1 is a stationary measure since 

**==> picture [143 x 24] intentionally omitted <==**

A transition probability that has[�] _x[p]_[(] _[x, y]_[)][ =][ 1 is called] **[ doubly stochastic]**[. This] is obviously a necessary and sufficient condition for _µ_ ( _x_ ) ≡ 1 to be a stationary measure. 

**Example 6.5.2. Asymmetric simple random walk.** _S_ = **Z** . 

**==> picture [207 x 10] intentionally omitted <==**

_6.5 Stationary Measures_ 

297 

By the last example, _µ_ ( _x_ ) ≡ 1 is a stationary measure. When _p_ ̸= _q_ , _µ_ ( _x_ ) = ( _p/q_ ) _[x]_ is a second one. To check this, we observe that 

**==> picture [281 x 24] intentionally omitted <==**

**==> picture [243 x 13] intentionally omitted <==**

**Example 6.5.3. The Ehrenfest chain.** _S_ = {0 _,_ 1 _, . . . , r_ } **.** 

**==> picture [209 x 11] intentionally omitted <==**

In this case, _µ_ ( _x_ ) = 2[−] _[r]_[�] _x[r]_ � is a stationary distribution. One can check this without pencil and paper by observing that _µ_ corresponds to flipping _r_ coins to determine which urn each ball is to be placed in, and the transitions of the chain correspond to picking a coin at random and turning it over. Alternatively, you can pick up your pencil and check that _µ_ ( _k_ + 1) _p_ ( _k_ + 1 _, k_ ) + _µ_ ( _k_ − 1) _p_ ( _k_ − 1 _, k_ ) = _µ_ ( _k_ ). 

## **Example 6.5.4. Birth and death chains.** _S_ = {0 _,_ 1 _,_ 2 _, . . ._ } 

**==> picture [231 x 11] intentionally omitted <==**

with _q_ 0 = 0 and _p_ ( _i, j_ ) = 0 otherwise. In this case, there is the measure 

**==> picture [75 x 32] intentionally omitted <==**

which has 

**==> picture [246 x 32] intentionally omitted <==**

Since _p_ ( _x, y_ ) = 0 when | _x_ − _y_ | _>_ 1, it follows that 

**==> picture [270 x 11] intentionally omitted <==**

Summing over _x_ gives 

**==> picture [107 x 24] intentionally omitted <==**

so (6.5.1) is stronger than being a stationary measure. (6.5.1) asserts that the amount of mass that moves from _x_ to _y_ in one jump is exactly the same as the amount that moves from _y_ to _x_ . A measure _µ_ that satisfies (6.5.1) is said to be a **reversible measure** . Since Examples 6.5.2 and 6.5.3 are birth and death chains, they have reversible measures. In Example 6.5.1 (random walks), _µ_ ( _x_ ) ≡ 1 is a reversible measure if and only if _p_ ( _x, y_ ) = _p_ ( _y, x_ ). 

The next exercise explains the name “reversible.” 

_Markov Chains_ 

298 

**Exercise 6.5.1.** Let _µ_ be a stationary measure and suppose _X_ 0 has “distribution” _µ_ . Then _Ym_ = _Xn_ − _m_ , 0 ≤ _m_ ≤ _n_ is a Markov chain with initial measure _µ_ and transition probability 

**==> picture [126 x 11] intentionally omitted <==**

_q_ is called the **dual transition probability** . If _µ_ is a reversible measure, then _q_ = _p._ 

**Exercise 6.5.2.** Find the stationary distribution for the Bernoulli-Laplace model of diffusion from Exercise 6.2.6. 

**Example 6.5.5. Random walks on graphs.** A graph is described by giving a countable set of vertices _S_ and an adjacency matrix _aij_ that has _aij_ = 1 if _i_ and _j_ are adjacent and 0 otherwise. To have an undirected graph with no loops, we suppose _aij_ = _aji_ and _aii_ = 0. If we suppose that 

**==> picture [221 x 26] intentionally omitted <==**

then _p_ is a transition probability that corresponds to picking an edge at random and jumping to the other end. It is clear from the definition that 

**==> picture [168 x 12] intentionally omitted <==**

so _µ_ is a reversible measure for _p_ . A little thought reveals that if we assume only that 

**==> picture [283 x 26] intentionally omitted <==**

the same conclusion is valid. This is the most general example because if _µ_ is a reversible measure for _p_ , we can let _aij_ = _µ_ ( _i_ ) _p_ ( _i, j_ ) _._ 

Reviewing the last five examples might convince you that most chains have reversible measures. This is a false impression. The _M/G/_ 1 queue has no reversible measures because if _x > y_ + 1, _p_ ( _x, y_ ) = 0 but _p_ ( _y, x_ ) _>_ 0. The renewal chain has similar problems. 

**Theorem 6.5.1.** _Suppose p is irreducible. A necessary and sufficient condition for the existence of a reversible measure is that (i) p_ ( _x, y_ ) _>_ 0 _implies p_ ( _y, x_ ) _>_ 0 _, and (ii) for any loop x_ 0 _, x_ 1 _, . . . , xn_ = _x_ 0 _with_[�] 1≤ _i_ ≤ _n[p]_[(] _[x][i][, x][i]_[−][1][)] _[ >]_[ 0] _[,]_ 

**==> picture [87 x 31] intentionally omitted <==**

_Proof._ To prove the necessity of this **cycle condition** , due to Kolmogorov, we note that irreducibility implies that any stationary measure has _µ_ ( _x_ ) _>_ 0 for all 

_6.5 Stationary Measures_ 

299 

_x_ , so (6.5.1) implies (i) holds. To check (ii), note that (6.5.1) implies that for the sequences considered above, 

**==> picture [152 x 32] intentionally omitted <==**

To prove sufficiency, fix _a_ ∈ _S_ , set _µ_ ( _a_ ) = 1, and if _x_ 0 = _a_ , _x_ 1 _, . . . , xn_ = _x_ is a sequence with[�] 1≤ _i_ ≤ _n[p]_[(] _[x][i][, x][i]_[−][1][)] _[ >]_[ 0 (irreducibility implies such a sequence will] exist), we let 

**==> picture [101 x 31] intentionally omitted <==**

The cycle condition guarantees that the last definition is independent of the path. To check (6.5.1) now, observe that if _p_ ( _y, x_ ) _>_ 0, then, adding _xn_ +1 = _y_ to the end of a path to _x_ , we have 

**==> picture [226 x 26] intentionally omitted <==**

Only special chains have reversible measures, but as the next result shows, many Markov chains have stationary measures. 

**Theorem 6.5.2.** _Let x be a recurrent state, and let T_ = inf{ _n_ ≥ 1 : _Xn_ = _x_ } _. Then_ 

**==> picture [238 x 34] intentionally omitted <==**

_defines a stationary measure._ 

_Proof._ This is called the “cycle trick.” The proof in words is simple. _µx_ ( _y_ ) is the expected number of visits to _y_ in {0 _, . . . , T_ − 1}. _µxp_ ( _y_ ) ≡[�] _µx_ ( _z_ ) _p_ ( _z, y_ ) is the expected number of visits to _y_ in {1 _, . . . , T_ }, which is = _µx_ ( _y_ ) since _XT_ = _X_ 0 = _x_ . See Figure 6.5 for a picture. 

**==> picture [179 x 115] intentionally omitted <==**

_Markov Chains_ 

300 

To translate this intuition into a proof, let _p_ ¯ _n_ ( _x, y_ ) = _Px_ ( _Xn_ = _y, T > n_ ) and use Fubini’s theorem to get 

**==> picture [192 x 33] intentionally omitted <==**

Case 1. _z_ ̸= _x._ 

**==> picture [275 x 46] intentionally omitted <==**

so[�][∞] _n_ =0 � _y[p]_[¯] _[n]_[(] _[x, y]_[)] _[p]_[(] _[y, z]_[)][ =][ �][∞] _n_ =0 _[p]_[¯] _[n]_[+][1][(] _[x, z]_[)][ =] _[ µ][x]_[(] _[z]_[) since] _[p]_[¯][0][(] _[x, z]_[)][ =][ 0] _[.]_ Case 2. _z_ = _x._ 

**==> picture [336 x 26] intentionally omitted <==**

so[�][∞] _n_ =0 � _y[p]_[¯] _[n]_[(] _[x, y]_[)] _[p]_[(] _[y, x]_[)][ =][ �][∞] _n_ =0 _[P][x]_[(] _[T]_[=] _[ n]_[ +][ 1)][ =][ 1][ =] _[ µ][x]_[(] _[x]_[) since by defi-] nition _Px_ ( _T_ = 0) = 0 _._ ■ 

**Remark.** If _x_ is transient, then we have _µxp_ ( _z_ ) ≤ _µx_ ( _z_ ) with equality for all _z_ ̸= _x._ 

**Technical note.** To show that we are not cheating, we should prove that _µx_ ( _y_ ) _<_ ∞ for all _y_ . First, observe that _µxp_ = _µx_ implies _µxp[n]_ = _µx_ for all _n_ ≥ 1, and _µx_ ( _x_ ) = 1, so if _p[n]_ ( _y, x_ ) _>_ 0, then _µx_ ( _y_ ) _<_ ∞. Since the last result is true for all _n_ , we see that _µx_ ( _y_ ) _<_ ∞ whenever _ρyx >_ 0, but this is good enough. By Theorem 6.4.3, when _x_ is recurrent, _ρxy >_ 0 implies _ρyx >_ 0, and it follows from the argument above that _µx_ ( _y_ ) _<_ ∞. If _ρxy_ = 0, then _µx_ ( _y_ ) = 0. 

**Exercise 6.5.3.** Use the construction in the proof of Theorem 6.5.2 to show that _µ_ ( _j_ ) =[�] _k_ ≥ _j[f][k]_[+][1][defines][a][stationary][measure][for][the][renewal][chain][(Example] 6.2.3). 

Theorem 6.5.2 allows us to construct a stationary measure for each closed set of recurrent states. Conversely, we have: 

**Theorem 6.5.3.** _If p is irreducible and recurrent (i.e., all states are) then the stationary measure is unique up to constant multiples._ 

_Proof._ Let _ν_ be a stationary measure and let _a_ ∈ _S._ 

**==> picture [247 x 26] intentionally omitted <==**

_6.5 Stationary Measures_ 

301 

Using the last identity to replace _ν_ ( _y_ ) on the right-hand side, 

**==> picture [214 x 61] intentionally omitted <==**

**==> picture [225 x 31] intentionally omitted <==**

Continuing in the obvious way, we get 

**==> picture [218 x 52] intentionally omitted <==**

The last term is ≥ 0. Letting _n_ →∞ gives _ν_ ( _z_ ) ≥ _ν_ ( _a_ ) _µa_ ( _z_ ), where _µa_ is the measure defined in Theorem 6.5.2 for _x_ = _a_ . It follows from Theorem 6.5.2 that _µa_ is a stationary distribution with _µa_ ( _a_ ) = 1. (Here we are summing from 1 to _T_ rather than from 0 to _T_ − 1 _._ ) To turn the ≥ in the last equation into =, we observe 

**==> picture [316 x 24] intentionally omitted <==**

Since _ν_ ( _x_ ) ≥ _ν_ ( _a_ ) _µa_ ( _x_ ) and the left- and right-hand sides are equal, we must have _ν_ ( _x_ ) = _ν_ ( _a_ ) _µa_ ( _x_ ) whenever _p[n]_ ( _x, a_ ) _>_ 0. Since _p_ is irreducible, it follows that _ν_ ( _x_ ) = _ν_ ( _a_ ) _µa_ ( _x_ ) for all _x_ ∈ _S_ , and the proof is complete. ■ 

Theorems 6.5.2 and 6.5.3 make a good team. The first result gives us a formula for a stationary distribution we call _µx_ , and the second shows it is unique up to constant multiples. Together they allow us to derive a lot of formulas. 

**Exercise 6.5.4.** Let _wxy_ = _Px_ ( _Ty < Tx_ ). Show that _µx_ ( _y_ ) = _wxy/wyx_ . 

**Exercise 6.5.5.** Show that if _p_ is irreducible and recurrent, then 

**==> picture [90 x 11] intentionally omitted <==**

**Exercise 6.5.6.** Use Theorems 6.5.2 and 6.5.3 to show that for simple random walk, (i) the expected number of visits to _k_ between successive visits to 0 is 1 for all _k_ , and (ii) if we start from _k_ , the expected number of visits to _k_ before hitting 0 is 2 _k_ . 

_Markov Chains_ 

302 

**Exercise 6.5.7. Another proof of Theorem 6.5.3.** Suppose _p_ is irreducible and recurrent and let _µ_ be the stationary measure constructed in Theorem 6.5.2. _µ_ ( _x_ ) _>_ 0 for all _x_ , and 

**==> picture [146 x 10] intentionally omitted <==**

defines a “dual” transition probability. (See Exercise 6.5.1.) (i) Show that _q_ is irreducible and recurrent. (ii) Suppose _ν_ ( _y_ ) ≥[�] _x[ν]_[(] _[x]_[)] _[p]_[(] _[x, y]_[) (i.e,] _[ ν]_[ is an] **[ excessive] measure** ) and let _h_ ( _x_ ) = _ν_ ( _x_ ) _/µ_ ( _x_ ). Verify that _h_ ( _y_ ) ≥[�] _q_ ( _y, x_ ) _h_ ( _x_ ) and use Exercise 6.4.9 to conclude that _h_ is constant, that is, _ν_ = _cµ_ . 

**Remark.** The last result is stronger than Theorem 6.5.3 since it shows that in the recurrent case any excessive measure is a constant multiple of one stationary measure. The remark after the proof of Theorem 6.5.3 shows that if _p_ is irreducible and transient, there is an excessive measure for each _x_ ∈ _S._ 

Having examined the existence and uniqueness of stationary measures, we turn our attention now to **stationary distributions** , that is, probability measures _π_ with _πp_ = _π_ . Stationary measures may exist for transient chains, such as, random walks in _d_ ≥ 3, but 

**Theorem 6.5.4.** _If there is a stationary distribution, then all states y that have π_ ( _y_ ) _>_ 0 _are recurrent._ 

_Proof._ Since _πp[n]_ = _π_ , Fubini’s theorem implies 

**==> picture [174 x 31] intentionally omitted <==**

when _π_ ( _y_ ) _>_ 0. Using Theorem 6.4.2 now gives 

**==> picture [255 x 48] intentionally omitted <==**

since _ρxy_ ≤ 1 and _π_ is a probability measure. So _ρyy_ = 1 _._ 

**Theorem 6.5.5.** _If p is irreducible and has stationary distribution π, then_ 

**==> picture [70 x 11] intentionally omitted <==**

**Remark.** Recycling Chung’s quote regarding Theorem 5.5.8, we note that the proof will make _π_ ( _x_ ) = 1 _/ExTx_ obvious, but it seems incredible that 

**==> picture [118 x 29] intentionally omitted <==**

_6.5 Stationary Measures_ 

303 

_Proof._ Irreducibility implies _π_ ( _x_ ) _>_ 0 so all states are recurrent by Theorem 6.5.4. From Theorem 6.5.2, 

**==> picture [148 x 32] intentionally omitted <==**

defines a stationary measure with _µx_ ( _x_ ) = 1, and Fubini’s theorem implies 

**==> picture [163 x 32] intentionally omitted <==**

By Theorem 6.5.3, the stationary measure is unique up to constant multiples, so _π_ ( _x_ ) = _µx_ ( _x_ ) _/ExTx_ . Since _µx_ ( _x_ ) = 1 by definition, the desired result follows. ■ 

**Exercise 6.5.8.** Compute the expected number of moves it takes a knight to return to its initial position if it starts in a corner of the chessboard, assuming there are no other pieces on the board, and each time it chooses a move at random from its legal moves. (Note: A chessboard is {0 _,_ 1 _, . . . ,_ 7}[2] . A knight’s move is _L_ -shaped; two steps in one direction followed by one step in a perpendicular direction.) 

If a state _x_ has _ExTx <_ ∞, it is said to be **positive recurrent** . A recurrent state with _ExTx_ = ∞ is said to be **null recurrent** . Theorem 6.6.1 will explain these names. The next result helps us identify positive recurrent states. 

**Theorem 6.5.6.** _If p is irreducible, then the following are equivalent:_ 

_(i) Some x is positive recurrent._ 

_(ii) There is a stationary distribution._ 

_(iii) All states are positive recurrent._ 

_Proof. (i) implies (ii)._ If _x_ is positive recurrent then 

**==> picture [171 x 32] intentionally omitted <==**

defines a stationary distribution. 

_(ii) implies (iii)._ Theorem 6.5.5 implies _π_ ( _y_ ) = 1 _/EyTy_ , and irreducibility tells us _π_ ( _y_ ) _>_ 0 for all _y_ , so _EyTy <_ ∞. 

_(iii) implies (i)._ Trivial. ■ 

**Exercise 6.5.9.** Suppose _p_ is irreducible and positive recurrent. Then _ExTy <_ ∞ for all _x, y._ 

**Exercise 6.5.10.** Suppose _p_ is irreducible and has a stationary measure _µ_ with � _x[µ]_[(] _[x]_[)][ = ∞][. Then] _[ p]_[ is not positive recurrent.] 

_Markov Chains_ 

304 

Theorem 6.5.6 shows that being positive recurrent is a **class property** . If it holds for one state in an irreducible set, then it is true for all. Turning to our examples, since _µ_ ( _x_ ) ≡ 1 is a stationary measure, Exercise 6.5.10 implies that random walks (Example 6.5.1) are never positive recurrent. Random walks on graphs (Example 6.5.5) are irreducible if and only if the graph is connected. Since _µ_ ( _i_ ) ≥ 1 in the connected case, we have positive recurrence if and only if the graph is finite. The Ehrenfest chain (Example 6.5.3) is positive recurrent. To see this, note that the state space is finite, so there is a stationary distribution, and the conclusion follows from Theorem 6.5.4. A renewal chain is irreducible if { _k_ : _fk >_ 0} is unbounded (see Example 6.4.3); it is positive recurrent (i.e., all the states are) if and only if _E_ 0 _T_ 0 =[�] _kfk <_ ∞. 

Birth and death chains (Example 6.5.4) have a stationary distribution if and only if 

**==> picture [83 x 32] intentionally omitted <==**

By Theorem 6.4.7, the chain is recurrent if and only if 

**==> picture [74 x 33] intentionally omitted <==**

When _pj_ = _p_ and _qj_ = (1 − _p_ ) for _j_ ≥ 1, there is a stationary distribution if and only if _p <_ 1 _/_ 2, and the chain is transient when _p >_ 1 _/_ 2. In Section 6.4, we probed the boundary between recurrence and transience by looking at examples with _pj_ = 1 _/_ 2 + _ϵj_ , where _ϵj_ ∼ _C j_[−] _[α]_ as _j_ →∞ and _C, α_ ∈ (0 _,_ ∞). Since _ϵj_ ≥ 0 and hence _pj_ −1 _/qj_ ≥ 1 for large _j_ , none of these chains have stationary distributions. If we look at chains with _pj_ = 1 _/_ 2 − _ϵj_ , then all we have done is interchange the roles of _p_ and _q_ , and results from the last section imply that the chain is positive recurrent when _α <_ 1, or _α_ = 1 and _C >_ 1 _/_ 4 _._ 

**Example 6.5.6.** _M/G/_ 1 **queue.** Let _µ_ =[�] _kak_ be the mean number of customers who arrive during one service time. In Example 6.4.7, we showed that the chain is recurrent if and only if _µ_ ≤ 1. We will now show that the chain is positive recurrent if and only if _µ <_ 1. First, suppose that _µ <_ 1. When _Xn >_ 0, the chain behaves like a random walk that has jumps with mean _µ_ − 1, so if _N_ = inf{ _n_ ≥ 0 : _Xn_ = 0}, then _XN_ ∧ _n_ − ( _µ_ − 1)( _N_ ∧ _n_ ) is a martingale. If _X_ 0 = _x >_ 0, then the martingale property implies 

**==> picture [250 x 10] intentionally omitted <==**

since _XN_ ∧ _n_ ≥ 0, and it follows that _ExN_ ≤ _x/_ (1 − _µ_ ). 

305 

_6.5 Stationary Measures_ 

To prove that there is equality, observe that _Xn_ decreases by at most 1 each time and for _x_ ≥ 1, _ExTx_ −1 = _E_ 1 _T_ 0, so _ExN_ = _cx_ . To identify the constant, observe that 

**==> picture [103 x 32] intentionally omitted <==**

so _c_ = 1 + _µc_ and _c_ = 1 _/_ (1 − _µ_ ). If _X_ 0 = 0 then _p_ (0 _,_ 0) = _a_ 0 + _a_ 1 and _p_ (0 _, k_ − 1) = _ak_ for _k_ ≥ 2. By considering what happens on the first jump, we see that (the first term may look wrong, but recall _k_ − 1 = 0 when _k_ = 1) 

**==> picture [275 x 31] intentionally omitted <==**

This shows that the chain is positive recurrent if _µ <_ 1. To prove the converse, observe that the arguments above show that if _E_ 0 _T_ 0 _<_ ∞ then _EkN <_ ∞ for all _k_ , _EkN_ = _ck_ , and _c_ = 1 _/_ (1 − _µ_ ), which is impossible if _µ_ ≥ 1. 

The last result when combined with Theorem 6.5.2 and 6.5.5 allows us to conclude that the stationary distribution has _π_ (0) = (1 − _µ_ ) _/a_ 0. This may not seem like much, but the equations in _πp_ = _π_ are 

**==> picture [140 x 10] intentionally omitted <==**

**==> picture [197 x 30] intentionally omitted <==**

or, in general, for _j_ ≥ 1, 

**==> picture [101 x 34] intentionally omitted <==**

The equations have a “triangular” form, so knowing _π_ (0), we can solve for _π_ (1) _, π_ (2) _, . . ._ The first expression, 

**==> picture [138 x 11] intentionally omitted <==**

is simple, but the formulas get progressively messier, and there is no nice closed-form solution. 

**Exercise 6.5.11.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. with _P_ ( _ξm_ = _k_ ) = _ak_ +1 for _k_ ≥−1, let _Sn_ = _x_ + _ξ_ 1 + · · · + _ξn_ , where _x_ ≥ 0, and let 

**==> picture [104 x 27] intentionally omitted <==**

(6.2.1) shows that _Xn_ has the same distribution as the _M/G/_ 1 queue starting from _X_ 0 = _x_ . Use this representation to conclude that if _µ_ =[�] _kak <_ 1, then as _n_ →∞, 

**==> picture [229 x 24] intentionally omitted <==**

and hence _π_ (0) = (1 − _µ_ ) _/a_ 0 as proved above. 

306 

_Markov Chains_ 

**Example 6.5.7.** _M/M/_ ∞ **queue** . In this chain, introduced in Exercise 6.4.10, 

**==> picture [107 x 33] intentionally omitted <==**

where _ξn,m_ are i.i.d. Bernoulli with mean _p_ and _Yn_ +1 is an independent Poisson mean _λ_ . It follows from properties of the Poisson distribution that if _Xn_ is Poisson with mean _µ_ , then _Xn_ +1 is Poisson with mean _µp_ + _λ_ . Setting _µ_ = _µp_ + _λ_ , we find that a Poisson distribution with mean _µ_ = _λ/_ (1 − _p_ ) is a stationary distribution. 

There is a general result that handles Examples 6.5.6 and 6.5.7 and is useful in a number of other situations. This will be developed in the next two exercises. 

**Exercise 6.5.12.** Let _Xn_ ≥ 0 be a Markov chain and suppose _ExX_ 1 ≤ _x_ − _ϵ_ for _x > K_ , where _ϵ >_ 0. Let _Yn_ = _Xn_ + _nϵ_ and _τ_ = inf{ _n_ : _Xn_ ≤ _K_ }. _Yn_ ∧ _τ_ is a positive supermartingale, and the optional stopping theorem implies _Exτ_ ≤ _x/ϵ_ . 

**Exercise 6.5.13.** Suppose that _Xn_ has state space {0 _,_ 1 _,_ 2 _, . . ._ }, the conditions of the last exercise hold when _K_ = 0, and _E_ 0 _X_ 1 _<_ ∞. Then 0 is positive recurrent. We leave it to the reader to formulate and prove a similar result when _K >_ 0. 

## To close the section, we will give a self-contained proof of 

**Theorem 6.5.7.** _If p is irreducible and has a stationary distribution π, then any other stationary measure is a multiple of π._ 

**Remark.** This result is a consequence of Theorems 6.5.4 and Theorem 6.5.3, but we find the method of proof amusing. 

_Proof._ Since _p_ is irreducible, _π_ ( _x_ ) _>_ 0 for all _x_ . Let _ϕ_ be a concave function that is bounded on (0 _,_ ∞), for example, _ϕ_ ( _x_ ) = _x/_ ( _x_ + 1). Define the **entropy** of _µ_ by 

**==> picture [125 x 31] intentionally omitted <==**

The reason for the name will become clear during the proof. 

**==> picture [360 x 73] intentionally omitted <==**

since _ϕ_ is concave, and _ν_ ( _x_ ) = _π_ ( _x_ ) _p_ ( _x, y_ ) _/π_ ( _y_ ) is a probability distribution. Since the _π_ ( _y_ )’s cancel and[�] _y[p]_[(] _[x, y]_[)][ =][ 1, the last expression][ =] _[ E]_[(] _[µ]_[), and we] 

_6.6 Asymptotic Behavior_ 

307 

have shown _E_ ( _µp_ ) ≥ _E_ ( _µ_ ), that is, the entropy of an arbitrary initial measure _µ_ is increased by an application of _p._ 

If _p_ ( _x, y_ ) _>_ 0 for all _x_ and _y_ , and _µp_ = _µ_ , it follows that _µ_ ( _x_ ) _/π_ ( _x_ ) must be constant, for otherwise there would be strict inequality in the application of Jensen’s inequality. To get from the last special case to the general result, observe that if _p_ is irreducible, 

**==> picture [195 x 31] intentionally omitted <==**

and _µp_ = _µ_ implies _µ_ ¯ _p_ = _µ_ . 

**==> picture [9 x 7] intentionally omitted <==**

## **6.6 Asymptotic Behavior** 

The first topic in this section is to investigate the asymptotic behavior of _p[n]_ ( _x, y_ ). If _y_ is transient,[�] _n[p][n]_[(] _[x, y]_[)] _[ <]_[ ∞][, so] _[ p][n]_[(] _[x, y]_[)][ →][0 as] _[ n]_[ →∞][. To deal with the] recurrent states, we let 

**==> picture [92 x 32] intentionally omitted <==**

be the number of visits to _y_ by time _n_ . 

**Theorem 6.6.1.** _Suppose y is recurrent. For any x_ ∈ _S, as n_ →∞ 

**==> picture [147 x 27] intentionally omitted <==**

_Here_ 1 _/_ ∞= 0 _._ 

_Proof._ Suppose first that we start at _y_ . Let _R_ ( _k_ ) = min{ _n_ ≥ 1 : _Nn_ ( _y_ ) = _k_ } = the time of the _k_ th return to _y_ . Let _tk_ = _R_ ( _k_ ) − _R_ ( _k_ − 1), where _R_ (0) = 0. Since we have assumed _X_ 0 = _y_ , _t_ 1 _, t_ 2 _, . . ._ are i.i.d. and the strong law of large numbers implies 

**==> picture [116 x 12] intentionally omitted <==**

Since _R_ ( _Nn_ ( _y_ )) ≤ _n < R_ ( _Nn_ ( _y_ ) + 1) _,_ 

**==> picture [220 x 26] intentionally omitted <==**

Letting _n_ →∞, and recalling _Nn_ ( _y_ ) →∞ a.s. since _y_ is recurrent, we have 

**==> picture [111 x 23] intentionally omitted <==**

To generalize now to _x_ ̸= _y_ , observe that if _Ty_ = ∞ then _Nn_ ( _y_ ) = 0 for all _n_ , and hence 

**==> picture [132 x 11] intentionally omitted <==**

_Markov Chains_ 

308 

The strong Markov property implies that conditional on { _Ty <_ ∞}, _t_ 2 _, t_ 3 _, . . ._ are i.i.d. and have _Px_ ( _tk_ = _n_ ) = _Py_ ( _Ty_ = _n_ ), so 

**==> picture [255 x 12] intentionally omitted <==**

Repeating the proof for the case _x_ = _y_ shows 

**==> picture [193 x 12] intentionally omitted <==**

and combining this with the result for { _Ty_ = ∞} completes the proof. ■ 

**Remark.** Theorem 6.6.1 should help explain the terms positive and null recurrent. If we start from _x_ , then in the first case the asymptotic fraction of time spent at _x_ is positive and in the second case it is 0. 

Since 0 ≤ _Nn_ ( _y_ ) _/n_ ≤ 1, it follows from the bounded convergence theorem that _ExNn_ ( _y_ ) _/n_ → _Ex_ (1{ _Ty <_ ∞} _/EyTy_ ), so 

**==> picture [243 x 31] intentionally omitted <==**

The last result was proved for recurrent _y_ but also holds for transient _y_ , since in that case, _EyTy_ = ∞, and the limit is 0, since[�] _m[p][m]_[(] _[x, y]_[)] _[ <]_[ ∞] _[.]_ 

(6.6.1) shows that the sequence _p[n]_ ( _x, y_ ) always converges in the Cesaro sense. The next example shows that _p[n]_ ( _x, y_ ) need not converge. 

## **Example 6.6.1.** 

**==> picture [259 x 28] intentionally omitted <==**

A similar problem also occurs in the Ehrenfest chain. In that case, if _X_ 0 is even, then _X_ 1 is odd, _X_ 2 is even, _. . ._ so _p[n]_ ( _x, x_ ) = 0 unless _n_ is even. It is easy to construct examples with _p[n]_ ( _x, x_ ) = 0 unless _n_ is a multiple of 3 or 17 or _. . ._ 

Theorem 6.6.4 below will show that this “periodicity” is the only thing that can prevent the convergence of the _p[n]_ ( _x, y_ ). First, we need a definition and two preliminary results. Let _x_ be a recurrent state, let _Ix_ = { _n_ ≥ 1 : _p[n]_ ( _x, x_ ) _>_ 0}, and let _dx_ be the greatest common divisor of _Ix_ . _dx_ is called the **period** of _x_ . The first result says that the period is a class property. 

**==> picture [179 x 11] intentionally omitted <==**

_Proof._ Let _K_ and _L_ be such that _p[K]_ ( _x, y_ ) _>_ 0 and _p[L]_ ( _y, x_ ) _>_ 0. ( _x_ is recurrent, so _ρyx >_ 0 _._ ) 

**==> picture [163 x 12] intentionally omitted <==**

_6.6 Asymptotic Behavior_ 

309 

so _dy_ divides _K_ + _L_ , abbreviated _dy_ |( _K_ + _L_ ). Let _n_ be such that _p[n]_ ( _x, x_ ) _>_ 0 _._ 

**==> picture [210 x 13] intentionally omitted <==**

so _dy_ |( _K_ + _n_ + _L_ ), and hence _dy_ | _n_ . Since _n_ ∈ _Ix_ is arbitrary, _dy_ | _dx_ . Interchanging the roles of _y_ and _x_ gives _dx_ | _dy_ , and hence _dx_ = _dy._ ■ 

If a chain is irreducible and _dx_ = 1, it is said to be aperiodic. The easiest way to check this is to find a state with _p_ ( _x, x_ ) _>_ 0. The _M/G/_ 1 queue has _ak >_ 0 for all _k_ ≥ 0, so it has this property. The renewal chain is aperiodic if _g.c.d._ { _k_ : _fk >_ 0} = 1. 

**==> picture [250 x 11] intentionally omitted <==**

_Proof by example._ Suppose 4 _,_ 7 ∈ _Ix_ . _p[m]_[+] _[n]_ ( _x, x_ ) ≥ _p[m]_ ( _x, x_ ) _p[n]_ ( _x, x_ ), so _Ix_ is closed under addition, that is, if _m, n_ ∈ _Ix_ , then _m_ + _n_ ∈ _Ix_ . A little calculation shows that in the example 

**==> picture [276 x 10] intentionally omitted <==**

so the result is true with _m_ 0 = 18. (Once _Ix_ contains four consecutive integers, it will contain all the rest.) 

_Proof._ Our first goal is to prove that _Ix_ contains two consecutive integers. Let _n_ 0, _n_ 0 + _k_ ∈ _Ix_ . If _k_ = 1, we are done. If not, then since the greatest common divisor of _Ix_ is 1, there is an _n_ 1 ∈ _Ix_ so that _k_ is not a divisor of _n_ 1. Write _n_ 1 = _mk_ + _r_ with 0 _< r < k_ . Since _Ix_ is closed under addition, ( _m_ + 1)( _n_ 0 + _k_ ) _>_ ( _m_ + 1) _n_ 0 + _n_ 1 are both in _Ix_ . Their difference is 

**==> picture [124 x 10] intentionally omitted <==**

Repeating the last argument (at most _k_ times), we eventually arrive at a pair of consecutive integers _N, N_ + 1 ∈ _Ix_ . It is now easy to show that the result holds for _m_ 0 = _N_[2] . Let _m_ ≥ _N_[2] and write _m_ − _N_[2] = _kN_ + _r_ with 0 ≤ _r < N_ . Then _m_ = _r_ + _N_[2] + _kN_ = _r_ (1 + _N_ ) + ( _N_ − _r_ + _k_ ) _N_ ∈ _Ix_ . ■ 

**Theorem 6.6.4. Convergence theorem.** _Suppose p is irreducible, aperiodic (i.e., all states have dx_ = 1) _, and has stationary distribution π. Then, as n_ →∞ _, p[n]_ ( _x, y_ ) → _π_ ( _y_ ) _._ 

_Proof._ Let _S_[2] = _S_ × _S_ . Define a transition probability _p_ ¯ on _S_ × _S_ by 

**==> picture [179 x 11] intentionally omitted <==**

that is, each coordinate moves independently. Our first step is to check that _p_ ¯ is irreducible. This may seem like a silly thing to do first, but this is the only step that requires aperiodicity. Since _p_ is irreducible, there are _K, L_ , so that 

_Markov Chains_ 

310 

_p[K]_ ( _x_ 1 _, x_ 2) _>_ 0 and _p[L]_ ( _y_ 1 _, y_ 2) _>_ 0. From Lemma 6.6.3, it follows that if _M_ is large, _p[L]_[+] _[M]_ ( _x_ 2 _, x_ 2) _>_ 0 and _p[K]_[+] _[M]_ ( _y_ 2 _, y_ 2) _>_ 0, so 

**==> picture [137 x 13] intentionally omitted <==**

Our second step is to observe that since the two coordinates are independent, _π_ ¯ ( _a, b_ ) = _π_ ( _a_ ) _π_ ( _b_ ) defines a stationary distribution for _p_ ¯, and Theorem 6.5.4 implies that for _p_ ¯ all states are recurrent. Let ( _Xn, Yn_ ) denote the chain on _S_ × _S_ , and let _T_ be the first time that this chain hits the diagonal {( _y, y_ ) : _y_ ∈ _S_ }. Let _T_ ( _x,x_ ) be the hitting time of ( _x, x_ ). Since _p_ ¯ is irreducible and recurrent, _T_ ( _x,x_ ) _<_ ∞ a.s. and hence _T <_ ∞ a.s. The final step is to observe that on { _T_ ≤ _n_ }, the two coordinates _Xn_ and _Yn_ have the same distribution. By considering the time and place of the first intersection and then using the Markov property, 

**==> picture [311 x 132] intentionally omitted <==**

To finish up, we observe that 

**==> picture [243 x 31] intentionally omitted <==**

**==> picture [286 x 11] intentionally omitted <==**

**==> picture [311 x 11] intentionally omitted <==**

and summing over _y_ gives 

**==> picture [199 x 25] intentionally omitted <==**

Ifwe let _X_ 0 = _x_ and let _Y_ 0 have the stationary distribution _π_ ,then _Yn_ has distribution _π_ , and it follows that 

**==> picture [184 x 25] intentionally omitted <==**

proving the desired result. If we recall the definition of the total variation distance given in Section 3.6, the last conclusion can be written as 

**==> picture [259 x 11] intentionally omitted <==**

_6.6 Asymptotic Behavior_ 

311 

At first glance, it may seem strange to prove the convergence theorem by running independent copies of the chain. An approach that is slightly more complicated but explains better what is happening is to define 

**==> picture [281 x 47] intentionally omitted <==**

In words, the two coordinates move independently until they hit and then move together. It is easy to see from the definition that each coordinate is a copy of the original process. If _T_[′] is the hitting time of the diagonal for the new chain ( _Xn_[′] _[, Y]_[ ′] _n_[),] then _Xn_[′][=] _[ Y] n_[ ′][on] _[ T]_[ ′][≤] _[n]_[, so it is clear that] 

**==> picture [279 x 25] intentionally omitted <==**

On the other hand, _T_ and _T_[′] have the same distribution, so _P_ ( _T_[′] _> n_ ) → 0, and the conclusion follows as before. The technique used in the last proof is called **coupling** . Generally, this term refers to building two sequences _Xn_ and _Yn_ on the same space to conclude that _Xn_ converges in distribution by showing _P_ ( _Xn_ ̸= _Yn_ ) → 0, or more generally, that for some metric _ρ_ , _ρ_ ( _Xn, Yn_ ) → 0 in probability. 

## _Finite State Space_ 

The convergence theorem is much easier when the state space is finite. 

**Exercise 6.6.1.** Show that if _S_ is finite and _p_ is irreducible and aperiodic, then there is an _m_ so that _p[m]_ ( _x, y_ ) _>_ 0 for all _x, y_ . 

**Exercise 6.6.2.** Show that if _S_ is finite, _p_ is irreducible and aperiodic, and _T_ is the coupling time defined in the proof of Theorem 6.6.4 then _P_ ( _T > n_ ) ≤ _Cr[n]_ for some _r <_ 1 and _C <_ ∞. So the convergence to equilibrium occurs exponentially rapidly in this case. Hint: First consider the case in which _p_ ( _x, y_ ) _>_ 0 for all _x_ and _y_ and reduce the general case to this one by looking at a power of _p._ 

**Exercise 6.6.3.** For any transition matrix _p_ , define 

**==> picture [160 x 29] intentionally omitted <==**

The 1 _/_ 2 is there because for any _i_ and _j_ we can define r.v.’s _X_ and _Y_ so that _P_ ( _X_ = _k_ ) = _p[n]_ ( _i, k_ ), _P_ ( _Y_ = _k_ ) = _p[n]_ ( _j, k_ ), and 

**==> picture [194 x 25] intentionally omitted <==**

_Markov Chains_ 

312 

Show that _αm_ + _n_ ≤ _αnαm_ . Here you may find that the coupling interpretation may help you from getting lost in the algebra. Using Lemma 2.6.1, we can conclude that 

**==> picture [114 x 24] intentionally omitted <==**

so if _αm <_ 1 for some _m_ , it approaches 0 exponentially fast. 

As the last two exercises show, Markov chains on finite state spaces converge exponentially fast to their stationary distributions. In applications, however, it is important to have rates of convergence. The next two problems are a taste of an exciting research area. 

**Example 6.6.2. Shuffling cards.** The state of a deck of _n_ cards can be represented by a permutation, _π_ ( _i_ ) giving the location of the _i_ th card. Consider the following method of mixing the deck up. The top card is removed and inserted under one of the _n_ − 1 cards that remain. I claim that by following the bottom card of the deck, we can see that it takes about _n_ log _n_ moves to mix up the deck. This card stays at the bottom until the first time ( _T_ 1) a card is inserted below it. It is easy to see that when the _k_ th card is inserted below the original bottom card (at time _Tk_ ), all _k_ ! arrangements of the cards below are equally likely, so at time _τn_ = _Tn_ −1 + 1 all _n_ ! arrangements are equally likely. If we let _T_ 0 = 0 and _tk_ = _Tk_ − _Tk_ −1 for 1 ≤ _k_ ≤ _n_ − 1, then these r.v.’s are independent, and _tk_ has a geometric distribution with success probability _k/_ ( _n_ − 1). These waiting times are the same as the ones in the coupon collector’s problem (Example 2.2.3), so _τn/_ ( _n_ log _n_ ) → 1 in probability as _n_ →∞. For more on card shuffling, see Aldous and Diaconis (1986). 

**Example 6.6.3. Random walk on the hypercube.** Consider {0 _,_ 1} _[d]_ as a graph with edges connecting each pair of points that differ in only one coordinate. Let _Xn_ be a random walk on {0 _,_ 1} _[d]_ that stays put with probability 1 _/_ 2 and jumps to one of its _d_ neighbors with probability 1 _/_ 2 _d_ each. Let _Yn_ be another copy of the chain in which _Y_ 0 (and hence _Yn_ , _n_ ≥ 1) is uniformly distributed on {0 _,_ 1} _[d]_ . We construct a coupling of _Xn_ and _Yn_ by letting _U_ 1 _, U_ 2 _, . . ._ be i.i.d. uniform on {1 _,_ 2 _, . . . , d_ }, and letting _V_ 1 _, V_ 2 _, . . ._ be independent i.i.d. uniform on {0 _,_ 1} At time _n_ , the _Un_ th coordinates of _X_ and _Y_ are each set equal to _Vn_ . The other coordinates are unchanged. Let _Td_ = inf{ _m_ : { _U_ 1 _, . . . , Um_ } = {1 _,_ 2 _, . . . , d_ }}. When _n_ ≥ _Td_ , _Xn_ = _Yn_ . Results for the coupon collector’s problem (Example 2.2.3) show that _Td/_ ( _d_ log _d_ ) → 1 in probability as _d_ →∞. 

## _**Exercises**_ 

**6.6.4. Strong law for additive functionals.** Suppose _p_ is irreducible and has stationary distribution _π_ . Let _f_ be a function that has[�] | _f_ ( _y_ )| _π_ ( _y_ ) _<_ ∞. Let _Tx[k]_ 

_x_ 

_6.6 Asymptotic Behavior_ 

313 

be the time of the _k_ th return to _x_ . (i) Show that 

**==> picture [266 x 15] intentionally omitted <==**

**==> picture [277 x 15] intentionally omitted <==**

**==> picture [214 x 33] intentionally omitted <==**

(iii) Show that max1≤ _m_ ≤ _n Vm_[|] _[f]_[ |] _[/n]_[ →][0 and conclude] 

**==> picture [187 x 33] intentionally omitted <==**

for any initial distribution _µ_ . 

**6.6.5. Central limit theorem for additive functionals.** Suppose in addition to the conditions in the Exercise 6.6.4 that[�] _f_ ( _y_ ) _π_ ( _y_ ) = 0, and _Ex_ ( _Vk_[|] _[f]_[ |][)][2] _[<]_[ ∞][. (i) Use] the random index central limit theorem (Exercise 3.4.6) to conclude that for any initial distribution _µ_ , 

**==> picture [133 x 34] intentionally omitted <==**

(ii) Show that max1≤ _m_ ≤ _n Vm_[|] _[f]_[ |] _[/]_[√] _n_ → 0 in probability and conclude 

**==> picture [148 x 31] intentionally omitted <==**

**6.6.6. Ratio limit theorems.** Theorem 6.6.1 does not say much in the null recurrent case. To get a more informative limit theorem, suppose that _y_ is recurrent and _m_ is the (unique up to constant multiples) stationary measure on _Cy_ = { _z_ : _ρyz >_ 0}. Let _Nn_ ( _z_ ) = |{ _m_ ≤ _n_ : _Xn_ = _z_ }|. Break up the path at successive returns to _y_ and show that _Nn_ ( _z_ ) _/Nn_ ( _y_ ) → _m_ ( _z_ ) _/m_ ( _y_ ) _Px_ -a.s. for all _x, z_ ∈ _Cy._ Note that _n_ → _Nn_ ( _z_ ) is increasing, so this is much easier than the previous problem. 

**6.6.7.** We got (6.6.1) from Theorem 6.6.1 by taking expected value. This does not work for the ratio in the previous exercise, so we need another approach. Suppose _z_ ̸= _y_ . (i) Let _p_ ¯ _n_ ( _x, z_ ) = _Px_ ( _Xn_ = _z, Ty > n_ ) and decompose _p[m]_ ( _x, z_ ) according to the value of _J_ = sup{ _j_ ∈ [1 _, m_ ) : _Xj_ = _y_ } to get 

**==> picture [247 x 35] intentionally omitted <==**

(ii) Show that 

**==> picture [170 x 34] intentionally omitted <==**

_Markov Chains_ 

314 

## **6.7 Periodicity, Tail** _**σ**_ **-field*** 

**Lemma 6.7.1.** _Suppose p is irreducible, recurrent, and all states have period d. Fix x_ ∈ _S, and for each y_ ∈ _S, let Ky_ = { _n_ ≥ 1 : _p[n]_ ( _x, y_ ) _>_ 0} _. (i) There is an ry_ ∈{0 _,_ 1 _, . . . , d_ − 1} _so that if n_ ∈ _Ky then n_ = _ry mod d, that is, the difference n_ − _ry is a multiple of d. (ii) Let Sr_ = { _y_ : _ry_ = _r_ } _for_ 0 ≤ _r < d. If y_ ∈ _Si, z_ ∈ _Sj , and p[n]_ ( _y, z_ ) _>_ 0 _, then n_ = ( _j_ − _i_ ) _mod d. (iii) S_ 0 _, S_ 1 _, . . . , Sd_ −1 _are irreducible classes for p[d] , and all states have period 1._ 

_Proof._ (i) Let _m_ ( _y_ ) be such that _p[m]_[(] _[y]_[)] ( _y, x_ ) _>_ 0. If _n_ ∈ _Ky_ , then _p[n]_[+] _[m]_[(] _[y]_[)] ( _x, x_ ) is positive, so _d_ |( _n_ + _m_ ). Let _ry_ = ( _d_ − _m_ ( _y_ )) mod _d_ . (ii) Let _m, n_ be such that _p[n]_ ( _y, z_ ), _p[m]_ ( _x, y_ ) _>_ 0. Since _p[n]_[+] _[m]_ ( _x, z_ ) _>_ 0, it follows from (i) that _n_ + _m_ = _j_ mod _d_ . Since _m_ = _i_ mod _d_ , the result follows. The irreducibility in (iii) follows immediately from (ii). The aperiodicity follows from the definition of the period as the g.c.d. { _x_ : _p[n]_ ( _x, x_ ) _>_ 0} _._ ■ 

A partition of the state space _S_ 0 _, S_ 1 _, . . . , Sd_ −1 satisfying (ii) in Lemma 6.7.1 is called a **cyclic decomposition** of the state space. Except for the choice of the set to put first, it is unique. (Pick an _x_ ∈ _S_ . It lies in some _Sj_ , but once the value of _j_ is known, irreducibility and (ii) allow us to calculate all the sets.) 

**Exercise 6.7.1.** Find the decomposition for the Markov chain with transition probability 

||**1**|**2**|**3**|**4**|**5**|**6**|**7**|
|---|---|---|---|---|---|---|---|
|**1**|0|0|0|_._5|_._5|0|0|
|**2**|_._3|0|0|0|0|0|_._7|
|**3**|0|0|0|0|0|0|1|
|**4**|0|0|1|0|0|0|0|
|**5**|0|0|1|0|0|0|0|
|**6**|0|1|0|0|0|0|0|
|**7**|0|0|0|_._4|0|_._6|0|



**Theorem 6.7.2. Convergence theorem, periodic case.** _Suppose p is irreducible and has a stationary distribution π, and all states have period d. Let x_ ∈ _S, and let S_ 0 _, S_ 1 _, . . . , Sd_ −1 _be the cyclic decomposition of the state space with x_ ∈ _S_ 0 _. If y_ ∈ _Sr then_ 

**==> picture [119 x 17] intentionally omitted <==**

_Proof._ If _y_ ∈ _S_ 0 then using (iii) in Lemma 6.7.1 and applying Theorem 6.6.4 to _p[d]_ shows 

lim _m_ →∞ _[p][md]_[(] _[x, y]_[) exists] 

315 

_6.7 Periodicity, Tail σ -field_ 

To identify the limit, we note that (6.6.1) implies 

**==> picture [105 x 31] intentionally omitted <==**

and (ii) of Lemma 6.7.1 implies _p[m]_ ( _x, y_ ) = 0 unless _d_ | _m_ , so the limit in the first display must be _π_ ( _y_ ) _d_ . If _y_ ∈ _Sr_ with 1 ≤ _r < d_ , then 

**==> picture [162 x 26] intentionally omitted <==**

Since _y, z_ ∈ _Sr_ , it follows from the first case in the proof that _p[md]_ ( _z, y_ ) → _π_ ( _y_ ) _d_ as _m_ →∞. _p[md]_ ( _z, y_ ) ≤ 1, and[�] _z[p][r]_[(] _[x, z]_[)][ =][ 1,][so][the][result][follows][from][the] dominated convergence theorem. ■ 

Let _Fn_[′][=] _[ σ]_[(] _[X][n]_[+][1] _[, X][n]_[+][2] _[, . . .]_[) and] _[ T]_[= ∩] _[n][F] n_[′][be the tail] _[ σ]_[-field. The next result] is due to Orey. The proof we give is from Blackwell and Freedman (1964). 

**Theorem 6.7.3.** _Suppose p is irreducible, recurrent, and all states have period d, T_ = _σ_ ({ _X_ 0 ∈ _Sr_ } : 0 ≤ _r < d_ ) _._ 

**Remark.** To be precise, if _µ_ is any initial distribution and _A_ ∈ _T_ , then there is an _r_ so that _A_ = { _X_ 0 ∈ _Sr_ } _Pµ_ -a.s. 

_Proof._ We build up to the general result in three steps. 

Case 1. Suppose _P_ ( _X_ 0 = _x_ ) = 1. Let _T_ 0 = 0, and for _n_ ≥ 1, let _Tn_ = inf{ _m > Tn_ −1 : _Xm_ = _x_ } be the time of the _n_ th return to _x_ . Let 

**==> picture [142 x 10] intentionally omitted <==**

The vectors _Vn_ are i.i.d. by Exercise 6.4.1, and the tail _σ_ -field is contained in the exchangeable field of the _Vn_ , so the Hewitt-Savage 0-1 law (Theorem 4.1.1, proved there for r.v’s taking values in a general measurable space) implies that _T_ is trivial in this case. 

Case 2. Suppose that the initial distribution is concentrated on one cyclic class, say _S_ 0. If _A_ ∈ _T_ , then _Px_ ( _A_ ) ∈{0 _,_ 1} for each _x_ by case 1. If _Px_ ( _A_ ) = 0 for all _x_ ∈ _S_ 0, then _Pµ_ ( _A_ ) = 0. Suppose _Py_ ( _A_ ) _>_ 0, and hence = 1, for some _y_ ∈ _S_ 0. Let _z_ ∈ _S_ 0. Since _p[d]_ is irreducible and aperiodic on _S_ 0, there is an _n_ so that _p[n]_ ( _z, y_ ) _>_ 0 and _p[n]_ ( _y, y_ ) _>_ 0. If we write 1 _A_ = 1 _B_ ◦ _θn_ , then the Markov property implies 

**==> picture [214 x 11] intentionally omitted <==**

so _Py_ ( _B_ ) = 1. Another application of the Markov property gives 

**==> picture [160 x 11] intentionally omitted <==**

so _Pz_ ( _A_ ) = 1, and since _z_ ∈ _S_ 0 is arbitrary, _Pµ_ ( _A_ ) = 1 _._ 

316 _Markov Chains_ 

_General case._ From case 2, we see that _P_ ( _A_ | _X_ 0 = _y_ ) ≡ 1 or ≡ 0 on each cyclic class. This implies that either { _X_ 0 ∈ _Sr_ } ⊂ _A_ or { _X_ 0 ∈ _Sr_ } ∩ _A_ = ∅ _Pµ_ a.s. Conversely, it is clear that { _X_ 0 ∈ _Sr_ } = { _Xnd_ ∈ _Sr_ i.o.} ∈ _T_ , and the proof is complete. ■ 

The next result will help us identify the tail _σ_ -field in transient examples. 

**Theorem 6.7.4.** _Suppose X_ 0 _has initial distribution µ. The equations_ 

**==> picture [219 x 15] intentionally omitted <==**

_set up a 1-1 correspondence between bounded Z_ ∈ _T and bounded_ **space-time harmonic functions** _, that is, bounded h_ : _S_ × {0 _,_ 1 _, . . ._ } → **R** _, so that h_ ( _Xn, n_ ) _is a martingale._ 

_Proof._ Let _Z_ ∈ _T_ , write _Z_ = _Yn_ ◦ _θn_ , and let _h_ ( _x, n_ ) = _ExYn._ 

**==> picture [180 x 11] intentionally omitted <==**

by the Markov property, so _h_ ( _Xn, n_ ) is a martingale. Conversely, if _h_ ( _Xn, n_ ) is a bounded martingale, using Theorems 5.2.8 and 5.5.6 shows _h_ ( _Xn, n_ ) → _Z_ ∈ _T_ as _n_ →∞, and _h_ ( _Xn, n_ ) = _Eµ_ ( _Z_ | _Fn_ ) _._ ■ 

**Exercise 6.7.2.** A random variable _Z_ with _Z_ = _Z_ ◦ _θ_ , and hence = _Z_ ◦ _θn_ for all _n_ , is called **invariant** . Show that there is a 1-1 correspondence between bounded invariant random variables and bounded harmonic functions. We will have more to say about invariant r.v.’s in Section 7.1. 

**Example 6.7.1. Simple random walk in d dimensions.** We begin by constructing a coupling for this process. Let _i_ 1 _, i_ 2 _, . . ._ be i.i.d. uniform on {1 _, . . . , d_ }. Let _ξ_ 1 _, ξ_ 2 _, . . ._ and _η_ 1 _, η_ 2 _, . . ._ be i.i.d. uniform on {−1 _,_ 1}. Let _ej_ be the _j_ th unit vector. Construct a coupled pair of _d_ -dimensional simple random walks by 

**==> picture [177 x 53] intentionally omitted <==**

In words, the coordinate that changes is always the same in the two walks, and once they agree in one coordinate, future movements in that direction are the same. It is easy to see that if _X_ 0 _[i]_[−] _[Y][ i]_ 0[is even for 1][ ≤] _[i]_[≤] _[d]_[, then the two random walks will] hit with probability one. 

Let _L_ 0 = { _z_ ∈ **Z** _[d]_ : _z_[1] + · · · + _z[d]_ is even } and _L_ 1 = **Z** _[d]_ − _L_ 0. Although we have defined the notion only for the recurrent case, it should be clear that _L_ 0 _, L_ 1 is the cyclic decomposition of the state space for simple random walk. If _Sn_ ∈ _Li_ , then _Sn_ +1 ∈ _L_ 1− _i_ , and _p_[2] is irreducible on each _Li_ . To couple two random walks starting from _x, y_ ∈ _Li_ , let them run independently until the first time all the coordinate 

_6.7 Periodicity, Tail σ -field_ 

317 

differences are even, and then use the last coupling. In the remaining case, _x_ ∈ _L_ 0, _y_ ∈ _L_ 1 coupling is impossible. 

The next result should explain our interest in coupling two _d_ -dimensional simple random walks. 

**Theorem 6.7.5.** _For d-dimensional simple random walk,_ 

**==> picture [124 x 11] intentionally omitted <==**

_Proof._ Let _x, y_ ∈ _Li_ , and let _Xn_ , _Yn_ be a realization of the coupling defined above for _X_ 0 = _x_ and _Y_ 0 = _y_ . Let _h_ ( _x, n_ ) be a bounded space-time harmonic function. The martingale property implies _h_ ( _x,_ 0) = _Exh_ ( _Xn, n_ ). If | _h_ | ≤ _C_ , it follows from the coupling that 

| _h_ ( _x,_ 0) − _h_ ( _y,_ 0)| = | _Eh_ ( _Xn, n_ ) − _Eh_ ( _Yn, n_ )| ≤ 2 _CP_ ( _Xn_ ̸= _Yn_ ) → 0 

so _h_ ( _x,_ 0) is constant on _L_ 0 and _L_ 1. Applying the last result to _h_[′] ( _x, m_ ) = _h_ ( _x, n_ + _m_ ), we see that _h_ ( _x, n_ ) = _an[i]_[on] _[L][i]_[.][The][martingale][property][implies] _[a] n[i]_[=] _[ a] n_[1] +[−] 1 _[i]_[,] and the desired result follows from Theorem 6.7.4. ■ 

**Example 6.7.2. Ornstein’s coupling.** Let _p_ ( _x, y_ ) = _f_ ( _y_ − _x_ ) be the transition probability for an irreducible aperiodic random walk on **Z** . To prove that the tail _σ_ -field is trivial, pick _M_ large enough so that the random walk generated by the probability distribution _fM_ ( _x_ ) with _fM_ ( _x_ ) = _cM f_ ( _x_ ) for | _x_ | ≤ _M_ and _fM_ ( _x_ ) = 0 for | _x_ | _> M_ is irreducible and aperiodic. Let _Z_ 1 _, Z_ 2 _, . . ._ be i.i.d. with distribution _f_ , and let _W_ 1 _, W_ 2 _, . . ._ be i.i.d. with distribution _fM_ . Let _Xn_ = _Xn_ −1 + _Zn_ for _n_ ≥ 1. If _Xn_ −1 = _Yn_ −1, we set _Xn_ = _Yn_ . Otherwise, we let 

**==> picture [145 x 34] intentionally omitted <==**

In words, the big jumps are taken in parallel and the small jumps are independent. The recurrence of one-dimensional random walks with mean 0 implies _P_ ( _Xn_ ̸= _Yn_ ) → 0. Repeating the proof of Theorem 6.7.5, we see that _T_ is trivial. 

The tail _σ_ -field in Theorem 6.7.5 is essentially the same as in Theorem 6.7.3. To get a more interesting _T_ , we look at: 

**Example 6.7.3. Random walk on a tree.** To facilitate definitions, we will consider the system as a random walk on a group with three generators _a, b, c_ that have _a_[2] = _b_[2] = _c_[2] = _e_ , the identity element. To form the random walk, let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. with _P_ ( _ξn_ = _x_ ) = 1 _/_ 3 for _x_ = _a, b, c_ , and let _Xn_ = _Xn_ −1 _ξn_ . (This is equivalent to a random walk on the tree in which each vertex has degree 3, but the algebraic formulation is convenient for computations.) Let _Ln_ be the length of the word _Xn_ when it has been reduced as much as possible, with _Ln_ = 0 if _Xn_ = _e_ . 

_Markov Chains_ 

318 

The reduction can be done as we go along. If the last letter of _Xn_ −1 is the same as _ξn_ , we erase it; otherwise we add the new letter. It is easy to see that _Ln_ is a Markov chain with a transition probability that has _p_ (0 _,_ 1) = 1 and 

**==> picture [237 x 11] intentionally omitted <==**

As _n_ →∞, _Ln_ →∞. From this, it follows easily that the word _Xn_ has a limit in the sense that the _i_ th letter _Xn[i]_[stays the same for large] _[ n]_[. Let] _[ X]_[∞][be the limiting word,] that is, _X_ ∞ _[i]_[=][ lim] _[ X] n[i]_[.] _[ T]_[⊃] _[σ]_[(] _[X]_ ∞ _[i][, i]_[≥][1), but it is easy to see that this is not all. If] _S_ 0 = the words of even length, and _S_ 1 = _S_ 0 _[c]_[, then] _[ X][n]_[∈] _[S][i]_[implies] _[ X][n]_[+][1][∈] _[S]_[1][−] _[i]_[, so] { _X_ 0 ∈ _S_ 0} ∈ _T_ . Can the reader prove that we have now found all of _T_ ? As Fermat once said, “I have a proof, but it won’t fit in the margin.” 

**Remark.** This time the solution does not involve elliptic curves but uses “ _h_ -paths.” See Furstenburg (1970) or decode the following: “Condition on the exit point (the infinite word). Then the resulting RW is an _h_ -process, which moves closer to the boundary with probability 2/3 and farther with probability 1/3 (1/6 each to the two possibilities). Two such random walks couple, provided they have same parity.” The quote is from Robin Pemantle, who says he consulted Itai Benajamini and Yuval Peres. 

## **6.8 General State Space*** 

In this section, we will generalize the results from Sections 6.4–6.6 to a collection of Markov chains with uncountable state space called Harris chains. The developments here are motivated by three ideas. First, the proofs for countable state space if there is one point in the state space that the chain hits with probability 1. (Think, for example, about the construction of the stationary measure via the cycle trick.) Second, a recurrent Harris chain can be modified to contain such a point. Third, the collection of Harris chains is a comfortable level of generality; broad enough to contain a large number of interesting examples, yet restrictive enough to allow for a rich theory. 

We say that a Markov chain _Xn_ is a **Harris chain** if we can find sets _A, B_ ∈ _S_ , a function _q_ with _q_ ( _x, y_ ) ≥ _ϵ >_ 0 for _x_ ∈ _A_ , _y_ ∈ _B_ , and a probability measure _ρ_ concentrated on _B_ so that: 

(i) If _τA_ = inf{ _n_ ≥ 0 : _Xn_ ∈ _A_ }, then _Pz_ ( _τA <_ ∞) _>_ 0 for all _z_ ∈ _S._ (ii) If _x_ ∈ _A_ and _C_ ⊂ _B_ then _p_ ( _x, C_ ) ≥ � _C[q]_[(] _[x, y]_[)] _[ ρ]_[(] _[dy]_[)] _[.]_ 

To explain the definition, we turn to some examples: 

**Example 6.8.1. Countable state space.** If _S_ is countable and there is a point _a_ with _ρxa >_ 0 for all _x_ (a condition slightly weaker than irreducibility), then we can take _A_ = { _a_ }, _B_ = { _b_ }, where _b_ is any state with _p_ ( _a, b_ ) _>_ 0, _µ_ = _δb_ the point mass at _b_ , and _q_ ( _a, b_ ) = _p_ ( _a, b_ ) _._ 

_6.8 General State Space_ 

319 

Conversely, if _S_ is countable and ( _A_[′] _, B_[′] ) is a pair for which (i) and (ii) hold, then we can without loss of generality reduce _B_[′] to a single point _b_ . Having done this, if we set _A_ = { _b_ }, pick _c_ so that _p_ ( _b, c_ ) _>_ 0, and set _B_ = { _c_ }, then (i) and (ii) hold with _A_ and _B_ both singletons. 

**Example 6.8.2. Chains with continuous densities.** Suppose _Xn_ ∈ **R** _[d]_ is a Markov chain with a transition probability that has _p_ ( _x, dy_ ) = _p_ ( _x, y_ ) _dy_ where ( _x, y_ ) → _p_ ( _x, y_ ) is continuous. Pick ( _x_ 0 _, y_ 0) so that _p_ ( _x_ 0 _, y_ 0) _>_ 0. Let _A_ and _B_ be open sets around _x_ 0 and _y_ 0 that are small enough so that _p_ ( _x, y_ ) ≥ _ϵ >_ 0 on _A_ × _B_ . If we let _ρ_ ( _C_ ) = | _B_ ∩ _C_ | _/_ | _B_ |, where | _B_ | is the Lebesgue measure of _B_ , then (ii) holds. If (i) holds, then _Xn_ is a Harris chain. 

For concrete examples, consider: 

- (a) **Diffusion processes** are a large class of examples that lie outside the scope of this book, but are too important to ignore. When things are nice, specifically, if the generator of _X_ has H¨older continuous coefficients satisfying suitable growth conditions, see the Appendix of Dynkin (1965), then _P_ ( _X_ 1 ∈ _dy_ ) = _p_ ( _x, y_ ) _dy_ , and _p_ satisfies the conditions above. 

- (b) **Armaps.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. and _Vn_ = _θVn_ −1 + _ξn_ . _Vn_ is called an **autoregressive moving average process** or **armap** for short. We call _Vn_ a **smooth armap** if the distribution of _ξn_ has a continuous density _g_ . In this case _p_ ( _x, dy_ ) = _g_ ( _y_ − _θx_ ) _dy_ with ( _x, y_ ) → _g_ ( _y_ − _θx_ ) continuous. In analyzing the behavior of armaps there are a number of cases to consider 

- depending on the nature of the support of _ξn_ . We call _Vn_ a **simple armap** if the density function for _ξn_ is positive for at all points in **R** . In this case we can take _A_ = _B_ = [−1 _/_ 2 _,_ 1 _/_ 2] with _ρ_ = the restriction of Lebesgue measure. 

- (c) The **discrete Ornstein-Uhlenbeck process** is a special case of (a) and (b). Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. standard normals and let _Vn_ = _θVn_ −1 + _ξn_ . The OrnsteinUhlenbeck (O.U.) process is a diffusion process { _Vt , t_ ∈ [0 _,_ ∞)} that models the velocity of a particle suspended in a liquid. See, for example, Breiman (1968), Section 16.1. Looking at _Vt_ at integer times (and dividing by a constant to make the variance 1) gives a Markov chain with the indicated distributions. 

**Example 6.8.3. GI/G/1 queue, or storage model.** Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d. and define _Wn_ inductively by _Wn_ = ( _Wn_ −1 + _ξn_ )[+] . If _P_ ( _ξn <_ 0) _>_ 0, then we can take _A_ = _B_ = {0}, and (i) and (ii) hold. To explain the first name in the title, consider a queueing system in which customers arrive at times of a renewal process, that is, at times 0 = _T_ 0 _< T_ 1 _< T_ 2 _. . ._ with _ζn_ = _Tn_ − _Tn_ −1, _n_ ≥ 1 i.i.d. Let _ηn_ , _n_ ≥ 0, be the amount of service time the _n_ th customer requires, and let _ξn_ = _ηn_ −1 − _ζn_ . I claim that _Wn_ is the amount of time the _n_ th customer has to wait to enter service. To see this, notice that the ( _n_ − 1)th customer adds _ηn_ −1 to the server’s workload, and if the server is busy at all times in [ _Tn_ −1 _, Tn_ ), he reduces his workload by _ζn_ . If _Wn_ −1 + _ηn_ −1 _< ζn_ , then the server has enough time to finish his work and the next arriving customer will find an empty queue. 

_Markov Chains_ 

320 

The second name in the title refers to the fact that _Wn_ can be used to model the contents of a storage facility. For an intuitive description, consider water reservoirs. We assume that rainstorms occur at times of a renewal process { _Tn_ : _n_ ≥ 1}, that the _n_ th rainstorm contributes an amount of water _ηn_ , and that water is consumed at constant rate _c_ . If we let _ζn_ = _Tn_ − _Tn_ −1 as before, and _ξn_ = _ηn_ −1 − _cζn_ , then _Wn_ gives the amount of water in the reservoir just before the _n_ th rainstorm. 

**History lesson.** Doeblin was the first to prove results for Markov chains on general state space. He supposed that there was an _n_ so that _p[n]_ ( _x, C_ ) ≥ _ϵρ_ ( _C_ ) for all _x_ ∈ _S_ and _C_ ⊂ _S_ . See Doob (1953), Section V.5, for an account of his results. Harris (1956) generalized Doeblin’s result by observing that it was enough to have a set _A_ so that (i) holds and the chain viewed on _A_ ( _Yk_ = _X_ ( _TA[k]_[), where] _[ T][ k] A_[=][ inf][{] _[n >] TA[k]_[−][1] : _Xn_ ∈ _A_ } and _TA_[0][=][ 0)][satisfies][Doeblin’s][condition.][Our][formulation,][as] well as most of the proofs in this section, follows Athreya and Ney (1978). For a nice description of the “traditional approach,” see Revuz (1984). 

Given a Harris chain on ( _S, S_ ), we will construct a Markov chain _X_[¯] _n_ with transition probability _p_ ¯ on ( _S,_[¯] _S_[¯] ), where _S_[¯] = _S_ ∪{ _α_ } and _S_[¯] = { _B_ , _B_ ∪{ _α_ } : _B_ ∈ _S_ }. The aim, as advertised earlier, is to manufacture a point _α_ that the process hits with probability 1 in the recurrent case. 

**==> picture [239 x 59] intentionally omitted <==**

Intuitively, _X_[¯] _n_ = _α_ corresponds to _Xn_ being distributed on _B_ according to _ρ_ . Here, and in what follows, we will reserve _A_ and _B_ for the special sets that occur in the definition and use _C_ and _D_ for generic elements of _S_ . We will often simplify notation by writing _p_ ¯( _x, α_ ) instead of _p_ ¯( _x,_ { _α_ }), _µ_ ( _α_ ) instead of _µ_ ({ _α_ }), and so forth. 

Our next step is to prove three technical lemmas that will help us develop the theory below. Define a transition probability _v_ by 

**==> picture [206 x 11] intentionally omitted <==**

In words, _V_ leaves mass in _S_ alone but returns the mass at _α_ to _S_ and distributes it according to _ρ_ . 

**==> picture [163 x 11] intentionally omitted <==**

_Proof._ Before giving the proof, we would like to remind the reader that measures multiply the transition probability on the left, that is, in the first case we want to show _µv_ ¯ _p_ = _µ_ ¯ _p_ . If we first make a transition according to _v_ and then one 

_6.8 General State Space_ 

321 

according to _p_ ¯, this amounts to one transition according to _p_ ¯, since only mass at _α_ is affected by _v_ and 

**==> picture [125 x 26] intentionally omitted <==**

The second equality also follows easily from the definition. In words, if _p_ ¯ acts first and then _v_ , then _v_ returns the mass at _α_ to where it came from. ■ 

From Lemma 6.8.1, it follows easily that we have: 

**Lemma 6.8.2.** _Let Yn be an inhomogeneous Markov chain with p_ 2 _k_ = _v and p_ 2 _k_ +1 = _p_ ¯ _. Then X_[¯] _n_ = _Y_ 2 _n is a Markov chain with transition probability p_ ¯ _, and Xn_ = _Y_ 2 _n_ +1 _is a Markov chain with transition probability p._ 

Lemma 6.8.2 shows that there is an intimate relationship between the asymptotic behavior of _Xn_ and that of _X_[¯] _n_ . To quantify this, we need a definition. If _f_ is a bounded measurable function on _S_ , let _f_[¯] = _vf_ , that is, _f_[¯] ( _x_ ) = _f_ ( _x_ ) for _x_ ∈ _S_ and ¯ _f_ ( _α_ ) = � _f dρ._ 

**Lemma 6.8.3.** _If µ is a probability measure on_ ( _S, S_ ) _, then_ 

**==> picture [99 x 13] intentionally omitted <==**

_Proof._ Observe that if _Xn_ and _X_[¯] _n_ are constructed as in Lemma 6.8.2, and _P_ ( _X_[¯] 0 ∈ _S_ ) = 1, then _X_ 0 = _X_[¯] 0, and _Xn_ is obtained from _X_[¯] _n_ by making a transition according to _v._ ■ 

The last three lemmas will allow us to obtain results for _Xn_ from those for _X_[¯] _n_ . We turn now to the task of generalizing the results of Sections 6.4–6.6 to _X_[¯] _n_ . To facilitate comparison with the results for countable state space, we will break this section into four subsections, the first three of which correspond to Sections 6.4– 6.6. In the fourth subsection, we take an in-depth look at the GI/G/1 queue. Before developing the theory, we will give one last example that explains why some of the statements are messy. 

**Example 6.8.4. Perverted O.U. process.** Take the discrete O.U. process from part (c) of Example 6.8.2 and modify the transition probability at the integers _x_ ≥ 2 so that 

**==> picture [153 x 33] intentionally omitted <==**

_p_ is the transition probability of a Harris chain, but 

**==> picture [130 x 10] intentionally omitted <==**

_Markov Chains_ 

322 

I can sympathize with the reader who thinks that such chains will not arise “in applications,” but it seems easier (and better) to adapt the theory to include them than to modify the assumptions to exclude them. 

## **6.8.1** _**Recurrence and Transience**_ 

We begin with the dichotomy between recurrence and transience. Let _R_ = inf{ _n_ ≥ 1 : _X_[¯] _n_ = _α_ }. If _Pα_ ( _R <_ ∞) = 1, then we call the chain **recurrent** ; otherwise we call it **transient** . Let _R_ 1 = _R_ and, for _k_ ≥ 2, let _Rk_ = inf{ _n > Rk_ −1 : _X_[¯] _n_ = _α_ } be the time of the _k_ th return to _α_ . The strong Markov property implies _Pα_ ( _Rk <_ ∞) = _Pα_ ( _R <_ ∞) _[k]_ , so _Pα_ ( _X_[¯] _n_ = _α_ i.o.) = 1 in the recurrent case and = 0 in the transient case. It is easy to generalize Theorem 6.4.2 to the current setting. 

**Exercise 6.8.1.** _X_[¯] _n_ is recurrent if and only if[�][∞] _n_ =1 _[p]_[¯] _[n]_[(] _[α, α]_[)][ = ∞][.] 

The next result generalizes Lemma 6.4.3. 

**Theorem 6.8.4.** _Let λ_ ( _C_ ) =[�][∞] _n_ =1[2][−] _[n]_[ ¯] _[p][n]_[(] _[α, C]_[)] _[. In the recurrent case, if][ λ]_[(] _[C]_[)] _[ >]_[ 0] _then Pα_ ( _X_[¯] _n_ ∈ _C i.o._ ) = 1 _. For λ-a.e. x, Px_ ( _R <_ ∞) = 1 _._ 

_Proof._ The first conclusion follows from Lemma 6.3.3. For the second, let _D_ = { _x_ : _Px_ ( _R <_ ∞) _<_ 1} and observe that if _p[n]_ ( _α, D_ ) _>_ 0 for some _n_ , then 

**==> picture [288 x 25] intentionally omitted <==**

**Remark.** Example 6.8.4 shows that we cannot expect to have _Px_ ( _R <_ ∞) = 1 for all _x_ . To see that even when the state space is countable, we need not hit every point starting from _α_ , do 

**Exercise 6.8.2.** If _Xn_ is a recurrent Harris chain on a countable state space, then _S_ can only have one irreducible set of recurrent states but may have a nonempty set of transient states. For a concrete example, consider a branching process in which the probability of no children _p_ 0 _>_ 0 and set _A_ = _B_ = {0}. 

**Exercise 6.8.3.** Suppose _Xn_ is a recurrent Harris chain. Show that if ( _A_[′] _, B_[′] ) is another pair satisfying the conditions of the definition, then Theorem 6.8.4 implies _Pα_ ( _X_[¯] _n_ ∈ _A_[′] i.o.) = 1, so the recurrence or transience does not depend on the choice of ( _A, B_ ) _._ 

As in Section 6.4, we need special methods to determine whether an example is recurrent or transient. 

_6.8 General State Space_ 

323 

**Exercise 6.8.4.** In the _GI/G/_ 1 queue, the waiting time _Wn_ and the random walk _Sn_ = _X_ 0 + _ξ_ 1 + · · · + _ξn_ agree until _N_ = inf{ _n_ : _Sn <_ 0}, and at this time _WN_ = 0. Use this observation as we did in Example 6.4.7 to show that Example 6.8.3 is recurrent when _Eξn_ ≤ 0 and transient when _Eξn >_ 0 _._ 

**Exercise 6.8.5.** Let _Vn_ be a simple smooth armap with _E_ | _ξi_ | _<_ ∞. Show that if _θ <_ 1, then _Ex_ | _V_ 1| ≤| _x_ | for | _x_ | ≥ _M_ . Use this and ideas from the proof of Theorem 6.4.8 to show that the chain is recurrent in this case. 

**Exercise 6.8.6.** Let _Vn_ be an armap (not necessarily smooth or simple) and suppose _θ >_ 1. Let _γ_ ∈ (1 _, θ_ ) and observe that if _x >_ 0, then _Px_ ( _V_ 1 _< γ x_ ) ≤ _C/_ (( _θ_ − _γ_ ) _x_ ), so if _x_ is large, _Px_ ( _Vn_ ≥ _γ[n] x_ for all _n_ ) _>_ 0 _._ 

**Remark.** In the case _θ_ = 1, the chain _Vn_ discussed in the last two exercises is a random walk with mean 0 and hence recurrent. 

**Exercise 6.8.7.** In the discrete O.U. process, _Xn_ +1 is normal with mean _θXn_ and variance 1. What happens to the recurrence and transience if instead _Yn_ +1 is normal with mean 0 and variance _β_[2] | _Yn_ |? 

## **6.8.2** _**Stationary Measures**_ 

**Theorem 6.8.5.** _In the recurrent case, there is a stationary measure._ 

_Proof._ Let _R_ = inf{ _n_ ≥ 1 : _X_[¯] _n_ = _α_ }, and let 

**==> picture [237 x 33] intentionally omitted <==**

Repeating the proof of Theorem 6.5.2 shows that _µ_ ¯ ¯ _p_ = _µ_ ¯ . If we let _µ_ = _µv_ ¯ , then it follows from Lemma 6.8.1 that _µv p_ ¯ = _µ_ ¯ ¯ _pv_ = _µv_ ¯ , so _µ p_ = _µ._ ■ 

**Exercise 6.8.8.** Let _Gk,δ_ = { _x_ : _p_ ¯ _[k]_ ( _x, α_ ) ≥ _δ_ }. Show that _µ_ ¯ ( _Gk,δ_ ) ≤ 2 _k/δ_ and use this to conclude that _µ_ ¯ and hence _µ_ is _σ_ -finite. 

**Exercise 6.8.9.** Let _λ_ be the measure defined in Theorem 6.8.5. Show that _µ << λ_ ¯ and _λ << µ._ ¯ 

**Exercise 6.8.10.** Let _Vn_ be an armap (not necessarily smooth or simple) with _θ <_ 1 and _E_ log[+] | _ξn_ | _<_ ∞. Show that[�] _m_ ≥0 _[θ][m][ξ][m]_[converges][a.s.][and][defines][a] stationary distribution for _Vn_ . 

**Exercise 6.8.11.** In the _GI/G/_ 1 queue, the waiting time _Wn_ and the random walk _Sn_ = _X_ 0 + _ξ_ 1 + · · · + _ξn_ agree until _N_ = inf{ _n_ : _Sn <_ 0}, and at this time 

_Markov Chains_ 

324 

_WN_ = 0. Use this observation as we did in Example 6.5.6 to show that if _Eξn <_ 0, _EN <_ ∞ and hence there is a stationary distribution. 

To investigate uniqueness of the stationary measure, we begin with: 

**Lemma 6.8.6.** _If ν is a σ -finite stationary measure for p, then ν_ ( _A_ ) _<_ ∞ _and ν_ ¯ = _νp_ ¯ _is a stationary measure for p_ ¯ _with ν_ ¯ ( _α_ ) _<_ ∞ _._ 

_Proof._ We will first show that _ν_ ( _A_ ) _<_ ∞. If _ν_ ( _A_ ) = ∞, then part (ii) of the definition implies _ν_ ( _C_ ) = ∞ for all sets _C_ with _ρ_ ( _C_ ) _>_ 0. If _B_ = ∪ _iBi_ with _ν_ ( _Bi_ ) _<_ ∞, then _ρ_ ( _Bi_ ) = 0 by the last observation and _ρ_ ( _B_ ) = 0 by countable subadditivity, a contradiction. So _ν_ ( _A_ ) _<_ ∞ and _ν_ ¯( _α_ ) = _νp_ ¯( _α_ ) = _ϵν_ ( _A_ ) _<_ ∞. Using the fact that _ν p_ = _ν_ , we find 

**==> picture [148 x 10] intentionally omitted <==**

the last subtraction being well defined since _ν_ ( _A_ ) _<_ ∞, and it follows that _νv_ ¯ = _ν_ . To check _ν_ ¯ _p_ ¯ = _ν_ ¯, we observe that Lemma 6.8.1 and the last result imply _ν_ ¯ _p_ ¯ = _νv_ ¯ ¯ _p_ = _νp_ ¯ = _ν_ ¯. ■ 

**Theorem 6.8.7.** _Suppose p is recurrent. If ν is a σ -finite stationary measure then ν_ = _ν_ ¯( _α_ ) _µ, where µ is the measure constructed in the proof of Theorem 6.8.5._ 

_Proof._ By Lemma 6.8.6, it suffices to prove that if _ν_ ¯ is a stationary measure for _p_ ¯ with _ν_ ¯( _α_ ) _<_ ∞, then _ν_ ¯ = _ν_ ¯ ( _α_ ) ¯ _µ_ . Repeating the proof of Theorem 6.5.3 with _a_ = _α_ , it is easy to show that _ν_ ¯ ( _C_ ) ≥ _ν_ ¯ ( _α_ ) ¯ _µ_ ( _C_ ). Continuing to compute as in that proof: 

**==> picture [315 x 25] intentionally omitted <==**

Let _Sn_ = { _x_ : _p[n]_ ( _x, α_ ) _>_ 0}. By assumption, ∪ _nSn_ = _S_ . If _ν_ ¯( _D_ ) _> ν_ ¯( _α_ ) ¯ _µ_ ( _D_ ) for some _D_ , then _ν_ ¯( _D_ ∩ _Sn_ ) _> ν_ ¯( _α_ ) ¯ _µ_ ( _D_ ∩ _Sn_ ), and it follows that _ν_ ¯ ( _α_ ) _> ν_ ¯( _α_ ), a contradiction. ■ 

## **6.8.3** _**Convergence Theorem**_ 

We say that a recurrent Harris chain _Xn_ is **aperiodic** if g.c.d. { _n_ ≥ 1 : _p[n]_ ( _α, α_ ) _>_ 0} = 1. This occurs, for example, if we can take _A_ = _B_ in the definition, for then _p_ ( _α, α_ ) _>_ 0 _._ 

**Theorem 6.8.8.** _Let Xn be an aperiodic recurrent Harris chain with stationary distribution π . If Px_ ( _R <_ ∞) = 1 _then as n_ →∞ _,_ 

**==> picture [101 x 11] intentionally omitted <==**

325 

_6.8 General State Space_ 

**Note.** Here ∥∥ denotes the total variation distance between the measures. Lemma 6.8.4 guarantees that _π_ a.e. _x_ satisfies the hypothesis. 

_Proof._ In view of Lemma 6.8.3, it suffices to prove the result for _p_ ¯. We begin by observing that the existence of a stationary probability measure and the uniqueness result in Theorem 6.8.7 imply that the measure constructed in Theorem 6.8.5 has _EαR_ = _µ_ ¯ ( _S_ ) _<_ ∞. As in the proof of Theorem 6.6.4, we let _Xn_ and _Yn_ be independent copies of the chain with initial distributions _δx_ and _π_ , respectively, and let _τ_ = inf{ _n_ ≥ 0 : _Xn_ = _Yn_ = _α_ }. For _m_ ≥ 0, let _Sm_ (resp. _Tm_ ) be the times at which _Xn_ (resp. _Yn_ ) visit _α_ for the ( _m_ + 1)th time. _Sm_ − _Tm_ is a random walk with mean 0 steps, so _M_ = inf{ _m_ ≥ 1 : _Sm_ = _Tm_ } _<_ ∞ a.s., and it follows that this is true for _τ_ as well. The computations in the proof of Theorem 6.6.4 show | _P_ ( _Xn_ ∈ _C_ ) − _P_ ( _Yn_ ∈ _C_ )| ≤ _P_ ( _τ > n_ ). Since this is true for all _C_ , ∥ _p[n]_ ( _x,_ ·) − _π_ (·)∥≤ _P_ ( _τ > n_ ), and the proof is complete. ■ 

**Exercise 6.8.12.** Use Exercise 6.8.1 and imitate the proof of Theorem 6.5.4 to show that a Harris chain with a stationary distribution must be recurrent. 

**Exercise 6.8.13.** Show that an armap with _θ <_ 1 and _E_ log[+] | _ξn_ | _<_ ∞ converges in distribution as _n_ →∞. Hint: Recall the construction of _π_ in Exercise 6.8.10. 

## **6.8.4** _**GI/G/1 Queue**_ 

For the rest of the section, we will concentrate on the _GI/G/_ 1 queue. Let _ξ_ 1 _, ξ_ 2 _, . . ._ be i.i.d., let _Wn_ = ( _Wn_ −1 + _ξn_ )[+] , and let _Sn_ = _ξ_ 1 + · · · + _ξn_ . Recall _ξn_ = _ηn_ −1 − _ζn_ , where the _η_ ’s are service times and _ζ_ ’s are the interarrival times, and suppose _Eξn <_ 0 so that Exercise 6.11 implies there is a stationary distribution. 

**Exercise 6.8.14.** Let _mn_ = min( _S_ 0 _, S_ 1 _, . . . , Sn_ ), where _Sn_ is the random walk defined above. (i) Show that _Sn_ − _mn_ = _d Wn_ . (ii) Let _ξm_[′][=] _[ ξ][n]_[+][1][−] _[m]_[ for 1][ ≤] _[m]_[ ≤] _[n]_[.] Show that _Sn_ − _mn_ = max( _S_ 0[′] _[, S]_ 1[′] _[, . . . , S] n_[′][). (iii) Conclude that as] _[ n]_[ →∞][we have] _Wn_ ⇒ _M_ ≡ max( _S_ 0[′] _[, S]_ 1[′] _[, S]_ 2[′] _[, . . .]_[).] 

Explicit formulas for the distribution of _M_ are in general difficult to obtain. However, this can be done if either the arrival or service distribution is exponential. One reason for this is: 

**Exercise 6.8.15.** Suppose _X_ , _Y_ ≥ 0 are independent and _P_ ( _X > x_ ) = _e_[−] _[λx]_ . Show that _P_ ( _X_ − _Y > x_ ) = _ae_[−] _[λx]_ , where _a_ = _P_ ( _X_ − _Y >_ 0) _._ 

**Example 6.8.5. Exponential service time.** Suppose _P_ ( _ηn > x_ ) = _e_[−] _[βx]_ and _Eζn > Eηn._ Let _T_ = inf{ _n_ : _Sn >_ 0} and _L_ = _ST_ , setting _L_ = −∞ if _T_ = ∞. The lack of memory property of the exponential distribution implies that _P_ ( _L > x_ ) = _re_[−] _[βx]_ , where _r_ = _P_ ( _T <_ ∞). To compute the distribution of the maximum, _M_ , let _T_ 1 = _T_ 

326 _Markov Chains_ 

and let _Tk_ = inf{ _n > Tk_ −1 : _Sn > STk_ −1} for _k_ ≥ 2. Theorem 4.1.3 implies that if _Tk <_ ∞, then _S_ ( _Tk_ +1) − _S_ ( _Tk_ ) = _d L_ and is independent of _S_ ( _Tk_ ). Using this and breaking things down according to the value of _K_ = inf{ _k_ : _Lk_ +1 = −∞}, we see that for _x >_ 0, the density function 

**==> picture [311 x 32] intentionally omitted <==**

To complete the calculation, we need to calculate _r_ . To do this, let 

**==> picture [215 x 11] intentionally omitted <==**

which is finite for 0 _< θ < β_ since _ζn_ ≥ 0 and _ηn_ −1 has an exponential distribution. It is easy to see that 

**==> picture [162 x 18] intentionally omitted <==**

so there is a _θ_ ∈ (0 _, β_ ) with _φ_ ( _θ_ ) = 1. Exercise 5.7.4 implies that exp( _θSn_ ) is a martingale. Theorem 5.4.1 implies 1 = _E_ exp( _θST_ ∧ _n_ ). Letting _n_ →∞ and noting that ( _Sn_ | _T_ = _n_ ) has an exponential distribution and _Sn_ →−∞ on { _T_ = ∞}, we have 

**==> picture [148 x 27] intentionally omitted <==**

**Example 6.8.6. Poisson arrivals.** Suppose _P_ ( _ζn > x_ ) = _e_[−] _[αx]_ and _Eζn > Eηn_ . Let _S_[¯] _n_ = − _Sn_ . Reversing time as in (ii) of Exercise 6.8.14, we see (for _n_ ≥ 1) 

**==> picture [241 x 27] intentionally omitted <==**

Let _ψn_ ( _A_ ) be the common value of the last two expressions, and let _ψ_ ( _A_ ) = � _n_ ≥0 _[ψ][n]_[(] _[A]_[).] _[ ψ][n]_[(] _[A]_[) is the probability the random walk reaches a new maximum] (or ladder height; see Example 4.1.4) in _A_ at time _n_ , so _ψ_ ( _A_ ) is the number of ladder points in _A_ with _ψ_ ({0}) = 1. Letting the random walk take one more step 

**==> picture [229 x 27] intentionally omitted <==**

The last identity is valid for _n_ = 0 if we interpret the left-hand side as _F_ ( _x_ ). Let _τ_ = inf{ _n_ ≥ 1 : _S_[¯] _n_ ≤ 0} and _x_ ≤ 0. Integrating by parts on the right-hand side and then summing over _n_ ≥ 0 gives 

**==> picture [283 x 66] intentionally omitted <==**

The limit _y_ ≤ _x_ comes from the fact that _ψ_ ((−∞ _,_ 0)) = 0 _._ 

_6.8 General State Space_ 

327 

Let _ξ_[¯] _n_ = _S_[¯] _n_ − _S_[¯] _n_ −1 = − _ξn_ . Exercise 6.8.15 implies _P_ ( _ξ_[¯] _n > x_ ) = _ae_[−] _[αx]_ . Let ¯ ¯ ¯ _T_ = inf{ _n_ : _Sn >_ 0}. _E_ ¯ _ξn >_ 0, so _P_ ( ¯ _T <_ ∞) = 1. Let _J_ = _ST_ . As in the previous example, _P_ ( _J > x_ ) = _e_[−] _[αx]_ . Let _Vn_ = _J_ 1 + · · · + _Jn_ . _Vn_ is a rate _α_ Poisson process, so _ψ_ [0 _, x_ − _y_ ] = 1 + _α_ ( _x_ − _y_ ) for _x_ − _y_ ≥ 0. Using (6.8.1) now and integrating by parts gives 

**==> picture [294 x 60] intentionally omitted <==**

Since _P_ ( _S_[¯] _n_ = 0) = 0 for _n_ ≥ 1, − _S_[¯] _τ_ has the same distribution as _ST_ , where _T_ = inf{ _n_ : _Sn >_ 0}. Combining this with part (ii) of Exercise 6.8.14 gives a “formula” for _P_ ( _M > x_ ). Straightforward but somewhat tedious calculations show that if _B_ ( _s_ ) = _E_ exp(− _sηn_ ), then 

**==> picture [140 x 26] intentionally omitted <==**

a result known as the **Pollaczek-Khintchine formula** . The computations we omitted can be found in Billingsley (1979) on p. 277 or several times in Feller, Vol. II (1971). 

**7** 

## Ergodic Theorems 

_Xn_ , _n_ ≥ 0, is said to be a stationary sequence if for each _k_ ≥ 1 it has the same distribution as the shifted sequence _Xn_ + _k_ , _n_ ≥ 0. The basic fact about these sequences, called the ergodic theorem, is that if _E_ | _f_ ( _X_ 0)| _<_ ∞ then 

**==> picture [134 x 34] intentionally omitted <==**

If _Xn_ is ergodic (a generalization of the notion of irreducibility for Markov chains) then the limit is _Ef_ ( _X_ 0). Sections 7.1 and 7.2 develop the theory needed to prove the ergodic theorem. In Section 7.3, we apply the ergodic theorem to study the recurrence of random walks with increments that are stationary sequences finding remarkable generalizations of the i.i.d. case. In Section 7.4, we prove a subadditive ergodic theorem. As the examples in Sections 7.4 and 7.5 should indicate, this is a useful generalization of the ergodic theorem. 

## **7.1 Definitions and Examples** 

_X_ 0 _, X_ 1 _, . . ._ is said to be a **stationary sequence** if for every _k_ , the shifted sequence { _Xk_ + _n, n_ ≥ 0} has the same distribution, that is, for each _m_ , ( _X_ 0 _, . . . , Xm_ ) and ( _Xk, . . . , Xk_ + _m_ ) have the same distribution. We begin by giving four examples that will be our constant companions. 

**Example 7.1.1.** _X_ 0 _, X_ 1 _, . . ._ are i.i.d. 

**Example 7.1.2.** Let _Xn_ be a Markov chain with transition probability _p_ ( _x, A_ ) and stationary distribution _π_ , that is, _π_ ( _A_ ) = � _π_ ( _dx_ ) _p_ ( _x, A_ ). If _X_ 0 has distribution _π_ then _X_ 0 _, X_ 1 _, . . ._ is a stationary sequence. A special case to keep in mind for counterexamples is the chain with state space _S_ = {0 _,_ 1} and transition probability _p_ ( _x,_ {1 − _x_ }) = 1. In this case, the stationary distribution has _π_ (0) = _π_ (1) = 1 _/_ 2 and ( _X_ 0 _, X_ 1 _, . . ._ ) = (0 _,_ 1 _,_ 0 _,_ 1 _, . . ._ ) or (1 _,_ 0 _,_ 1 _,_ 0 _, . . ._ ) with probability 1 _/_ 2 each. 

328 

_7.1 Definitions and Examples_ 

329 

**Example 7.1.3. Rotation of the circle.** Let _�_ = [0 _,_ 1), _F_ = Borel subsets, _P_ = Lebesgue measure. Let _θ_ ∈ (0 _,_ 1), and for _n_ ≥ 0, let _Xn_ ( _ω_ ) = ( _ω_ + _nθ_ ) mod 1, where _x_ mod 1 = _x_ − [ _x_ ], [ _x_ ] being the greatest integer ≤ _x_ . To see the reason for the name, map [0 _,_ 1) into **C** by _x_ → exp(2 _πix_ ). This example is a special case of the last one. Let _p_ ( _x,_ { _y_ }) = 1 if _y_ = ( _x_ + _θ_ ) mod 1. 

To make new examples from old, we can use: 

**Theorem 7.1.1.** _If X_ 0 _, X_ 1 _, . . . is a stationary sequence and g_ : **R**[{][0] _[,]_[1] _[,...]_[}] → **R** _is measurable then Yk_ = _g_ ( _Xk, Xk_ +1 _, . . ._ ) _is a stationary sequence._ 

**==> picture [325 x 12] intentionally omitted <==**

**==> picture [146 x 11] intentionally omitted <==**

To check stationarity now, we observe 

**==> picture [240 x 51] intentionally omitted <==**

which proves the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

**Example 7.1.4. Bernoulli shift.** _�_ = [0 _,_ 1), _F_ = Borel subsets, _P_ = Lebesgue measure. _Y_ 0( _ω_ ) = _ω_ and for _n_ ≥ 1, let _Yn_ ( _ω_ ) = (2 _Yn_ −1( _ω_ )) mod 1. This example is a special case of (1.1). Let _X_ 0 _, X_ 1 _, . . ._ be i.i.d. with _P_ ( _Xi_ = 0) = _P_ ( _Xi_ = 1) = 1 _/_ 2, and let _g_ ( _x_ ) =[�][∞] _i_ =0 _[x][i]_[2][−][(] _[i]_[+][1)][. The name comes from the fact that multiplying] by 2 shifts the _X_ ’s to the left. This example is also a special case of Example 7.1.2. Let _p_ ( _x,_ { _y_ }) = 1 if _y_ = (2 _x_ ) mod 1. 

Examples 7.1.3 and 7.1.4 are special cases of the following situation. 

**Example 7.1.5.** Let ( _�, F, P_ ) be a probability space. A measurable map _ϕ_ : _�_ → _�_ is said to be **measure preserving** if _P_ ( _ϕ_[−][1] _A_ ) = _P_ ( _A_ ) for all _A_ ∈ _F_ . Let _ϕ[n]_ be the _n_ th iterate of _ϕ_ defined inductively by _ϕ[n]_ = _ϕ_ ( _ϕ[n]_[−][1] ) for _n_ ≥ 1, where _ϕ_[0] ( _ω_ ) = _ω_ . We claim that if _X_ ∈ _F_ , then _Xn_ ( _ω_ ) = _X_ ( _ϕ[n] ω_ ) defines a stationary sequence. To check this, let _B_ ∈ _R[n]_[+][1] and _A_ = { _ω_ : ( _X_ 0( _ω_ ) _, . . . , Xn_ ( _ω_ )) ∈ _B_ }. Then 

_P_ (( _Xk, . . . , Xk_ + _n_ ) ∈ _B_ ) = _P_ ( _ϕ[k] ω_ ∈ _A_ ) = _P_ ( _ω_ ∈ _A_ ) = _P_ (( _X_ 0 _, . . . , Xn_ ) ∈ _B_ ) 

The last example is more than an important example. In fact, it is the only example! If _Y_ 0 _, Y_ 1 _, . . ._ is a stationary sequence taking values in a nice space, Kolmogorov’s extension theorem, Theorem A.3.1, allows us to construct a measure _P_ on sequence space ( _S_[{][0] _[,]_[1] _[,...]_[}] , _S_[{][0] _[,]_[1] _[,...]_[}] ), so that the sequence _Xn_ ( _ω_ ) = _ωn_ has the 

_Ergodic Theorems_ 

330 

same distribution as that of { _Yn, n_ ≥ 0}. If we let _ϕ_ be the shift operator, that is, _ϕ_ ( _ω_ 0 _, ω_ 1 _, . . ._ ) = ( _ω_ 1 _, ω_ 2 _, . . ._ ), and let _X_ ( _ω_ ) = _ω_ 0, then _ϕ_ is measure preserving and _Xn_ ( _ω_ ) = _X_ ( _ϕ[n] ω_ ) _._ 

In some situations, such as in the proof of Theorem 7.3.3 below, it is useful to observe: 

**Theorem 7.1.2.** _Any stationary sequence_ { _Xn , n_ ≥ 0} _can be embedded in a two-sided stationary sequence_ { _Yn_ : _n_ ∈ **Z** } _._ 

_Proof._ We observe that 

**==> picture [291 x 11] intentionally omitted <==**

is a consistent set of finite dimensional distributions, so a trivial generalization of the Kolmogorov extension theorem implies there is a measure _P_ on ( _S_ **[Z]** , _S_ **[Z]** ) so that the variables _Yn_ ( _ω_ ) = _ωn_ have the desired distributions. ■ 

In view of the observations above, it suffices to give our definitions and prove our results in the setting of Example 7.1.5. Thus, our basic setup consists of 

**==> picture [220 x 39] intentionally omitted <==**

We will now give some important definitions. Here and in what follows we assume _ϕ_ is measure-preserving. A set _A_ ∈ _F_ is said to be **invariant** if _ϕ_[−][1] _A_ = _A_ . (Here, as usual, two sets are considered to be equal if their symmetric difference has probability 0.) Some authors call _A_ **almost invariant** if _P_ ( _A�ϕ_[−][1] ( _A_ )) = 0. We call such sets invariant and call _B_ **invariant in the strict sense** if _B_ = _ϕ_[−][1] ( _B_ ). 

**Exercise 7.1.1.** Show that the class of invariant events _I_ is a _σ_ -field, and _X_ ∈ _I_ if and only if _X_ is **invariant** , that is, _X_ ◦ _ϕ_ = _X_ a.s. 

**Exercise 7.1.2.** (i) Let _A_ be any set, let _B_ = ∪[∞] _n_ =0 _[ϕ]_[−] _[n]_[(] _[A]_[). Show] _[ ϕ]_[−][1][(] _[B]_[)][ ⊂] _[B]_[. (ii)] Let _B_ be any set with _ϕ_[−][1] ( _B_ ) ⊂ _B_ and let _C_ = ∩[∞] _n_ =0 _[ϕ]_[−] _[n]_[(] _[B]_[). Show that] _[ ϕ]_[−][1][(] _[C]_[)][ =] _C_ . (iii) Show that _A_ is almost invariant if and only if there is a _C_ invariant in the strict sense with _P_ ( _A�C_ ) = 0 _._ 

A measure-preserving transformation on ( _�, F, P_ ) is said to be **ergodic** if _I_ is trivial, that is, for every _A_ ∈ _I_ , _P_ ( _A_ ) ∈{0 _,_ 1}. If _ϕ_ is not ergodic, then the space can be split into two sets _A_ and _A[c]_ , each having positive measure so that _ϕ_ ( _A_ ) = _A_ and _ϕ_ ( _A[c]_ ) = _A[c]_ . In words, _ϕ_ is not “irreducible.” 

To investigate further the meaning of ergodicity, we return to our examples, renumbering them because the new focus is on checking ergodicity. 

_7.1 Definitions and Examples_ 

331 

**Example 7.1.6. i.i.d. sequence.** We begin by observing that if _�_ = **R**[{][0] _[,]_[1] _[,...]_[}] and _ϕ_ is the shift operator, then an invariant set _A_ has { _ω_ : _ω_ ∈ _A_ } = { _ω_ : _ϕω_ ∈ _A_ } ∈ _σ_ ( _X_ 1 _, X_ 2 _, . . ._ ). Iterating gives 

**==> picture [221 x 12] intentionally omitted <==**

so _I_ ⊂ _T_ . For an i.i.d. sequence, Kolmogorov’s 0-1 law implies _T_ is trivial, so _I_ is trivial, and the sequence is ergodic (i.e., when the corresponding measure is put on sequence space _�_ = **R**[{][0] _[,]_[1] _[,]_[2] _[,,...]_[}] the shift is). 

**Example 7.1.7. Markov chains.** Suppose the state space _S_ is countable and the stationary distribution has _π_ ( _x_ ) _>_ 0 for all _x_ ∈ _S_ . By Theorems 6.5.4 and 6.4.5, all states are recurrent, and we can write _S_ = ∪ _Ri_ , where the _Ri_ are disjoint irreducible closed sets. If _X_ 0 ∈ _Ri_ , then with probability 1, _Xn_ ∈ _Ri_ for all _n_ ≥ 1 so { _ω_ : _X_ 0( _ω_ ) ∈ _Ri_ } ∈ _I_ . The last observation shows that if the Markov chain is not irreducible, then the sequence is not ergodic. To prove the converse, observe that if _A_ ∈ _I_ , 1 _A_ ◦ _θn_ = 1 _A_ where _θn_ ( _ω_ 0 _, ω_ 1 _, . . ._ ) = ( _ωn, ωn_ +1 _, . . ._ ). So if we let _Fn_ = _σ_ ( _X_ 0 _, . . . , Xn_ ), the shift invariance of 1 _A_ and the Markov property imply 

**==> picture [174 x 10] intentionally omitted <==**

where _h_ ( _x_ ) = _Ex_ 1 _A_ . L´evy’s 0-1 law implies that the left-hand side converges to 1 _A_ as _n_ →∞. If _Xn_ is irreducible and recurrent, then for any _y_ ∈ _S_ , the righthand side = _h_ ( _y_ ) i.o., so either _h_ ( _x_ ) ≡ 0 or _h_ ( _x_ ) ≡ 1, and _Pπ_ ( _A_ ) ∈{0 _,_ 1}. This example also shows that _I_ and _T_ may be different. When the transition probability _p_ is irreducible _I_ is trivial, but if all the states have period _d >_ 1, _T_ is not. In Theorem 6.7.3, we showed that if _S_ 0 _, . . . , Sd_ −1 is the cyclic decomposition of _S_ , then _T_ = _σ_ ({ _X_ 0 ∈ _Sr_ } : 0 ≤ _r < d_ ) _._ 

**Example 7.1.8. Rotation of the circle** is not ergodic if _θ_ = _m/n_ where _m < n_ are positive integers. If _B_ is a Borel subset of [0 _,_ 1 _/n_ ) and 

**==> picture [92 x 14] intentionally omitted <==**

then _A_ is invariant. Conversely, if _θ_ is irrational, then _ϕ_ is ergodic. To prove this, we need a fact from Fourier analysis. If _f_ is a measurable function on [0 _,_ 1) with � _f_[2] ( _x_ ) _dx <_ ∞, then _f_ can be written as _f_ ( _x_ ) =[�] _k[c][k][e]_[2] _[πikx]_[where the equality] is in the sense that as _K_ →∞ 

**==> picture [150 x 33] intentionally omitted <==**

and this is possible for only one choice of the coefficients _ck_ = � _f_ ( _x_ ) _e_[−][2] _[πikx] dx_ . Now 

**==> picture [215 x 25] intentionally omitted <==**

_Ergodic Theorems_ 

332 

The uniqueness of the coefficients _ck_ implies that _f_ ( _ϕ_ ( _x_ )) = _f_ ( _x_ ) if and only if _ck_ ( _e_[2] _[πikθ]_ − 1) = 0. If _θ_ is irrational, this implies _ck_ = 0 for _k_ ̸= 0, so _f_ is constant. Applying the last result to _f_ = 1 _A_ with _A_ ∈ _I_ shows that _A_ = ∅ or [0 _,_ 1) a.s. 

**Exercise 7.1.3.** _A direct proof of ergodicity._ (i) Show that if _θ_ is irrational, _xn_ = _nθ_ mod 1 is dense in [0,1). Hint: All the _xn_ are distinct, so for any _N <_ ∞, | _xn_ − _xm_ | ≤ 1 _/N_ for some _m < n_ ≤ _N_ . (ii) Use Exercise A.2.1 to show that if _A_ is a Borel set with | _A_ | _>_ 0, then for any _δ >_ 0 there is an interval _J_ = [ _a, b_ ) so that | _A_ ∩ _J_ | _>_ (1 − _δ_ )| _J_ |. (iii) Combine this with (i) to conclude _P_ ( _A_ ) = 1. 

**Example 7.1.9. Bernoulli shift** is ergodic. To prove this, we recall that the stationary sequence _Yn_ ( _ω_ ) = _ϕ[n]_ ( _ω_ ) can be represented as 

**==> picture [101 x 32] intentionally omitted <==**

where _X_ 0 _, X_ 1 _, . . ._ are i.i.d. with _P_ ( _Xk_ = 1) = _P_ ( _Xk_ = 0) = 1 _/_ 2, and use the following fact: 

**Theorem 7.1.3.** _Let g_ : **R**[{][0] _[,]_[1] _[,...]_[}] → **R** _be measurable. If X_ 0 _, X_ 1 _, . . . is an ergodic stationary sequence, then Yk_ = _g_ ( _Xk, Xk_ +1 _, . . ._ ) _is ergodic._ 

_Proof._ Suppose _X_ 0 _, X_ 1 _, . . ._ is defined on sequence space with _Xn_ ( _ω_ ) = _ωn_ . If _B_ has { _ω_ : ( _Y_ 0 _, Y_ 1 _, . . ._ ) ∈ _B_ } = { _ω_ : ( _Y_ 1 _, Y_ 2 _, . . ._ ) ∈ _B_ } then _A_ = { _ω_ : ( _Y_ 0 _, Y_ 1 _, . . ._ ) ∈ _B_ } is shift invariant. ■ 

**Exercise 7.1.4.** Use Fourier analysis as in Example 7.1.3 to prove that Example 7.1.4 is ergodic. 

## _**Exercises**_ 

**7.1.5. Continued fractions.** Let _ϕ_ ( _x_ ) = 1 _/x_ − [1 _/x_ ] for _x_ ∈ (0 _,_ 1) and _A_ ( _x_ ) = [1 _/x_ ], where [1 _/x_ ] = the largest integer ≤ 1 _/x_ . _an_ = _A_ ( _ϕ[n] x_ ), _n_ = 0 _,_ 1 _,_ 2 _, . . ._ gives the continued fraction representation of _x_ , that is, 

**==> picture [171 x 11] intentionally omitted <==**

Show that _ϕ_ preserves _µ_ ( _A_ ) = log1 2 � _A_ 1 _dx_ + _x_ for _A_ ⊂ (0 _,_ 1). 

**Remark.** In his 1959 monograph, Kac claimed that it was “entirely trivial” to check that _ϕ_ is ergodic, but retracted his claim in a later footnote. We leave it to the reader to construct a proof or look up the answer in Ryll-Nardzewski (1951). Chapter 9 of L´evy (1937) is devoted to this topic and is still interesting reading today. 

**7.1.6. Independent blocks.** Let _X_ 1 _, X_ 2 _, . . ._ be a stationary sequence. Let _n <_ ∞ and let _Y_ 1 _, Y_ 2 _, . . ._ be a sequence so that ( _Ynk_ +1 _, . . . , Yn_ ( _k_ +1)), _k_ ≥ 0 are 

_7.2 Birkhoff’s Ergodic Theorem_ 

333 

i.i.d. and ( _Y_ 1 _, . . . , Yn_ ) = ( _X_ 1 _, . . . , Xn_ ). Finally, let _ν_ be uniformly distributed on {1 _,_ 2 _, . . . , n_ }, independent of _Y_ , and let _Zm_ = _Yν_ + _m_ for _m_ ≥ 1. Show that _Z_ is stationary and ergodic. 

## **7.2 Birkhoff’s Ergodic Theorem** 

Throughout this section, _ϕ_ is a measure-preserving transformation on ( _�, F, P_ ). See Example 7.1.5 for details. We begin by proving a result that is usually referred to as: 

**Theorem 7.2.1. The ergodic theorem.** _For any X_ ∈ _L_[1] _,_ 

**==> picture [188 x 33] intentionally omitted <==**

This result, due to Birkhoff (1931), is sometimes called the pointwise or individual ergodic theorem because of the a.s. convergence in the conclusion. When the sequence is ergodic, the limit is the mean _EX_ . In this case, if we take _X_ = 1 _A_ , it follows that the asymptotic fraction of time _ϕ[m]_ ∈ _A_ is _P_ ( _A_ ). 

The proof we give is based on an odd integration inequality due to Yosida and Kakutani (1939). We follow Garsia (1965). The proof is not intuitive, but none of the steps are difficult. 

**Lemma 7.2.2. Maximal ergodic lemma.** _Let Xj_ ( _ω_ ) = _X_ ( _ϕ[j] ω_ ) _, Sk_ ( _ω_ ) = _X_ 0( _ω_ ) + · · · + _Xk_ −1( _ω_ ) _, and Mk_ ( _ω_ ) = max(0 _, S_ 1( _ω_ ) _, . . . , Sk_ ( _ω_ )) _. Then E_ ( _X_ ; _Mk >_ 0) ≥ 0 _._ 

_Proof._ If _j_ ≤ _k_ , then _Mk_ ( _ϕω_ ) ≥ _Sj_ ( _ϕω_ ), so adding _X_ ( _ω_ ) gives 

**==> picture [206 x 12] intentionally omitted <==**

and rearranging we have 

**==> picture [198 x 12] intentionally omitted <==**

Trivially, _X_ ( _ω_ ) ≥ _S_ 1( _ω_ ) − _Mk_ ( _ϕω_ ), since _S_ 1( _ω_ ) = _X_ ( _ω_ ) and _Mk_ ( _ϕω_ ) ≥ 0. Therefore 

**==> picture [293 x 61] intentionally omitted <==**

Now _Mk_ ( _ω_ ) = 0 and _Mk_ ( _ϕω_ ) ≥ 0 on { _Mk >_ 0} _[c]_ , so the last expression is 

**==> picture [140 x 25] intentionally omitted <==**

since _ϕ_ is measure preserving. 

**==> picture [9 x 8] intentionally omitted <==**

_Ergodic Theorems_ 

334 

_Proof of Theorem 7.2.1. E_ ( _X_ | _I_ ) is invariant under _ϕ_ (see Exercise 7.1.1), so letting _X_[′] = _X_ − _E_ ( _X_ | _I_ ) we can assume without loss of generality that _E_ ( _X_ | _I_ ) = 0. Let ¯ ¯ _X_ = lim sup _Sn/n_ , let _ϵ >_ 0, and let _D_ = { _ω_ : _X_ ( _ω_ ) _> ϵ_ }. Our goal is to prove that _P_ ( _D_ ) = 0. _X_[¯] ( _ϕω_ ) = _X_[¯] ( _ω_ ), so _D_ ∈ _I_ . Let 

**==> picture [299 x 68] intentionally omitted <==**

Since _X_[∗] ( _ω_ ) = ( _X_ ( _ω_ ) − _ϵ_ )1 _D_ ( _ω_ ) and _D_ = {lim sup _Sk/k > ϵ_ }, it follows that 

**==> picture [141 x 27] intentionally omitted <==**

Lemma 7.2.2 implies that _E_ ( _X_[∗] ; _Fn_ ) ≥ 0. Since _E_ | _X_[∗] | ≤ _E_ | _X_ | + _ϵ <_ ∞, the dominated convergence theorem implies _E_ ( _X_[∗] ; _Fn_ ) → _E_ ( _X_[∗] ; _F_ ), and it follows that _E_ ( _X_[∗] ; _F_ ) ≥ 0. The last conclusion looks innocent, but _F_ = _D_ ∈ _I_ , so it implies 

**==> picture [312 x 11] intentionally omitted <==**

since _E_ ( _X_ | _I_ ) = 0. The last inequality implies that 

**==> picture [153 x 11] intentionally omitted <==**

and since _ϵ >_ 0 is arbitrary, it follows that lim sup _Sn/n_ ≤ 0. Applying the last result to − _X_ shows that _Sn/n_ → 0 a.s. 

The clever part of the proof is over, and the rest is routine. To prove that convergence occurs in _L_[1] , let 

_XM_[′][(] _[ω]_[)][ =] _[ X]_[(] _[ω]_[)1][(][|] _[X]_[(] _[ω]_[)][|≤] _[M]_[)] and _XM_[′′][(] _[ω]_[)][ =] _[ X]_[(] _[ω]_[)][ −] _[X] M_[′][(] _[ω]_[)] 

The part of the ergodic theorem we have proved implies 

**==> picture [158 x 34] intentionally omitted <==**

Since _XM_[′][is bounded, the bounded convergence theorem implies] 

**==> picture [169 x 34] intentionally omitted <==**

To handle _X_[′′] _M_[, we observe] 

**==> picture [237 x 34] intentionally omitted <==**

335 

_7.2 Birkhoff’s Ergodic Theorem_ 

and _E_ | _E_ ( _XM_[′′][|] _[I]_[)][| ≤] _[EE]_[(][|] _[X] M_[′′][||] _[I]_[)][ =] _[ E]_[|] _[X] M_[′′][|][. So] 

**==> picture [215 x 96] intentionally omitted <==**

and it follows that 

As _M_ →∞, _E_ | _XM_[′′][| →][0][by][the][dominated][convergence][theorem,][which][com-] pletes the proof. ■ 

**Exercise 7.2.1.** Show that if _X_ ∈ _L[p]_ with _p >_ 1, then the convergence in Theorem 7.2.1 occurs in _L[p] ._ 

**Exercise 7.2.2.** (i) Show that if _gn_ ( _ω_ ) → _g_ ( _ω_ ) a.s. and _E_ (sup _k_ | _gk_ ( _ω_ )|) _<_ ∞, then 

**==> picture [164 x 33] intentionally omitted <==**

(ii) Show that if we suppose only that _gn_ → _g_ in _L_[1] , we get _L_[1] convergence. 

Before turning to examples, we would like to prove a useful result that is a simple consequence of Lemma 7.2.2: 

**Theorem 7.2.3. Wiener’s maximal inequality.** _Let Xj_ ( _ω_ ) = _X_ ( _ϕ[j] ω_ ) _, Sk_ ( _ω_ ) = _X_ 0( _ω_ ) + · · · + _Xk_ −1( _ω_ ) _, Ak_ ( _ω_ ) = _Sk_ ( _ω_ ) _/k, and Dk_ = max( _A_ 1 _, . . . , Ak_ ) _. If α >_ 0 _, then_ 

**==> picture [106 x 13] intentionally omitted <==**

_Proof._ Let _B_ = { _Dk > α_ }. Applying Lemma 7.2.2 to _X_[′] = _X_ − _α_ , with _Xj_[′][(] _[ω]_[)][ =] _X_[′] ( _ϕ[j] ω_ ), _Sk_[′][=] _[ X]_ 0[′][(] _[ω]_[)][ + · · · +] _[ X] k_[′] −1[,][and] _[M] k_[′][=][ max(0] _[, S]_ 1[′] _[, . . . , S] k_[′][),][we][conclude] that _E_ ( _X_[′] ; _Mk_[′] _[>]_[ 0)][ ≥][0. Since][ {] _[M] k_[′] _[>]_[ 0][} = {] _[D][k][> α]_[} ≡] _[B]_[, it follows that] 

**==> picture [266 x 25] intentionally omitted <==**

**Exercise 7.2.3.** Use Lemma 7.2.3 and the truncation argument at the end of the proof of Theorem 7.2.2 to conclude that if Theorem 7.2.2 holds for bounded r.v.’s, then it holds whenever _E_ | _X_ | _<_ ∞. 

Our next step is to see what Theorem 7.2.2 says about our examples. 

336 

_Ergodic Theorems_ 

**Example 7.2.1. i.i.d. sequences.** Since _I_ is trivial, the ergodic theorem implies that 

**==> picture [152 x 33] intentionally omitted <==**

The a.s. convergence is the strong law of large numbers. 

**Remark.** We can prove the _L_[1] convergence in the law of large numbers without invoking the ergodic theorem. To do this, note that 

**==> picture [238 x 34] intentionally omitted <==**

and use Theorem 5.5.2 to conclude that _n_[1] � _nm_ =1 _[X] m_[+][→] _[EX]_[+][in] _[L]_[1][.][A][similar] result for the negative part and the triangle inequality now give the desired result. 

**Example 7.2.2. Markov chains.** Let _Xn_ be an irreducible Markov chain on a countable state space that has a stationary distribution _π_ . Let _f_ be a function with 

**==> picture [93 x 24] intentionally omitted <==**

In Example 7.1.7, we showed that _I_ is trivial, so applying the ergodic theorem to _f_ ( _X_ 0( _ω_ )) gives 

**==> picture [205 x 33] intentionally omitted <==**

For another proof of the almost sure convergence, see Exercise 6.6.4. 

**Example 7.2.3. Rotation of the circle.** _�_ = [0 _,_ 1) _ϕ_ ( _ω_ ) = ( _ω_ + _θ_ ) mod 1. Suppose that _θ_ ∈ (0 _,_ 1) is irrational, so that by a result in Section 7.1 _I_ is trivial. If we set _X_ ( _ω_ ) = 1 _A_ ( _ω_ ), with _A_ a Borel subset of [0,1), then the ergodic theorem implies 

**==> picture [122 x 34] intentionally omitted <==**

where | _A_ | denotes the Lebesgue measure of _A_ . The last result for _ω_ = 0 is usually called **Weyl’s equidistribution theorem** , although Bohl and Sierpinski should also get credit. For the history and a nonprobabilistic proof, see Hardy and Wright (1959), pp. 390–393. 

To recover the number theoretic result, we will now show that: 

**Theorem 7.2.4.** _If A_ = [ _a, b_ ) _then the exceptional set is_ ∅ _._ 

_7.2 Birkhoff’s Ergodic Theorem_ 

337 

_Proof._ Let _Ak_ = [ _a_ + 1 _/k, b_ − 1 _/k_ ). If _b_ − _a >_ 2 _/k_ , the ergodic theorem implies 

**==> picture [134 x 34] intentionally omitted <==**

for _ω_ ∈ _�k_ with _P_ ( _�k_ ) = 1. Let _G_ = ∩ _�k_ , where the intersection is over integers _k_ with _b_ − _a >_ 2 _/k_ . _P_ ( _G_ ) = 1, so _G_ is dense in [0,1). If _x_ ∈ [0 _,_ 1) and _ωk_ ∈ _G_ with | _ωk_ − _x_ | _<_ 1 _/k_ , then _ϕ[m] ωk_ ∈ _Ak_ implies _ϕ[m] x_ ∈ _A_ , so 

**==> picture [158 x 33] intentionally omitted <==**

for all large enough _k_ . Noting that _k_ is arbitrary and applying similar reasoning to _A[c]_ shows 

**==> picture [234 x 33] intentionally omitted <==**

**Example 7.2.4. Benford’s law.** As Gelfand first observed, the equidistribution theorem says something interesting about 2 _[m]_ . Let _θ_ = log10 2, 1 ≤ _k_ ≤ 9, and _Ak_ = [log10 _k,_ log10( _k_ + 1)), where log10 _y_ is the logarithm of _y_ to the base 10. Taking _x_ = 0 in the last result, we have 

**==> picture [149 x 33] intentionally omitted <==**

A little thought reveals that the first digit of 2 _[m]_ is _k_ if and only if _mθ_ mod 1 ∈ _Ak_ . The numerical values of the limiting probabilities are 

**==> picture [318 x 22] intentionally omitted <==**

The limit distribution on {1 _, . . . ,_ 9} is called Benford’s (1938) law, although it was discovered by Newcomb (1881). As Raimi (1976) explains, in many tables the observed frequency with which _k_ appears as a first digit is approximately log10(( _k_ + 1) _/k_ ). Some of the many examples that are supposed to follow Benford’s law are census populations of 3259 counties, 308 numbers from _Reader’s Digest_ , areas of 335 rivers, and 342 addresses of _American Men of Science_ . The next table compares the percentages of the observations in the first five categories to Benford’s law: 

||1|2|3|4|5|
|---|---|---|---|---|---|
|Census|33.9|20.4|14.2|8.1|7.2|
|_Reader’s Digest_|33.4|18.5|12.4|7.5|7.1|
|Rivers|31.0|16.4|10.7|11.3|7.2|
|Benford’s Law|30.1|17.6|12.5|9.7|7.9|
|Addresses|28.9|19.2|12.6|8.8|8.5|



_Ergodic Theorems_ 

338 

The fits are far from perfect, but in each case Benford’s law matches the general shape of the observed distribution. 

**Example 7.2.5. Bernoulli shift.** _�_ = [0 _,_ 1), _ϕ_ ( _ω_ ) = (2 _ω_ ) mod 1. Let _i_ 1 _, . . . , ik_ ∈ {0 _,_ 1}, let _r_ = _i_ 12[−][1] + · · · + _ik_ 2[−] _[k]_ , and let _X_ ( _ω_ ) = 1 if _r_ ≤ _ω < r_ + 2[−] _[k]_ . In words, _X_ ( _ω_ ) = 1 if the first _k_ digits of the binary expansion of _ω_ are _i_ 1 _, . . . , ik_ . The ergodic theorem implies that 

**==> picture [124 x 33] intentionally omitted <==**

that is, in almost every _ω_ ∈ [0 _,_ 1) the pattern _i_ 1 _, . . . , ik_ occurs with its expected frequency. Since there are only a countable number of patterns of finite length, it follows that almost every _ω_ ∈ [0 _,_ 1) is **normal** , that is, all patterns occur with their expected frequency. This is the binary version of Borel’s (1909) normal number theorem. 

## **7.3 Recurrence** 

In this section, we will study the recurrence properties of stationary sequences. Our first result is an application of the ergodic theorem. Let _X_ 1 _, X_ 2 _, . . ._ be a stationary sequence taking values in **R** _[d]_ , let _Sk_ = _X_ 1 + · · · + _Xk_ , let _A_ = { _Sk_ ̸= 0 for all _k_ ≥ 1}, and let _Rn_ = |{ _S_ 1 _, . . . , Sn_ }| be the number of points visited at time _n_ . Kesten, Spitzer, and Whitman (see Spitzer, 1964, p. 40) proved the next result when the _Xi_ are i.i.d. In that case, _I_ is trivial, so the limit is _P_ ( _A_ ). 

**Theorem 7.3.1.** _As n_ →∞ _, Rn/n_ → _E_ (1 _A_ | _I_ ) _a.s._ 

_Proof._ Suppose _X_ 1 _, X_ 2 _, . . ._ are constructed on ( **R** _[d]_ )[{][0] _[,]_[1] _[,...]_[}] with _Xn_ ( _ω_ ) = _ωn_ , and let _ϕ_ be the shift operator. It is clear that 

**==> picture [85 x 31] intentionally omitted <==**

since the right-hand side = |{ _m_ : 1 ≤ _m_ ≤ _n, Sℓ_ ̸= _Sm_ for all _ℓ> m_ }|. Using the ergodic theorem now gives 

**==> picture [133 x 15] intentionally omitted <==**

To prove the opposite inequality, let _Ak_ = { _S_ 1 ̸= 0 _, S_ 2 ̸= 0 _, . . . , Sk_ ̸= 0}. It is clear that 

**==> picture [107 x 33] intentionally omitted <==**

_7.3 Recurrence_ 

339 

since the sum on the right-hand side = |{ _m_ : 1 ≤ _m_ ≤ _n_ − _k, Sℓ_ ̸= _Sm_ for _m < ℓ_ ≤ _m_ + _k_ }|. Using the ergodic theorem now gives 

**==> picture [114 x 18] intentionally omitted <==**

As _k_ ↑∞, _Ak_ ↓ _A_ , so the monotone convergence theorem for conditional expectations, (c) in Theorem 5.1.2, implies 

**==> picture [144 x 11] intentionally omitted <==**

and the proof is complete. 

**==> picture [9 x 8] intentionally omitted <==**

**Exercise 7.3.1.** Let _gn_ = _P_ ( _S_ 1 ̸= 0 _, . . . , Sn_ ̸= 0) for _n_ ≥ 1 and _g_ 0 = 1. Show that _ERn_ =[�] _[n] m_ =1 _[g][m]_[−][1] _[.]_ 

From Theorem 7.3.1, we get a result about the recurrence of random walks with stationary increments that is (for integer-valued random walks) a generalization of the Chung-Fuchs theorem, 4.2.7. 

**Theorem 7.3.2.** _Let X_ 1 _, X_ 2 _, . . . be a stationary sequence taking values in_ **Z** _with E_ | _Xi_ | _<_ ∞ _. Let Sn_ = _X_ 1 + · · · + _Xn, and let A_ = { _S_ 1 ̸= 0 _, S_ 2 ̸= 0 _, . . ._ } _. (i) If E_ ( _X_ 1| _I_ ) = 0 _, then P_ ( _A_ ) = 0 _. (ii) If P_ ( _A_ ) = 0 _, then P_ ( _Sn_ = 0 _i.o._ ) = 1 _._ 

**Remark.** In words, mean zero implies recurrence. The condition _E_ ( _X_ 1| _I_ ) = 0 is needed to rule out trivial examples that have mean 0 but are a combination of a sequence with positive and negative means, for example, _P_ ( _Xn_ = 1 for all _n_ ) = _P_ ( _Xn_ = −1 for all _n_ ) = 1 _/_ 2 _._ 

_Proof._ If _E_ ( _X_ 1| _I_ ) = 0, then the ergodic theorem implies _Sn/n_ → 0 a.s. Now 

**==> picture [300 x 28] intentionally omitted <==**

for any _K_ and the right-hand side ↓ 0 as _K_ ↑∞. The last conclusion leads easily to 

**==> picture [121 x 27] intentionally omitted <==**

Since _Rn_ ≤ 1 + 2 max1≤ _k_ ≤ _n_ | _Sk_ |, it follows that _Rn/n_ → 0, and Theorem 7.3.1 implies _P_ ( _A_ ) = 0 _._ 

Let _Fj_ = { _Si_ ̸= 0 for _i < j, Sj_ = 0} and _Gj,k_ = { _Sj_ + _i_ − _Sj_ ̸= 0 for _i < k_ , _Sj_ + _k_ − _Sj_ = 0}. _P_ ( _A_ ) = 0 implies that[�] _P_ ( _Fk_ ) = 1. Stationarity implies 

_Ergodic Theorems_ 

340 

_P_ ( _Gj,k_ ) = _P_ ( _Fk_ ), and for fixed _j_ the _Gj,k_ are disjoint, so ∪ _kGj,k_ = _�_ a.s. It follows that 

**==> picture [255 x 27] intentionally omitted <==**

On _Fj_ ∩ _Gj,k_ , _Sj_ = 0 and _Sj_ + _k_ = 0, so we have shown _P_ ( _Sn_ = 0 at least two times) = 1. Repeating the last argument shows _P_ ( _Sn_ = 0 at least _k_ times) = 1 for all _k_ , and the proof is complete. ■ 

**Exercise 7.3.2.** Imitate the proof of (i) in Theorem 7.3.2 to show that if we assume _P_ ( _Xi >_ 1) = 0, _EXi >_ 0, and the sequence _Xi_ is ergodic in addition to the hypotheses of Theorem 7.3.2, then _P_ ( _A_ ) = _EXi_ . 

**Remark.** This result was proved for asymmetric simple random walk in Exercise 4.1.13. It is interesting to note that we can use martingale theory to prove a result for random walks that do not skip over integers on the way down; see Exercise 5.7.7. 

Extending the reasoning in the proof of part (ii) of Theorem 7.3.2 gives a result of Kac (1947b). Let _X_ 0 _, X_ 1 _, . . ._ be a stationary sequence taking values in ( _S, S_ ). Let _A_ ∈ _S_ , let _T_ 0 = 0, and for _n_ ≥ 1, let _Tn_ = inf{ _m > Tn_ −1 : _Xm_ ∈ _A_ } be the time of the _n_ th return to _A_ . 

**Theorem 7.3.3.** _If P_ ( _Xn_ ∈ _A at least once_ ) = 1 _, then under P_ (·| _X_ 0 ∈ _A_ ) _, tn_ = _Tn_ − _Tn_ −1 _is a stationary sequence with E_ ( _T_ 1| _X_ 0 ∈ _A_ ) = 1 _/P_ ( _X_ 0 ∈ _A_ ) _._ 

**Remark.** If _Xn_ is an irreducible Markov chain on a countable state space _S_ starting from its stationary distribution _π_ , and _A_ = { _x_ }, then Theorem 7.3.3 says _ExTx_ = 1 _/π_ ( _x_ ), which is Theorem 6.5.5. Theorem 7.3.3 extends that result to an arbitrary _A_ ⊂ _S_ and drops the assumption that _Xn_ is a Markov chain. 

_Proof._ We first show that under _P_ (·| _X_ 0 ∈ _A_ ), _t_ 1 _, t_ 2 _, . . ._ is stationary. To cut down on _. . ._ ’s, we will only show that 

**==> picture [249 x 11] intentionally omitted <==**

It will be clear that the same proof works for any finite dimensional distribution. Our first step is to extend { _Xn, n_ ≥ 0} to a two-sided stationary sequence { _Xn, n_ ∈ **Z** } using Theorem 7.1.2. Let _Ck_ = { _X_ −1 ∈ _/ A, . . . , X_ − _k_ +1 ∈ _/ A, X_ − _k_ ∈ _A_ } _._ 

**==> picture [193 x 15] intentionally omitted <==**

The last event has the same probability as { _Xk_ ∈ _/ A_ for 1 ≤ _k_ ≤ _K_ }, so letting _K_ →∞, we get _P_ �∪[∞] _k_ =1 _[C][k]_ � = 1. To prove the desired stationarity, we let 

_7.3 Recurrence_ 

341 

_Ij,k_ = { _i_ ∈ [ _j, k_ ] : _Xi_ ∈ _A_ } and observe that 

**==> picture [328 x 151] intentionally omitted <==**

To complete the proof, we compute 

**==> picture [348 x 72] intentionally omitted <==**

since the _Ck_ are disjoint and their union has probability 1. 

■ 

In the next two exercises, we continue to use the notation of Theorem 7.3.3. 

**Exercise 7.3.3.** Show that if _P_ ( _Xn_ ∈ _A_ at least once) = 1 and _A_ ∩ _B_ = ∅, then 

**==> picture [190 x 32] intentionally omitted <==**

When _A_ = { _x_ } and _Xn_ is a Markov chain, this is the “cycle trick” for defining a stationary measure. See Theorem 6.5.2. 

¯ **Exercise 7.3.4.** Consider the special case in which _Xn_ ∈{0 _,_ 1}, and let _P_ = _P_ (·| _X_ 0 = 1). Here _A_ = {1} and so _T_ 1 = inf{ _m >_ 0 : _Xm_ = 1}. Show _P_ ( _T_ 1 = _n_ ) = _P_ ¯ ( _T_ 1 ≥ _n_ ) _/ET_ ¯ 1. When _t_ 1 _, t_ 2 _, . . ._ are i.i.d., this reduces to the formula for the first waiting time in a stationary renewal process. 

In checking the hypotheses of Kac’s theorem, a result Poincar´e proved in 1899 is useful. First, we need a definition. Let _TA_ = inf{ _n_ ≥ 1 : _ϕ[n]_ ( _ω_ ) ∈ _A_ } _._ 

**Theorem 7.3.4.** _Suppose ϕ_ : _�_ → _� preserves P , that is, P_ ◦ _ϕ_[−][1] = _P . (i) TA <_ ∞ _a.s. on A, that is, P_ ( _ω_ ∈ _A, TA_ = ∞) = 0 _. (ii)_ { _ϕ[n]_ ( _ω_ ) ∈ _A i.o._ } ⊃ _A. (iii) If ϕ is ergodic and P_ ( _A_ ) _>_ 0 _, then P_ ( _ϕ[n]_ ( _ω_ ) ∈ _A i.o._ ) = 1 _._ 

_Ergodic Theorems_ 

342 

**Remark.** Note that in (i) and (ii) we assume only that _ϕ_ is measure-preserving. Extrapolating from Markov chain theory, the conclusions can be “explained” by noting that (i) the existence of a stationary distribution implies the sequence is recurrent, and (ii) since we start in _A_ , we do not have to assume irreducibility. Conclusion (iii) is, of course, a consequence of the ergodic theorem, but as the self-contained proof below indicates, it is a much simpler fact. 

_Proof._ Let _B_ = { _ω_ ∈ _A_ , _TA_ = ∞}. A little thought shows that if _ω_ ∈ _ϕ_[−] _[m] B_ , then _ϕ[m]_ ( _ω_ ) ∈ _A_ , but _ϕ[n]_ ( _ω_ ) ∈ _/ A_ for _n > m_ , so the _ϕ_[−] _[m] B_ are pairwise disjoint. The fact that _ϕ_ is measure-preserving implies _P_ ( _ϕ_[−] _[m] B_ ) = _P_ ( _B_ ), so we must have _P_ ( _B_ ) = 0 (or _P_ would have infinite mass). To prove (ii), note that for any _k_ , _ϕ[k]_ is measure-preserving, so (i) implies 

**==> picture [179 x 13] intentionally omitted <==**

**==> picture [172 x 11] intentionally omitted <==**

Since the last probability is 0 for all _k_ , (ii) follows. Finally, for (iii), note that _B_ ≡{ _ω_ : _ϕ[n]_ ( _ω_ ) ∈ _A_ i.o.} is invariant and ⊃ _A_ by (b), so _P_ ( _B_ ) _>_ 0, and it follows from ergodicity that _P_ ( _B_ ) = 1 _._ ■ 

## **7.4 A Subadditive Ergodic Theorem*** 

In this section we will prove Liggett’s (1985) version of Kingman’s (1968) 

**Theorem 7.4.1. Subadditive ergodic theorem.** _Suppose Xm,n,_ 0 ≤ _m < n satisfy:_ 

_(i) X_ 0 _,m_ + _Xm,n_ ≥ _X_ 0 _,n_ 

_(ii)_ { _Xnk,_ ( _n_ +1) _k , n_ ≥ 1} _is a stationary sequence for each k._ 

_(iii) The distribution of_ { _Xm,m_ + _k, k_ ≥ 1} _does not depend on m._ 

_(iv) EX_ 0[+] _,_ 1 _[<]_[ ∞] _[and for each][ n][,][ EX]_[0] _[,n]_[≥] _[γ]_[0] _[n][, where][ γ]_[0] _[>]_[ −∞] _[.]_ 

_Then_ 

- _(a)_ lim _n_ →∞ _EX_ 0 _,n/n_ = inf _m EX_ 0 _,m/m_ ≡ _γ_ 

- _(b) X_ = lim _n_ →∞ _X_ 0 _,n/n exists a.s. and in L_[1] _, so EX_ = _γ ._ 

- _(c) If all the stationary sequences in (ii) are ergodic then X_ = _γ a.s._ 

**Remark.** Kingman assumed (iv), but instead of (i)–(iii) he assumed that _Xℓ,m_ + _Xm,n_ ≥ _Xℓ,n_ for all _ℓ< m < n_ and that the distribution of { _Xm_ + _k,n_ + _k_ , 0 ≤ _m < n_ } does not depend on _k_ . In two of the four applications in the next section, these stronger conditions do not hold. 

Before giving the proof, which is somewhat lengthy, we will consider several examples for motivation. Since the validity of (ii) and (iii) in each case is clear, we will only check (i) and (iv). The first example shows that Theorem 7.4.1 contains the ergodic theorem, 7.2.1, as a special case. 

_7.4 A Subadditive Ergodic Theorem_ 

343 

**Example 7.4.1. Stationary sequences.** Suppose _ξ_ 1 _, ξ_ 2 _, . . ._ is a stationary sequence with _E_ | _ξk_ | _<_ ∞, and let _Xm,n_ = _ξm_ +1 + · · · + _ξn_ . Then _X_ 0 _,n_ = _X_ 0 _,m_ + _Xm,n_ , and (iv) holds. 

**Example 7.4.2. Range of random walk.** Suppose _ξ_ 1 _, ξ_ 2 _, . . ._ is a stationary sequence and let _Sn_ = _ξ_ 1 + · · · + _ξn_ . Let _Xm,n_ = |{ _Sm_ +1 _, . . . , Sn_ }|. It is clear that _X_ 0 _,m_ + _Xm,n_ ≥ _X_ 0 _,n_ . 0 ≤ _X_ 0 _,n_ ≤ _n_ , so (iv) holds. Applying (6.1) now gives _X_ 0 _,n/n_ → _X_ a.s. and in _L_[1] , but it does not tell us what the limit is. 

**Example 7.4.3. Longest common subsequences.** Given are ergodic stationary sequences _X_ 1 _, X_ 2 _, X_ 3 _, . . ._ and _Y_ 1 _, Y_ 2 _, Y_ 3 _, . . ._ Let _Lm,n_ = max{ _K_ : _Xik_ = _Yjk_ for 1 ≤ _k_ ≤ _K_ , where _m < i_ 1 _< i_ 2 · · · _< iK_ ≤ _n_ and _m < j_ 1 _< j_ 2 · · · _< jK_ ≤ _n_ }. It is clear that 

**==> picture [88 x 11] intentionally omitted <==**

so _Xm,n_ = − _Lm,n_ is subadditive. 0 ≤ _L_ 0 _,n_ ≤ _n_ so (iv) holds. Applying Theorem 7.4.1 now, we conclude that 

**==> picture [140 x 19] intentionally omitted <==**

**Exercise 7.4.1.** Suppose that in the last exercise _X_ 1 _, X_ 2 _, . . ._ and _Y_ 1 _, Y_ 2 _, . . ._ are i.i.d. and take the values 0 and 1 with probability 1 _/_ 2 each. (a) Compute _EL_ 1 and _EL_ 2 _/_ 2 to get lower bounds on _γ_ . (b) Show _γ <_ 1 by computing the expected number of _i_ and _j_ sequences of length _K_ = _an_ with the desired property. 

**Remark.** Chv´atal and Sankoff (1975) have shown 0 _._ 727273 ≤ _γ_ ≤ 0 _._ 866595 

**Example 7.4.4. Slow convergence.** Our final example shows that the convergence in (a) of Theorem 7.4.1 may occur arbitrarily slowly. Suppose _Xm,m_ + _k_ = _f_ ( _k_ ) ≥ 0, where _f_ ( _k_ ) _/k_ is decreasing. 

**==> picture [234 x 54] intentionally omitted <==**

The examples above should provide enough motivation for now. In the next section, we will give four more applications of Theorem 7.4.1. 

_Proof of Theorem 7.4.1._ There are four steps. The first, second, and fourth date back to Kingman (1968). The half-dozen proofs of subadditive ergodic theorems that exist all do the crucial third step in a different way. Here we use the approach of S. Leventhal (1988), who in turn based his proof on Katznelson and Weiss (1982). 

_Ergodic Theorems_ 

344 

_Step 1._ The first thing to check is that _E_ | _X_ 0 _,n_ | ≤ _Cn_ . To do this, we note that (i) implies _X_ 0[+] _,m_[+] _[ X] m,n_[+][≥] _[X]_ 0[+] _,n_[. Repeatedly using the last inequality and invoking] (iii) gives _EX_ 0[+] _,n_[≤] _[nEX]_ 0[+] _,_ 1 _[<]_[ ∞][. Since][ |] _[x]_[| =][ 2] _[x]_[+][ −] _[x]_[, it follows from (iv) that] _E_ | _X_ 0 _,n_ | ≤ 2 _EX_ 0[+] _,n_[−] _[EX]_[0] _[,n]_[≤] _[Cn <]_[ ∞] 

Let _an_ = _EX_ 0 _,n_ . (i) and (iii) imply that 

**==> picture [216 x 11] intentionally omitted <==**

From this, it follows easily that 

**==> picture [233 x 17] intentionally omitted <==**

To prove this, we observe that the liminf is clearly ≥ _γ_ , so all we have to show is that the limsup ≤ _am/m_ for any _m_ . The last fact is easy, for if we write _n_ = _km_ + _ℓ_ with 0 ≤ _ℓ< m_ , then repeated use of (7.4.1) gives _an_ ≤ _kam_ + _aℓ_ . Dividing by _n_ = _km_ + _ℓ_ gives 

**==> picture [109 x 25] intentionally omitted <==**

Letting _n_ →∞ and recalling 0 ≤ _ℓ< m_ gives 7.4.2 and proves (a) in Theorem 7.4.1. 

_Step 2._ Making repeated use of (i), we get 

**==> picture [173 x 31] intentionally omitted <==**

and so on until the first term on the right is _X_ 0 _,m_ . Dividing by _n_ = _km_ + _ℓ_ then gives 

**==> picture [294 x 25] intentionally omitted <==**

Using (ii) and the ergodic theorem now gives that 

**==> picture [212 x 23] intentionally omitted <==**

where _Am_ = _E_ ( _X_ 0 _,m_ | _Im_ ) and the subscript indicates that _Im_ is the shift invariant _σ_ -field for the sequence _X_ ( _k_ −1) _m,km_ , _k_ ≥ 1. The exact formula for the limit is not important, but we will need to know later that _EAm_ = _EX_ 0 _,m_ . 

If we fix _ℓ_ and let _ϵ >_ 0, then (iii) implies 

**==> picture [253 x 32] intentionally omitted <==**

since _EX_[+] 0 _,ℓ[<]_[ ∞][by the result at the beginning of Step 1. The last two observations] imply 

**==> picture [245 x 18] intentionally omitted <==**

345 

_7.4 A Subadditive Ergodic Theorem_ 

Taking expected values now gives _EX_ ≤ _E_ ( _X_ 0 _,m/m_ ), and taking the infimum over _m_ , we have _EX_ ≤ _γ_ . Note that if all the stationary sequences in (ii) are ergodic, we have _X_ ≤ _γ._ 

**Remark.** If (i)–(iii) hold, _EX_ 0[+] _,_ 1 _[<]_[ ∞][,][and][inf] _[ EX]_[0] _[,m][/m]_[ = −∞][,][then][it][follows] from the last argument that as _X_ 0 _,n/n_ →−∞ a.s. as _n_ →∞. 

_Step 3._ The next step is to let 

**==> picture [86 x 15] intentionally omitted <==**

and show that _EX_ ≥ _γ_ . Since ∞ _> EX_ 0 _,_ 1 ≥ _γ_ ≥ _γ_ 0 _>_ −∞, and we have shown in Step 2 that _EX_ ≤ _γ_ , it will follow that _X_ = _X_ , that is, the limit of _X_ 0 _,n/n_ exists a.s. Let 

**==> picture [108 x 16] intentionally omitted <==**

(i) implies 

**==> picture [114 x 11] intentionally omitted <==**

Dividing both sides by _n_ and letting _n_ →∞ gives _X_ ≤ _X_ ~~_m_~~[a.s.][However,][(iii)] implies that _Xm_[and] _[X]_ have the same distribution so _X_ = _X_ ~~_m_~~[a.s.] 

Let _ϵ >_ 0 and let _Z_ = _ϵ_ + ( _X_ ∨− _M_ ). Since _X_ ≤ _X_ and _EX_ ≤ _γ <_ ∞ by Step 2, _E_ | _Z_ | _<_ ∞. Let 

**==> picture [237 x 57] intentionally omitted <==**

**==> picture [260 x 12] intentionally omitted <==**

**==> picture [277 x 11] intentionally omitted <==**

**==> picture [176 x 11] intentionally omitted <==**

**==> picture [333 x 10] intentionally omitted <==**

**==> picture [92 x 11] intentionally omitted <==**

Let 

**==> picture [117 x 34] intentionally omitted <==**

This is not a stopping time, but there is nothing special about stopping times for a stationary sequence! Let 

**==> picture [135 x 33] intentionally omitted <==**

Since _Y_ ( _m, m_ + _Tm_ ) ≤ 0 always and we have _Sm_ = 1, _Ym,m_ +1 _>_ 0 on { _Tm > N_ }, we have _Y_ ( _m, m_ + _Sm_ ) ≤ _ξm_ and _ξm_ ≥ 0. Let _R_ 0 = 0, and for _k_ ≥ 1, let 

346 

_Ergodic Theorems_ 

_Rk_ = _Rk_ −1 + _S_ ( _Rk_ −1). Let _K_ = max{ _k_ : _Rk_ ≤ _n_ }. From (i), it follows that 

**==> picture [246 x 10] intentionally omitted <==**

Since _ξm_ ≥ 0 and _n_ − _RK_ ≤ _N_ , the last quantity is 

**==> picture [125 x 35] intentionally omitted <==**

Here we have used (i) on _Y_ ( _RK , n_ ) _._ Dividing both sides by _n_ , taking expected values, and letting _n_ →∞ gives 

**==> picture [209 x 17] intentionally omitted <==**

It follows from (a) and the definition of _Y_ 0 _,n_ that 

**==> picture [179 x 15] intentionally omitted <==**

Since _ϵ >_ 0 and _M_ are arbitrary, it follows that _EX_ ≥ _γ_ , and Step 3 is complete. 

_Step 4._ It only remains to prove convergence in _L_[1] . Let _�m_ = _Am/m_ be the limit in (7.4.4), recall _E�m_ = _E_ ( _X_ 0 _,m/m_ ), and let _�_ = inf _�m_ . Observing that | _z_ | = 2 _z_[+] − _z_ (consider two cases _z_ ≥ 0 and _z <_ 0), we can write 

**==> picture [337 x 13] intentionally omitted <==**

since 

**==> picture [151 x 11] intentionally omitted <==**

Using the trivial inequality ( _x_ + _y_ )[+] ≤ _x_[+] + _y_[+] and noticing _�m_ ≥ _�_ now gives 

**==> picture [233 x 13] intentionally omitted <==**

Now _E�m_ → _γ_ as _m_ →∞ and _E�_ ≥ _EX_[¯] ≥ _EX_ ≥ _γ_ by steps 2 and 3, so _E�_ = _γ_ , and it follows that _E_ ( _�m_ − _�_ ) is small if _m_ is large. To bound the other term, observe that (i) implies 

**==> picture [307 x 64] intentionally omitted <==**

The second term = _E_ ( _X_ 0[+] _,ℓ[/n]_[)][ →][0 as] _[ n]_[ →∞][. For the first, we observe] _[ y]_[+][≤|] _[y]_[|][,] and the ergodic theorem implies 

**==> picture [290 x 45] intentionally omitted <==**

so the proof of Theorem 7.4.1 is complete. 

_7.5 Applications_ 

347 

## **7.5 Applications*** 

In this section, we will give four applications of our subadditive ergodic theorem, 7.4.1. These examples are independent of each other and can be read in any order. In the last two, we encounter situations to which Liggett’s version applies but Kingman’s version does not. 

**Example 7.5.1. Products of random matrices.** Suppose _A_ 1 _, A_ 2 _, . . ._ is a stationary sequence of _k_ × _k_ matrices with positive entries, and let 

**==> picture [144 x 11] intentionally omitted <==**

that is, the entry in row _i_ of column _j_ of the product. It is clear that 

**==> picture [142 x 11] intentionally omitted <==**

so if we let _Xm,n_ = − log _αm,n_ (1 _,_ 1), then _X_ 0 _,m_ + _Xm,n_ ≥ _X_ 0 _,n_ . To check (iv), we observe that 

**==> picture [292 x 99] intentionally omitted <==**

or taking logs 

So if _E_ log _Am_ (1 _,_ 1) _>_ −∞, then _EX_ 0[+] _,_ 1 _[<]_[ ∞][, and if] 

**==> picture [122 x 33] intentionally omitted <==**

then _EX_ 0[−] _,n_[≤] _[γ]_[0] _[n]_[. If we observe that] 

**==> picture [254 x 35] intentionally omitted <==**

we see that it is enough to assume that 

**==> picture [254 x 11] intentionally omitted <==**

When (∗) holds, applying Theorem 7.4.1 gives _X_ 0 _,n/n_ → _X_ a.s. Using the strict positivity of the entries, it is easy to improve that result to 

**==> picture [266 x 24] intentionally omitted <==**

a result first proved by Furstenberg and Kesten (1960). 

**==> picture [9 x 8] intentionally omitted <==**

_Ergodic Theorems_ 

348 

The key to the proof above was the fact that _α_ 0 _,n_ (1 _,_ 1) was supermultiplicative. An alternative approach is to let 

**==> picture [231 x 26] intentionally omitted <==**

where ( _xA_ ) _j_ =[�] _i[x][i][A]_[(] _[i, j]_[) and][ ∥] _[x]_[∥][1][= |] _[x]_[1][| + · · · + |] _[x][k]_[|][. From the second defi-] nition, it is clear that ∥ _AB_ ∥≤∥ _A_ ∥· ∥ _B_ ∥, so if we let 

**==> picture [99 x 11] intentionally omitted <==**

and _Ym,n_ = log _βm,n_ , then _Ym,n_ is subadditive. It is easy to use (7.5.1) to show that 

**==> picture [152 x 24] intentionally omitted <==**

where _X_ is the limit of _X_ 0 _,n/n_ . To see the advantage in having two proofs of the same result, we observe that if _A_ 1 _, A_ 2 _, . . ._ is an i.i.d. sequence, then _X_ is constant, and we can get upper and lower bounds by observing 

**==> picture [212 x 19] intentionally omitted <==**

**Remark.** Oseled˘ec (1968) proved a result which gives the asymptotic behavior of all of the eigenvalues of A. As Ragunathan (1979) and Ruelle (1979) have observed, this result can also be obtained from Theorem 7.4.1. See Krengel (1985) or the papers cited for details. Furstenberg and Kesten (1960) and later Ishitani (1977) have proved central limit theorems: 

**==> picture [147 x 13] intentionally omitted <==**

where _χ_ has the standard normal distribution. For more about products of random matrices, see Cohen, Kesten, and Newman (1985). 

**Example 7.5.2. Increasing sequences in random permutations.** Let _π_ be a permutation of {1 _,_ 2 _, . . . , n_ } and let _ℓ_ ( _π_ ) be the length of the longest increasing sequence in _π_ , that is, the largest _k_ for which there are integers _i_ 1 _< i_ 2 · · · _< ik_ so that _π_ ( _i_ 1) _< π_ ( _i_ 2) _<_ · · · _< π_ ( _ik_ ). Hammersley (1970) attacked this problem by putting a rate one Poisson process in the plane, and for _s < t_ ∈ [0 _,_ ∞), letting _Ys,t_ denote the length of the longest increasing path lying in the square _Rs,t_ with vertices ( _s, s_ ), ( _s, t_ ), ( _t, t_ ), and ( _t, s_ ). That is, the largest _k_ for which there are points ( _xi, yi_ ) in the Poisson process with _s < x_ 1 _<_ · · · _< xk < t_ and _s < y_ 1 _<_ · · · _< yk < t_ . It is clear that _Y_ 0 _,m_ + _Ym,n_ ≤ _Y_ 0 _,n_ . Applying Theorem 7.4.1 to − _Y_ 0 _,n_ shows 

**==> picture [155 x 18] intentionally omitted <==**

For each _k_ , _Ynk,_ ( _n_ +1) _k_ , _n_ ≥ 0 is i.i.d., so the limit is constant. We will show that _γ <_ ∞ in Exercise 7.5.2. 

To get from the result about the Poisson process back to the random permutation problem, let _τ_ ( _n_ ) be the smallest value of _t_ for which there are _n_ points in _R_ 0 _,t_ . Let 

_7.5 Applications_ 

349 

the _n_ points in _R_ 0 _,τ_ ( _n_ ) be written as ( _xi, yi_ ) where 0 _< x_ 1 _< x_ 2 · · · _< xn_ ≤ _τ_ ( _n_ ) and let _πn_ be the unique permutation of {1 _,_ 2 _, . . . , n_ } so that _yπn_ (1) _< yπn_ (2) · · · _< yπn_ ( _n_ ). It is clear that _Y_ 0 _,τ_ ( _n_ ) = _ℓ_ ( _πn_ ). An easy argument shows: 

**Lemma 7.5.1.** _τ_ ( _n_ ) _/_[√] _n_ → 1 _a.s._ 

_Proof._ Let _Sn_ be the number of points in _R_ 0 _,_ ~~[√]~~ _n_[.] _[ S] n_[−] _[S] n_ −1[are independent Poisson] r.v.’s with mean 1, so the strong law of large numbers implies _Sn/n_ → 1 a.s. If _ϵ >_ 0 then for large _n_ , _Sn_ (1− _ϵ_ ) _< n < Sn_ (1+ _ϵ_ ) and hence[√] (1 − _ϵ_ ) _n_ ≤ _τ_ ( _n_ ) ≤ √(1 + _ϵ_ ) _n_ . ■ 

It follows from Lemma 7.5.1 and the monotonicity of _m_ → _Y_ 0 _,m_ that 

_n_[−][1] _[/]_[2] _ℓ_ ( _πn_ ) → _γ_ a.s. 

Hammersley (1970) has a proof that _π/_ 2 ≤ _γ_ ≤ _e_ , and Kingman (1973) shows that 1 _._ 59 _< γ <_ 2 _._ 49. See Exercises 7.5.1 and 7.5.2. Subsequent work on the random permutation problem, see Logan and Shepp (1977) and Vershik and Kerov (1977), has shown that _γ_ = 2. 

**Exercise 7.5.1.** Given a rate one Poisson process in [0 _,_ ∞) × [0 _,_ ∞), let ( _X_ 1 _, Y_ 1) be the point that minimizes _x_ + _y_ . Let ( _X_ 2 _, Y_ 2) be the point in [ _X_ 1 _,_ ∞) × [ _Y_ 1 _,_ ∞) that minimizes _x_ + _y_ , and so on. Use this construction to show that _γ_ ≥ (8 _/π_ )[1] _[/]_[2] _>_ 1 _._ 59 _._ 

**Exercise 7.5.2.** Let _πn_ be a random permutation of {1 _, . . . , n_ } and let _Jk[n]_[be][the] number of subsets of {1 _, . . . n_ } of size _k_ so that the associated _πn_ ( _j_ ) form an increasing subsequence. Compute _EJk[n]_[and take] _[ k]_[∼] _[αn]_[1] _[/]_[2][ to conclude] _[ γ]_[≤] _[e]_[.] 

**Remark.** Kingman improved this by observing that _ℓ_ ( _πn_ ) ≥ _ℓ_ then _Jk[n]_[≥] � _kℓ_ �. Using this with the bound on _EJk[n]_[and][taking] _[ℓ]_[∼] _[βn]_[1] _[/]_[2][and] _[k]_[∼] _[αn]_[1] _[/]_[2][,][he][showed] _γ <_ 2 _._ 49 _._ 

**Example 7.5.3. Age-dependent branching processes.** This is a variation of the branching process introduced in Subsection 5.3.4 in which each individual lives for an amount of time with distribution _F_ before producing _k_ offspring with probability _pk_ . The description of the process is completed by supposing that the process starts with one individual in generation 0 who is born at time 0, and when this particle dies, its offspring start independent copies of the original process. 

Suppose _p_ 0 = 0, let _X_ 0 _,m_ be the birth time of the first member of generation _m_ , and let _Xm,n_ be the time lag necessary for that individual to have an offspring in generation _n_ . In case of ties, pick an individual at random from those in generation _m_ born at time _X_ 0 _,m._ It is clear that _X_ 0 _,n_ ≤ _X_ 0 _,m_ + _Xm,n_ . Since _X_ 0 _,n_ ≥ 0, (iv) holds 

350 

_Ergodic Theorems_ 

if we assume _F_ has finite mean. Applying Theorem 7.4.1 now, it follows that 

**==> picture [83 x 11] intentionally omitted <==**

The limit is constant because the sequences { _Xnk,_ ( _n_ +1) _k, n_ ≥ 0} are i.i.d. 

**Remark.** The inequality _Xℓ,m_ + _Xm,n_ ≥ _Xℓ,n_ is false when _ℓ>_ 0, because if we call _im_ the individual that determines the value of _Xm,n_ for _n > m_ , then _im_ may not be a descendant of _iℓ_ . 

As usual, one has to use other methods to identify the constant. Let _t_ 1 _, t_ 2 _, . . ._ be i.i.d. with distribution _F_ , let _Tn_ = _t_ 1 + · · · + _tn_ , and _µ_ =[�] _kpk_ . Let _Zn_ ( _an_ ) be the number of individuals in generation _n_ born by time _an_ . Each individual in generation _n_ has probability _P_ ( _Tn_ ≤ _an_ ) to be born by time _an_ , and the times are independent of the offspring numbers so 

_EZn_ ( _an_ ) = _EE_ ( _Zn_ ( _an_ )| _Zn_ ) = _E_ ( _ZnP_ ( _Tn_ ≤ _an_ )) = _µ[n] P_ ( _Tn_ ≤ _an_ ) 

By results in Section 2.6, _n_[−][1] log _P_ ( _Tn_ ≤ _an_ ) →− _c_ ( _a_ ) as _n_ →∞. If log _µ_ − _c_ ( _a_ ) _<_ 0 then Chebyshev’s inequality and the Borel-Cantelli lemma imply _P_ ( _Zn_ ( _an_ ) ≥ 1 i.o.) = 0. Conversely, if _EZn_ ( _an_ ) _>_ 1 for some _n_ , then we can define a supercritical branching process _Ym_ that consists of the offspring in generation _mn_ that are descendants of individuals in _Ym_ −1 in generation ( _m_ − 1) _n_ that are born less than _an_ units of time after their parents. This shows that with positive probability, _X_ 0 _,mn_ ≤ _mna_ for all _m_ . Combining the last two observations with the fact that _c_ ( _a_ ) is strictly increasing gives 

**==> picture [134 x 11] intentionally omitted <==**

The last result is from Biggins (1977). See his 1978 and 1979 papers for extensions and refinements. Kingman (1975) has an approach to the problem via martingales: 

**Exercise 7.5.3.** Let _ϕ_ ( _θ_ ) = _E_ exp(− _θti_ ) and 

**==> picture [150 x 34] intentionally omitted <==**

where the sum is over individuals in generation _n_ and _Tn_ ( _i_ ) is the _i_ th person’s birth time. Show that _Yn_ is a nonnegative martingale and use this to conclude that if exp(− _θa_ ) _/µϕ_ ( _θ_ ) _>_ 1, then _P_ ( _X_ 0 _,n_ ≤ _an_ ) → 0. A little thought reveals that this bound is the same as the answer in the last exercise. 

**Example 7.5.4. First-passage percolation.** Consider **Z** _[d]_ as a graph with edges connecting each _x, y_ ∈ **Z** _[d]_ with | _x_ − _y_ | = 1. Assign an independent nonnegative random variable _τ_ ( _e_ ) to each edge that represents the time required to traverse the edge going in either direction. If _e_ is the edge connecting _x_ and _y_ , let _τ_ ( _x, y_ ) = _τ_ ( _y, x_ ) = _τ_ ( _e_ ). If _x_ 0 = _x, x_ 1 _, . . . , xn_ = _y_ is a path from _x_ to _y_ , that is, a sequence 

351 

_7.5 Applications_ 

with | _xm_ − _xm_ −1| = 1 for 1 ≤ _m_ ≤ _n_ , we define the **travel time** for the path to be _τ_ ( _x_ 0 _, x_ 1) + · · · + _τ_ ( _xn_ −1 _, xn_ ). Define the **passage time** from _x_ to _y_ , _t_ ( _x, y_ ) = the infimum of the travel times over all paths from _x_ to _y_ . Let _z_ ∈ **Z** _[d]_ , and let _Xm,n_ = _t_ ( _mu, nu_ ), where _u_ = (1 _,_ 0 _, . . . ,_ 0). 

Clearly _X_ 0 _,m_ + _Xm,n_ ≥ _X_ 0 _,n_ . _X_ 0 _,n_ ≥ 0, so if _Eτ_ ( _x, y_ ) _<_ ∞, then (iv) holds, and Theorem 7.4.1 implies that _X_ 0 _,n/n_ → _X_ a.s. To see that the limit is constant, enumerate the edges in some order _e_ 1 _, e_ 2 _, . . ._ and observe that _X_ is measurable with respect to the tail _σ_ -field of the i.i.d. sequence _τ_ ( _e_ 1) _, τ_ ( _e_ 2) _, . . ._ 

**Remark.** It is not hard to see that the assumption of finite first moment can be weakened. If _τ_ has distribution _F_ with 

**==> picture [14 x 10] intentionally omitted <==**

**==> picture [117 x 26] intentionally omitted <==**

that is, the minimum of 2 _d_ independent copies has finite mean, then by finding 2 _d_ disjoint paths from 0 to _u_ = (1 _,_ 0 _, . . . ,_ 0), one concludes that _Eτ_ (0 _, u_ ) _<_ ∞ and (6.1) can be applied. The condition (∗) is also necessary for _X_ 0 _,n/n_ to converge to a finite limit. If (∗) fails and _Yn_ is the minimum of _t_ ( _e_ ) over all the edges from _ν_ , then 

**==> picture [188 x 18] intentionally omitted <==**

Above we considered the **point-to-point passage time** . A second object of interest is the **point-to-line passage time** : 

**==> picture [114 x 10] intentionally omitted <==**

Unfortunately, it does not seem to be possible to embed this sequence in a subadditive family. To see the difficulty, let _t_[¯] (0 _, x_ ) be infimum of travel times over paths from 0 to _x_ that lie in { _y_ : _y_ 1 ≥ 0}, let 

**==> picture [119 x 11] intentionally omitted <==**

and let _x[m]_ be a point at which the infimum is achieved. We leave to the reader the highly nontrivial task of proving that such a point exists; see Smythe and Wierman (1978) for a proof. If we let _a_ ¯ _m,n_ be the infimum of travel times over all paths that start at _x[m]_ , stay in { _y_ : _y_ 1 ≥ _m_ }, and end on { _y_ : _y_ 1 = _n_ }, then _a_ ¯ _m,n_ is independent of _a_ ¯ _m_ and 

**==> picture [69 x 10] intentionally omitted <==**

The last inequality is true without the half-space restriction, but the independence is not, and without the half-space restriction, we cannot get the stationarity properties needed to apply Theorem 7.4.1. 

**Remark.** The family _a_ ¯ _m,n_ is another example where _a_ ¯ _ℓ,m_ + _a_ ¯ _m,n_ ≥ _a_ ¯ _ℓ,n_ need not hold for _ℓ>_ 0 _._ 

352 

_Ergodic Theorems_ 

A second approach to limit theorems for _am_ is to prove a result about the set of points that can be reached by time _t_ : _ξt_ = { _x_ : _t_ (0 _, x_ ) ≤ _t_ }. Cox and Durrett (1981) have shown 

**Theorem 7.5.2.** _For any passage time distribution F with F_ (0) = 0 _, there is a convex set A so that for any ϵ >_ 0 _we have with probability one_ 

**==> picture [179 x 11] intentionally omitted <==**

_and_ | _ξt[ϵ]_[∩][(1][ −] _[ϵ]_[)] _[tA]_[ ∩] **[Z]** _[d]_[|] _[/t][d]_[→][0] _[ as][ t]_[→∞] _[.]_ 

Ignoring the boring details of how to state things precisely, the last result says _ξt /t_ → _A_ a.s. It implies that _an/n_ → _γ_ a.s., where _γ_ = 1 _/_ sup{ _x_ 1 : _x_ ∈ _A_ }. (Use the convexity and reflection symmetry of _A_ .) When the distribution has finite mean (or satisfies the weaker condition in the remark above), _γ_ is the limit of _t_ (0 _, nu_ ) _/n_ . Without any assumptions, _t_ (0 _, nu_ ) _/n_ → _γ_ in probability. For more details, see the paper cited above. Kesten’s 1986 and 1987 papers are good sources for more about first-passage percolation. 

**Exercise 7.5.4. Oriented first-passage percolation.** Consider a graph with vertices {( _m, n_ ) ∈ **Z**[2] : _m_ + _n_ is even and _n_ ≤ 0}, and oriented edges connecting ( _m, n_ ) to ( _m_ + 1 _, n_ − 1) and ( _m, n_ ) to ( _m_ − 1 _, n_ − 1). Assign i.i.d. exponential mean one r.v.’s to each edge. Thinking of the number on edge _e_ as giving the time it takes water to travel down the edge, define _t_ ( _m, n_ ) = the time at which the fluid first reaches ( _m, n_ ), and _an_ = inf{ _t_ ( _m,_ − _n_ )}. Show that as _n_ →∞, _an/n_ converges to a limit _γ_ a.s. 

**Exercise 7.5.5.** Continuing with the setup in the last exercise: (i) Show _γ_ ≤ 1 _/_ 2 by considering _a_ 1. (ii) Get a positive lower bound on _γ_ by looking at the expected number of paths down to {( _m,_ − _n_ ) : − _n_ ≤ _m_ ≤ _n_ } with passage time ≤ _an_ and using results from Section 2.6. 

**Remark.** If we replace the graph in Exercise 7.5.4 by a binary tree, then we get a problem equivalent to the first birth problem (Example 7.5.3) for _p_ 2 = 2, _P_ ( _ti > x_ ) = _e_[−] _[x]_ . In that case, the lower bound obtained by the methods of part (ii) Exercise 7.5.5 was sharp, but in this case it is not. 

**8** 

Brownian Motion 

Brownian motion is a process of tremendous practical and theoretical significance. It originated (a) as a model of the phenomenon observed by Robert Brown in 1828 that “pollen grains suspended in water perform a continual swarming motion,” and (b) in Bachelier’s (1900) work as a model of the stock market. These are just two of many systems that Brownian motion has been used to model. On the theoretical side, Brownian motion is a Gaussian Markov process with stationary independent increments. It lies in the intersection of three important classes of processes and is a fundamental example in each theory. 

The first part of this chapter develops properties of Brownian motion. In Section 8.1, we define Brownian motion and investigate continuity properties of its paths. In Section 8.2, we prove the Markov property and a related 0-1 law. In Section 8.3, we define stopping times and prove the strong Markov property. In Section 8.4, we take a close look at the zero set of Brownian motion. In Section 8.5, we introduce some martingales associated with Brownian motion and use them to obtain information about its properties. 

The second part of this chapter applies Brownian motion to some of the problems considered in Chapters 2 and 3. In Section 8.6, we embed random walks into Brownian motion to prove Donsker’s theorem, a far-reaching generalization of the central limit theorem. In Section 8.7, we show that the discrepancy between the empirical distribution and the true distribution when suitably magnified converges to Brownian bridge. In Section 8.8, we prove laws of the iterated logarithm for 

## **8.1** 

A one-dimensional **Brownian motion** is a real-valued process _Bt_ , _t_ ≥ 0 that has the following properties: 

- (a) If _t_ 0 _< t_ 1 _<_ · · · _< tn_ , then _B_ ( _t_ 0) _, B_ ( _t_ 1) − _B_ ( _t_ 0) _, . . . , B_ ( _tn_ ) − _B_ ( _tn_ −1) are independent. 

353 

354 

_Brownian Motion_ 

(b) If _s_ , _t_ ≥ 0, then 

**==> picture [250 x 21] intentionally omitted <==**

(c) With probability 1, _t_ → _Bt_ is continuous. 

(a) says that _Bt_ has independent increments. (b) says that the increment _B_ ( _s_ + _t_ ) − _B_ ( _s_ ) has a normal distribution with mean 0 and variance _t_ . (c) is self-explanatory. 

Thinking of Brown’s pollen grain, (c) is certainly reasonable. (a) and (b) can be justified by noting that the movement of the pollen grain is due to the net effect of the bombardment of millions of water molecules, so by the central limit theorem, the displacement in any one interval should have a normal distribution, and the displacements in two disjoint intervals should be independent. Figure 8.1 shows a simulation of two dimentional Brownian motion. 

Figure 8.1. Simulation of two-dimensional Brownian motion. 

Two immediate consequences of the definition that will be useful many times are: 

**Translation invariance.** { _Bt_ − _B_ 0 _, t_ ≥ 0} is independent of _B_ 0 and has the same distribution as a Brownian motion with _B_ 0 = 0. 

_Proof._ Let _A_ 1 = _σ_ ( _B_ 0) and _A_ 2 be the events of the form 

**==> picture [215 x 11] intentionally omitted <==**

The _Ai_ are _π_ -systems that are independent, so the desired result follows from the _π_ − _λ_ theorem 2.1.2. ■ 

**The Brownian scaling relation.** If _B_ 0 = 0 then for any _t >_ 0 _,_ 

**==> picture [246 x 15] intentionally omitted <==**

To be precise, the two families of r.v.’s have the same finite dimensional distributions, that is, if _s_ 1 _<_ · · · _< sn_ , then 

**==> picture [170 x 15] intentionally omitted <==**

355 

_8.1 Definition and Construction_ 

_Proof._ To check this when _n_ = 1, we note that _t_[1] _[/]_[2] times a normal with mean 0 and variance _s_ is a normal with mean 0 and variance _st_ . The result for _n >_ 1 follows from independent increments. ■ 

A second equivalent definition of Brownian motion starting from _B_ 0 = 0, that we will occasionally find useful is that _Bt_ , _t_ ≥ 0, is a real-valued process satisfying 

- (a[′] ) _B_ ( _t_ ) is a **Gaussian process** (i.e., all its finite dimensional distributions are multivariate normal). 

- (b[′] ) _EBs_ = 0 and _EBsBt_ = _s_ ∧ _t_ . 

- (c[′] ) With probability one, _t_ → _Bt_ is continuous. 

It is easy to see that (a) and (b) imply (a[′] ). To get (b[′] ) from (a) and (b), suppose _s < t_ and write 

**==> picture [177 x 14] intentionally omitted <==**

The converse is even easier. (a[′] ) and (b[′] ) specify the finite dimensional distributions of _Bt_ , which by the last calculation must agree with the ones defined in (a) and (b). 

The first question that must be addressed in any treatment of Brownian motion is, “Is there a process with these properties?” The answer is “Yes,” of course, or this chapter would not exist. For pedagogical reasons, we will pursue an approach that leads to a dead end and then retreat a little to rectify the difficulty. Fix an _x_ ∈ **R** and for each 0 _< t_ 1 _<_ · · · _< tn_ , define a measure on **R** _[n]_ by 

**==> picture [349 x 32] intentionally omitted <==**

where _Ai_ ∈ _R_ , _x_ 0 = _x_ , _t_ 0 = 0, and 

**==> picture [177 x 13] intentionally omitted <==**

From the formula above, it is easy to see that for fixed _x_ the family _µ_ is a consistent set of finite dimensional distributions (f.d.d.’s), that is, if { _s_ 1 _, . . . , sn_ −1} ⊂ { _t_ 1 _, . . . , tn_ } and _tj_ ∈{ _/ s_ 1 _, . . . , sn_ −1} then 

_µx,s_ 1 _,...,sn_ −1( _A_ 1 ×· · ·× _An_ −1) = _µx,t_ 1 _,...,tn_ ( _A_ 1 ×· · ·× _Aj_ −1 × **R** × _Aj_ ×· · ·× _An_ −1) 

This is clear when _j_ = _n_ . To check the equality when 1 ≤ _j < n_ , it is enough to show that 

**==> picture [216 x 26] intentionally omitted <==**

By translation invariance, we can without loss of generality assume _x_ = 0, but all this says is that the sum of independent normals with mean 0 and variances _tj_ − _tj_ −1 and _tj_ +1 − _tj_ has a normal distribution with mean 0 and variance _tj_ +1 − _tj_ −1 _._ 

With the consistency of f.d.d.’s verified, we get our first construction of Brownian motion: 

356 

_Brownian Motion_ 

**Theorem 8.1.1.** _Let �o_ = { _functions ω_ : [0 _,_ ∞) → **R** } _and Fo be the σ -field generated by the finite dimensional sets_ { _ω_ : _ω_ ( _ti_ ) ∈ _Ai for_ 1 ≤ _i_ ≤ _n_ } _, where Ai_ ∈ _R. For each x_ ∈ **R** _, there is a unique probability measure νx on_ ( _�o, Fo_ ) _so that νx_ { _ω_ : _ω_ (0) = _x_ } = 1 _and when_ 0 _< t_ 1 _<_ · · · _< tn_ 

**==> picture [282 x 11] intentionally omitted <==**

This follows from a generalization of Kolmogorov’s extension theorem, (7.1) in the Appendix. We will not bother with the details since at this point we are at the dead end referred to above. If _C_ = { _ω_ : _t_ → _ω_ ( _t_ ) is continuous}, then _C_ ∈ _/ Fo_ , that is, _C_ is not a measurable set. The easiest way of proving _C_ ∈ _/ Fo_ is to do: 

**Exercise 8.1.1.** _A_ ∈ _Fo_ if and only if there is a sequence of times _t_ 1 _, t_ 2 _, . . ._ in [0 _,_ ∞) and a _B_ ∈ _R_[{][1] _[,]_[2] _[,...]_[}] so that _A_ = { _ω_ : ( _ω_ ( _t_ 1) _, ω_ ( _t_ 2) _, . . ._ ) ∈ _B_ }. In words, all events in _Fo_ depend on only countably many coordinates. 

The above problem is easy to solve. Let **Q** 2 = { _m_ 2[−] _[n]_ : _m, n_ ≥ 0} be the **dyadic rationals** . If _�q_ = { _ω_ : **Q** 2 → **R** } and _Fq_ is the _σ_ -field generated by the finite dimensional sets, then enumerating the rationals _q_ 1 _, q_ 2 _, . . ._ and applying Kolmogorov’s extension theorem shows that we can construct a probability _νx_ on ( _�q, Fq_ ) so that _νx_ { _ω_ : _ω_ (0) = _x_ } = 1 and (8.1.3) holds when the _ti_ ∈ **Q** 2. To extend _Bt_ to a process defined on [0 _,_ ∞), we will show: 

**Theorem 8.1.2.** _Let T <_ ∞ _and x_ ∈ **R** _. νx assigns probability one to paths ω_ : **Q** 2 → **R** _that are uniformly continuous on_ **Q** 2 ∩ [0 _, T_ ] _._ 

**Remark.** It will take quite a bit of work to prove Theorem 8.1.2. Before taking on that task, we will attend to the last measure theoretic detail: We tidy things up by moving our probability measures to ( _C, C_ ), where _C_ = {continuous _ω_ : [0 _,_ ∞) → **R** } and _C_ is the _σ_ -field generated by the coordinate maps _t_ → _ω_ ( _t_ ). To do this, we observe that the map _ψ_ that takes a uniformly continuous point in _�q_ to its unique continuous extension in _C_ is measurable, and we set 

**==> picture [67 x 13] intentionally omitted <==**

Our construction guarantees that _Bt_ ( _ω_ ) = _ωt_ has the right finite dimensional distributions for _t_ ∈ **Q** 2. Continuity of paths and a simple limiting argument show that this is true when _t_ ∈ [0 _,_ ∞). Finally, the reader should note that, as in the case of Markov chains, we have one set of random variables _Bt_ ( _ω_ ) = _ω_ ( _t_ ), and a family of probability measures _Px_ , _x_ ∈ **R** , so that under _Px_ , _Bt_ is a Brownian motion with _Px_ ( _B_ 0 = _x_ ) = 1 _._ 

_Proof._ By translation invariance and scaling (8.1.1), we can without loss of generality suppose _B_ 0 = 0 and prove the result for _T_ = 1. In this case, part (b) of the 

357 

_8.1 Definition and Construction_ 

definition and the scaling relation imply 

**==> picture [181 x 13] intentionally omitted <==**

where _C_ = _E_ 0| _B_ 1|[4] _<_ ∞. From the last observation, we get the desired uniform continuity by using the following result due to Kolmogorov. Thanks to Robin Pemantle, the proof is now much simpler than in previous editions. 

**Theorem 8.1.3.** _Suppose E_ | _Xs_ − _Xt_ | _[β]_ ≤ _K_ | _t_ − _s_ |[1][+] _[α] where α, β >_ 0 _. If γ < α/β then with probability 1 there is a constant C_ ( _ω_ ) _so that_ 

**==> picture [242 x 12] intentionally omitted <==**

_Proof._ Let _Gn_ = {| _X_ ( _i/_ 2 _[n]_ ) − _X_ (( _i_ − 1) _/_ 2 _[n]_ )| ≤ 2[−] _[γ n]_ for all 0 _< i_ ≤ 2 _[n]_ } _._ Chebyshev’s inequality implies _P_ (| _Y_ | _> a_ ) ≤ _a_[−] _[β] E_ | _Y_ | _[β]_ , so if we let _λ_ = _α_ − _βγ >_ 0, then 

**==> picture [242 x 14] intentionally omitted <==**

**Lemma 8.1.4.** _On HN_ = ∩[∞] _n_ = _N[G][n][ we have]_ 

**==> picture [152 x 23] intentionally omitted <==**

_for q, r_ ∈ **Q** 2 ∩ [0 _,_ 1] _with_ | _q_ − _r_ | _<_ 2[−] _[N] ._ 

**==> picture [287 x 28] intentionally omitted <==**

_Proof of Lemma 8.1.4._ Let _q, r_ ∈ **Q** 2 ∩ [0 _,_ 1] with 0 _< r_ − _q <_ 2[−] _[N]_ . For some _m_ ≥ _N_ we can write 

**==> picture [173 x 33] intentionally omitted <==**

where _m < r_ (1) _<_ · · · _< r_ ( _ℓ_ ) and _m < q_ (1) _<_ · · · _< q_ ( _k_ ). On _HN_ 

**==> picture [160 x 11] intentionally omitted <==**

**==> picture [287 x 65] intentionally omitted <==**

Combining the last three inequalities with 2[−] _[m]_ ≤| _q_ − _r_ | and 1 − 2[−] _[γ] >_ 1 completes the proof of Lemma 8.1.4. ■ 

358 

_Brownian Motion_ 

To prove Theorem 8.1.3 now, we note that 

**==> picture [253 x 31] intentionally omitted <==**

**==> picture [340 x 35] intentionally omitted <==**

To extend this to _q, r_ ∈ **Q** 2 ∩ [0 _,_ 1], let _s_ 0 = _q < s_ 1 _<_ · · · _< sn_ = _r_ with | _si_ − _si_ −1| _< δ_ ( _ω_ ), and use the triangle inequality to conclude | _X_ ( _q_ ) − _X_ ( _r_ )| ≤ _C_ ( _ω_ )| _q_ − _r_ | _[γ]_ where _C_ ( _ω_ ) = 1 + _δ_ ( _ω_ )[−][1] . ■ 

The scaling relation, (8.1.1), implies 

**==> picture [237 x 13] intentionally omitted <==**

so using Theorem 8.1.3 with _β_ = 2 _m_ , _α_ = _m_ − 1 and letting _m_ →∞ gives a result of Wiener (1923). 

**Theorem 8.1.5.** _Brownian paths are H¨older continuous for any exponent γ <_ 1 _/_ 2 _._ 

It is easy to show: 

**Theorem 8.1.6.** _With probability one, Brownian paths are not Lipschitz continuous (and hence not differentiable) at any point._ 

**Remark.** The nondifferentiability of Brownian paths was discovered by Paley, Wiener, and Zygmund (1933). Paley died in 1933 at the age of 26 in a skiing accident while the paper was in press. The proof we are about to give is due to Dvoretsky, Erd¨os, and Kakutani (1961). 

_Proof._ Fix a constant _C <_ ∞ and let _An_ = { _ω_ : there is an _s_ ∈ [0 _,_ 1] so that | _Bt_ − _Bs_ | ≤ _C_ | _t_ − _s_ | when | _t_ − _s_ | ≤ 3 _/n_ }. For 1 ≤ _k_ ≤ _n_ − 2, let 

**==> picture [268 x 47] intentionally omitted <==**

The triangle inequality implies _An_ ⊂ _Bn_ . The worst case is _s_ = 1. We pick _k_ = _n_ − 2 and observe 

**==> picture [341 x 46] intentionally omitted <==**

359 

_8.2 Markov Property, Blumenthal’s 0-1 Law_ 

Using _An_ ⊂ _Bn_ and the scaling relation (8.1.1) now gives 

**==> picture [310 x 13] intentionally omitted <==**

**==> picture [126 x 13] intentionally omitted <==**

since exp(− _x_[2] _/_ 2) ≤ 1. Letting _n_ →∞ shows _P_ ( _An_ ) → 0. Noticing _n_ → _An_ is increasing shows _P_ ( _An_ ) = 0 for all _n_ and completes the proof. ■ 

**Exercise 8.1.2.** Looking at the proof of Theorem 8.1.6 carefully shows that if _γ >_ 5 _/_ 6 then _Bt_ is not H¨older continuous with exponent _γ_ at any point in [0,1]. Show, by considering _k_ increments instead of 3, that the last conclusion is true for all _γ >_ 1 _/_ 2 + 1 _/k._ 

The next result is more evidence that the sample paths of Brownian motion behave locally like ~~[√]~~ _t._ 

**Exercise 8.1.3.** Fix _t_ and let _�m,n_ = _B_ ( _tm_ 2[−] _[n]_ ) − _B_ ( _t_ ( _m_ − 1)2[−] _[n]_ ). Compute 

**==> picture [88 x 34] intentionally omitted <==**

and use Borel-Cantelli to conclude that[�] _m_ ≤2 _[n][ �]_[2] _m,n_[→] _[t]_[a.s. as] _[ n]_[ →∞] _[.]_ 

**Remark.** The last result is true if we consider a sequence of partitions _�_ 1 ⊂ _�_ 2 ⊂ _. . ._ with mesh → 0. See Freedman (1971a), pp. 42–46. However, the true quadratic variation, defined as the sup over all partitions, is ∞. 

## _Multidimensional Brownian motion_ 

All of the result in this section have been for one-dimensional Brownian motion. To define a _d_ -dimensional Brownian motion starting at _x_ ∈ **R** _[d]_ , we let _Bt_[1] _[, . . . B] t[d]_[be][independent][Brownian][motions][with] _[B]_ 0 _[i]_[=] _[ x][i]_[.][As][in][the][case] _d_ = 1, these are realized as probability measures _Px_ on ( _C, C_ ) where _C_ = {continuous _ω_ : [0 _,_ ∞) → **R** _[d]_ } and _C_ is the _σ_ -field generated by the coordinate maps. Since the coordinates are independent, it is easy to see that the finite dimensional distributions satisfy (8.1.2) with transition probability 

**==> picture [269 x 13] intentionally omitted <==**

## **8.2 Markov Property, Blumenthal’s 0-1 Law** 

Intuitively, the Markov property says, “If _s_ ≥ 0 then _B_ ( _t_ + _s_ ) − _B_ ( _s_ ), _t_ ≥ 0 is a Brownian motion that is independent of what happened before time _s_ .” The first step in making this into a precise statement is to explain what we mean by “what 

360 

_Brownian Motion_ 

happened before time _s._ ” The first thing that comes to mind is 

**==> picture [89 x 12] intentionally omitted <==**

For reasons that will become clear as we go along, it is convenient to replace _Fs[o]_[by] 

**==> picture [64 x 13] intentionally omitted <==**

The fields _Fs_[+][are nicer because they are] **[ right continuous]**[:] 

**==> picture [195 x 14] intentionally omitted <==**

In words, the _Fs_[+][allow us an “infinitesimal peek at the future,” that is,] _[ A]_[ ∈] _[F] s_[+][if] it is in _Fs[o]_ + _ϵ_[for][any] _[ϵ][>]_[ 0.][If] _[f]_[ (] _[u]_[)] _[ >]_[ 0][for][all] _[u >]_[ 0,][then][in] _[d]_[=][ 1][the][random] variable 

**==> picture [73 x 27] intentionally omitted <==**

is measurable with respect to _Fs_[+][but not] _[ F] s[o]_[. We will see below that there are no] interesting examples, that is, _Fs_[+][and] _[ F] s[o]_[are the same (up to null sets).] 

To state the Markov property, we need some notation. Recall that we have a family of measures _Px_ , _x_ ∈ **R** _[d]_ , on ( _C, C_ ) so that under _Px_ , _Bt_ ( _ω_ ) = _ω_ ( _t_ ) is a Brownian motion starting at _x_ . For _s_ ≥ 0, we define the **shift transformation** _θs_ : _C_ → _C_ by 

**==> picture [138 x 11] intentionally omitted <==**

In words, we cut off the part of the path before time _s_ and then shift the path so that time _s_ becomes time 0. 

**Theorem 8.2.1. Markov property.** _If s_ ≥ 0 _and Y is bounded and C measurable, then for all x_ ∈ **R** _[d]_ 

**==> picture [104 x 13] intentionally omitted <==**

_where the right-hand side is the function ϕ_ ( _x_ ) = _ExY evaluated at x_ = _Bs._ 

_Proof._ By the definition of conditional expectation, what we need to show is that 

**==> picture [284 x 13] intentionally omitted <==**

We will begin by proving the result for a carefully chosen special case and then use the monotone class theorem (MCT) to get the general case. Suppose _Y_ ( _ω_ ) =[�] 1≤ _m_ ≤ _n[f][m]_[(] _[ω]_[(] _[t][m]_[)),][where][0] _[ < t]_[1] _[<]_[ · · ·] _[ < t][n]_[and][the] _[f][m]_[are] bounded and measurable. Let 0 _< h < t_ 1, let 0 _< s_ 1 · · · _< sk_ ≤ _s_ + _h_ , and let _A_ = { _ω_ : _ω_ ( _sj_ ) ∈ _Aj ,_ 1 ≤ _j_ ≤ _k_ }, where _Aj_ ∈ _R_ for 1 ≤ _j_ ≤ _k_ . From the 

361 

_8.2 Markov Property, Blumenthal’s 0-1 Law_ 

definition of Brownian motion, it follows that 

**==> picture [306 x 59] intentionally omitted <==**

where 

**==> picture [306 x 26] intentionally omitted <==**

For more details, see the proof of (6.1.3), which applies without change here. Using that identity on the right-hand side, we have 

**==> picture [258 x 10] intentionally omitted <==**

The last equality holds for all finite dimensional sets _A_ , so the _π_ − _λ_ theorem, Theorem 2.1.2, implies that it is valid for all _A_ ∈ _Fs[o]_ + _h_[⊃] _[F] s_[+] _[.]_ It is easy to see by induction on _n_ that 

**==> picture [188 x 56] intentionally omitted <==**

is bounded and measurable. Letting _h_ ↓ 0 and using the dominated convergence theorem shows that if _xh_ → _x_ , then 

**==> picture [212 x 25] intentionally omitted <==**

as _h_ ↓ 0. Using (8.2.2) and the bounded convergence theorem now gives 

**==> picture [144 x 11] intentionally omitted <==**

for all _A_ ∈ _Fs_[+][. This shows that (][8.2.1][) holds for] _[ Y]_[=][ �] 1≤ _m_ ≤ _n[f][m]_[(] _[ω]_[(] _[t][m]_[)) and the] _fm_ are bounded and measurable. 

The desired conclusion now follows from the monotone class theorem, 6.1.3. Let _H_ = the collection of bounded functions for which (8.2.1) holds. _H_ clearly has properties (ii) and (iii). Let _A_ be the collection of sets of the form { _ω_ : _ω_ ( _tj_ ) ∈ _Aj_ }, where _Aj_ ∈ _R_ . The special case treated above shows (i) holds and the desired conclusion follows. ■ 

The next two exercises give typical applications of the Markov property. In Section 8.4, we will use these equalities to compute the distributions of _L_ and _R_ . 

**Exercise 8.2.1.** Let _T_ 0 = inf{ _s >_ 0 : _Bs_ = 0} and let _R_ = inf{ _t >_ 1 : _Bt_ = 0}. _R_ is for right or return. Use the Markov property at time 1 to get 

**==> picture [277 x 25] intentionally omitted <==**

362 

_Brownian Motion_ 

**Exercise 8.2.2.** Let _T_ 0 = inf{ _s >_ 0 : _Bs_ = 0} and let _L_ = sup{ _t_ ≤ 1 : _Bt_ = 0}. _L_ is for left or last. Use the Markov property at time 0 _< t <_ 1 to conclude 

**==> picture [275 x 25] intentionally omitted <==**

The reader will see many applications of the Markov property below, so we turn our attention now to a “triviality” that has surprising consequences. Since 

**==> picture [137 x 13] intentionally omitted <==**

it follows from Theorem 5.1.5 that 

**==> picture [144 x 13] intentionally omitted <==**

From the last equation, it is a short step to: 

**Theorem 8.2.2.** _If Z_ ∈ _C is bounded then for all s_ ≥ 0 _and x_ ∈ **R** _[d] ,_ 

**==> picture [107 x 13] intentionally omitted <==**

_Proof._ As in the proof of Theorem 8.2.1, it suffices to prove the result when 

**==> picture [86 x 31] intentionally omitted <==**

and the _fm_ are bounded and measurable. In this case, _Z_ can be written as _X_ ( _Y_ ◦ _θs_ ), where _X_ ∈ _Fs[o]_[and] _[ Y]_[is] _[ C]_[measurable, so] 

**==> picture [209 x 13] intentionally omitted <==**

and the proof is complete. 

**==> picture [8 x 8] intentionally omitted <==**

If we let _Z_ ∈ _Fs_[+][, then Theorem][ 8.2.2][ implies] _[ Z]_[=] _[ E][x]_[(] _[Z]_[|] _[F] s[o]_[)][ ∈] _[F] s[o]_[, so the two] _σ_ -fields are the same up to null sets. At first glance, this conclusion is not exciting. The fun starts when we take _s_ = 0 in Theorem 8.2.2 to get: 

**Theorem 8.2.3. Blumenthal’s 0-1 law.** _If A_ ∈ _F_ 0[+] _[then for all][ x]_[∈] **[R]** _[d][,]_ 

**==> picture [69 x 10] intentionally omitted <==**

_Proof._ Using _A_ ∈ _F_ 0[+][, Theorem][ 8.2.2][, and] _[ F]_ 0 _[o]_[=] _[ σ]_[(] _[B]_[0][) is trivial under] _[ P][x]_[gives] 1 _A_ = _Ex_ (1 _A_ | _F_ 0[+][)][ =] _[ E][x]_[(1] _[A]_[|] _[F]_ 0 _[o]_[)][ =] _[ P][x]_[(] _[A]_[)] _Px_ a.s. 

This shows that the indicator function 1 _A_ is a.s. equal to the number _Px_ ( _A_ ), and the result follows. ■ 

In words, the last result says that the **germ field** , _F_ 0[+][,][is][trivial.][This][result][is] very useful in studying the local behavior of Brownian paths. For the rest of the section we restrict our attention to _d_ = 1. 

363 

_8.2 Markov Property, Blumenthal’s 0-1 Law_ 

**Theorem 8.2.4.** _If τ_ = inf{ _t_ ≥ 0 : _Bt >_ 0} _then P_ 0( _τ_ = 0) = 1 _._ 

_Proof. P_ 0( _τ_ ≤ _t_ ) ≥ _P_ 0( _Bt >_ 0) = 1 _/_ 2 since the normal distribution is symmetric about 0. Letting _t_ ↓ 0, we conclude 

_P_ 0( _τ_ = 0) = lim _t_ ↓0 _[P]_[0][(] _[τ]_[≤] _[t]_[)][ ≥][1] _[/]_[2] so it follows from Theorem 8.2.3 that _P_ 0( _τ_ = 0) = 1 _._ ■ 

Once Brownian motion must hit (0 _,_ ∞) immediately starting from 0, it must also hit (−∞ _,_ 0) immediately. Since _t_ → _Bt_ is continuous, this forces: 

**Theorem 8.2.5.** _If T_ 0 = inf{ _t >_ 0 : _Bt_ = 0} _then P_ 0( _T_ 0 = 0) = 1 _._ 

A corollary of Theorem 8.2.5 is: 

**Exercise 8.2.3.** If _a < b_ , then with probability 1 there is a local maximum of _Bt_ in ( _a, b_ ). So the set of local maxima of _Bt_ is almost surely a dense set. 

Another typical application of Theorem 8.2.3 is: 

**Exercise 8.2.4.** (i) Suppose _f_ ( _t_ ) _>_ 0 for all _t >_ 0. Use Theorem 8.2.3 to conclude that lim sup _t_ ↓0 _B_ ( _t_ ) _/f_ ( _t_ ) = _c_ , _P_ 0 a.s., where _c_ ∈ [0 _,_ ∞] is a constant. (ii) Show that if _f_ ( _t_ ) =[√] _t_ then _c_ = ∞, so with probability 1, Brownian paths are not H¨older continuous of order 1 _/_ 2 at 0. 

**Remark.** Let _Hγ_ ( _ω_ ) be the set of times at which the path _ω_ ∈ _C_ is H¨older continuous of order _γ_ . Theorem 8.1.5 shows that _P_ ( _Hγ_ = [0 _,_ ∞)) = 1 for _γ <_ 1 _/_ 2. Exercise 8.1.2 shows that _P_ ( _Hγ_ = ∅) = 1 for _γ >_ 1 _/_ 2. The last exercise shows _P_ ( _t_ ∈ _H_ 1 _/_ 2) = 0 for each _t_ , but B. Davis (1983) has shown _P_ ( _H_ 1 _/_ 2 ̸= ∅) = 1. Perkins (1983) has computed the Hausdorff dimension of 

**==> picture [172 x 33] intentionally omitted <==**

Theorem 8.2.3 concerns the behavior of _Bt_ as _t_ → 0. By using a trick, we can use this result to get information about the behavior as _t_ →∞ _._ 

**Theorem 8.2.6.** _If Bt is a Brownian motion starting at 0, then so is the process defined by X_ 0 = 0 _and Xt_ = _tB_ (1 _/t_ ) _for t >_ 0 _._ 

_Proof._ Here we will check the second definition of Brownian motion. To do this, we note: (i) If 0 _< t_ 1 _< . . . < tn_ , then ( _X_ ( _t_ 1) _, . . . , X_ ( _tn_ )) has a multivariate normal distribution with mean 0. (ii) _EXs_ = 0 and if _s < t_ then 

**==> picture [161 x 10] intentionally omitted <==**

For (iii) we note that _X_ is clearly continuous at _t_ ̸= 0. 

364 

_Brownian Motion_ 

To handle _t_ = 0, we begin by observing that the strong law of large numbers implies _Bn/n_ → 0 as _n_ →∞ through the integers. To handle values in between integers, we note that Kolmogorov’s inequality, Theorem 2.5.2, implies 

**==> picture [284 x 27] intentionally omitted <==**

Letting _m_ →∞, we have 

**==> picture [177 x 34] intentionally omitted <==**

Since[�] _n[n]_[−][4] _[/]_[3] _[<]_[ ∞][,][the][Borel-Cantelli][lemma][implies] _[B][u][/u]_[ →][0][as] _[u]_[ →∞][.] Taking _u_ = 1 _/t_ , we have _Xt_ → 0 as _t_ → 0. ■ 

Theorem 8.2.6 allows us to relate the behavior of _Bt_ as _t_ →∞ and as _t_ → 0. Combining this idea with Blumenthal’s 0-1 law leads to a very useful result. Let 

**==> picture [184 x 33] intentionally omitted <==**

**Theorem 8.2.7.** _If A_ ∈ _T then either Px_ ( _A_ ) ≡ 0 _or Px_ ( _A_ ) ≡ 1 _._ 

**Remark.** Notice that this is stronger than the conclusion of Blumenthal’s 0-1 law. The examples _A_ = { _ω_ : _ω_ (0) ∈ _D_ } show that for _A_ in the germ _σ_ -field _F_ 0[+][,][the] value of _Px_ ( _A_ ), 1 _D_ ( _x_ ) in this case, may depend on _x_ . 

_Proof._ Since the tail _σ_ -field of _B_ is the same as the germ _σ_ -field for _X_ , it follows that _P_ 0( _A_ ) ∈{0 _,_ 1}. To improve this to the conclusion given, observe that _A_ ∈ _F_ 1[′][,] so 1 _A_ can be written as 1 _D_ ◦ _θ_ 1. Applying the Markov property gives 

**==> picture [260 x 44] intentionally omitted <==**

Taking _x_ = 0, we see that if _P_ 0( _A_ ) = 0, then _Py_ ( _D_ ) = 0 for a.e. _y_ with respect to Lebesgue measure, and using the formula again shows _Px_ ( _A_ ) = 0 for all _x_ . To handle the case _P_ 0( _A_ ) = 1, observe that _A[c]_ ∈ _T_ and _P_ 0( _A[c]_ ) = 0, so the last result implies _Px_ ( _A[c]_ ) = 0 for all _x._ ■ 

The next result is a typical application of Theorem 8.2.7. 

**Theorem 8.2.8.** _Let Bt be a one-dimensional Brownian motion starting at 0. Then with probability 1,_ 

lim sup _Bt /_ ~~√~~ _t_ = ∞ lim inf ~~√~~ _t_ = −∞ _t_ →∞ _t_ →∞ _[B][t][/]_ 

365 

_8.3 Stopping Times, Strong Markov Property_ 

_Proof._ Let _K <_ ∞. By Exercise 2.3.1 and scaling 

**==> picture [300 x 19] intentionally omitted <==**

so the 0-1 law in Theorem 8.2.7 implies that the probability is 1. Since _K_ is arbitrary, this proves the first result. The second one follows from symmetry. ■ 

From Theorem 8.2.8, translation invariance, and the continuity of Brownian paths it follows that we have: 

**Theorem 8.2.9.** _Let Bt be a one-dimensional Brownian motion and let A_ = ∩ _n_ { _Bt_ = 0 _for some t_ ≥ _n_ } _. Then Px_ ( _A_ ) = 1 _for all x._ 

In words, one-dimensional Brownian motion is recurrent. For any starting point _x_ , it will return to 0 “infinitely often,” that is, there is a sequence of times _tn_ ↑∞ so that _Btn_ = 0. We have to be careful with the interpretation of the phrase in quotes since, starting from 0, _Bt_ will hit 0 infinitely many times by time _ϵ >_ 0. 

**Last rites.** With our discussion of Blumenthal’s 0-1 law complete, the distinction between _Fs_[+][and] _[ F] s[o]_[is no longer important, so we will make one final improvement] in our _σ_ -fields and remove the superscripts. Let 

**==> picture [160 x 52] intentionally omitted <==**

_Nx_ are the **null sets** and _Fs[x]_[are][the][completed] _[σ]_[-fields][for] _[P][x]_[.][Since][we][do][not] want the filtration to depend on the initial state, we take the intersection of all the _σ_ -fields. The reader should note that it follows from the definition that the _Fs_ are right-continuous. 

## **8.3 Stopping Times, Strong Markov Property** 

Generalizing a definition in Section 4.1, we call a random variable _S_ taking values in [0 _,_ ∞] a **stopping time** if for all _t_ ≥ 0, { _S < t_ } ∈ _Ft_ . In the last definition, we have obviously made a choice between { _S < t_ } and { _S_ ≤ _t_ }. This makes a big difference in discrete time but none in continuous time (for a right continuous filtration _Ft_ ) : 

**==> picture [244 x 11] intentionally omitted <==**

**==> picture [244 x 11] intentionally omitted <==**

The first conclusion requires only that _t_ → _Ft_ is increasing. The second relies on the fact that _t_ → _Ft_ is right continuous. Theorem 8.3.2 and 8.3.3 below show 

366 

_Brownian Motion_ 

that when checking something is a stopping time, it is nice to know that the two definitions are equivalent. 

**Theorem 8.3.1.** _If G is an open set and T_ = inf{ _t_ ≥ 0 : _Bt_ ∈ _G_ } _, then T is a stopping time._ 

_Proof._ Since _G_ is open and _t_ → _Bt_ is continuous, { _T < t_ } = ∪ _q<t_ { _Bq_ ∈ _G_ }, where the union is over all rational _q_ , so { _T < t_ } ∈ _Ft ._ Here we need to use the rationals to get a countable union, and hence a measurable set. ■ 

**Theorem 8.3.2.** _If Tn is a sequence of stopping times and Tn_ ↓ _T , then T is a stopping time._ 

**==> picture [359 x 11] intentionally omitted <==**

**Theorem 8.3.3.** _If Tn is a sequence of stopping times and Tn_ ↑ _T , then T is a stopping time._ 

_Proof._ { _T_ ≤ _t_ } = ∩ _n_ { _Tn_ ≤ _t_ } _._ ■ 

**Theorem 8.3.4.** _If K is a closed set and T_ = inf{ _t_ ≥ 0 : _Bt_ ∈ _K_ } _, then T is a stopping time._ 

_Proof._ Let _B_ ( _x, r_ ) = { _y_ : | _y_ − _x_ | _< r_ }, let _Gn_ = ∪ _x_ ∈ _K B_ ( _x,_ 1 _/n_ ), and let _Tn_ = inf{ _t_ ≥ 0 : _Bt_ ∈ _Gn_ }. Since _Gn_ is open, it follows from Theorem 8.3.1 that _Tn_ is a stopping time. I claim that as _n_ ↑∞, _Tn_ ↑ _T_ . To prove this, notice that _T_ ≥ _Tn_ for all _n_ , so lim _Tn_ ≤ _T_ . To prove _T_ ≤ lim _Tn_ , we can suppose that _Tn_ ↑ _t <_ ∞. Since _B_ ( _Tn_ ) ∈ _G_[¯] _n_ for all _n_ and _B_ ( _Tn_ ) → _B_ ( _t_ ), it follows that _B_ ( _t_ ) ∈ _K_ and _T_ ≤ _t._ 

■ 

**Exercise 8.3.1.** Let _S_ be a stopping time and let _Sn_ = ([2 _[n] S_ ] + 1) _/_ 2 _[n]_ where [ _x_ ] = the largest integer ≤ _x_ . That is, 

**==> picture [203 x 11] intentionally omitted <==**

In words, we stop at the first time of the form _k_ 2[−] _[n]_ after _S_ (i.e., _> S_ ). From the verbal description, it should be clear that _Sn_ is a stopping time. Prove that it is. 

**Exercise 8.3.2.** If _S_ and _T_ are stopping times, then _S_ ∧ _T_ = min{ _S, T_ }, _S_ ∨ _T_ = max{ _S, T_ } _,_ and _S_ + _T_ are also stopping times. In particular, if _t_ ≥ 0, then _S_ ∧ _t_ , _S_ ∨ _t_ , and _S_ + _t_ are stopping times. 

**Exercise 8.3.3.** Let _Tn_ be a sequence of stopping times. Show that 

**==> picture [189 x 17] intentionally omitted <==**

are stopping times. 

367 

_8.3 Stopping Times, Strong Markov Property_ 

Theorems 8.3.4 and 8.3.1 will take care of all the hitting times we will consider. Our next goal is to state and prove the strong Markov property. To do this, we need to generalize two definitions from Section 4.1. Given a nonnegative random variable _S_ ( _ω_ ) we define the random shift _θS_ , which “cuts off the part of _ω_ before _S_ ( _ω_ ) and then shifts the path so that time _S_ ( _ω_ ) becomes time 0.” In symbols, we set 

**==> picture [177 x 34] intentionally omitted <==**

where _�_ is an extra point we add to _C_ . As in Section 6.3, we will usually explicitly restrict our attention to { _S <_ ∞}, so the reader does not have to worry about the 

The second quantity _FS_ , “the information known at time _S_ ,” is a little more subtle. Imitating the discrete time definition from Section 4.1, we let 

**==> picture [187 x 11] intentionally omitted <==**

In words, this makes the reasonable demand that the part of _A_ that lies in { _S_ ≤ _t_ } should be measurable with respect to the information available at time _t_ . Again we have made a choice between ≤ _t_ and _< t_ , but as in the case of stopping times, this makes no difference, and it is useful to know that the two definitions are equivalent. 

**Exercise 8.3.4.** Show that when _Ft_ is right continuous, the last definition is unchanged if we replace { _S_ ≤ _t_ } by { _S < t_ }. 

For practice with the definition of _FS_ , do: 

**Exercise 8.3.5.** Let _S_ be a stopping time, let _A_ ∈ _FS_ , and let _R_ = _S_ on _A_ and _R_ = ∞ on _A[c]_ . Show that _R_ is a stopping time. 

**Exercise 8.3.6.** Let _S_ and _T_ be stopping times. 

(i) { _S < t_ }, { _S > t_ }, { _S_ = _t_ } are in _FS_ . 

(ii) { _S < T_ }, { _S > T_ }, and { _S_ = _T_ } are in _FS_ (and in _FT_ ). 

Most of the properties of _FN_ derived in Section 4.1 carry over to continuous time. The next two will be useful below. The first is intuitively obvious: at a later time we have more information. 

**Theorem 8.3.5.** _If S_ ≤ _T are stopping times, then FS_ ⊂ _FT ._ 

_Proof._ If _A_ ∈ _FS_ , then _A_ ∩{ _T_ ≤ _t_ } = ( _A_ ∩{ _S_ ≤ _t_ }) ∩{ _T_ ≤ _t_ } ∈ _Ft ._ ■ 

**Theorem 8.3.6.** _If Tn_ ↓ _T are stopping times, then FT_ = ∩ _F_ ( _Tn_ ) _._ 

368 

_Brownian Motion_ 

_Proof._ Theorem 8.3.5 implies _F_ ( _Tn_ ) ⊃ _FT_ for all _n_ . To prove the other inclusion, let _A_ ∈∩ _F_ ( _Tn_ ). Since _A_ ∩{ _Tn < t_ } ∈ _Ft_ and _Tn_ ↓ _T_ , it follows that _A_ ∩{ _T < t_ } ∈ _Ft ._ ■ 

The last result allows you to prove something that is obvious from the verbal 

**Exercise 8.3.7.** _BS_ ∈ _FS_ , that is, the value of _BS_ is measurable with respect to the information known at time _S_ ! To prove this, let _Sn_ = ([2 _[n] S_ ] + 1) _/_ 2 _[n]_ be the stopping times defined in Exercise 8.3.1. Show _B_ ( _Sn_ ) ∈ _FSn_ , then let _n_ →∞ and use Theorem 8.3.6. 

We are now ready to state the strong Markov property, which says that the Markov property holds at stopping times. It is interesting that the notion of Brownian motion dates to the the very beginning of the 20th century, but the first proofs of the strong Markov property were given independently by Hunt (1956) and Dynkin and Yushkevich (1956). Hunt writes, “Although mathematicians use this extended Markoff property, at least as a heuristic principle, I have nowhere found it discussed with rigor.” 

**Theorem 8.3.7. Strong Markov property.** _Let_ ( _s, ω_ ) → _Ys_ ( _ω_ ) _be bounded and R_ × _C measurable. If S is a stopping time, then for all x_ ∈ **R** _[d]_ 

**==> picture [175 x 11] intentionally omitted <==**

_where the right-hand side is the function ϕ_ ( _x, t_ ) = _ExYt evaluated at x_ = _B_ ( _S_ ) _, t_ = _S._ 

**Remark.** The only facts about Brownian motion used here are that (i) it is a Markov process, and (ii) if _f_ is bounded and continuous then _x_ → _Exf_ ( _Bt_ ) is continuous. In Markov process theory, (ii) is called the Feller property. While Hunt’s proof only applies to Brownian motion, Dynkin and Yushkevich proved the result in this generality. 

_Proof._ We first prove the result under the assumption that there is a sequence of times _tn_ ↑∞, so that _Px_ ( _S <_ ∞) =[�] _Px_ ( _S_ = _tn_ ). In this case, the proof is basically the same as the proof of Theorem 6.3.4. We break things down according to the value of _S_ , apply the Markov property, and put the pieces back together. If we let _Zn_ = _Ytn_ ( _ω_ ) and _A_ ∈ _FS_ , then 

**==> picture [265 x 32] intentionally omitted <==**

369 

_8.3 Stopping Times, Strong Markov Property_ 

Now if _A_ ∈ _FS_ , _A_ ∩{ _S_ = _tn_ } = ( _A_ ∩{ _S_ ≤ _tn_ }) − ( _A_ ∩{ _S_ ≤ _tn_ −1}) ∈ _Ftn_ , so it follows from the Markov property that the above sum is 

**==> picture [284 x 32] intentionally omitted <==**

To prove the result in general, we let _Sn_ = ([2 _[n] S_ ] + 1) _/_ 2 _[n]_ be the stopping time defined in Exercise 8.3.1. To be able to let _n_ →∞, we restrict our attention to _Y_ ’s of the form 

**==> picture [243 x 32] intentionally omitted <==**

where 0 _< t_ 1 _<_ · · · _< tn_ and _f_ 0 _, . . . , fn_ are bounded and continuous. If _f_ is bounded and continuous then the dominated convergence theorem implies that 

**==> picture [108 x 26] intentionally omitted <==**

is continuous. From this and induction, it follows that 

**==> picture [229 x 57] intentionally omitted <==**

is bounded and continuous. 

Having assembled the necessary ingredients, we can now complete the proof. Let _A_ ∈ _FS_ . Since _S_ ≤ _Sn_ , Theorem 8.3.5 implies _A_ ∈ _F_ ( _Sn_ ). Applying the special case proved above to _Sn_ and observing that { _Sn <_ ∞} = { _S <_ ∞} gives 

_Ex_ ( _YSn_ ◦ _θSn_ ; _A_ ∩{ _S <_ ∞}) = _Ex_ ( _ϕ_ ( _B_ ( _Sn_ ) _, Sn_ ); _A_ ∩{ _S <_ ∞}) 

Now, as _n_ →∞, _Sn_ ↓ _S_ , _B_ ( _Sn_ ) → _B_ ( _S_ ), _ϕ_ ( _B_ ( _Sn_ ) _, Sn_ ) → _ϕ_ ( _B_ ( _S_ ) _, S_ ) and 

**==> picture [87 x 11] intentionally omitted <==**

so the bounded convergence theorem implies that the result holds when _Y_ has the form given in (8.3.1). 

To complete the proof now, we will apply the monotone class theorem. As in the proof of Theorem 8.2.1, we let _H_ be the collection of _Y_ for which 

**==> picture [221 x 11] intentionally omitted <==**

and it is easy to see that (ii) and (iii) hold. This time, however, we take _A_ to be the sets of the form _A_ = _G_ 0 × { _ω_ : _ω_ ( _sj_ ) ∈ _Gj ,_ 1 ≤ _j_ ≤ _k_ }, where the _Gj_ are open sets. To verify (i), we note that if _Kj_ = _G[c] j_[and] _[f] j[ n]_[(] _[x]_[)][ =][ 1][ ∧] _[nρ]_[(] _[x, K][j]_[),][where] 

370 

_Brownian Motion_ 

_ρ_ ( _x, K_ ) = inf{| _x_ − _y_ | : _y_ ∈ _K_ } then _fj[n]_[are][continuous][functions][with] _[f] j[ n]_[↑][1] _[G] j_ as _n_ ↑∞. The facts that 

**==> picture [151 x 35] intentionally omitted <==**

and (iii) holds for _H_ imply that 1 _A_ ∈ _H_ . This verifies (i) in the monotone class theorem and completes the proof. ■ 

## **8.4 Path Properties** 

In this section, we will use the strong Markov property to derive properties of the zero set { _t_ : _Bt_ = 0}, the hitting times _Ta_ = inf{ _t_ : _Bt_ = _a_ }, and max0≤ _s_ ≤ _t Bs_ for one-dimensional Brownian motion. 

**==> picture [219 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.8<br>0.6<br>0.4<br>0.2<br>0<br>0 1<br>−0.2<br>−0.4<br>**----- End of picture text -----**<br>


Figure 8.2. Simulation of one-dimensional Brownian motion. 

## **8.4.1** _**Zeros of Brownian Motion**_ 

Let _Rt_ = inf{ _u > t_ : _Bu_ = 0} and let _T_ 0 = inf{ _u >_ 0 : _Bu_ = 0}. Now Theorem 8.2.9 implies _Px_ ( _Rt <_ ∞) = 1, so _B_ ( _Rt_ ) = 0, and the strong Markov property and Theorem 8.2.5 imply 

**==> picture [177 x 12] intentionally omitted <==**

Taking expected value of the last equation, we see that 

**==> picture [179 x 11] intentionally omitted <==**

From this, it follows that if a point _u_ ∈ _Z_ ( _ω_ ) ≡{ _t_ : _Bt_ ( _ω_ ) = 0} is isolated on the left (i.e., there is a rational _t < u_ so that ( _t, u_ ) ∩ _Z_ ( _ω_ ) = ∅), then it is, with probability one, a decreasing limit of points in _Z_ ( _ω_ ). This shows that the closed set _Z_ ( _ω_ ) has no isolated points and hence must be uncountable. For the last step, see Hewitt and Stromberg (1965), p. 72. 

_8.4 Path Properties_ 

371 

If we let | _Z_ ( _ω_ )| denote the Lebesgue measure of _Z_ ( _ω_ ), then Fubini’s theorem implies 

**==> picture [204 x 28] intentionally omitted <==**

So _Z_ ( _ω_ ) is a set of measure zero. 

The last four observations show that _Z_ is like the Cantor set that is obtained by removing (1 _/_ 3 _,_ 2 _/_ 3) from [0 _,_ 1] and then repeatedly removing the middle third from the intervals that remain. The Cantor set is bigger however. Its Hausdorff dimension is log 2 _/_ log 3, whereas _Z_ has dimension 1/2. 

## **8.4.2** _**Hitting Times**_ 

**Theorem 8.4.1.** _Under P_ 0 _,_ { _Ta, a_ ≥ 0} _has stationary independent increments._ 

_Proof._ The first step is to notice that if 0 _< a < b_ , then 

**==> picture [88 x 11] intentionally omitted <==**

so if _f_ is bounded and measurable, the strong Markov property, 8.3.7, and translation invariance imply 

**==> picture [211 x 33] intentionally omitted <==**

To show that the increments are independent, let _a_ 0 _< a_ 1 · · · _< an_ , let _fi_ , 1 ≤ _i_ ≤ _n_ be bounded and measurable, and let _Fi_ = _fi_ ( _Tai_ − _Tai_ −1). Conditioning on _FTan_ −1 and using the preceding calculation, we have 

**==> picture [290 x 34] intentionally omitted <==**

By induction, it follows that _E_ 0 � _ni_ =1 _[F][i]_[=][ �] _[n] i_ =1 _[E]_[0] _[F][i]_[, which implies the desired] conclusion. ■ 

The scaling relation (8.1.1) implies 

**==> picture [203 x 14] intentionally omitted <==**

Combining Theorem 8.4.1 and (8.4.1), we see that _tk_ = _Tk_ − _Tk_ −1 are i.i.d. and 

**==> picture [85 x 23] intentionally omitted <==**

so using Theorem 3.7.4, we see that _Ta_ has a stable law. Since we are dividng by _n_[2] and _Ta_ ≥ 0, the index _α_ = 1 _/_ 2 and the skewness parameter _κ_ = 1; see (3.7.11). 

372 

_Brownian Motion_ 

Without knowing the theory mentioned in the previous paragraph, it is easy to determine the Laplace transform 

**==> picture [154 x 11] intentionally omitted <==**

and reach the same conclusion. To do this, we start by observing that Theorem 8.4.1 implies 

**==> picture [102 x 12] intentionally omitted <==**

It follows easily from this that 

**==> picture [227 x 11] intentionally omitted <==**

_Proof._ Let _c_ ( _λ_ ) = − log _ϕ_ 1( _λ_ ) so (8.4.2) holds when _a_ = 1. Using the previous identity with _x_ = _y_ = 2[−] _[m]_ and induction gives the result for _a_ = 2[−] _[m]_ , _m_ ≥ 1. Then, letting _x_ = _k_ 2[−] _[m]_ and _y_ = 2[−] _[m]_ , we get the result for _a_ = ( _k_ + 1)2[−] _[m]_ with _k_ ≥ 1. Finally, to extend to _a_ ∈ [0 _,_ ∞), note that _a_ → _φa_ ( _λ_ ) is decreasing. ■ 

To identify _c_ ( _λ_ ), we observe that (8.4.1) implies 

**==> picture [131 x 13] intentionally omitted <==**

so _ac_ (1) = _c_ ( _a_[2] ), i.e., _c_ ( _λ_ ) = _c_ (1)√ _λ_ . Since all of our arguments also apply to _σBt_ , we cannot hope to compute _c_ (1). Theorem 8.5.7 will show 

**==> picture [250 x 14] intentionally omitted <==**

Our next goal is to compute the distribution of the hitting times _Ta_ . This application of the strong Markov property shows why we want to allow the function _Y_ that we apply to the shifted path to depend on the stopping time _S._ 

**Example 8.4.1. Reflection principle.** Let _a >_ 0 and let _Ta_ = inf{ _t_ : _Bt_ = _a_ }. Then 

**==> picture [239 x 10] intentionally omitted <==**

_Intuitive proof._ We observe that if _Bs_ hits _a_ at some time _s < t_ , then the strong Markov property implies that _Bt_ − _B_ ( _Ta_ ) is independent of what happened before time _Ta_ . The symmetry of the normal distribution and _Pa_ ( _Bu_ = _a_ ) = 0 for _u >_ 0 then imply (see Figure 8.3 for a picture) 

**==> picture [257 x 23] intentionally omitted <==**

Rearranging the last equation and using { _Bt > a_ } ⊂{ _Ta < t_ } gives 

_P_ 0( _Ta < t_ ) = 2 _P_ 0( _Ta < t, Bt > a_ ) = 2 _P_ 0( _Bt > a_ ) 

_8.4 Path Properties_ 

373 

**==> picture [218 x 142] intentionally omitted <==**

**----- Start of picture text -----**<br>
3<br>2.5<br>2<br>1.5<br>1<br>0.5<br>0<br>0 0.2 0.4 0.6 0.8 1<br>−0.5<br>−1<br>**----- End of picture text -----**<br>


Figure 8.3. Proof by picture of the reflection principle. 

_Proof._ To make the intuitive proof rigorous, we only have to prove (8.4.5). To extract this from the strong Markov property, Theorem 8.3.7, we let 

**==> picture [160 x 34] intentionally omitted <==**

We do this so that if we let _S_ = inf{ _s < t_ : _Bs_ = _a_ } with inf ∅= ∞, then 

**==> picture [146 x 34] intentionally omitted <==**

and the strong Markov property implies 

**==> picture [238 x 11] intentionally omitted <==**

where _ϕ_ ( _x, s_ ) = _ExYs_ . _BS_ = _a_ on { _S <_ ∞} and _ϕ_ ( _a, s_ ) = 1 _/_ 2 if _s < t_ , so taking expected values gives 

**==> picture [308 x 30] intentionally omitted <==**

which proves (8.4.5). 

**==> picture [9 x 8] intentionally omitted <==**

**Exercise 8.4.1.** Generalize the proof of (8.4.5) to conclude that if _u < v_ ≤ _a_ , then 

**==> picture [300 x 11] intentionally omitted <==**

This should be obvious from the picture in Figure 8.3. Your task is to extract this from the strong Markov property. 

Letting ( _u, v_ ) shrink down to _x_ in (8.4.6), we have for _a < x_ 

**==> picture [284 x 30] intentionally omitted <==**

374 

_Brownian Motion_ 

that is, the (subprobability) density for _Bt_ on the two indicated events. Since { _Ta < t_ } = { _Mt > a_ }, differentiating with respect to _a_ gives the joint density 

**==> picture [166 x 26] intentionally omitted <==**

Using (8.4.4), we can compute the probability density of _Ta_ . We begin by noting that 

**==> picture [272 x 26] intentionally omitted <==**

then change variables _x_ = ( _t_[1] _[/]_[2] _a_ ) _/s_[1] _[/]_[2] to get 

**==> picture [314 x 61] intentionally omitted <==**

Using the last formula, we can compute: 

**Example 8.4.2.** The distribution of _L_ = sup{ _t_ ≤ 1 : _Bt_ = 0}. By (8.2.4), 

**==> picture [351 x 126] intentionally omitted <==**

Our next step is to let _t_ = _s/_ ( _r_ + _s_ ) to convert the integral over _r_ ∈ [1 − _s,_ ∞) into one over _t_ ∈ [0 _, s_ ]. _dt_ = − _s/_ ( _r_ + _s_ )[2] _dr_ , so to make the calculations easier we first rewrite the integral as 

**==> picture [162 x 31] intentionally omitted <==**

and then change variables to get 

**==> picture [296 x 26] intentionally omitted <==**

The arcsin may remind the reader of the limit theorem for _L_ 2 _n_ = sup{ _m_ ≤ 2 _n_ : _Sm_ = 0} given in Theorem 4.3.5. We will see in Section 8.6 that our new result is a consequence of the old one. 

375 

_8.4 Path Properties_ 

**Exercise 8.4.2.** Use (8.2.3) to show that _R_ = inf{ _t >_ 1 : _Bt_ = 0} has probability density 

**==> picture [152 x 13] intentionally omitted <==**

## **8.4.3** _**L´evy’s Modulus of Continuity**_ 

Let osc( _δ_ ) = sup{| _Bs_ − _Bt_ | : _s, t_ ∈ [0 _,_ 1] _,_ | _t_ − _s_ | _< δ_ }. 

**Theorem 8.4.2.** _With probability 1,_ 

**==> picture [150 x 20] intentionally omitted <==**

**Remark.** The constant 6 is not the best possible because the end of the proof is sloppy. L´evy (1937) showed 

**==> picture [160 x 21] intentionally omitted <==**

See McKean (1969), pp. 14–16, or Itˆo and McKean (1965), pp. 36–38, where a sharper result due to Chung, Erd¨os, and Sirao (1959) is proved. In contrast, if we look at the behavior at a single point, Theorem 8.8.7 below shows 

**==> picture [176 x 21] intentionally omitted <==**

_Proof._ Let _Im,n_ = [ _m_ 2[−] _[n] ,_ ( _m_ + 1)2[−] _[n]_ ], and _�m,n_ = sup{| _Bt_ − _B_ ( _m_ 2[−] _[n]_ )| : _t_ ∈ _Im,n_ } _._ From (8.4.4) and the scaling relation, it follows that 

**==> picture [234 x 33] intentionally omitted <==**

by Theorem 1.2.3 if _a_ ≥ 1. If _ϵ >_ 0, _b_ = 2(1 + _ϵ_ )(log 2), and _an_ = ( _bn_ )[1] _[/]_[2] , then the last result implies 

**==> picture [307 x 13] intentionally omitted <==**

so the Borel-Cantelli lemma implies that if _n_ ≥ _N_ ( _ω_ ), _�m,n_ ≤ ( _bn_ )[1] _[/]_[2] 2[−] _[n/]_[2] . Now if _s_ ∈ _Im,n_ , _s < t_ and | _s_ − _t_ | _<_ 2[−] _[n]_ , then _t_ ∈ _Im,n_ or _Im_ +1 _,n_ . I claim that in either case the triangle inequality implies 

**==> picture [116 x 12] intentionally omitted <==**

To see this, note that the worst case is _t_ ∈ _Im_ +1 _,n_ , but even in this case 

**==> picture [268 x 31] intentionally omitted <==**

376 

_Brownian Motion_ 

It follows from the last estimate that for 2[−][(] _[n]_[+][1)] ≤ _δ <_ 2[−] _[n]_ 

**==> picture [334 x 13] intentionally omitted <==**

Recall _b_ = 2(1 + _ϵ_ ) log 2 and observe exp((log 2)(log2 1 _/δ_ )) = 1 _/δ_ . ■ 

## **8.5 Martingales** 

At the end of Section 5.7 we used martingales to study the hitting times of random walks. The same methods can be used on Brownian motion, once we prove 

**Theorem 8.5.1.** _Let Xt be a right continuous martingale adapted to a right continuous filtration. If T is a bounded stopping time, then EXT_ = _EX_ 0 _._ 

_Proof._ Let _n_ be an integer so that _P_ ( _T_ ≤ _n_ − 1) = 1. As in the proof of the strong Markov property, let _Tm_ = ([2 _[m] T_ ] + 1) _/_ 2 _[m]_ . _Yk[m]_[=] _[ X]_[(] _[k]_[2][−] _[m]_[)][is][a][martingale][with] respect to _Fk[m]_[=] _[ F]_[(] _[k]_[2][−] _[m]_[) and] _[ S][m]_[=][ 2] _[m][T][m]_[is a stopping time for (] _[Y][ m] k_[,] _[ F] k[m]_[), so by] Exercise 5.4.3, 

**==> picture [205 x 13] intentionally omitted <==**

As _m_ ↑∞, _X_ ( _Tm_ ) → _X_ ( _T_ ) by right continuity and _F_ ( _Tm_ ) ↓ _F_ ( _T_ ) by Theorem 8.3.6, so it follows from Theorem 5.6.3 that 

**==> picture [96 x 10] intentionally omitted <==**

Taking expected values gives _EX_ ( _T_ ) = _EXn_ = _EX_ 0, since _Xn_ is a martingale. ■ 

**Theorem 8.5.2.** _Bt is a martingale w.r.t. the σ -fields Ft defined in Section 8.2._ 

**Note.** We will use these _σ_ -fields in all of the martingale results but will not mention them explicitly in the statements. 

_Proof._ The Markov property implies that 

**==> picture [130 x 12] intentionally omitted <==**

since symmetry implies _EyBu_ = _y_ for all _u_ ≥ 0 _._ 

**==> picture [8 x 8] intentionally omitted <==**

From Theorem 8.5.2, it follows immediately that we have 

**==> picture [302 x 11] intentionally omitted <==**

_Proof._ Let _T_ = _Ta_ ∧ _Tb_ . Theorem 8.2.8 implies that _T <_ ∞ a.s. Using Theorems 8.5.1 and 8.5.2, it follows that _x_ = _ExB_ ( _T_ ∧ _t_ ). Letting _t_ →∞ and using the bounded convergence theorem, it follows that 

**==> picture [183 x 10] intentionally omitted <==**

Solving for _Px_ ( _Ta < Tb_ ) now gives the desired result. 

■ 

_8.5 Martingales_ 

377 

**Example 8.5.1. Optimal doubling in backgammon** (Keeler and Spencer, 1975). In our idealization, backgammon is a Brownian motion starting at 1 _/_ 2 run until it hits 1 or 0, and _Bt_ is the probability you will win given the events up to time _t_ . Initially, the “doubling cube” sits in the middle of the board and either player can “double,” that is, tell the other player to play on for twice the stakes or give up and pay the current wager. If a player accepts the double (that is, decides to play on), she gets possession of the doubling cube and is the only one who can offer the next double. 

A doubling strategy is given by two numbers _b <_ 1 _/_ 2 _< a_ , that is, offer a double when _Bt_ ≥ _a_ and give up if the other player doubles and _Bt < b_ . It is not hard to see that for the optimal strategy, _b_[∗] = 1 − _a_[∗] , and that when _Bt_ = _b_[∗] , accepting and giving up must have the same payoff. If you accept when your probability of winning is _b_[∗] , then you lose 2 dollars when your probability hits 0, but you win 2 dollars when your probability of winning hits _a_[∗] , since at that moment you can double and the other player gets the same payoff if they give up or play on. If giving up or playing on at _b_[∗] is to have the same payoff, we must have 

**==> picture [135 x 24] intentionally omitted <==**

Writing _b_[∗] = _c_ and _a_[∗] = 1 − _c_ and solving, we have −(1 − _c_ ) = 2 _c_ − 2(1 − 2 _c_ ) or 1 = 5 _c_ . Thus _b_[∗] = 1 _/_ 5 and _a_[∗] = 4 _/_ 5. In words you should offer a double if your odds of winning are 80% and accept if they are ≥20%. 

**Theorem 8.5.4.** _Bt_[2][−] _[t][is a martingale.]_ 

_Proof._ Writing _Bt_[2][=][ (] _[B][s]_[+] _[ B][t]_[−] _[B]_[2][)][2][ we have] 

**==> picture [272 x 53] intentionally omitted <==**

since _Bt_ − _Bs_ is independent of _Fs_ and has mean 0 and variance _t_ − _s._ 

**==> picture [9 x 8] intentionally omitted <==**

**Theorem 8.5.5.** _Let T_ = inf{ _t_ : _Bt_ ∈ _/_ ( _a, b_ )} _, where a <_ 0 _< b._ 

**==> picture [56 x 10] intentionally omitted <==**

_Proof._ Theorem 8.5.1 and 8.5.4 imply _E_ 0( _B_[2] ( _T_ ∧ _t_ )) = _E_ 0( _T_ ∧ _t_ )). Letting _t_ → ∞ and using the monotone convergence theorem gives _E_ 0( _T_ ∧ _t_ ) ↑ _E_ 0 _T_ . Using the bounded convergence theorem and Theorem 8.5.3, we have 

**==> picture [327 x 24] intentionally omitted <==**

**Theorem 8.5.6.** exp( _θBt_ − ( _θ_[2] _t/_ 2)) _is a martingale._ 

378 

_Brownian Motion_ 

_Proof._ Bringing exp( _θBs_ ) outside 

**==> picture [233 x 11] intentionally omitted <==**

**==> picture [128 x 14] intentionally omitted <==**

since _Bt_ − _Bs_ is independent of _Fs_ and has a normal distribution with mean 0 and variance _t_ − _s._ ■ 

**Theorem 8.5.7.** _If Ta_ = inf{ _t_ : _Bt_ = _a_ } _then E_ 0 exp(− _λT a_ ) = exp(− _a_ ~~√~~ 2 _λ_ ) _._ 

_Proof._ Theorems 8.5.1 and 8.5.6 imply that 1 = _E_ 0 exp( _θB_ ( _T_ ∧ _t_ ) − _θ_[2] ( _Ta_ ∧ _t_ ) _/_ 2). Taking _θ_ = ~~√~~ 2 _λ_ , letting _t_ →∞, and using the bounded convergence theorem gives 1 = _E_ 0 exp( _a_ ~~√~~ 2 _λ_ − _λTa_ ). ■ 

**Exercise 8.5.1.** Let _T_ = inf{ _Bt_ ̸∈ (− _a, a_ )}. Show that 

**==> picture [141 x 13] intentionally omitted <==**

**Exercise 8.5.2.** The point of this exercise is to get information about the amount of time it takes Brownian motion with drift − _b_ , _Xt_ ≡ _Bt_ − _bt_ to hit level _a_ . Let _τ_ = inf{ _t_ : _Bt_ = _a_ + _bt_ }, where _a >_ 0. (i) Use the martingale exp( _θBt_ − _θ_[2] _t/_ 2) with _θ_ = _b_ + ( _b_[2] + 2 _λ_ )[1] _[/]_[2] to show 

**==> picture [192 x 13] intentionally omitted <==**

Letting _λ_ → 0 gives _P_ 0( _τ <_ ∞) = exp(−2 _ab_ ). 

**Exercise 8.5.3.** Let _σ_ = inf{ _t_ : _Bt_ ∈ _/_ ( _a, b_ )} and let _λ >_ 0. Use the strong Markov property to show 

**==> picture [317 x 12] intentionally omitted <==**

(ii) Interchange the roles of a and _b_ to get a second equation, use Theorem 8.5.7, and solve to get 

**==> picture [262 x 36] intentionally omitted <==**

**Theorem 8.5.8.** _If u_ ( _t, x_ ) _is a polynomial in t and x with_ 

**==> picture [217 x 26] intentionally omitted <==**

_then u_ ( _t, Bt_ ) _is a martingale._ 

_8.5 Martingales_ 

379 

_Proof._ Let _pt_ ( _x, y_ ) = (2 _πt_ )[−][1] _[/]_[2] exp(−( _y_ − _x_ )[2] _/_ 2 _t_ ). The first step is to check that _pt_ satisfies the heat equation: _∂pt /∂t_ = (1 _/_ 2) _∂_[2] _pt /∂y_[2] . 

**==> picture [360 x 91] intentionally omitted <==**

Interchanging _∂/∂t_ and � , and using the heat equation 

**==> picture [279 x 57] intentionally omitted <==**

Integrating by parts twice the above 

**==> picture [194 x 27] intentionally omitted <==**

Since _u_ ( _t, y_ ) is a polynomial, there is no question about the convergence of integrals and there is no contribution from the boundary terms when we integrate by parts. ■ 

Examples of functions that satisfy (8.5.1) are exp( _θx_ − _θ_[2] _t/_ 2), _x_ , _x_[2] − _t_ , _x_[3] − 3 _tx_ , _x_[4] − 6 _x_[2] _t_ + 3 _t_[2] _. . ._ 

**Theorem 8.5.9.** _If T_ = inf{ _t_ : _Bt_ ∈ _/_ (− _a, a_ )} _then ET_[2] = 5 _a_[4] _/_ 3 _._ 

_Proof._ Theorem 8.5.1 implies 

**==> picture [232 x 12] intentionally omitted <==**

From Theorem 8.5.5, we know that _ET_ = _a_[2] _<_ ∞. Letting _t_ →∞ and using the dominated convergence theorem on the left-hand side and the monotone convergence theorem on the right gives 

**==> picture [114 x 12] intentionally omitted <==**

Plugging in _ET_ = _a_[2] gives the desired result. 

**==> picture [9 x 8] intentionally omitted <==**

**Exercise 8.5.4.** If _T_ = inf{ _t_ : _Bt_ ∈ _/_ ( _a, b_ )}, where _a <_ 0 _< b_ and _a_ ̸= − _b_ , then _T_ and _B_[2][not][independent,][so][we][cannot][calculate] _[ET]_[ 2][as][we][did][in][the][proof] _T_[are] of Theorem 8.5.9. Use the Cauchy-Schwarz inequality to estimate _E_ ( _T BT_[2][)][and] conclude _ET_[2] ≤ _C E_ ( _BT_[4][), where] _[ C]_[is independent of] _[ a]_[ and] _[ b.]_ 

380 

_Brownian Motion_ 

**Exercise 8.5.5.** Find a martingale of the form _Bt_[6][−] _[c]_[1] _[tB] t_[4][+] _[ c]_[2] _[t]_[2] _[B] t_[2][−] _[c]_[3] _[t]_[3][and] use it to compute the third moment of _T_ = inf{ _t_ : _Bt_ ∈ _/_ (− _a, a_ )}. 

**Exercise 8.5.6.** Show that (1 + _t_ )[−][1] _[/]_[2] exp( _Bt_[2] _[/]_[2(1][ +] _[ t]_[))][is][a][martingale][and][use] this to conclude that lim sup _t_ →∞ _Bt /_ ((1 + _t_ ) log(1 + _t_ ))[1] _[/]_[2] ≤ 1 _/_ √2 a.s. 

## **8.5.1** _**Multidimensional Brownian Motion**_ 

Let _�f_ =[�] _[d] i_ =1 _[∂]_[2] _[f/∂x] i_[2][be the Laplacian of] _[ f]_[ . The starting point for our inves-] tigation is to note that repeating the calculation from the proof of Theorem 8.5.8 shows that in _d >_ 1 dimensions, 

**==> picture [178 x 13] intentionally omitted <==**

satisfies the heat equation _∂pt /∂t_ = (1 _/_ 2) _�ypt_ , where the subscript _y_ on _δ_ indicates that the Laplacian acts in the _y_ variable. 

**Theorem 8.5.10.** _Suppose v_ ∈ _C_[2] _, that is, all first- and second-order partial derivatives exist and are continuous, and v has compact support. Then_ 

**==> picture [188 x 27] intentionally omitted <==**

_Proof._ Repeating the proof of Theorem 8.5.8, 

**==> picture [172 x 88] intentionally omitted <==**

the calculus steps being justified by our assumptions. 

**==> picture [8 x 8] intentionally omitted <==**

We will use this result for two special cases: 

**==> picture [131 x 34] intentionally omitted <==**

We leave it to the reader to check that in each case _�ϕ_ = 0. Let _Sr_ = inf{ _t_ : | _Bt_ | = _r_ }, _r < R_ , and _τ_ = _Sr_ ∧ _SR_ . The first detail is to note that Theorem 8.2.8 implies that if | _x_ | _< R_ , then _Px_ ( _SR <_ ∞). Once we know this, we can conclude 

**==> picture [256 x 12] intentionally omitted <==**

_8.5 Martingales_ 

381 

_Proof._ It follows from Theorem 8.5.4 that | _Bt_ |[2] − _dt_ =[�] _[d] i_ =1[(] _[B] t[i]_[)][2][ −] _[t]_[is][a][mar-] tingale. Theorem 8.5.1 implies | _x_ |[2] = _E_ | _BSR_ ∧ _t_ |[2] − _dE_ ( _SR_ ∧ _t_ ). Letting _t_ →∞ gives the desired result. ■ 

**Lemma 8.5.12.** _ϕ_ ( _x_ ) = _Exϕ_ ( _Bτ_ ) 

_Proof._ Define _ψ_ ( _x_ ) = _g_ (| _x_ |) to be _C_[2] and have compact support, and have _ψ_ ( _x_ ) = _φ_ ( _x_ ) when _r <_ | _x_ | _< R_ . Theorem 8.5.10 implies that _ψ_ ( _x_ ) = _Exψ_ ( _Bt_ ∧ _τ_ ). Letting _t_ →∞ now gives the desired result. ■ 

Lemma 8.5.12 implies that 

**==> picture [228 x 11] intentionally omitted <==**

where _ϕ_ ( _r_ ) is short for the value of _ϕ_ ( _x_ ) on { _x_ : | _x_ | = _r_ }. Solving now gives 

**==> picture [245 x 26] intentionally omitted <==**

In _d_ = 2, the last formula says 

**==> picture [250 x 27] intentionally omitted <==**

If we fix _r_ and let _R_ →∞ in (8.5.3), the right-hand sidegoes to 1. So 

_Px_ ( _Sr <_ ∞) = 1 for any _x_ and any _r >_ 0 

It follows that two-dimensional Brownian motion is **recurrent** inthe sense that if _G_ is any open set, then _Px_ ( _Bt_ ∈ _G_ i.o.) ≡ 1. 

If we fix _R_ , let _r_ → 0 in (8.5.3), and let _S_ 0 = inf{ _t >_ 0 : _Bt_ = 0}, then for _x_ ̸= 0 

**==> picture [164 x 16] intentionally omitted <==**

Since this holds for all _R_ and since the continuity of Brownian pathsimplies _SR_ ↑∞ as _R_ ↑∞, we have _Px_ ( _S_ 0 _<_ ∞) = 0 for all _x_ ̸= 0. To extend the last result to _x_ = 0, we note that the Markov property implies 

**==> picture [232 x 11] intentionally omitted <==**

for all _ϵ >_ 0 _,_ so _P_ 0( _Bt_ = 0 for some _t >_ 0) = 0, and thanks to our definition of _S_ 0 = inf{ _t >_ 0 : _Bt_ = 0}, we have 

**==> picture [241 x 11] intentionally omitted <==**

Thus, in _d_ ≥ 2 Brownian motion will not hit 0 at a positive time even if it starts there. 

For _d_ ≥ 3, formula (8.5.2) says 

**==> picture [248 x 26] intentionally omitted <==**

There is no point in fixing _R_ and letting _r_ → 0, here. The fact that two-dimensional Brownian motion does not hit 0 implies that three-dimensional Brownian motion 

382 

_Brownian Motion_ 

does not hit 0 and indeed will not hit the line { _x_ : _x_ 1 = _x_ 2 = 0}. If we fix _r_ and let _R_ →∞ in (8.5.5), we get 

**==> picture [273 x 13] intentionally omitted <==**

From the last result it follows easily that for _d_ ≥ 3, Brownian motionis **transient** , that is, it does not return infinitely often to any bounded set. 

**Theorem 8.5.13.** _As t_ →∞ _,_ | _Bt_ | →∞ _a.s._ 

_Proof._ Let _An_ = {| _Bt_ | _> n_[1][−] _[ϵ]_ for all _t_ ≥ _Sn_ }. The strong Markov property implies 

**==> picture [239 x 14] intentionally omitted <==**

**==> picture [222 x 12] intentionally omitted <==**

**==> picture [159 x 11] intentionally omitted <==**

So infinitely often the Brownian path never returns to { _x_ : | _x_ | ≤ _n_[1][−] _[ϵ]_ } after time _Sn_ , and this implies the desired result. ■ 

The scaling relation (8.1.1) implies that _S_ ~~[√]~~ _t_[=] _[d][tS]_[1][,][so][the][proof][of][Theorem] 8.5.13 suggests that 

**==> picture [84 x 13] intentionally omitted <==**

Dvoretsky and Erd¨os (1951) have proved the following result about how fast Brownian motion goes to ∞ in _d_ ≥ 3. 

**Theorem 8.5.14.** _Suppose g_ ( _t_ ) _is positive and decreasing. Then_ 

**==> picture [183 x 13] intentionally omitted <==**

∞ _d_ −2 _according as_ � _g_ ( _t_ ) _/t dt_ = ∞ _or <_ ∞ _._ 

Here the absence of the lower limit implies that we are only concerned with the behavior of the integral “near ∞.” A little calculus shows that 

**==> picture [147 x 26] intentionally omitted <==**

according as _α_ ≤ 1 or _α >_ 1, so _Bt_ goes to ∞ faster than[√] _t/_ (log _t_ ) _[α/d]_[−][2] for any _α >_ 1. Note that in view of the Brownian scaling relationship _Bt_ = _d t_[1] _[/]_[2] _B_ 1, we could not sensibly expect escape at a faster rate than ~~[√]~~ _t_ . The last result shows that the escape rate is not much slower. 

## **8.6 Donsker’s Theorem** 

Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with _EX_ = 0 and _EX_[2] = 1, and let _Sn_ = _X_ 1 + · · · + _Xn_ . In this section, we will show that as _n_ →∞, _S_ ( _nt_ ) _/n_[1] _[/]_[2] , 0 ≤ _t_ ≤ 1 converges in 

_8.6 Donsker’s Theorem_ 

383 

distribution to _Bt_ , 0 ≤ _t_ ≤ 1, a Brownian motion starting from _B_ 0 = 0. We will say precisely what the last sentence means below. The key to its proof is: 

**Theorem 8.6.1. Skorokhod’s representation theorem.** _If EX_ = 0 _and EX_[2] _<_ ∞ _, then there is a stopping time T for Brownian motion so that BT_ = _d X and ET_ = _EX_[2] _._ 

**Remark.** The Brownian motion in the statement and all the Brownian motions in this section have _B_ 0 = 0 _._ 

_Proof._ Suppose first that _X_ is supported on { _a, b_ }, where _a <_ 0 _< b_ . Since _EX_ = 0, we must have 

**==> picture [196 x 24] intentionally omitted <==**

If we let _T_ = _Ta,b_ = inf{ _t_ : _Bt_ ∈ _/_ ( _a, b_ )}, then Theorem 8.5.3 implies _BT_ = _d X_ and Theorem 8.5.5 tells us that 

**==> picture [87 x 14] intentionally omitted <==**

To treat the general case, we will write _F_ ( _x_ ) = _P_ ( _X_ ≤ _x_ ) as a mixture of two point distributions with mean 0. Let 

**==> picture [164 x 28] intentionally omitted <==**

If _ϕ_ is bounded and _ϕ_ (0) = 0, then using the two formulas for _c_ , 

**==> picture [260 x 97] intentionally omitted <==**

So we have 

**==> picture [356 x 28] intentionally omitted <==**

The last equation gives the desired mixture. If we let ( _U, V_ ) ∈ **R**[2] have 

**==> picture [130 x 11] intentionally omitted <==**

**==> picture [297 x 27] intentionally omitted <==**

for _A_ ⊂ (−∞ _,_ 0) × (0 _,_ ∞) and define probability measures by _µ_ 0 _,_ 0({0}) = 1 and 

**==> picture [260 x 21] intentionally omitted <==**

384 

_Brownian Motion_ 

then 

**==> picture [180 x 27] intentionally omitted <==**

We proved the last formula when _ϕ_ (0) = 0, but it is easy to see that it is true in general. Letting _ϕ_ ≡ 1 in the last equation shows that the measure defined in (8.6.1) has total mass 1. 

From the calculations above it follows that if we have ( _U, V_ ) with distribution given in (8.6.1) and an independent Brownian motion defined on the same space, then _B_ ( _TU,V_ ) = _d X_ . Sticklers for detail will notice that _TU,V_ is not a stopping time for _Bt_ since ( _U, V_ ) is independent of the Brownian motion. This is not a serious problem since if we condition on _U_ = _u_ and _V_ = _v_ , then _Tu,v_ is a stopping time, and this is good enough for all the calculations below. For instance, to compute _E_ ( _TU,V_ ) we observe 

**==> picture [195 x 12] intentionally omitted <==**

by Theorem 8.5.5. (8.6.1) implies 

**==> picture [247 x 63] intentionally omitted <==**

since 

**==> picture [164 x 28] intentionally omitted <==**

Using the second expression for _c_ now gives 

**==> picture [318 x 28] intentionally omitted <==**

**Exercise 8.6.1.** Use Exercise 8.5.4 to conclude that _E_ ( _TU,V_[2][)][ ≤] _[CEX]_[4] _[.]_ 

**Remark.** One can embed distributions in Brownian motion without adding random variables to the probability space: see Dubins (1968), Root (1969), or Sheu (1986). From Theorem 8.6.1, it is only a small step to: 

**Theorem 8.6.2.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with a distribution F , which has mean 0 and variance 1, and let Sn_ = _X_ 1 + · · · + _Xn. There is a sequence of stopping times T_ 0 = 0 _, T_ 1 _, T_ 2 _, . . . such that Sn_ = _d B_ ( _Tn_ ) _and Tn_ − _Tn_ −1 _are independent and identically distributed._ 

385 

_8.6 Donsker’s Theorem_ 

_Proof._ Let ( _U_ 1 _, V_ 1) _,_ ( _U_ 2 _, V_ 2) _, . . ._ be i.i.d. and have distribution given in (8.6.1), and let _Bt_ be an independent Brownian motion. Let _T_ 0 = 0, and for _n_ ≥ 1, let 

**==> picture [282 x 11] intentionally omitted <==**

As a corollary of Theorem 8.6.2, we get: 

**Theorem 8.6.3. Central limit theorem.** _Under the hypotheses of Theorem 8.6.2, Sn/_ ~~[√]~~ _n_ ⇒ _χ, where χ has the standard normal distribution._ 

_Proof._ If we let _Wn_ ( _t_ ) = _B_ ( _nt_ ) _/_[√] _n_ = _d Bt_ by Brownian scaling, then 

**==> picture [152 x 15] intentionally omitted <==**

The weak law of large numbers implies that _Tn/n_ → 1 in probability. It should be clear from this that _Sn/_ ~~[√]~~ _n_ ⇒ _B_ 1. To fill in the details, let _ϵ >_ 0, pick _δ_ so that 

**==> picture [234 x 11] intentionally omitted <==**

then pick _N_ large enough so that for _n_ ≥ _N_ , _P_ (| _Tn/n_ − 1| _> δ_ ) _< ϵ/_ 2. The last two estimates imply that for _n_ ≥ _N_ 

**==> picture [147 x 11] intentionally omitted <==**

Since _ϵ_ is arbitrary, it follows that _Wn_ ( _Tn/n_ ) − _Wn_ (1) → 0 in probability. Applying the converging together lemma, Exercise 3.2.13, with _Xn_ = _Wn_ (1) and _Zn_ = _Wn_ ( _Tn/n_ ), the desired result follows. ■ 

Our next goal is to prove a strengthening of the central limit theorem that allows us to obtain limit theorems for functionals of { _Sm_ : 0 ≤ _m_ ≤ _n_ }, for example: max0≤ _m_ ≤ _n Sm_ or |{ _m_ ≤ _n_ : _Sm >_ 0}|. Let _C_ [0 _,_ 1] = {continuous _ω_ : [0 _,_ 1] → **R** }. When equipped with the norm ∥ _ω_ ∥= sup{| _ω_ ( _s_ )| : _s_ ∈ [0 _,_ 1]}, _C_ [0 _,_ 1] becomes a complete separable metric space. To fit _C_ [0 _,_ 1] into the framework of Section 3.9, we want our measures defined on _B_ = the _σ_ -field generated by the open sets. Fortunately, 

**Lemma 8.6.4.** _B is the same as C the σ -field generated by the finite dimensional sets_ { _ω_ : _ω_ ( _ti_ ) ∈ _Ai_ } _._ 

_Proof._ Observe that if _ξ_ is a given continuous function, 

**==> picture [275 x 11] intentionally omitted <==**

where the intersection is over all rationals in [0,1]. Letting _n_ →∞ shows { _ω_ : ∥ _ω_ − _ξ_ ∥ _< r_ } ∈ _C_ and _B_ ⊂ _C_ . To prove the reverse inclusion, observe that if the _Ai_ are open, the finite dimensional set { _ω_ : _ω_ ( _ti_ ) ∈ _Ai_ } is open, so the _π_ − _λ_ theorem implies _B_ ⊃ _C_ . ■ 

386 

_Brownian Motion_ 

A sequence of probability measures _µn_ on _C_ [0 _,_ 1] is said to **converge weakly** to a limit _µ_ if for all bounded continuous functions _ϕ_ : _C_ [0 _,_ 1] → **R** , � _ϕ dµn_ → � _ϕ dµ_ . Let **N** be the nonnegative integers and let 

**==> picture [198 x 34] intentionally omitted <==**

We will prove: 

**Theorem 8.6.5. Donsker’s theorem.** _Under the hypotheses of Theorem 8.6.3,_ 

**==> picture [84 x 12] intentionally omitted <==**

_that is, the associated measures on C_ [0 _,_ 1] _converge weakly._ 

To motivate ourselves for the proof, we will begin by extracting several corollaries. The key to each one is a consequence of the following result, which follows from Theorem 3.9.1. 

**Theorem 8.6.6.** _If ψ_ : _C_ [0 _,_ 1] → **R** _has the property that it is continuous P_ 0 _- a.s., then_ 

**==> picture [112 x 12] intentionally omitted <==**

**Example 8.6.1.** Let _ψ_ ( _ω_ ) = _ω_ (1). In this case, _ψ_ : _C_ [0 _,_ 1] → **R** is continuous and Theorem 8.6.6 gives the central limit theorem. 

**Example 8.6.2. Maxima.** Let _ψ_ ( _ω_ ) = max{ _ω_ ( _t_ ) : 0 ≤ _t_ ≤ 1}. Again, _ψ_ : _C_ [0 _,_ 1] → **R** is continuous. This time Theorem 8.6.6 implies 

**==> picture [141 x 18] intentionally omitted <==**

To complete the picture, we observe that by (8.4.4), the distribution of the right-hand side is 

**==> picture [189 x 10] intentionally omitted <==**

**Exercise 8.6.2.** Suppose _Sn_ is one-dimensional simple random walk and let 

**==> picture [124 x 16] intentionally omitted <==**

be the number of points visited by time _n_ . Show that _Rn/_ ~~[√]~~ _n_ ⇒ _a_ limit. 

**Example 8.6.3. Last 0 before time** _**n**_ **.** Let _ψ_ ( _ω_ ) = sup{ _t_ ≤ 1 : _ω_ ( _t_ ) = 0}. This time, _ψ_ is not continuous, for if _ωϵ_ with _ωϵ_ (0) = 0 is piecewise linear with slope 1 on [0 _,_ 1 _/_ 3 + _ϵ_ ], −1 on [1 _/_ 3 + _ϵ,_ 2 _/_ 3], and slope 1 on [2 _/_ 3 _,_ 1], then _ψ_ ( _ω_ 0) = 2 _/_ 3 but _ψ_ ( _ωϵ_ ) = 0 for _ϵ >_ 0. 

_8.6 Donsker’s Theorem_ 

387 

**==> picture [191 x 50] intentionally omitted <==**

It is easy to see that if _ψ_ ( _ω_ ) _<_ 1 and _ω_ ( _t_ ) has positive and negative values in each interval ( _ψ_ ( _ω_ ) − _δ, ψ_ ( _ω_ )), then _ψ_ is continuous at _ω_ . By arguments in Subsection 8.4.1, the last set has _P_ 0 measure 1. (If the zero at _ψ_ ( _ω_ ) was isolated on the left, it would not be isolated on the right.) It follows that 

**==> picture [264 x 11] intentionally omitted <==**

The distribution of _L_ is given in (8.4.9). The last result shows that the arcsine law, Theorem 4.3.5, proved for simple random walks holds when the mean is 0 and 

## **Example 8.6.4. Occupation times of half-lines.** Let 

**==> picture [146 x 11] intentionally omitted <==**

The point _ω_ ≡ _a_ shows that _ψ_ is not continuous, but it is easy to see that _ψ_ is continuous at paths _ω_ with |{ _t_ ∈ [0 _,_ 1] : _ω_ ( _t_ ) = _a_ }| = 0. Fubini’s theorem implies that 

**==> picture [222 x 28] intentionally omitted <==**

so _ψ_ is continuous _P_ 0-a.s. With a little work, Theorem 8.6.6 implies 

**==> picture [226 x 12] intentionally omitted <==**

_Proof._ Application of Theorem 8.6.6 gives that for any _a_ , 

**==> picture [238 x 12] intentionally omitted <==**

To convert this into a result about |{ _m_ ≤ _n_ : _Sm > a_ ~~[√]~~ _n_ }|, we note that on {max _m_ ≤ _n_ | _Xm_ | ≤ _ϵ_[√] _n_ }, which by Chebyshev’s inequality has a probability → 1, we have 

**==> picture [316 x 43] intentionally omitted <==**

Combining this with the first conclusion of the proof and using the fact that _b_ →|{ _t_ ∈ [0 _,_ 1] : _Bt > b_ }| is continuous at _b_ = _a_ with probability 1, one arrives easily at the desired conclusion. ■ 

To compute the distribution of |{ _t_ ∈ [0 _,_ 1] : _Bt >_ 0}|, observe that we proved in Theorem 4.3.7 that if _Sn_ = _d_ − _Sn_ and _P_ ( _Sm_ = 0) = 0 for all _m_ ≥ 1, for example, 

388 

_Brownian Motion_ 

the _Xi_ have a symmetric continuous distribution, then the left-hand side converges to the arcsine law, so the right-hand side has that distribution and is the limit for any random walk with mean 0 and finite variance. The last argument uses an idea called the “invariance principle” that originated with Erd¨os and Kac (1946, 1947): the asymptotic behavior of functionals of _Sn_ should be the same as long as the central limit theorem applies. Our final application is from the original paper of Donsker (1951). Erd¨os and Kac (1946) give the limit distribution for the case _k_ = 2 _._ 

**Example 8.6.5.** Let _ψ_ ( _ω_ ) = �[0 _,_ 1] _[ω]_[(] _[t]_[)] _[k][dt]_[where] _[ k][>]_[ 0 is an integer.] _[ ψ]_[is contin-] uous, so applying Theorem 8.6.6 gives 

**==> picture [142 x 28] intentionally omitted <==**

To convert this into a result about the original sequence, we begin by observing that if _x < y_ with | _x_ − _y_ | ≤ _ϵ_ and | _x_ | _,_ | _y_ | ≤ _M_ , then 

**==> picture [160 x 27] intentionally omitted <==**

From this, it follows that on 

we have 

**==> picture [255 x 89] intentionally omitted <==**

For fixed _M_ , it follows from Chebyshev’s inequality, Example 8.6.2, and Theorem 3.2.5 that 

**==> picture [185 x 27] intentionally omitted <==**

The right-hand side is close to 0 if _M_ is large, so 

**==> picture [192 x 32] intentionally omitted <==**

in probability, and it follows from the converging together lemma (Exercise 3.2.13) that 

**==> picture [130 x 32] intentionally omitted <==**

It is remarkable that the last result holds under the assumption that _EXi_ = 0 and _EXi_[2][=][ 1, that is, we do not need to assume that] _[ E]_[|] _[X] i[k]_[|] _[ <]_[ ∞][.] 

_8.6 Donsker’s Theorem_ 

389 

**Exercise 8.6.3.** When _k_ = 1, the last result says that if _X_ 1 _, X_ 2 _, . . ._ are i.i.d. with _EXi_ = 0 and _EXi_[2][=][ 1, then] 

**==> picture [166 x 31] intentionally omitted <==**

(i) Show that the right-hand side has a normal distribution with mean 0 and variance 1 _/_ 3. (ii) Deduce this result from the Lindeberg-Feller theorem. 

_Proof of Theorem 8.6.5._ To simplify the proof and prepare for generalizations in the next section, let _Xn,m_ , 1 ≤ _m_ ≤ _n_ , be a triangular array of random variables, _Sn,m_ = _Xn,_ 1 + · · · + _Xn,m_ and suppose _Sn,m_ = _B_ ( _τm[n]_[). Let] 

**==> picture [278 x 34] intentionally omitted <==**

**Lemma 8.6.7.** _If τ_ [ _[n] ns_ ][→] _[s][in probability for each][ s]_[∈][[0] _[,]_[ 1]] _[ then]_ 

**==> picture [162 x 11] intentionally omitted <==**

To make the connection with the original problem, let _Xn,m_ = _Xm/_ ~~[√]~~ _n_ and define _τ_ 1 _[n][, . . . , τ][ n] n_[so that (] _[S][n,]_[1] _[, . . . , S][n,n]_[)][ =] _[d]_[(] _[B]_[(] _[τ][ n]_ 1[)] _[, . . . , B]_[(] _[τ] n[ n]_[)). If] _[ T]_[1] _[, T]_[2] _[, . . .]_[ are] the stopping times defined in the proof of Theorem 8.6.3, Brownian scaling implies _τm[n]_[=] _[d][T][m][/n]_[, so the hypothesis of Lemma][ 8.6.7][ is satisfied.] 

_Proof._ The fact that _B_ has continuous paths (and hence is uniformly continuous on [0,1]) implies that if _ϵ >_ 0 then there is a _δ >_ 0 so that 1 _/δ_ is an integer and 

(a) _P_ (| _Bt_ − _Bs_ | _< ϵ_ for all 0 ≤ _s_ ≤ 1 _,_ | _t_ − _s_ | _<_ 2 _δ_ ) _>_ 1 − _ϵ_ 

The hypothesis of Lemma 8.6.7 implies that if _n_ ≥ _Nδ_ , then 

**==> picture [234 x 13] intentionally omitted <==**

Since _m_ → _τm[n]_[is increasing, it follows that if] _[ s]_[∈][((] _[k]_[ −][1)] _[δ, kδ]_[),] 

**==> picture [124 x 34] intentionally omitted <==**

so if _n_ ≥ _Nδ_ , 

**==> picture [258 x 28] intentionally omitted <==**

When the events in (a) and (b) occur 

(c) | _Sn,m_ − _Bm/n_ | _< ϵ_ for all _m_ ≤ _n_ 

390 

_Brownian Motion_ 

To deal with _t_ = ( _m_ + _θ_ ) _/n_ with 0 _< θ <_ 1, we observe that 

**==> picture [269 x 31] intentionally omitted <==**

Using (c) on the first two terms and (a) on the last two, we see that if _n_ ≥ _Nδ_ and 1 _/n <_ 2 _δ_ , then ∥ _Sn,_ ( _n_ ·) − _B_ (·)∥ _<_ 2 _ϵ_ with probability ≥ 1 − 2 _ϵ_ . Since _ϵ_ is arbitrary, the proof of Lemma 8.6.7 is complete. ■ 

To get Theorem 8.6.5 now, we have to show: 

**Lemma 8.6.8.** _If ϕ is bounded and continuous, then Eϕ_ ( _Sn,_ ( _n_ ·)) → _Eϕ_ ( _B_ (·)) _._ 

_Proof._ For fixed _ϵ >_ 0, let _Gδ_ = { _ω_ : if ∥ _ω_ − _ω_[′] ∥ _< δ_ then | _ϕ_ ( _ω_ ) − _ϕ_ ( _ω_[′] )| _< ϵ_ }. Since _ϕ_ is continuous, _Gδ_ ↑ _C_ [0 _,_ 1] as _δ_ ↓ 0. Let _�_ = ∥ _Sn,_ ( _n_ ·) − _B_ (·)∥. The desired result now follows from Lemma 8.6.7 and the trivial inequality 

**==> picture [327 x 12] intentionally omitted <==**

To accommodate our final example, we need a trivial generalization of Theorem 8.6.5. Let _C_ [0 _,_ ∞) = {continuous _ω_ : [0 _,_ ∞) → **R** } and let _C_ [0 _,_ ∞) be the _σ_ - field generated by the finite dimensional sets. Given a probability measure _µ_ on _C_ [0 _,_ ∞), there is a corresponding measure _πM µ_ on _C_ [0 _, M_ ] = {continuous _ω_ : [0 _, M_ ] → **R** } (with _C_ [0 _, M_ ] the _σ_ -field generated by the finite dimensional sets) obtained by “cutting off the paths at time M.” Let ( _ψM ω_ )( _t_ ) = _ω_ ( _t_ ) for _t_ ∈ [0 _, M_ ] and let _πM µ_ = _µ_ ◦ _ψM_[−][1][.][We][say][that][a][sequence][of][probability][measures] _[µ][n]_[on] _C_ [0 _,_ ∞) converges weakly to _µ_ if for all _M_ , _πM µn_ converges weakly to _πM µ_ on _C_ [0 _, M_ ], the last concept being defined by a trivial extension of the definitions for _M_ = 1. With these definitions, it is easy to conclude: 

**Theorem 8.6.9.** _S_ ( _n_ ·) _/_[√] _n_ ⇒ _B_ (·) _, that is, the associated measures on C_ [0 _,_ ∞) _converge weakly._ 

_Proof._ By definition, all we have to show is that weak convergence occurs on _C_ [0 _, M_ ] for all _M <_ ∞. The proof of Theorem 8.6.5 works in the same way when 1 is replaced by _M._ ■ 

**Example 8.6.6.** Let _Nn_ = inf{ _m_ : _Sm_ ≥[√] _n_ } and _T_ 1 = inf{ _t_ : _Bt_ ≥ 1}. Since _ψ_ ( _ω_ ) = _T_ 1( _ω_ ) ∧ 1 is continuous _P_ 0 a.s. on _C_ [0 _,_ 1] and the distribution of _T_ 1 is continuous, it follows from Theorem 8.6.6 that for 0 _< t <_ 1 

**==> picture [117 x 10] intentionally omitted <==**

Repeating the last argument with 1 replaced by _M_ and using Theorem 8.6.9 shows that the last conclusion holds for all _t._ 

_8.7 Empirical Distributions, Brownian Bridge_ 

391 

## **8.7 Empirical Distributions, Brownian Bridge** 

Let _X_ 1 _, X_ 2 _, . . ._ be i.i.d. with distribution _F_ . Theorem 2.4.7 shows that with probability 1, the empirical distribution 

**==> picture [136 x 24] intentionally omitted <==**

converges uniformly to _F_ ( _x_ ). In this section, we will investigate the rate of convergence when _F_ is continuous. We impose this restriction so we can reduce to the case of a uniform distribution on (0,1) by setting _Yn_ = _F_ ( _Xn_ ). (See Exercise 1.2.4.) Since _x_ → _F_ ( _x_ ) is nondecreasing and continuous and no observations land in intervals of constancy of _F_ , it is easy to see that if we let 

**==> picture [136 x 24] intentionally omitted <==**

## then 

**==> picture [178 x 22] intentionally omitted <==**

For the rest of the section, then, we will assume _Y_ 1 _, Y_ 2 _, . . ._ is i.i.d. uniform on (0,1). To be able to apply Donsker’s theorem, we will transform the problem. Put the observations _Y_ 1 _, . . . , Yn_ in increasing order: _U_ 1 _[n][< U][ n]_ 2 _[<]_[ · · ·] _[ < U][ n] n_[. I claim that] 

**==> picture [266 x 57] intentionally omitted <==**

since the sup occurs at a jump of _G_[ˆ] _n_ and the inf right before a jump. For a picture, see Figure 8.4. 

**==> picture [141 x 122] intentionally omitted <==**

**----- Start of picture text -----**<br>
•�<br>�•�<br>��•<br>max↓ • �� ↑<br>• �� min<br>•��<br>�<br>**----- End of picture text -----**<br>


Figure 8.4. Picture proof of formulas in (8.7.1). 

We will show that 

**==> picture [128 x 21] intentionally omitted <==**

has a limit, so the extra −1 _/n_ in the inf does not make any difference. 

392 

_Brownian Motion_ 

Our third and final maneuver is to give a special construction of the order statistics _U_ 1 _[n][< U][ n]_ 2[· · ·] _[ < U][ n] n_[.][Let] _[W]_[1] _[, W]_[2] _[, . . .]_[ be][i.i.d.][with] _[P]_[(] _[W][i][> t]_[)][ =] _[ e]_[−] _[t]_[and] let _Zn_ = _W_ 1 + · · · + _Wn._ 

**==> picture [262 x 16] intentionally omitted <==**

_Proof._ We change variables _v_ = _r_ ( _t_ ), where _vi_ = _ti/tn_ +1 for _i_ ≤ _n_ , _vn_ +1 = _tn_ +1. The inverse function is 

**==> picture [151 x 11] intentionally omitted <==**

which has matrix of partial derivatives _∂si/∂vj_ given by 

**==> picture [157 x 73] intentionally omitted <==**

The determinant of this matrix is _v[n]_[so][if][we][let] _[W]_[=][ (] _[V]_[1] _[, . . . , V][n]_[+][1][)][ =] _n_ +1[,] _r_ ( _Z_ 1 _, . . . , Zn_ +1), the change of variables formula implies _W_ has joint density 

**==> picture [291 x 33] intentionally omitted <==**

To find the joint density of _V_ = ( _V_ 1 _, . . . , Vn_ ), we simplify the preceding formula and integrate out the last coordinate to get 

**==> picture [224 x 27] intentionally omitted <==**

for 0 _< v_ 1 _< v_ 2 · · · _< vn <_ 1, which is the desired joint density. 

**==> picture [8 x 8] intentionally omitted <==**

We turn now to the limit law for _Dn_ . As argued above, it suffices to consider 

**==> picture [282 x 94] intentionally omitted <==**

If we let 

**==> picture [276 x 34] intentionally omitted <==**

_8.7 Empirical Distributions, Brownian Bridge_ 

393 

then 

**==> picture [232 x 28] intentionally omitted <==**

The strong law of large numbers implies _Zn_ +1 _/n_ → 1 a.s., so the first factor will disappear in the limit. To find the limit of the second, we observe that Donsker’s theorem, Theorem 8.6.5, implies _Bn_ (·) ⇒ _B_ (·), a Brownian motion, and computing second moments shows 

**==> picture [166 x 13] intentionally omitted <==**

_ψ_ ( _ω_ ) = max0≤ _t_ ≤1 | _ω_ ( _t_ ) − _tω_ (1)| is a continuous function from _C_ [0 _,_ 1] to **R** , so it follows from Donsker’s theorem that: 

**Theorem 8.7.2.** _Dn_ ⇒ max0≤ _t_ ≤1 | _Bt_ − _tB_ 1| _, where Bt is a Brownian motion starting at 0._ 

**Remark.** Doob (1949) suggested this approach to deriving results of Kolmogorov and Smirnov, which was later justified by Donsker (1952). Our proof follows Breiman (1968). 

To identify the distribution of the limit in Theorem 8.7.2, we will first prove 

**==> picture [288 x 15] intentionally omitted <==**

a process we will denote by _Bt_[0][and call the] **[ Brownian bridge]**[. The event] _[ B]_[1][=][ 0] has probability 0, but it is easy to see what the conditional probability should mean. If 0 = _t_ 0 _< t_ 1 _<_ · · · _< tn < tn_ +1 = 1, _x_ 0 = 0, _xn_ +1 = 0, and _x_ 1 _, . . . , xn_ ∈ **R** , then 

_P_ ( _B_ ( _t_ 1) = _x_ 1 _, . . . , B_ ( _tn_ ) = _xn_ | _B_ (1) = 0) 

**==> picture [236 x 34] intentionally omitted <==**

where _pt_ ( _x, y_ ) = (2 _πt_ )[−][1] _[/]_[2] exp(−( _y_ − _x_ )[2] _/_ 2 _t_ ) _._ 

_Proof of (8.7.3)._ Formula (8.7.4) shows that the f.d.d.’s of _Bt_[0][are][multivariate] normal and have mean 0. Since _Bt_ − _tB_ 1 also has this property, it suffices to show that the covariances are equal. We begin with the easier computation. If _s < t_ , then 

**==> picture [319 x 10] intentionally omitted <==**

For the other process, _P_ ( _Bs_[0][=] _[ x, B] t_[0][=] _[ y]_[) is] 

**==> picture [312 x 46] intentionally omitted <==**

394 

_Brownian Motion_ 

where 

**==> picture [194 x 58] intentionally omitted <==**

Recalling the discussion at the end of Section 3.9 and noticing 

**==> picture [194 x 36] intentionally omitted <==**

(multiply the matrices!) shows (8.7.3) holds. 

■ 

Our final step in investigating the limit distribution of _Dn_ is to compute the distribution of max0≤ _t_ ≤1 | _Bt_[0][|][. To do this, we first prove] 

## **Theorem 8.7.3.** _The density function of Bt on_ { _Ta_ ∧ _Tb > t_ } _is_ 

**==> picture [326 x 52] intentionally omitted <==**

**==> picture [317 x 74] intentionally omitted <==**

Figure 8.5. Picture of the infinite series in (8.7.6). Note that the array of + and − is antisymmetric when seen from _a_ or _b_ . 

_Proof._ We begin by observing that if _A_ ⊂ ( _a, b_ ), 

**==> picture [337 x 30] intentionally omitted <==**

If we let _ρa_ ( _y_ ) = 2 _a_ − _y_ be reflection through _a_ and observe that { _Ta < Tb_ } is _F_ ( _Ta_ ) measurable, then it follows from the proof of (8.4.5) that 

**==> picture [245 x 10] intentionally omitted <==**

where _ρaA_ = { _ρa_ ( _y_ ) : _y_ ∈ _A_ }. To get rid of the _Ta < Tb_ , we observe that 

**==> picture [295 x 10] intentionally omitted <==**

395 

_8.7 Empirical Distributions, Brownian Bridge_ 

Noticing that _Bt_ ∈ _ρaA_ and _Tb < Ta_ imply _Tb < t_ and using the reflection principle again gives 

**==> picture [316 x 30] intentionally omitted <==**

Repeating the last two calculations _n_ more times gives 

**==> picture [341 x 52] intentionally omitted <==**

Each pair of reflections pushes _A_ further away from 0, so letting _n_ →∞ shows 

**==> picture [341 x 31] intentionally omitted <==**

Interchanging the roles of a and _b_ gives 

**==> picture [340 x 32] intentionally omitted <==**

Combining the last two expressions with (8.7.7) and using _ρc_[−][1] = _ρc_ , ( _ρaρb_ )[−][1] = _ρb_[−][1] _[ρ] a_[−][1] gives 

**==> picture [344 x 31] intentionally omitted <==**

To prepare for applications, let _A_ = ( _u, v_ ) where _a < u < v < b_ , notice that _ρbρa_ ( _y_ ) = _y_ + 2( _b_ − _a_ ), and change variables in the second sum to get 

**==> picture [323 x 71] intentionally omitted <==**

Letting _u_ = _y_ − _ϵ_ , _v_ = _y_ + _ϵ_ , dividing both sides by 2 _ϵ_ , and letting _ϵ_ → 0 (leaving it to the reader to check that the dominated convergence theorem applies) gives the desired result. ■ 

396 

_Brownian Motion_ 

Setting _x_ = _y_ = 0, _t_ = 1, and dividing by (2 _π_ )[−][1] _[/]_[2] = _P_ 0( _B_ 1 = 0), we get a result for the Brownian bridge _Bt_[0][:] 

**==> picture [285 x 65] intentionally omitted <==**

Taking _a_ = − _b_ , we have 

**==> picture [275 x 31] intentionally omitted <==**

This formula gives the distribution of the Kolmogorov-Smirnov statistic, which can be used to test if an i.i.d. sequence _X_ 1 _, . . . , Xn_ has distribution _F_ . To do this, we transform the data to _F_ ( _Xn_ ) and look at the maximum discrepancy between the empirical distribution and the uniform. (8.7.10) tells us the distribution of the error when the _Xi_ have distribution _F_ . 

(8.7.9) gives the joint distribution of the maximum and minimum of Brownian bridge. In theory, one can let _a_ →−∞ in this formula to find the distribution of the maximum, but in practice it is easier to start over again. 

**Exercise 8.7.1.** Use Exercise 8.4.6 and the reasoning that led to (8.7.9) to conclude 

**==> picture [145 x 28] intentionally omitted <==**

## **8.8 Laws of the Iterated Logarithm*** 

Our first goal is to show 

## **Theorem 8.8.1. LIL for Brownian motion.** 

**==> picture [163 x 20] intentionally omitted <==**

Here LIL is short for “law of the iterated logarithm,” a name that refers to the log log _t_ in the denominator. Once Theorem 8.8.1 is established, we can use the Skorokhod representation to prove the analogous result for random walks with 

_Proof._ The key to the proof is (8.4.4). 

**==> picture [291 x 27] intentionally omitted <==**

_8.8 Laws of the Iterated Logarithm_ 

397 

To bound the right-hand side, we use Theorem 1.2.3. 

**==> picture [291 x 59] intentionally omitted <==**

where _f_ ( _x_ ) ∼ _g_ ( _x_ ) means _f_ ( _x_ ) _/g_ ( _x_ ) → 1 as _x_ →∞ _._ The last result and Brownian scaling imply that 

**==> picture [206 x 13] intentionally omitted <==**

where _κ_ = (2 _π_ )[−][1] _[/]_[2] is a constant that we will try to ignore below. The last result implies that if _ϵ >_ 0, then 

**==> picture [269 x 34] intentionally omitted <==**

and hence by the Borel-Cantelli lemma that 

**==> picture [152 x 20] intentionally omitted <==**

To replace log _n_ by log log _n_ , we have to look along exponentially growing sequences. Let _tn_ = _α[n]_ , where _α >_ 1 _._ 

**==> picture [316 x 53] intentionally omitted <==**

by (8.8.1) and (8.8.2). If _f_ ( _t_ ) = 2 _α_[2] log log _t_ , then 

**==> picture [194 x 11] intentionally omitted <==**

so exp(− _f_ ( _tn_ ) _/_ 2 _α_ ) ≤ _Cαn_[−] _[α]_ , where _Cα_ is a constant that depends only on _α_ , and hence 

**==> picture [182 x 31] intentionally omitted <==**

Since _t_ → ( _tf_ ( _t_ ))[1] _[/]_[2] is increasing and _α >_ 1 is arbitrary, it follows that 

**==> picture [248 x 13] intentionally omitted <==**

To prove the other half of Theorem 8.8.1, again let _tn_ = _α[n]_ , but this time _α_ will be large, since to get independent events, we look at 

_P_ 0 � _B_ ( _tn_ +1) − _B_ ( _tn_ ) _>_ ( _tn_ +1 _f_ ( _tn_ +1))[1] _[/]_[2][�] = _P_ 0 � _B_ 1 _>_ ( _βf_ ( _tn_ +1))[1] _[/]_[2][�] where _β_ = _tn_ +1 _/_ ( _tn_ +1 − _tn_ ) = _α/_ ( _α_ − 1) _>_ 1. The last quantity is 

**==> picture [166 x 21] intentionally omitted <==**

398 

_Brownian Motion_ 

if _n_ is large by (8.8.3). If _f_ ( _t_ ) = (2 _/β_[2] ) log log _t_ , then log log _tn_ = log _n_ + log log _α_ , so 

**==> picture [132 x 13] intentionally omitted <==**

where _Cα_ is a constant that depends only on _α_ , and hence 

**==> picture [219 x 32] intentionally omitted <==**

Since the events in question are independent, it follows from the second BorelCantelli lemma that 

**==> picture [293 x 13] intentionally omitted <==**

From (8.8.4), we get 

**==> picture [257 x 20] intentionally omitted <==**

Since _tn_ = _tn_ +1 _/α_ and _t_ → log log _t_ is increasing, combining (8.8.5) and (8.8.6) and recalling _β_ = _α/_ ( _α_ − 1) gives 

**==> picture [242 x 25] intentionally omitted <==**

Letting _α_ →∞ now gives the desired lower bound, and the proof of Theorem 8.8.1 is complete. ■ 

**Exercise 8.8.1.** Let _tk_ = exp( _e[k]_ ). Show that 

**==> picture [197 x 21] intentionally omitted <==**

Theorem 8.2.6 implies that _Xt_ = _tB_ (1 _/t_ ) is a Brownian motion. Changing variables and using Theorem 8.8.1, we conclude 

**==> picture [272 x 20] intentionally omitted <==**

To take a closer look at the local behavior of Brownian paths, we note that Blumenthal’s 0-1 law, Theorem 8.2.3, implies _P_ 0( _Bt < h_ ( _t_ ) for all _t_ sufficiently small) ∈{0 _,_ 1}. _h_ is said to belong to the **upper class** if the probability is 1, the **lower class** if it is 0. 

**Theorem 8.8.2. Kolmogorov’s test.** _If h_ ( _t_ ) ↑ _and t_[−][1] _[/]_[2] _h_ ( _t_ ) ↓ _, then h is upper or lower class according as_ 

**==> picture [245 x 28] intentionally omitted <==**

Recalling (8.4.8), we see that the integrand is the probability of hitting _h_ ( _t_ ) at time _t_ . To see what Theorem 8.8.2 says, define lg _k_ ( _t_ ) = log(lg _k_ −1( _t_ )) for _k_ ≥ 2 and 

_8.8 Laws of the Iterated Logarithm_ 

399 

_t > ak_ = exp( _ak_ −1), where lg1( _t_ ) = log( _t_ ) and _a_ 1 = 0. A little calculus shows that when _n_ ≥ 4, 

**==> picture [331 x 38] intentionally omitted <==**

is upper or lower class according as _ϵ >_ 0 or _ϵ_ ≤ 0 _._ 

Approximating _h_ from above by piecewise constant functions, it is easy to show that if the integral in Theorem 8.8.2 converges, _h_ ( _t_ ) is an upper class function. The proof of the other direction is much more difficult; see Motoo (1959) or Section 4.12 of Itˆo and McKean (1965). 

Turning to random walk, we will prove a result due to Hartman and Wintner (1941): 

**==> picture [325 x 14] intentionally omitted <==**

**==> picture [140 x 20] intentionally omitted <==**

_Proof._ By Theorem 8.6.2, we can write _Sn_ = _B_ ( _Tn_ ) with _Tn/n_ → 1 a.s. As in the proof of Donsker’s theorem, this is all we will use in the argument below. Theorem 8.8.3 will follow from Theorem 8.8.1 once we show 

**==> picture [261 x 14] intentionally omitted <==**

To do this, we begin by observing that if _ϵ >_ 0 and _t_ ≥ _to_ ( _ω_ ) 

**==> picture [239 x 12] intentionally omitted <==**

To estimate _S_ [ _t_ ] − _Bt_ , we let _M_ ( _t_ ) = sup{| _B_ ( _s_ ) − _B_ ( _t_ )| : _t/_ (1 + _ϵ_ ) ≤ _s_ ≤ _t_ (1 + _ϵ_ )}. To control the last quantity, we let _tk_ = (1 + _ϵ_ ) _[k]_ and notice that if _tk_ ≤ _t_ ≤ _tk_ +1, 

**==> picture [221 x 30] intentionally omitted <==**

**==> picture [308 x 13] intentionally omitted <==**

**==> picture [240 x 80] intentionally omitted <==**

by a now-familiar application of (8.8.1) and (8.8.2). Summing over _k_ and using (b) gives 

**==> picture [188 x 20] intentionally omitted <==**

400 

_Brownian Motion_ 

If we recall _δ_ = (1 + _ϵ_ )[3] − 1 and let _ϵ_ ↓ 0, (a) follows and the proof is complete. ■ 

**Exercise 8.8.2.** Show that if _E_ | _Xi_ | _[α]_ = ∞ for some _α <_ 2, then 

**==> picture [129 x 20] intentionally omitted <==**

so the law of the iterated logarithm fails. 

Strassen (1965) has shown an exact converse. If Theorem 8.8.3 holds then _EXi_ = 0 and _EXi_[2][=][ 1] _[.]_[ Another one of his contributions to this subject is] 

**Theorem 8.8.4. Strassen’s (1964) invariance principle.** _Let X_ 1 _, X_ 2 _, . . . be i.i.d. with EXi_ = 0 _and EXi_[2][=][ 1] _[,][let][S][n]_[=] _[ X]_[1][ + · · · +] _[ X][n][,][and][let][S]_[(] _[n]_[·][)] _[be][the] usual linear interpolation. The limit set (i.e., the collection of limits of convergent subsequences) of_ 

**==> picture [189 x 13] intentionally omitted <==**

_x_ 1 _is K_ = { _f_ : _f_ ( _x_ ) = �0 _[g]_[(] _[y]_[)] _[ dy][with]_ �0 _[g]_[(] _[y]_[)][2] _[ dy]_[≤][1][}] _[.]_ 

1 Jensen’s inequality implies _f_ (1)[2] ≤ �0 _[g]_[(] _[y]_[)][2] _[ dy]_[≤][1 with equality if and only if] _f_ ( _t_ ) = _t_ , so Theorem 8.8.4 contains Theorem 8.8.3 as a special case and provides some information about how the large value of _Sn_ came about. 

**Exercise 8.8.3.** Give a direct proof that, under the hypotheses of Theorem 8.8.4, the limit set of { _Sn/_ (2 _n_ log log _n_ )[1] _[/]_[2] } is [−1 _,_ 1]. 

## **Appendix A** 

## Measure Theory Details 

This Appendix proves the results from measure theory that were stated but not proved in the text. 

## **A.1 Carath´eodory’s Extension Theorem** 

This section is devoted to the proof of: 

**Theorem A.1.1.** _Let S be a semialgebra, and let µ defined on S have µ_ (∅) = 0 _. Suppose (i) if S_ ∈ _S is a finite disjoint union of sets Si_ ∈ _S, then µ_ ( _S_ ) =[�] _i[µ]_[(] _[S][i]_[)] _[,] and (ii) if Si, S_ ∈ _S with S_ = + _i_ ≥1 _Si, then µ_ ( _S_ ) ≤[�] _i[µ]_[(] _[S][i]_[)] _[. Then][ µ][ has a unique] extension µ_ ¯ _that is a measure on S_[¯] _the algebra generated by S. If the extension is σ -finite, then there is a unique extension ν that is a measure on σ_ ( _S_ ) _._ 

_Proof._ Lemma 1.1.3 shows that _S_[¯] is the collection of finite disjoint unions of sets in _S_ . We define _µ_ ¯ on _S_[¯] by _µ_ ¯ ( _A_ ) =[�] _i[µ]_[(] _[S][i]_[)][whenever] _[ A]_[ = +] _[i][S][i]_[.][To][check] that _µ_ ¯ is well defined, suppose that _A_ = + _j Tj_ and observe _Si_ = + _j_ ( _Si_ ∩ _Tj_ ) and _Tj_ = + _i_ ( _Si_ ∩ _Tj_ ), so (i) implies 

**==> picture [269 x 26] intentionally omitted <==**

In Section 1.1 we proved: 

**Lemma A.1.2.** _Suppose only that (i) holds. (a) If A, Bi_ ∈ _S_[¯] _with A_ = + _[n] i_ =1 _[B][i][then][µ]_[¯][(] _[A]_[)][ =][ �] _i[µ]_[¯][(] _[B][i]_[)] _[.] (b) If A, Bi_ ∈ _S_[¯] _with A_ ⊂∪ _[n] i_ =1 _[B][i][then][µ]_[¯][(] _[A]_[)][ ≤][�] _i[µ]_[¯][(] _[B][i]_[)] _[.]_ 

To extend the additivity property to _A_ ∈ _S_[¯] that are countable disjoint unions _A_ = + _i_ ≥1 _Bi_ , where _Bi_ ∈ _S_[¯] , we observe that each _Bi_ = + _j Si,j_ with _Si,j_ ∈ _S_ and � _i_ ≥1 _[µ]_[¯][(] _[B][i]_[)][ =][ �] _i_ ≥1 _,j[µ]_[(] _[S][i,j]_[), so replacing the] _[ B][i]_[’s by] _[ S][i,j]_[’s, we can without loss] 

401 

_Appendix A: Measure Theory Details_ 

402 

of generality suppose that the _Bi_ ∈ _S_ . Now _A_ ∈ _S_[¯] implies _A_ = + _j Tj_ (a finite disjoint union) and _Tj_ = + _i_ ≥1 _Tj_ ∩ _Bi_ , so (ii) implies 

**==> picture [107 x 26] intentionally omitted <==**

Summing over _j_ and observing that nonnegative numbers can be summed in any order, 

**==> picture [236 x 26] intentionally omitted <==**

the last equality following from (i). To prove the opposite inequality, let _An_ = _B_ 1 + · · · + _Bn_ , and _Cn_ = _A_ ∩ _A[c] n_[.] _[ C][n]_[∈] _[S]_[¯][, since] _[S]_[¯][ is an algebra, so finite additivity] of _µ_ ¯ implies 

**==> picture [279 x 11] intentionally omitted <==**

and letting _n_ →∞, _µ_ ¯ ( _A_ ) ≥[�] _i_ ≥1 _[µ]_[¯][(] _[B][i]_[)] _[.]_ 

Having defined a measure on the algebra _S_[¯] , we now complete the proof by establishing 

**Theorem A.1.3. Carath´eodory’s Extension Theorem.** _Let µ be a σ -finite measure on an algebra A. Then µ has a unique extension to σ_ ( _A_ ) = _the smallest σ -algebra containing A._ 

**Uniqueness.** We will prove that the extension is unique before tackling the more difficult problem of proving its existence. The key to our uniqueness proof is Dynkin’s _π_ − _λ_ theorem, a result that we will use many times in the book. As usual, we need a few definitions before we can state the result. _P_ is said to be a _π_ **-system** if it is closed under intersection, that is, if _A, B_ ∈ _P_ then _A_ ∩ _B_ ∈ _P_ . For example, the collection of rectangles ( _a_ 1 _, b_ 1] × · · · × ( _ad, bd_ ] is a _π_ -system. _L_ is said to be a _λ_ **-system** if it satisfies: (i) _�_ ∈ _L_ . (ii) If _A, B_ ∈ _L_ and _A_ ⊂ _B_ , then _B_ − _A_ ∈ _L_ . (iii) If _An_ ∈ _L_ and _An_ ↑ _A_ , then _A_ ∈ _L_ . The reader will see in a moment that the next result is just what we need to prove uniqueness of the extension. 

**Theorem A.1.4.** _π_ − _λ_ **Theorem** _. If P is a π-system and L is a λ-system that contains P, then σ_ ( _P_ ) ⊂ _L._ 

## _Proof._ We will show that 

**==> picture [318 x 11] intentionally omitted <==**

The desired result follows from (a). To see this, note that since _σ_ ( _P_ ) is the smallest _σ_ -field and _ℓ_ ( _P_ ) is the smallest _λ_ -system containing _P_ , we have 

**==> picture [82 x 11] intentionally omitted <==**

_Appendix A: Measure Theory Details_ 

403 

To prove (a) we begin by noting that a _λ_ -system that is closed under intersection is a _σ_ 

**==> picture [141 x 9] intentionally omitted <==**

**==> picture [127 x 32] intentionally omitted <==**

Thus, it is enough to show 

- (b) _ℓ_ ( _P_ ) is closed under intersection. 

To prove (b), we let _GA_ = { _B_ : _A_ ∩ _B_ ∈ _ℓ_ ( _P_ )} and prove 

- (c) if _A_ ∈ _ℓ_ ( _P_ ), then _GA_ is a _λ_ -system. 

To check this, we note: 

- (i) _�_ ∈ _GA_ since _A_ ∈ _ℓ_ ( _P_ ). 

- (ii) if _B, C_ ∈ _GA_ and _B_ ⊃ _C_ , then _A_ ∩ ( _B_ − _C_ ) = ( _A_ ∩ _B_ ) − ( _A_ ∩ _C_ ) ∈ _ℓ_ ( _P_ ) since _A_ ∩ _B, A_ ∩ _C_ ∈ _ℓ_ ( _P_ ) and _ℓ_ ( _P_ ) is a _λ_ -system. 

- (iii) if _Bn_ ∈ _GA_ and _Bn_ ↑ _B_ , then _A_ ∩ _Bn_ ↑ _A_ ∩ _B_ ∈ _ℓ_ ( _P_ ) since _A_ ∩ _Bn_ ∈ _ℓ_ ( _P_ ) and _ℓ_ ( _P_ ) is a _λ_ -system. 

To get from (c) to (b), we note that since _P_ is a _π_ -system, 

**==> picture [234 x 11] intentionally omitted <==**

that is, if _A_ ∈ _P_ and _B_ ∈ _ℓ_ ( _P_ ), then _A_ ∩ _B_ ∈ _ℓ_ ( _P_ ). Interchanging _A_ and _B_ in the last sentence: if _A_ ∈ _ℓ_ ( _P_ ) and _B_ ∈ _P_ then _A_ ∩ _B_ ∈ _ℓ_ ( _P_ ) but this implies 

**==> picture [247 x 11] intentionally omitted <==**

This conclusion implies that if _A, B_ ∈ _ℓ_ ( _P_ ), then _A_ ∩ _B_ ∈ _ℓ_ ( _P_ ), which proves (b) and completes the proof. ■ 

To prove that the extension in Theorem A.1.3 is unique, we will show: 

**Theorem A.1.5.** _Let P be a π-system. If ν_ 1 _and ν_ 2 _are measures (on σ -fields F_ 1 _and F_ 2 _) that agree on P and there is a sequence An_ ∈ _P with An_ ↑ _� and νi_ ( _An_ ) _<_ ∞ _, then ν_ 1 _and ν_ 2 _agree on σ_ ( _P_ ) _._ 

_Proof._ Let _A_ ∈ _P_ have _ν_ 1( _A_ ) = _ν_ 2( _A_ ) _<_ ∞. Let 

**==> picture [190 x 10] intentionally omitted <==**

We will now show that _L_ is a _λ_ -system. Since _A_ ∈ _P_ , _ν_ 1( _A_ ) = _ν_ 2( _A_ ) and _�_ ∈ _L_ . If _B, C_ ∈ _L_ with _C_ ⊂ _B_ , then 

**==> picture [282 x 30] intentionally omitted <==**

_Appendix A: Measure Theory Details_ 

404 

Here we use the fact that _νi_ ( _A_ ) _<_ ∞ to justify the subtraction. Finally, if _Bn_ ∈ _L_ and _Bn_ ↑ _B_ , then part (iii) of Theorem 1.1.1 implies 

**==> picture [278 x 15] intentionally omitted <==**

Since _P_ is closed under intersection by assumption, the _π_ − _λ_ theorem implies _L_ ⊃ _σ_ ( _P_ ), that is, if _A_ ∈ _P_ with _ν_ 1( _A_ ) = _ν_ 2( _A_ ) _<_ ∞ and _B_ ∈ _σ_ ( _P_ ), then _ν_ 1( _A_ ∩ _B_ ) = _ν_ 2( _A_ ∩ _B_ ). Letting _An_ ∈ _P_ with _An_ ↑ _�_ , _ν_ 1( _An_ ) = _ν_ 2( _An_ ) _<_ ∞, and using the last result and part (iii) of Theorem 1.1.1, we have the desired conclusion. ■ 

**Exercise A.1.1.** Give an example of two probability measures _µ_ ̸= _ν_ on _F_ = all subsets of {1 _,_ 2 _,_ 3 _,_ 4} that agree on a collection of sets _C_ with _σ_ ( _C_ ) = _F_ , that is, the smallest _σ_ -algebra containing _C_ is _F_ . 

**Existence.** Our next step is to show that a measure (not necessarily _σ_ -finite) defined on an algebra _A_ has an extension to the _σ_ -algebra generated by _A_ . If _E_ ⊂ _�_ , we let _µ_[∗] ( _E_ ) = inf[�] _i[µ]_[(] _[A][i]_[) where the infimum is taken over all sequences from] _[ A]_ so that _E_ ⊂∪ _iAi_ . Intuitively, if _ν_ is a measure that agrees with _µ_ on _A_ , then it follows from part (ii) of Theorem 1.1.1 that 

**==> picture [186 x 24] intentionally omitted <==**

so _µ_[∗] ( _E_ ) is an upper bound on the measure of _E_ . Intuitively, the measurable sets are the ones for which the upper bound is tight. Formally, we say that _E_ is **measurable** if 

**==> picture [320 x 11] intentionally omitted <==**

The last definition is not very intuitive, but we will see in the proofs below that it works very well. 

It is immediate from the definition that _µ_[∗] has the following properties: 

- (i) **Monotonicity** . If _E_ ⊂ _F_ then _µ_[∗] ( _E_ ) ≤ _µ_[∗] ( _F_ ) _._ 

**==> picture [343 x 13] intentionally omitted <==**

Any set function with _µ_[∗] (∅) = 0 that satisfies (i) and (ii) is called an **outer measure** . Using (ii) with _F_ 1 = _F_ ∩ _E_ and _F_ 2 = _F_ ∩ _E[c]_ (and _Fi_ = ∅ otherwise), we see that to prove a set is measurable, it is enough to show 

**==> picture [258 x 11] intentionally omitted <==**

We begin by showing that our new definition extends the old one. 

**Lemma A.1.6.** _If A_ ∈ _A, then µ_[∗] ( _A_ ) = _µ_ ( _A_ ) _and A is measurable._ 

405 

_Appendix A: Measure Theory Details_ 

_Proof._ Part (ii) of Theorem 1.1.1 implies that if _A_ ⊂∪ _iAi_ , then 

**==> picture [82 x 25] intentionally omitted <==**

so _µ_ ( _A_ ) ≤ _µ_[∗] ( _A_ ). Of course, we can always take _A_ 1 = _A_ and the other _Ai_ = ∅ so _µ_[∗] ( _A_ ) ≤ _µ_ ( _A_ ). 

To prove that any _A_ ∈ _A_ is measurable, we begin by noting that the inequality is (A.1.2) trivial when _µ_[∗] ( _F_ ) = ∞, so we can without loss of generality assume _µ_[∗] ( _F_ ) _<_ ∞. To prove that (A.1.2) holds when _E_ = _A_ , we observe that since _µ_[∗] ( _F_ ) _<_ ∞ there is a sequence _Bi_ ∈ _A_ so that ∪ _iBi_ ⊃ _F_ and 

**==> picture [104 x 25] intentionally omitted <==**

Since _µ_ is additive on _A_ , and _µ_ = _µ_[∗] on _A_ , we have 

**==> picture [160 x 11] intentionally omitted <==**

Summing over _i_ and using the subadditivity of _µ_[∗] gives 

**==> picture [342 x 25] intentionally omitted <==**

which proves the desired result since _ϵ_ is arbitrary. ■ 

**Lemma A.1.7.** _The class A_[∗] _of measurable sets is a σ -field, and the restriction of µ_[∗] _to A_[∗] _is a measure._ 

**Remark.** This result is true for any outer measure. 

_Proof._ It is clear from the definition that 

(a) If _E_ is measurable, then _E[c]_ is. 

Our first nontrivial task is to prove 

(b) If _E_ 1 and _E_ 2 are measurable, then _E_ 1 ∪ _E_ 2 and _E_ 1 ∩ _E_ 2 are. 

_Proof of (b)._ To prove the first conclusion, let _G_ be any subset of _�_ . Using subadditivity, the measurability of _E_ 2 (let _F_ = _G_ ∩ _E_ 1 _[c]_[in (][A.1.1][), and the measurability] of _E_ 1, we get 

**==> picture [184 x 12] intentionally omitted <==**

**==> picture [247 x 32] intentionally omitted <==**

To prove that _E_ 1 ∩ _E_ 2 is measurable, we observe _E_ 1 ∩ _E_ 2 = ( _E_ 1 _[c]_[∪] _[E]_ 2 _[c]_[)] _[c]_[and] use (a). ■ 

406 

_Appendix A: Measure Theory Details_ 

(c) Let _G_ ⊂ _�_ and _E_ 1 _, . . . , En_ be disjoint measurable sets. Then 

**==> picture [160 x 31] intentionally omitted <==**

_Proof of (c)._ Let _Fm_ = ∪ _i_ ≤ _mEi_ . _En_ is measurable, _Fn_ ⊃ _En_ , and _Fn_ −1 ∩ _En_ = ∅, so 

**==> picture [235 x 31] intentionally omitted <==**

The desired result follows from this by induction. 

**==> picture [8 x 8] intentionally omitted <==**

**==> picture [289 x 12] intentionally omitted <==**

_Proof of (d)._ Let _Ei_[′][=] _[ E][i]_[∩][(][∩] _[j<i][E] j[c]_[).][(a)][and][(b)][imply] _[E] i_[′][is][measurable,][so] we can suppose without loss of generality that the _Ei_ are pairwise disjoint. Let _Fn_ = _E_ 1 ∪· · · ∪ _En_ . _Fn_ is measurable by (b), so using monotonicity and (c) we have 

**==> picture [295 x 12] intentionally omitted <==**

**==> picture [147 x 32] intentionally omitted <==**

Letting _n_ →∞ and using subadditivity 

**==> picture [308 x 32] intentionally omitted <==**

which is (A.1.2). 

**==> picture [8 x 8] intentionally omitted <==**

The last step in the proof of Theorem A.1.7 is 

(e) If _E_ = ∪ _iEi_ where _E_ 1 _, E_ 2 _, . . ._ are disjoint and measurable, then 

**==> picture [91 x 32] intentionally omitted <==**

_Proof of (e)._ Let _Fn_ = _E_ 1 ∪· · · ∪ _En_ . By monotonicity and (c) 

**==> picture [137 x 32] intentionally omitted <==**

Letting _n_ →∞ now and using subadditivity gives the desired conclusion. 

■ 

_Appendix A: Measure Theory Details_ 

407 

## **A.2 Which Sets Are Measurable?** 

The proof of Theorem A.1.3 given in the last section defines an extension to _A_[∗] ⊃ _σ_ ( _A_ ). Our next goal is to describe the relationship between these two _σ_ -algebras. Let _Aσ_ denote the collection of countable unions of sets in _A_ , and let _Aσδ_ denote the collection of countable intersections of sets in _Aσ_ . Our first goal is to show that every measurable set is almost a set in _Aσδ_ . 

Define the symetric difference by _A�B_ = ( _A_ − _B_ ) ∪ ( _B_ − _A_ ). 

**Lemma A.2.1.** _Let E be any set with µ_[∗] ( _E_ ) _<_ ∞ _._ 

_(i) For any ϵ >_ 0 _, there is an A_ ∈ _Aσ with A_ ⊃ _E and µ_[∗] ( _A_ ) ≤ _µ_[∗] ( _E_ ) + _ϵ. (ii) For any ϵ >_ 0 _, there is a B_ ∈ _A with µ_ ( _B�E_ ) ≤ 2 _ϵ, where_ 

_(ii) There is a C_ ∈ _Aσδ with C_ ⊃ _E and µ_[∗] ( _C_ ) = _µ_[∗] ( _E_ ) _._ 

_Proof._ By the definition of _µ_[∗] , there is a sequence _Ai_ so that _A_ ≡∪ _iAi_ ⊃ _E_ and � _i[µ]_[(] _[A][i]_[)][ ≤] _[µ]_[∗][(] _[E]_[)][ +] _[ ϵ]_[.][The][definition][of] _[µ]_[∗][implies] _[µ]_[∗][(] _[A]_[)][ ≤][�] _i[µ]_[(] _[A][i]_[),][estab-] lishing (i). 

For (ii) we note that there is a finite union _B_ = ∪ _i_ = 1 _[n] Ai_ so that _µ_ ( _A_ − _B_ ) ≤ _ϵ_ , and hence _µ_ ( _E_ − _B_ ) ≤ _ϵ_ . Since _µ_ ( _B_ − _E_ ) ≤ _µ_ ( _A_ − _E_ ) ≤ _ϵ_ the desired result follows. 

For (iii), let _An_ ∈ _Aσ_ with _An_ ⊃ _E_ and _µ_[∗] ( _An_ ) ≤ _µ_[∗] ( _E_ ) + 1 _/n_ , and let _C_ = ∩ _nAn_ . Clearly, _C_ ∈ _Aσδ_ , _B_ ⊃ _E_ , and hence by monotonicity, _µ_[∗] ( _C_ ) ≥ _µ_[∗] ( _E_ ). To prove the other inequality, notice that _B_ ⊂ _An_ and hence _µ_[∗] ( _C_ ) ≤ _µ_[∗] ( _An_ ) ≤ _µ_[∗] ( _E_ ) + 1 _/n_ for any _n._ ■ 

**Theorem A.2.2.** _Suppose µ is σ -finite on A. B_ ∈ _A_[∗] _if and only if there is an A_ ∈ _Aσδ and a set N with µ_[∗] ( _N_ ) = 0 _so that B_ = _A_ − _N_ (= _A_ ∩ _N[c]_ ) _._ 

_Proof._ It follows from Lemma A.1.6 and A.1.7 if _A_ ∈ _Aσδ_ then _A_ ∈ _A_[∗] . A.1.2 in Section A.1 and monotonicity imply sets with _µ_[∗] ( _N_ ) = 0 are measurable, so using Lemma A.1.7 again it follows that _A_ ∩ _N[c]_ ∈ _A_[∗] . To prove the other direction, let _�i_ be a disjoint collection of sets with _µ_ ( _�i_ ) _<_ ∞ and _�_ = ∪ _i�i_ . Let _Bi_ = _B_ ∩ _�i_ and use Lemma A.2.1 to find _A[n] i_[∈] _[A][σ]_[so][that] _[A][n] i_[⊃] _[B][i]_[and] _[µ]_[(] _[A][n] i_[)][ ≤] _[µ]_[∗][(] _[E][i]_[)][ +] 1 _/n_ 2 _[i]_ . Let _An_ = ∪ _iA[n] i_[.] _[ B]_[⊂] _[A][n]_[ and] 

**==> picture [110 x 32] intentionally omitted <==**

so, by subadditivity, 

**==> picture [174 x 31] intentionally omitted <==**

Since _An_ ∈ _Aσ_ , the set _A_ = ∩ _nAn_ ∈ _Aσδ_ . Clearly, _A_ ⊃ _B_ . Since _N_ ≡ _A_ − _B_ ⊂ _An_ − _B_ for all _n_ , monotonicity implies _µ_[∗] ( _N_ ) = 0, and the proof of is complete. ■ 

_Appendix A: Measure Theory Details_ 

408 

A measure space ( _�, F, µ_ ) is said to be **complete** if _F_ contains all subsets of sets of measure 0. In the proof of Theorem A.2.2, we showed that ( _�, A_[∗] _, µ_[∗] ) is complete. Our next result shows that ( _�, A_[∗] _, µ_[∗] ) is the completion of ( _�, σ_ ( _A_ ) _, µ_ ) _._ 

**Theorem A.2.3.** _If_ ( _�, F, µ_ ) _is a measure space, then there is a complete measure space_ ( _�, F_[¯] _, µ_ ¯ ) _, called the_ **completion** _of_ ( _�, F, µ_ ) _, so that (i) E_ ∈ _F_[¯] _if and only if E_ = _A_ ∪ _B, where A_ ∈ _F and B_ ⊂ _N_ ∈ _F with µ_ ( _N_ ) = 0 _, and (ii) µ_ ¯ _agrees with µ on F._ 

_Proof._ The first step is to check that _F_[¯] is a _σ_ -algebra. If _Ei_ = _Ai_ ∪ _Bi_ where _Ai_ ∈ _F_ and _Bi_ ⊂ _Ni_ where _µ_ ( _Ni_ ) = 0, then ∪ _iAi_ ∈ _F_ , and subadditivity implies _µ_ (∪ _iNi_ ) ≤[�] _i[µ]_[(] _[N][i]_[)][ =][ 0, so][ ∪] _[i][E][i]_[∈] _[F]_[¯][. As for complements, if] _[ E]_[=] _[ A]_[ ∪] _[B]_[and] _B_ ⊂ _N_ , then _B[c]_ ⊃ _N[c]_ , so 

**==> picture [202 x 11] intentionally omitted <==**

_A[c]_ ∩ _N[c]_ is in _F_ and _A[c]_ ∩ _B[c]_ ∩ _N_ ⊂ _N_ , so _E[c]_ ∈ _F_[¯] _._ 

We define _µ_ ¯ in the obvious way: If _E_ = _A_ ∪ _B_ where _A_ ∈ _F_ and _B_ ⊂ _N_ where _µ_ ( _N_ ) = 0, then we let _µ_ ¯ ( _E_ ) = _µ_ ( _A_ ). The first thing to show is that _µ_ ¯ is well defined, that is, if _E_ = _Ai_ ∪ _Bi_ , _i_ = 1 _,_ 2, are two decompositions, then _µ_ ( _A_ 1) = _µ_ ( _A_ 2). Let _A_ 0 = _A_ 1 ∩ _A_ 2 and _B_ 0 = _B_ 1 ∪ _B_ 2. _E_ = _A_ 0 ∪ _B_ 0 is a third decomposition with _A_ 0 ∈ _F_ and _B_ 0 ⊂ _N_ 1 ∪ _N_ 2, and has the pleasant property that if _i_ = 1 or 2, 

**==> picture [217 x 10] intentionally omitted <==**

The last detail is to check that _µ_ ¯ is measure, but that is easy. If _Ei_ = _Ai_ ∪ _Bi_ are disjoint, then ∪ _iEi_ can be decomposed as ∪ _iAi_ ∪ (∪ _iBi_ ), and the _Ai_ ⊂ _Ei_ are disjoint, so 

**==> picture [282 x 24] intentionally omitted <==**

Theorem 1.1.6 allows us to construct Lebesgue measure _λ_ on ( **R** _[d] , R[d]_ ). Using Theorem A.2.3, we can extend _λ_ to be a measure on ( **R** _, R_[¯] _[d]_ ), where _R_[¯] _[d]_ is the completion of _R[d]_ . Having done this, it is natural (if somewhat optimistic) to ask: Are there any sets that are not in _R_[¯] _[d]_ ? The answer is “Yes,” and we will now give an example of a nonmeasurable _B_ in **R** _._ 

## _A nonmeasurable subset of [0,1)_ 

The key to our construction is the observation that _λ_ is translation invariant: that is, if _A_ ∈ _R_[¯] and _x_ + _A_ = { _x_ + _y_ : _y_ ∈ _A_ }, then _x_ + _A_ ∈ _R_[¯] and _λ_ ( _A_ ) = _λ_ ( _x_ + _A_ ). We say that _x, y_ ∈ [0 _,_ 1) are equivalent and write _x_ ∼ _y_ if _x_ − _y_ is a rational number. By the axiom of choice, there is a set _B_ that contains exactly one element from each equivalence class. _B_ is our nonmeasurable set, that is, 

## **Theorem A.2.4.** _B_ ∈ _/ R_[¯] _._ 

_Appendix A: Measure Theory Details_ 

409 

_Proof._ The key is the following: 

**Lemma A.2.5.** _If E_ ⊂ [0 _,_ 1) _is in R_[¯] _, x_ ∈ (0 _,_ 1) _, and x_ +[′] _E_ = {( _x_ + _y_ ) _mod 1 : y_ ∈ _E_ } _, then λ_ ( _E_ ) = _λ_ ( _x_ +[′] _E_ ) _._ 

_Proof._ Let _A_ = _E_ ∩ [0 _,_ 1 − _x_ ) and _B_ = _E_ ∩ [1 − _x,_ 1). Let _A_[′] = _x_ + _A_ = { _x_ + _y_ : _y_ ∈ _A_ } and _B_[′] = _x_ − 1 + _B_ . _A, B_ ∈ _R_[¯] , so by translation invariance _A_[′] _, B_[′] ∈ _R_[¯] and _λ_ ( _A_ ) = _λ_ ( _A_[′] ), _λ_ ( _B_ ) = _λ_ ( _B_[′] ). Since _A_[′] ⊂ [ _x,_ 1) and _B_[′] ⊂ [0 _, x_ ) are disjoint, 

**==> picture [294 x 12] intentionally omitted <==**

From Lemma A.2.5, it follows easily that _B_ is not measurable; if it were, then _q_ +[′] _B_ , _q_ ∈ **Q** ∩ [0 _,_ 1) would be a countable disjoint collection of measurable subsets of [0,1), all with the same measure _α_ and having 

**==> picture [124 x 13] intentionally omitted <==**

If _α >_ 0, then _λ_ ([0 _,_ 1)) = ∞, and if _α_ = 0, then _λ_ ([0 _,_ 1)) = 0. Neither conclusion is compatible with the fact that _λ_ ([0 _,_ 1)) = 1, so _B_ ∈ _/ R_[¯] _._ ■ 

**Exercise A.2.1.** Let _B_ be the nonmeasurable set constructed in Theorem A.2.4. (i) Let _Bq_ = _q_ +[′] _B_ and show that if _Dq_ ⊂ _Bq_ is measurable, then _λ_ ( _Dq_ ) = 0. (ii) Use (i) to conclude that if _A_ ⊂ **R** has _λ_ ( _A_ ) _>_ 0, there is a nonmeasurable _S_ ⊂ _A._ 

Letting _B_[′] = _B_ × [0 _,_ 1] _[d]_[−][1] where _B_ is our nonmeasurable subset of (0,1), we get a nonmeasurable set in _d >_ 1. In _d_ = 3, there is a much more interesting example, but we need the reader to do some preliminary work. In Euclidean geometry, two subsets of **R** _[d]_ are said to be **congruent** if one set can be mapped onto the other by translations and rotations. 

**Claim.** Two congruent measurable sets must have the same Lebesgue measure. 

**Exercise A.2.2.** Prove the claim in _d_ = 2 by showing (i) if _B_ is a rotation of a rectangle _A_ then _λ_[∗] ( _B_ ) = _λ_ ( _A_ ). (ii) If _C_ is congruent to _D_ then _λ_[∗] ( _C_ ) = _λ_[∗] ( _D_ ). 

## _Banach-Tarski theorem_ 

Banach and Tarski (1924) used the axiom of choice to show that it is possible to partition the sphere { _x_ : | _x_ | ≤ 1} in **R**[3] into a finite number of sets _A_ 1 _, . . . , An_ and find congruent sets _B_ 1 _, . . . , Bn_ whose union is two disjoint spheres of radius 1! Since congruent sets have the same Lebesgue measure, at least one of the sets _Ai_ must be nonmeasurable. The construction relies on the fact that the group generated by rotations in **R**[3] is not Abelian. Lindenbaum (1926) showed that this cannot be done with any bounded set in **R**[2] . For a popular account of the Banach-Tarski theorem, see French (1988). 

_Appendix A: Measure Theory Details_ 

410 

## _Solovay’s theorem_ 

The axiom of choice played an important role in the last two constructions of nonmeasurable sets. Solovay (1970) proved that its use is unavoidable. In his own words, “We show that the existence of a non-Lebesgue measurable set cannot be proved in Zermelo-Frankel set theory if the use of the axiom of choice is disallowed.” This should convince the reader that all subsets of **R** _[d]_ that arise “in practice” are in _R_[¯] _[d] ._ 

## **A.3 Kolmogorov’s Extension Theorem** 

To construct some of the basic objects of study in probability theory, we will need an existence theorem for measures on infinite product spaces. Let **N** = {1 _,_ 2 _, . . ._ } and 

**==> picture [132 x 12] intentionally omitted <==**

We equip **R[N]** with the product _σ_ -algebra _R_ **[N]** , which is generated by the **finite dimensional rectangles** = sets of the form { _ω_ : _ωi_ ∈ ( _ai, bi_ ] for _i_ = 1 _, . . . , n_ }, where −∞≤ _ai < bi_ ≤∞. 

**Theorem A.3.1. Kolmogorov’s extension theorem.** _Suppose we are given probability measures µn on_ ( **R** _[n] , R[n]_ ) _that are consistent, that is,_ 

**==> picture [296 x 11] intentionally omitted <==**

_Then there is a unique probability measure P on_ ( **R[N]** _, R_ **[N]** ) _with_ 

(∗) _P_ ( _ω_ : _ωi_ ∈ ( _ai, bi_ ] _,_ 1 ≤ _i_ ≤ _n_ ) = _µn_ (( _a_ 1 _, b_ 1] × · · · × ( _an, bn_ ]) 

An important example of a consistent sequence of measures is 

**Example A.3.1.** Let _F_ 1 _, F_ 2 _, . . ._ be distribution functions, and let _µn_ be the measure on **R** _[n]_ with 

**==> picture [244 x 32] intentionally omitted <==**

In this case, if we let _Xn_ ( _ω_ ) = _ωn_ , then the _Xn_ are independent and _Xn_ has distribution _Fn_ . 

_Proof of Theorem A.3.1._ Let _S_ be the sets of the form { _ω_ : _ωi_ ∈ ( _ai, bi_ ] _,_ 1 ≤ _i_ ≤ _n_ }, and use (∗) to define _P_ on _S_ . _S_ is a semialgebra, so by Theorem A.1.1 it is enough to show that if _A_ ∈ _S_ is a disjoint union of _Ai_ ∈ _S_ , then _P_ ( _A_ ) ≤[�] _i[P]_[(] _[A][i]_[). If the] union is finite, then all the _Ai_ are determined by the values of a finite number of coordinates and the conclusion follows from the proof of Theorem 1.1.6. 

_Appendix A: Measure Theory Details_ 

411 

Suppose now that the union is infinite. Let _A_ = { finite disjoint unions of sets in _S_ } be the algebra generated by _S_ . Since _A_ is an algebra (by Lemma 1.1.3), 

**==> picture [80 x 12] intentionally omitted <==**

is a finite disjoint union of rectangles, and by the result for finite unions, 

**==> picture [126 x 31] intentionally omitted <==**

**Lemma A.3.2.** _If Bn_ ∈ _A and Bn_ ↓∅ _then P_ ( _Bn_ ) ↓ 0 _._ 

_Proof._ Suppose _P_ ( _Bn_ ) ↓ _δ >_ 0. By repeating sets in the sequence, we can suppose 

_Bn_ = ∪ _[K] k_ = _[n]_ 1[{] _[ω]_[ :] _[ ω][i]_[∈][(] _[a] i[k][, b] i[k]_[]] _[,]_[ 1][ ≤] _[i]_[≤] _[n]_[}] where −∞≤ _ai[k][< b] i[k]_[≤∞] The strategy of the proof is to approximate the _Bn_ from within by compact rectangles with almost the same probability and then use a diagonal argument to show that ∩ _nBn_ ̸= ∅. There is a set _Cn_ ⊂ _Bn_ of the form 

_Cn_ = ∪ _[K] k_ = _[n]_ 1[{] _[ω]_[ :] _[ ω][i]_[∈][[¯] _[a] i[k][,][b]_[¯] _i[k]_[]] _[,]_[ 1][ ≤] _[i]_[≤] _[n]_[}] with −∞ _< a_ ¯ _k[i][<][b]_[¯] _k[i][<]_[ ∞] that has _P_ ( _Bn_ − _Cn_ ) ≤ _δ/_ 2 _[n]_[+][1] . Let _Dn_ = ∩ _[n] m_ =1 _[C][m][.]_ 

**==> picture [175 x 31] intentionally omitted <==**

so _P_ ( _Dn_ ) ↓ a limit ≥ _δ/_ 2. Now there are sets _Cn_[∗][,] _[ D] n_[∗][⊂] **[R]** _[n]_[ so that] 

_Cn_ = { _ω_ : ( _ω_ 1 _, . . . , ωn_ ) ∈ _Cn_[∗][}] and _Dn_ = { _ω_ : ( _ω_ 1 _, . . . , ωn_ ) ∈ _Dn_[∗][}] 

Note that 

**==> picture [260 x 12] intentionally omitted <==**

so _Cn_ and _Cn_[∗][(and] _[ D][n]_[ and] _[ D] n_[∗][) are closely related but] _[ C][n]_[⊂] _[�]_[and] _[ C] n_[∗][⊂] **[R]** _[n]_[.] _Cn_[∗][is a finite union of closed rectangles, so] 

**==> picture [130 x 14] intentionally omitted <==**

is a compact set. For each _m_ , let _ωm_ ∈ _Dm_ . _Dm_ ⊂ _D_ 1 so _ωm,_ 1 (i.e., the first coordinate of _ωm_ ) is in _D_ 1[∗][Since] _[ D]_ 1[∗][is compact, we can pick a subsequence] _[ m]_[(1] _[, j]_[)][ ≥] _[j]_ so that as _j_ →∞, 

**==> picture [97 x 12] intentionally omitted <==**

For _m_ ≥ 2, _Dm_ ⊂ _D_ 2 and hence ( _ωm,_ 1 _, ωm,_ 2) ∈ _D_ 2[∗][. Since] _[ D]_ 2[∗][is compact, we can] pick a subsequence of the previous subsequence (i.e., _m_ (2 _, j_ ) = _m_ (1 _, ij_ ) with _ij_ ≥ _j_ ) so that as _j_ →∞ 

**==> picture [97 x 11] intentionally omitted <==**

_Appendix A: Measure Theory Details_ 

412 

Continuing in this way, we define _m_ ( _k, j_ ) a subsequence of _m_ ( _k_ − 1 _, j_ ) so that as _j_ →∞, 

**==> picture [97 x 12] intentionally omitted <==**

Let _ω_[′] _i_[=] _[ ω][m]_[(] _[i,i]_[)][.] _[ ω] i_[′][is a subsequence of all the subsequences so] _[ ω] i,k_[′][→] _[θ][k]_[ for all] _[ k]_[.] Now _ωi,_[′] 1[∈] _[D]_ 1[∗][for all] _[ i]_[≥][1 and] _[ D]_ 1[∗][is closed so] _[ θ]_[1][∈] _[D]_ 1[∗][. Turning to the second set,] ( _ωi,_[′] 1 _[, ω] i,_[′] 2[)][ ∈] _[D]_ 2[∗][for] _[i]_[≥][2][and] _[D]_ 2[∗][is][closed,][so][(] _[θ]_[1] _[, θ]_[2][)][ ∈] _[D]_ 2[∗][.][Repeating][the][last] argument, we conclude that ( _θ_ 1 _, . . . , θk_ ) ∈ _Dk_[∗][for all] _[ k]_[, so] _[ ω]_[ =][ (] _[θ]_[1] _[, θ]_[2] _[, . . .]_[)][ ∈] _[D][k]_ (no star here since we are now talking about subsets of _�_ ) for all _k_ and 

**==> picture [84 x 11] intentionally omitted <==**

a contradiction that proves the desired result. 

■ 

## **A.4 Radon-Nikodym Theorem** 

In this section, we prove the Radon-Nikodym theorem. To develop that result, we begin with a topic that at first may appear to be unrelated. Let ( _�, F_ ) be a measurable space. _α_ is said to be a **signed measure** on ( _�, F_ ) if (i) _α_ takes values in (−∞ _,_ ∞], (ii) _α_ (∅) = 0, and (iii) if _E_ = + _iEi_ is a disjoint union then _α_ ( _E_ ) =[�] _i[α]_[(] _[E][i]_[), in the following sense:] 

If _α_ ( _E_ ) _<_ ∞, the sum converges absolutely and = _α_ ( _E_ ) _._ 

If _α_ ( _E_ ) = ∞, then[�] _i[α]_[(] _[E][i]_[)][−] _[<]_[ ∞][and][ �] _i[α]_[(] _[E][i]_[)][+][= ∞] _[.]_ Clearly, a signed measure cannot be allowed to take both the values ∞ and −∞, since _α_ ( _A_ ) + _α_ ( _B_ ) might not make sense. In most formulations, a signed measure is allowed to take values in either (−∞ _,_ ∞] or [−∞ _,_ ∞). We will ignore the second possibility to simplify statements later. As usual, we turn to examples to help explain the definition. 

**Example A.4.1.** Let _µ_ be a measure, _f_ be a function with � _f_[−] _dµ <_ ∞, and let _α_ ( _A_ ) = � _A[f][dµ.]_[ Exercise 5.8 implies that] _[ α]_[ is a signed measure.] 

**Example A.4.2.** Let _µ_ 1 and _µ_ 2 be measures with _µ_ 2( _�_ ) _<_ ∞, and let _α_ ( _A_ ) = _µ_ 1( _A_ ) − _µ_ 2( _A_ ) _._ 

The Jordan decomposition, (A.4.4) below, will show that Example A.4.2 is the general case. To derive that result, we begin with two definitions. A set _A_ is **positive** if every measurable _B_ ⊂ _A_ has _α_ ( _B_ ) ≥ 0. A set _A_ is **negative** if every measurable _B_ ⊂ _A_ has _α_ ( _B_ ) ≤ 0 _._ 

**Exercise A.4.1.** In Example A.4.1, _A_ is positive if and only if _µ_ ( _A_ ∩{ _x_ : _f_ ( _x_ ) _<_ 0}) = 0 _._ 

_Appendix A: Measure Theory Details_ 

413 

**Lemma A.4.1.** _(i) Every measurable subset of a positive set is positive. (ii) If the sets An are positive, then A_ = ∪ _nAn is also positive._ 

_Proof._ (i) is trivial. To prove (ii), observe that 

**==> picture [126 x 14] intentionally omitted <==**

are positive, disjoint, and ∪ _nBn_ = ∪ _nAn_ . Let _E_ ⊂ _A_ be measurable, and let _En_ = _E_ ∩ _Bn_ . _α_ ( _En_ ) ≥ 0 since _Bn_ is positive, so _α_ ( _E_ ) =[�] _n[α]_[(] _[E][n]_[)][ ≥][0] _[.]_ ■ 

The conclusions in Lemma A.4.1 remain valid if positive is replaced by negative. The next result is the key to the proof of Theorem A.4.3. 

**Lemma A.4.2.** _Let E be a measurable set with α_ ( _E_ ) _<_ 0 _. Then there is a negative set F_ ⊂ _E with α_ ( _F_ ) _<_ 0 _._ 

_Proof._ If _E_ is negative, this is true. If not, let _n_ 1 be the smallest positive integer so that there is an _E_ 1 ⊂ _E_ with _α_ ( _E_ 1) ≥ 1 _/n_ 1. Let _k_ ≥ 2. If _Fk_ = _E_ − ( _E_ 1 ∪· · · ∪ _Ek_ −1) is negative, we are done. If not, we continue the construction letting _nk_ be the smallest positive integer so that there is an _Ek_ ⊂ _Fk_ with _α_ ( _Ek_ ) ≥ 1 _/nk_ . If the construction does not stop for any _k <_ ∞, let 

**==> picture [114 x 10] intentionally omitted <==**

Since 0 _> α_ ( _E_ ) _>_ −∞ and _α_ ( _Ek_ ) ≥ 0, it follows from the definition of signed measure that 

**==> picture [118 x 32] intentionally omitted <==**

_α_ ( _F_ ) ≤ _α_ ( _E_ ) _<_ 0, and the sum is finite. From the last observation and the construction, it follows that _F_ can have no subset _G_ with _α_ ( _G_ ) _>_ 0, for then _α_ ( _G_ ) ≥ 1 _/N_ for some _N_ and we would have a contradiction. ■ 

**Theorem A.4.3. Hahn decompositon.** _Let α be a signed measure. Then there is a positive set A and a negative set B so that �_ = _A_ ∪ _B and A_ ∩ _B_ = ∅ _._ 

_Proof._ Let _c_ = inf{ _α_ ( _B_ ) : _B_ is negative} ≤ 0. Let _Bi_ be negative sets with _α_ ( _Bi_ ) ↓ _c_ . Let _B_ = ∪ _iBi_ . By Lemma A.4.1, _B_ is negative, so by the definition of _c_ , _α_ ( _B_ ) ≥ _c_ . To prove _α_ ( _B_ ) ≤ _c_ , we observe that _α_ ( _B_ ) = _α_ ( _Bi_ ) + _α_ ( _B_ − _Bi_ ) ≤ _α_ ( _Bi_ ), since _B_ is negative, and let _i_ →∞. The last two inequalities show that _α_ ( _B_ ) = _c_ , and it follows from our definition of a signed measure that _c >_ −∞. Let _A_ = _B[c]_ . To show _A_ is positive, observe that if _A_ contains a set with _α_ ( _E_ ) _<_ 0, then by Lemma A.4.2, it contains a negative set _F_ with _α_ ( _F_ ) _<_ 0, but then _B_ ∪ _F_ would be a negative set that has _α_ ( _B_ ∪ _F_ ) = _α_ ( _B_ ) + _α_ ( _F_ ) _< c_ , a contradiction. ■ 

_Appendix A: Measure Theory Details_ 

414 

The Hahn decomposition is not unique. In Example A.4.1, _A_ can be any set with 

**==> picture [193 x 11] intentionally omitted <==**

where _B_ ⊂ _C_ a.e. means _µ_ ( _B_ ∩ _C[c]_ ) = 0. The last example is typical of the general situation. Suppose _�_ = _A_ 1 ∪ _B_ 1 = _A_ 2 ∪ _B_ 2 are two Hahn decompositions. _A_ 2 ∩ _B_ 1 is positive and negative, so it is a **null set** : All its subsets have measure 0. Similarly, _A_ 1 ∩ _B_ 2 is a null set. 

Two measures _µ_ 1 and _µ_ 2 are said to be **mutually singular** if there is a set _A_ with _µ_ 1( _A_ ) = 0 and _µ_ 2( _A[c]_ ) = 0. In this case, we also say _µ_ 1 is **singular with respect to** _µ_ 2 and write _µ_ 1 ⊥ _µ_ 2 _._ 

**Exercise A.4.2.** Show that the uniform distribution on the Cantor set (Example 1.2.4) is singular with respect to Lebesgue measure. 

**Theorem A.4.4. Jordan decomposition.** _Let α be a signed measure. There are mutually singular measures α_ + _and α_ − _so that α_ = _α_ + − _α_ − _. Moreover, there is only one such pair._ 

_Proof._ Let _�_ = _A_ ∪ _B_ be a Hahn decomposition. Let 

**==> picture [219 x 11] intentionally omitted <==**

Since _A_ is positive and _B_ is negative, _α_ + and _α_ − are measures. _α_ +( _A[c]_ ) = 0 and _α_ −( _A_ ) = 0, so they are mutually singular. To prove uniqueness, suppose _α_ = _ν_ 1 − _ν_ 2 and _D_ is a set with _ν_ 1( _D_ ) = 0 and _ν_ 2( _D[c]_ ) = 0. If we set _C_ = _D[c]_ , then _�_ = _C_ ∪ _D_ is a Hahn decomposition, and it follows from the choice of _D_ that 

**==> picture [214 x 11] intentionally omitted <==**

Our uniqueness result for the Hahn decomposition shows that _A_ ∩ _D_ = _A_ ∩ _C[c]_ and _B_ ∩ _C_ = _A[c]_ ∩ _C_ are null sets, so _α_ ( _E_ ∩ _C_ ) = _α_ ( _E_ ∩ ( _A_ ∪ _C_ )) = _α_ ( _E_ ∩ _A_ ) and _ν_ 1 = _α_ + _._ ■ 

**Exercise A.4.3.** Show that _α_ +( _E_ ) = sup{ _α_ ( _F_ ) : _F_ ⊂ _E_ } _._ 

**Remark.** Let _α_ be a **finite signed measure** (i.e., one that does not take the value ∞ or −∞) on ( **R** _, R_ ). Let _α_ = _α_ + − _α_ − be its Jordan decomposition. Let _A_ ( _x_ ) = _α_ ((−∞ _, x_ ]), _F_ ( _x_ ) = _α_ +((−∞ _, x_ ]), and _G_ ( _x_ ) = _α_ −((−∞ _, x_ ]). _A_ ( _x_ ) = _F_ ( _x_ ) − _G_ ( _x_ ), so the distribution function for a finite signed measure can be written as a difference of two bounded increasing functions. It follows from Example A.4.2 that the converse is also true. Let | _α_ | = _α_[+] + _α_[−] . | _α_ | is called the **total variation of** _α_ , since in this example | _α_ |(( _a, b_ ]) is the total variation of _A_ over ( _a, b_ ] as defined in analysis textbooks. See, for example, Royden (1988), p. 103. We exclude the left endpoint of the interval since a jump there makes no contribution to the total variation on [ _a, b_ ], but it does appear in | _α_ |. 

415 

_Appendix A: Measure Theory Details_ 

Our third and final decomposition is: 

**Theorem A.4.5. Lebesgue decomposition.** _Let µ, ν be σ -finite measures. ν can be written as νr_ + _νs, where νs is singular with respect to µ and_ 

**==> picture [76 x 26] intentionally omitted <==**

_Proof._ By decomposing _�_ = + _i�i_ , we can suppose without loss of generality that _µ_ and _ν_ are finite measures. Let _G_ be the set of _g_ ≥ 0 so that � _E[g][dµ]_[ ≤] _[ν]_[(] _[E]_[) for] all _E._ 

(a) If _g, h_ ∈ _G_ then _g_ ∨ _h_ ∈ _G._ 

**==> picture [199 x 11] intentionally omitted <==**

**==> picture [326 x 26] intentionally omitted <==**

Let _κ_ = sup{� _g dµ_ : _g_ ∈ _G_ } ≤ _ν_ ( _�_ ) _<_ ∞. Pick _gn_ so that � _gn dµ > κ_ − 1 _/n_ and let _hn_ = _g_ 1 ∨· · · ∨ _gn_ . By (a), _hn_ ∈ _G_ . As _n_ ↑∞, _hn_ ↑ _h_ . The definition of _κ_ , the monotone convergence theorem, and the choice of _gn_ imply that 

**==> picture [227 x 25] intentionally omitted <==**

Let _νr_ ( _E_ ) = � _E[h dµ]_[ and] _[ ν][s]_[(] _[E]_[)][ =] _[ ν]_[(] _[E]_[)][ −] _[ν][r]_[(] _[E]_[). The last detail is to show] 

(b) _νs_ is singular with respect to _µ._ 

_Proof of (b)._ Let _ϵ >_ 0 and let _�_ = _Aϵ_ ∪ _Bϵ_ be a Hahn decomposition for _νs_ − _ϵµ_ . Using the definition of _νr_ and then the fact that _Aϵ_ is positive for _νs_ − _ϵµ_ (so _ϵµ_ ( _Aϵ_ ∩ _E_ ) ≤ _νs_ ( _Aϵ_ ∩ _E_ )), 

**==> picture [218 x 26] intentionally omitted <==**

This holds for all _E_ , so _k_ = _h_ + _ϵ_ 1 _Aϵ_ ∈ _G_ . It follows that _µ_ ( _Aϵ_ ) = 0, for if not, then � _k dµ > κ_ a contradiction. Letting _A_ = ∪ _nA_ 1 _/n_ , we have _µ_ ( _A_ ) = 0. To see that _νs_ ( _A[c]_ ) = 0, observe that if _νs_ ( _A[c]_ ) _>_ 0, then ( _νs_ − _ϵµ_ )( _A[c]_ ) _>_ 0 for small _ϵ_ , a contradiction since _A[c]_ ⊂ _Bϵ_ , a negative set. ■ 

**Exercise A.4.4.** Prove that the Lebesgue decomposition is unique. Note that you can suppose without loss of generality that _µ_ and _ν_ are finite. 

We are finally ready for the main business of the section. We say a measure _ν_ is **absolutely continuous with respect to** _µ_ (and write _ν << µ_ ) if _µ_ ( _A_ ) = 0 implies that _ν_ ( _A_ ) = 0 _._ 

**Exercise A.4.5.** If _µ_ 1 _<< µ_ 2 and _µ_ 2 ⊥ _ν_ , then _µ_ 1 ⊥ _ν._ 

416 

_Appendix A: Measure Theory Details_ 

**Theorem A.4.6. Radon-Nikodym theorem.** _If µ, ν are σ -finite measures and ν is absolutely continuous with respect to µ, then there is a g_ ≥ 0 _so that ν_ ( _E_ ) =[=] _[ h µ][ a.e.]_ � _E[g dµ][. If][ h][ is another such function, then][ g]_ 

_Proof._ Let _ν_ = _νr_ + _νs_ be any Lebesgue decomposition. Let _A_ be chosen so that _νs_ ( _A[c]_ ) = 0 and _µ_ ( _A_ ) = 0. Since _ν << µ_ , 0 = _ν_ ( _A_ ) ≥ _νs_ ( _A_ ) and _νs_ ≡ 0. To prove uniqueness, observe that if � _E[g dµ]_[ =] � _E[h dµ]_[ for all] _[ E]_[, then letting] _[ E]_[⊂{] _[g][> h,] g_ ≤ _n_ } be any subset of finite measure, we conclude _µ_ ( _g > h_ , _g_ ≤ _n_ ) = 0 for all _n_ , so _µ_ ( _g > h_ ) = 0, and, similarly, _µ_ ( _g < h_ ) = 0 _._ ■ 

**Example A.4.3.** Theorem A.4.6 may fail if _µ_ is not _σ_ -finite. Let ( _�, F_ ) = ( **R** _, R_ ), _µ_ = counting measure and _ν_ = Lebesgue measure. 

The function _g_ whose existence is proved in Theorem A.4.6 is often denoted _dν/dµ_ . This notation suggests the following properties, whose proofs are left to the reader. 

**Exercise A.4.6.** If _ν_ 1 _, ν_ 2 _<< µ_ , then _ν_ 1 + _ν_ 2 _<< µ_ 

**==> picture [163 x 10] intentionally omitted <==**

**Exercise A.4.7.** If _ν << µ_ and _f_ ≥ 0, then � _f dν_ = � _f dµ[dν][dµ]_[.] 

**Exercise A.4.8.** If _π << ν << µ_ , then _dπ/dµ_ = ( _dπ/dν_ ) · ( _dν/dµ_ ) _._ 

**Exercise A.4.9.** If _ν << µ_ and _µ << ν_ , then _dµ/dν_ = ( _dν/dµ_ )[−][1] . 

## **A.5 Differentiating under the Integral** 

At several places in the text, we need to interchange differentiate inside a sum or an integral. This section is devoted to results that can be used to justify those computations. 

**Theorem A.5.1.** _Let_ ( _S, S, µ_ ) _be a measure space. Let f be a complex-valued function defined on_ **R** × _S. Let δ >_ 0 _, and suppose that for x_ ∈ ( _y_ − _δ, y_ + _δ_ ) _we have_ 

_(i) u_ ( _x_ ) = � _S[f]_[ (] _[x, s]_[)] _[ µ]_[(] _[ds]_[)] _[ with]_ � _S_[|] _[f]_[ (] _[x, s]_[)][|] _[ µ]_[(] _[ds]_[)] _[ <]_[ ∞] _(ii) for fixed s, ∂f/∂x_ ( _x, s_ ) _exists and is a continuous function of x, ∂f (iii) v_ ( _x_ ) = � _S ∂x_[(] _[x, s]_[)] _[ µ]_[(] _[ds]_[)] _[ is continuous at][ x]_[=] _[ y][,] δ ∂f and (iv)_ � _S_ �− _δ ∂x_[(] _[y]_[ +] _[ θ, s]_[)] _dθ µ_ ( _ds_ ) _<_ ∞ ��� ��� 

_then u_[′] ( _y_ ) = _v_ ( _y_ ) _._ 

_Appendix A: Measure Theory Details_ 

417 

_Proof._ Letting | _h_ | ≤ _δ_ and using (i), (ii), (iv), and Fubini’s theorem in the form given in Exercise 1.7.4, we have 

**==> picture [224 x 150] intentionally omitted <==**

The last equation implies 

Since _v_ is continuous at _y_ by (iii), letting _h_ → 0 gives the desired result. 

■ 

**Example A.5.1.** For a result in Section 3.3, we need to know that we can differentiate under the integral sign in 

**==> picture [119 x 26] intentionally omitted <==**

For convenience, we have dropped a factor (2 _π_ )[−][1] _[/]_[2] and changed variables to match Theorem A.5.1. Clearly, (i) and (ii) hold. The dominated convergence theorem implies (iii) 

**==> picture [122 x 26] intentionally omitted <==**

is continuous. For (iv), we note 

**==> picture [177 x 27] intentionally omitted <==**

and the value does not depend on _x_ , so (iv) holds. 

For some examples the following form is more convenient: 

**Theorem A.5.2.** _Let_ ( _S, S, µ_ ) _be a measure space. Let f be a complex valued function defined on_ **R** × _S. Let δ >_ 0 _, and suppose that for x_ ∈ ( _y_ − _δ, y_ + _δ_ ) _we have_ 

_(i) u_ ( _x_ ) = � _S[f]_[ (] _[x, s]_[)] _[ µ]_[(] _[ds]_[)] _[ with]_ � _S_[|] _[f]_[ (] _[x, s]_[)][|] _[ µ]_[(] _[ds]_[)] _[ <]_[ ∞] 

_(ii) for fixed s, ∂f/∂x_ ( _x, s_ ) _exists and is a continuous function of x,_ 

_(iii_[′] _)_ 

**==> picture [166 x 28] intentionally omitted <==**

_then u_[′] ( _y_ ) = _v_ ( _y_ ) _._ 

_Appendix A: Measure Theory Details_ 

418 

_Proof._ In view of Theorem A.5.1 it is enough to show that (iii) and (iv) of that result hold. Since 

**==> picture [222 x 29] intentionally omitted <==**

it is clear that (iv) holds. To check (iii), we note that 

**==> picture [211 x 28] intentionally omitted <==**

(ii) implies that the integrand → 0 as _x_ → _y_ . The desired result follows from (iii[′] ) and the dominated convergence theorem. ■ 

To indicate the usefulness of the new result, we prove: 

**Example A.5.2.** If _φ_ ( _θ_ ) = _Ee[θZ] <_ ∞ for _θ_ ∈ [− _ϵ, ϵ_ ] then _φ_[′] (0) = _EZ_ . 

_Proof._ Here _θ_ plays the role of _x_ , and we take _µ_ to be the distribution of _Z_ . Let _δ_ = _ϵ/_ 2. _f_ ( _x, s_ ) = _e[xs]_ ≥ 0, so (i) holds by assumption. _∂f/∂x_ = _se[xs]_ is clearly a continuous function, so (ii) holds. To check (iii[′] ), we note that there is a constant _C_ so that if _x_ ∈ (− _δ, δ_ ), then | _s_ | _e[xs]_ ≤ _C_ � _e_[−] _[ϵs]_ + _e[ϵs]_[�] . ■ 

Taking _S_ = **Z** with _S_ = all subsets of _S_ and _µ_ = counting measure in Theorem A.5.2 gives the following: 

**Theorem A.5.3.** _Let δ >_ 0 _. Suppose that for x_ ∈ ( _y_ − _δ, y_ + _δ_ ) _we have (i) u_ ( _x_ ) =[�][∞] _n_ =1 _[f][n]_[(] _[x]_[)] _[ with]_[ �][∞] _n_ =1[|] _[f][n]_[(] _[x]_[)][|] _[ <]_[ ∞] _(ii) for each n, fn_[′][(] _[x]_[)] _[ exists and is a continuous function of][ x][,] and (iii)_[�][∞] _n_ =1[sup] _θ_ ∈(− _δ,δ_ )[|] _[f] n_[ ′][(] _[y]_[ +] _[ θ]_[)][|] _[ <]_[ ∞] _then u_[′] ( _x_ ) = _v_ ( _x_ ) _._ 

**Example A.5.3.** In Section 2.6 we want to show that if _p_ ∈ (0 _,_ 1) then 

**==> picture [167 x 35] intentionally omitted <==**

_Proof._ Let _fn_ ( _x_ ) = (1 − _x_ ) _[n]_ , _y_ = _p_ , and pick _δ_ so that [ _y_ − _δ, y_ + _δ_ ] ⊂ (0 _,_ 1). Clearly (i)[�][∞] _n_ =1[|][(1][ −] _[x]_[)] _[n]_[|] _[ <]_[ ∞][and (ii)] _[ f]_[ ′] _n_[(] _[x]_[)][ =] _[ n]_[(1][ −] _[x]_[)] _[n]_[−][1][ is continuous for] _[ x]_ in [ _y_ − _δ, y_ + _δ_ ]. To check (iii), we note that if we let 2 _η_ = _y_ − _δ_ then there is a constant _C_ so that if _x_ ∈ [ _y_ − _δ, y_ + _δ_ ] and _n_ ≥ 1, then 

**==> picture [303 x 28] intentionally omitted <==**

## References 

- D. Aldous and P. Diaconis (1986) Shuffling cards and stopping times. _Amer. Math. Monthly._ 93, 333–348 

- E. S. Andersen and B. Jessen (1948) On the introduction of measures in infinite product spaces. _Danske Vid. Selsk. Mat.-Fys. Medd._ 25, No. 4 

- K. Athreya and P. Ney (1972) _Branching processes._ Springer-Verlag, New York 

- K. Athreya and P. Ney (1978) A new approach to the limit theory of recurrent Markov chains. _Trans. AMS._ 245, 493–501 

- K. Athreya, D. McDonald, and P. Ney (1978) Coupling and the renewal theorem. _Am. Math. Monthly._ 85, 809–814 

- L. Bachelier (1900) Th´eorie de la sp´eculation. _Ann. Sci. Ecole Norm. Sup.[´]_ 17, 21–86 

- S. Banach and A. Tarski (1924) Sur la d´ecomposition des ensembles de points en parties respectivements congruent. _Fund. Math._ 6, 244–277 

- L. E. Baum and P. Billingsley (1966) Asymptotic distributions for the coupon collector’s problem. _Ann. Math. Statist._ 36, 1835–1839 

- F. Benford (1938) The law of anomalous numbers. _Proc. Am. Phil. Soc._ 78, 552–572 

- J. D. Biggins (1977) Chernoff’s theorem in branching random walk. _J. Appl. Probab._ 14, 630–636 

- J. D. Biggins (1978) The asymptotic shape of branching random walk. _Adv. Appl. Probab._ 10, 62–84 

- J. D. Biggins (1979) Growth rates in branching random walk. _Z. Warsch. verw. Gebiete._ 48, 17–34 

- P. Billingsley (1979) _Probability and measure._ John Wiley and Sons, New York 

- G. D. Birkhoff (1931) Proof of the ergodic theorem. _Proc. Natl. Acad. Sci. USA._ 17, 656–660 

- D. Blackwell and D. Freedman (1964) The tail _σ_ -field of a Markov chain and a theorem of Orey. _Ann. Math. Statist._ 35, 1291–1295 

- R. M. Blumenthal and R. K. Getoor (1968) _Markov processes and their potential theory._ Academic Press, New York 

- E. Borel (1909) Les probabilit´es d´enombrables et leur applications arithm´etiques. _Rend. Circ. Mat. Palermo._ 27, 247–271 

- L. Breiman (1968) _Probability._ Addison-Wesley, Reading, MA 

- K. L. Chung (1974) _A course in probability theory_ , second edition. Academic Press, New York. 

- K. L. Chung, P. Erd¨os, and T. Sirao (1959) On the Lipschitz’s condition for Brownian motion. _J. Math. Soc. Japan._ 11, 263–274 

419 

_References_ 

420 

- K. L. Chung and W. H. J. Fuchs (1951) On the distribution of values of sums of independent random variables. _Memoirs of the AMS_ , No. 6 

- V. Chv´atal and D. Sankoff (1975) Longest common subsequences of two random sequences. _J. Appl. Probab._ 12, 306–315 

- J. Cohen, H. Kesten, and C. Newman (1985) _Random matrices and their applications._ AMS Contemporary Math. 50, Providence, RI 

- J. T. Cox and R. Durrett (1981) Limit theorems for percolation processes with necessary and sufficient conditions. _Ann. Probab._ 9, 583–603 

- B. Davis (1983) On Brownian slow points. _Z. Warsch. verw. Gebiete._ 64, 359–367 

- P. Diaconis and D. Freedman (1980) Finite exchangeable sequences. _Ann. Prob._ 8, 745–764 

- J. Dieudonn´e (1948) Sur la th´eor`eme de Lebesgue-Nikodym, II. _Ann. Univ. Grenoble._ 23, 25–53 

- M. Donsker (1951) An invariance principle for certain probability limit theorems. _Memoirs of the AMS_ , No. 6 

- M. Donsker (1952) Justification and extension of Doob’s heuristic approach to the Kolmogorov-Smirnov theorems. _Ann. Math. Statist._ 23, 277–281 

- J. L. Doob (1949) A heuristic approach to the Kolmogorov-Smirnov theorems. _Ann. Math. Statist._ 20, 393–403 

- J. L. Doob (1953) _Stochastic processes._ John Wiley and Sons, New York 

- L. E. Dubins (1968) On a theorem of Skorkhod. _Ann. Math. Statist._ 39, 2094–2097 

- L. E. Dubins and D. A. Freedman (1965) A sharper form of the Borel-Cantelli lemma and the strong law. _Ann. Math. Statist._ 36, 800–807 

- L. E. Dubins and D. A. Freedman (1979) Exchangeable processes need not be distributed mixtures of independent and identically distributed random variables. _Z. Warsch. verw. Gebiete._ 48, 115–132 

- R. M. Dudley (1989) _Real Analysis and Probability._ Wadsworth Pub. Co., Pacific Grove, CA 

- A. Dvoretsky and P. Erd¨os (1951) Some problems on random walk in space. _Proc. 2nd Berkeley Symp._ 353–367 

- A. Dvoretsky, P. Erd¨os, and S. Kakutani (1961) Nonincrease everywhere of the Brownian motion process. _Proc. 4th Berkeley Symp._ , Vol. II, 103–116 

- E. B. Dynkin (1965) _Markov processes._ Springer-Verlag, New York 

- E. B. Dynkin and A. A. Yushkevich (1956) Strong Markov processes. _Theory Prob. Appl._ 1, 134–139 

- P. Erd¨os and M. Kac (1946) On certain limit theorems of the theory of probability. _Bull. AMS._ 52, 292–302 

- P. Erd¨os and M. Kac (1947) On the number of positive sums of independent random variables. _Bull. AMS._ 53, 1011–1020 

- N. Etemadi (1981) An elementary proof of the strong law of large numbers. _Z. Warsch. verw. Gebiete._ 55, 119–122 

- A. M. Faden (1985) The existence of regular conditional probabilities: necessary and sufficient conditions. _Ann. Probab._ 13, 288–298 

- W. Feller (1946) A limit theorem for random variables with infinite moments. _Am. J. Math._ 68, 257–262 

- W. Feller (1961) A simple proof of renewal theorems. _Comm. Pure Appl. Math._ 14, 285–293 

- W. Feller (1968) _An introduction to probability theory and its applications, Vol. I_ , third edition. John Wiley and Sons, New York 

_References_ 

421 

- W. Feller (1971) _An introduction to probability theory and its applications, Vol. II,_ second edition. John Wiley and Sons, New York 

- D. Freedman (1965) Bernard Friedman’s urn. _Ann. Math. Statist._ 36, 956–970 

- D. Freedman (1971a) _Brownian motion and diffusion._ Originally published by Holden Day, San Francisco, CA. Second edition by Springer-Verlag, New York 

- D. Freedman (1971b) _Markov chains._ Originally published by Holden Day, San Francisco, CA. Second edition by Springer-Verlag, New York 

- D. Freedman (1980) A mixture of independent and identically distributed random variables need not admit a regular conditional probability given the exchangeable _σ_ -field. _Z. Warsch. verw. Gebiete._ 51, 239–248 

- R. M. French (1988) The Banach-Tarski theorem. _Math. Intelligencer._ 10, No. 4, 21–28 

- B. Friedman (1949) A simple urn model. _Comm. Pure Appl. Math._ 2, 59–70 

- H. Furstenburg (1970) Random walks in discrete subgroups of Lie Groups. In _Advances in Probability_ , edited by P. E. Ney. Marcel Dekker, New York 

- H. Furstenburg and H. Kesten (1960) Products of random matrices. _Ann. Math. Statist._ 31, 451–469 

- A. Garsia (1965) A simple proof of E. Hopf’s maximal ergodic theorem. _J. Math. Mech._ 14, 381–382 

- M. L. Glasser and I. J. Zucker (1977) Extended Watson integrals for the cubic lattice. _Proc. Natl. Acad. Sci. USA._ 74, 1800–1801 

- B. V. Gnedenko (1943) Sur la distribution limit´e du terme maximum d’une s´erie al´eatoire. _Ann. Math._ 44, 423–453 

- B. V. Gnedenko and A.V. Kolmogorov (1954) _Limit distributions for sums of independent random variables._ Addison-Wesley, Reading, MA 

- P. Hall (1982) _Rates of convergence in the central limit theorem._ Pitman Pub. Co., Boston, MA 

- P. R. Halmos (1950) _Measure theory._ Van Nostrand, New York 

- J. M. Hammersley (1970) A few seedlings of research. _Proc. 6th Berkeley Symp._ , Vol. I, 345–394 

- G. H. Hardy and J. E. Littlewood (1914) Some problems of Diophantine approximation. _Acta Math._ 37, 155–239 

- G. H. Hardy and E. M. Wright (1959) _An introduction to the theory of numbers_ , fourth edition. Oxford University Press, London 

- T. E. Harris (1956) The existence of stationary measures for certain Markov processes. _Proc. 3rd Berkeley Symp._ , Vol. II, 113–124 

- P. Hartman and A. Wintner (1941) On the law of the iterated logarithm. _Am. J. Math._ 63, 169–176 

- E. Hewitt and L. J. Savage (1956) Symmetric measures on Cartesian products. _Trans. AMS._ 80, 470–501 

- E. Hewitt and K. Stromberg (1965) _Real and abstract analysis._ Springer-Verlag, New York 

- C. C. Heyde (1963) On a property of the lognormal distribution. _J. R. Statist. Soc. B._ 29, 392–393 

- C. C. Heyde (1967) On the influence of moments on the rate of convergence to the normal distribution. _Z. Warsch. verw. Gebiete._ 8, 12–18 

- J. L. Hodges, Jr. and L. Le Cam (1960) The Poisson approximation to the binomial distribution. _Ann. Math. Statist._ 31, 737–740 

- G. Hunt (1956) Some theorems concerning Brownian motion. _Trans. AMS._ 81, 294–319 

- H. Ishitani (1977) A central limit theorem for the subadditive process and its application to products of random matrices. _RIMS, Kyoto._ 12, 565–575 

_References_ 

422 

- K. Itˆo and H. P. McKean (1965). _Diffusion processes and their sample paths._ Springer-Verlag, New York 

- M. Kac (1947a) Brownian motion and the theory of random walk. _Am. Math. Monthly._ 54, 369–391 

- M. Kac (1947b) On the notion of recurrence in discrete stochastic processes. _Bull. AMS._ 53, 1002–1010 

- M. Kac (1959) _Statistical independence in probability, analysis, and number theory._ Carus Monographs, Math. Assoc. of America 

- Y. Katznelson and B. Weiss (1982) A simple proof of some ergodic theorems. _Israel J. Math._ 42, 291–296 

- E. Keeler and J. Spencer (1975) Optimal doubling in backgammon. _Operations Research._ 23, 1063–1071 

- H. Kesten (1986) Aspects of first passage percolation. In _Ecole d’´et´e de probabilit´es de[´] Saint-Flour XIV_ . Lecture Notes in Math 1180, Springer-Verlag, New York 

- H. Kesten (1987) Percolation theory and first passage percolation. _Ann. Probab._ 15, 1231–1271 

- J. F. C. Kingman (1968) The ergodic theory of subadditive processes. _J. R. Statist. Soc. B._ 30, 499–510 

- J. F. C. Kingman (1973) Subadditive ergodic theory. _Ann. Probab._ 1, 883–909 

- J. F. C. Kingman (1975) The first birth problem for age dependent branching processes. _Ann. Probab._ 3, 790–801 

- K. Kondo and T. Hara (1987) Critical exponent of susceptibility for a general class of ferromagnets in _d >_ 4 dimensions. _J. Math. Phys._ 28, 1206–1208 

- U. Krengel (1985) _Ergodic theorems._ deGruyter, New York 

- S. Leventhal (1988) A proof of Liggett’s version of the subadditive ergodic theorem. _Proc. AMS._ 102, 169–173 

- P. L´evy (1937) _Th´eorie de l_[′] _addition des variables al´eatoires._ Gauthier-Villars, Paris 

- T. M. Liggett (1985) An improved subadditive ergodic theorem. _Ann. Probab._ 13, 1279–1285 

- A. Lindenbaum (1926) Contributions `a l’´etude de l’espace metrique. _Fund. Math._ 8, 209–222 

- T. Lindvall (1977) A probabilistic proof of Blackwell’s renewal theorem. _Ann. Probab._ 5, 482–485 

- B. F. Logan and L. A. Shepp (1977) A variational problem for random Young tableaux. _Adv. Math._ 26, 206–222 

- H. P. McKean (1969) _Stochastic integrals._ Academic Press, New York 

- M. Motoo (1959) Proof of the law of the iterated logarithm through diffusion equation. _Ann. Inst. Stat. Math._ 10, 21–28 

- J. Neveu (1965) _Mathematical foundations of the calculus of probabilities._ Holden-Day, San Francisco, CA 

- J. Neveu (1975) _Discrete parameter martingales._ North Holland, Amsterdam 

- S. Newcomb (1881) Note on the frequency of use of the different digits in natural numbers. _Am. J. Math._ 4, 39–40 

- D. Ornstein (1969) Random walks. _Trans. AMS._ 138, 1–60 

- V. I. Oseled˘ec (1968) A multiplicative ergodic theorem. Lyapunov characteristic numbers for synmaical systems. _Trans. Moscow Math. Soc._ 19, 197–231 

- R. E. A. C. Paley, N. Wiener, and A. Zygmund (1933) Notes on random functions. _Math. Z._ 37, 647–668 

_References_ 

423 

- E. J. G. Pitman (1956) On derivatives of characteristic functions at the origin. _Ann. Math. Statist._ 27, 1156–1160 

- E. Perkins (1983) On the Hausdorff dimension of the Brownian slow points. _Z. Warsch. verw. Gebiete._ 64, 369–399 

- S. C. Port and C. J. Stone (1969) Potential theory of random walks on abelian groups. _Acta Math._ 122, 19–114 

- M. S. Ragunathan (1979) A proof of Oseled˘ec’s multiplicative ergodic theorem. _Israel J. Math._ 32, 356–362 

- R. Raimi (1976) The first digit problem. _Amer. Math. Monthly._ 83, 521–538 

- S. Resnick (1987) _Extreme values, regular variation, and point processes._ Springer-Verlag, New York 

- D. Revuz (1984) _Markov chains_ , second edition. North Holland, Amsterdam 

- D. H. Root (1969) The existence of certain stopping times on Brownian motion. _Ann. Math. Statist._ 40, 715–718 

- H. Royden (1988) _Real analysis_ , third edition. McMillan, New York 

- D. Ruelle (1979) Ergodic theory of differentiable dynamical systems. _IHES Pub. Math._ 50, 275–306 

- C. Ryll-Nardzewski (1951) On the ergodic theorems, II. _Studia Math._ 12, 74–79 

- L. J. Savage (1972) _The foundations of statistics_ , second edition. Dover, New York 

- L. A. Shepp (1964) Recurrent random walks may take arbitrarily large steps. _Bull. AMS._ 70, 540–542 

- S. Sheu (1986) Representing a distribution by stopping Brownian motion: Root’s construction. _Bull. Austral. Math. Soc._ 34, 427–431 

- N. V. Smirnov (1949) Limit distributions for the terms of a variational series. _AMS Transl. Series._ 1, No. 67 

- R. Smythe and J. C. Wierman (1978) _First passage percolation on the square lattice._ Lecture Notes in Math 671, Springer-Verlag, New York 

- R. M. Solovay (1970) A model of set theory in which every set of reals is Lebesgue measurable. _Ann. Math._ 92, 1–56 

- F. Spitzer (1964) _Principles of random walk._ Van Nostrand, Princeton, NJ 

- C. Stein (1987) _Approximate computation of expectations._ IMS Lecture Notes, Vol. 7 

- C. J. Stone (1969) On the potential operator for one dimensional recurrent random walks. _Trans. AMS._ 136, 427–445 

- J. Stoyanov (1987) _Counterexamples in probability._ John Wiley and Sons, New York 

- V. Strassen (1964) An invariance principle for the law of the iterated logarithm. _Z. Warsch. verw. Gebiete._ 3, 211–226 

- V. Strassen (1965) A converse to the law of the iterated logarithm. _Z. Warsch. verw. Gebiete._ 4, 265–268 

- H. Thorisson (1987) A complete coupling proof of Blackwell’s renewal theorem. _Stoch. Proc. Appl._ 26, 87–97 

- P. van Beek (1972) An application of Fourier methods to the problem of sharpening the Berry-Esseen inequality. _Z. Warsch. verw. Gebiete._ 23, 187–196 

- A. M. Vershik and S. V. Kerov (1977) Asymptotic behavior of the Plancherel measure of the symmetric group and the limit form of random Young tableau. _Dokl. Akad. Nauk SSR._ 233, 1024–1027 

- H. Wegner (1973) On consistency of probability measures. _Z. Warsch. verw. Gebiete._ 27, 335–338 

424 _References_ 

- L. Weiss (1955) The stochastic convergence of a function of sample successive differences. _Ann. Math. Statist._ 26, 532–536 

- N. Wiener (1923) Differential space. _J. Math. Phys._ 2, 131–174 

- K. Yosida and S. Kakutani (1939) Birkhoff’s ergodic theorem and the maximal ergodic theorem. _Proc. Imp. Acad. Tokyo._ 15, 165–168 

## Index 

absolutely continuous, 12, 222, 415 absorbing state, 284 adapted sequence, 232 age-dependent branching process, 349 algebra, 4 almost everywhere, 17 almost sure convergence, 16 alternating renewal process, 219 aperiodic, 309 arcsine laws Brownian motion, 374, 386 random walk, 203 arithmetic distribution, 142 asymptotic density of subset of Z, 9 asymptotic equipartition property, 77 

Backgammon, 377 backwards martingale, 264 ballot theorem, 202, 265 Banach-Tarksi theorem, 409 Bayes’ formula, 224 Benford’s law, 337 Bernoulli distribution, 33 Bernoulli-Laplace model, 282 Bernoulli shift, 329, 332, 338 Bernstein polynomials, 55 Berry-Esseen theorem, 137 beta distribution, 241 birth and death chains, 280, 292, 297, 304 birthday problem, 98 Blackwell’s renewal theorem, 209 Blumenthal’s 0-1 law, 362 Bonferroni inequalities, 35 Borel-Cantelli lemmas, 65, 67, 240, 255 Borel sets, 3 Borel’s paradox, 226 bounded convergence theorem, 25, 29 branching process, 245, 253, 278, 292 age-dependent, 349 brother-sister mating, 281, 287 Brownian bridge, 393 Brownian motion, 353 continuity of paths, 356 hitting times, 371, 377 H¨older cotninuity, 358, 363 law of iterated logarithm, 396 Markov property, 360 martingales, 376 modulus of continuity, 375 

nondifferentiability, 358 quadratic variation, 359 reflection principle, 372 scaling relation, 354 strong Markov property, 368 tail _σ_ -field, 364 temporal inversion, 363 zeros, 370 

Cantor set, 12 Carath´eodary’s extension theorem, 402 Carleman’s condition, 122 Cauchy distribution, 62 ch.f. 112 Cauchy-Schwarz inequality, 24, 227 central limit theorem embedding proof, 385 for i.i.d. sequences, 124 infinite variance, 131 local, 143, 144 prime divisors, 133 random indices, 128 rates of convergence, 137 in R _[d]_ 176 renewal theory, 128 triangular arrays, 129 central order statistic, 98 change of variables formula, 30 Chapman-Kolmogorov equation, 284 characteristic function, 106 convergence theorem, 113, 176 inversion, 109, 175 moments and derivatives, 114 in R _[d]_ 175 series expansion, 116 for stable laws, 164 Chebyshev’s inequality, 28, 34, 227 chi-square distribution, 13 Chung-Fuchs theorem, 195 class property, 304 closed set in Markov chain, 290 coin flips central limit theorem, 95, 96, 126 ch.f. 107 large deviations, 89, 91, 96 patterns in, 220 completion, 408 conditional expection, 221 properties of, 226 

425 

426 

_Index_ 

conditional variance formula, 230 continued fractions, 332 continuity theorem, 113 continuous mapping theorem, 101 convergence almost surely, 16 in distribution, 97 in measure, 24 in probability, 53 of types, 167 weak, 97, 175 converging together lemma, 105 convolution, 47 countably generated _σ_ -field, 9, 244 coupon collector’s problem, 51, 153 Cram´er’s estimates of ruin, 215 Cram´er-Wold device, 176 cycle condition for reversibility, 298 cycle trick, 299 

de Finetti’s theorem, 267 delayed renewal process, 209 De Moivre-Laplace theorem, 96 density function, 11, 172 directly Riemman integrable, 217 discrete probability space, 2 distribution function, 10 dominated convergence theorem, 26, 29, 71, 263 Donsker’s theorem, 386 Doob’s decomposition, 237 Doob’s inequality, 249 double exponential distribution, 99 doubly stochastic, 296 dual transition probability, 298 Dubin’s inequality, 239 

Ehrenfest chain, 280, 297 empirical distribution, 76, 391 entropy, 77, 306 equal in distribution, 11 Erd¨os-Kac central limit theorem, 135 ergodic sequence, 330 ergodic theorem, 333 excessive measure, 302 exchangeable sequence, 267 exchangeable _σ_ -field, 180 expected value, 27, 60 exponential distribution, 12 bilateral, 109 ch.f. 108 large deviations, 89, 91 moments, 32 sums of, 48 extended real line, 16 extreme value distribution, 99 

Fatou’s lemma, 25, 29, 71, 101 filtration, 232 finite dimensional set, 51 first entrance decomposition, 287 first passage percolation, 350 Friedman’s urn, 256 Fubini’s theorem, 37 

Galton-Watson process, 245 gamma distribution, 48 Gaussian process, 355 

generating function, 247 geometric distribution, 33 germ _σ_ -field, 362 GI/G/1 queue, 319, 325 Glivenko-Cantelli theorem, 76 Gumbel distribution, 99 

Hahn decomposition, 413 Hamburger moment problem, 123 Harris chain, 318 head runs, 71 Helly’s selection theorem, 103 Hewitt-Savage, 0-1 law, 180, 266 histogram correction, 127 H¨older’s inequality, 24, 28 Holtsmark distribution, 168 

## i.i.d. 55 

inclusion-exclusion formula, 35 independence, defined, 41 index of a stable law, 164 indicator function, 9 infinitely divisible distribution, 169 integration to the limit, 101 invariant set, 330 inversion formula for ch.f. 109, 175 irreducible set in Markov chain, 290 

Jensen’s inequality, 23, 28, 227 Jordan decomposition, 414 

Kac’s recurrence theorem, 340 Kakutani dichotomy, 244 Kochen-Stone lemma, 73 Kolmogorov’s continuity criterion, 357 cycle condition, 298 extension theorem, 51, 410 maximal inequality, 79 test, 398 three-series theorem, 80 zero-one law, 78 Kronecker’s lemma, 81 Ky Fan metric, 105 

ladder variables, 185 large deviations, 86 lattice distribution, 141 law of the iterated logarithm, 338 Lebesgue decomposition, 413 Lebesgue measure, 3 L´evy-Khintchine theorem, 171 L´evy measure, 171 L´evy metric, 105 L´evy’s, 0-1 law, 262 Lindeberg-Feller theorem, 129 local central limit theorem, 143, 144 lognormal distribution, 13, 120 longest common subsequence, 343 Lyapunov’s theorem, 133 

marginal distribution, 172 Markov chain, 274 additive functionals, 312, 313 convergence theorem, 307, 309, 314 cycle condition, 298 cycle trick, 299 

_Index_ 

427 

cyclic decomposition, 315 decomposition theorem, 314 finite state space, 311 reversible measure, 297 stationary distribution, 296, 302 superharmonic function, 296 tail _σ_ -field, 314 transition probability, 274 Markov property, 283 for Brownian motion, 378 Markov’s inequality, 29 martingale backwards, 264 convergence theorem, 236 definition, 232 _L[p]_ convergence theorem, 252 _L[p]_ maximal inequality, 250 orthogonality of increments, 252 square integrable, 254 matching, 151 maxima, limit theorem for, 99 maximal ergodic lemma, 333 mean, 27, 31 measurable map, 14 measurable space, 1 measure, 1 properties of, 2 measure preserving, 329 M/G/1 queue, 279, 294, 304 Minkowski’s inequality, 26 M/M/∞ queue, 296, 306 moment, 31 moment problem, 120 monotone class theorem, 276 monotone convergence theorem, 26, 29 Monte Carlo integration, 63 multivariate normal distribution, 177 mutually singular measures, 414 

negative set, 412 nice measurable space, 51 nonarithmetic distribution, 209 nonmeasuarble set, 408 normal distribution approx. to binomial, 126 approx. to Poisson, 127 ch.f, 107 large deviations, 89, 91 moments of, 32 sums of, 49 tail estimate, 12 normal number, 338 null recurrent, 303 

occupancy problem, 59, 152, 157 optional stopping theorem, 270 Ornstein’s coupling, 317 outer measure, 404 

pairwise independent, 42, 52, 68, 127 Parseval relation, 197 pedestrian delay, 214 period of a state, 308 permutable event, 179 _π_ - _λ_ theorem, 43, 402 Poisson distribution, 33 ch.f. 107 

convergence to, 147, 154 large deviations, 96 Poisson process defined, 155 on a measure space, 158, 159 thinning and compounding, 157 Pollaczek-Khintchine formula, 327 Polya’s criterion for ch.f. 118 Polya’s distribution, 112 Polya’s urn scheme, 241 polynomial approximation, 55 positive recurrent, 303 positive set, 412 predictable sequence, 234 probability measure, 1 probability space, 1 product space, 36 

Radon-Nikodym derivative, 222, 242 Radon-Nikodym theorem, 222, 416 random index c.l.t. 128 random matrices, 347 random permutations, 57, 130 increasing sequences in, 348 longest common subsequences, 343 random variable, 9 random vector, 14 random walk see also simple random walk defined, 179 on graphs, 298 on hypercube, 312 on trees, 317 range of, 343 recurrence and transience, 189 stationary measure, 296 symmetric, 181 ratio limit theorems, 313 record values, 69, 130 recurrent random walk, 190 recurrent state, 289 reflection principle, 201, 285 regular conditional probability, 230 renewal chain, 278, 292 renewal equation, 213 renewal measure, 209 renewal process alternating, 219 delayed, 209 stationary, 210 terminating, 214 renewal theorem, 216 Blackwell’s, 209 central limit theorem, 128 strong law, 75, 208 residual waiting time, 218 reversible measure, 297 Riemann-Lebesgue lemma, 23 rotation of the circle, 329, 331, 336 roulette, 125, 294 

St. Petersburg paradox, 62 Scheff´e’s theorem, 98 self-normalized sums, 128 semi-algebra, 3 sequence space, 275 Shannon’s theorem, 77 

_Index_ 

428 

shift on sequence space, 183 shuffling cards, 312 

supermartingale, 232 switching principle, 239 

_σ_ -algebra = _σ_ -field, 1 

_σ_ -field generated by collection of sets, 3 random variables, 14 _σ_ -finite measure, 4 signed measure, 412 simple function, 17 simple random walk exit distribution, 186, 294 exit time, 188, 272 ladder variables, 187 recurrence, 182, 294 returns to zero, 289 singular distribution, 12 Skorokhod’s representation, 383 slowly varying function, 161 Solovay’s theorem, 410 span of a lattice distribution, 142 stable laws characterization of, 166 ch.f, 164 convergence to, 161 stationary distribution, 296, 302 stationary measure, 296 stationary renewal process, 210 stationary sequence, 328 step function, 23 Stieltjes measure function, 3 Stieltjes moment problem, 123 Stirling’s formula, 94 stopping time, 182, 235, 365 Strassen’s invariance principle, 400 strong law of large numbers, 66, 73, 81 backwards martingale proof, 265 converse, 67 infinite mean, 84 in renewal theory, 75 strong Markov property, 285 of Brownian motion, 368 subadditive ergodic theorem, 342 submartingale, 232 superharmonic, 296 

tail _σ_ -field, 78 for Brownian motion, 364 for Markov chain, 314 terminating renewal process, 214 three series theorem, 80 converse, 130 tight sequence of distributions, 104, 174 total variation norm, 98, 148 transition probability, 274 dual, 298 transient random walk, 190 transient state, 289 triangular array, 56, 129 triangular distribution, 108 

uncorrelated random variables, 47, 54 unfair “fair" game, 64 uniform distribution, 11 ch.f. 108 uniform integrability, 228 upcrossing inequality, 235 

vague convergence, 103 variance, 32 

Wald’s equation, 185, 187 waiting for rare events, 97 weak convergence, 97, 173 a.s. representation of, 100 equivalent conditions, 102, 173 weak law of large numbers, 60, 61 for positive random variables, 64 for triangular arrays, 59 L[2] version, 55 Weyl’s equidistribution theorem, 336 Wiener’s maximal inequality, 335 Wright-Fisher model, 287 

zero-one laws Blumenthal’s, 362 Hewitt-Savage, 180, 266 Kolmogorov’s, 78 L´evy’s, 262 

