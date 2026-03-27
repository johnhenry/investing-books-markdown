INTERMEDIATE PROBABILITY 

Marc S. Paolella 

@WILEY 

E: T | 

## Intermediate Probability 

## A Computational Approach 

## Marc S. Paolella 

Swiss Banking Institute, University of Zurich, Switzerland 

J1807; +| @ WILEY|: 20075 

John Wiley & Sons, Ltd 

# Intermediate Probability 

## Intermediate Probability 

## A Computational Approach 

## Marc S. Paolella 

_Swiss Banking Institute, University of Zurich, Switzerland_ 

**==> picture [58 x 68] intentionally omitted <==**

Copyright  2007 

John Wiley & Sons Ltd, The Atrium, Southern Gate, Chichester, West Sussex PO19 8SQ, England 

Telephone (+44) 1243 779777 

Email (for orders and customer service enquiries): cs-books@wiley.co.uk Visit our Home Page on www.wileyeurope.com or www.wiley.com 

All Rights Reserved. No part of this publication may be reproduced, stored in a retrieval system or transmitted in any form or by any means, electronic, mechanical, photocopying, recording, scanning or otherwise, except under the terms of the Copyright, Designs and Patents Act 1988 or under the terms of a licence issued by the Copyright Licensing Agency Ltd, 90 Tottenham Court Road, London W1T 4LP, UK, without the permission in writing of the Publisher. Requests to the Publisher should be addressed to the Permissions Department, John Wiley & Sons Ltd, The Atrium, Southern Gate, Chichester, West Sussex PO19 8SQ, England, or emailed to permreq@wiley.co.uk, or faxed to (+44) 1243 770620. 

This publication is designed to provide accurate and authoritative information in regard to the subject matter covered. It is sold on the understanding that the Publisher is not engaged in rendering professional services. If professional advice or other expert assistance is required, the services of a competent professional should be sought. 

## _**Other Wiley Editorial Offices**_ 

John Wiley & Sons Inc., 111 River Street, Hoboken, NJ 07030, USA 

Jossey-Bass, 989 Market Street, San Francisco, CA 94103-1741, USA 

Wiley-VCH Verlag GmbH, Boschstr. 12, D-69469 Weinheim, Germany 

John Wiley & Sons Australia Ltd, 42 McDougall Street, Milton, Queensland 4064, Australia 

John Wiley & Sons (Asia) Pte Ltd, 2 Clementi Loop #02-01, Jin Xing Distripark, Singapore 129809 

John Wiley & Sons Canada Ltd, 6045 Freemont Blvd, Mississauga, Ontario, L5R 4J3, Canada 

Wiley also publishes its books in a variety of electronic formats. Some content that appears in print may not be available in electronic books. 

Anniversary Logo Design: Richard J. 

## _**Library of Congress Cataloging-in-Publication Data**_ 

Paolella, Marc S. Intermediate probability : a computational approach / Marc S. Paolella. 

p. cm. ISBN 978-0-470-02637-3 (cloth) 1. Distribution (Probability theory)–Mathematical models. 2. Probabilities. I. Title. QA273.6.P36 2007 519.2 – dc22 

2007020127 

## _**British Library Cataloguing in Publication Data**_ 

A catalogue record for this book is available from the British Library 

ISBN-13: 978-0-470-02637-3 

Typeset in 10/12 Times by Laserwords Private Limited, Chennai, India Printed and bound in Great Britain by Antony Rowe Ltd, Chippenham, Wiltshire This book is printed on acid-free paper responsibly manufactured from sustainable forestry in which at least two trees are planted for each one used for paper production. 

## **Chapter Listing** 

## **Preface** 

## **Part I Sums of Random Variables** 

- **1 Generating functions** 

- **2 Sums and other functions of several random variables** 

- **3 The multivariate normal distribution** 

## **Part II Asymptotics and Other Approximations** 

- **4 Convergence concepts** 

- **5 Saddlepoint approximations** 

- **6 Order statistics** 

## **Part III More Flexible and Advanced Random Variables** 

- **7 Generalizing and mixing** 

- **8 The stable Paretian distribution** 

- **9 Generalized inverse Gaussian and generalized hyperbolic distributions** 

- **10 Noncentral distributions** 

## **Appendix** 

## **A Notation and distribution tables** 

## **References Index** 

## **Contents** 

|**Preface**|**Preface**||**xi**|
|---|---|---|---|
|**Part I**||**Sums of Random Variables**|**1**|
|**1**|**Generating functions**||**3**|
||1.1|The moment generating function|3|
|||1.1.1<br>Moments and the m.g.f.|4|
|||1.1.2<br>The cumulant generating function|7|
|||1.1.3<br>Uniqueness of the m.g.f.|11|
|||1.1.4<br>Vector m.g.f.|14|
||1.2|Characteristic functions|17|
|||1.2.1<br>Complex numbers|17|
|||1.2.2<br>Laplace transforms|22|
|||1.2.3<br>Basic properties of characteristic functions|23|
|||1.2.4<br>Relation between the m.g.f. and c.f.|25|
|||1.2.5<br>Inversion formulae for mass and density functions|27|
|||1.2.6<br>Inversion formulae for the c.d.f.|36|
||1.3|Use of the fast Fourier transform|40|
|||1.3.1<br>Fourier series|40|
|||1.3.2<br>Discrete and fast Fourier transforms|48|
|||1.3.3<br>Applying the FFT to c.f. inversion|50|
||1.4|Multivariate case|53|
||1.5|Problems|55|
|**2**|**Sums and other functions of several random variables**||**65**|
||2.1|Weighted sums of independent random variables|65|
||2.2|Exact integral expressions for functions of two continuous random||
|||variables|72|



viii **Contents** 

||2.3|Approximating the mean and variance|85|
|---|---|---|---|
||2.4|Problems|90|
|**3**|**The multivariate normal distribution**||**97**|
||3.1|Vector expectation and variance|97|
||3.2|Basic properties of the multivariate normal|100|
||3.3|Density and moment generating function|106|
||3.4|Simulation and c.d.f. calculation|108|
||3.5|Marginal and conditional normal distributions|111|
||3.6|Partial correlation|116|
||3.7|Joint distribution of<br>_X_ and _S_2 for i.i.d. normal samples|119|
||3.8|Matrix algebra|122|
||3.9|Problems|124|
|**Part II**||**Asymptotics and Other Approximations**|**127**|
|**4**|**Convergence concepts**||**129**|
||4.1|Inequalities for random variables|130|
||4.2|Convergence of sequences of sets|136|
||4.3|Convergence of sequences of random variables|142|
|||4.3.1<br>Convergence in probability|142|
|||4.3.2<br>Almost sure convergence|145|
|||4.3.3<br>Convergence in _r_-mean|150|
|||4.3.4<br>Convergence in distribution|153|
||4.4|The central limit theorem|157|
||4.5|Problems|163|
|**5**|**Saddlepoint approximations**||**169**|
||5.1|Univariate|170|
|||5.1.1<br>Density saddlepoint approximation|170|
|||5.1.2<br>Saddlepoint approximation to the c.d.f.|175|
|||5.1.3<br>Detailed illustration: the normal–Laplace sum|179|
||5.2|Multivariate|184|
|||5.2.1<br>Conditional distributions|184|
|||5.2.2<br>Bivariate c.d.f. approximation|186|
|||5.2.3<br>Marginal distributions|189|
||5.3|The hypergeometric functions 1_F_1 and 2_F_1|193|
||5.4|Problems|198|



**Contents** ix 

|**6**|**Order statistics**|**Order statistics**|**203**|
|---|---|---|---|
||6.1|Distribution theory for i.i.d. samples|204|
|||6.1.1<br>Univariate|204|
|||6.1.2<br>Multivariate|210|
|||6.1.3<br>Sample range and midrange|215|
||6.2|Further examples|219|
||6.3|Distribution theory for dependent samples|230|
||6.4|Problems|231|
|**Part III**<br>**More Flexible and Advanced Random Variables**|||**237**|
|**7**|**Generalizing and mixing**||**239**|
||7.1|Basic methods of extension|239|
|||7.1.1<br>Nesting and generalizing constants|240|
|||7.1.2<br>Asymmetric extensions|244|
|||7.1.3<br>Extension to the real line|247|
|||7.1.4<br>Transformations|249|
|||7.1.5<br>Invention of fexible forms|252|
||7.2|Weighted sums of independent random variables|254|
||7.3|Mixtures|254|
|||7.3.1<br>Countable mixtures|255|
|||7.3.2<br>Continuous mixtures|258|
||7.4|Problems|269|
|**8**|**The **|**stable Paretian distribution**|**277**|
||8.1|Symmetric stable|277|
||8.2|Asymmetric stable|281|
||8.3|Moments|287|
|||8.3.1<br>Mean|287|
|||8.3.2<br>Fractional absolute moment proof I|288|
|||8.3.3<br>Fractional absolute moment proof II|293|
||8.4|Simulation|296|
||8.5|Generalized central limit theorem|297|
|**9**|**Generalized inverse Gaussian and generalized hyperbolic distributions**||**299**|
||9.1|Introduction|299|
||9.2|The modifed Bessel function of the third kind|300|
||9.3|Mixtures of normal distributions|303|



x **Contents** 

||9.3.1|Mixture mechanics|303|
|---|---|---|---|
||9.3.2|Moments and generating functions|304|
|9.4|The generalized inverse Gaussian distribution||306|
||9.4.1|Defnition and general formulae|306|
||9.4.2|The subfamilies of the GIG distribution family|308|
|9.5|The generalized hyperbolic distribution||315|
||9.5.1|Defnition, parameters and general formulae|315|
||9.5.2|The subfamilies of the GHyp distribution family|317|
||9.5.3|Limiting cases of GHyp|327|
|9.6|Properties of the GHyp distribution family||328|
||9.6.1|Location–scale behaviour of GHyp|328|
||9.6.2|The parameters of GHyp|329|
||9.6.3|Alternative parameterizations of GHyp|330|
||9.6.4|The shape triangle|332|
||9.6.5|Convolution and infnite divisibility|336|
|9.7|Problems||338|
|**10 Noncentral **||**distributions**|**341**|
|10.1|Noncentral chi-square||341|
||10.1.1|Derivation|341|
||10.1.2|Moments|344|
||10.1.3|Computation|346|
||10.1.4|Weighted sums of independent central _χ_2 random variables|347|
||10.1.5|Weighted sums of independent _χ_2 _(ni, θi)_ random variables|351|
|10.2|Singly|and doubly noncentral F|357|
||10.2.1|Derivation|357|
||10.2.2|Moments|358|
||10.2.3|Exact computation|360|
||10.2.4|Approximate computation methods|363|
|10.3|Noncentral beta||369|
|10.4|Singly|and doubly noncentral _t_|370|
||10.4.1|Derivation|371|
||10.4.2|Saddlepoint approximation|378|
||10.4.3|Moments|381|
|10.5|Saddlepoint uniqueness for the doubly noncentral F||382|
|10.6|Problems||384|
|**A Notation and distribution tables**|||**389**|
|**References**|||**401**|
|**Index**|||**413**|



## **Preface** 

This book is a sequel to Volume I, _Fundamental Probability: A Computational Approach_ (2006), http://www.wiley.com/WileyCDA/WileyTitle/productCd-04 70025948.html, which covered the topics typically associated with a first course in probability at an undergraduate level. This volume is particularly suited to beginning graduate students in statistics, finance and econometrics, and can be used independently of Volume I, although references are made to it. For example, the third equation of Chapter 2 in Volume I is referred to as (I.2.3), whereas (2.3) means the third equation of Chapter 2 of the present book. Similarly, a reference to Section I.2.3 means Section 3 of Chapter 2 in Volume I. 

The presentation style is the same as that in Volume I. In particular, computational aspects are incorporated throughout. Programs in Matlab are given for all computations in the text, and the book’s website will provide these programs, as well as translations in the R language. Also, as in Volume I, emphasis is placed on solving more practical and challenging problems than is often done in such a course. As a case in point, Chapter 1 emphasizes the use of characteristic functions for calculating the density and distribution of random variables by way of (i) numerically computing the integrals involved in the inversion formulae, and (ii) the use of the fast Fourier transform. As many students may not be comfortable with the required mathematical machinery, a stand-alone introduction to complex numbers, Fourier series and the discrete Fourier transform are given as well. 

The remaining chapters, in brief, are as follows. 

Chapter 2 uses the tools developed in Chapter 1 to calculate the distribution of sums of random variables. I start with the usual, algebraically trivial examples using the moment generating function (m.g.f.) of independent and identically distributed (i.i.d) random variables (r.v.s), such as gamma and Bernoulli. More interesting and useful, but less commonly discussed, is the question of how to compute the distribution of a sum of independent r.v.s when the resulting m.g.f. is not ‘recognizable’, e.g., a sum of independent gamma r.v.s with different scale parameters, or the sum of binomial r.v.s with differing values of _p_ , or the sum of independent normal and Laplace r.v.s. 

Chapter 3 presents the multivariate normal distribution. Along with numerous examples and detailed coverage of the standard topics, computational methods for calculating the c.d.f. of the bivariate case are discussed, as well as partial correlation, 

xii **Preface** 

which is required for understanding the partial autocorrelation function in time series analysis. 

Chapter 4 is on asymptotics. As some of this material is mathematically more challenging, the emphasis is on providing careful and highly detailed proofs of basic results and as much intuition as possible. 

Chapter 5 gives a basic introduction to univariate and multivariate saddlepoint approximations, which allow us to quickly and accurately invert the m.g.f. of sums of independent random variables without requiring the numerical integration (and occasional numeric problems) associated with the inversion formulae. The methods complement those developed in Chapters 1 and 2, and will be used extensively in Chapter 10. The beauty, simplicity, and accuracy of this method are reason enough to discuss it, but its applicability to such a wide range of topics is what should make this methodology as much of a standard topic as is the central limit theorem. Much of the section on multivariate saddlepoint methods was written by my graduate student and fellow researcher, Simon Broda. 

Chapter 6 deals with order statistics. The presentation is quite detailed, with numerous examples, as well as some results which are not often seen in textbooks, including a brief discussion of order statistics in the non-i.i.d. case. 

Chapter 7 is somewhat unique and provides an overview on how to help ‘classify’ some of the hundreds of distributions available. Of course, not all methods can be covered, but the ideas of nesting, generalizing, and asymmetric extensions are introduced. Mixture distributions are also discussed in detail, leading up to derivation of the variance–gamma distribution. 

Chapter 8 is about the stable Paretian distribution, with emphasis on its computation, basic properties, and uses. With the unprecedented growth of it in applications (due primarily to its computational complexity having been overcome), this should prove to be a useful and timely topic well worth covering. Sections 8.3.2 and 8.3.3 were written together with my graduate student and fellow researcher, Yianna Tchopourian. 

Chapter 9 is dedicated to the (generalized) inverse Gaussian and (generalized) hyperbolic distributions, and their connections. In addition to being mathematically intriguing, they are well suited for modelling a wide variety of phenomena. The author of this chapter, and all its problems and solutions, is my academic colleague Walther Paravicini. 

Chapter 10 provides a quite detailed account of the singly and doubly noncentral F, _t_ and beta distributions. For each, several methods for the exact calculation of the distribution are provided, as well as discussion of approximate methods, most notably the saddlepoint approximation. 

The Appendix contains a list of tables, including those for abbreviations, special functions, general notation, generating functions and inversion formulae, distribution naming conventions, distributional subsets (e.g., _χ_[2] ⊆ Gam and N ⊆ S _α_ S), Student’s _t_ generalizations, noncentral distributions, relationships among major distributions, and mixture relationships. 

As in Volume I, the examples are marked with symbols to designate their relative importance, with ⊖, ⊚ and ⊛ indicating low, medium and high importance, respectively. Also as in Volume I, there are many exercises, and they are furnished with stars to indicate their difficulty and/or amount of time required for solution. Solutions to all exercises, in full detail, are available for instructors, as are lecture notes for beamer 

**Preface** xiii 

presentation. As discussed in the Preface to Volume I, _not everything in the text is supposed to be (or could be) covered in the classroom._ I prefer to use lecture time for discussing the major results and letting students work on some problems (algebraically and with a computer), leaving some derivations and examples for reading outside of the classroom. 

The companion website for the book is http://www.wiley.com/go/ intermediate. 

## **ACKNOWLEDGEMENTS** 

I am indebted to Ronald Butler for teaching and working with me on several saddlepoint approximation projects, including work on the doubly noncentral F distribution, the results of which appear in Chapter 10. The results on the saddlepoint approximation for the doubly noncentral _t_ distribution represent joint work with Simon Broda. As mentioned above, Simon also contributed greatly to the section on multivariate saddlepoint methods. He has also devised some advanced exercises in Chapters 1 and 10, programmed Pan’s (1968) method for calculating the distribution of a weighted sum of independent, central _χ_[2] r.v.s (see Section 10.1.4), and has proofread numerous sections of the book. Besides helping to write the technical sections in Chapter 8, Yianna Tchopourian has proofread Chapter 4 and singlehandedly tracked down the sources of all the quotes I used in this book. This book project has been significantly improved because of their input and I am extremely greatful for their help. 

It is through my time as a student of, and my later joint work and common research ideas with, Stefan Mittnik and Svetlozar (Zari) Rachev that I became aware of the usefulness and numeric tractability via the fast Fourier transform of the stable Paretian distribution (and numerous other fields of knowledge in finance and statistics). I wish to thank them for their generosity, friendship and guidance over the last decade. 

As already mentioned, Chapter 9 was written by Walther Paravicini, and he deserves all the credit for the well-organized presentation of this interesting and nontrivial subject matter. Furthermore, Walther has proofread the entire book and made substantial suggestions and corrections for Chapter 1, as well as several hundred comments and corrections in the remaining chapters. I am highly indebted to Walther for his substantial contribution to this book project. 

One of my goals with this project was to extend the computing platform from Matlab to the R language, so that students and instructors have the choice of which to use. I wish to thank Sergey Goriatchev, who has admirably done the job of translating all the Matlab programs appearing in Volume I into the R language; those for the present volume are in the works. The Matlab and R code for both books will appear on the books’ web pages. 

Finally, I thank the editorial team Susan Barclay, Kelly Board, Richard Leigh, Simon Lightfoot, and Kathryn Sharples at John Wiley & Sons, Ltd for making this project go as smoothly and pleasantly as possible. A special thank-you goes to my copy editor, Richard Leigh, for his in-depth proofreading and numerous suggestions for improvement, not to mention the masterful final appearance of the book. 

## **PART I** 

## SUMS OF RANDOM VARIABLES 

## _**1**_ Z 

## **Generating functions** 

The shortest path between two truths in the real domain passes through the complex domain. (Jacques Hadamard) 

There are various integrals of the form 

**==> picture [248 x 25] intentionally omitted <==**

which are often of great value for studying r.v.s. For example, taking _g(n, x)_ = _x[n]_ and _g(n, x)_ = | _x_ | _[n]_ , for _n_ ∈ N, give the algebraic and absolute moments, respectively, while _g(n, x)_ = _x_ [ _n_ ] = _x(x_ − 1 _)_ · · · _(x_ − _n_ + 1 _)_ yields the factorial moments of _X_ , which are of use for lattice r.v.s. Also important (if not essential) for working with lattice distributions with nonnegative support is the _probability generating function_ , obtained ∞ by taking _g(t, x)_ = _t[x]_ in (1.1), i.e., P _X(t)_ := _x_ =0 _[t][x][p][x]_[,][where] _[p][x]_[=][ Pr] _[(X]_[=] _[ x)]_[.][1] 

For our purposes, we will concentrate on the use of the two forms _g(t, x)_ = exp _(tx)_ and _g(t, x)_ = exp _(itx )_ , which are not only applicable to both discrete and continuous r.v.s, but also, as we shall see, of enormous theoretical and practical use. 

## **1.1 The moment generating function** ee 

The _moment generating function_ (m.g.f.), of random variable _X_ is the function M _X_ : R X≥0 (where X is the extended real line) given by _t_ E e _[tX]_ . The m.g.f. M _X_ is said to exist if it is finite on a neighbourhood of zero, i.e., if there is an _h >_ 0 such that, ∀ _t_ ∈ _(_ − _h, h)_ , M _X(t) <_ ∞. If M _X_ exists, then the largest (open) interval _I_ 

> 1 Probability generating functions arise ubiquitously in the study of stochastic processes (often the ‘next course’ after an introduction to probability such as this). There are numerous books, at various levels, on stochastic processes; three highly recommended ‘entry-level’ accounts which make generous use of probability generating functions are Kao (1996), Jones and Smith (2001), and Stirzaker (2003). See also Wilf (1994) for a general account of generating functions. 

>  2007 John Wiley & Sons, Ltd 

_Intermediate Probability: A Computational Approach_ M. Paolella 

4 **Generating functions** 

around zero such that M _X(t) <_ ∞ for _t_ ∈ _I_ is referred to as the _convergence strip (of the m.g.f.) of X_ . 

## **1.1.1 Moments and the m.g.f.** 

A fundamental result is that, if M _X_ exists, then all positive moments of _X_ exist. This is worth emphasizing: 

**==> picture [280 x 26] intentionally omitted <==**

To prove (1.2), let _r_ be an arbitrary positive (real) number, and recall that lim _x_ →∞ _x[r] /_ e _[x]_ = 0, as shown in (I.7.3) and (I.A.36). This implies that, ∀ _t_ ∈ R \ 0, lim _x_ →∞ _x[r] /_ e[|] _[tx]_[|] = 0. Choose an _h >_ 0 such that _(_ − _h, h)_ is in the convergence strip of _X_ , and a value _t_ such that 0 _< t < h_ (so that E[�] e _[tX]_[�] and E[�] e[−] _[tX]_[�] are finite). Then there must exist an _x_ 0 such that | _x_ | _[r] <_ e[|] _[tx]_[|] for | _x_ | _> x_ 0. For | _x_ | ≤ _x_ 0, there exists a finite constant _K_ 0 such that | _x_ | _[r] < K_ 0e[|] _[tx]_[|] . Thus, there exists a _K_ such that | _x_ | _[r] < K_ e[|] _[tx]_[|] for all _x_ , so that, from the inequality-preserving nature of expectation (see Section I.4.4.2), E �| _X_ | _r_ � ≤ _K_ E �e[|] _[tX]_[|][�] . Finally, from the trivial identity e[|] _[tx]_[|] ≤ e _[tx]_ + e[−] _[tx]_ and the linearity of the expectation operator, E �e[|] _[tX]_[|][�] ≤ E �e _[tX]_[�] + E �e[−] _[tX]_[�] _<_ ∞, showing that E �| _X_ | _r_ � is finite. 

_**Remark**_ **:** This previous argument also shows that, if the m.g.f. of _X_ is finite on the interval _(_ − _h, h)_ for some _h >_ 0, then so is the m.g.f. of r.v. | _X_ | on the same neighbourhood. Let | _t_ | _< h_ , so that E[�] e _[t]_[|] _[X]_[|][�] is finite, and let _k_ ∈ N ∪ 0. From the Taylor series of e _[x]_ , it follows that 0 ≤| _tX_ | _[k] /k_ ! ≤ e[|] _[tX]_[|] , implying E �| _tX_ | _[k]_[�] ≤ _k_ ! E �e[|] _[tX]_[|][�] _<_ ∞. Moreover, for all _N_ ∈ N, 

**==> picture [304 x 32] intentionally omitted <==**

so that 

**==> picture [166 x 30] intentionally omitted <==**

and the infinite series converges absolutely. Now, as |E[�] _(tX)[k]_[�] | ≤ E[�] | _tX_ | _[k]_[�] _<_ ∞, it follows that the series[�][∞] _k_ =0[E] � _(tX)[k]_[�] _/k_ ! also converges. As[�][∞] _k_ =0 _[(tX)][k][/k]_[! converges] pointwise to e _[tX]_ , and |e _[tX]_ | ≤ e[|] _[tX]_[|] , the dominated convergence theorem applied to the integral of the expectation operator implies 

**==> picture [136 x 32] intentionally omitted <==**

**1.1 The moment generating function** 5 

That is, 

**==> picture [292 x 31] intentionally omitted <==**

which is important for the next result. 

**==> picture [9 x 8] intentionally omitted <==**

It can be shown that termwise differentiation of (1.3) is valid, so that the _j_ th derivative with respect to _t_ is 

**==> picture [319 x 70] intentionally omitted <==**

or 

**==> picture [96 x 20] intentionally omitted <==**

**==> picture [218 x 32] intentionally omitted <==**

In general, if M _Z(t)_ is the m.g.f. of r.v. _Z_ and _X_ = _µ_ + _σZ_ , then it is easy to show that 

**==> picture [279 x 13] intentionally omitted <==**

The next two examples illustrates the computation of the m.g.f. in a discrete and continuous case, respectively. 

⊖ _**Example 1.1**_ Let _X_ ∼ DUnif _(θ)_ with p.m.f. _fX (x_ ; _θ)_ = _θ_[−][1] I{1 _,_ 2 _,...,θ_ } _(x)_ . The m.g.f. of _X_ is 

**==> picture [125 x 32] intentionally omitted <==**

so that 

**==> picture [261 x 33] intentionally omitted <==**

6 **Generating functions** 

and 

**==> picture [319 x 32] intentionally omitted <==**

from which it follows that 

**==> picture [295 x 27] intentionally omitted <==**

recalling (I.4.40). More generally, letting _X_ ∼ DUnif _(θ_ 1 _, θ_ 2 _)_ with p.d.f. _fX (x_ ; _θ_ 1 _, θ_ 2 _)_ = _(θ_ 2 − _θ_ 1 + 1 _)_[−][1] I{ _θ_ 1 _,θ_ 1+1 _,...,θ_ 2} _(x)_ , 

**==> picture [268 x 22] intentionally omitted <==**

which can be shown directly using the m.g.f., or by simple symmetry arguments. ■ 

⊖ _**Example 1.2**_ Let _U_ ∼ Unif _(_ 0 _,_ 1 _)_ . Then, 

**==> picture [208 x 27] intentionally omitted <==**

rule, 

**==> picture [203 x 26] intentionally omitted <==**

The Taylor series expansion of M _U(t)_ around zero is 

**==> picture [290 x 31] intentionally omitted <==**

so that, from (1.3), 

**==> picture [258 x 14] intentionally omitted <==**

In particular, 

**==> picture [222 x 23] intentionally omitted <==**

Of course, (1.6) could have been derived with much less work and in more generality, as 

**==> picture [200 x 26] intentionally omitted <==**

**1.1 The moment generating function** 7 

For _X_ ∼ Unif _(a, b)_ , write _X_ = _U (b_ − _a)_ + _a_ so that, from the binomial theorem and (1.6), 

**==> picture [303 x 31] intentionally omitted <==**

where the last equality is given in (I.1.57). Alternatively, we can use the location–scale relationship (1.5) with _µ_ = _a_ and _σ_ = _b_ − _a_ to get 

**==> picture [185 x 26] intentionally omitted <==**

Then, with _j_ = _i_ − 1 and _t_ ̸= 0, 

**==> picture [274 x 71] intentionally omitted <==**

which, from (1.3), yields the result in (1.7). 

■ 

## **1.1.2 The cumulant generating function** 

The _cumulant generating function_ (c.g.f.), is as 

**==> picture [229 x 23] intentionally omitted <==**

The terms _κi_ in the series expansion K _X(t)_ =[�][∞] _r_ =0 _[κ][r][t][r][/r]_[!][are][referred][to][as][the] _cumulants_ of _X_ , so that the _i_ th derivative of K _X(t)_ evaluated at _t_ = 0 is _κi_ , i.e., 

**==> picture [72 x 20] intentionally omitted <==**

It is straightforward to show that 

**==> picture [305 x 26] intentionally omitted <==**

(see Problem 1.1), with higher-order terms given in Stuart and Ord (1994, Section 3.14). 

⊛ _**Example 1.3**_ From Problem I.7.17, the m.g.f. of _X_ ∼ N � _µ, σ_[2][�] is given by 

**==> picture [293 x 25] intentionally omitted <==**

8 **Generating functions** 

Thus, 

K _X_[′] _[(t)]_[ =] _[ µ]_[ +] _[ σ]_[ 2] _[t,]_ E [ _X_ ] = K _X_[′] _[(]_[0] _[)]_[ =] _[ µ,]_ K _X_[′′] _[(t)]_[ =] _[ σ]_[ 2] _[,]_ V _(X)_ = K _X_[′′] _[(]_[0] _[)]_[ =] _[ σ]_[ 2] _[,]_ 

and K _[(i)] X[(t)]_[ =][ 0] _[,][i]_[≥][3,][so][that] _[µ]_[3][=][ 0][and] _[µ]_[4][=] _[ κ]_[4][ +][ 3] _[µ]_[2] 2[=][ 3] _[σ]_[ 4][,][as][also][determined] directly in Example I.7.3. This also shows that _X_ has skewness _µ_ 3 _/µ_[3] 2 _[/]_[2] = 0 and kurtosis _µ_ 4 _/µ_[2] 2[=][ 3.] ■ 

⊚ _**Example 1.4**_ For _X_ ∼ Poi _(λ)_ , 

**==> picture [291 x 51] intentionally omitted <==**

As K _[(r)] X[(t)]_[ =] _[ λ]_[e] _[t]_[for] _[r]_[≥][1,][it][follows][that][E][ [] _[X]_[]][ =][K] _X_[ ′] _[(t)]_ �� _t_ =0[=] _[ λ]_[and][V] _[ (X)]_[ =] K[′′][This][calculation][should][be][compared][with][that][in][(I.4.34).][Once][the] _X[(t)]_ �� _t_ =0[=] _[ λ]_[.] m.g.f. is available, higher moments are easily obtained, in particular, 

**==> picture [186 x 15] intentionally omitted <==**

and 

**==> picture [248 x 14] intentionally omitted <==**

as _λ_ →∞. That is, as _λ_ increases, the skewness and kurtosis of a Poisson random variable tend towards the skewness and kurtosis of a normal random variable. ■ 

⊚ _**Example 1.5**_ For _X_ ∼ Gam _(a, b)_ , the m.g.f. is, with _y_ = _x (b_ − _t)_ , 

**==> picture [309 x 75] intentionally omitted <==**

From this, 

**==> picture [304 x 91] intentionally omitted <==**

or, more easily, with K _X(t)_ = _a (_ ln _b_ − ln _(b_ − _t))_ , (1.9) implies 

**1.1 The moment generating function** 9 

and 

**==> picture [231 x 28] intentionally omitted <==**

Similarly, 

**==> picture [114 x 23] intentionally omitted <==**

i.e., _µ_ 4 = _κ_ 4 + 3 _µ_[2] 2[=][ 3] _[a (]_[2][ +] _[ a) /b]_[4][,][so][that][the][skewness][and][kurtosis][are] 

**==> picture [335 x 31] intentionally omitted <==**

These converge to 0 and 3, respectively, as _a_ increases. 

**==> picture [9 x 8] intentionally omitted <==**

⊖ _**Example 1.6**_ From density (I.7.51), the m.g.f. of a location-zero, scale-one logistic random variable is (with _y_ =[�] 1 + e[−] _[x]_[�][−][1] ), for | _t_ | _<_ 1, 

**==> picture [285 x 74] intentionally omitted <==**

If, in addition, _t_ ̸= 0, the m.g.f. can also be expressed as 

**==> picture [257 x 21] intentionally omitted <==**

where the second identity is _Euler’s reflection formula_ .[2] 

**==> picture [9 x 8] intentionally omitted <==**

For certain problems, the m.g.f. can be expressed recursively, as the next example shows. 

- ⊖ _**Example 1.7**_ Let _Nm_ ∼ Consec _(m, p)_ , i.e., _Nm_ is the random number of Bernoulli trials, each with success probability _p_ , which need to be conducted until _m_ successes in a row occur. The mean of _Nm_ was computed in Example I.8.13 and the variance 

> 2 Andrews, Askey and Roy (1999, pp. 9–10) provide four different methods for proving Euler’s reflection formula; see also Jones (2001, pp. 217–18), Havil (2003, p. 59), or Schiff (1999, p. 174). As an aside, from (1.14) with _t_ = 1 _/_ 2, it follows that _�(_ 1 _/_ 2 _)_ =[√] _π_ . 

10 **Generating functions** 

and m.g.f. in Problem I.8.13. In particular, from (I.8.52), with M _m(t)_ := M _Nm(t)_ and _q_ = 1 − _p_ , 

**==> picture [237 x 25] intentionally omitted <==**

This can be recursively evaluated with M1 _(t)_ = _p_ e _[t] /_ �1 − _q_ e _[t]_[�] for _t_ ̸= − ln _(_ 1 − _p)_ , from the geometric distribution. Example 1.20 below illustrates how to use (1.15) to obtain the p.m.f. Problem 1.10 uses (1.15) to compute E [ _Nm_ ]. ■ 

Calculation of the m.g.f. can also be useful for determining the expected value of particular functions of random variables, as illustrated next. 

⊖ _**Example 1.8**_ To determine E [ ln _X_ ] when _X_ ∼ _χv_[2][,][we][could][try][to][directly][inte-] grate, i.e., 

**==> picture [287 x 25] intentionally omitted <==**

but this seems to lead nowhere. Note instead that the m.g.f. of _Z_ = ln _X_ is 

**==> picture [267 x 25] intentionally omitted <==**

or, with _y_ = _x/_ 2, 

**==> picture [250 x 27] intentionally omitted <==**

Then, with d2 _[t] /_ d _t_ = 2 _[t]_ ln 2, 

**==> picture [243 x 25] intentionally omitted <==**

and 

**==> picture [258 x 26] intentionally omitted <==**

Having seen the answer, the integral (1.16) is easy; differentiating _�(ν/_ 2 _)_ with respect to _ν/_ 2, using (I.A.43), and setting _y_ = 2 _x_ , 

**==> picture [287 x 101] intentionally omitted <==**

giving E [ ln _X_ ] = _�_[′] _(v/_ 2 _) / �(v/_ 2 _)_ + ln 2. 

■ 

**1.1 The moment generating function** 

11 

## **1.1.3 Uniqueness of the m.g.f.** 

Under certain conditions, the m.g.f. uniquely determines or _characterizes_ the distribution. To be more specific, we need the concept of equality in distribution: Let r.v.s _X_ and _Y_ be defined on the (induced) probability space {R _, B,_ Pr _(_ · _)_ }, where _B_ is the Borel _σ_ -field generated by the collection of intervals _(a, b_ ], _a, b_ ∈ R. Then _X_ and _Y_ are said to be _equal in distribution_ , written _X_ = _[d] Y_ , if 

**==> picture [253 x 10] intentionally omitted <==**

The uniqueness result states that for r.v.s _X_ and _Y_ and some _h >_ 0, 

**==> picture [265 x 14] intentionally omitted <==**

See Section 1.2.4 below for some insight into why this result is true. As a concrete example, if the m.g.f. of an r.v. _X_ is the same as, say, that of an exponential r.v., then one can conclude that _X_ is exponentially distributed. 

A similar notion applies to sequences of r.v.s, for which we need the concept of convergence in distribution, For a sequence of r.v.s _Xn_ , _n_ = 1 _,_ 2 _, . . ._ , we say that _Xn d converges in distribution_ to _X_ , written _Xn_ → _X_ , if _FXn(x)_ → _FX(x)_ as _n_ →∞, for all points _x_ such that _FX(x)_ is continuous. Section 4.3.4 provides much more detail. It is important to note that if _FX_ is continuous, then it need not be the case that the _FXn_ are continuous. 

If _Xn_ converges in distribution to a random variable which is, say, normally dis- _d_ tributed, we will write _Xn_ → N _(_ · _,_ · _)_ , where the mean and variance of the specified nor- _d_ mal distribution are constants, and do not depend on _n_ . Observe that _Xn_ → N � _µ, σ_[2][�] implies that, for _n_ sufficiently large, the distribution of _Xn_ can be adequately approxapp imated by that of a N � _µ, σ_[2][�] random variable. We will denote this by writing _Xn_ ∼ N[�] _µ, σ_[2][�] . This notation also allows the right-hand-side (r.h.s.) variable to depend on app _n_ ; for example, we will write _Sn_ ∼ N _(n, n)_ to indicate that, as _n_ increases, the distribution of _Sn_ can be adequately approximated by a N _(n, n)_ random variable. In this case, we cannot write _Sn_ → _d_ N _(n, n)_ , but it is true that _n_ −1 _/_ 2 _(Sn_ − _n)_ → _d_ N _(_ 0 _,_ 1 _)_ . We are now ready to state the convergence result for m.g.f.s. Let _Xn_ be a sequence of r.v.s such that the corresponding m.g.f.s M _Xn(t)_ exist for | _t_ | _< h_ , for some _h >_ 0, and all _n_ ∈ N. If _X_ is a random variable whose m.g.f. M _X(t)_ exists for | _t_ | ≤ _h_ 1 _< h d_ for some _h_ 1 _>_ 0 and M _Xn(t)_ → M _X(t)_ as _n_ →∞ for | _t_ | _< h_ 1, then _Xn_ → _X_ . This convergence result also applies to the c.g.f. (1.8). 

- ⊖ _**Example 1.9**_ 

( **a** ) Let _Xn_ , _n_ = 1 _,_ 2 _, . . ._ , be a sequence of r.v.s such that _Xn_ ∼ Bin _(n, pn)_ , with _n pn_ = _λ/n_ , for some constant value _λ_ ∈ R _>_ 0, so that M _Xn(t)_ = � _pn_ e _[t]_ + 1 − _pn_ � (see Problem 1.4), or 

**==> picture [214 x 26] intentionally omitted <==**

12 **Generating functions** 

For all _h >_ 0 and | _t_ | _< h_ , lim _n_ →∞ M _Xn(t)_ = exp � _λ_ �e _[t]_ − 1�� = M _P(t)_ , where _P_ ∼ _d_ Poi _(λ)_ . That is, _Xn_ → Poi _(λ)_ . Informally speaking, the binomial distribution with increasing _n_ and decreasing _p_ , such that _np_ is a constant, approaches a Poisson distribution. This was also shown in Chapter I.4 by using the p.m.f. of a binomial random variable. ( **b** ) Let _Pλ_ ∼ Poi _(λ)_ , _λ_ ∈ R _>_ 0, and _Yλ_ = _(Pλ_ − _λ) /_ √ _λ_ . From (1.5), M _Yλ(t)_ = exp _λ_ e _[t/]_ √ _λ_ − 1 − _t_ √ _λ ._ � � � � 

Writing 

**==> picture [168 x 24] intentionally omitted <==**

we see that 

**==> picture [149 x 27] intentionally omitted <==**

or lim _λ_ →∞ M _Yλ(t)_ = exp � _t_[2] _/_ 2�, which is the m.g.f. of a standard normal random vari- _d_ able. That is, _Yλ_ → N _(_ 0 _,_ 1 _)_ as _λ_ →∞. This should not be too surprising in light of the skewness and kurtosis results of Example 1.4. ( **c** ) Let _Pλ_ ∼ Poi _(λ)_ with _λ_ ∈ N, and _Yλ_ = _(Pλ_ − _λ) /_ √ _λ_ . Then 

**==> picture [325 x 26] intentionally omitted <==**

From the result in part ( **b** ) above, the limiting distribution of _Yλ_ is standard normal, motivating the conjecture that 

**==> picture [289 x 25] intentionally omitted <==**

where ≈ means that, as _λ_ →∞, the ratio of the two sides approaches unity. To informally verify (1.19), Figure 1.1 plots the relative percentage error (RPE), 100 _(p_ 2 _,λ_ − _p_ 1 _,λ)/p_ 1 _,λ_ , on a log scale, as a function of _λ_ . 

The mean value theorem (Section I.A.2.2.2) implies the existence of an _xλ_ ∈ �− _λ_[−][1] _[/]_[2] _,_ 0� such that 

**==> picture [173 x 29] intentionally omitted <==**

**==> picture [279 x 49] intentionally omitted <==**

**1.1 The moment generating function** 13 

**==> picture [216 x 172] intentionally omitted <==**

**----- Start of picture text -----**<br>
−10 [−][4]<br>−10 [−][3]<br>−10 [−][2]<br>−10 [−][1]<br>−10 [0]<br>−10 [1]<br>0 1 2 3 4 5<br>x 10 [4]<br>**----- End of picture text -----**<br>


**Figure 1.1** The relative percentage error of (1.19) as a function of _λ_ 

Combining these results yields 

**==> picture [70 x 26] intentionally omitted <==**

or, rearranging, _λ_ ! ≈ √2 _πλ[λ]_[+][1] _[/]_[2] e[−] _[λ]_ . We understand this to mean that, for large _λ_ , _λ_ ! can be accurately approximated by the r.h.s. quantity, which is Stirling’s approximation. ■ 

- ⊖ _**Example 1.10**_ 

( **a** ) Let _b >_ 0 be a value and, for any _a >_ 0, let _Xa_ ∼ Gam _(a, b)_ and _Ya_ = _(Xa_ − _a/b) /_ � _a/b_[2] . Then, for _t < a_[1] _[/]_[2] , 

**==> picture [228 x 26] intentionally omitted <==**

**==> picture [238 x 13] intentionally omitted <==**

**==> picture [126 x 30] intentionally omitted <==**

so that 

**==> picture [196 x 24] intentionally omitted <==**

_d_ app and lim _a_ →∞ K _Ya(t)_ = _t_[2] _/_ 2. Thus, as _a_ →∞, _Ya_ → N _(_ 0 _,_ 1 _)_ , or, for large _a_ , _Xa_ ∼ N � _a/b, a/b_[2][�] . Again, recall the skewness and kurtosis results of Example 1.5. 

14 **Generating functions** 

app ( **b** ) Now let _Sn_ ∼ Gam _(n,_ 1 _)_ for _n_ ∈ N, so that, for large _n_ , _Sn_ ∼ N _(n, n)_ . The definition of convergence in distribution, and the continuity of the c.d.f. of _Sn_ and that of its limiting distribution, informally suggest the limiting behaviour of the p.d.f. of _Sn_ , i.e., 

**==> picture [248 x 32] intentionally omitted <==**

Choosing _s_ = _n_ leads to _�(n_ + 1 _)_ = _n_ ! ≈ √2 _π (n_ + 1 _)[n]_[+][1] _[/]_[2] exp _(_ − _n_ − 1 _)_ . From (I.A.46), lim _n_ →∞ _(_ 1 + _λ/n)[n]_ = e _[λ]_ , so 

**==> picture [204 x 27] intentionally omitted <==**

and substituting this into the previous expression for _n_ ! yields Stirling’s approximation _n_ ! ≈ √2 _π n[n]_[+][1] _[/]_[2] e[−] _[n]_ . ■ 

## **1.1.4 Vector m.g.f.** 

Analogous to the univariate case, the (joint) m.g.f. of the vector **X** = _(X_ 1 _, . . . , Xn)_ is defined as 

**==> picture [154 x 13] intentionally omitted <==**

and exists if the expectation is finite on an open rectangle of **0** in R _[n]_ , i.e., if there is a _ε >_ 0 such that E[e **[t]**[′] **[X]** ] is finite for all **t** such that | _ti_ | _< ε_ for _i_ = 1 _, . . . , n_ . As in the univariate case, if the joint m.g.f. exists, then it characterizes the distribution of **X** and, thus, all the marginals as well. In particular, 

**==> picture [280 x 14] intentionally omitted <==**

Generalizing (1.4) and assuming the validity of exchanging derivative and integral, 

**==> picture [357 x 29] intentionally omitted <==**

so that the integer product moments of **X** , E �� _ni_ =1 _[X] i[k][i]_ � for _ki_ ∈ N, are given by 

**==> picture [339 x 32] intentionally omitted <==**

**1.1 The moment generating function** 15 

for _k_ =[�] _[n] i_ =1 _[k][i]_[and][such][that] _[k][i]_[=][ 0][means][that][the][derivative][with][respect][to] _[t][i]_[is] not taken. For example, if _X_ and _Y_ are r.v.s with m.g.f. M _X,Y(t_ 1 _, t_ 2 _)_ , then 

**==> picture [138 x 29] intentionally omitted <==**

and 

**==> picture [234 x 30] intentionally omitted <==**

⊖ _**Example 1.11**_ (Example I.8.12 cont.) Let _fX,Y (x, y)_ = e[−] _[y]_ I _(_ 0 _,_ ∞ _) (x)_ I _(x,_ ∞ _) (y)_ be the joint density of r.v.s _X_ and _Y_ . The m.g.f. is 

**==> picture [308 x 84] intentionally omitted <==**

so that M _X,Y(t_ 1 _,_ 0 _)_ = _(_ 1 − _t_ 1 _)_[−][1] , _t_ 1 _<_ 1, and M _X,Y(_ 0 _, t_ 2 _)_ = _(_ 1 − _t_ 2 _)_[−][2] , _t_ 2 _<_ 1. From Example 1.5, this implies that _X_ ∼ Exp _(_ 1 _)_ and _Y_ ∼ Gam _(_ 2 _,_ 1 _)_ . Also, 

**==> picture [179 x 61] intentionally omitted <==**

and 

**==> picture [330 x 45] intentionally omitted <==**

so that E [ _X_ ] = 1, E [ _Y_ ] = 2 and Cov _(X, Y)_ = E [ _XY_ ] − E [ _X_ ] E [ _Y_ ] = 1. 

The following result is due to Sawa (1972, p. 658), , and he used it for evaluating the moments of an estimator arising in an important class of econometric models; see also Sawa (1978). Let _X_ 1 and _X_ 2 be r.v.s such that Pr _(X_ 1 _>_ 0 _)_ = 1, with joint m.g.f. M _X_ 1 _,X_ 2 _(t_ 1 _, t_ 2 _)_ which exists for _t_ 1 _< ϵ_ and | _t_ 2| _< ϵ_ , for _ϵ >_ 0. Then, if it exists, the _k_ th-order moment, _k_ ∈ N, of _X_ 2 _/X_ 1 is given by 

**==> picture [329 x 34] intentionally omitted <==**

16 **Generating functions** 

To informally verify this, assume we may reverse the order of the expectation with either the derivative or integral with respect to _t_ 1 and _t_ 2, so that the r.h.s. of (1.23) is 

**==> picture [221 x 114] intentionally omitted <==**

By working with M _X_ 2 _,X_ 1 _(t_ 2 _, t_ 1 _)_ instead of M _X_ 1 _,X_ 2 _(t_ 1 _, t_ 2 _)_ , an expression for E[ _(X_ 1 _/X_ 2 _)[k]_ ] immediately results, though in terms of the more natural M _X_ 1 _,X_ 2 _(t_ 1 _, t_ 2 _)_ , we get the following. Similar to (1.23), let _X_ 1 and _X_ 2 be r.v.s such that Pr _(X_ 2 _>_ 0 _)_ = 1, with joint m.g.f. M _X_ 1 _,X_ 2 _(t_ 1 _, t_ 2 _)_ which exists for | _t_ 1| _< ϵ_ and _t_ 2 _>_ − _ϵ_ , for _ϵ >_ 0. Then the _k_ th-order moment, _k_ ∈ N, of _X_ 1 _/X_ 2 is given by 

**==> picture [324 x 34] intentionally omitted <==**

**==> picture [275 x 77] intentionally omitted <==**

_**Remark**_ **:** A rigorous derivation of (1.23) and (1.24) is more subtle than it might appear. A flaw in Sawa’s derivation is noted by Mehta and Swamy (1978), who provide a more rigorous derivation of this result. However, even the latter authors did not correctly characterize Sawa’s error, as pointed out by Meng (2005), who provides the (so far) definitive conditions and derivation of the result for the more general case of E[ _X_ 1 _[k][/X]_ 2 _[b]_[],] _[k]_[∈][N][,] _[b]_[ ∈][R] _[>]_[0][,][and][also][references][to][related][results][and][applications.][3] Meng also provides several interesting examples of the utility of working with the joint m.g.f., including relationships to earlier work by R. A. Fisher. An important use of (1.24) arises in the study of ratios of quadratic forms. The inequality 

is shown in Mullen (1967). 

**==> picture [230 x 47] intentionally omitted <==**

**==> picture [214 x 11] intentionally omitted <==**

**1.2 Characteristic functions** 17 

⊖ _**Example 1.12**_ (Example 1.11 cont.) From (1.22) and (1.24), 

and 

**==> picture [323 x 90] intentionally omitted <==**

so that V _(X/Y)_ = 1 _/_ 12. This is another way in Problem 2.6. ■ 

## **1.2 Characteristic functions** 

Similar to the m.g.f., the _characteristic function_ (c.f.) of r.v. _X_ is defined as E e _[itX]_ ] , where _i_[2] = −1, and is usually denoted as _ϕX (t)_ . The c.f. is fundamental to probability theory and of much greater importance than the m.g.f. Its widespread use in introductory expositions of probability theory, however, is hampered because its involves notions from complex analysis, with which not all students are familiar. This is remedied to some extent via Section 1.2.1, which provides enough material for the reader to understand the rest of the chapter. More detailed treatments of c.f.s can be found in textbooks on advanced probability theory such as Wilks (1963), Billingsley (1995), Shiryaev (1996), Fristedt and Gray (1997), Gut (2005), or the book by Lukacs (1970), which is dedicated to the topic. 

While it may not be too shocking that complex analysis arises in the theoretical underpinnings of probability theory, it might come as a surprise that it greatly assists _numerical_ aspects by giving rise to expressions for real quantities which would otherwise not have been at all obvious. This, in fact, is true in general in mathematics (see the quote by Jacques Hadamard at the beginning of this chapter). 

## **1.2.1 Complex numbers** 

Should I refuse a good dinner simply because I do not understand the process of digestion? (Oliver Heaviside) 

The _imaginary unit i_ is to be a number having the property that 

**==> picture [199 x 12] intentionally omitted <==**

One can use _i_ in calculations as one does any ordinary real number such as 1 _,_ −1 or √2, so expressions such as 1 + _i_ , _i_[5] or 3 − 5 _i_ can be interpreted naively. We define the set of all complex numbers to be C := { _a_ + _bi_ | _a, b_ ∈ R}. If _z_ = _a_ + _bi_ , then Re _(z)_ := _a_ and Im _(z)_ := _b_ are the real and imaginary parts of _z_ . 

18 **Generating functions** 

The set of complex numbers is closed under addition and multiplication, i.e., sums and products of complex numbers are also complex numbers. In particular, 

**==> picture [198 x 27] intentionally omitted <==**

As a special case, note that _i_[3] = − _i_ and _i_[4] = 1. Therefore we have _i_ = _i_[5] = _i_[9] = _. . ._ . For each complex number _z_ = _a_ + _bi_ , its _complex conjugate_ is defined as _z_ = _a_ − _bi_ . The product _z_ · _z_ = _(a_ + _bi)(a_ − _bi)_ = _a_[2] − _b_[2] _i_[2] = _a_[2] + _b_[2] is always a nonnegative real number. The sum is 

**==> picture [275 x 10] intentionally omitted <==**

The absolute value of _z_ , or its _(complex) modulus_ , is to be 

**==> picture [252 x 14] intentionally omitted <==**

Simple calculations show that 

**==> picture [347 x 10] intentionally omitted <==**

A sequence _zn_ of complex numbers is said to converge to some complex number _z_ ∈ C iff the sequences Re _zn_ and Im _zn_ converge to Re _z_ and Im _z_ , respectively. Hence, the series[�][∞] _n_ =1 _[z][n]_[ converges if the series][ �][∞] _n_ =1[Re] _[ z][n]_[ and][ �][∞] _n_ =1[Im] _[ z][n]_[ converge separately.] As in R, define the exponential function by 

**==> picture [112 x 30] intentionally omitted <==**

It can be shown that, as in R, exp _(z_ 1 + _z_ 2 _)_ = exp _(z_ 1 _)_ exp _(z_ 2 _)_ for every _z_ 1 _, z_ 2 ∈ C. The definitions of the fundamental trigonometric functions in (I.A.28), i.e., 

**==> picture [283 x 30] intentionally omitted <==**

also hold for complex numbers. In particular, if _z_ takes the form _z_ = _it_ , where _t_ ∈ R, then exp _(z)_ can be expressed as 

**==> picture [347 x 30] intentionally omitted <==**

i.e., from (I.A.28), 

**==> picture [243 x 23] intentionally omitted <==**

This relation is of fundamental importance, and is known as the _Euler formula_ .[4] 

> 4 Named after the prolific Leonhard Euler (1707–1783), though (as often with naming conventions) it was actually discovered and published years before, in 1714, by Roger Cotes (1682–1716). 

**1.2 Characteristic functions** 19 

It easily follows from (1.31) that 

**==> picture [275 x 24] intentionally omitted <==**

Also, from (1.31) using _t_ = _π_ , we have cos _π_ + _i_ sin _π_ = −1, or e _[iπ]_ + 1 = 0, which is a simple but famous equation because it contains five of the most important quantities in mathematics. Similarly, exp _(_ 2 _πi)_ = 1, so that, for _z_ ∈ C, 

**==> picture [181 x 11] intentionally omitted <==**

and one says that exp is a 2 _πi_ - _cyclic_ function. Lastly, with _z_ = _a_ + _ib_ ∈ C, (1.31) gives 

**==> picture [330 x 33] intentionally omitted <==**

As a shorthand for cos _(t)_ + _i_ sin _(t)_ , one sometimes sees cis _(t)_ := cos _(t)_ + _i_ sin _(t)_ , i.e., cis _(t)_ = exp _(it)_ . 

A complex-valued function can also be integrated: the Riemann integral of a complexvalued function is the sum of the Riemann integrals of its real and imaginary parts. 

⊛ _**Example 1.13**_ For _s_ ∈ R \ 0, we know that � e _[st]_ d _t_ = _s_[−][1] e _[st]_ , but what if _s_ ∈ C? Let _s_ = _x_ + _iy_ , and use (1.31) and the integral results in Example I.A.24 to write 

**==> picture [356 x 55] intentionally omitted <==**

This, however, is the same as _s_[−][1] e _[st]_ , as can be seen by writing 

**==> picture [164 x 26] intentionally omitted <==**

with _(x_ + _iy) (x_ − _iy)_ = _x_[2] + _y_[2] and multiplying out the numerator. Thus, 

**==> picture [245 x 24] intentionally omitted <==**

a result which will be used below. 

**==> picture [9 x 8] intentionally omitted <==**

A geometric approach to the complex numbers represents them as vectors in the plane, with the real term on the horizontal axis and the imaginary term on the vertical axis. Thus, the sum of two complex numbers can be interpreted as the sum of two vectors, and the modulus of _z_ ∈ C is the length from 0 to _z_ in the complex plane, recalling Pythagoras’ theorem. The _unit circle_ is the circle in the complex plane of 

20 **Generating functions** 

radius 1 centred at 0, and includes all complex numbers of absolute value 1, i.e., such that | _z_ | = 1; see Figure 1.2(a). If _t_ ∈ R, then the number exp _(it)_ is contained in the unit circle, because 

**==> picture [275 x 19] intentionally omitted <==**

For example, if _z_ = _a_ + _bi_ ∈ C, _a, b_ ∈ R, then (1.31) implies 

exp _(z)_ = exp _(a_ + _bi)_ = exp _(a)_ exp _(bi)_ = exp _(a)_ � cos _(b)_ + _i_ sin _(b)_ � _,_ 

and from (1.34), 

**==> picture [294 x 10] intentionally omitted <==**

**==> picture [346 x 171] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>i z 7 i<br>1<br>z<br>7<br>z<br>3<br>z<br>7<br>i  sin(q)<br>q q = 2p/7 z 0=1<br>7<br>cos(q) 1<br>4<br>z<br>7<br>6<br>z<br>7<br>5<br>z<br>7<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 1.2** (a) Geometric representation of complex number _z_ = cos _(θ)_ + _i_ sin _(θ)_ in the complex plane. (b) Plot of powers of _zn_ = exp _(_ 2 _πi/n)_ for _n_ = 7, demonstrating that[�] _[n] j_[−] =[1] 0 _[z] n[j]_[=][ 0] 

From the depiction of _z_ as a vector in the complex plane, polar coordinates can also be used to represent _z_ when _z_ ̸= 0. Let _r_ = | _z_ | = √ _a_[2] + _b_[2] and define the _(complex) argument_ , or _phase angle_ , of _z_ , denoted arg _(z)_ , to be the angle, say _θ_ (in radians, measured counterclockwise from the positive real axis, modulo 2 _π_ ), such that _a_ = _r_ cos _(θ)_ and _b_ = _r_ sin _(θ)_ , i.e., for _a_ ̸= 0, arg _(z)_ := arctan _(b/a)_ . This is shown in Figure 1.2(a) for _r_ = 1. From (1.31), 

**==> picture [222 x 12] intentionally omitted <==**

and, as _r_ = | _z_ | and _θ_ = arg _(z)_ , we can write 

**==> picture [325 x 10] intentionally omitted <==**

Now observe that, if _zj_ = _rj_ exp _(iθj )_ = _rj_ cis _(θj )_ , then 

**==> picture [283 x 10] intentionally omitted <==**

**1.2 Characteristic functions** 21 

so that 

arg _(z_ 1 _z_ 2 · · · _zn)_ = arg _(z_ 1 _)_ + arg _(z_ 2 _)_ + · · · + arg _(zn)_ and arg _z[n]_ = _n_ arg _(z)._ 

The following two examples illustrate very simple results which are used below in Example 1.25. 

**==> picture [378 x 38] intentionally omitted <==**

- ⊖ _**Example 1.15**_ Let _z_ = exp { _ia/ (_ 1 − _ib)_ } for _a, b_ ∈ R. As 

**==> picture [129 x 23] intentionally omitted <==**

we can write 

for 

**==> picture [337 x 83] intentionally omitted <==**

The next example derives a simple but highly useful result which we will require when working with the discrete Fourier transform. 

⊛ _**Example 1.16**_ Recall that the length of the unit circle is 2 _π_ , and let _θ_ be the phase angle of the complex number _z_ measured in radians (the arc length of the piece of the unit circle from 1 + 0 _i_ to _z_ in Figure 1.2(a)). Then the quantity _zn_ := exp _(_ 2 _πi/n)_ , _n_ ∈ N, plotted as a vector, will ‘carve out’ an _n_ th of the unit circle, and, from (1.37), _n_ equal pieces of the unit circle are obtained by plotting _zn_[0] _[, z] n_[1] _[, . . . , z] n[n]_[−][1] . This is shown in Figure 1.2(b) for _n_ = 7. When seen as vectors emanating from the centre, it is clear that their sum is zero, i.e., for any _n_ ∈ N,[�] _[n] j_[−] =[1] 0 _[z] n[j]_[=][ 0.][More][generally,][for] _[k]_[∈] {1 _, . . . , n_ − 1},[�] _j[n]_ =[−] 0[1] � _zn[k]_ � _j_ = 0, and clearly, � _jn_ −=10 � _zn_[0] � _j_ = _n_ . Because _znn_[=][ 1][ =] _[ z] n_[−] _[n]_[,] this can be written as 

**==> picture [303 x 32] intentionally omitted <==**

The first part of (1.38) is trivial. For the second part, let _k_ ∈ Z \ _n_ Z and _b_ :=[�] _[n] j_[−] =[1] 0 _[(z] n[k][)][j]_[.][Note][that] _[(z] n[k][)][n]_[=] _[ (z] n[n][)][k]_[=][ 1.][It][follows][that] 

**==> picture [348 x 54] intentionally omitted <==**

22 **Generating functions** 

## **1.2.2 Laplace transforms** 

The _Laplace transform_ of a real or complex function _g_ of a real variable is denoted by _L_ { _g_ }, and defined by 

**==> picture [261 x 25] intentionally omitted <==**

for all real or complex numbers _s_ , if the integral exists (see below). From the form of (1.39), there is clearly a relationship between the Laplace transform and the moment generating function, and indeed, the m.g.f. is sometimes referred to as a two-sided Laplace transform. We study it here instead of in Section 1.1 above because we allow _s_ to be complex. The Laplace transform is also related to the Fourier transform, which is discussed below in Section 1.3 and Problem 1.19. 

## _1.2.2.1 Existence of the Laplace transform_ 

The integral (1.39) exists for Re _(s) > α_ if _g_ is continuous on [0 _,_ ∞ _)_ and _g_ has _exponential order α_ , i.e., ∃ _α_ ∈ R, ∃ _M >_ 0 _,_ ∃ _t_ 0 ≥ 0 such that | _g(t)_ | ≤ _M_ e _[αt]_ for _t_ ≥ _t_ 0.[5] To see this, let _g_ be of exponential order _α_ and (piecewise) continuous. Then (as _g_ is bounded on all subintervals on R≥0), ∃ _M >_ 0 such that | _g (t)_ | ≤ _M_ e _[αt]_ for _t_ ≥ 0, and, with _s_ = _x_ + _iy_ , 

**==> picture [350 x 25] intentionally omitted <==**

where the second to last equality follows from (1.35), i.e., 

**==> picture [186 x 14] intentionally omitted <==**

**==> picture [83 x 10] intentionally omitted <==**

**==> picture [324 x 26] intentionally omitted <==**

showing that, under the stated conditions on _g_ and _s_ , the integral defining _L_ { _g_ } _(s)_ converges absolutely, and thus exists. 

## _1.2.2.2 Inverse Laplace transform_ 

If _G_ exists a function _g_ such that _L_ { _g_ } _(s)_ = _G(s)_ then, rather informally, this function _g_ is referred to as the _inverse Laplace transform_ of _G_ , denoted by _L_[−][1] { _G_ }. Such an inverse Laplace transform need not exist, and if it exists, it will not be unique. If _g_ is a function of a real variable such that _L_ { _g_ } = _G_ and _h_ is another function which is almost everywhere identical to _g_ but differs on a finite set (or, more generally, on a set of measure zero), then, from properties of the Riemann (or Lebesgue) integral, 

> 5 Continuity of _g_ on [0 _,_ ∞ _)_ can be weakened to _piecewise continuity_ on [0 _,_ ∞ _)_ . This means that lim _t_ ↓0 _g(t)_ exists, and _g_ is continuous on every finite interval _(_ 0 _, b)_ , except at a finite number of points in _(_ 0 _, b)_ at which _g_ has a _jump discontinuity_ , i.e., _g_ has a jump discontinuity at _x_ if the limits lim _t_ ↑ _x g(t)_ and lim _t_ ↓ _x g(t)_ are finite, but differ. Notice that a piecewise continuous function is bounded on every bounded subinterval of [0 _,_ ∞ _)_ . 

**1.2 Characteristic functions** 23 

their Laplace transforms are identical, i.e., _L_ { _g_ } = _G_ = _L_ { _h_ }. So both _g_ and _h_ could be regarded as versions of _L_[−][1] { _G_ }. If, however, functions _g_ and _h_ are continuous on [0 _,_ ∞ _)_ , such that _L_ { _g_ } = _G_ = _L_ { _h_ }, then it can be proven that _g_ = _h_ , so in this case, there is a distinct choice of _L_[−][1] { _G_ }. See Beerends _et al._ (2003, p. 304) for a more rigorous discussion. 

The linearity property of the Riemann integral implies the linearity property of Laplace transforms, i.e., for constants _c_ 1 and _c_ 2, and two functions _g_ 1 _(t)_ and _g_ 2 _(t)_ with Laplace transforms _L_ { _g_ 1} and _L_ { _g_ 2}, respectively, 

**==> picture [263 x 11] intentionally omitted <==**

Also, by applying _L_[−][1] to both sides of (1.41), 

**==> picture [308 x 12] intentionally omitted <==**

we see that _L_[−][1] is also a linear operator. Problem 1.17 proves a variety of further results involving Laplace transforms. 

⊚ _**Example 1.17**_ Let _g_ : [0 _,_ ∞ _)_ → C _, t_ �→ e _[it]_ . Then its Laplace transform at _s_ ∈ C with Re _(s) >_ 0 is, from (1.33), 

**==> picture [354 x 104] intentionally omitted <==**

Relations (1.42) are derived directly in Example I.A.24. See Example 1.22 for their use. ■ 

## **1.2.3 Basic properties of characteristic functions** 

For the c.f. of r.v. _X_ , using (1.31) and the notation in (I.4.31), 

**==> picture [232 x 71] intentionally omitted <==**

As 

**==> picture [279 x 10] intentionally omitted <==**

it follows that 

**==> picture [220 x 10] intentionally omitted <==**

24 **Generating functions** 

where _ϕX_ is the complex conjugate of _ϕX_ . Also, from (1.27) and (1.44), 

**==> picture [250 x 10] intentionally omitted <==**

Contrary to the m.g.f., the c.f. will always exist: from (1.34), 

**==> picture [343 x 25] intentionally omitted <==**

_**Remark**_ **:** A set of necessary and sufficient conditions for a function to be a c.f. is given by _Bochner’s theorem_ : A complex-valued function _ϕ_ of a real variable _t_ is a characteristic function iff (i) _ϕ(_ 0 _)_ = 1, (ii) _ϕ_ is continuous, and (iii) for any positive integer _n_ , real values _t_ 1 _, . . . , tn_ , and complex values _ξ_ 1 _, . . . , ξn_ , the sum 

**==> picture [248 x 31] intentionally omitted <==**

i.e., _S_ is real and nonnegative. (The latter two conditions are equivalent to stating that _f_ is a nonnegative definite function.) Note that, if _ϕX_ is the c.f. of r.v. _X_ , then, from (1.28) and (1.29), 

**==> picture [300 x 38] intentionally omitted <==**

which shows that if _ϕ_ p. 227). The proof of the converse is more advanced; for it, and alternative criteria, see Lukacs (1970, Section 4.2) and Berger (1993, pp. 58–59), and the references therein. ■ 

The _uniqueness theorem_ , proven in L´evy (1925), states that, for r.v.s _X_ and _Y_ , 

**==> picture [233 x 14] intentionally omitted <==**

Proofs can be found in Lukacs (1970, Section 3.1) or Gut (2005, p. 160 and 250). 

⊖ _**Example 1.18**_ Recall the probability integral transform at the end of Section I.7.3. If _X_ is a continuous random variable with c.d.f. _FX_ , the c.f. of _Y_ = _FX (X)_ is 

**==> picture [187 x 24] intentionally omitted <==**

so that, with _u_ = _FX (t)_ and d _u_ = _fX (t)_ d _t_ , 

**==> picture [132 x 26] intentionally omitted <==**

which is the c.f. of a uniform random variable, implying _Y_ ∼ Unif _(_ 0 _,_ 1 _)_ . 

■ 

**1.2 Characteristic functions** 25 

If _ϕX_ is real, then _ϕX (t)_ = �−∞∞[cos] _[ (tx)]_[ d] _[F][(x)]_[and] �−∞∞[sin] _[ (tx)]_[ d] _[F][X][ (x)]_[ =][ 0. This] is the case, for example, if _X_ is a continuous r.v. with p.d.f. _fX (x)_ which is symmetric about zero because, with _u_ = − _x_ , 

**==> picture [334 x 27] intentionally omitted <==**

In fact, it can be proven that, for r.v. _X_ with c.f. _ϕX_ and p.m.f. or p.d.f. _fX_ , _ϕX_ is real iff _fX_ is symmetric about zero (see Resnick, 1999, p. 297). 

## **1.2.4 Relation between the m.g.f. and c.f.** 

_1.2.4.1 If the m.g.f. exists on a neighbourhood of zero_ 

Let _X_ be an r.v. whose m.g.f. exists (i.e., E �e _[tX]_[�] is finite on a neighbourhood of zero). At first glance, comparing the definitions of the m.g.f. and the c.f., it seems that we could just write 

**==> picture [217 x 10] intentionally omitted <==**

As an illustration of how to apply this formula, consider the case _X_ ∼ N _(_ 0 _,_ 1 _)_ . Then M _X(t)_ = e _[t]_[2] _[/]_[2] . Plugging _it_ into the right-hand side of this formula yields _ϕX (t)_ = e[−] _[t]_[2] _[/]_[2] . This can be shown rigorously using complex analysis. 

Note that, formally, (1.49) does not make sense because we are plugging a complex variable into a function that only admits real arguments. But in the vast majority of real applications, such as the calculation in the Gaussian case, the m.g.f. will usually have a functional form which allows for complex arguments in an obvious manner. In the remainder of the text, we shall use the relation _ϕX (t)_ = M _X(it)_ if M _X_ is finite on a neighbourhood of zero. 

This approach has a nontrivial mathematical background, an understanding of which is not required to be able to apply the formula. The following discussion sheds some light on this issue, and can be skipped. 

If M _X_ is finite on the interval _(_ − _h, h)_ for some _h >_ 0, then the complex function _z_ �→ E �e _[zX]_[�] is well defined on the strip { _z_ ∈ C : |Re _(z)_ | _< h_ } (see Gut, 2005, p. 190). Note that, on the imaginary line, this function is the c.f. of _X_ , while, on the real interval _(_ − _h, h)_ ⊆ R, it is the m.g.f. It can be shown that the function _z_ �→ E �e _[zX]_[�] is what is called ‘complex analytic’,[6] which might be translated as ‘nice and smooth’. The so-called _identity theorem_ asserts in our case that a complex analytic function on the strip is uniquely determined by its values on the interval _(_ − _h, h)_ . On the one hand, this shows that the m.g.f. completely determines the function _z_ �→ E �e _[zX]_[�] and, hence, the c.f. As a consequence, _if the m.g.f. of X exists on a_ 

> 6 Complex analytic functions are also called ’holomorphic’ and are the main objects of study in complex analysis; see Palka (1991) for an introduction. 

26 **Generating functions** 

_neighbourhood of 0, then it uniquely determines the distribution of X_ . This was stated in (1.18). 

On the other hand, this theorem can be used to actually the c.f. As stated above, the m.g.f. will usually come in a functional form which suggests an extension to the complex plane (or at least to the strip). In our Gaussian example, the extension _z_ �→ e _[z]_[2] _[/]_[2] of _t_ �→ e _[t]_[2] _[/]_[2] immediately comes to mind. As a matter of fact, the extension thus constructed will normally be ‘nice and smooth’, so an application of the identity theorem tells us that it is the only ‘nice and smooth’ extension to the strip and thus coincides with the function _z_ �→ E[�] e _[zX]_[�] . Hence plugging in the argument _it_ really does result in _ϕX (t)_ . 

In the Gaussian example, _z_ �→ e _[z]_[2] _[/]_[2] is indeed a complex analytic function, so this shows that E �e _[zX]_[�] = e _[z]_[2] _[/]_[2] and, in particular, that E �e _[itX]_[�] = e[−] _[t]_[2] _[/]_[2] . 

## _1.2.4.2 The m.g.f. and c.f. for nonnegative X_ 

Up to this point, only the case where the m.g.f. M _X_ is defined on a neighbourhood of zero has been considered. There is another important case where we can apply (1.49). If _X_ is a nonnegative r.v., then M _X(t)_ is finite for all _t_ ∈ _(_ −∞ _,_ 0]. It might well be defined for a larger set, but to give a meaning to (1.49), one only needs the fact that the m.g.f. is defined for all negative _t_ . 

If _X_ ≥ 0, then, similarly to the above digression on complex analysis, the function _z_ �→ E �e _[zX]_[�] is well defined on the left half-plane { _z_ ∈ C : Re _(z) <_ 0}. Again, this function is ‘complex analytic’ and hence uniquely determined by the m.g.f. (defined on _(_ −∞ _,_ 0]). It can be shown that _z_ �→ E[�] e _[zX]_[�] is at least continuous on { _z_ ∈ C : Re _(z)_ ≤ 0}, which is the left half-plane plus the imaginary axis. So, a more involved application of the identity theorem tells us that the m.g.f. uniquely determines the c.f. in this case, too. As a consequence, _the m.g.f. of an r.v. X_ ≥ 0 _uniquely determines the distribution of X._ A rigorous proof of this result can be found in Fristedt and Gray (1997, p. 218, Theorem 6). 

Equation (1.49) is still applicable as a rule of thumb, and the more complicated background that has just been outlined entails some inconveniences which are illustrated by the following example. 

- ⊖ _**Example 1.19**_ The L´evy distribution was introduced in Examples I.7.6 and I.7.15, and will be revisited in Section 8.2 in the context of the asymmetric stable Paretian distribution and Section 9.4.2 in the context of the generalized inverse Gaussian distribution. Its p.d.f. is, for _χ >_ 0, 

**==> picture [192 x 22] intentionally omitted <==**

and its m.g.f. is shown in (9.34) to be, for _t_ ≤ 0 (and not on a neighbourhood of zero), 

**==> picture [168 x 19] intentionally omitted <==**

Evaluating M _X(it)_ requires knowing the square root of −2 _it_ . Consider the case _t >_ 0. Thenwehaveachoicebecause � _(_ 1 − _i)_[√] _t_ �2 = _(_ 1 − _i)_ 2 _t_ = −2 _it_ andalso �− _(_ 1 − _i)_[√] _t_ �2 = −2 _it_ . For negative _t_ , we have a similar choice. 

**1.2 Characteristic functions** 27 

To see which is the right choice, we have to identify the extension _z_ �→ E �e _[zX]_[�] of the m.g.f. to the left half-plane: what is the nice and smooth extension of _t_ �→ exp �−[√] _χ_ √−2 _t_ � for all _z_ ∈ C such that Re _(z) <_ 0? If Re _(z) <_ 0, then Re _(_ −2 _z) >_ 0, in other words, −2 _z_ lies in the right half-plane. Therefore −2 _z_ has two square roots, one in the right half-plane and one in the left half-plane. Call the one in the right half-plane √−2 _z_ (implying that the other is −√−2 _z_ ). Then the function _z_ �→ exp �−[√] _χ_ √−2 _z_ � is nice and smooth on the left half-plane and extends the m.g.f. 

It can be continuously extended to _z_ ∈ C with Re _(z)_ ≤ 0 (and further) by always taking the proper root of −2 _z_ , which means that, for _t >_ 0, the proper choice of √−2 _it_ will be _(_ 1 − _i)_[√] _t_ (being in the right half-plane), while, for _t <_ 0, the proper choice of √−2 _it_ will be _(_ 1 + _i)_[√] − _t_ (also being the root in the right half-plane). This can be combined as 

**==> picture [176 x 13] intentionally omitted <==**

so that 

**==> picture [174 x 14] intentionally omitted <==**

This result is also seen in the more general context of the c.f. of the stable Paretian distribution. In particular, taking _c_ = _χ_ , _µ_ = 0, _β_ = 1 and _α_ = 1 _/_ 2 in (8.8) yields the same expression. ■ 

## **1.2.5 Inversion formulae for mass and density functions** 

If you are going through hell, keep going. (Sir Winston Churchill) 

By _inversion formula_ we mean an integral expression whose integrand involves the c.f. of a random variable _X_ and a number _x_ , and whose result is the p.m.f., p.d.f. or c.d.f. of _X_ at _x_ . 

Some of the proofs below make use of the following results for constants _k_ ∈ R \ 0 and _T_ ∈ R≥0: 

**==> picture [301 x 26] intentionally omitted <==**

_x/_ d _x_ = cos _x_ , the fundamental theorem of calculus, a simple change of variable, and (1.43). The second can be derived similarly and/or confirmed quickly from a plot of sin. 

We begin with expressions for the probability mass function. Let _X_ be a discrete r.v. with support � _xj_ �∞ _j_ =1[,][such][that] _[x][j]_[=] _[ x][k]_[iff] _[j]_[=] _[ k]_[,][and][mass][function] _[f][X]_[.][Then] 

**==> picture [267 x 39] intentionally omitted <==**

28 **Generating functions** 

_Proof (outline)_ :[7] First observe that, from Euler’s formula (1.31) and (1.50), 

**==> picture [337 x 58] intentionally omitted <==**

which, if _xk_ = _xj_ , is 1, and otherwise, using (1.50), is sin _(A) /A_ , where _A_ = _T (xk_ − _xj )_ . Clearly, lim _T_ →∞ sin _(A) /A_ = 0, so that 

**==> picture [202 x 27] intentionally omitted <==**

Next, 

**==> picture [238 x 68] intentionally omitted <==**

and 

**==> picture [325 x 30] intentionally omitted <==**

where the interchange of integral and summation, and limit and summation, can be shown to be valid. ■ 

To illustrate (1.51), let _X_ ∼ Bin _(_ 10 _,_ 0 _._ 3 _)_ and consider calculating the p.m.f. at _x_ = 4, the true value of which is 0 _._ 200121. The program in Listing 1.1 calculates the p.m.f. via (1.51), using the c.f. _ϕX(t)_ = M _X(it)_ . The binomial m.g.f. is shown in Problem 1.4 to be M _X(t)_ = _(p_ e _[t]_ + 1 − _p)[n]_ . The discrepancies of the computed values from the true p.m.f. value, as a function of _T_ , are plotted in Figure 1.3. 

function pmf = schlecht(x,n,p,T) pmf=quadl(@ff,-T,T,1e-6,0,n,p,x) / 2 / T; 

function I=ff(tvec,n,p,x); q=1-p; I=zeros(size(tvec)); for loop=1:length(tvec) t=tvec(loop); cf=(p*exp(i*t)+q)^n; I(loop)= ( exp(-i*t*x) * cf ); end 

**Program Listing 1.1** Uses (1.51) to compute the p.m.f. of _X_ ∼ Bin _(n, p)_ at _x_ 

> 7 The proofs given in this section are not rigorous, but should nevertheless convince most readers of the validity of the results. Complete proofs are of course similar, and are available in advanced textbooks such as those mentioned at the beginning of Section 1.2. See, for example, Shiryaev (1996, p. 283) regarding this proof, and, for even more detail, Lukacs (1970, Section 3.2). 

**1.2 Characteristic functions** 29 

**==> picture [192 x 142] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.12<br>0.1<br>0.08<br>0.06<br>0.04<br>0.02<br>0<br>−0.02<br>−0.04<br>−0.06<br>−0.08<br>0 20 40 60 80 100 120<br>**----- End of picture text -----**<br>


**Figure 1.3** Discrepancy of the probability calculated via (1.51) (disregarding the complex part, which is nonzero for _T <_ ∞) for _X_ ∼ Bin _(n, p)_ at _x_ = 4 from the true p.m.f. value as a function of _T_ , _T_ = 2 _,_ 3 _, . . . ,_ 120 

It does indeed appear that the magnitude of the discrepancy becomes smaller as _T_ increases. More importantly, however, the discrepancy appears to be exactly zero on a regularly spaced set of _T_ -values. These values occur for values of _T_ which are integral multiples of _π_ . This is verified in Figure 1.4, which is the same as Figure 1.3, but with _T_ chosen as _π,_ 2 _π, . . ._ . This motivates the following claim, which is indeed a well-known fact and far more useful for numeric purposes: 

**==> picture [255 x 37] intentionally omitted <==**

See, for example, Feller (1971, p. 511) or Gut (2005, p. 164). 

**==> picture [180 x 146] intentionally omitted <==**

**----- Start of picture text -----**<br>
× 10 [−][12]<br>3<br>2<br>1<br>0<br>−1<br>−2<br>−3<br>−4<br>0 20 40 60 80 100<br>**----- End of picture text -----**<br>


**Figure 1.4** Same as Figure 1.3 but using values _T_ = _π,_ 2 _π, . . . ,_ 30 _π_ 

- ⊖ _**Example 1.20**_ (Example 1.7 cont.) The m.g.f. of _Nm_ (number of i.i.d. Bernoulli trials with success probability _p_ required until _m_ consecutive successes occur) was 

30 **Generating functions** 

found to be, with _q_ = 1 − _p_ , 

**==> picture [314 x 25] intentionally omitted <==**

and the c.f. is M _m(it)_ . Using (1.53), the program in Listing 1.2 computes the p.m.f., which is plotted in Figure 1.5 for _m_ = 3 and _p_ = 1 _/_ 2. This is indeed the same as in Figure I.2.1(a), which used a recursive expression for the p.m.f. ■ 

function f = consecpmf (xvec,m,p) xl=length(xvec); f=zeros(xl,1); tol=1e-5; for j=1:xl x=xvec(j); f(j)=quadl(@fun,-pi,pi,tol,0,x,m,p); end f=real(f); % roundoff error sometimes gives an imaginary % component of the order of 1e-16. function I=fun(t,x,m,p), I=exp(-i*t*x) .* cf(t,m,p) / (2*pi); function g = cf(t,m,p) % cf q=1-p; if m==1 g = p*exp(i*t) ./ (1-q*exp(i*t)); else kk = exp(i*t) .* cf(t,m-1,p); g = (p*kk) ./ (1-q*kk); end 

**Program Listing 1.2** Computes the p.m.f. via inversion formula (1.53) of the number of i.i.d. Ber _(p)_ trials required until _m_ consecutive successes occur 

**==> picture [233 x 177] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.14<br>0.12<br>0.1<br>0.08<br>0.06<br>0.04<br>0.02<br>0<br>0 10 20 30 40 50 60<br>**----- End of picture text -----**<br>


**Figure 1.5** The p.m.f. of the number of children (assuming equal boy and girl probabilities) until one obtains three girls in a row, obtained by computing (1.53). Compare with Figure I.2.1(a) 

**1.2 Characteristic functions** 31 

Now consider the continuous case. If _X_ is a continuous random variable with p.d.f. ∞ _fX_ and �−∞[|] _[ϕ][X][(t)]_[|][ d] _[t][<]_[ ∞][,][then] 

**==> picture [253 x 37] intentionally omitted <==**

_Proof (outline)_ : Take _T >_ 0 so that, assuming we can change the order of integration and using (1.52) and (1.50) (and ignoring the ‘measure zero’ case of _x_ = _y_ ), 

**==> picture [210 x 89] intentionally omitted <==**

Then, with _A_ = _T (y_ − _x)_ and d _y_ = d _A/T_ , 

**==> picture [234 x 72] intentionally omitted <==**

the limit and integral is valid, and because 

**==> picture [221 x 25] intentionally omitted <==**

as shown in Example I.A.30. 

**==> picture [9 x 8] intentionally omitted <==**

_**Remark**_ **:** If the cumulant generating function K _X(s)_ = ln M _X(s)_ of _X_ exists, then (1.54) can be expressed as 

**==> picture [271 x 39] intentionally omitted <==**

as shown in Problem 1.12. 

**==> picture [9 x 8] intentionally omitted <==**

⊖ _**Example 1.21**_ From (1.10), if _Z_ ∼ N _(_ 0 _,_ 1 _)_ , then M _Z(t)_ = e _[t]_[2] _[/]_[2] , and _ϕZ (t)_ = M _Z(it)_ = e[−] _[t]_[2] _[/]_[2] , which is real, as _Z_ is symmetric about zero. Going the other way, from (1.54), 

**==> picture [237 x 25] intentionally omitted <==**

32 **Generating functions** 

**==> picture [162 x 87] intentionally omitted <==**

using _u_ = _t_ + _ix_ and d _t_ = d _u_ to resolve the integral. ■ 

- ⊚ _**Example 1.22**_ Consider deriving the density corresponding to _ϕX (t)_ = e[−] _[c]_[|] _[t]_[|] for _c >_ 0. Using the fact that e[−] _[ixt]_ = cos _(tx)_ − _i_ sin _(tx)_ and separating negative and positive _t_ , 

**==> picture [246 x 88] intentionally omitted <==**

With the substitution _u_ = − _ct_ in the two integrals, _u_ = _ct_ in the last two, and the basic facts (1.43), this simplifies to 

**==> picture [261 x 25] intentionally omitted <==**

To resolve this for _x_ ̸= _t_ = _ux/c_ and _s_ = 1 _/x_ , and then use (1.42) to get 

**==> picture [240 x 58] intentionally omitted <==**

which is the Cauchy distribution with scale _c_ . This integral also follows from (I.A.24) with _a_ = −1 and _b_ = _x/c_ . 

Observe that _ϕX_ is real and _fX_ is symmetric about zero. ■ 

We showed above that exp _(z)_ = exp _(z)_ , which implies e[−] _[itx]_ = e _[itx]_ . We also saw above that _z_ 1 _z_ 2 = _z_ 1 _z_ 2, _ϕX (_ − _t)_ = _ϕX (t)_ , and _z_ + _z_ = 2 Re _(z)_ . Then, with _v_ = − _t_ , 

**==> picture [267 x 57] intentionally omitted <==**

**1.2 Characteristic functions** 33 

so that, for _X_ continuous, (1.54) is 

**==> picture [294 x 89] intentionally omitted <==**

A similar calculation is done for the discrete case. Thus, the inversion formulae can also be written as 

**==> picture [261 x 37] intentionally omitted <==**

in the discrete case and 

**==> picture [259 x 37] intentionally omitted <==**

in the continuous case. These could be more suitable for numeric work than their counterparts (1.53) and (1.54) if a ‘canned’ integration routine is available but which does not support complex arithmetic. 

_**Remark**_ **:** In practice, the integral in (1.59) needs to be truncated at a point such that a specified degree of accuracy will be obtained. Ideally, one would accomplish this by algebraically determining an upper limit on the tail value of the integral. Less satisfactory, but still useful, is to verify that the absolute value of the integrand is, after some point, monotonically decreasing at a fast enough rate, and one then evaluates and accumulates the integral over contiguous pieces of the real line (possibly doubling in size each step) until the contribution to the integral is below a given threshold. 

To avoid having to determine the upper bound in the integral, one can transform the integrand such that the range of integration is over a finite interval, say _(_ 0 _,_ 1 _)_ . One way of achieving this is via the substitution _u_ = 1 _/ (_ 1 + _t)_ (so that _t_ = _(_ 1 − _u) /u_ and d _t_ = − _u_[−][2] d _u_ ), which leads to 

**==> picture [331 x 26] intentionally omitted <==**

Alternatively, use of _u_ = _t/ (t_ + 1 _)_ in (1.59) leads to 

**==> picture [269 x 27] intentionally omitted <==**

34 **Generating functions** 

Use of (1.61) is actually equivalent to (1.60) and just results in the same integrand, flipped over the _u_ = 1 _/_ 2 axis. There are two caveats to this approach. First, as the integrand in (1.60) cannot be evaluated at zero, a similar problem remains in the sense of determining how close to zero the lower integration limit should be chosen (and similarly for (1.61) at the upper bound of one). Second, the transformation (1.60) or (1.61) could induce pathological oscillatory behaviour in the integrand, making it difficult, or impossible, to accurately integrate. This is the case in Example 1.23 and Problem 1.11. ■ 

- ⊖ _**Example 1.23**_ Problem 1.13 shows that the c.f. of _L_ ∼ Lap _(_ 0 _,_ 1 _)_ is given by _ϕL (t)_ = �1 + _t_[2][�][−][1] . Thus, _L/λ_ ∼ Lap _(_ 0 _, λ)_ has c.f. 

**==> picture [268 x 16] intentionally omitted <==**

From Example I.9.5, we know that _X_ − _Y_ ∼ Lap _(_ 0 _, λ)_ , where _X, Y_ i _._ ∼i _._ d _._ Exp _(λ)_ , so that _ϕX_ − _Y (t)_ = �1 + _t_[2] _/λ_[2][�][−][1] . This result is generalized in Example 2.10, which shows that if _X, Y_ i _._ ∼i _._ d _._ Gam _(a, b)_ , then the c.f. of _D_ = _X_ − _Y_ is _ϕD (t)_ =[�] 1 + _t_[2] _/b_[2][�][−] _[a]_ . From (I.6.3) and (I.7.9), Var _(D)_ = 2 _a/b_[2] , so that setting _b_ = √2 _a_ gives a unit variance. The p.d.f. is symmetric about zero, which is obvious from the definition of _D_ , and also because _ϕD_ is real. 

For _a_ ̸= 1, _ϕD (t)_ is not recognized to be the c.f. of any common random variable, so the inversion formulae need to be applied to compute the p.d.f. of _D_ . To use (1.59), a finite value for the upper limit of integration is required, and a plot of the integrand for _a_ = 1 and a few _x_ -values confirms that 200 is adequate for reasonable accuracy. The program in Listing 1.3 can be used to compute the p.d.f. over a grid of _x_ -values. As _a_ decreases, the tails of the distribution become fatter. The reader is encouraged to confirm that the use of transformation (1.60) is problematic in this case. See also Example 7.19 for another way of computing the p.d.f. ■ 

function f = pdfinvgamdiff(xvec,a,b) lo=1e-8; hi=200; tol=1e-8; xl=length(xvec); f=zeros(xl,1); for loop=1:xl x=xvec(loop); f(loop)=quadl(@gammdiffcf,lo,hi,tol,[],x,a,b) / pi; end; 

function I=gammdiffcf(tvec,x,a,b); for ii=1:length(tvec) t=tvec(ii); cf=(1+(t/b).^2).^(-a); z =exp(-i*t*x).*cf; I(ii)=real(z); end 

**Program Listing 1.3** Computes the p.d.f., based on (1.59) with an upper integral limit of 200, of the difference of two i.i.d. Gam _(a, b)_ r.v.s at the values in the vector xvec 

- ⊚ _**Example 1.24**_ Let _X_ 1 _, X_ 2 be continuous r.v.s with joint p.d.f. _fX_ 1 _,X_ 2, joint c.f. _ϕX_ 1 _,X_ 2, and such that Pr _(X_ 2 _>_ 0 _)_ = 1 and E[ _X_ 2] = _µ_ 2 _<_ ∞. Geary (1944) showed 

**1.2 Characteristic functions** 35 

that the density of _R_ = _X_ 1 _/X_ 2 can be written 

**==> picture [272 x 26] intentionally omitted <==**

To prove this, as in Daniels (1954), consider a new density 

**==> picture [145 x 22] intentionally omitted <==**

and observe that 

**==> picture [300 x 56] intentionally omitted <==**

_W_ = _Y_ 1 − _rY_ 2, and use a result in Section I.8.2.6 (or a straightforward multivariate transformation) to get 

**==> picture [162 x 24] intentionally omitted <==**

Then 

**==> picture [327 x 25] intentionally omitted <==**

where the last equality follows from (2.10), as derived later in Section 2.2. Hence, from (1.54), 

**==> picture [167 x 25] intentionally omitted <==**

where 

**==> picture [234 x 14] intentionally omitted <==**

It remains to show that 

**==> picture [140 x 24] intentionally omitted <==**

which follows because 

**==> picture [294 x 87] intentionally omitted <==**

36 **Generating functions** 

**==> picture [219 x 55] intentionally omitted <==**

in Section I.A.3.4 and (1.46). 

A similar derivation shows that the m.g.f. of _W_ , if it exists, is 

**==> picture [256 x 24] intentionally omitted <==**

so that 

**==> picture [220 x 10] intentionally omitted <==**

where _W_ has m.g.f. (1.63). ■ 

## **1.2.6 Inversion formulae for the c.d.f.** 

We begin with a result which has limited computational value, but is useful for establishing the uniqueness theorem and also can be used to establish (1.54). 

For the c.f. _ϕX_ of r.v. _X_ with c.d.f. _FX_ , L´evy (1925) showed that, if _FX_ is continuous at the two points _a_ ± _h_ , _h >_ 0, then 

**==> picture [328 x 39] intentionally omitted <==**

_Proof (outline)_ : This follows Wilks (1963, p. 116). We will require the identity 

**==> picture [277 x 25] intentionally omitted <==**

from (I.A.30), and the results from Example I.A.21, namely 

**==> picture [241 x 26] intentionally omitted <==**

and 

**==> picture [295 x 26] intentionally omitted <==**

Let 

**==> picture [223 x 59] intentionally omitted <==**

**1.2 Characteristic functions** 37 

**==> picture [171 x 57] intentionally omitted <==**

where the exchange of integrals can be and 

**==> picture [299 x 91] intentionally omitted <==**

Now, with _b_ = _t (x_ − _a_ + _h)_ and _c_ = _t (x_ − _a_ − _h)_ , 

**==> picture [154 x 22] intentionally omitted <==**

and (1.66) implies 

**==> picture [308 x 26] intentionally omitted <==**

It is easy to show (see Problem 1.14) that 

**==> picture [308 x 37] intentionally omitted <==**

so that, assuming the exchange of limit and integral and using the continuity of _FX_ at the two points _a_ ± _h_ , 

**==> picture [267 x 57] intentionally omitted <==**

which is (1.65). 

**==> picture [9 x 8] intentionally omitted <==**

## _**Remarks**_ **:** 

**(a)** If two r.v.s _X_ and _Y_ have the same c.f., then, from (1.65), 

**==> picture [222 x 10] intentionally omitted <==**

for all pairs of points _(a_ ± _h)_ for which _FX_ and _FY_ are continuous. This, together with the fact that _FX_ and _FY_ are right-continuous c.d.f.s, implies that _FX (x)_ = _FY (x)_ , i.e., the uniqueness theorem. 

38 **Generating functions** 

**(b)** It is also straightforward to derive the p.d.f. inversion formula (1.54) from (1.65); see Problem 1.15. ■ 

We now turn to expressions for the c.d.f. which lend themselves to computation. If the cumulant generating function exists, as is often the case, a useful integral expression for the c.d.f. is derived in Problem 1.12. More generally, Gil-Peleaz (1951) derived the inversion formula for continuous r.v. _X_ with c.f. _ϕX_ , 

**==> picture [293 x 38] intentionally omitted <==**

which can be proved as follows. 

_Proof (outline)_ : From the of _ϕX_ and expression (1.32) for sin _z_ , let 

**==> picture [215 x 91] intentionally omitted <==**

for 0 _< a < b <_ ∞. Also let 

**==> picture [188 x 38] intentionally omitted <==**

(which easily follows from (1.55) after substituting _y_ = _tz_ ), so that 

**==> picture [320 x 41] intentionally omitted <==**

Assuming the order of integration can be changed,[8] 

**==> picture [213 x 26] intentionally omitted <==**

and 

**==> picture [251 x 27] intentionally omitted <==**

from which (1.69) follows. 

**==> picture [9 x 8] intentionally omitted <==**

> 8 To verify that the order can be changed, one needs 

**==> picture [260 x 21] intentionally omitted <==**

**1.2 Characteristic functions** 39 

For numeric inversion purposes, an expression related to (1.69) is even more useful. As sin _(_ − _θ)_ = − sin _(θ)_ , 

**==> picture [316 x 56] intentionally omitted <==**

and 

**==> picture [224 x 56] intentionally omitted <==**

recalling Im _(a_ + _bi)_ = _b_ . That is, 

**==> picture [244 x 25] intentionally omitted <==**

where, using (1.36), 

**==> picture [289 x 23] intentionally omitted <==**

As in (1.60) and (1.61), (1.70) can sometimes be more effectively computed as either 

**==> picture [264 x 26] intentionally omitted <==**

or 

**==> picture [278 x 27] intentionally omitted <==**

⊖ _**Example 1.25**_ For _n, θ_ ∈ R _>_ 0, let _X_ be the r.v. with 

**==> picture [262 x 26] intentionally omitted <==**

which is the c.f. of a so-called _noncentral χ_[2] _distribution_ with _n_ degrees of freedom and noncentrality parameter _θ_ . Let _zx(t)_ = e[−] _[itx] ϕX(t)_ . From (1.37) and the results in Examples 1.14 and 1.15, 

**==> picture [286 x 58] intentionally omitted <==**

40 **Generating functions** 

and 

**==> picture [280 x 23] intentionally omitted <==**

so that (1.70) yields the impressive looking 

**==> picture [330 x 30] intentionally omitted <==**

(Other, more preferable, methods to compute _FX_ will be discussed in Chapter 10.) The next section discusses a method of computing the p.d.f. ■ 

## **1.3 Use of the fast Fourier transform** a 

The fast Fourier transform (FFT) is a numerical procedure which vastly speeds up the calculation of the discrete Fourier transform (DFT), to be discussed below. The FFT is rightfully considered to be one of the most important scientific developments in the twentieth century because of its applicability to a vast variety of fields, from medicine to financial option pricing (see, for example, Carr and Madan, 1999), not to mention signal processing and electrical engineering. For our purposes, the application of interest is the fast numeric inversion of the characteristic function of a random variable for a (potentially large) grid of points. For a small number of points, the numeric integration methods of Sections 1.2.5 and 1.2.6 are certainly adequate, but if, say, a plot of the p.d.f. is required, or, more importantly, a likelihood calculation (which involves the evaluation of the p.d.f. at all the observed data points), then such methods are far too slow for practical use. For example, in financial applications, one often has thousands of observations. 

A full appreciation of the FFT requires a book-length treatment, as well as a deeper understanding of the mathematics of Fourier analysis. Our goal here is far more modest; we wish to gain a heuristic, basic understanding of Fourier series, Fourier transforms, and the FFT, and concentrate on their use for inverting the c.f. 

## **1.3.1 Fourier series** 

We begin with a rudimentary discussion of Fourier series, based on the presentations in Dyke (2001) and Schiff (1999), which are both highly recommended starting points for students who wish to pursue the subject further. More advanced but still accessible treatments are provided in Bachman, Narici and Beckenstein (2000) and Beerends _et al._ (2003). 

Consider the _periodic function_ shown in Figure 1.6, as a function of time _t_ in, say, seconds. The _period_ is the time (in seconds) it takes for the function to repeat, and its _frequency_ is the number of times the wave repeats in a given time unit, say one second. Because the function in Figure 1.6 (apparently) repeats every one second, 

**1.3 Use of the fast Fourier transform** 41 

its _fundamental period_ is _T_ = 1, and its _fundamental frequency_ is _f_ = 1 _/T_ . The trigonometric functions sin and cos are natural period functions, and form the basis into which many periodic functions can be decomposed. 

Let _θ_ denote the angle in the usual depiction of the unit circle (similar to that in Figure 1.2), measured in radians (the arc length), of which the total length around the circle is 2 _π_ . Let _θ_ be the function of time _t_ given by _θ(t)_ = _ωt_ , so that _ω_ is the _angular velocity_ . If we take _ω_ = 2 _π/T_ and let _t_ move from 0 to _T_ , then _θ(t)_ = _ωt_ will move from zero to 2 _π_ , and thus cos _(ωt)_ will make one complete cycle, and similarly for sin. Now with _n_ ∈ N, cos _(nωt)_ will make _n_ complete cycles, where the angular velocity is _nω_ . This (hopefully) motivates one to consider using cos _(nωt)_ and sin _(nωt)_ , for _n_ = 0 _,_ 1 _, . . . ,_ as a ‘basis’, in some sense, for decomposing periodic functions such as that shown in Figure 1.6. That is, we wish to express a periodic function _g_ with fundamental period _T_ as 

**==> picture [290 x 30] intentionally omitted <==**

where the _ai_ and _bi_ represent the _amplitudes_ of the components. Notice that, for _n_ = 0, cos _(nωt)_ = 1 and sin _(nωt)_ = 0, so that _a_ 0 is the constant term of the function, and there is no _b_ 0 term. The function shown in Figure 1.6 is the weighted sum of four sin terms. Notice that if _n_ is not an integer, then cos _(nωt)_ will not coincide at _t_ = 0 and _t_ = _T_ , and so will not be of value for decomposing functions with fundamental period _T_ . 

**==> picture [224 x 170] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>0.8<br>0.6<br>0.4<br>0.2<br>0<br>−0.2<br>−0.4<br>−0.6<br>−0.8<br>−1<br>1 2 3<br>**----- End of picture text -----**<br>


**Figure 1.6** The periodic function (1.75) as a function of _t_ , with all _ai_ = 0, _b_ 1 = 0 _._ 1, _b_ 2 = 0 _._ 4, _b_ 3 = 0 _._ 2, _b_ 4 = 0 _._ 3, and fundamental period _T_ = 1 

Recall from linear algebra the concepts of basis, span, dimension, orthogonality, linear independence, and orthonormal basis. In particular, for a given set _S_ of vectors in R _[n]_ , an orthonormal basis _B_ can be constructed (e.g., via the Gramm–Schmidt process), such that any vector _v_ which belongs to the span of _S_ can be uniquely represented by the elements in _B_ . The natural orthonormal basis for R _[n]_ is the set of unit vectors 

42 **Generating functions** 

**e** 1 = _(_ 1 _,_ 0 _, . . . ,_ 0 _)_[′] _,_ **e** 2 = _(_ 0 _,_ 1 _,_ 0 _, . . . ,_ 0 _)_[′] _, . . . ,_ **e** _n_ = _(_ 0 _, . . . ,_ 0 _,_ 1 _)_[′] , which are orthonormal because the inner product (in this case, the dot product) of **e** _i_ with itself is one, i.e., ⟨ **e** _i,_ **e** _i_ ⟩= 1, and that of **e** _i_ and **e** _j_ , _i_ ̸= _j_ , is zero. If **v** ∈ R _[n]_ , then it is trivial to see that, with the **e** _i_ so defined, 

**==> picture [217 x 30] intentionally omitted <==**

However, (1.76) holds for any orthonormal basis of R _[n]_ . To illustrate, take _n_ = 3 and the nonorthogonal basis **a** 1 = _(_ 1 _,_ 0 _,_ 0 _)_[′] , **a** 2 = _(_ 1 _,_ 1 _,_ 0 _)_[′] , **a** 3 = _(_ 1 _,_ 1 _,_ 1 _)_[′] , and use Gramm–Schmidt to orthonormalize this; in Matlab, this is done with 

A=[1,0,0; 1,1,0; 1,1,1]’, oA=orth(A) 

Then type 

v=[1,5,-3]’; a=zeros(3,1); for i=1:3, a = a + ( v’ * oA(:,i) ) * oA(:,i) ; end, a 

to verify the claim. 

In the Fourier series setting, it is helpful and common to start with taking _T_ = 2 _π_ , so that _ω_ = 1, and assuming that _f_ is defined over [− _π, π_ ], and periodic, such that _g(x)_ = _g(x_ + _T )_ = _g(x_ + 2 _π)_ , _x_ ∈ R. (This range is easily extended to [− _r, r_ ] for any _r >_ 0, or to [0 _, T_ ], for any _T >_ 0, as seen below.) Then we are interested in the sequence of functions 

**==> picture [135 x 12] intentionally omitted <==**

because it forms an _infinite orthonormal basis_[9] for the set of (piecewise) continuous functions on [− _π, π_ ] with respect to the inner product 

**==> picture [240 x 24] intentionally omitted <==**

where _g_ is the complex conjugate of function _g_ . It is straightforward to verify orthonormality of these functions, the easiest of which is 

**==> picture [130 x 25] intentionally omitted <==**

The others require the use of basic trigonometric identities. For example, as cos[2] _(x)_ + sin[2] _(x)_ = 1 and, from (I.A.23b), cos _(x_ + _y)_ = cos _x_ cos _y_ − sin _x_ sin _y_ , we have cos _(_ 2 _x)_ = cos[2] _(x)_ − sin[2] _(x)_ = 1 − 2 sin[2] _(x)_ , implying 

**==> picture [298 x 24] intentionally omitted <==**

> 9 The concept of an infinite orthonormal basis is the cornerstone of the theory of so-called Hilbert spaces, and usually discussed in the framework of functional analysis. This is a fundamentally important branch of mathematics, with numerous real applications, including many in probability and statistics. Very accessible introductions are given by Light (1990) and Ha (2006). 

**1.3 Use of the fast Fourier transform** 43 

Again using (I.A.23b), and the fact that cos _(t)_ = cos _(_ − _t)_ , 

**==> picture [200 x 28] intentionally omitted <==**

and summing, 

**==> picture [198 x 10] intentionally omitted <==**

we see, for _m_ ̸= _n_ , that 

**==> picture [290 x 57] intentionally omitted <==**

The reader is encouraged to verify similarly that ⟨cos _(nt),_ cos _(nt)_ ⟩= 1, ⟨1 _,_ cos _(nt)_ ⟩ = ⟨1 _,_ sin _(nt)_ ⟩= 0, ⟨sin _(mt),_ cos _(nt)_ ⟩= 0, and ⟨cos _(mt),_ sin _(nt)_ ⟩= 0. Thus, based on (1.76), it would appear that 

**==> picture [156 x 26] intentionally omitted <==**

**==> picture [337 x 25] intentionally omitted <==**

and the Fourier series of _g_ is _g(t)_ = _a_ 0 _/_ √2 +[�][∞] _n_ =1 � _an_ cos _(nt)_ + _bn_ sin _(nt)_ �. Equivalently, and often seen, one writes 

**==> picture [270 x 30] intentionally omitted <==**

with 

**==> picture [352 x 36] intentionally omitted <==**

so that the expression for _an_ includes _n_ = 0 (and, as sin _(_ 0 _)_ = 0, _b_ 0 = 0). The values of the _ai_ and _bi_ can be informally verified by multiplying the expression in (1.78) by, say, cos _(nt)_ , and integrating termwise. 

## _**Remarks**_ **:** 

**(a)** The rigorous justification of termwise integration in (1.78) requires more mathematical sophistication, one requirement of which is that lim _i_ →∞ ⟨ **v** _,_ **e** _i_ ⟩= 0, where the 

44 **Generating functions** 

**e** _i_ form an orthonormal basis for some space _V_ , and **v** ∈ _V_ . As a practical matter, the decomposition (1.75) will involve only a finite number of terms, with all the higher-frequency components being implicitly set to zero. 

**(b)** Recall that an even function is symmetric about zero, i.e., _g_ : _D_ �→ R is even if _g(_ − _x)_ = _g(x)_ for all _x_ ∈ _D_ , and _g_ is odd if _g(_ − _x)_ = − _g(x)_ (see the remarks after Example I.A.27. Thus, cos is even, and sin is odd, which implies that, if _g_ is an even function and it has a Fourier expansion (1.75), then it will have no sin terms, i.e., all the _bi_ = 0, and likewise, if _g_ is odd, then _ai_ = 0, _i_ ≥ 1. ■ 

- ⊖ _**Example 1.26**_ Let _g_ be the periodic function with _g (t)_ = _t_[2] for − _r_ ≤ _t_ ≤ _r_ , _r >_ 0, and such that _g (t)_ = _g (t_ + 2 _r)_ . To deal with the fact that the range is relaxed such that _r_ need not be _π_ , observe that if − _r_ ≤ _t_ ≤ _r_ , then − _π < πt/r < π_ , so that 

**==> picture [292 x 20] intentionally omitted <==**

i.e., the function _s_ has period 2 _r_ , and likewise for _c (t)_ := cos _(πt/r)_ . Thus, 

**==> picture [292 x 68] intentionally omitted <==**

where 

**==> picture [329 x 25] intentionally omitted <==**

which, in this case, are 

**==> picture [315 x 74] intentionally omitted <==**

having used repeated integration by parts for _an_ , and where the _bn_ are zero because _f_ is an even function. Thus, 

**==> picture [267 x 30] intentionally omitted <==**

Figure 1.7 plots (1.82) for _r_ = _N_ terms. Series (1.82) with _t_ = 0 and _r_ = _π_ implies 0[2] = _π_[2] _/_ 3 + 4[�][∞] _n_ =1 _[(]_[−][1] _[)][n][ n]_[−][2][,][i.e.,] 

**==> picture [117 x 24] intentionally omitted <==**

**1.3 Use of the fast Fourier transform** 45 

**==> picture [218 x 171] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>0.9 N = 1<br>N = 2<br>0.8 N = 30<br>0.7<br>0.6<br>0.5<br>0.4<br>0.3<br>0.2<br>0.1<br>0<br>−3 −2 −1 0 1 2 3<br>**----- End of picture text -----**<br>


**Figure 1.7** Fourier series (1.82) for _r_ = 1, truncating the infinite sum to have _N_ terms and, with _t_ = _π_ = _r_ , _π_[2] = _π_[2] _/_ 3 + 4[�][∞] _n_ =1 _[n]_[−][2][,][i.e.,] 

**==> picture [59 x 30] intentionally omitted <==**

which was stated without proof in (I.A.88). 

■ 

- ⊖ _**Example 1.27**_ Assume that _g (t)_ = _t_[2] − _t_ for _t_ ∈ [0 _, T_ ], and _g (t)_ = _g (t_ + _T )_ . This is plotted in Figure 1.8 for _T_ = 2, using the Matlab code 

g=[]; T=2; for t=0:0.01:4*T u=t; while u>T, u=u-T; end, g=[g u^2-u]; end h=plot(0:0.01:4*T,g,’r.’), set(h,’MarkerSize’,3) 

Similar to Example 1.26, it is straightforward to verify that, for a periodic function defined on _t_ ∈ [0 _, T_ ] and such that _g (t)_ = _g (t_ + _T )_ , 

**==> picture [305 x 30] intentionally omitted <==**

with, for _n_ = 0 _,_ 1 _,_ 2 _, . . . ,_ 

**==> picture [323 x 26] intentionally omitted <==**

In this case, a bit of straightforward work yields 

**==> picture [338 x 24] intentionally omitted <==**

46 **Generating functions** 

**==> picture [222 x 171] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>1.5<br>1<br>0.5<br>0<br>−0.5<br>0 1 2 3 4 5 6 7 8<br>**----- End of picture text -----**<br>


**Figure 1.8** The periodic function _g (t)_ = _t_[2] − _t_ for _t_ ∈ [0 _, T_ ], _T_ = 2, with _g (t)_ = _f (t_ + _T )_ and Figure 1.9 plots (1.83) with (1.85), for several values of _N_ , the truncation value of the infinite sum. We see that, compared to the function in Example 1.26, _N_ has to be quite large to obtain reasonable accuracy. ■ 

**==> picture [222 x 171] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>1.5<br>N = 5<br>N = 40<br>N = 200<br>1<br>0.5<br>0<br>0 0.5 1 1.5 2<br>**----- End of picture text -----**<br>


**Figure 1.9** Approximation (1.83) and (1.85) to the function shown in Figure 1.8, truncating the infinite sum to have _N_ terms 

From (1.32) and (1.83), 

**==> picture [254 x 67] intentionally omitted <==**

**1.3 Use of the fast Fourier transform** 47 

and from (1.84), for _n_ ≥ 1, 

**==> picture [322 x 164] intentionally omitted <==**

so that 

yielding 

where 

**==> picture [338 x 26] intentionally omitted <==**

The two terms in the sum are easily combined to give the _complex Fourier series expansion_ 

**==> picture [333 x 44] intentionally omitted <==**

(Note that the term with _n_ = 0 is correct.) As a check, note that, for _k_ = _(n_ − _m)_ ̸= 0, 

**==> picture [356 x 55] intentionally omitted <==**

so that 

**==> picture [152 x 27] intentionally omitted <==**

i.e., the expression for _Cm_ from (1.86) is (assuming the validity of exchanging sum and integral) 

**==> picture [246 x 68] intentionally omitted <==**

48 **Generating functions** 

as expected. It should be clear from the form of (1.86) that, if we started with _g_ on [− _r, r_ ] for _r >_ 0, periodic with period _T_ = 2 _r_ such that _g (x)_ = _g (x_ + 2 _r)_ , then 

**==> picture [340 x 29] intentionally omitted <==**

which the reader is encouraged to check using (1.80) and (1.81). 

## **1.3.2 Discrete and fast Fourier transforms** 

Based on (1.86), it would (informally) seem natural to construct a discrete version of the _Cn_ by taking 

**==> picture [278 x 31] intentionally omitted <==**

where _gt_ = _g (t)_ , with the subscript serving as a reminder that _g_ is evaluated at discrete points. For vector **g** = _(g_ 0 _, . . . , gT_ −1 _)_ , we will write **G** = _F (_ **g** _)_ , where **G** = _(G_ 0 _, . . . , GT_ −1 _)_ . Expression (1.88) is the definition of the _(forward, complex) discrete Fourier transform_ , or DFT. The _T_ values of _gt_ can be recovered from the _inverse discrete Fourier transform_ , defined as 

**==> picture [268 x 32] intentionally omitted <==**

and we write **g** = _F_[−][1] _(_ **G** _)_ . The programs in Listings 1.4 and 1.5 compute (1.88) and (1.89), respectively. 

function G=dft(g) T=length(g); z=exp(-2*pi*i/T); G=zeros(T,1); t=0:(T-1); for n=0:(T-1), w=z.^(t*n); G(n+1)=sum(g.*w’); end, G=G/T; 

**Program Listing 1.4** The forward discrete Fourier transform (1.88) 

function g=idft(G) T=length(G); z=exp(2*pi*i/T); g=zeros(T,1); t=0:(T-1); for n=0:(T-1), w=z.^(t*n); g(n+1)=sum(G.*w’); end 

**Program Listing 1.5** The inverse discrete Fourier transform (1.89) 

Function _F_[−][1] is the inverse of _F_ in the sense that, for a set of complex numbers **g** = _(g_ 0 _, . . . , gT_ −1 _)_ , **g** = _F_[−][1] _(F (_ **g** _))_ . To see this, let **G** = _F (_ **g** _)_ and define _zT_ := e[2] _[πi/T]_ . From (1.89) and (1.88), the _t_ th element of _F_[−][1] _(_ **G** _)_ , for _t_ ∈{0 _,_ 1 _, . . . , T_ − 1}, is 

**==> picture [349 x 31] intentionally omitted <==**

**1.3 Use of the fast Fourier transform** 49 

Now recalling (1.38), we see that, if _s_ = _t_ , then the inner sum is _T_ , and zero otherwise, so that the _t_ th element of _F_[−][1] _(_ **G** _)_ is _gt_ . This holds for all _t_ ∈{0 _,_ 1 _, . . . , T_ − 1}, so that _F_[−][1] _(F (_ **g** _))_ = **g** . This is numerically illustrated in the program in Listing 1.6. 

T=2^8; g=randn(T,1)+i*randn(T,1); G=dft(g); gg=idft(G); max(abs(g-gg)) 

**Program Listing 1.6** Illustrates numerically that **g** = _F_[−][1] _(F (_ **g** _))_ 

The _fast Fourier transform_ , or FFT, is the DFT, but calculated in a judicious manner which capitalizes on redundancies. Numerous algorithms exist which are optimized for various situations, the simplest being when _T_ = 2 _[p]_ is a power of 2, which we illustrate. As in Cern´y[ˇ] (2004, Section 7.4.1), splitting the DFT (1.88) into even and odd indices gives, with 0 ≤ _n_ ≤ _T_ − 1 and _zT_ := e[−][2] _[πi/T]_ , 

**==> picture [295 x 71] intentionally omitted <==**

**==> picture [49 x 9] intentionally omitted <==**

As _zT[T /]_[2] = �e[−][2] _[πi/T]_[ �] _[T /]_[2] = e[−] _[πi]_ = −1 and _zT[T]_[=][ e][−][2] _[πi]_[=][ 1,][the][DFT][of][the] _(n_ + _T /_ 2 _)_ th element is 

**==> picture [285 x 128] intentionally omitted <==**

so that the sums _S_ 1 and _S_ 2 only need to be computed for _n_ = 0 _,_ 1 _, . . . , (T /_ 2 _)_ − 1. Recalling that _T_ is a power of 2, this procedure can be applied to _S_ 1 and _S_ 2, and so on, _p_ times. It is easy to show that this recursive method will require, approximately, of the order of _T (_ log2 _(T )_ + 1 _)_ complex-number multiplications, while the DFT requires of the order of _T_[2] . For _T_ = 2[6] = 64 data points, the ratio _T /_ log2 _(T )_ is about 10, i.e., the FFT is 10 times faster, while with _T_ = 2[10] = 1024 data points, the FFT is about 100 times faster. 

In Matlab (version 7.1), the command fft is implemented in such a way that it computes (what we, and most books, call) the inverse Fourier transform (1.89), while 

50 **Generating functions** 

the command ifft computes the DFT (1.88).[10] This is illustrated in the code in Listing 1.7. 

T=2^10; g=randn(T,1)+i*randn(T,1); s=cputime; G1=dft(g); t1=cputime-s % how long does the direct DFT take? s=cputime; for r=1:1000, G2=ifft(g); end, t2=(cputime-s)/1000 timeratio=t1/t2 % compare to the FFT thedifference = max(abs(G1-G2)) % is zero, up to roundoff error 

**Program Listing 1.7** The DFT (1.88) is computed via the FFT by calling Matlab’s ifft command 

## **1.3.3 Applying the FFT to c.f. inversion** 

Similar to Cern´y[ˇ] (2004, Section 7.5.3), let _X_ be a continuous random variable with p.d.f. _fX_ and c.f. _ϕX_ , so that, for _ℓ, u_ ∈ R and _T_ ∈ N, 

**==> picture [327 x 31] intentionally omitted <==**

with 

**==> picture [238 x 22] intentionally omitted <==**

whereby the second approximation is valid (in the sense that it can be made arbitrarily accurate by choosing _T_ large enough) from the definition of the Riemann integral, and the first approximation is valid (in the sense that it can be made arbitrarily accurate by choosing − _ℓ_ and _u_ large enough) because, as an improper integral, _ϕX_ exists, and we _assume_ that _f_ is such that lim _x_ →∞ _fX (x)_ = lim _x_ →−∞ _fX (x)_ = 0. (While virtually all p.d.f.s in practice will satisfy this assumption, it is not true that if _fX_ is a proper continuous p.d.f., then lim _x_ →∞ _fX (x)_ = lim _x_ →−∞ _fX (x)_ = 0. See Problem 1.20.) 

We assume that _ϕX (s)_ is numerically available for any _s_ , and it is the _Pn_ which we wish to recover. This will be done using the DFT (via the FFT). With the inverse DFT (1.89) in mind, dividing both sides of (1.90) by e _[isℓ]_ and equating _sn (�x)_ with 2 _πnt/T_ gives 

**==> picture [292 x 32] intentionally omitted <==**

yielding **g** = _F_[−][1] _(_ **P** _)_ , with **g** = _(g_ 0 _, . . . , gT_ −1 _)_ and **P** = _(P_ 0 _, . . . , PT_ −1 _)_ . As _s (�x)_ = 2 _πt/T_ , it makes sense to take a _T_ -length grid of _s_ -values as, say, 

**==> picture [200 x 24] intentionally omitted <==**

> 10 To make matters more confusing, according to the Matlab’s help file on its FFT, it defines the DFT and its inverse as we do (except for where the factor 1 _/T_ is placed), but this is not what they compute. 

**1.3 Use of the fast Fourier transform** 51 

so _gt_ ≈ _ϕX (st )_ e[−] _[is][t][ℓ]_ from (1.91). The relation between _F_ and _F_[−][1] implies **P** = _F (_ **g** _)_ , so applying the DFT (via the FFT) to **g** yields **P** , the _n_ th element of which is _Pn_ = _fX (xn) �x_ . Finally, dividing this **P** by _�x_ yields the p.d.f. of _X_ at the _T_ -length grid of _x_ -values _ℓ, ℓ_ + _(�x) , . . . , ℓ_ + _(T_ − 1 _) (�x)_ ≈ _u_ . Clearly, choosing _(�x)_ small and _T_ large (and _ℓ_ and _u_ appropriately) will yield greater accuracy, though the higher _T_ is, the longer the FFT calculation. Typically, _T_ is chosen as a power of 2, so that the most efficient FFT algorithms are possible. The code in Listing 1.8 implements this for inverting the normal and _χ_[2] characteristic functions, and plots the RPE of the computed p.d.f. versus the true p.d.f. 

T=2^15; dx=0.002; % tuning parameters which influence quality % ell is the lower limit in finite integral approximation to the c.f. ell=-3; % use this when inverting the standard normal. ell=0; % use 0 for the chi^2. t=-(T/2):(T/2)-1; s = 2*pi*t/T/dx; %%%%%%%%%%%%% Choose the c.f. %%%%%%%%%%%%%%%%%%%%%%%%%%%% phi = exp(-(s.^2)/2); % the standard normal c.f. % df=4; phi = (1-2*i*s).^(-df/2); % the chi^2(df) c.f. %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% g = phi.*exp(-i*s*ell); P=ifft(g); % Remember: in Matlab, ifft computes the DFT pdf = P/dx; %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% if max(abs(imag(pdf)))>1e-7, ’problem!’, end %% There should be no imaginary part, so check for this %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% f=abs(pdf); f=f(end:-1:1); % this is necessary. %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% x=ell+(dx/1):dx:T*dx; % next 2 lines in case x is off by one if length(x)<length(f), x=[x (T+1)*dx]; end if length(x)>length(f), x=x(1:end-1); end xup=4; % set to around 20 for the chi^2 loc=find(diff(x>xup)); % just up to x=xup x=x(10:loc); f=f(10:loc); true = normpdf(x); plot(x,100*(f-true)./true) %true = chi2pdf(x,df); plot(x,100*(f-true)./true) 

**Program Listing 1.8** Illustrates the use of the FFT for inverting the standard normal c.f., or the _χ_[2] , at an equally spaced grid of points. The program in Listing 1.9 is similar, but is more advanced and is recommended in practice 

The implementation in Listing 1.8 can be improved in several ways. One is to dynamically choose the step size _�x_ and the exponent _p_ in the grid size _T_ = 2 _[p]_ as 

52 **Generating functions** 

a function of where the density is to be calculated. This requires having an upper bound on _p_ based on available computer memory required for the FFT. In addition, for given values of _p_ and _�x_ (i.e., for the same computational cost), higher accuracy can be obtained by using a variation on the above method, as detailed in Mittnik, Doganoglu and Chenyao (1999) and the references therein. We implement this in the program in Listing 1.9; it should be used in practice instead of the simpler code in Listing 1.8. 

Moreover, the program in Listing 1.8 only delivers the p.d.f. at an equally spaced grid of points. This is fine for plotting purposes, but if the likelihood is being calculated, the data points are almost certainly not equally spaced. If the density of _X_ is desired at a particular set of points **z** = _(z_ 1 _, . . . , zk)_ , then, provided that _ℓ_ ≤ _z_ 1 and _zk_ ≤ _u_ , some form of interpolation can be used to get _fX (_ **z** _)_ . This could easily be accomplished by using the built-in Matlab function interp1, but this is problematic when a massive number of data points are involved (such as _T_ = 2[14] or more). As such, the program in Listing 1.9 calls the function wintp1, given in Listing 1.10, which sets up a moving window for the (linear) interpolation, resulting in a sizeable speed increase. 

function pdf=fftnoncentralchi2(z,df,noncen) % set the tuning parameters for the FFT pmax=18; step=0.01; p=14; maxz=round(max(abs(z)))+5; while((maxz/step+1)>2^(p-1)) p=p+1; end; if p > pmax, p=pmax; end if maxz/step+1 >2^(p-1) step=(maxz+1)*1.001/(2^(p-1)); end; % compute the pdf on a grid of points zs=sort(z); [xgrd,bigpdf]=runthefft(p,step, df,noncen); % Now use linear interpolation to get the pdf at the desired values. pdf=wintp1(xgrd,bigpdf,zs); function [x,p]=runthefft(n,h, df,noncen) n=2^n; x=(0:n-1)’*h-n*h/2; s=1/(h*n); t=2*pi*s*((0:n-1)’-n/2); sgn=ones(n,1); sgn(2:2:n)=-1*ones(n/2,1); %%%%%%%%%% This is now the c.f. %%%%%%%%%% CF = (1-2*i*t).^(-df/2) .* exp((i*t*noncen)./(1-2*i*t)); %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% phi=sgn.*CF; phi(n/2+1)=sgn(n/2+1); p=s.*abs(fft(phi)); 

**Program Listing 1.9** Uses the FFT and linear interpolation to invert the specified c.f. and compute the p.d.f. at the vector of points z. In this case, the c.f. corresponds to a noncentral _χ_[2] _(_ df,noncen _)_ random variable, as in (1.73). The code for function wintp1 is in Listing 1.10 

**1.4 Multivariate case** 53 

function r=wintp1(x,y,z,w) % interpolate with a window of size w on z. if nargin<4, w=length(z); end; m=length(z); n=floor(m/w); r=[]; for i=1:n dz=z((i-1)*w+1:i*w); k=interval(x,dz); t=intpol(x(k),y(k),dz); r=[r;t]; end; if (rem(m,w)~=0), e=rem(m,w); g=[n*w+1:n*w+e]; dz=z(g);k=interval(x,dz); t=intpol(x(k),y(k),dz); r=[r;t]; end; function i=interval(x,y) % find the x: min(x)<min(y) and max(x)> max(y) i1=find(x<min(y)); i2=find(x>max(y)); i=i1(size(i1,1)):i2(1); j=i(1); while (x(j)>y(1)), j=j-1; end; k=max(i); while(x(k)<max(y)), k=k+1; end; i=[(j:i(1)-1)’;i;(max(i)+1:k)’]; function r=intpol(x,y,z); % linear interp of z to f(x,y), needs min(x)< z < max(x) n=length(z); r=[]; j=1; i=1; while i<=n, flag=i; while (flag==i) if (z(i)>=x(j) & z(i)<x(j+1)) r=[r;y(j+1)-(x(j+1)-z(i))*(y(j+1)-y(j))/(x(j+1)-x(j))]; i=i+1; else, j=j+1; end; end; end; 

**Program Listing 1.10** Interpolation program called by the function in Listing 1.9. This was written by Toker Doganoglu and used in the implementation detailed in Mittnik, Doganoglu and Chenyao (1999) 

To illustrate, we use the c.f. in (1.73), corresponding to the noncentral _χ_[2] distribution. For _θ_ = 0, this reduces to the c.f. of the usual _χ_[2] r.v., so that we can easily check the results, while methods of computing the p.d.f. of the noncentral _χ_[2] distribution to machine precision are discussed in detail in Chapter 10. Figure 1.10 shows the p.d.f. as computed via program fftnoncentralchi2 using 5 degrees of freedom and several values of the noncentrality parameter _θ_ . What is remarkable is the massive cut in computation time compared to the use of the p.d.f. inversion formula in Section 1.2.5, which would have to be evaluated for each ordinate in Figure 1.10. 

## **1.4 Multivariate case** 

This section extends some of the ideas for univariate continuous r.v.s to the multivariate case. Paralleling the vector m.g.f., the c.f. of the _d_ -dimensional continuous random vector **X** = _(X_ 1 _, . . . , Xd )_ is given by 

**==> picture [218 x 13] intentionally omitted <==**

54 **Generating functions** 

**==> picture [222 x 168] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.16<br>q = 0<br>0.14 q = 3<br>q = 10<br>0.12<br>0.1<br>0.08<br>0.06<br>0.04<br>0.02<br>0<br>0 5 10 15 20 25<br>**----- End of picture text -----**<br>


**Figure 1.10** The noncentral _χ_[2] _(_ 5 _, θ)_ p.d.f. computed via the FFT 

where **t** = _(t_ 1 _, . . . , td )_ . The p.d.f. of **X** can be recovered by 

**==> picture [220 x 25] intentionally omitted <==**

which reduces to (1.54) when _d_ = 1. 

Consider the case when M _X_ exists, and _ϕX (t)_ = M _X(it)_ . In terms of the c.g.f. K **X** , the multivariate survivor function 

**==> picture [152 x 10] intentionally omitted <==**

can be computed as 

**==> picture [333 x 43] intentionally omitted <==**

where _ck_ ∈ R _>_ 0, _k_ = 1 _,_ 2 _, . . . , d_ , such that they are in the convergence region of K **X** . See Kolassa (2003, p. 276) for proof. Expression (1.93) reduces to (1.100), given below in Problem 1.12 for _d_ = 1. 

In the case where the c.g.f. is not available, or, more likely, the multivariate c.d.f. _F_ **X** is desired (instead of the survivor function), Shephard (1991) has generalized GilPeleaz’s univariate result to the _d_ -dimensional case when the mean of **X** exists. He shows that, for _d_ ≥ 2, 

**==> picture [268 x 32] intentionally omitted <==**

**1.5 Problems** 55 

**==> picture [249 x 12] intentionally omitted <==**

**==> picture [294 x 12] intentionally omitted <==**

is given by 

**==> picture [349 x 74] intentionally omitted <==**

where _t[η(t)]_[ =] _[ η(t)]_[ +] _[ η(]_[−] _[t)]_[.][(A][similar,][but][slightly][more][complicated][expression] which is also valid for _d_ = 1 is also given by Shephard). 

For the bivariate case _d_ = 2, use of (1.94) and (1.95) yields the expression 

**==> picture [359 x 98] intentionally omitted <==**

where 

Note that, given only _ϕ_ **X** _(t_ 1 _, t_ 2 _)_ , the univariate c.d.f.s _FX_ 1 _(x_ 1 _)_ and _FX_ 2 _(x_ 2 _)_ can be evaluated by univariate inversion of _ϕX_ 1 _(t_ 1 _)_ ≡ _ϕ_ **X** _(t_ 1 _,_ 0 _)_ and _ϕX_ 2 _(t_ 2 _)_ ≡ _ϕ_ **X** _(_ 0 _, t_ 2 _)_ , respectively. See Problem 1.21 for an illustration. 

## **1.5 Problems** 

Opportunity is missed by most people because it is dressed in overalls and looks like work. (Thomas Edison) 

It is common sense to take a method and try it; if it fails, admit it frankly and try another. But above all, try something. (Franklin D. Roosevelt) 

- **1.1.** ⋆ Derive the results in (1.9). 

- **1.2.** ⋆ Let _Y_ ∼ Lap _(_ 0 _,_ 1 _)_ . The raw integer moments of _Y_ were shown in Chapter I.7 to be E [ _Y[r]_ ] = _r_ !, _r_ = 0 _,_ 2 _,_ 4 _, . . . ,_ and E [ _Y[r]_ ] = 0, for odd _r_ . Verify these for the first six integer moments of _Y_ by using the m.g.f. Also show that the variance is 2 and the kurtosis is 6. 

- **1.3.** ⋆ Let _X_ ∼ Gam _(α, β)_ . Derive the m.g.f., expected value and variance of _Z_ = ln _X_ . Also compute Cov _(Z, X)_ . 

56 **Generating functions** 

- **1.4.** ⋆ Calculate the cumulant generating function and, from this, the mean, variance, skewness, and kurtosis of the binomial distribution with parameters _n_ and _p_ . What happens to the skewness and kurtosis as _n_ →∞? 

- **1.5.** ⋆ Let _X_ ∼ NBin _(r, p)_ , with p.m.f. (I.4.19), i.e., 

**==> picture [215 x 25] intentionally omitted <==**

- **(a)** Show that the m.g.f. of _X_ is 

**==> picture [268 x 26] intentionally omitted <==**

   - **(b)** Similar to Problem 1.4, use the c.g.f. to calculate the mean, variance, skewness, and kurtosis of _X_ . What happens to the skewness and kurtosis as _r_ →∞? 

   - **(c)** Using (1.97), calculate the c.g.f. of a geometric random variable _Y_ with p.m.f. (I.4.18), i.e., when the (single) success is counted. Use it to calculate the mean and variance of _Y_ . Extend this to the negative binomial case. 

- **1.6.** For _X_ ∼ Poi _(λ)_ , calculate the mean and variance using just the m.g.f. (i.e., not the c.g.f.). 

- **1.7.** ⋆ Let _X_ 1 _, . . . , Xk_ +1 be independent random variables, each from a Poisson distribution with parameters _λ_ 1 _, . . . , λk_ +1. 

   - **(a)** Derive the m.g.f. of _Y_ =[�] _[k] i_ =[+] 1[1] _[X][i]_[and][determine][its][distribution.] 

   - **(b)** Show that the conditional distribution of _X_ 1 _, . . . , Xk_ given _X_ 1 + · · · + _Xk_ +1 = _n_ is multinomial with the parameters _n_ , _λ_ 1 _/λ_ , _λ_ 2 _/λ_ , _. . . , λk/λ_ , where _λ_ = _λ_ 1 + · · · + _λk_ +1. Observe that this generalizes the result in (I.8.6) of Example I.8.4. 

- **1.8.** ⋆ For continuous positive random variable _X_ with m.g.f. M _X(t)_ , 

**==> picture [225 x 24] intentionally omitted <==**

and, more generally, 

**==> picture [249 x 24] intentionally omitted <==**

as shown by Cressie _et al._ (1981). 

**(a)** Let _Z_ ∼ Gam _(α, β)_ . Calculate E � _Z_[−] _[c]_[�] directly and using (1.99). ∞ **(b)** Prove (1.99). Hint: First verify that �0[e][−] _[tx][t][c]_[−][1][ d] _[t]_[=] _[ �(c) x]_[−] _[c]_[.] 

**1.5 Problems** 57 

- **1.9.** ⋆⋆ Show that the m.g.f. M _K(t)_ =: M _N(t)_ for the r.v. _K_ in Banach’s matchbox problem (see Problem I.4.13) with _N_ matches satisfies 

**==> picture [197 x 27] intentionally omitted <==**

Using this, compute M _N_[′] _[(t)]_[and][E][ [] _[K]_[].] (Contributed by Markus Haas) 

- **1.10.** Use (1.15) to compute E [ _Nm_ ]. 

(Contributed by Markus Haas) 

- **1.11.** ⋆ Let _X_ ∼ Unif _(_ 0 _,_ 1 _)_ , for which we certainly do not need inversion formulae to compute the p.d.f. and c.d.f., but their use is instructive. 

   - **(a)** Compute the c.f. _ϕX (t)_ . 

   - **(b)** For _FX_ = 0 _._ 5, the integrand in (1.70) has to be zero. Verify this directly. 

   - **(c)** Consider what happens to the integrand at the extremes of the range of integration in (1.70), i.e., with _z (t)_ and _g (t)_ as defined in (1.70), for _x_ ∈ _(_ 0 _,_ 1 _)_ , compute lim _t_ →∞ _z (t)_ , lim _t_ →∞ _g (t)_ , lim _t_ →0 _z (t)_ , and lim _t_ →0 _g (t)_ . 

   - **(d)** For this c.f., decide if the use of (1.70) or (1.71) is preferred. Using _x_ = 0 _._ 2, plot the integrands. 

- **1.12.** ⋆ Recall inversion formula (1.54), i.e., 

**==> picture [133 x 24] intentionally omitted <==**

for _X_ continuous. (Contributed by Simon Broda) 

- **(a)** Derive the expression in (1.56), i.e., 

**==> picture [170 x 26] intentionally omitted <==**

from (1.54). 

- **(b)** The integral in (1.56) can also be expressed as 

**==> picture [176 x 26] intentionally omitted <==**

where _c_ is an arbitrary real constant in the convergence strip of K _X_ . This is called the Fourier–Mellin integral and is a standard result in the theory of Laplace transforms; see Schiff (1999, Ch. 4). Write out the double integral for the survivor function 

**==> picture [160 x 25] intentionally omitted <==**

58 **Generating functions** 

exchange the order of the integrals, and that _c_ needs to be positive for this to produce the valid integral expression 

**==> picture [286 x 26] intentionally omitted <==**

Similarly, derive the expression for the c.d.f. given by 

**==> picture [290 x 26] intentionally omitted <==**

   - **(c)** Write a program to compute the c.d.f. based on the previous result, and compute it using the c.f. for the uniform distribution. 

- **1.13.** ⋆ As in Gut (2005, p. 442), a random variable _X_ is said to have an _infinitely divisible distribution_ iff, for each _n_ ∈ N, there exist i.i.d. r.v.s _Xn,k_ , 1 ≤ _k_ ≤ _n_ , such that 

**==> picture [61 x 30] intentionally omitted <==**

recalling (1.17). Equivalently, _X_ is has an divisible distribution iff 

**==> picture [238 x 14] intentionally omitted <==**

For example, if _ϕX (t)_ = e[−|] _[t]_[|] , then taking _ϕXn,_ 1 _(t)_ to be e[−|] _[t]_[|] _[/n]_ shows that 

**==> picture [113 x 14] intentionally omitted <==**

(See also Example 1.22). This demonstrates that a Cauchy random variable is infinitely divisible and, if _Xi_ ∼ Cau _(ci)_ , then _X_ =[�] _[n] i_ =1 _[X][i]_[∼][Cau] �� _ni_ =1 _[c][i]_ �. Let _X_ ∼ Lap _(_ 0 _,_ 1 _)_ . First show that the characteristic function of _X_ is given by 

**==> picture [89 x 16] intentionally omitted <==**

Then show that a Laplace r.v. is divisible. 

- **1.14.** ⋆ Verify (1.68). 

- **1.15.** ⋆ Derive (1.54) from (1.65). 

- **1.16.** Use Euler’s formula to show that _i[i]_ = e[−] _[π/]_[2] . 

- **1.17.** ⋆⋆ This problem proves some useful properties of the Laplace transform and is based on Schiff (1999). 

**1.5 Problems** 59 

**==> picture [337 x 60] intentionally omitted <==**

Prove that 

**==> picture [256 x 25] intentionally omitted <==**

i.e., that _F (s_ 0 _)_ = lim _s_ → _s_ 0 _F (s)_ . Hint: This amounts to showing that 

**==> picture [158 x 26] intentionally omitted <==**

is arbitrarily small for _s_ close to _s_ 0, and consider that 

**==> picture [310 x 57] intentionally omitted <==**

- **(b)** Recall Fubini’s theorem (I.A.159), which states that if _f_ : _A_ ⊂ R[2] → R is continuous and _A_ is closed and bounded, then 

**==> picture [255 x 26] intentionally omitted <==**

To extend this to 

**==> picture [274 x 26] intentionally omitted <==**

assume _f_ : _A_ ⊂ R[2] → R is continuous on each rectangle _a_ ≤ _x_ ≤ _b_ , 0 ≤ ∞ _t_ ≤ _T_ , _T >_ 0, and �0 _[f (x, t)]_[ d] _[t]_[converges][uniformly][for][all] _[x]_[∈][[] _[a, b]_[],][i.e.,] 

**==> picture [303 x 37] intentionally omitted <==**

Then taking lim _τ_ →∞ of both sides of (1.105) yields 

**==> picture [216 x 26] intentionally omitted <==**

_b_ ∞ and the l.h.s. converges if the ‘tail area’ lim _τ_ →∞ � _a_ � _τ f (x, t)_ d _t_ d _x_ = 0. _b_ ∞ But this is true because, for _τ_ ≥ _T_ , (1.107) implies � _a_ � _τ f (x, t)_ d _t_ d _x < ϵ_ . 

60 **Generating functions** 

Let _f (x, t)_ and _D_ 1 _f_ = _(∂/∂x) f_ be continuous on each rectangle _a_ ≤ _x_ ≤ _b_ , ∞ ∞ 0 ≤ _t_ ≤ _T_ , _T >_ 0, assume _F (x)_ = �0 _[f][(x, t)]_[ d] _[t]_[ exists and] �0 _[D]_[1] _[f][(x, t)]_[ d] _[t]_ converges uniformly. Use (1.104) and (1.106) to show that 

**==> picture [252 x 24] intentionally omitted <==**

- **(c)** Let _f_ be (piecewise) continuous on [0 _,_ ∞ _)_ of exponential order _α_ , and let _F (s)_ = _L_ { _f_ }. Show that _(_ −1 _)[n] t[n] f (t)_ is of exponential order, and then use (1.108) to show that, for real _s_ , 

**==> picture [138 x 22] intentionally omitted <==**

Induction then shows that 

**==> picture [280 x 23] intentionally omitted <==**

- **(d)** Let _f_ be (piecewise) continuous on [0 _,_ ∞ _)_ of exponential order _α_ , and let _F (s)_ = _L_ { _f_ }, such that lim _t_ ↓0 _f (t) /t_ exists. Use (1.106) to show that, for real _s_ , 

**==> picture [238 x 26] intentionally omitted <==**

Use this to simplify the integral �0∞[e][−] _[st][t]_[−][1][ sin] _[ (t)]_[ d] _[t]_[.] 

- **(e)** Let _f_ and _f_[′] be continuous functions on [0 _,_ ∞ _)_ , and _f_ is of exponential order _α_ . Show that 

**==> picture [228 x 13] intentionally omitted <==**

- **(f)** The _convolution_ of two functions, _f_ and _g_ , is given by 

**==> picture [235 x 25] intentionally omitted <==**

if the integral exists, and is a central concept when studying the sum of random variables (Chapter 2). Let _f_ and _g_ be (piecewise) continuous on [0 _,_ ∞ _)_ and of exponential order _α_ . Show that 

**==> picture [243 x 10] intentionally omitted <==**

Hint: It will be necessary to reverse the order of two improper integrals, the justification for which can be shown as follows. As in Schiff (1999, p. 93), let _h (x, y)_ be a function such that 

**==> picture [132 x 25] intentionally omitted <==**

**1.5 Problems** 61 

i.e., _h_ is absolutely convergent. 

**==> picture [325 x 27] intentionally omitted <==**

and use (I.A.97) to show that 

**==> picture [210 x 25] intentionally omitted <==**

- **1.18.** ⋆ Similar to (1.112), for **g** = _(g_ 0 _, . . . , gT_ −1 _)_ and **h** = _(h_ 0 _, . . . , hT_ −1 _)_ vectors of complex numbers, their (circular) convolution is **c** = _(c_ 0 _, . . . , cT_ −1 _)_ = **g** ∗ **h** , where 

**==> picture [253 x 33] intentionally omitted <==**

Show algebraically that _F (_ **g** ∗ **h** _)_ = _T F (_ **g** _) F (_ **h** _)_ , where the product of the two DFTs means the elementwise product of their components. Also write a Matlab program to numerically verify this. 

- **1.19.** ⋆⋆ The _Fourier transform_ is the result of considering what happens to the Fourier series (1.87) when letting the fundamental period _T_ of function _g_ tend towards infinity, i.e., letting the fundamental frequency _�f_ := 1 _/T_ go to zero. The _Cn_ coefficients measure the contribution (amplitude) of particular discrete frequencies, and we are interested in the limiting case for which the _Cn_ becomes a continuum, so that the expression for _g (t)_ can be replaced by an integral. To this end, let _fn_ = _nω/ (_ 2 _π)_ = _n/T_ , so that, with _r_ = _T /_ 2, taking the limit of the expressions in (1.87) in such a way that, as _n_ and _T_ approach ∞, _fn_ = _n/T_ stays finite gives 

**==> picture [320 x 62] intentionally omitted <==**

where _f_ now denotes the continuous limiting function of _fn_ . Let _ω_ = 2 _πf_ , with d _ω_ = 2 _π_ d _f_ , and set _G (ω)_ to be the inner integral, so that we obtain the pair 

**==> picture [320 x 38] intentionally omitted <==**

where the former is the _Fourier transform_ , and the latter is the _inverse Fourier transform_ . 

62 **Generating functions** 

For _T >_ 0 and _a_ ∈ R, let _g (t)_ = _a_ I _(_ | _t_ | ≤ _T )_ . Compute the Fourier transform _G (ω)_ of _g (t)_ and verify it via the inverse Fourier transform. See the footnote for a hint (and remove one star from the difficulty level).[11] 

- **1.20.** ⋆ Try the following question on the mathematician of your choice. If _f_ is a probability density function, is it true that _f (x)_ → 0 when _x_ →±∞? The answer is no. We can construct a counter-example as follows (leaving aside some technical details concerning convergence). 

      - (Contributed by Walther Paravicini) 

   - **(a)** Assume that _fn_ is a p.d.f. for each natural number _n_ . Provided that we can give a meaning to the weighted sum _f (x)_ :=[�][∞] _n_ =1[2][−] _[n][f][n][(x)]_[,] _[x]_[∈][R][,][con-] vince yourself that _f_ is again a p.d.f. 

   - **(b)** For all natural numbers _n_ , let _σn >_ 0 and _µn_ ∈ R. Let _fn_ be the p.d.f. of an r.v. distributed as N _(µn, σn_[2] _[)]_[. For a given] _[ n]_[, calculate the maximum of] _[ f][n][(x)]_[,] _x_ ∈ R, in terms of _σn_ and _µn_ . 

   - **(c)** Find a choice of _σn_ and _µn_ such that the maximum of 2[−] _[n] fn(x)_ , _x_ ∈ R, does not converge to 0 if _n_ →∞ and such that the argument where the maximum is attained converges to ∞. 

   - **(d)** Write a Matlab program which calculates the density of the so-constructed p.d.f. _f (x)_ =[�][∞] _n_ =1[2][−] _[n][f][n][(x)]_[,] _[x]_[∈][R][.][Produce][a][plot][of][the][density][which] shows the behaviour of _f (x)_ for large _x_ . For a suitable choice of _σn_ and _µn_ , the plot should show a series of ever-increasing spikes which get steeper and steeper. 

- **1.21.** ⋆ This problem illustrates the numeric implementation of (1.94) and (1.95) in a nontrivial case, but one for which we can straightforwardly calculate the correct answer to an arbitrary precision for comparison purposes, viz., the bivariate normal distribution, which was first seen in Example I.8.5 and will be more formally introduced and detailed in Chapter 3. At this point, interest centres purely on the mechanics of inverting a bivariate c.f. (Contributed by Simon Broda) Let **X** = _(X_ 1 _, X_ 2 _)_[′] follow a bivariate normal distribution, i.e., 

**==> picture [267 x 25] intentionally omitted <==**

with density 

where 

**==> picture [277 x 75] intentionally omitted <==**

for _µ_ 1 _, µ_ 2 ∈ R, _σ_ 1 _, σ_ 2 ∈ R _>_ 0, and | _ρ_ | _<_ 1. 

> 11 Hint: For the Fourier transform _G(ω)_ of _g (t)_ , use (1.32), and for the inverse Fourier transform, first show that sin _(a_ − _b)_ + sin _(a_ + _b)_ = 2 sin _(a)_ sin _(b)_ , and use this with the results in Example I.A.21 and a result mentioned in Example I.A.30. 

**1.5 Problems** 63 

Preferable methods for evaluation of _FX_ 1 _,X_ 2 _(x_ 1 _, x_ 2 _)_ are discussed in Section 3.4. The joint c.f. of _(X_ 1 _, X_ 2 _)_ is given by _ϕ(t_ 1 _, t_ 2 _)_ = M **X** _(i_ **t** _)_ from (3.16), i.e., 

**==> picture [320 x 26] intentionally omitted <==**

Write a Matlab program to accomplish this. 

- **1.22.** ⋆⋆ This problem informally derives inversion formulae for the ratio of two random variables. (Contributed by Simon Broda) 

   - **(a)** Let _X_ 1 and _X_ 2 be continuous r.v.s with c.f. _ϕX_ 1 _,X_ 2 and such that E[ _X_ 1] and E[ _X_ 2] exist. Show that an inversion formula for the density of _R_ := _X_ 1 _/X_ 2 is given by 

**==> picture [287 x 25] intentionally omitted <==**

where 

**==> picture [123 x 24] intentionally omitted <==**

Hint: First show that, with _X_ 3 := _X_ 1 − _rX_ 2, 

**==> picture [292 x 26] intentionally omitted <==**

**==> picture [31 x 10] intentionally omitted <==**

and use this in conjunction with (1.96) and the fact that 

**==> picture [146 x 11] intentionally omitted <==**

to derive an inversion formula for the c.d.f. of _R_ in terms of the joint c.f. of _(X_ 1 _, X_ 2 _)_ . Differentiate with respect to _r_ and use the fact that _ϕX_ 1 _,X_ 2 _(t_ 1 _, t_ 2 _)_ = _ϕX_ 1 _,X_ 2 _(_ − _t_ 1 _,_ − _t_ 2 _)_ . 

**(b)** For the case where _FX_ 2 _(_ 0 _)_ = 0, Geary’s result (1.62) can be used, i.e., 

**==> picture [184 x 26] intentionally omitted <==**

In the event that _FX_ 2 _(_ 0 _)_ is positive but small’, (1.62) can be used to approximate (1.118). Consider _R_ 1 = _X_ 1 _/X_ 2, where _(X_ 1 _, X_ 2 _)_ has a bivariate normal distribution as in (1.116), with joint c.f. given in (1.117). Write a Matlab program that evaluates the density of _R_ by means of (1.62) and (1.118). Use your program to evaluate the density of _R_ and _R_ 2 = _X_ 2 _/X_ 1, where _µ_ 1 = 2, _µ_ 2 = 0 _._ 1, _σ_ 1 = _σ_ 2 = 1, _ρ_ = 0, and demonstrate that the relative error incurred by using (1.62) over (1.118) is larger for _R_ . 

See also Example 2.18 on how to compute the p.d.f. of _R_ 1 and _R_ 2. 

64 **Generating functions** 

- **1.23.** Prove the second part of (1.38) by using the closed-form solution of a finite geometric sum for complex numbers. It is interesting to see this optically: for _n_ = 6, write a program which plots the _(zn[k][)][j]_[on][a][circle][for] _[j]_[=][ 0] _[, . . . , n]_[ −][1,][but][each] with a slight perturbation so that duplicates can be recognized. 

_**2**_ 

## **Sums and other functions of several random variables** 

Everything should be made as simple as possible, but not simpler. 

(Albert Einstein) 

Results for sums of r.v.s in the discrete case and some basic examples were given in Chapter I.6. The importance and ubiquitousness of sums also holds in the continuous case, which is the main subject of this chapter. Some relationships involving sums and ratios of fundamental random variables are summarized in Table A.11. 

## **2.1 Weighted sums of independent random variables** 

Let _Xi_ , _i_ = 1 _, . . . , n_ , be independent r.v.s, each of which possesses an m.g.f., and _n_ define _Y_ = _i_ =1 _[a][i][X][i]_[.][Then] 

**==> picture [308 x 30] intentionally omitted <==**

from (I.5.20). As an important special case, for independent r.v.s _X_ and _Y_ , 

**==> picture [234 x 10] intentionally omitted <==**

and, using the c.f., 

**==> picture [233 x 10] intentionally omitted <==**

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

66 **Sums and other functions of several random variables** 

- ⊛ _**Example 2.1**_ If _X_ and _Y_ are independent Poisson distributed with parameters _λ_ 1 and _λ_ 2, then, from (2.2), 

**==> picture [263 x 32] intentionally omitted <==**

is the m.g.f. of a Poisson random variable with parameter _λ_ 1 + _λ_ 2, which determines the distribution of _X_ + _Y_ . This derivation can be compared with the method of convolution as used in Example I.6.10; see also Problem 1.7( **a** ). ■ 

- ⊛ _**Example 2.2**_ Let _Xi_ ind∼ Bin _(ni, p)_ with M _Xi(t)_ = � _p_ e _[t]_ + _q_ � _ni_ from Example 1.9. _n_ · _k_ 

- From (2.2), the m.g.f. of _S_ =[�] _[k] i_ =1 _[X][i]_[is][M] _[S][(t)]_[ =] � _p_ e _[t]_ + _q_ � , where _n_ · = � _i_ =1 _[n][i]_[.] From the uniqueness of m.g.f.s, it follows that _S_ ∼ Bin _(n_ · _, p)_ . Compare this to the derivation of _S_ for _k_ = 2 in Problem I.6.1. ■ 

The m.g.f. of _X_ ∼ NBin _(r, p)_ was shown in Problem 1.5 to be 

**==> picture [224 x 14] intentionally omitted <==**

Thus, similar to the previous example, it is clear that a sum of independent negative binomial r.v.s (each with the same value of _p_ ) is also negative binomially distributed. Random variables which satisfy this property, i.e., their sum belongs to the same distribution family as that of the components, are said to be _closed under addition_ . In the binomial and negative binomial cases, if the success probability _p_ differs among the components, then they are no longer closed under addition. In the continuous case, this property holds for normal random variables (with no constraints on their means and variances, except that they are finite), as is shown in Section 3.3, and also for gamma r.v.s when they have the same scale parameter, as is shown next. 

- ind 

- ⊛ _**Example 2.3**_ If _Xi_ ∼ Gam _(αi, β)_ , then[�] _i[X][i]_[∼][Gam] �� _i[α][i][, β]_ �; in words, a sum of independent gamma random variables each with the same _scale_ parameter also follows a gamma distribution. This follows from (2.2) and Example 1.5; it was also proven directly in Example I.9.11. Two special cases are of great interest: 

**==> picture [232 x 44] intentionally omitted <==**

(see Example I.9.3 for a direct proof), and 

**==> picture [260 x 44] intentionally omitted <==**

**2.1 Weighted sums of independent random variables** 67 

**==> picture [360 x 83] intentionally omitted <==**

a simple result of enormous importance in statistics. 

**==> picture [9 x 8] intentionally omitted <==**

⊖ _**Example 2.4**_ (Difference between two Gumbel r.v.s) Let _Xi_ i _._ ∼i _._ d _._ Gum _(_ 0 _,_ 1 _)_ , _i_ = 1 _,_ 2. The m.g.f. of _X_ = _X_ 1 is, from (I.7.53) with _y_ = exp _(_ − _x)_ (and _x_ = − ln _y_ , d _x_ = − _y_[−][1] d _y_ ), 

**==> picture [343 x 91] intentionally omitted <==**

and K _X(t)_ = ln M _X(t)_ . With _ψ (z)_ = d ln _�(z) /_ d _z_ defined to be the _digamma_ function (see Problem 2.19 below), we know from (1.9) that 

**==> picture [206 x 20] intentionally omitted <==**

where _γ_ ≈ 0 _._ 5772156649 is Euler’s constant (see Examples I.A.38 and I.A.53). Similarly, 

**==> picture [186 x 26] intentionally omitted <==**

which, from (2.42), is _π_[2] _/_ 6. 

The m.g.f. of _D_ = _X_ 1 − _X_ 2 is then, from the independence of _X_ 1 and _X_ 2, 

**==> picture [202 x 49] intentionally omitted <==**

so that, from Example 1.6, _D_ ∼ Log _(_ 0 _,_ 1 _)_ , i.e., the difference between two i.i.d. Gumbel r.v.s follows a logistic distribution. ■ 

- ind 

- ⊚ _**Example 2.5**_ Let _Xi_ ∼ N � _µi, σi_[2] � and define _Sn_ =[�] _[n] i_ =1 _[X][i]_[and] _[ D]_[=] _[ X]_[1][ −] _[X]_[2][. The] m.g.f. of _Sn_ is, from (2.2) and the independence of the _Xi_ , given by 

68 **Sums and other functions of several random variables** 

**==> picture [330 x 31] intentionally omitted <==**

which, from the uniqueness of m.g.f.s, implies that _Sn_ ∼ N �� _ni_ =1 _[µ][i][,]_[ �] _[n] i_ =1 _[σ]_[ 2] _i_ �. Similarly, 

**==> picture [299 x 57] intentionally omitted <==**

showing that _D_ ∼ N � _µ_ 1 − _µ_ 2 _, σ_ 1[2][+] _[ σ]_[ 2] 2 �. The joint m.g.f. of _S_ 2 and _D_ is 

**==> picture [344 x 143] intentionally omitted <==**

which factors only for _σ_ 1[2][=] _[ σ]_[ 2] 2[.][We][conclude][that,][if] _[σ]_[ 2] 1[=] _[ σ]_[ 2] 2[,][then] _[S]_[2][and] _[D]_[are] independent. See also Example 3.6. ■ 

In the previous examples, the m.g.f. of a weighted sum of r.v.s was recognized as being that of a ‘common’ r.v., so that the p.d.f. and c.d.f. could be easily elicited. Matters in many settings of interest will, unfortunately, not always be so simple. In such cases, to evaluate the p.d.f. and c.d.f., the inversion formulae in Sections 1.2.5 and 1.2.6 need to be applied to the c.f. 

⊖ _**Example 2.6**_ The m.g.f. of _X_ ∼ Exp _(λ)_ , with _fX (x)_ = _λ_ e[−] _[λx]_ I _(_ 0 _,_ ∞ _) (x)_ , is, from Example 1.5, M _X(t)_ = _λ/ (λ_ − _t)_ , _t < λ_ , so _ϕX (t)_ = M _X(it)_ = _λ/ (λ_ − _it)_ . Now let ind _Xj_ ∼ Exp � _λj_ � , _j_ = 1 _, . . . , n_ , and _S_ =[�] _[n] j_ =1 _[X][j]_[.][Then] 

**==> picture [147 x 31] intentionally omitted <==**

and the inversion formula (1.60) can be used to compute the density of _S_ . Using weights _λj_ = _j_ , _i_ = 1 _, . . . ,_ 4, the density of _S_ is shown in Figure 2.1. It should be mentioned that, for this random variable with small _n_ , the integrand in (1.60) can be 

**2.1 Weighted sums of independent random variables** 69 

pathologically oscillatory and jeopardize the accuracy of the integration. Another way of computing this density is given in Example 2.11 below. ■ 

**==> picture [252 x 191] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>0 1 2 3 4 5 6 7 8<br>**----- End of picture text -----**<br>


ind **Figure 2.1** Density of _X_ 1 + _X_ 2 + _X_ 3 + _X_ 4, where _Xi_ ∼ Exp _(i)_ 

- ⊚ _**Example 2.7**_ (Example 2.2 cont.) Let _Xj_ ind∼ Bin[�] _nj , pj_ � and _S_ = � _kj_ =1 _[X][j]_[.][For] _k_ = 2, the p.m.f. is given in (I.6.30) using the discrete convolution formula and is straightforwardly generalized for _k >_ 2. However, the ‘curse of dimensionality’ quickly rears its ugly head as _k_ grows, making exact calculations prohibitive in terms of both programming and run time. 

Instead, from M _S(t)_ =[�] _[k] j_ =1 � _pj_ e _[t]_ + _qj_ � _nj_ and _ϕS(t)_ = M _S(it)_ , (1.58) can be calculated to obtain the p.m.f. (Notice that _k_ could be replaced by[�] _[k] j_ =1 _[n][j]_[and the] _[ n][j]_[set] to unity, without loss of generality.) This is accomplished by the program in Listing 2.1. Calculating the p.m.f. for _S_ for various parameter constellations reveals that the integrand in (1.58) is very well behaved, so that the inversion is very fast and accurate. Figure 2.2 shows the mass function for _k_ = 3 with _nj_ = 5 _j_ and _pj_ = 0 _._ 8 _/_ 2 _[j]_[−][1] , _j_ = 1 _,_ 2 _,_ 3. In fact, as (1.58) (apparently) works for noninteger values of _x_ , it was evaluated over a fine grid and shown as the dotted line in the figure. 

_**Remark**_ **:** It can be shown that the p.m.f. of _S_ is unimodal: see Wang (1993), who provides a unified approach to studying various properties of _S_ based on combinatoric arguments. ■ 

- ⊚ _**Example 2.8**_ Recall the discussion of occupancy distributions in Section I.4.2.6, in which _Yk_ denotes the number of cereal boxes one needs to purchase in order to get at least one of _k_ different prizes, 2 ≤ _k_ ≤ _r_ , where _r_ is the total number of different prizes available. The exact mass function is easily calculated by using expression (I.4.28) for the survivor function. 

70 **Sums and other functions of several random variables** 

function f = sumbincf(xvec,n,p) tol=1e-7; xl=length(xvec); f=zeros(xl,1); for loop=1:xl x=xvec(loop); f(loop)= quadl(@ff,0,pi,tol,0,n,p,x) / pi; end function I=ff(tvec,n,p,x); q=1-p; I=zeros(size(tvec)); for loop=1:length(tvec) t=tvec(loop); cf=exp( sum( n.*log(p.*exp(i*t) + q) ) ); % ** HERE IS THE C.F.\ ** I(loop)=real( exp(-i*t*x) * cf ); end 

**Program Listing 2.1** Computes the p.m.f. via (1.58) at each ordinate in xvec of a sum of _k_ independent Bin _(nj , pj )_ r.v.s, where _n_ = _(n_ 1 _, . . . , nk)_ and _p_ = _(p_ 1 _, . . . , pk)_ . Observe how the c.f. is calculated by using logs 

**==> picture [256 x 196] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.18<br>0.16<br>0.14<br>0.12<br>0.1<br>0.08<br>0.06<br>0.04<br>0.02<br>0<br>0 5 10 15 20 25 30<br>**----- End of picture text -----**<br>


**Figure 2.2** Mass function of sum of three independent binomial r.v.s 

ind As in Example 6.8, _Yk_ can be expressed as _Yk_ =[�] _j[k]_[−] =[1] 0 _[G][j]_[,][where] _[G][j]_ ∼ Geo � _pj_ � with p.m.f. (I..4.18), i.e., with _qj_ = 1 − _pj_ , 

**==> picture [218 x 22] intentionally omitted <==**

(Note that _G_ 0 is degenerate.) From the results in Problem 1.5( **c** ) and the independence of the _Gj_ , 

**2.1 Weighted sums of independent random variables** 71 

**==> picture [266 x 33] intentionally omitted <==**

and _ϕYk (t)_ = M _Yk(it)_ . The program in Listing 2.2 computes the p.m.f. of a sum of independent geometric r.v.s with arbitrary _pj_ (and is very similar to that in Listing 2.1). The p.m.f. of _Yk_ is then computed by calling this with the specific values of _pj_ associated with the occupancy problem, as done with the program in Listing 2.3. ■ 

function f=sumgeocf(xvec,p) tol=1e-7; xl=length(xvec); f=zeros(xl,1); for loop=1:xl x=xvec(loop); f(loop)= quadl(@ff,0,pi,tol,0,x,p) / pi; end function I=ff(tvec,x,p); q=1-p; I=zeros(size(tvec)); k=length(p); for loop=1:length(tvec) t=tvec(loop); cf=exp( k*i*t + sum( log( p./(1-q.*exp(i*t)) ) ) ); % THE C.F.\ I(loop)=real( exp(-i*t*x) * cf ); end 

**Program Listing 2.2** Computes the p.m.f. via (1.58) at each ordinate in xvec of a sum of _k_ independent Geo _(pj )_ r.v.s with p.m.f. (I.4.18), where _p_ = _(p_ 1 _, . . . , pk)_ . Adjust the integration tolerance tol as needed 

function f = occpmf(xvec,r,k) i=0:(k-1); p=(r-i)/r; f = sumgeocf(xvec,p); 

**Program Listing 2.3** Computes the p.m.f. of the occupancy r.v. _Yk_ by calling the general program sumgeocf in Listing 2.2 

⊖ _**Example 2.9**_ Similar to Example 1.2 and Problem 1.11, for _X_ ∼ Unif _(a, b)_ , _a < b_ , the c.f. is 

**==> picture [217 x 26] intentionally omitted <==**

Let _Xj_ ind∼ Unif � _aj , bj_ � and define _S_ =[�] _[n] j_ =1 _[X][j]_[with][support] �� _nj_ =1 _[a][j][,]_[ �] _[n] j_ =1 _[b][j]_ �. The c.f. is _ϕS (t)_ =[�] _[n] j_ =1 _[ϕ][X] j[(t)]_[and][the][inversion][formulae][can][be][straightforwardly] applied. Problem 2.3 shows that _S_ is symmetric about its mean 

**==> picture [187 x 38] intentionally omitted <==**

72 **Sums and other functions of several random variables** 

which implies (from the discussion in Section 1.2.3) that the c.f. of _S_ − E [ _S_ ] is real. Indeed, for _n_ = 1, 

**==> picture [286 x 47] intentionally omitted <==**

with the general case following easily. 

**==> picture [9 x 8] intentionally omitted <==**

- ⊖ _**Example 2.10**_ Consider the random variable _Z_ = _X_ 1 − _X_ 2, where _X_ 1 and _X_ 2 are i.i.d. gamma r.v.s with density _fX (x_ ; _a)_ = T(a) −1 e− _xxa_ −1. As M _X(t)_ = _(_ 1 − _t)_ − _a_ and 

**==> picture [146 x 13] intentionally omitted <==**

it follows that the m.g.f. of _Z_ is given by 

**==> picture [258 x 33] intentionally omitted <==**

With _ϕZ (t)_ = M _Z(it)_ = () 1 + _t_[2][−] _[a]_ , Example 1.23 used the inversion formulae to get the p.d.f. of _Z_ . As _ϕZ_ is real, we know that _fZ_ is symmetric about zero (see Section 1.2.3). Now let _X_ 1 _, X_ 2 i _._ ∼i _._ d _._ Gam _(a, b)_ and _S_ = _X_ 1 − _X_ 2. Then M _X(t)_ = _b[a] (b_ − _t)_[−] _[a]_ , and a similar calculation gives M _S(t)_ = 1 − _t_[2] _/b_[2][−] _[a]_ . This could also have been arrived at directly by observing that _S_ = _Z/b_ , and, thus, 

**==> picture [306 x 14] intentionally omitted <==**

See also Example 7.19. 

■ 

## **2.2 Exact integral expressions for functions of two continuous random variables** 

While of great practical and theoretical importance, the use of the m.g.f. in the previous section was limited to determining just sums and differences of independent r.v.s. This section derives integral formulae for the density of sums, differences, products, and quotients of two, possibly dependent, r.v.s. These are all special cases of the multivariate transformation method detailed in Chapter I.9, but arise so frequently in applications that it is worth emphasizing them. 

Moreover, while obtaining the m.g.f. or c.f. of a sum of independent r.v.s is easy, if its form is not recognizable, then calculation of the p.m.f. or p.d.f. of the sum will involve numeric integration (via the inversion formulae). The integral expressions 

**2.2 Exact integral expressions** 73 

developed in this chapter are far more straightforward to motivate and derive than those for the inversion formulae, which require use of complex numbers. 

In the case of sums, the extension of the formulae presented below to more than two r.v.s is straightforward, but they are computationally of little use (see the discussion in Section I.6.5, so that approximations would be required. To this end, approximate expressions, based on Taylor series expansions, for the mean and variance of a general function of two or more r.v.s is developed in Section 2.3. These could be used, for example, in conjunction with a normal approximation. 

If _X_ and _Y_ are jointly distributed continuous random variables with density _fX,Y (x, y)_ , then the densities of _S_ = _X_ + _Y_ , _D_ = _X_ − _Y_ , _P_ = _XY_ and _R_ = _X/Y_ can be respectively expressed as 

**==> picture [316 x 169] intentionally omitted <==**

The of these is just the convolution of _X_ and _Y_ ; it was given in (I.8.42) and (I.9.3), having been derived in two different ways (conditioning and bivariate transformation, respectively). The product formula (2.9) was also derived using a bivariate transformation in Example I.9.2. The expressions for _fD_ and _fR_ could also be straightforwardly derived using these methods, but we show yet another way below. For each of the four cases _S_ , _D_ , _P_ , and _R_ given above, the arguments in _fX,Y (_ · _,_ · _)_ are easy to remember by recalling the derivation of the discrete (and independent) counterparts in Chapter I.4. For example, in (2.7), _s_ = _x_ + _(s_ − _x)_ = _(s_ − _y)_ + _y_ ; and in (2.8), _d_ = _x_ − _(x_ − _d)_ = _(d_ + _y)_ − _y_ . 

To prove (2.8), using _Z_ = _D_ and with _u_ = _x_ − _y_ , 

**==> picture [335 x 65] intentionally omitted <==**

so that, from (I.4.1), 

**==> picture [190 x 25] intentionally omitted <==**

74 **Sums and other functions of several random variables** 

The second formula follows similarly: with _u_ = _x_ − _y_ , 

**==> picture [240 x 95] intentionally omitted <==**

and, from (I.4.1), 

**==> picture [190 x 25] intentionally omitted <==**

If the difference _D_[′] = _Y_ − _X_ is desired, simply replacing _d_ with − _d_ in (2.8) gives 

**==> picture [254 x 25] intentionally omitted <==**

The derivation of (2.7), (2.9), and (2.10) are similar. In addition, for _R_[′] = _Y/X_ , 

**==> picture [251 x 25] intentionally omitted <==**

The mechanical application of the calculus in the above derivations (or use of a bivariate Jacobian transformation, introduced in Chapter I.9) somewhat robs these formulae of their intuitive appeal: Figure 2.3 graphically illustrates what is being computed (and informally also why the limiting operations of calculus work). First recall that, if _X_ is a continuous r.v. with p.d.f. _fX_ and support _SX_ , then, for all _x_ ∈ _SX_ , Pr _(X_ = _x)_ = 0, while, for small _ϵ >_ 0, Pr _(x < X < x_ + _ϵ)_ ≈ _fX(x)ϵ_ . A similar statement holds for bivariate r.v.s via Pr _(x < X < x_ + _ϵ_ 1 _, y < Y < y_ + _ϵ_ 2 _)_ ≈ _fX,Y (x, y)ϵ_ 1 _ϵ_ 2. Figure 2.3(a) corresponds to the sum _S_ = _X_ + _Y_ depicted for a constant value _S_ = _s_ . In particular, for any _x_ , the probability of the event _(x < X < x_ + d _x, s < S < s_ + d _s)_ is approximated by the area of the shaded parallelogram times the density _fX,Y_ evaluated at _x_ and _s_ − _x_ , i.e., _fX,Y (x, s_ − _x)_ d _x_ d _s_ . The probability that _S_ = _s_ is then obtained by ‘summing’ over all possible _x_ , i.e., 

**==> picture [212 x 26] intentionally omitted <==**

from which the (2.7) follows. The expression for the difference _D_ = _X_ − _Y_ is similarly obtained from Figure 2.3(b). 

Figure 2.3(c) corresponds to the product _P_ = _XY_ , with the area of the shaded regions, when treated as rectangles, given by d _x_ times the absolute value of _(p_ + d _p)/ x_ − _p/x_ or d _x_ d _p/_ | _x_ |. (Observe that the vertical distance between the two curves, 

**2.2 Exact integral expressions** 75 

**==> picture [190 x 364] intentionally omitted <==**

**----- Start of picture text -----**<br>
(a) (b)<br>:<br>|<br>| x} |x+ dx<br>(c)<br>B<br>|<br>(d)<br>**----- End of picture text -----**<br>


**Figure 2.3** Graphical depiction of (a) the sum, (b) difference, (c) product, and (d) ratio of r.v.s _X_ and _Y_ 

76 **Sums and other functions of several random variables** 

d _p/_ | _x_ |, decreases as | _x_ | grows.) Integrating out _x_ from the expression 

**==> picture [290 x 13] intentionally omitted <==**

yields the middle equation in (2.9). Finally, Figure 2.3(d) corresponds to the ratio _R_ = _X/Y_ , with the area of the shaded region, when treated as a parallelogram, given by d _y_ times | _y_ | d _r_ . 

ind ⊚ _**Example 2.11**_ (Example 2.6 cont.) Let _Xi_ ∼ Exp _(λi)_ , _i_ = 1 _, . . . , n_ , and _S_ =[�] _[n] i_ =1 _Xi_ . First let _n_ = 2. From (2.7), 

**==> picture [334 x 84] intentionally omitted <==**

This nice structure is indeed preserved in the general case. It can be proven by induction (see, for example, Ross, 1997, p. 246) that 

**==> picture [283 x 31] intentionally omitted <==**

From this, the c.d.f. is clearly 

**==> picture [338 x 30] intentionally omitted <==**

The program in Listing 2.4 computes the p.d.f. and c.d.f. at a grid of points for a given vector of _λ_ -values. ■ 

function [f,F] = expsum (xvec,lamvec) n=length(lamvec); lamvec=reshape(lamvec,1,n); for i=1:n C(i)=1; for j=1:n if i ~= j C(i) = C(i) * lamvec(j)/(lamvec(j)-lamvec(i)); end end end f=zeros(length(xvec),1); for i=1:length(xvec) x=xvec(i); f(i) = sum(C.*lamvec.*exp(-lamvec*x)); F(i) = sum(C.*(1 - exp(-lamvec*x))); end 

**Program Listing 2.4** Computes (2.13) and (2.14) 

**2.2 Exact integral expressions** 77 

⊚ _**Example 2.12**_ (Example 2.11 cont.) Coelho (1998) derived a tractable expression ind for the p.d.f. of _Q_ =[�] _[n] i_ =1 _[X][i]_[,][where] _[X]_ ∼ Gam _(ai, bi)_ and _ai_ ∈ N. In particular, for _n_ = 2, with _A_ = _a_ 1 + _a_ 2, _B_ = _b_ 1 + _b_ 2 and _b_ 1 ̸= _b_ 2, density _fQ(q_ ; _a_ 1 _, b_ 1 _, a_ 2 _, b_ 2 _)_ is given by 

**==> picture [340 x 38] intentionally omitted <==**

It is straightforward to check that, if _a_ 1 = _a_ 2 = 1, then (2.15) reduces to 

**==> picture [292 x 26] intentionally omitted <==**

as given in (2.12). 

**==> picture [9 x 8] intentionally omitted <==**

⊖ _**Example 2.13**_ Let _Xi_ i _._ ∼i _._ d _._ Unif _(_ 0 _,_ 1 _)_ , _i_ = 1 _,_ 2, and consider computing the probability that their sum exceeds one. Given that the density of _Xi_ is symmetric with expected value 1 _/_ 2, we might assume from a symmetry argument that Pr _(X_ 1 + _X_ 2 _>_ 1 _)_ = 1 _/_ 2. To check, 

**==> picture [330 x 34] intentionally omitted <==**

A method which implicitly avoids the double integral is to write 

**==> picture [272 x 58] intentionally omitted <==**

because, from the uniform distribution function, 

Pr _(X_ 2 _>_ 1 − _X_ 1 | _X_ 1 = _x_ 1 _)_ = Pr _(X_ 2 _>_ 1 − _x_ 1 _)_ = 1 − _(_ 1 − _x_ 1 _)_ = _x_ 1 _._ 

Of course, this is ultimately the same as the previous derivation, i.e., 

**==> picture [272 x 59] intentionally omitted <==**

An alternative way uses the convolution formula (2.7) to obtain the density of _S_ = _X_ 1 + _X_ 2, which is interesting in its own right. As the joint density factors (via independence), 

**==> picture [312 x 25] intentionally omitted <==**

78 **Sums and other functions of several random variables** 

The latter indicator function is 0 _< s_ − _x_ 1 _<_ 1 ⇔ _s_ − 1 _< x_ 1 _< s_ , so that both conditions (a) 0 _< x_ 1 _<_ 1 and (b) _s_ − 1 _< x_ 1 _< s_ must be satisfied. If 0 _< s <_ 1, then the lower bound of (a) and the upper bound of (b) are binding, while, for 1 ≤ _s <_ 2, the opposite is true. As there is no overlap between the two cases, 

**==> picture [354 x 27] intentionally omitted <==**

which is a triangle when plotted. Thus, 

**==> picture [170 x 26] intentionally omitted <==**

The expression for the density of _S_ may also be obtained graphically. Similar to the illustration in Figure 2.3(a), and using the fact that _fX_ 1 _,X_ 2 is just I _(_ 0 _,_ 1 _) (x_ 1 _)_ I _(_ 0 _,_ 1 _) (x_ 2 _)_ , we see that Pr _(s < S < s_ + d _s)_ for 0 ≤ _s <_ 1 is given by the area of the shaded region in Figure 2.4(a). This is the difference in the area of the two triangles, or 

**==> picture [181 x 23] intentionally omitted <==**

Similarly, for _s_ ≥ 1 (Figure 2.4(b)), the area of the shaded region is 

**==> picture [277 x 23] intentionally omitted <==**

Thus, _fS_ is as given in (2.16). 

**==> picture [9 x 8] intentionally omitted <==**

⊖ _**Example 2.14**_ Let _Xi_ i _._ ∼i _._ d _._ Par I _(b,_ 1 _)_ , _i_ = 1 _,_ 2, and define _Z_ = _X_ 1 _X_ 2. From Section I.7.1(8) or Table I.C.4, _fX (x_ ; _b,_ 1 _)_ = _bx_[−] _[(b]_[+][1] _[)]_ I _(_ 1 _,_ ∞ _) (x)_ , so that (2.9) yields 

**==> picture [287 x 212] intentionally omitted <==**

**Figure 2.4** Graphical depiction of the sum of two independent standard uniform r.v.s 

**2.2 Exact integral expressions** 79 

and, using the indicator functions to help us avoid silly mistakes, 

**==> picture [254 x 48] intentionally omitted <==**

which gives 

**==> picture [284 x 24] intentionally omitted <==**

Alternatively, the c.d.f. of the product is given by 

**==> picture [279 x 10] intentionally omitted <==**

and, from (I.7.65), the distribution of _Y_ = ln _X_ 1 is 

**==> picture [292 x 26] intentionally omitted <==**

an exponential. From Example 2.3, _S_ = ln _X_ 1 + ln _X_ 2 ∼ Gam _(_ 2 _, b)_ , with density _fS(s)_ = _b_[2] _s_ e[−] _[bs]_ I _(_ 0 _,_ ∞ _)(s)_ . Thus, _FZ (z)_ = _FS(_ ln _z)_ and we want 

**==> picture [164 x 26] intentionally omitted <==**

Recall Leibniz’ rule (see Section I.A.3.4.3), which states that, if _I_ = � _ℓ(z)h(z)[f][(s, z)]_[ d] _[s]_[,] then 

**==> picture [228 x 27] intentionally omitted <==**

In our case, _f (s, z)_ = _fS (s)_ = _b_[2] _s_ e[−] _[bs]_ I _(_ 0 _,_ ∞ _)(s)_ , and 

**==> picture [266 x 77] intentionally omitted <==**

which agrees with the previous derivation. ■ 

- ⊖ _**Example 2.15**_ Example I.9.7 illustrated via a bivariate transformation that the ratio of a standard normal r.v. to the square root of an independent chi-square r.v. divided by its degrees of freedom follows a Student’s _t_ distribution. This is also easily shown 

80 **Sums and other functions of several random variables** 

using (2.10). Let _Z_ ∼ N _(_ 0 _,_ 1 _)_ independent of _C_ ∼ _χν_[2][and][define] _[X]_[= √] _C/v_ with density 

**==> picture [188 x 26] intentionally omitted <==**

from Problem I.7.5. Then 

**==> picture [347 x 56] intentionally omitted <==**

where _K_ := �2[−] _[ν/]_[2][+][1] _ν[ν/]_[2][�] _/_ �√2 _π�(ν/_ 2 _)_ �. Substituting _y_ = _x_[2] , d _x/_ d _y_ = _y_[−][1] _[/]_[2] _/_ 2, 

**==> picture [298 x 88] intentionally omitted <==**

∞ as[=] _[ �(t) z]_[−] _[t]_[(see][the][gamma][p.d.f.).][Simplifying,][all][the][powers][of] �0[e][−] _[zx][x][t]_[−][1][ d] _[x]_ 2 cancel, so that 

**==> picture [295 x 30] intentionally omitted <==**

i.e., _T_ ∼ _t (ν)_ . 

Another way of deriving the _t_ is by using the conditioning result (I.8.40), which states that, for some event _E_ , 

**==> picture [158 x 23] intentionally omitted <==**

For _T_ = _Z/X_ , 

**==> picture [337 x 57] intentionally omitted <==**

**2.2 Exact integral expressions** 81 

and, substituting, 

**==> picture [236 x 118] intentionally omitted <==**

from Leibniz’ rule. This is the same integral as in the previous derivation. See also Problem 2.18. ■ 

⊖ _**Example 2.16**_ Let _X_ 0 ∼ N _(_ 0 _,_ 1 _)_ independent of _Y_ 0 ∼ Lap _(_ 0 _,_ 1 _)_ . For a known value of _c_ , 0 ≤ _c_ ≤ 1, define 

**==> picture [136 x 10] intentionally omitted <==**

where _X_ = _cX_ 0 ∼ N �0 _, c_[2][�] and, with _k_ = 1 − _c_ , _Y_ = _kY_ 0 ∼ Lap _(_ 0 _, k)_ . (Note that _X_ 0 + _Y_ 0 is just a scale transformation of _Z_ with _c_ = 1 _/_ 2.) We will refer to this as the normal–Laplace convolution distribution, and write _Z_ ∼ NormLap _(c)_ . It easily follows that _Z_ is symmetric about E [ _Z_ ] = 0 and V _(Z)_ = _c_[2] + 2 _(_ 1 − _c)_[2] . Because the tails of the Laplace are heavier than those of the normal, the weighted sum _Z_ allows for a smooth continuum of tail behaviour (constrained, of course, to lie between the two extremes offered by the normal and Laplace). This property is useful when modelling data which exhibit tails which are at least somewhat larger than the normal – this being a quite likely occurrence in practice, a fact observed already at the end of the nineteenth century and notoriously prominent in recent times with the enormous availability and variety of data.[1] 

The exact density of _Z_ for _c_ ∈ _(_ 0 _,_ 1 _)_ is obtained from the convolution formula (2.7) as 

where 

**==> picture [294 x 84] intentionally omitted <==**

> 1 See the book by Kotz, Podgorski and Kozubowski (2001) for a detailed account of the theory and applications of the Laplace distribution. Several distributions exist besides the NormLap which nest the normal and Laplace, the most common of which being the generalized exponential, popularized in the book of Box and Tiao (1973, 1992); see Problem 7.16. Haas, Mittnik and Paolella (2006) demonstrate the value of the NormLap for modelling financial returns data and show it to be superior to the GED and other distributional models which nest the normal and Laplace. Chapters 7 and 9 will examine various other alternatives to the normal and Laplace distributions which are fatter-tailed and, possibly, skewed. 

82 **Sums and other functions of several random variables** 

and 

**==> picture [274 x 32] intentionally omitted <==**

which would need to be numerically evaluated (see Problem 2.8). Alternatively, note that _A_ can be written as 

**==> picture [333 x 128] intentionally omitted <==**

where _�(x)_ is the standard normal c.d.f. at _x_ . Similarly, with _�(x)_ = 1 − _�(x)_ , 

**==> picture [248 x 26] intentionally omitted <==**

so that _fZ_ can be written as 

**==> picture [350 x 27] intentionally omitted <==**

As function _�_ is implemented in computing platforms, (2.20) is essentially closed-form and can be evaluated extremely fast over a grid of ordinates (particularly so when using the ‘vectorized’ capabilities of Matlab and related software). It is important, however, that _�(x)_ = 1 − _�(x)_ be calculated as _�(_ − _x)_ for large _x_ (Problem 2.8). 

Plots of _fZ_ for _c_ = 0 _._ 1 _,_ 0 _._ 3 _,_ 0 _._ 5 _,_ 0 _._ 7, and 0.9 are shown in Figure 2.5(a) using a log scale to help distinguish them. As _c_ moves from 0 to 1 (from Laplace to normal), the log p.d.f. varies from a triangle to a parabola. The different tail behaviour is made clear in Figure 2.5(b). 

Finally, the c.d.f. of _Z_ can be expressed as 

**==> picture [325 x 26] intentionally omitted <==**

where _s_ = _z/(_ 1 − _c)_ and _r_ = _c/(_ 1 − _c)_ ; and the raw moments are given by 

**==> picture [257 x 32] intentionally omitted <==**

**2.2 Exact integral expressions** 83 

**==> picture [359 x 156] intentionally omitted <==**

**----- Start of picture text -----**<br>
10 [0] 5 [x 10][−][3]<br>4.5<br>10 [−][1]<br>4<br>3.5<br>10 [−][2] 3<br>2.5<br>10 [−][3] 2<br>1.5<br>10 [−][4] 1<br>0.5<br>10 [−][5] 0<br>−4 −3 −2 −1 0 1 2 3 4 4 4.2 4.4 4.6 4.8 5<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 2.5** (a) The p.d.f. of the convolution of independent normal and Laplace random variables using _c_ = 0 _._ 1 _,_ 0 _._ 3 _,_ 0 _._ 5 _,_ 0 _._ 7, and 0 _._ 9, plotted on a log scale. (b) The same p.d.f.s shown in a segment of the right tail; the top line corresponds to _c_ = 0 _._ 1 (90 % Laplace, 10 % normal), the next line from the top corresponds to _c_ = 0 _._ 3, etc. 

as derived in Problem 2.8. For example, from (2.22), the kurtosis of _Z_ is given by 

**==> picture [262 x 27] intentionally omitted <==**

which is larger than three (the kurtosis of the normal) for _c <_ 1. 

**==> picture [9 x 8] intentionally omitted <==**

⊚ _**Example 2.17**_ (Example I.8.18 cont.) Let _X, Y_ i _._ ∼i _._ d _._ N _(_ 0 _,_ 1 _)_ and again consider the distribution of ratio _R_ = _X/Y_ . From the first equation in (2.10), 

**==> picture [210 x 57] intentionally omitted <==**

**==> picture [341 x 56] intentionally omitted <==**

so that 

**==> picture [119 x 23] intentionally omitted <==**

i.e., _R_ is a Cauchy random variable. An alternative way of resolving the integral can be seen as follows. For _S_ ∼ N _(_ 0 _, k)_ and _Z_ ∼ N _(_ 0 _,_ 1 _)_ , 

84 **Sums and other functions of several random variables** 

**==> picture [287 x 57] intentionally omitted <==**

where E | _S_ | = E √ _kZ_ = √ _k_[√] 2 _/π_ from Example I.7.3, so that ��� ��� 

**==> picture [219 x 25] intentionally omitted <==**

as before. 

■ 

- ⊚ _**Example 2.18**_ (Example 2.17 cont.) From the symmetry of the problem, it should be clear that _R_ and _R_[′] = _Y/X_ have the same distribution. This will not be the case in the more general situation in which **X** = _(X_ 1 _X_ 2 _)_[′] ∼ N[��] _[µ] µ_[1] 2 � _, �_ �. The derivation of the density of _R_ or _R_[′] is straightforward but somewhat tedious; see Hinkley (1969), Greenberg and Webster (1983, pp. 325–328) and the references therein. Consider the special case for which _�_ = **I** 2 and _R_[′] = _X_ 2 _/X_ 1. Problem 2.7 shows that the density _fR_ ′ _(r)_ is 

**==> picture [348 x 31] intentionally omitted <==**

where _a_ = 1 + _r_[2] , _b_ = _µ_ 1 + _rµ_ 2, _c_ = _µ_[2] 1[+] _[ µ]_[2] 2[and] _[�]_[is][the][standard][normal][c.d.f.] Figure 2.6 shows the density for _µ_ 1 = 0 _._ 1 and _µ_ 2 = 2. If desired, the c.d.f. could be _r_ numerically computed as _FR_ ′ _(r)_ = �−∞ _[f][R]_[′] _[ (t)]_[ d] _[t]_[.] ■ 

**==> picture [221 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.14<br>0.12<br>0.1<br>0.08<br>0.06<br>0.04<br>0.02<br>0<br>−20 −15 −10 −5 0 5 10 15 20<br>**----- End of picture text -----**<br>


**Figure 2.6** Density of _X_ 2 _/X_ 1, where **X** ∼ N �[0 _._ 1 _,_ 2][′] _,_ **I** 2� 

**2.3 Approximating the mean and variance** 85 

In the previous examples, the integrals were analytically resolved; this will, unfortunately, not be the case for many cases of interest, so that numerical integration methods will be necessary. 

- ⊖ _**Example 2.19**_ Let _Z_ ∼ N ( 0 _, σ_[2] ) and _G_ ∼ Gam _(a, c)_ be independent random variables and _f_ Gam _(g_ ; _a, c)_ = _c[a]_ ra) −1 e− _cgga_ −1I _(_ 0 _,_ ∞ _) (g)_ . The r.v. _S_ = _Z_ + _G_ arises in the econometric analysis of frontier functions (see Greene, 1990). From the convolution formula (2.7) and their independence, 

**==> picture [323 x 143] intentionally omitted <==**

which needs to be evaluated numerically at each _s_ . The inversion methods in Sections 1.2.5 and 1.3 can straightforwardly be applied to the c.f. of _S_ , 

from (2.3). Figure 2.7 plots (2.25) for _a_ = 4 and three different values of _σ_ ; in Figure 2.7(a) _c_ = 1, while in Figure 2.7(b) _c_ = 3. ■ 

**==> picture [359 x 152] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.25 0.7<br>0.6<br>0.2<br>0.5<br>0.15<br>0.4<br>0.3<br>0.1<br>0.2<br>0.05<br>0.1<br>0 0<br>−6 −4 −2 0 2 4 6 8 10 12 14 −4 −2 0 2 4 6 8<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 2.7** Convolution of independent normal and gamma random variables: density (2.25) for (a) _a_ = 4 _, c_ = 1, (b) _a_ = 4 _, c_ = 3 with _σ_ = 0 _._ 25 (solid), 1 (dashed) and 2 (dotted) 

## **2.3 Approximating the mean and variance** 

Let _g (_ **x** _)_ := _g (x_ 1 _, x_ 2 _)_ be a bivariate continuous function which is on an open neighbourhood of **x**[0] = _x_ 1[0] _[, x]_ 2[0][∈][R][2][and][whose][first][and][second][derivatives] 

86 **Sums and other functions of several random variables** 

˙ ¨ exist. For convenience, let _gi (_ **x** _)_ = _(∂g/∂xi) (_ **x** _)_ , _gij (_ **x** _)_ = � _∂_[2] _g/∂xi∂xj_ � _(_ **x** _)_ and _�i_ = � _xi_ − _xi_[0] �, _i_ = 1 _,_ 2. From (I.A.153), the two-term Taylor series approximation for _g (_ **x** _)_ is given by 

**==> picture [297 x 42] intentionally omitted <==**

Now let **X** = _(X_ 1 _, X_ 2 _)_ be a bivariate r.v. with mean **x**[0] = � _µX_ 1 _, µX_ 2�. Taking expectations of _g (_ **X** _)_ gives 

**==> picture [342 x 59] intentionally omitted <==**

or 

**==> picture [303 x 36] intentionally omitted <==**

We refer to (2.27) as the second-order Taylor series approximation of E � _g (_ **X** _)_ �. As E � _�i_ ˙ _gi_ � **x**[0][��] = 0, the first-order approximation just uses the zero-order term, i.e., _g_ � **x**[0][�] . For example, let _Y_ be a univariate random variable. While E[1 _/Y_ ] ̸= 1 _/_ E[ _Y_ ], we see that it is a zero-order approximation; the second-order term is given below in (2.34). 

To approximate the variance, use of only the zero-order term in (2.27) gives 

**==> picture [326 x 20] intentionally omitted <==**

From (2.26), _g (_ **X** _)_ ≈ _g_ � **x**[0][�] + _�_ 1 ˙ _g_ 1 � **x**[0][�] + _�_ 2 ˙ _g_ 2 � **x**[0][�] is the first-order approximation, and applying this to the r.h.s. of (2.28) gives 

**==> picture [361 x 39] intentionally omitted <==**

i.e., 

**==> picture [274 x 28] intentionally omitted <==**

Because the approximation for E � _g (_ **X** _)_ � in (2.27) makes use of the second-order terms in the Taylor series, we would expect it to be more accurate than the approximate expression for V _(g (_ **X** _))_ , which uses only first-order terms. 

**2.3 Approximating the mean and variance** 87 

The approximations (2.27) and (2.29) are easily extended to the more general case with **X** := _(X_ 1 _, . . . , Xn)_ ; the reader should verify that, with **x**[0] = E[ **X** ] = � _µX_ 1 _, . . . , µXn_ �, 

**==> picture [345 x 57] intentionally omitted <==**

and 

**==> picture [352 x 46] intentionally omitted <==**

Perhaps the most prominent application of the above approximations is for _g (x, y)_ = _x/y_ . With 

**==> picture [296 x 31] intentionally omitted <==**

and letting _σX_[2][=][ V] _[ (X)]_[,] _[σ]_[ 2] _Y_[=][ V] _[ (Y)]_[and] _[σ][X,Y]_[=][ Cov] _[ (X, Y)]_[,][(2.27)][and][(2.29)][reduce] to 

**==> picture [261 x 40] intentionally omitted <==**

and V _(X/Y)_ ≈ _µ_[−] _Y_[2] _[σ]_[ 2] _X_[+] _[ µ]_[2] _X[µ] Y_[−][4] _[σ]_[ 2] _Y_[−][2] _[µ][X][µ] Y_[−][3] _[σ][X,Y]_[ ,][or] 

**==> picture [282 x 41] intentionally omitted <==**

From (2.32) and (2.33), it is easy to derive moment approximations of 1 _/Y_ by setting _µX_ = 1 and _σX_[2][=][ 0,][i.e.,] _[X]_[is][the][degenerate][r.v.] _[X]_[=][ 1][and] _[σ][X,Y]_[=][ 0.][In] particular, 

**==> picture [279 x 41] intentionally omitted <==**

Another popular application is with _g (x, y)_ = _xy_ , in which case 

**==> picture [354 x 25] intentionally omitted <==**

88 **Sums and other functions of several random variables** 

In stark comparison to the ratio case above, exact results are easy to obtain for the product, the trick being to use the identity 

**==> picture [292 x 9] intentionally omitted <==**

Taking expected values of these terms, it follows immediately that 

**==> picture [134 x 10] intentionally omitted <==**

For the variance, define for convenience _cij_ := E[�] _(X_ − _µX)[i] (Y_ − _µY )[j]_[ �] , so that, after a bit of simplifying, 

**==> picture [305 x 13] intentionally omitted <==**

provided, of course, that V _(XY)_ exists. Thus, in (2.35), the approximation to the expected value is exact, while the approximate variance is missing several higher-order terms. As a special case, if _µX_ = _µY_ = 0, then 

**==> picture [197 x 14] intentionally omitted <==**

If _X_ and _Y_ are independent, then _c_ 11 = _c_ 12 = _c_ 21 = 0 and _c_ 22 = V _(X)_ V _(Y)_ , so that 

**==> picture [344 x 26] intentionally omitted <==**

This implies further that, if _X_ and _Y_ have the same mean _µ_ and same variance _σ_[2] , then 

**==> picture [281 x 13] intentionally omitted <==**

- ⊖ _**Example 2.20**_ Let _C_ ∼ _χk_[2][and] _[Y]_[=] _[ k]_[1] _[/]_[2] _[C]_[−][1] _[/]_[2][.Then][E] � _Y_[2][�] = _k_ E � _C_[−][1][�] = _k/ (k_ − 2 _)_ from (I.7.44). Now, with _X_ ∼ N _(_ 0 _,_ 1 _)_ independent of _C_ , we know from Example I.9.7 that 

**==> picture [79 x 24] intentionally omitted <==**

is Student’s _t_ with _k_ degrees of freedom. From (2.36) with _µX_ = 0 and _σX_[2][=][ 1,][we] see that E [ _T_ ] = 0 and 

**==> picture [292 x 44] intentionally omitted <==**

showing (I.7.46). 

- ⊖ _**Example 2.21**_ Let _X, Y_ i _._ ∼i _._ d _._ N � _µ, σ_[2][�] represent (or approximate) the lengths of pieces of plywood cut by an employee at a hardware store. Let _A_ = _XY_ be the area of the 

**2.3 Approximating the mean and variance** 89 

rectangle constructed by joining the two pieces at right angles. Compute E [ _A_ ] and V _(A)_ . Compare these to the mean and variance of _W_ = _X_[2] . 

From (I.7.67), E [ _W_ ] = _σ_[2] + _µ_[2] and V _(W)_ = 2 _σ_[2][ �] 2 _µ_[2] + _σ_[2][�] , while from (2.37), E [ _A_ ] = _µ_[2] and V _(A)_ = _σ_[2][ �] 2 _µ_[2] + _σ_[2][�] , i.e., the means are close if _σ_[2] is small relative to _µ_ , but the variances differ by a factor of 2.[2] ■ 

The next example gives us a good reason to consider the general expressions (2.30) and (2.31), and shows an exception to the general rule that the expectation of a ratio is not the ratio of expectations. 

⊚ _**Example 2.22**_ Let _Xi_ be i.i.d. r.v.s with finite mean, and define _S_ :=[�] _[n] i_ =1 _[X][i]_[and] _Ri_ := _Xi/S_ , _i_ = 1 _, . . . , n_ . It follows that 

**==> picture [159 x 32] intentionally omitted <==**

i.e., E [ _Ri_ ] = _n_[−][1] . Note that, if the _Xi_ are positive r.v.s (or negative r.v.s), then 0 _< Ri <_ 1, and the expectation exists. Now let the _Xi_ be i.i.d. positive r.v.s, and let _λi_ , _i_ = 1 _, . . . , n_ , be a set of known constants. The expectation of 

**==> picture [181 x 30] intentionally omitted <==**

is 

**==> picture [169 x 30] intentionally omitted <==**

A very useful special case is when _Xi_ i _._ ∼i _._ d _. χ_ 1[2][, which][arises in][the][study][of][ratios of] quadratic forms. From (I.7.42), E [ _Xi_ ] = 1, so that 

**==> picture [155 x 28] intentionally omitted <==**

i.e., the expectation of the ratio _R_ is, exceptionally, the ratio of expectations! 

Consider the approximations (2.30) and (2.31) applied to _g(_ **X** _)_ = _R_ , with _Xi_ i _._ ∼i _._ d _. χ_ 1[2][.] It is easy to verify that 

**==> picture [253 x 24] intentionally omitted <==**

> 2 It is important to realize that _A_ and _W_ have different distributions, even though _X_ and _Y_ are i.i.d. This distinction was, for example, overlooked in a recent textbook, and was caught by a reviewer of that book, Faddy (2002), who (along with an otherwise positive review) said the mistake ‘can only be described as a _howler_ ’. 

90 **Sums and other functions of several random variables** 

˙ which (noting that _S_ evaluated at **x** 0 = _(_ 1 _, . . . ,_ 1 _)_ is _n_ ) yield _gi (_ **x** 0 _)_ = _(λi_ − _λ)/n_ and _g_ ¨ _ii (_ **x** 0 _)_ = 2 _(λ_ − _λi)/n_[2] . Thus, (2.30) with V _(Xi)_ = 2 gives 

**==> picture [182 x 33] intentionally omitted <==**

showing that (2.30) in this case is exact. For the variance, (2.31) gives V _(R)_ ≈ 2 _n_[−][2] _ni_ =1 _[λ][i]_[−] _λ_ 2. This turns out to be quite close to the exact value, which just replaces _n_[2] by _n (n_ + 2 _)_ in the expression, as will be verified in a later chapter on quadratic forms. ■ 

Complementing the preceding example, if _R_ = _U/V_ , where _U (_ **X** _)_ and _V (_ **X** _)_ are univariate functions of r.v.s _X_ 1 _, . . . , Xn_ , then Cov _(R, V )_ = 0 ⇔ E [ _R_ ] = E [ _U_ ] _/_ E [ _V_ ]. This follows simply because 

**==> picture [256 x 10] intentionally omitted <==**

as noted by Heijmans (1999). This would rule out the independence of _U_ and _V_ : if _U_ and _V_ are independent with E[ _U_ ] ̸= 0 and Pr[ _V >_ 0] = 1, then E[ _U/V_ ] = E[ _U_ ] _E_ [ _V_[−][1] ], and Jensen’s inequality, in particular Example I.4.27, implies that E[ _V_[−][1] ] _>_ 1 _/_ E[ _V_ ], assuming the expectations exist. 

## **2.4 Problems** 

– When you yourself even if you’re the last person on Earth to see the light – you’ll never forget it. (Carl Sagan) 

(Confucius) 

- **2.1.** Let _Xi_ i _._ ∼i _._ d _._ N _(_ 0 _,_ 1 _)_ . 

   - **(a)** Give the distribution of _R_ = _X_ 1 _/X_ 2. 

   - **(b)** Give the distribution of _S_ = _R_[2] . 

_n_ **(c)** Give the distribution of _E_ = _s(_ » _i_ =1 _[X][i][)]_[ +] _[ c]_[.] _n_ **(d)** Give the distribution of _Z_ = _s(_ »u _i_ =1 _[X] i_[2] _[)]_[ +] _[ c]_[.] 

- **(e)** Give the distribution of _M_ = _X_ 1 _/_ | _X_ 2|. 

- **(f)** Give the distribution of _Y_ = | _M_ |. 

_n_ **(g)** Give the distribution of _Q_ = _X_ 1[2] _[/]_ »u _i_ =2 _[X] i_[2][.] 

**2.4 Problems** 91 

**==> picture [334 x 14] intentionally omitted <==**

**==> picture [146 x 23] intentionally omitted <==**

- **2.2.** ⋆ Let _X_ and _Sn_[2][be][the][sample][mean][and][variance][of] _[X][i]_ 1 _, . . . , n_ . 

**==> picture [71 x 15] intentionally omitted <==**

**==> picture [255 x 16] intentionally omitted <==**

- **(b)** Give the distribution of _A_ = _nX_ 2 _/Sn_ 2[.] 

- **(c)** Give the distribution of 

**==> picture [94 x 26] intentionally omitted <==**

- **(d)** Show that 

**==> picture [197 x 28] intentionally omitted <==**

- **(e)** Give the distribution of 

**==> picture [104 x 28] intentionally omitted <==**

   - **(f)** Make a plot comparing _fH_ to a kernel density estimate (see Section I.7.4.2) obtained by simulating _H_ using, say, _n_ = 5 and so confirm that _fH_ is correct. More interestingly, also simulate _H_ but using Cauchy and Student’s _t_ data with 1 and 2 degrees of freedom instead, and overlay their kernel densities onto the plot. 

- **2.3.** ⋆ Recall Example 2.9. 

   - **(a)** Algebraically prove that _S_ is symmetric. 

   - **(b)** Construct a computer program which computes the p.d.f. and c.d.f. of _S_ . Plot the p.d.f. and c.d.f. of _S_ = _X_ 1 + _X_ 2 + _X_ 3, where _X_ 1 ∼ Unif _(_ −3 _,_ 2 _)_ , _X_ 2 ∼ Unif _(_ 0 _,_ 6 _)_ and _X_ 3 ∼ Unif _(_ 8 _,_ 9 _)_ (and they are independent). 

- **2.4.** ⋆ Let _S_ = _X/_ √3, where _X_ ∼ _t (_ 3 _)_ . Compute the density of _S_ via transformation and also by analytically inverting its c.f., which is _ϕS(t)_ = _(_ 1 + _t)_ e[−] _[t]_ . 

## **2.5.** ⋆ Derive (2.10). 

- **2.6.** ⋆ Derive (2.11) both analytically and using a graph similar to those in Figure 2.3. Use this to compute _fR_ ′ and E � _R_[′][�] for the density _fX,Y_ in Example 1.11. Then compute the density of _X/Y_ and its expected value and variance. 

92 **Sums and other functions of several random variables** 

## **2.7.** ⋆⋆ Derive (2.24). 

- **2.8.** Recall Example 2.16 on the normal–Laplace distribution, i.e., the convolution of a normal and a Laplace random variable. 

   - **(a)** ⋆ Show why _�(x)_ = 1 − _�(x)_ needs to be replaced by _�(_ − _x)_ for large _x_ . 

   - **(b)** ⋆ Examine what happens to the terms in (2.20) as _c_ → 1. As a particular case, take _c_ = 0 _._ 975 and _x_ = 1, for which (2.20) can no longer be used for calculation with software using double precision arithmetic. 

   - **(c)** ⋆ One way to avoid this numerical problem is to numerically integrate the expressions in (2.18) and (2.19). Construct a program to do this as efficiently as possible. 

   - **(d)** ⋆⋆ Derive (2.21) and (2.22). 

- **2.9.** ⋆ Let _Xi_ i _._ ∼i _._ d _._ Par I _(b, x_ 0 _)_ where _f_ Par I _(x_ ; _b, x_ 0 _)_ = _bx_ 0 _[b][x]_[−] _[(b]_[+][1] _[)]_[I] [ _[x]_ 0 _[,]_[∞] _[)][(x)]_[and] _[S][n]_[=] _n_ 

- � _i_ =1[ln] _[ X][i]_[.] 

   - **(a)** Derive the distribution of _S_ 1 = ln _X_ 1. 

   - **(b)** Using (2.9), derive _fZ (z)_ , where _Z_ = _X_ 1 _X_ 2. 

   - **(c)** From this, derive _fS_ 2 _(s)_ , where _S_ 2 = ln _Z_ . 

   - **(d)** Derive the distribution of _S_ 3 and guess that of _Sn_ . 

   - **(e)** Finally, derive the distribution of _Zn_ =[�] _[n] i_ =1 _[X][i]_[.] 

- **2.10.** ⋆ Let _X, Y_ i _._ ∼i _._ d _._ Unif _(_ 0 _,_ 1 _)_ . 

   - **(a)** Compute _fZ (z)_ , where _Z_ := _X_ − _Y_ . 

   - **(b)** Compute _fW (w)_ , where _W_ := | _Z_ | = | _X_ − _Y_ |. To which family does _fW (w)_ belong? 

   - **(c)** Compute _fA (a)_ , where _A_ = _(X_ + _Y) /_ 2. 

**==> picture [347 x 16] intentionally omitted <==**

**==> picture [265 x 29] intentionally omitted <==**

which is most easily determined using a Laplace transform (see Feller, 1971, p. 436; Resnick, 1992; Kao, 1996, pp. 33–34; Lange, 2003, pp. 33–34).[3] For _n_ = 1, this reduces to 

**==> picture [201 x 11] intentionally omitted <==**

> 3 Note that Feller’s equation (3.2) contains a mistake. And yes, the relevant page numbers from Kao (1996) and Lange (2003) do coincide! 

**2.4 Problems** 93 

while for _n_ = 2, 

**==> picture [284 x 147] intentionally omitted <==**

which is a kind of _symmetric triangular distribution_ ; see Problem 2.12 below. 

- **(a)** Show that (2.39) for _n_ = 3 reduces to 

**==> picture [305 x 38] intentionally omitted <==**

   - **(b)** Derive (2.40) directly by convoluting _fS_ 2 and _fX_ 3. 

   - **(c)** Compute _fA_ , where _A_ = _S_ 3 _/_ 3. 

   - **(d)** Program (2.39) and, for several values of _n_ , plot the location–scale transform of _Sn_ such that it has mean zero and variance one. Compare the density (via overlaid plots and the RPE) to the standard normal density. It appears that, for _n_ ≥ 12, they coincide considerably. Indeed, the standardized sum of independent uniform r.v.s was used in the ‘old days’ as a cheap way of generating normal r.v.s. Explain why, for any _n_ , the approximation will break down in the tails. 

- **2.12.** ⋆⋆ Consider the so-called _symmetric triangular distribution_ , which we will denote as Symtri _(a, b)_ , and is given by the isosceles triangle with base on the _x_ axis extending from _a_ to _b,_ with midpoint at _c_ = _(a_ + _b) /_ 2. 

   - **(a)** What is _h_ , the value of _fX (x)_ at the mode of the distribution? 

   - **(b)** Show that 

**==> picture [190 x 25] intentionally omitted <==**

- **(c)** Derive _FX (x)_ , the c.d.f. of _X_ in terms of _x_ , _a_ and _b_ . Hint: Perhaps one integral is enough. 

- **(d)** Writethedensity _fY (y)_ usingonlyoneexpression,where _Y_ ∼ Symtri _(_ − _d, d)_ . 

94 **Sums and other functions of several random variables** 

   - **(e)** Calculate V _(Y)_ . 

   - **(f)** Calculate V _(X)_ , where _X_ ∼ Symtri _(a, b)_ . 

   - i _._ i _._ d _._ 

   - **(g)** Let _Ui_ ∼ Unif _(k, k_ + _a)_ , _i_ = 1 _,_ 2, and _Y_ ∼ Symtri _(_ − _a, a)_ , _k_ ∈ R, _a_ ∈ R _>_ 0. Show that M _Y(s)_ = M _(U_ 1− _U_ 2 _)(s)_ , where M _X(s)_ is the m.g.f. of random variable _X_ , i.e., the difference between two i.i.d. uniform r.v.s is symmetric triangular distributed. Hint: Recall that M _(_ − _Y)(s)_ = M _Y(_ − _s)_ . 

- **(h)** If _Xi_ i _._ ∼i _._ d _._ Symtri _(a, b)_ , _i_ = 1 _, . . . , n_ , and _Y_ = max _(Xi)_ , give the formula for Pr _(Y < y)_ and evaluate for Pr � _Y <[a]_[+] 2 _[b]_ �. Hint: See equation (6.4) for the c.d.f. of the maximum of independent random variables. 

- **2.13.** ⋆ Let _S_ =[�] _[N] i_ =1 _[X][i]_[where] _[ N]_[is a geometric random variable with parameter] _[ p]_[,] independent of _Xi_ i _._ ∼i _._ d _._ exp _(λ)_ . 

   - **(a)** Derive the m.g.f., density and expected value of _S_ . 

   - **(b)** Derive E [ _S_ ] directly using iterated expectations. 

- **2.14.** ⋆ Let _fX,Y (x, y)_ = _fX,Y (x, y_ ; _a, b)_ = _cx[a] y[b]_ I _(_ 0 _,_ 1 _) (x)_ I _(_ 0 _,x) (y)_ for known _a, b >_ 0. 

   - **(a)** Calculate _c_ . 

   - **(b)** Compute the marginals _fX_ and _fY_ and their expectations. 

   - **(c)** Compute the conditionals _fX_ | _Y_ and _fY_ | _X_ , their expectations and the iterated expectations. 

   - **(d)** Compute the density of _S_ = _X_ + _Y_ and specialize to the cases _a_ = _b_ = 1 and _a_ = 2, _b_ = 3. 

- **2.15.** ⋆ Assume _Y_ 1 _, . . . , Yn_ i _._ ∼i _._ d _._[�] _µ, σY_[2] � independent of _Z_ ∼ �0 _, σ_ 2 _Z_ � and let _Xi_ = _Yi_ + _Z_ , _i_ = 1 _, . . . , n_ . **(a)** Compare E � _Xn_ � with E [ _X_ 1]. **(b)** Compare V � _Xn_ � with V _(X_ 1 _) /n_ . **(c)** Compare E[�] _Sn_[2] _[(X)]_ � with V _(X_ 1 _)_ . 

- **2.16.** From the joint density 

**==> picture [272 x 25] intentionally omitted <==**

with parameters _a, b_ ∈ R _>_ 0, show that the p.d.f. of _R_ = _X/Y_ is 

**==> picture [127 x 27] intentionally omitted <==**

(Rohatgi, 1984, p. 472 (14)) Some properties of this density were examined in Example I.7.2. 

**2.4 Problems** 95 

- **2.17.** Let _S_[2] be the sample variance of an i.i.d. normal sample. Compare the exact value of E � _S_[−][2][�] to the approximation of it based on (2.34). 

- **2.18.** ⋆ Let _(X, Y)_[′] ∼ N2 _(_ **0** _, �)_ , _�_ = � _ρ_ 1 _ρ_ 1 �, define _U_ = _X_ , _V_ = _Y/(X_[2] _/_ 1 _)_[1] _[/]_[2] = _Y/_ | _X_ |. If _ρ_ = 0, then, from Example 2.15, _V_ ∼ _t_ 1. Derive the p.d.f. of _V_ for 0 ≤ _ρ <_ 1, and show that _V_ ∼ _t_ 1 iff _ρ_ = 0, i.e., that it is also necessary that, in the ratio which constructs a Student’s _t_ r.v., the r.v.s in the numerator and denominator ( _Z_ and _C_ , respectively, in Example 2.15) are independent in the case of one degree of freedom. As mentioned in Chen and Adatia (1997), it can be shown that this is true in the general case of _n_ degrees of freedom, _n_ ∈ N. 

- **2.19.** ⋆ The digamma function is given by 

**==> picture [266 x 25] intentionally omitted <==**

(Andrews, Askey and Roy, 1999, p. 26) with higher-order derivatives denoted as 

**==> picture [274 x 27] intentionally omitted <==**

_n_ = 1 _,_ 2 _, . . . ,_ also known as the _polygamma function_ . Numeric methods exist for their evaluation; see Abramowitz and Stegun (1972, Section 6.3). Matlab version 7 includes a function, psi, to compute _ψ[(n)] (s)_ , and to call the Maple engine from Matlab version 7 (via the Symbolic Math Toolbox), use mfun(’Psi’,n,x). 

A result of general interest (and required when we compute the variance of a Gumbel r.v.) is that 

**==> picture [235 x 26] intentionally omitted <==**

see Andrews, Askey and Roy (1999, p. 51 and 55) for proof. 

As convenient numeric methods were not always available for the computation of the polygamma function, it is of interest to know how one could compute them. We need only consider _s_ ∈ [1 _,_ 2], because, for _s_ outside [1 _,_ 2], the recursion (Abramowitz and Stegun, 1972, eqs 6.3.5 and 6.4.6) 

**==> picture [254 x 12] intentionally omitted <==**

can be used. 

This method, when applicable, is also of value for computing functions for which canned numeric procedures are not available. We consider truncating the 

96 **Sums and other functions of several random variables** 

expansions 

**==> picture [329 x 79] intentionally omitted <==**

(Abramowitz and Stegun, 1972, eqs 6.3.16 and 6.4.10), where _γ_ is Euler’s constant, and then approximating the tail sum by its continuity corrected integral, e.g., for (2.45), 

**==> picture [263 x 32] intentionally omitted <==**

This yields, for 1 ≤ _s_ ≤ 2, 

**==> picture [320 x 43] intentionally omitted <==**

For (2.44), we get 

**==> picture [318 x 32] intentionally omitted <==**

Derive (2.46) and (2.47). 

## _**3**_ 

## **The multivariate normal distribution** 

Generally, a meaningful multivariate distribution is produced by extending some special features of a univariate probabilistic model. However, there are several potential multivariate extensions of a given univariate distribution, due to the impossibility of obtaining a standard set of criteria that can always be applied to produce a unique distribution which could unequivocally be called _the_ multivariate version. 

The well-known exception is the multivariate normal. 

(Papageorgiou, 1997) 

This chapter serves to introduce one of the most important multivariate distributions. Section 3.1 is concerned with the first two moments of vectors of random variables in general. Then, Section 3.2 introduces the multivariate normal and states its main properties without proof. These are developed in subsequent sections, along with other useful aspects of the multivariate normal. Section 3.8 is a review of matrix algebra. 

## **3.1 Vector expectation and variance** 

Let **X** = _(X_ 1 _, . . . , Xn)_[′] be an r.v. such that E [ _Xi_ ] = _µi_ , V _(Xi)_ = _σi_[2] and Cov _Xi, Xj_ = _σij_ . Then, for function _g_ : R _[n]_ → R _[m]_ expressible as **g** _(_ **X** _)_ = _(g_ 1 _(_ **X** _) , . . . , gm (_ **X** _))_[′] , the expected value of vector **g** _(_ **X** _)_ is defined by 

**==> picture [182 x 19] intentionally omitted <==**

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

98 **The multivariate normal distribution** 

with the most prominent case being the elementwise identity function, i.e., 

**==> picture [220 x 11] intentionally omitted <==**

so that 

**==> picture [281 x 26] intentionally omitted <==**

usually denoted _**µ**_ **X** or just _**µ**_ . Although one could analogously the vector of variances as, say, **d** _(_ **X** _)_ = � _σ_ 1[2] _[, . . . , σ]_[ 2] _n_ �, it is more common to denote by V _(_ **X** _)_ the matrix of covariances, 

**==> picture [331 x 69] intentionally omitted <==**

which is symmetric and often designated by _�_ **X** or just _�_ . Note that a particular element of _�_ is given by 

**==> picture [248 x 14] intentionally omitted <==**

- ⊖ _**Example 3.1**_ In Example I.6.7, the mean, variance, and covariance corresponding to the elements of a multinomial r.v., **X** = _(X_ 1 _, . . . , Xk)_ ∼ Multinom _(n,_ **p** _)_ , **p** = _(p_ 1 _, . . . , pk)_ , were shown to be E [ _Xi_ ] = _npi_ , V _(Xi)_ = _npiqi_ , and Cov[�] _Xi, Xj_ � = − _npipj_ , where _qi_ = 1 − _pi_ . Thus, E[ **X** ] = _n_ **p**[′] and 

**==> picture [204 x 56] intentionally omitted <==**

from (3.1) and (3.2), respectively. 

■ 

From (3.2), the vector of variances **d** is seen to be diag _(�)_ . For any matrix **A** ∈ R _[m]_[×] _[n]_ and vector **b** ∈ R _[m]_ , it follows from the properties of univariate expected value that E [ **AX** + **b** ] = **A** _**µ**_ **X** + **b** , while 

**==> picture [298 x 48] intentionally omitted <==**

**3.1 Vector expectation and variance** 99 

i.e., 

**==> picture [232 x 24] intentionally omitted <==**

An important special case is _m_ = 1; if **a** = _(a_ 1 _, a_ 2 _, . . . , an)_[′] ∈ R _[n]_ is a column vector, then 

**==> picture [311 x 31] intentionally omitted <==**

as given in (I.6.4). From (3.5), we easily verify that _�_ = V _(_ **X** _)_ is positive semi-definite. Let _Y_ **a** = **a**[′] **X** for any vector **a** ∈ R _[n]_ and note that 

**==> picture [147 x 14] intentionally omitted <==**

If 0 _<_ V _(Y_ **a** _)_ for all nonzero **a** , i.e., **a** ∈ R _[n]_ \ **0** , then _�>_ 0, i.e., is positive definite. As in the univariate case, it also makes sense to speak of the covariance of two r.v.s **X** = _(X_ 1 _, . . . , Xn)_[′] and **Y** = _(Y_ 1 _, . . . , Ym)_[′] , given by 

**==> picture [357 x 56] intentionally omitted <==**

an _n_ × _m_ matrix with _(i, j)_ th element _σXi ,Yj_ = Cov � _Xi, Yj_ �. From symmetry, Cov _(_ **X** _,_ **Y** _)_ = Cov _(_ **Y** _,_ **X** _)_[′] . More generally, 

**==> picture [252 x 13] intentionally omitted <==**

with important special case 

**==> picture [359 x 49] intentionally omitted <==**

for vectors **a** = _(a_ 1 _, a_ 2 _, . . . , an)_ ∈ R _[n]_ and **b** = _(b_ 1 _, b_ 2 _, . . . , bm)_ ∈ R _[m]_ , as in (I.6.5). One could also express the variance of the weighted sum of multivariate r.v.s, V[��] _[k] i_ =1 **[A]** _[i]_ **[X]** _[i]_ �, in terms of weighted covariances of the **X** _i_ . For two r.v.s, this is 

**==> picture [349 x 11] intentionally omitted <==**

assuming, of course, that the sizes of **AX** , **BY** and **b** are the same. 

100 **The multivariate normal distribution** 

## **3.2 Basic properties of the multivariate normal** 

The joint density of vector **Z** = _(Z_ 1 _, . . . Zn)_[′] , where _Zi_ i _._ ∼i _._ d _._ N _(_ 0 _,_ 1 _)_ is 

**==> picture [338 x 32] intentionally omitted <==**

and is referred to as the _standard (n-variate) multivariate normal_ and denoted **Z** ∼ N _(_ **0** _,_ **I** _n)_ . As the components of **Z** are i.i.d., it follows that E [ **Z** ] = **0** and, recalling ind (3.3) and (I.5.20), V _(_ **Z** _)_ = **I** _n_ . If instead, _X_ 1 _, . . . , Xn_ ∼ N _µi, σi_[2][,][then][their][joint] density is 

**==> picture [319 x 78] intentionally omitted <==**

- ⊖ _**Example 3.2**_ (Example I.8.3 cont.) Recalling Example I.8.3, we see that normality of the two marginals does not imply joint normality. In fact, as in Pierce and Dykstra (1969), extending that density to the _n_ -variate case as 

**==> picture [280 x 32] intentionally omitted <==**

a similar calculation shows that the joint density of the _n_ − 1 r.v.s **Y** _j_ = **X** \ _Xj_ is ∞ _f_ **Y** _j_ **y** _j_ = −∞ _[f]_ **[X]** _[ (]_ **[x]** _[)]_[ d] _[x][j]_[=] _[ I]_[1][ +] _[ I]_[2][,][where] _[I]_[2][=][ 0][and] 

**==> picture [154 x 37] intentionally omitted <==**

showing that **Y** _j_ ∼ N _n_ −1 _(_ **0** _,_ **I** _)_ , the joint density of _n_ − 1 independent N _(_ 0 _,_ 1 _)_ r.v.s. This implies that _any k_ -size subset of **X** has a N _k (_ **0** _,_ **I** _)_ distribution, i.e., _all_ 2 _[n]_ − 2 marginals are normally distributed. ■ 

The joint density (3.8) is still restricted to having independent components. Far more generally, **Y** is an ( _n_ -variate) multivariate normal r.v. if its density is given by 

**==> picture [306 x 25] intentionally omitted <==**

**3.2 Basic properties of the multivariate normal** 101 

**==> picture [360 x 154] intentionally omitted <==**

**----- Start of picture text -----**<br>
3 4<br>3<br>2<br>2<br>1<br>1<br>0 0<br>−1<br>−1<br>−2<br>−2<br>−3<br>−3 −4<br>−3 −2 −1 0 1 2 3 −4 −3 −2 1 0 1 2 3 4<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 3.1** (a) Contour plot of the bivariate normal density (3.9) with _µ_ 1 = _µ_ 2 = 0, _σ_ 1[2][=] _[ σ]_[ 2] 2[=][ 1] and _σ_ 12 = 0 _._ 6. (b) Scatterplot of 1000 simulated values from that distribution 

denoted **Y** ∼ N _(_ _**µ** , �)_ , where _**µ**_ = _(µ_ 1 _, . . . , µn)_[′] ∈ R _[n]_ and _�>_ 0 with _(i, j)_ th element _σij_ , _σi_[2][:][=] _[ σ][ii]_[.][If][the][number][of][components][needs][to][be][emphasized,][we][write] **Y** ∼ N _n (_ _**µ** , �)_ . The form of (3.9) will be justified in Section 3.3 below. 

- ⊖ _**Example 3.3**_ The _standard bivariate normal_ distribution has density (3.9), _n_ = 2, _µ_ 1 = _µ_ 2 = 0, and _σ_ 1[2][=] _[ σ]_[ 2] 2[=][ 1, with] _[ σ]_[12][such that] _[ �]_[is positive definite, or][ |] _[σ]_[12][|] _[ <]_[ 1.] Figure 3.1(a) illustrates (3.9) for _σ_ 12 = 0 _._ 6 with a contour plot of the density, while Figure 3.1(b) shows a scatterplot of 1000 simulated values of **Y** using the method of simulation discussed below in Section 3.4. The contour plot can be compared to Figure I.8.3, which shows a similar, but nonnormal, bivariate density. 

normal p.d.f. 

**==> picture [256 x 10] intentionally omitted <==**

where _φ_ is the univariate standard normal p.d.f. It is clearly exact when _X_ and _Y_ are independent ( _σ_ 12 = 0), and worsens as the absolute correlation between _X_ and _Y_ increases. Figure 3.2(a) shows approximation (3.10) for _σ_ 12 = 0 _._ 6, which can be compared with the exact density in Figure 3.1. Figure 3.2(b) uses _σ_ 12 = −0 _._ 2, and shows that the approximation is reasonable for small | _σ_ 12|. ■ 

Important facts involving the multivariate normal distribution (3.9) are: 

1. The two moments are 

**==> picture [125 x 10] intentionally omitted <==**

and parameters _**µ**_ and _�_ completely determine, or characterize, the distribution. Thus, if **X** and **Y** are both multivariate normal with the same mean and variance, then they have the same distribution. 

102 **The multivariate normal distribution** 

**==> picture [359 x 154] intentionally omitted <==**

**----- Start of picture text -----**<br>
3 3<br>2 2<br>1 1<br>0 0<br>−1 −1<br>−2 −2<br>−3 −3<br>−3 −2 −1 0 1 2 3 −3 −2 −1 0 1 2 3<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 3.2** Contour plot of approximation (3.10) to the standard bivariate normal density for (a) _σ_ 12 = 0 _._ 6 and (b) _σ_ 12 = −0 _._ 2 

2. All 2 _[n]_ − 2 marginals are normally distributed with mean and variance given appropriately from _**µ**_ and _�_ . For example, _Yi_ ∼ N � _µi, σi_[2] � and, for _i_ ̸= _j_ , 

**==> picture [171 x 27] intentionally omitted <==**

3. An important special case is the bivariate normal, 

**==> picture [273 x 26] intentionally omitted <==**

where, recalling (I.5.26), Corr _(Y_ 1 _, Y_ 2 _)_ = _ρ_ , as shown in Problem 3.9. The density in the bivariate case is not too unsightly without matrices: 

**==> picture [269 x 31] intentionally omitted <==**

where 

**==> picture [263 x 29] intentionally omitted <==**

The marginal distributions are _Yi_ ∼ N � _µi, σi_[2] �, _i_ = 1 _,_ 2. 

4. If _Yi_ and _Yj_ are jointly normally distributed, then they are independent iff Cov � _Yi, Yj_ � = 0. (This will be proven below.) For the bivariate normal above, _Y_ 1 and _Y_ 2 are independent iff _ρ_ = 0. For the general multivariate case, this extends to 

**3.2 Basic properties of the multivariate normal** 103 

nonoverlapping subsets, say **Y** _I_ and **Y** _J_ , where _I_ is an indexing set:[1] 

**==> picture [187 x 10] intentionally omitted <==**

_**Remark**_ **:** It is essential to emphasize that this result assumes that **Y** _(i)_ and **Y** _(j)_ are jointly normally distributed. It is **not** necessarily true that univariate normal r.v.s whose correlation is zero are independent. To take an example from Melnick and Tenenbein (1982), let _X_ ∼ N _(_ 0 _,_ 1 _)_ and set _Y_ = _X_ if | _X_ | ≤ _c_ , and _Y_ = − _X_ otherwise, where _c_ is such that E[ _XY_ ] = 0. This leads to the equation 

**==> picture [83 x 23] intentionally omitted <==**

the solution of which is 1.53817225445505 to machine precision found using the Matlab code 

a=optimset(’tolx’,1e-12); format long - fzero(inline(’normcdf(c)-0.75 c*normpdf(c)’),[1.5 1.6],a) 

From symmetry, _Y_ ∼ N _(_ 0 _,_ 1 _)_ . Clearly, _X_ and _Y_ are not jointly normally distributed, but they _are_ uncorrelated! Figure 3.3 shows a scatterplot of 200 simulated _(X, Y)_ points, confirming their massive nonlinear dependence structure, while simulating 1 million pairs and computing their sample covariance yields a value under 1 _/_ 1000. Other examples of uncorrelated marginally normal r.v.s such that the joint distribution is not bivariate normal are given in Kowalski (1973). ■ 

**==> picture [170 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
3<br>2<br>1<br>0<br>−1<br>−2<br>−−33 −2 −1 0 1 2 3<br>**----- End of picture text -----**<br>


**Figure 3.3** Scatterplot of marginally normal but not bivariate normal r.v.s 

5. For nonoverlapping subsets **Y** _(i)_ and **Y** _(j)_ of **Y** , the conditional distribution of **Y** _(i)_ | **Y** _(j)_ is also normally distributed. The general case is given in (3.22) below; 

> 1 That is, _I_ = { _i_ 1 _, . . . , ik_ }, 1 ≤ _k < n_ , _ij_ ∈ _Nn_ := {1 _,_ 2 _, . . . , n_ } for _j_ = 1 _, . . . , k_ , such that _iℓ_ ̸= _im_ for _ℓ_ ̸= _m_ , and _J_ = _Nn_ \ _I_ . 

104 **The multivariate normal distribution** 

in the bivariate normal case, the conditionals are 

**==> picture [294 x 51] intentionally omitted <==**

6. Let **a** ∈ R _[n]_ \ **0** be column vector. The linear combination _L_ = **a**[′] **Y** =[�] _[n] i_ =1 _[a][i][Y][i]_[is] normally distributed with mean E [ _L_ ] =[�] _[n] i_ =1 _[a][i][µ][i]_[=] **[ a]**[′] _**[µ]**_[ and variance][ V] _[ (L)]_[from] (3.5). More generally, with **A** ∈ R _[m]_[×] _[n]_ a full rank matrix with _m_ ≤ _n_ , the set of linear combinations 

**==> picture [274 x 26] intentionally omitted <==**

using (3.4). 

- ⊛ _**Example 3.4**_ Let _Xi_ i _._ ∼i _._ d _._ N _(_ 0 _,_ 1 _)_ , _i_ = 1 _,_ 2, and consider the joint density of their sum and difference, **Y** = _(S, D)_ , where _S_ = _X_ 1 + _X_ 2 and _D_ = _X_ 1 − _X_ 2. Let **A** = � 11 −11 � and **X** = _(X_ 1 _, X_ 2 _)_ ∼ N _(_ **0** _,_ **I** 2 _)_ , so that **Y** = **AX** . From property 6 above, it follows that **Y** ∼ N � **A0** _,_ **AIA**[′][�] or **Y** ∼ N _(_ **0** _,_ 2 **I** 2 _)_ , i.e., _S_ ∼ N _(_ 0 _,_ 2 _)_ , _D_ ∼ N _(_ 0 _,_ 2 _)_ and _S_ and _D_ are independent. ■ 

_**Remark**_ **:** There is actually more to the previous example than meets the eye. It can be shown that the converse holds, namely that, if _X_ 1 and _X_ 2 are independent r.v.s such that their sum and difference are independent, then _X_ 1 and _X_ 2 are normally distributed. The result characterizes the normal distribution and was first shown by Sergei Natanovich Bernstein in 1941. See Seneta (1982) for a biography of Bernstein and a list of his publications. The theorem is also detailed in Bryc (1995, Section 5.1), where other characterizations of the normal distribution are presented. See also Section 3.7 and Kotz, Balakrishnan and Johnson (2000, Sections 45.7 and 46.5) for further detail on characterization of the normal distribution. ■ 

- ⊖ _**Example 3.5**_ The bivariate density 

**==> picture [299 x 14] intentionally omitted <==**

given by Castillo and Galambos (1989) has the interesting (but not unique) property that both conditional distributions are normal but _X, Y_ are obviously not jointly normal. The code in Listing 3.1 produces the plots in Figure 3.4. ■ 

- ⊛ _**Example 3.6**_ Let _X_ and _Y_ be bivariate normal with _µ_ 1 = _µ_ 2 = 0, _σ_ 1 = _σ_ 2 = 1 and correlation coefficient _ρ_ = 0 _._ 5. To evaluate Pr _(X > Y_ + 1 _)_ , observe that, from fact 6 above and (I.6.4), _X_ − _Y_ ∼ N _(_ 0 − 0 _,_ 1 + 1 − 2 _(_ 0 _._ 5 _))_ = N _(_ 0 _,_ 1 _)_ , so that Pr _(X > Y_ + 1 _)_ = 1 − _�(_ 1 _)_ ≈ 0 _._ 16. To evaluate Corr _(X_ − _Y_ + 1 _, X_ + _Y_ − 2 _)_ , note that 

Cov _(X_ − _Y_ + 1 _, X_ + _Y_ − 2 _)_ = E [ _(X_ − _Y) (X_ + _Y)_ ] = E � _X_[2][�] − E � _Y_[2][�] = 0 

**3.2 Basic properties of the multivariate normal** 105 

xvec=-6:0.1:6; yvec=xvec; 

lx=length(xvec); ly=length(yvec); f=zeros(lx,ly); for xloop=1:lx, x=xvec(xloop); for yloop=1:ly, y=yvec(yloop); f(xloop,yloop)=exp(-(x^2+y^2+2*x*y*(x+y+x*y))); end 

end 

contour(xvec,yvec,f), grid x1=find(xvec==-1); x2=find(xvec==0); x3=find(xvec==1); figure, plot(yvec,f(x1,:),’r-’,yvec,f(x2,:),’g--’,yvec,f(x3,:),’b-.’) 

**Program Listing 3.1** Generates the plots in Figure 3.4 

**==> picture [359 x 140] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 1<br>1 0.8<br>0.6<br>0<br>0.4<br>−1<br>0.2<br>−2<br>0<br>−2 −1 0 1 −6 −4 −2 0 2 4 6<br>**----- End of picture text -----**<br>


**Figure 3.4** Contour plot of the bivariate density (3.15) (left) and three conditionals (right) 

and thus the correlation is zero. From facts 4 and 6, we see that _X_ + _Y_ and _X_ − _Y_ are independent. See also Example 2.5 and Problem I.8.1. ■ 

⊚ _**Example 3.7**_ We wish to calculate the density of _X_ 1 | _S_ , where _Xi_ i _._ ∼i _._ d _._ N � _µ, σ_[2][�] , _i_ = 1 _, . . . , n_ , and _S_ =[�] _[n] i_ =1 _[X][i]_[.][Let] _[L]_[1][=] _[ X]_[1][=] **[ a]**[′] 1 **[X]**[and] _[L]_[2][=][ �] _[n] i_ =1 _[X][i]_[=] **[ a]**[′] 2 **[X]**[for] **a** 1 = _(_ 1 _,_ 0 _, . . . ,_ 0 _)_[′] and **a** 2 = _(_ 1 _,_ 1 _, . . . ,_ 1 _)_[′] , so that, from property 6, 

**==> picture [267 x 87] intentionally omitted <==**

with _ρ_ = _n_[−][1] _[/]_[2] . From property 5, _(X_ 1 | _S_ = _s)_ ∼ N[�] _s/n, σ_[2][ �] 1 − _n_[−][1][��] . 

106 **The multivariate normal distribution** 

A direct approach which uses only the fact that sums of normal are normal is as follows. We know _S_ ∼ N _nµ, nσ_[2] and also that _S_ | _X_ 1 = _x_ ∼ N _x_ + _(n_ − 1 _) µ, (n_ − 1 _) σ_[2] . Letting _φ x_ ; _µ, σ_[2] denote the N ( _µ, σ_[2] density evaluated at _x_ , Bayes’ rule implies that _fX_ 1| _S (x_ | _s)_ is 

**==> picture [339 x 108] intentionally omitted <==**

after some simplification, where _v_ = _(n_ − 1 _) σ_[2] _/n_ and _k_ = _sn_[−][1] . Thus, _X_ 1 | _S_ ∼ N _(k, v)_ as before. ■ 

While the p.d.f. (3.9) is straightforward to evaluate numerically, the c.d.f. of the multivariate normal distribution is, in general, not, but simulation can be effectively used. This is discussed in Section 3.4 below. 

## **3.3 Density and moment generating function** 

In addition to using the tools of vector m.g.f.s and their characterizing properties discussed earlier, this section will require some matrix concepts, such as rank, spectral decomposition and square root. These are briefly outlined in Section 3.8. Let **Z** ∼ N _(_ **0** _,_ **I** _n)_ so that _fZ (z)_ = _(_ 2 _π)_[−] _[n/]_[2] e[−] **[z]**[′] **[z]** _[/]_[2] . The m.g.f. of **Z** is 

**==> picture [282 x 60] intentionally omitted <==**

Of interest are the m.g.f. and density of the generalized location–scale family **Y** = **a** + **BZ** , **a** ∈ R _[m]_ , **B** ∈ R _[m]_[×] _[n]_ , such that rank _(_ **B** _)_ = _m_ ≤ _n_ . Observe that _**µ**_ := E [ **Y** ] = **a** and, from (3.4), := V _(_ **Y** _)_ = **BB**[′] ∈ R _[m]_[×] _[m]_ . Furthermore, 

**==> picture [298 x 37] intentionally omitted <==**

**3.3 Density and moment generating function** 107 

To derive the density of **Y** , first observe that _m_ = rank _(_ **B** _)_ = rank � **BB**[′][�] = rank _(�)_ , so that _�>_ 0 and _�_[1] _[/]_[2] _>_ 0, where _�_[1] _[/]_[2] _�_[1] _[/]_[2] = _�_ (see Section 3.8 for details on the construction of _�_[1] _[/]_[2] ). Defining **L** = _�_[−][1] _[/]_[2] _(_ **Y** − _**µ** )_ , we have, from (3.16), 

**==> picture [315 x 34] intentionally omitted <==**

so that, from the characterization property of m.g.f.s, **L** is standard multivariate normal (of size _m_ ). As **Y** = _**µ**_ + _�_[1] _[/]_[2] **L** and _∂�_[−][1] _[/]_[2] _(_ **Y** − _**µ** ) /∂_ **Y** = _�_[−][1] _[/]_[2] , transforming and using a basic property of determinants yields 

**==> picture [304 x 47] intentionally omitted <==**

which is the multivariate normal density, as in (3.9), **Y** ∼ N _(_ _**µ** , �)_ . From M **Y** , it is clear that the distribution is completely determined by _**µ**_ and _�_ , i.e., its mean and variance–covariance matrix. 

Furthermore, given any _**µ**_ ∈ R _[n]_ and any _n_ × _n_ positive definite matrix _�_ , a random variable **Y** can be constructed such that **Y** ∼ N _(_ _**µ** , �)_ . This is easily accomplished by letting **Z** ∼ N _(_ **0** _,_ **I** _n)_ and taking **Y** = _**µ**_ + _�_[1] _[/]_[2] **Z** . Then E [ **Y** ] = _**µ**_ and, recalling (3.4), V _(_ **Y** _)_ = _**�**_ . As the normal is characterized by its mean and variance, it follows that **Y** ∼ N _(_ _**µ** , �)_ . 

More generally, Problem 1.6 shows that, if **Y** ∼ N _(_ _**µ** , �)_ , then, for appropriately sized **a** and **B** , 

**==> picture [299 x 11] intentionally omitted <==**

If **B** is _m_ × _n_ and either (i) _m_ ≤ _n_ and rank _(_ **B** _) < m_ or (ii) _m > n_ , then _**�**_ is only positive semi-definite with det _(_ _**�** )_ = 0 and, consequently, **X** does not have an _m_ -dimensional p.d.f. 

⊚ _**Example 3.8**_ Let **Y** = _(Y_ 1 _, Y_ 2 _)_ ∼ N2 _(_ _**µ** , �)_ with Corr _(Y_ 1 _, Y_ 2 _)_ = _ρ_ = _σ_ 12 _/σ_ 1 _σ_ 2, so that, with _Zi_ = _(Yi_ − _µi) /σi_ and _zi_ = _(yi_ − _µi) /σi_ , _i_ = 1 _,_ 2, 

**==> picture [334 x 10] intentionally omitted <==**

To see that **Z** = _(Z_ 1 _, Z_ 2 _)_ is standard bivariate normal, take **a** and **B** as 

**==> picture [260 x 58] intentionally omitted <==**

108 **The multivariate normal distribution** 

so that (3.18) implies 

**==> picture [266 x 22] intentionally omitted <==**

Observe also that Corr _(Y_ 1 _, Y_ 2 _)_ = _ρ_ = Corr _(Z_ 1 _, Z_ 2 _)_ . ■ 

An important special case of (3.18) is when **a** = **0** and **B** = **b** = _(b_ 1 _, . . . , bn)_ , so that 

**==> picture [186 x 30] intentionally omitted <==**

_n_ and **b**[′] _**µ**_ is a scalar. Moreover, if x = diag ( _σ_ 1[2] _[, . . . , σ]_[ 2] _n_ )[, then] _[ σ]_[ 2][=] _i_ =1 _[b] i_[2] _[σ]_[ 2] _i_[, giving] 

**==> picture [266 x 29] intentionally omitted <==**

## **3.4 Simulation and c.d.f. calculation** 

Generating a sample of observations from r.v. **Z** ∼ N _(_ **0** _,_ **I** _n)_ is obviously quite easy: each of the _n_ components of vector **Z** is i.i.d. standard univariate normal, for which simulation methods are well known. As **Y** = _**µ**_ + x 1 _/_ 2 **Z** follows a N _(_ _**µ**_ >>) distribution, realizations of **Y** can be obtained from the computed samples **z** as _**µ**_ + > 1 _/_ 2 **z** , where x 1 _/_ 2 can be computed via the Cholesky decomposition (see Section 3.8). 

For example, to simulate a pair of mean-zero bivariate normal r.v.s with covariance matrix 

**==> picture [71 x 26] intentionally omitted <==**

i.e., with unit variance and correlation _ρ_ say **z** = _(z_ 1 _, z_ 2 _)_[′] , and then set **y** = x 1 _/_ 2 **z** . The following code accomplishes this in Matlab for _ρ_ = 0 _._ 6: 

rho=0.6; [V,D]=eig([1 rho; rho 1]); C=V*sqrt(D)*V’; z=randn(2,1); y=C*z; 

To generate _T_ realizations of **y** , the last line above could be repeated _T_ times, or done ‘all at once’ as 

T=100; z=randn(2,T); y=C*z; 

which is easier, more elegant, and far faster in Matlab. 

**3.4 Simulation and c.d.f. calculation** 109 

Similarly, to generate _T_ = 10[6] pairs of bivariate normal r.v.s with 

**==> picture [339 x 25] intentionally omitted <==**

use 

s1sqr=3; s2sqr=4; rho=0.5; sigma12=rho*sqrt(s1sqr*s2sqr) [V,D]=eig([s1sqr sigma12; sigma12 s2sqr]); C=V*sqrt(D)*V’; T=1000000; z=randn(2,T); mu=[1 ; 2]; y= kron(mu,ones(1,T)) + C*z; mean(y’), cov(y’), corr(y’) 

where the last line serves as 

With the ability to straightforwardly simulate r.v.s, the c.d.f. Pr _(_ **Y** ≤ **y** _)_ can be calculated by generating a large sample of observations and computing the fraction which satisfy **Y** ≤ **y** . Continuing the previous calculation, the c.d.f. of **Y** at _(_ 1 _._ 5 _,_ 2 _._ 5 _)_ can be approximated by 

length( find(y(1,:)<1.5 \& y(2,:)<2.5) ) / length(y) 

which, using _T_ = 10[6] , yields about three- to four-digit accuracy. The exact answer, to seven digits, is 0 _._ 4459117. 

More generally, the probability of any region can be computed. For example, in the zero-mean, unit-variance bivariate case with correlation _ρ_ , the probability that both _Y_ 1 and _Y_ 2 are positive (referred to as an _orthant_ probability) can be computed with the following code over a grid of _ρ_ -values: 

rhovec=-0.99:0.01:0.99; n=1000000; emp1=zeros(1,length(rhovec)); for loop=1:length(rhovec) rho=rhovec(loop); [V,D]=eig([1 rho; rho 1]); C=V*sqrt(D)*V’; z=randn(2,n); y=C*z; emp1(loop)=length( find(y(1,:)>0 & y(2,:)>0) ) / length(y); end plot(rhovec,emp1) 

The resulting plot is shown in Figure 3.5. Note that use of 1 million replications ensures a very smooth plot. In this case, a closed-form solution for the orthant 

**==> picture [186 x 144] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.5<br>0.45<br>0.4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−1 −0.5 0 0.5 1<br>**----- End of picture text -----**<br>


**Figure 3.5** Orthant probability Pr _(Y_ 1 _>_ 0 _, Y_ 2 _>_ 0 _)_ for **Y** bivariate normal versus correlation _ρ_ 

110 **The multivariate normal distribution** 

probability is 1 _/_ 4 + arcsin _(ρ)/_ 2 _π_ , as published by W. Sheppard in 1899. See Kotz, Balakrishnan and Johnson (2000, p. 265), Stirzaker (2003, p. 387), or the references in Fang, Kotz and Ng (1990, p. 53) for details on the derivation. Kotz, Balakrishnan and Johnson (2000, p. 263) give similar formulae for several other regions involving integers, e.g., Pr _(Y_ 1 _>_ 2 _, Y_ 2 _>_ 1 _)_ =[√] 1 _/(_ 8 _π)(_ 1 + _ρ)_[2] . Notice also that, from (I.5.3), 

**==> picture [178 x 11] intentionally omitted <==**

**==> picture [185 x 10] intentionally omitted <==**

which is also intuitive from the symmetry of the distribution. 

The above simulation technique can be used with more complicated regions. To calculate, say, the region given by _Y_ 2 _>_ 0 and _Y_ 1 _< Y_ 2, i.e., 

**==> picture [237 x 25] intentionally omitted <==**

the previous code could be used, but with the line replaced by 

emp1(loop)=length( find(y(2,:)>0 & y(1,:)>y(2,:)) ) / length(y); 

Computing this reveals that the probability is precisely half of the orthant probability just computed, which follows because this density is symmetric over the line _y_ 1 = _y_ 2. 

In the bivariate case, numeric integration of the density (3.9) is still a feasible alternative to simulation, though hardly any faster. Calling bvnrectangle([0 0]’,[1 rho; rho 1], 0,8,0,8) using the program in Listing 3.2 will compute (3.20). 

function area=bvnrectangle(mu,Sig,xmin,xmax,ymin,ymax) Siginv=inv(Sig); detSig=det(Sig); area=dblquad(@bvnpdf,xmin,xmax,ymin,ymax,1e-6,@quadl,mu,Siginv,detSig); function f=bvnpdf(xvec,y,mu,Siginv,detSig) % multivariate normal pdf at x,y with mean mu and inverse var cov Siginv % optionally pass detSig, the determinant of varcov matrix Sig if nargin<4, detSig=1/det(Siginv); end for xloop=1:length(xvec) x=xvec(xloop); if x>y f(xloop)=0; else v=[x;y]; e=(v-mu)’ * Siginv * (v-mu); f(xloop)=exp(-e/2) / (2*pi) / sqrt(detSig); end end 

**Program Listing 3.2** Integrates a region of the bivariate normal density with mean mu (pass as column vector) and variance–covariance matrix Sig 

**3.5 Marginal and conditional normal distributions** 111 

It works by integrating over a rectangle, as required by the Matlab function dblquad, and setting the density to zero over regions which should not be included. 

The evaluation of the bivariate normal c.d.f. arises frequently in practice; notice from (3.19) that it is sufficient to construct an algorithm for the c.d.f. of the standard bivariate normal. This could be computed with bivariate integration as in program bvnrectangle with xmin and ymin taken to be large negative values, e.g., −10. This is far less efficient than summing enough terms of a convergent series, the most popular of which is the so-called _tetrachoric series_ , developed by Pearson in 1901 (see Gupta, 1963). The convergence becomes slower as | _ρ_ | → 1, prompting the work of Vasicek (1998), who gives a different series expression which converges fast for large _ρ_ . The derivation of this method, as well as the formulae for the tetrachoric series expansion, can be found there. The program in Listing 3.3 implements both methods based on the recommendation of Vasicek (1998) to use the tetrachoric series for _ρ_[2] _<_ 0 _._ 5 and the new series otherwise. 

function F = bvncdf(xvec,yvec,rho) F=zeros(length(xvec),length(yvec)); for xloop=1:length(xvec), for yloop=1:length(yvec) x=xvec(xloop); y=yvec(yloop); if x==0 && y==0 F(xloop,yloop) = 1/4 + asin(rho)/(2*pi); elseif y==0 F(xloop,yloop)=mvncdf0(x,rho); elseif x==0 F(xloop,yloop)=mvncdf0(y,rho); else F(xloop,yloop)=mvncdf0(x,(rho*x-y)/sqrt(x^2-2*rho*x*y+y^2)... *sign(x))+mvncdf0(y,(rho*y-x)/sqrt(x^2-2*rho*x*y+y^2)... *sign(y))-0.5*double(x*y<0); end end, end 

**Program Listing 3.3** Computes the standard bivariate normal c.d.f. based on the results and recommendations in Vasicek (1998), in which all the formulae can be found; continued in Listing 3.4 

_**Remark**_ **:** Boys (1989) discusses other methods for computing bivariate normal probabilities, while Genz (2004) considers the bivariate and trivariate case for both the normal and Student’s _t_ . For higher dimensions, see Genz (1992), Hajivassiliou, McFadden and Ruud (1996), Vijverberg (2000) and the references therein. Gassmann, De´ak and Sz´antai (2002) provide a short survey of competing methods and argue that there is no single superior method, but rather make recommendations for computation based on the actual probability, the dimension and the correlation structure. ■ 

## **3.5 Marginal and conditional normal distributions** 

Let **X** ∼ N _n (_ _**µ**_ >) . For 1 ≤ _k_ ≤ _n_ , the m.g.f. of the marginal distribution of the _k_ -size subset of **X** , _Xi_ 1 _, . . . , Xik_ , is given by _M_ **X** _(_ **t** _)_ with the _n_ − _k_ elements _(_ 1 _, . . . , n)_ \ 

112 **The multivariate normal distribution** 

function F=mvncdf0(x,rho) if rho^2 < 0.5 % Use tetrachoric series S=0; if rho~=0 dS=1; k=0; while abs(dS)>1e-12 k=k+1; dS=1/prod(1:k-1)/(2*k-1)*(-1)^(k-1)*2^(-k+1)... *Hermite(2*k-2,x)*rho^(2*k-1); S=S+dS; end end F=0.5*normcdf(x) + 1/(sqrt(2*pi))*normpdf(x)*S; else % Use Vasicek (1998) series B=1/(2*pi)*sqrt(1-rho^2)*exp(-.5*(x^2/(1-rho^2))); A=-1/sqrt(2*pi)*abs(x)*normcdf(-abs(x)/sqrt(1-rho^2))+B; Q=A; k=0; while abs(A/Q)>1e-12 k=k+1; B=(2*k-1)^2/(2*k*(2*k+1))*(1-rho^2)*B; A=-(2*k-1)/(2*k*(2*k+1))*x^2*A+B; Q=Q+A; end if rho>0, F=min(normcdf(x),.5)-Q; else, F=max(normcdf(x)-.5,0)+Q; end end function H=Hermite(k,x) H=0; for i=1:floor(k/2)+1 H=H+prod(1:k)/prod(1:i-1)/prod(1:k-2*(i-1))... *(-1)^(i-1)*2^(-i+1)*x^(k-2*i+2); end function I=int(xvec,y,rho) F=zeros(size(xvec)); mu=[0 0]’; si=[1 rho;rho 1]; for loop=1:length(xvec) x=xvec(loop); I(loop)=mvnpdf([x y]’,mu,si); end 

**Program Listing 3.4** Continued from Listing 3.3 

_(i_ 1 _, . . . , ik)_ of **t** set to zero. From the form of M **X** _(_ **t** _)_ , namely exp[�] **t**[′] _**µ**_ +[1] 2 **[t]**[′] _[�]_ **[t]**[�][,][it] is apparent that the resulting m.g.f. is that of a _k_ -dimensional (multivariate) normal random variable with the appropriate elements of _**µ**_ and the appropriate rows and columns of _**�**_ deleted. For instance, if _n_ = 3 and **X** = _(X_ 1 _, X_ 2 _, X_ 3 _)_[′] , then 

**==> picture [308 x 38] intentionally omitted <==**

**3.5 Marginal and conditional normal distributions** 113 

and, for the three univariate marginals, M _Xj(t)_ = exp � _µj t_ + _σj_[2] _[t]_[2] _[/]_[2] �, _j_ = 1 _,_ 2 _,_ 3. Similarly, 

**==> picture [297 x 52] intentionally omitted <==**

with similar expressions for M _(X_ 1 _,X_ 2 _)_ and M _(X_ 1 _,X_ 3 _)_ . 

Now suppose that **Y** = _(Y_ 1 _, . . . , Yn)_[′] ∼ N _(_ _**µ** , �)_ is partitioned into two subvec′ ′ ′ tors **Y** = � **Y**[′] _(_ 1 _)[,]_ **[ Y]**[′] _(_ 2 _)_ � , where **Y** _(_ 1 _)_ = � _Y_ 1 _, . . . , Yp_ � and **Y** _(_ 2 _)_ = � _Yp_ +1 _, . . . , Yn_ � with _**µ**_ and _�_ partitioned accordingly such that E � **Y** _(i)_ � = _**µ** (i)_ , V � **Y** _(i)_ � = _�ii_ , _i_ = 1 _,_ 2, and ′ Cov � **Y** _(_ 1 _),_ **Y** _(_ 2 _)_ � = _�_ 12, i.e., _**µ**_ = � _**µ**_[′] _(_ 1 _)[,]_ _**[ µ]**_[′] _(_ 2 _)_ � and 

**==> picture [152 x 37] intentionally omitted <==**

One of the most useful properties of the multivariate normal is that zero correlation implies independence, i.e., **Y** _(_ 1 _)_ and **Y** _(_ 2 _)_ are independent iff _�_ 12 = **0** . Recall that the covariance of two independent r.v.s is always zero, but the opposite need not be true. In the normal case, however, the form of the m.g.f. shows that it factors iff _�_ 12 = **0** , ′ i.e., with **t** = � **t**[′] _(_ 1 _)[,]_ **[ t]**[′] _(_ 2 _)_ � , 

**==> picture [277 x 95] intentionally omitted <==**

If _�_ 12 ̸= **0** , then such a factorization is clearly not possible. In (I.5.20) we show that, if _X_ 1 and _X_ 2 are independent random variables, then for functions _g_ 1 and _g_ 2, 

**==> picture [277 x 13] intentionally omitted <==**

The converse of this can also be shown (see, e.g., Gut, 2005, p. 70, and the references therein). In particular, r.v.s _X_ 1 and _X_ 2 are independent iff (3.21) holds for all bounded, continuous functions _g_ 1 _, g_ 2. In particular, if the m.g.f. of _X_ 1 and _X_ 2 factors into their respective m.g.f.s, then _X_ 1 and _X_ 2 are independent. Thus, 

**==> picture [212 x 14] intentionally omitted <==**

114 **The multivariate normal distribution** 

The conditional distribution of **Y** _(_ 1 _)_ given **Y** _(_ 2 _)_ is considered next. If _�_ 22 _>_ 0 (which is true if _�>_ 0), then 

**==> picture [352 x 19] intentionally omitted <==**

To verify this, define the _p_ × 1 vector **X** = **Y** _(_ 1 _)_ − _**µ** (_ 1 _)_ − _�_ 12 _�_ 22[−][1] � **Y** _(_ 2 _)_ − _**µ** (_ 2 _)_ � and note that, as a linear combination of the elements of **Y** , r.v. **X** is also normally distributed with mean zero and variance V _(_ **X** _)_ = E � **XX**[′][�] given by 

**==> picture [257 x 83] intentionally omitted <==**

Similarly, � **X**[′] _,_ **Y**[′] _(_ 2 _)_ �′ is also multivariate normal with covariance term 

**==> picture [359 x 38] intentionally omitted <==**

i.e., **X** and **Y** _(_ 2 _)_ are independent and 

**==> picture [284 x 25] intentionally omitted <==**

As 

**==> picture [172 x 14] intentionally omitted <==**

**Y** _(_ 2 _)_ = **y** _(_ 2 _)_ , (i.e., conditional on **Y** _(_ 2 _)_ = **y** _(_ 2 _)_ ), **Y** _(_ 1 _)_ is normally distributed with mean E [ **X** ] + _**µ** (_ 1 _)_ + _�_ 12 _�_ 22[−][1] � **y** _(_ 2 _)_ − _**µ** (_ 2 _)_ � and variance V _(_ **X** _)_ = _�_ 11 − _�_ 12 _�_ 22[−][1] _[�]_[21][,] which is precisely (3.22). 

The reader should verify that (3.22) indeed reduces to (3.13) in the bivariate normal case. 

A special case of great importance is with _p_ = 1 and, in what has become a standard notation, _Y_ = _Y(_ 1 _)_ and **X** = **Y** _(_ 2 _)_ so that 

**==> picture [182 x 14] intentionally omitted <==**

where _µY_ := E [ _Y_ ], _**µ**_ **X** := E [ **X** ], **b** = _�_ 12 _�_ 22[−][1][,] and _σ_[2] := V _(Y)_ = _�_ 11 − _�_ 12 _�_ 22[−][1] _[�]_[21][.][The][conditional][mean] _[µ][Y]_[+] **[ b]** _[ (]_ **[x]**[ −] _**[µ]**_ **[X]** _[)]_[is][referred][to][as][the] _[regression] function_ of _Y_ on **X** , with **b** the _regression coefficient_ . Notice that the regression 

**3.5 Marginal and conditional normal distributions** 115 

function is linear in **x** and that _σ_[2] does not depend on **x** . This latter property is referred to as _homoscedasticity_ . 

⊖ _**Example 3.9**_ Let 

**==> picture [280 x 38] intentionally omitted <==**

Because det _(_ _**�** )_ = 2 ̸= 0, **Y** has a three-dimensional p.d.f. and is not degenerate. 

1. The six marginal distributions are given by 

**==> picture [307 x 57] intentionally omitted <==**

and 

**==> picture [147 x 25] intentionally omitted <==**

2. To derive the distribution of _Y_ 2 | _(Y_ 1 _, Y_ 3 _)_ , rewrite the density as 

**==> picture [186 x 38] intentionally omitted <==**

where _µ(_ 1 _)_ and _�_ 11 are scalars, with 

**==> picture [247 x 50] intentionally omitted <==**

Then, from (3.22), 

**==> picture [293 x 20] intentionally omitted <==**

i.e., substituting and simplifying, 

**==> picture [275 x 62] intentionally omitted <==**

116 **The multivariate normal distribution** 

and 

**==> picture [360 x 178] intentionally omitted <==**

**==> picture [154 x 35] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

## **3.6 Partial correlation** 

Let **Y** ∼ N _n (_ _**µ**_ . As usual, the covariance between two of the univariate random variables in **Y** , say _Yi_ and _Yj_ , is determined from the _(i, j)_ th entry of . In this section, we consider the covariance (actually the correlation) of _Yi_ and _Yj when conditioning on a set of other variables in_ **Y** . This structure has various uses in statistical analysis involving multivariate normal r.v.s, one of which is the study of autoregressive models in time series analysis, which we will look at in detail in a later chapter. −1 Denote the _(i, j)_ th element of **C** = 11[−] 12 22 21[by] _[σ] ij_ | _(p_ +1 _,...,n)_[.][Motivated] by the conditional variance in (3.22), the _partial correlation of Yi and Yj , given_ **Y** _(_ 2 _)_ is defined by 

**==> picture [279 x 164] intentionally omitted <==**

⊖ _**Example 3.10**_ (Example 3.9 cont.) To compute _ρ_ 13|2, first write 

where 

**3.6 Partial correlation** 117 

and 

**==> picture [333 x 93] intentionally omitted <==**

so that 

and 

**==> picture [114 x 27] intentionally omitted <==**

In general terms, 

**==> picture [226 x 76] intentionally omitted <==**

and 

**==> picture [321 x 89] intentionally omitted <==**

or 

**==> picture [347 x 83] intentionally omitted <==**

Using the previous numbers, _ρ_ 13 = 1 _/_ √2, _ρ_ 12 = 1 _/_ √6 and _ρ_ 23 = 0, so that (3.24) gives 

as before. 

**==> picture [309 x 63] intentionally omitted <==**

118 **The multivariate normal distribution** 

⊚ _**Example 3.11**_ Let **Y** = _(Y_ 1 _, . . . Y_ 4 _)_[′] ∼ N _(_ **0** _, �)_ with 

**==> picture [148 x 50] intentionally omitted <==**

for a value of _a_ such that | _a_ | _<_ 1, so that 

**==> picture [252 x 50] intentionally omitted <==**

Then, with the appropriate partitions for _**µ**_ and _�_ , 

**==> picture [128 x 14] intentionally omitted <==**

where 

**==> picture [351 x 260] intentionally omitted <==**

and 

It follows that 

**==> picture [344 x 33] intentionally omitted <==**

**3.7 Joint distribution of** _**X**_ **and** _**S**_ **[2] for i.i.d. normal samples** 119 

and 

**==> picture [158 x 27] intentionally omitted <==**

which are results we will make use of when studying the partial autocorrelation function for time series analysis. ■ 

## **3.7 Joint distribution of** _**X**_ **and** _**S**_ **[2] for i.i.d. normal samples** 

An interesting and very useful property of the normal distribution already alluded to at the end of Section I.8.2.5 is the independence of the sample mean and variance for _n_ an i.i.d. sample. That is, the _statistics_ (functions of the data) _Xn_ = _X_ = _n_[−][1] _i_ =1 _[X][i] n_ 2 and _Sn_[2] _[(X)]_[ =] _[ S]_[2][=] _[ (n]_[ −][1] _[)]_[−][1] _i_ =1 _[X][i]_[−] _X_ are independent, i.e., 

**==> picture [168 x 15] intentionally omitted <==**

> This is most easily demonstrated by showing the stronger result that _ _ _~(_) _X_ ⊥ _Xi_ − _X_ for all _i_ or, as _X_ and _Xi_ − _X_ are both _jointly_ normally distributed, Cov _X, Xi_ − _X_ = 0. In particular, with V _X_ = _σ_[2] _/n_ following as a special case of (I.6.4) or (3.5) and using (3.6), 

**==> picture [330 x 32] intentionally omitted <==**

as Cov ( _Xj , Xi_ ) = 0 for _i_ ̸= _j_ and _ σ_[2] for _i_ = _j_ . Because _S_[2] can be expressed in terms of a function strictly of the _Xi_ − _X_ , it follows that _X_ ⊥ _S_[2] . 

Interestingly enough, the converse also holds: if _X_ 1 _, . . . , Xn_ are i.i.d., _n_ ≥ 2, and _X_ ⊥ _S_[2] , then the _Xi_ are normally distributed. For proof, see Bryc (1995, Section 7.4) and the references therein. It can also be shown that, for _n_ ≥ 3, if _X_ ∼ N _(µ, σ_[2] _/n)_ and _(n_ − 1 _)S_[2] _/σ_[2] ∼ _χn_[2] −1[,][then] _[X][i]_ i _._ ∼i _._ d _._ N _µ, σ_ -[2] ; see Abadir and Magnus (2003). It is important to realize that the , _Xi_ − _X_ are not independent; for _i_ ̸= _j_ , 

**==> picture [316 x 24] intentionally omitted <==**

That this covariance is negative is intuitive: as the _Xi_ − _X_ are deviations from their mean, a positive _Xi_ − _X_ implies the existence of at least one negative _Xj_ − _X_ . As _n_ grows, the covariance weakens. 

120 **The multivariate normal distribution** 

_**Remark**_ **:** Notice that Cov � _X, Xi_ − _X_ � = 0 holds even without the normality assumption, but to conclude independence of _X_ and _S_[2] does require normality. It turns out, however, that the i.i.d. assumption can be relaxed, albeit in a very restricted way: if the **X** _i_ are equicorrelated normal, then _X_ ⊥ _S_[2] still holds, i.e., when **X** ∼ N _n (µ_ **1** _, �)_ for 

**==> picture [306 x 56] intentionally omitted <==**

where **J** _n_ is the _n_ × _n_ matrix of ones, _σ_[2] _>_ 0, and correlation _ρ_ is such that _�_ ≥ 0. Example I.6.1 discussed when such a model might be realistic, and Problem 1.8 shows that −1 _/ (n_ − 1 _) < ρ <_ 1 is necessary in order for _�>_ 0. To show independence, first note that 

**==> picture [328 x 31] intentionally omitted <==**

and 

**==> picture [262 x 31] intentionally omitted <==**

giving Cov � _X, Xi_ − _X_ � = Cov � _X, Xi_ � − V � _X_ � = 0. This result can be extended to the context of the linear regression model; see Knautz and Trenkler (1993), Bhatti (1995), and the references therein. ■ 

With independence established, the joint density of _X_ and _S_[2] can be factored. Clearly, 

**==> picture [218 x 14] intentionally omitted <==**

in the i.i.d. case and, from (3.27) in the equicorrelated case, _X_ ∼ N[�] _µ,_ V[�] _X_[��] . The density _fS_ 2 in the i.i.d. case is derived next; _fS_ 2 in the equicorrelated or more general cases is considerably more complicated and is dealt with in a future chapter dedicated to the distribution of (ratios of) quadratic forms. 

**==> picture [336 x 61] intentionally omitted <==**

**3.7 Joint distribution of** _**X**_ **and** _**S**_ **[2] for i.i.d. normal samples** 121 

so that 

**==> picture [263 x 124] intentionally omitted <==**

We have _A_ ∼ _χn_[2][and] _[ C]_[∼] _[χ]_ 1[2][and note that] _[ B]_[⊥] _[C]_[ because] � _Xi_ − _X_ � ⊥ _X_ . Therefore, 

**==> picture [262 x 28] intentionally omitted <==**

implying that M _B(t)_ = _(_ 1 − 2 _t)_[−] _[(n]_[−][1] _[)/]_[2] and, hence, _B_ ∼ _χn_[2] −1[.][In][terms][of] _[S]_[2][,] _[B]_[=] _(n_ − 1 _) S_[2] _/σ_[2] , i.e., _S_[2] ∼ _σ_[2] _χn_[2] −1 _[/ (n]_[ −][1] _[)]_[,][a][scaled][chi-square][random][variable,][or] 

**==> picture [228 x 36] intentionally omitted <==**

Let _Z_ =[�] _X_ − _µ_[�] _/_[�] _σ/_[√] _n_[�] ∼ N _(_ 0 _,_ 1 _)_ . From the above results and Example 2.15, the random variable 

**==> picture [353 x 49] intentionally omitted <==**

i.e., _T_ follows a Student’s _t_ distribution with _n_ − 1 degrees of freedom. Observe that its distribution does not depend on _σ_ . 

The density of _S_ = √ _S_[2] could be derived by transformation, from which we could, among other things, investigate the extent to which _S_ is biased for _σ_ (meaning that E[ _S_ ] ̸= _σ_ ). That it is not unbiased follows because the square root is not a linear function. We know from (I.4.36) that the expected value of _S_ can be obtained directly without having to transform. This gives 

**==> picture [338 x 31] intentionally omitted <==**

122 **The multivariate normal distribution** 

where _U_ = _(n_ − 1 _)S_[2] _/σ_[2] ∼ _χn_[2] −1[.][From][Example][I.7.5,] 

**==> picture [266 x 29] intentionally omitted <==**

so that an unbiased estimate of _σ_ would be given by √ _S_[2] _/K_ . Plotting _K_ reveals that _S_ is downward biased for _σ_ , i.e., _K <_ 1 for _n_ ≥ 2. In fact, the direction of the bias could have been determined without calculation using Jensen’s inequality (Section I.4.4.3) and the fact that _x_[1] _[/]_[2] is a concave function. 

## **3.8 Matrix algebra** 

Many who have never had the occasion to discover more about mathematics confuse it with arithmetic and consider it a dry and arid science. In reality, however, it is a science which demands the greatest imagination. 

(Sonia Kovalevsky) 

Some tools from matrix algebra are repeated here, although it is certainly not intended for a first exposure to the subject. We assume that the reader is familiar with vector and matrix notation, transposition, symmetric matrices, matrix addition and multiplication, diagonal matrices, computation of determinant and matrix inverses, rank, span, and solutions of systems of linear equations. See the books mentioned in Section I.A.0 for an introduction. 

If **A** is an _n_ × _n_ symmetric real matrix, then **A** is said to be _positive definite_ , denoted **A** _>_ 0, if **x**[′] **Ax** _>_ 0 for all **x** ∈ R _[n]_ \ **0** . If **x**[′] **Ax** ≥ 0 for all **x** ∈ R _[n]_ , then **A** is said to be _positive semi-definite_ , denoted **A** ≥ 0. 

If **A** is a square matrix, then its trace, tr _(_ **A** _)_ , is the sum of its diagonal elements. A useful fact is that, for **B** an _n_ × _m_ matrix **C** an _m_ × _n_ matrix, 

**==> picture [216 x 10] intentionally omitted <==**

Now let **B** and **C** be _n_ × _n_ matrices. The determinant of the product is 

**==> picture [257 x 10] intentionally omitted <==**

Let **A** _>_ 0 be a real, symmetric _n_ × _n_ matrix. The _principal minors_ of order _k_ , 1 ≤ _k_ ≤ _n_ , are determinants of all the _k_ × _k_ matrices obtained by deleting the same _n_ − _k_ rows and columns of **A** _>_ 0, and the _leading principal minor_ of order _k_ , 1 ≤ _k_ ≤ _n_ , is the principal minor obtained by deleting the first _k_ rows and columns of **A** _>_ 0. A useful result is that, if **A** _>_ 0, i.e., **A** is positive definite, then all the leading principal minors are positive (see Graybill, 1983, p. 397). (In fact, more generally, if **A** _>_ 0, then all principal minors are positive.) 

For matrix **A** ∈ R _[n]_[×] _[n]_ , there are at most _n_ distinct roots of the _characteristic equation_ | _λ_ **I** _n_ − **A** | = 0, and these values are referred to as the _eigenvalues_ of **A** , the set of which 

**3.8 Matrix algebra** 123 

is denoted by Eig _(_ **A** _)_ . If two or more roots coincide, then we say that the eigenvalues have multiplicities. Each matrix **A** ∈ R _[n]_[×] _[n]_ has exactly _n_ eigenvalues, counting multiplicities. For example, the identity matrix **I** _n_ has one unique eigenvalue (unity), but has _n_ eigenvalues, counting multiplicities. Denote the _n_ eigenvalues, counting multiplicities, of matrix **A** as _λ_ 1 _, . . . , λn_ . Vector **x** is a (column) _eigenvector_ of eigenvalue _λ_ if it satisfies **Ax** = _λ_ **x** . Eigenvectors are usually normalized to have norm one, i.e., **x**[′] **x** = 1. Of great importance is the fact that eigenvalues of a symmetric matrix are real. If, in addition, **A** _>_ 0, then all its eigenvalues are positive. This follows because **Ax** = _λ_ **x** ⇒ **x**[′] **Ax** = _λ_ **x**[′] **x** and both **x**[′] **Ax** and **x**[′] **x** are positive. 

The square matrix **U** with columns **u** 1 _, . . . ,_ **u** _n_ is _orthogonal_ if **U**[′] **U** = **I** . It is straightforward to check[2] that **UU**[′] = **I** and **U**[′] = **U**[−][1] . 

As a special case of _Schur’s decomposition theorem_ , if **A** is an _n_ × _n_ symmetric matrix, then there exist an orthogonal matrix **U** and a diagonal matrix **D** = diag _(λ_ 1 _, . . . , λn)_ such that **A** = **UDU**[′] . We refer to this as the _spectral decomposition_ . It implies that **AU** = **UD** or **Au** _i_ = _λi_ **u** _i_ , _i_ = 1 _, . . . , n_ , i.e., **u** _i_ is an eigenvector of **A** corresponding to eigenvalue _λi_ . The theorem is easy to verify if the _n_ eigenvalues have no multiplicities, i.e., they are mutually distinct. Let _λi_ be an eigenvalue of **A** associated with normed eigenvector **u** _i_ , so **Au** _i_ = _λi_ **u** _i_ . Then, for _i_ ̸= _j_ , as **u**[′] _i_ **[Au]** _[j]_[is][a scalar] and **A** is symmetric, **u**[′] _i_ **[Au]** _[j]_[=] **[ u]**[′] _j_ **[Au]** _[i]_[,][but] **[u]**[′] _i_ **[Au]** _[j]_[=] _[ λ][j]_ **[u]**[′] _i_ **[u]** _[j]_[and] **[u]**[′] _j_ **[Au]** _[i]_[=] _[ λ][i]_ **[u]**[′] _j_ **[u]** _[i]_[,][i.e.,] _λi_ **u**[′] _i_ **[u]** _[j]_[=] _[ λ][j]_ **[u]**[′] _i_ **[u]** _[j]_[. Thus] **[ u]**[′] _i_ **[u]** _[j]_[=][ 0 because] _[ λ][i]_[̸=] _[ λ][j]_[, i.e., the eigenvectors are orthogonal] to one another and **U** = _(_ **u** 1 **u** 2 _. . ._ **u** _n)_ is an orthogonal matrix. 

Let the _n_ × _n_ matrix **A** have spectral decomposition **UDU**[′] (where **D** = diag _(λ_ 1 _, . . . , λn)_ and _λi_ are the eigenvalues of **A** ). Then, from (3.33), 

**==> picture [211 x 29] intentionally omitted <==**

Similarly, from (3.34), 

**==> picture [235 x 29] intentionally omitted <==**

recalling that the determinant of a diagonal matrix is the product of the diagonal elements. Thus, if **A** is not full rank, i.e., is _singular_ , then | **A** | = 0, implying that at least one eigenvalue is zero. 

> 2 If the **u** _i_ are orthonormal, then it is obvious that **U** = _(_ **u** 1 **u** 2 · · · **u** _n)_ satisfies **U** ′ **U** = **I** , but not immediately clear that **UU**[′] = **I** . We offer two simple proofs of this. First proof: **U**[′] **U** = **I** ⇒ det _(_ **U**[′] _)_ det _(_ **U** _)_ = det _(_ **U**[′] **U** _)_ = det _(_ **I** _)_ = 1 ⇒ det _(_ **U** _)_ ̸= 0 ⇒∃ **U**[−][1] . Then 

**==> picture [154 x 11] intentionally omitted <==**

and in particular, **UU**[′] = **I** . 

Second proof: This uses some basic matrix tools which will arise when studying the linear model. Begin by premultiplying **U**[′] **U** = **I** by **U** and postmultiplying by **U**[′] to get **UU**[′] **UU**[′] = **UU**[′] , which shows that **UU**[′] is idempotent. Next, **UU**[′] is clearly symmetric (recall that _(_ **AB** _)_[′] = **B**[′] **A**[′] ). Lastly, the well-known fact that, in general, rank _(_ **A** _)_ = rank[�] **AA**[′][�] and that **U** is obviously full rank implies that rank[�] **UU**[′][�] = _n_ . Thus, **UU**[′] is a full rank projection matrix, which means it is the identity matrix. (The latter follows because **I** _n_ − **UU**[′] must be a rank zero projection matrix yielding the orthogonal complement.) 

124 **The multivariate normal distribution** 

For _n_ × _n_ matrix **A** ≥ 0 with spectral decomposition **A** = **UDU**[′] , the _Cholesky decomposition_ of **A** , denoted **A**[1] _[/]_[2] , is a matrix such that **A** = **A**[1] _[/]_[2] **A**[1] _[/]_[2] . It can be computed as **A**[1] _[/]_[2] = **UD**[1] _[/]_[2] **U**[′] , where **D** _[r]_ := diag _λ[r]_ 1 _[, . . . , λ] n[r]_ for _r_ ∈ R _>_ 0, and for _r_ = 1 _/_ 2, _λ_[1] _i[/]_[2] is the nonnegative square root of _λi_ . Indeed, 

**==> picture [236 x 10] intentionally omitted <==**

Notice that, if **A** _>_ 0, then **A**[1] _[/]_[2] _>_ 0. 

If **A** _>_ 0, then min _(λi) >_ 0 and _r_ can be any real number. In particular, for _r_ = −1, **A**[−][1] = **UD**[−][1] **U**[′] . The notation **A**[−][1] _[/]_[2] refers to the inverse of **A**[1] _[/]_[2] . 

The _rank_ of _m_ × _n_ matrix **A** is the number of linearly independent columns, which is equivalent to the number of linearly independent rows. Clearly, rank _(_ **A** _)_ ≤ min _(m, n)_ ; if rank _(_ **A** _)_ = min _(m, n)_ , then **A** is said to be _full rank_ . It can be shown that 

**==> picture [202 x 19] intentionally omitted <==**

and, for conformable matrices **A** , **B** and **C** , if **B** and **C** are full rank, then rank _(_ **A** _)_ = rank _(_ **BAC** _)_ . 

Let _r_ be the number of nonzero eigenvalues of **A** , counting multiplicities. Then _r_ ≤ rank _(_ **A** _)_ , with equality holding when **A** is symmetric. 

If **A** is an _m_ × _n_ matrix and **B** is an _n_ × _m_ matrix, _n_ ≥ _m_ , then the nonzero eigenvalues of **AB** and **BA** are the same, and **BA** will have at least _n_ − _m_ zeros (see Abadir and Magnus, 2005, p. 167, for proof). For _n_ × _n_ symmetric matrices **A** and **B** , all Eig _(_ **AB** _)_ are real if either **A** or **B** is positive semi-definite. To see this, let **A** ≥ 0 so that it admits a Cholesky decomposition **A**[1] _[/]_[2] . Then Eig _(_ **AB** _)_ = Eig _(_ **A**[1] _[/]_[2] **BA**[1] _[/]_[2] ), but the latter matrix is symmetric, so its eigenvalues are real. See Graybill (1983, Thm. 12.2.11) for another proof. 

## **3.9 Problems** 

Take a chance! All life is a chance. The man who goes the furthest is generally the one who is willing to do and dare. The ‘sure thing’ boat never gets far from shore. (Dale Carnegie) 

Courage is the of human qualities because it is the quality that guarantees all the others. (Sir Winston Churchill) 

- **3.1.** Let _X_ and _Y_ be bivariate normally distributed and define _D_ = _X_ − _Y_ , _S_ = _X_ + _Y_ . Compute Cov _(D, S)_ and derive the condition for which _D_ and _S_ are independent. 

- **3.2.** Let _X_ ∼ N () _µ, σ_[2] , i.e., a normal r.v. with location _µ_ and scale _σ_ and let _Y_ ∼ N _(µ,_ 1 _)_ , i.e., location _µ_ , scale one. We know that E [ _X_ ] = _µ_ . Also, E [ _σY_ ] = _σ_ E [ _Y_ ] = _σµ_ . But _σY_ is just a rescaling of _Y_ , so that the mean should be the same as that of _Y_ , namely _µ_ . Which is correct? Is there a conflict here? 

**3.9 Problems** 125 

- **3.3.** Compute Pr _(X_ 1 _> X_ 2 _)_ , where 

**==> picture [202 x 25] intentionally omitted <==**

- **3.4.** ⋆⋆ Let **X** ∼ N _(_ _**µ** , �)_ , where _**µ**_ = _(µ_ 1 _, . . . , µn)_[′] and _�>_ 0. Derive the distribution of **X** conditional on _X_ = _m_ . Simplify for _Xi_ i _._ ∼i _._ d _._ N _(µ,_ 1 _)_ . Hint: Use (3.22). 

- **3.5.** ⋆⋆ Let _Ut_ i _._ ∼i _._ d _._ N �0 _, σ_[2][�] . Let { _Xt_ } be a sequence of random variables such that, at time _t_ , _Xt_ is observed, where _t_ is an integer referring to a constant increment of time, e.g., seconds, days, years. Sequence { _Xt_ } is referred to as a _time series_ . Assume there exist constants _c_ ∈ R and _a_ ∈ _(_ −1 _,_ 1 _)_ such that, for all _t_ ∈ Z, 

      - _Xt_ = _c_ + _aXt_ −1 + _Ut ._ (3.35) 

   - **(a)** Conditional on the time _t_ − 1, i.e., that _Xt_ −1 = _xt_ −1, what is the distribution of _Xt_ ? 

   - **(b)** (Independent of the previous question.) Assume that _Xt_ has an _unconditional_ expectation, i.e., that E [ _Xt_ ] = _µ_ for all _t_ with | _µ_ | _<_ ∞. Compute _µ_ . Similarly, assume _v_ = V _(Xt )_ for all _t_ . Compute _v_ . 

   - **(c)** Substitute _Xt_ −1 = _c_ + _aXt_ −2 + _Ut_ −1 into (3.35) and simplify. Continue with _Xt_ −2, _Xt_ −3, etc. Use your result to compute the unconditional mean and variance. 

   - **(d)** Now set _c_ = 0 in (3.35). Also let { _Yt_ } be another time series, given by _Yt_ = _bYt_ −1 + _Ut_ . (Notice that _Xt_ and _Yt_ both involve _Ut_ .) Using your results in part ( **c** ), compute E [ _Xt Yt_ ] and specify when it exists. 

- **3.6.** Show that, if **Y** ∼ N _(_ _**µ** , �)_ , then **X** := **a** + **BY** ∼ N _(_ _**ν** , �)_ , where _**ν**_ = **a** + **B** _**µ**_ and _**�**_ = **B** _�_ **B**[′] . 

- **3.7.** Let **Y** ∼ N _(_ _**µ** , �)_ with _�_ positive semi-definite and det _(_ _**�** )_ = 0. Construct a nonzero location–scale transform of **Y** which is identically zero. 

- **3.8.** ⋆ Calculate the eigenvalues of the equicorrelated matrix (3.26) to show that it is positive definite when 

**==> picture [76 x 23] intentionally omitted <==**

- **3.9.** ⋆ Let _X, Y_ have a joint bivariate normal distribution 

**==> picture [301 x 25] intentionally omitted <==**

126 **The multivariate normal distribution** 

From the general p.d.f. expression for the multivariate normal distribution, 

**==> picture [251 x 26] intentionally omitted <==**

˜ ˜ with _x_ = _(x_ − _µ_ 1 _) /σ_ 1 and _y_ = _(y_ − _µ_ 2 _) /σ_ 2, _fX,Y (x, y)_ is given by 

**==> picture [222 x 106] intentionally omitted <==**

as in (3.12). 

- **(a)** Let _U_ = _(X_ − _µ_ 1 _) /σ_ 1 and _V_ = _(X_ − _µ_ 2 _) /σ_ 2. Show that 

**==> picture [237 x 32] intentionally omitted <==**

- **(b)** ⋆⋆ Show that the m.g.f. of _(U, V )_ is 

**==> picture [166 x 26] intentionally omitted <==**

and that 

**==> picture [306 x 26] intentionally omitted <==**

- **(c)** Show that _ρ_ = Corr _(X, Y)_ . Hint: One way uses (3.36) and a result from (1.20), namely 

**==> picture [131 x 28] intentionally omitted <==**

The calculations are trivial but tedious; the use of a symbolic mathematics software package is recommended, and gives the answer almost immediately. 

- **(d)** Show that _X_ and _Z_ = _Y_ − _ρσ_ 2 _X/σ_ 1 are independent. 

## **PART II** 

## ASYMPTOTICS AND OTHER APPROXIMATIONS 

**==> picture [15 x 19] intentionally omitted <==**

**----- Start of picture text -----**<br>
4<br>**----- End of picture text -----**<br>


## **Convergence concepts** 

If you need to use asymptotic arguments, do not forget to let the number of observations tend to infinity. (Lucien Le Cam, 1990) 

Many readers will have taken an introductory course in statistics, and encountered some ‘rules of thumb’, such as when the normal distribution can be used to approximate calculations involving the random variable _X_ ∼ Bin _(n, p)_ . The basic idea was that, as _n_ grows, (and for _p_ not too far from 0.5), the c.d.f. of _X_ can be approximated by that of a normal distribution with the same mean and variance as _X_ . This is a special case of one of many so-called central limit theorems, which are fundamental results of great theoretical importance in probability theory. In addition to helping mathematically explain why the variation in so many natural phenomena follows the ‘bell curve’, these results have great practical value in statistical inference. 

The above example is just one notion of convergence which involved the sum of appropriately standardized (in this case, i.i.d. Bernoulli) r.v.s. Another type of convergence which the reader has seen is that, in the limit as the degrees of freedom parameter increases, the distribution of a Student’s _t_ random variable ‘approaches’ that of a normal. Yet another type of convergence we have already encountered (in Section 1.1.3) is that convergence of m.g.f.s implies convergence in distribution. These concepts will be detailed in this chapter. 

Before discussing the central limit theorem and convergence of r.v.s and m.g.f.s, we examine some basic inequalities involving r.v.s, and some rudimentary notions involving convergence of sequences of sets. Our goal with the chapter as a whole is to emphasize and provide intuition for the basic concepts which are adequate for following the presentation in application-driven textbooks and research papers such as in applied statistics and econometrics. It is also to help prepare for a more advanced course in probability, in which these topics are of supreme importance, discussed in far greater detail, and with much more mathematical depth. 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

130 **Convergence concepts** 

## **4.1 Inequalities for random variables** 

Typically, in order for a particular inequality to hold, it is necessary that certain (absolute) moments of the r.v.s are finite. As such, it is convenient (and standard) to let 

**==> picture [245 x 10] intentionally omitted <==**

We have already encountered some inequalities for r.v.s in earlier chapters. One was Jensen’s inequality (I.4.53), which states that, for any r.v. _X_ ∈ _L_ 1, i.e., with finite mean, 

**==> picture [180 x 26] intentionally omitted <==**

recalling that a function _f_ is concave on [ _a, b_ ] if, 

**==> picture [353 x 10] intentionally omitted <==**

In particular, a differentiable function _f_ is concave on an interval if its derivative _f_[′] is decreasing on that interval; a twice-differential function _f_ is concave on an interval if _f_[′′] ≤ 0 on that interval. 

Another was the Cauchy–Schwarz inequality (I.5.22), which states that, for any two r.v.s _U, V_ ∈ _L_ 2 (i.e., with finite variance), 

**==> picture [245 x 16] intentionally omitted <==**

A basic, but useful, inequality involving expectation is the following. Let _U, V_ ∈ _Lr_ for _r >_ 0. Then 

**==> picture [305 x 13] intentionally omitted <==**

_Proof_ : For _a, b_ ∈ R, and using the triangle inequality (I.A.6), 

**==> picture [298 x 33] intentionally omitted <==**

Because this holds for any _a, b_ ∈ R, it also holds for all possible realizations of r.v.s _U_ and _V_ , so replacing _a_ with _U_ , _b_ with _V_ , and taking expectations (which is inequality preserving; see Section I.4.4.2) yields (4.4). ■ 

The bound in (4.4) can be sharpened (i.e., reduced) to 

**==> picture [352 x 22] intentionally omitted <==**

See Gut (2005, p. 127) for proof. 

■ 

**4.1 Inequalities for random variables** 131 

The next three inequalities are most easily stated using the following useful bit of notation: 

**==> picture [293 x 16] intentionally omitted <==**

We will write ∥ _X_ ∥ _k_ as E[| _X_ | _[k]_ ][1] _[/k]_ without the extra parentheses. 

_H¨older’s inequality_ (after Otto H¨older, 1859–1937), generalizes the Cauchy– Schwarz inequality (4.3) to 

**==> picture [299 x 13] intentionally omitted <==**

for r.v.s _U_ ∈ _Lp_ and _V_ ∈ _Lq_ . 

_Proof_ : Taking derivatives that the function ln _x_ is concave for _x_ ∈ _(_ 0 _,_ ∞ _)_ so that, for _a, b_ ∈ _(_ 0 _,_ ∞ _)_ and _λ_ ∈ [0 _,_ 1], (4.2) and the strict monotonicity of exp _(_ · _)_ imply 

**==> picture [234 x 12] intentionally omitted <==**

For _p, q >_ 1 and _p_[−][1] + _q_[−][1] = 1, let _a_ = | _U_ | _[p] /_ E �| _U_ | _p_ � and _b_ = | _V_ | _[q] /_ E �| _V_ | _q_ � so that (4.7) implies 

**==> picture [306 x 34] intentionally omitted <==**

The result then follows by taking expectations of (4.8), noting that the expected value of the l.h.s. is unity, and using the inequality-preserving nature of expectation.■ 

Using (4.6), it is easy to prove _Lyapunov’s inequality_ (after Aleksandr Lyapunov, 1857–1918) which states that 

**==> picture [245 x 10] intentionally omitted <==**

if _X_ ∈ _Ls_ . See Problem 4.2 for proof. 

For r.v.s _U, V_ ∈ _L_ 1, the _triangle inequality_ states that ∥ _U_ + _V_ ∥≤∥ _U_ ∥+ ∥ _V_ ∥, i.e., 

**==> picture [247 x 10] intentionally omitted <==**

_Proof_ : This follows from (I.A.6) and the properties of the expectation operator. ■ 

_Minkowski’s inequality_ (after Hermann Minkowski, 1864–1909) generalizes the triangle inequality to[1] 

**==> picture [267 x 11] intentionally omitted <==**

for r.v.s _U, V_ ∈ _Lp_ . 

> 1 Lyapunov’s inequality (4.9) can be applied to give ∥ _U_ + _V_ ∥≤∥ _U_ + _V_ ∥ _p_ for _p_ ≥ 1, so that Minkowski’s inequality is sometimes stated as ∥ _U_ + _V_ ∥≤∥ _U_ ∥ _p_ + ∥ _V_ ∥ _p_ , _p_ ≥ 1, though this is a weaker statement. 

132 **Convergence concepts** 

_Proof_ : As E [| _U_ | _[p]_ ] and E [| _V_ | _[p]_ ] are finite, (4.4) implies that E �| _U_ + _V_ | _p_ � _<_ ∞ and, thus, that ∥ _U_ + _V_ ∥ _p <_ ∞. Next, from the triangle inequality (4.10), 

**==> picture [269 x 33] intentionally omitted <==**

Then, with _q_ = _p/ (p_ − 1 _)_ so that _p_[−][1] + _q_[−][1] = 1, H¨older’s inequality (4.6) implies, substituting _(p_ − 1 _) q_ = _p_ and 1 _/q_ = 1 − 1 _/p_ , 

**==> picture [318 x 42] intentionally omitted <==**

**==> picture [289 x 16] intentionally omitted <==**

**==> picture [360 x 41] intentionally omitted <==**

(Markov and Chebyshev), are quite simple, yet very useful. 

_Markov’s inequality_ (after Andrey Markov, 1856–1922) states that if _X_ ∈ _Lr_ for some _r >_ 0, then, for all _a >_ 0, 

**==> picture [237 x 38] intentionally omitted <==**

The most common special case, also referred to as Markov’s inequality, is if _X_ ∈ _L_ 1 is nonnegative, then for all _a >_ 0, 

**==> picture [229 x 35] intentionally omitted <==**

_Proof_ : For (4.13), using the notation from (I.4.31) for discrete and continuous r.v.s, 

**==> picture [326 x 55] intentionally omitted <==**

The general case is no harder: As in Gut (2005, p. 119), let _g_ : R≥0 �→ R≥0 be a nondecreasing function such that E� _g(_ | _X_ | _)_ � _<_ ∞. Then 

**==> picture [322 x 13] intentionally omitted <==**

**4.1 Inequalities for random variables** 133 

The result follows by taking _g(x)_ = _x[r]_ , which, for _x_ ≥ 0 and _r >_ 0, the constraints on _g_ . ■ 

- ⊖ _**Example 4.1**_ By using (4.13), Problem 4.3 verifies _Chernoff’s inequality_ (after Herman Chernoff, b. 1923) for random variable _X_ and _c >_ 0, 

**==> picture [240 x 17] intentionally omitted <==**

From this, it is easy to show the _Chernoff bound_ 

**==> picture [276 x 25] intentionally omitted <==**

where _Xn_ := _n_[−][1][ �] _[n] i_ =1 _[X][i]_[,][M][is][the][moment][generating][function][of][each][of][the] _[X][i]_[,] and the _Xi_ are i.i.d. r.v.s. This bound is particularly useful in the tail of the distribution, i.e., _c_ ≫ E � _Xn_ �. See Problems 4.3–4.5 and 4.17. ■ 

_Chebyshev’s inequality_ (after Pafnuty Chebyshev, 1821–1894) states that, for _X_ ∈ _L_ 2 with mean _µ_ and variance _σ_[2] , for any _b >_ 0, 

**==> picture [237 x 37] intentionally omitted <==**

_Proof 1_ : Apply (4.13) to the nonnegative r.v. _(X_ − _µ)_[2] and _a_ = _b_[2] to get 

**==> picture [267 x 25] intentionally omitted <==**

_Proof 2_ : Let _E_ = {| _X_ − _µ_ | ≥ _b_ } and _I_ = I _(E)_ , so that E[ _I_ ] = Pr _(E)_ . Observe that _I_ ≤| _X_ − _µ_ |[2] _/b_[2] = _σ_[2] _/b_[2] (check both cases, that _E_ occurs, and _E_ does not occur), so taking expectations of both sides (and recalling that expectation preserves inequalities; see Section I.4.4.2) yields (4.16). ■ 

- ⊖ _**Example 4.2**_ Let _X_ ∈ _L_ 2 with V _(X)_ = 0. As V _(X)_ is finite, _µ_ = E[ _X_ ] exists, as was shown in Section I.4.4.2. It seems intuitive that V _(X)_ = 0 implies Pr _(X_ = _µ)_ = 1. To prove this, for _n_ ≥ 1, Chebyshev’s inequality (4.16) implies Pr �| _X_ − _µ_ | _> n_[−][1][�] = 0, and taking limits of both sides yields 

**==> picture [314 x 19] intentionally omitted <==**

where the exchange of lim and Pr is in (I.2.23). ■ 

- ⊖ _**Example 4.3**_ Let _X_ ∈ _L_ 2 with E [ _X_ ] = _µ_ and V _(X)_ = _σ_[2] . For some _a >_ 0, as { _X_ − _µ > a_ } ⇒{| _X_ − _µ_ | _> a_ }, i.e., Pr _(X_ − _µ > a)_ ≤ Pr _(_ | _X_ − _µ_ | _> a)_ , Chebyshev’s 

134 **Convergence concepts** 

inequality (4.16) implies Pr _(X_ − _µ > a)_ ≤ Pr _(X_ − _µ_ ≥ _a)_ ≤ _σ_[2] _/a_[2] . However, this bound can be sharpened to 

**==> picture [310 x 37] intentionally omitted <==**

which is known as the _one-sided Chebyshev inequality_ , or _Cantelli’s inequality_ (Gut, 2005, p. 154). To see this, first let _µ_ = 0, so that E[ _X_ ] = 0, or 

**==> picture [332 x 25] intentionally omitted <==**

or, multiplying by −1, squaring, and applying (the squares of both sides of) the Cauchy–Schwarz inequality (4.3), 

**==> picture [258 x 15] intentionally omitted <==**

As E�I[2] _(_ −∞ _,a)[(X)]_ � = E�I _(_ −∞ _,a)(X)_ � = _FX(a)_ and, expanding and evaluating each term, E� _(a_ − _X)_[2][�] = _a_[2] + _σ_[2] , we get _a_[2] ≤ _(a_[2] + _σ_[2] _)FX(a)_ or 

**==> picture [227 x 25] intentionally omitted <==**

Now assume _µ_ ̸= 0. Observe that _X_ − _µ_ and _µ_ − _X_ have mean zero, so that both statements in (4.17) follow from (4.18). ■ 

_Chebyshev’s order inequality_ states that, for discrete r.v. _X_ and nondecreasing real functions _f_ and _g_ , 

**==> picture [262 x 26] intentionally omitted <==**

_Proof_ : Following Steele (2004, p. 76), let the support of _X_ be _x_ 1 _, . . . , xn_ with _x_ 1 ≤ _x_ 2 ≤· · · ≤ _xn_ and Pr _(X_ = _xi)_ = _pi_ , _i_ = 1 _, . . . , n_ , so that we need to show 

**==> picture [234 x 32] intentionally omitted <==**

Note that, as _f_ and _g_ are nondecreasing, 0 ≤{ _f (xk)_ − _f (xj )_ }{ _g(xk)_ − _g(xj )_ } for any 1 ≤ _j_ ≤ _n_ and 1 ≤ _k_ ≤ _n_ , or 

**==> picture [308 x 13] intentionally omitted <==**

**4.1 Inequalities for random variables** 135 

Being probabilities, 0 ≤ _pj_ , so multiplying by _pj pk_ and summing over both _j_ and _k_ yields, for the l.h.s. of inequality (4.20), 

**==> picture [351 x 86] intentionally omitted <==**

Doing the same for the r.h.s. gives 2[�] _[n] k_ =1 _[f (x][k][)g(x][k][)p][k]_[, from which (4.19) follows.] ■ 

ind In the following, we use the abbreviated notation _Xi_ ∼ _(_ 0 _, σi_[2] _[)]_[to][indicate][that][the] _Xi_ are independent r.v.s in _L_ 2, each with mean zero and variance _σi_[2] _[<]_[ ∞][.] 

ind For _Xi_ ∼ _(_ 0 _, σi_[2] _[)]_[and] _[n]_[ ∈][N][,][let] _[S][n]_[=][ �] _[n] i_ =1 _[X][i]_[,][so][that][E][[] _[S][n]_[]][ =][ 0,][V] _[(S][n][)]_[ =] � _ni_ =1 _[σ]_[ 2] _i_[.][Then][Chebyshev’s][inequality][(4.16)][implies][Pr][ �][|] _[S][n]_[| ≥] _[a]_[�][≤][V] _[(S][n][)/a]_[2][,][i.e.,] 

**==> picture [163 x 30] intentionally omitted <==**

However, it turns out that this bound applies to the larger set 

**==> picture [274 x 31] intentionally omitted <==**

instead of just[�] | _Sn_ | ≥ _a_[�] , which is the statement of _Kolmogorov’s inequality_ (after ind Andrey Kolmogorov, 1903–1987). Let _Xi_ ∼ _(_ 0 _, σi_[2] _[)]_[,] _[S][j]_[:][=][ �] _[j] i_ =1 _[X][i]_[and] _[A][a,n]_[as][in] (4.22). For any _a >_ 0 and _n_ ∈ N, 

**==> picture [233 x 44] intentionally omitted <==**

and, if there exists a _c_ such that Pr _(_ | _Xk_ | ≤ _c)_ = 1 for each _k_ , then 

**==> picture [242 x 40] intentionally omitted <==**

sometimes referred to as the ‘other’ Kolmogorov inequality (Gut, 2005, p. 123). 

136 **Convergence concepts** 

_k Proof_ : Let _a_ and _n_ be fixed. To prove (4.23), let _Sj,k_ := »u _i_ = _j[X][i]_[(so that] _[ S][j]_[=] _[ S]_[1] _[,j]_[),] and let _N_ be the smallest value of _i_ such that _Si_[2] _[> a]_[2][,][and][if] _[S] j_[2][≤] _[a]_[2][,] _[j]_[=][ 1] _[, . . . , n]_[,] then let _N_ = _n_ . With this definition of _N_ , it is easy to verify that the two events {max _j Sj_[2] _[> a]_[2][}][ and][ {] _[S] N_[2] _[> a]_[2][}][ are equivalent, so that, from Markov’s inequality (4.13),] 

**==> picture [192 x 28] intentionally omitted <==**

This is not (4.23), but we will see that E [] _SN_[2][≤][E] 0] _[S] n_[2][=][ V] _[(S][n][)]_[ =] L _ni_ =1 _[σ]_[ 2] _i_[,][thus] proving (4.23). To confirm E _SN_[2][≤][E] _[S] n_[2][,][observe][that][E] _[S] n_[2][|] _[ N]_[=] _[ n]_[=][ E] _[S] N_[2][|] _N_ = _n_ and, for _i_ = 1 _,_ 2 _, . . . , n_ − 1, write E [ _Sn_[2][|] _[ N]_[=] _[ i]_ |[=][ E] [ _[(S][i]_[+] _[ S][i]_[+][1] _[,n][)]_[2][|] _[ N]_[=] _[ i]_ | = E [ _Si_[2][|] _[ N]_[=] _[ i]_[+][ 2][E] _[S][i][S][i]_[+][1] _[,n]_[|] _[ N]_[=] _[ i]_[+][ E] _[S] i_[2] +1 _,n_[|] _[ N]_[=] _[ i][.]_ | of ] | 

We have 

E [ _SiSi_ +1 _,n_ | _N_ = _i_ | = E [ _Si_ | _N_ = _i_ Il E _Si_ +1 _,n_ | _N_ = _i_ | = E [ _Si_ | _N_ = _i_ It] E _Si_ +1 _,n_ = 0 _,_ 

because the occurrence or nonoccurrence of event { _N_ = _i_ } contains no information about _Xi_ +1 _, . . . , Xn_ , so that, conditional on _N_ = _i_ , _Si_ and _Si_ +1 _,n_ are independent. Thus, 

> E [ _Sn_[2][|] _[ N]_[=] _[ i]_ |[≥][E] [ _[S] i_[2][|] _[ N]_[=] _[ i]_ |[=][ E] [ _[S] N_[2][|] _[ N]_[=] _[ i][,]_ i.e., for all values of _N_ , E [ _Sn_[2][|] _[ N]_ J[≥][E] — _[S] N_[2][|] _[ N]_ J[,][and][taking][expectations][and][using] the law of the iterated expectation (I.8.31), E _Sn_[2][≥][E] _[S] N_[2][.] The proof of (4.24) is similar, and can be found in Karr (1993, p. 184) and Gut (2005, p. 123). ■ 

## **4.2 Convergence of sequences of sets** 

Let Q denote the sample space of a random experiment, i.e., the set of all possible outcomes, and let { _An_ ∈ Q, _n_ ∈ N} be an infinite sequence _A_ 1 _, A_ 2 _, . . ._ of subsets of Q , which we abbreviate to { _An_ }. Recall that the union and intersection of { _An_ } are given by 

∞ ∞ _An_ = { _ω_ : _ω_ ∈ _An_ for some _n_ ∈ N} _, An_ = { _ω_ : _ω_ ∈ _An_ for all _n_ ∈ N} _, n_ =1 _n_ =1 

respectively. The sequence { _An_ } is monotone increasing if _A_ 1 ⊂ _A_ 2 ⊂· · ·, monotone decreasing if _A_ 1 ⊃ _A_ 2 ⊃· · ·, and monotone if it is either monotone increasing or monotone decreasing. 

**4.2 Convergence of sequences of sets** 137 

Section I.2.3.1 presented the basic properties of probability spaces, two of which we repeat here. First, for sets _A, B_ ⊂ _�_ , 

**==> picture [239 x 10] intentionally omitted <==**

Second, for the sequence of sets { _An_ }, 

**==> picture [239 x 32] intentionally omitted <==**

which is Boole’s inequality, or the property of countable subadditivity. Another useful and easily verified fact is that 

**==> picture [221 x 10] intentionally omitted <==**

or, when combined with (4.25), 

**==> picture [249 x 10] intentionally omitted <==**

We will also make use of the the continuity property of Pr _(_ · _)_ for a sequence of monotone events, as given in (I.2.23), i.e., if _A_ 1 _, A_ 2 _, . . ._ is a monotone sequence of events, then 

**==> picture [242 x 20] intentionally omitted <==**

Recall from (I.A.1) that, if { _An_ } is a monotone increasing sequence, then lim _n_ →∞ _An_ = _A_ :=[�][∞] _n_ =1 _[A][n]_[.][This][is][commonly][written][as] _[A][n]_[↑] _[A]_[.][Similarly,][from][(I.A.2), if][the] _Ai_ are monotone decreasing, then lim _n_ →∞ _An_ = _A_ :=[�][∞] _n_ =1 _[A][n]_[,][written][as] _[A][n]_[↓] _[A]_[.] 

The question arises as to the limits of sets which are not monotone. Let { _An_ } be an arbitrary (not necessarily monotone) sequence of sets. Analogous to the limit of a deterministic sequence of real numbers (see the beginning of Section I.A.2.4), the _limit supremum_ (or _limit superior_ ) of { _An_ }, and the _limit infimum_ (or _limit inferior_ ) of _An_ are denoted and defined as 

**==> picture [330 x 30] intentionally omitted <==**

To better interpret what _A_[∗] contains, observe that, for an _ω_ ∈ _�_ , if _ω_ ∈ _A_[∗] , then _ω_ ∈[�][∞] _n_ = _k[A][n]_[ for] _[ every][k]_[. In other words, for any] _[ k]_[, no matter how large, there exists an] _n_ ≥ _k_ with _ω_ ∈ _An_ . This means that _ω_ ∈ _An_ for infinitely many values of _n_ . Likewise, if _ω_ ∈ _�_ belongs to _A_ ∗, then it belongs to[�][∞] _n_ = _k[A][n]_[for] _[some][k]_[,][i.e.,][there][exists][a] _[k]_ such that _ω_ ∈ _An_ for all _n_ ≥ _k_ . Thus, definitions (4.30) are equivalent to 

**==> picture [291 x 31] intentionally omitted <==**

138 **Convergence concepts** 

and are thus sometimes abbreviated as _A_[∗] = { _An_ i.o.} and _A_ ∗ = { _An_ ult.}, where i.o. stands for ‘infinitely often’ and ult. stands for ‘ultimately’. 

As a definition, the sequence { _An_ } converges to _A_ , written _An_ → _A_ , iff _A_ = _A_[∗] = _A_ ∗, i.e., 

**==> picture [281 x 22] intentionally omitted <==**

⊖ _**Example 4.4**_ For events { _An_ }, (I.A.3) gives De Morgan’s laws as 

**==> picture [236 x 32] intentionally omitted <==**

**==> picture [250 x 13] intentionally omitted <==**

**==> picture [360 x 67] intentionally omitted <==**

⊖ _**Example 4.5**_ For { _An_ } an arbitrary sequence of sets, and with _Bk_ :=[�][∞] _n_ = _k[A][n]_[,] _[k]_[=] 1 _,_ 2 _, . . . ,_ { _Bk_ } is a monotone decreasing sequence of events, so that 

**==> picture [175 x 30] intentionally omitted <==**

That is, as _k_ →∞,[�][∞] _n_ = _k[A][n]_[↓] _[A]_[∗][,][so][that,][from][(4.29),] 

**==> picture [240 x 31] intentionally omitted <==**

Similarly, with _Bk_ :=[�][∞] _n_ = _k[A][n]_[a][monotone][increasing][sequence][of][events,] 

**==> picture [176 x 30] intentionally omitted <==**

i.e., as _k_ →∞,[�][∞] _n_ = _k[A][n]_[↑] _[A]_[∗][,][and] 

**==> picture [241 x 32] intentionally omitted <==**

which are results we use below. 

**==> picture [9 x 8] intentionally omitted <==**

**4.2 Convergence of sequences of sets** 139 

- ⊖ _**Example 4.6**_ Let { _An_ } be monotone increasing and let _U_ =[�][∞] _n_ =1 _[A][n]_[.][Because][the] _An_ are monotone increasing, _U_ =[�][∞] _n_ = _k[A][n]_[for][any] _[k]_[∈][N][,][so][that] 

**==> picture [130 x 30] intentionally omitted <==**

Likewise, for each _k_ ∈ N, _Ak_ =[�][∞] _n_ = _k[A][n]_[,][so][that] 

**==> picture [133 x 30] intentionally omitted <==**

Thus, _A_[∗] = _A_ ∗ = _U_ , and, from definition (4.32), _An_ → _U_ , which is (I.A.1). Similarly, let { _An_ } be monotone decreasing and let _C_ =[�][∞] _n_ =1 _[A][n]_[.][Because][the] _[A][n]_[are] monotone decreasing, _C_ =[�][∞] _n_ = _k[A][n]_[for][any] _[k]_[∈][N][,][so][that] 

**==> picture [128 x 30] intentionally omitted <==**

Likewise, for each _k_ ∈ _N_ , _Ak_ =[�][∞] _n_ = _k[A][n]_[,][so][that] 

**==> picture [133 x 30] intentionally omitted <==**

and _A_ ∗ = _A_[∗] = _C_ , which is (I.A.2). ■ 

- ⊚ _**Example 4.7**_ Let { _An_ } be a sequence of events which is not necessarily monotone. We wish to show that 

**==> picture [322 x 14] intentionally omitted <==**

For the former, let _Bk_ =[�][∞] _n_ = _k[A][n]_[.][As] _[B][k]_[⊂] _[A][k]_[for][each] _[k]_[,][(4.25)][implies][that] Pr _(Bk)_ ≤ Pr _(Ak)_ for each _k_ , and, as _Bk_ is a monotone increasing sequence, _Bk_ ↑ �∞ _k_ =1 _[B][k]_[,][and][�][∞] _k_ =1 _[B][k]_[=][ �][∞] _k_ =1 �∞ _n_ = _k[A][n]_[=][ lim inf] _[n][ A][n]_[.][Then,][from][(4.35),] 

**==> picture [201 x 15] intentionally omitted <==**

where the last inequality follows from the following facts. Recall from analysis that (i) if sequences _bk_ and _ak_ are such that _bk_ ≤ _ak_ for all _k_ , then lim _k_ →∞ _bk_ ≤ lim _k_ →∞ _ak_ , and (ii) while lim _k_ →∞ _ak_ may not exist, lim inf _k ak_ always does, so that lim _k_ →∞ _bk_ ≤ lim inf _k_ →∞ _ak_ . The second inequality in (4.36) is similar: let _Bk_ =[�][∞] _n_ = _k[A][k]_[,][so] _[A][k]_[⊂] _Bk_ and _Bk_ ↓ lim sup _n An_ . Then, from (4.34) and the aforementioned facts on real sequences, Pr _(_ lim sup _An)_ = lim _k_ →∞ Pr _(Bk)_ ≥ lim sup Pr _(Ak)_ . ■ 

140 **Convergence concepts** 

We can now show the fundamental result which extends the convergence result for monotone sequences. Let { _An_ } be a sequence of events which is not necessarily monotone. We wish to show that 

**==> picture [265 x 14] intentionally omitted <==**

First recall some facts from Section I.A.2.4 on analysis of real sequences. If _sn_ is a deterministic sequence of real numbers, then _U_ = lim sup _sn_ and _L_ = lim inf _sn_ exist, and lim _sn_ exists iff _U_ = _L_ , in which case lim _sn_ = _U_ = _L_ . From (I.A.84), for any _ϵ >_ 0, ∃ _NU_ ∈ N such that, ∀ _n_ ≥ _NU_ , _sn < U_ + _ϵ_ . Likewise, ∃ _NL_ ∈ N such that, for all _n_ ≥ _NL_ , _sn > L_ − _ϵ_ . Thus, for all _n_ ≥ max _(NU , NL)_ , _L_ − _ϵ < sn < U_ + _ϵ_ , and as _ϵ >_ 0 is arbitrary, it must be the case that _L_ ≤ _U_ . In particular, if _An_ is a sequence of events, and _sn_ = Pr _(An)_ , then lim inf _n_ Pr _(An)_ ≤ lim sup _n_ Pr _(An)_ . Now, from this and (4.36), 

**==> picture [345 x 14] intentionally omitted <==**

From the assumption that _An_ → _A A_ = lim _n An_ = lim inf _n An_ = lim sup _n An_ , so that (4.37) implies 

**==> picture [228 x 11] intentionally omitted <==**

i.e., _p_ := lim inf _n_ Pr _(An)_ = lim sup _n_ Pr _(An)_ . Thus, lim _n_ Pr _(An)_ exists and lim _n_ Pr _(An)_ = _p_ . Again from (4.37), we have Pr _(A)_ ≤ _p_ ≤ Pr _(A)_ , or lim _n_ Pr _(An)_ = Pr _(A)_ , as was to be shown. 

The two standard _Borel–Cantelli lemmas_ , named after work of Emile[´] Borel and Francesco Cantelli around 1909, are also fundamental results. They are as follows. First, for a sequence { _An_ } of arbitrary events, 

**==> picture [273 x 44] intentionally omitted <==**

Second, for a sequence { _An_ } of _independent_ events, 

**==> picture [273 x 45] intentionally omitted <==**

To prove (4.38), use (4.34), (4.26) and the Cauchy criterion for convergent sums (I.A.86) to get 

**==> picture [234 x 31] intentionally omitted <==**

**4.2 Convergence of sequences of sets** 141 

To prove (4.39), use (4.33) and (4.35) to get 

**==> picture [255 x 32] intentionally omitted <==**

As the _An_ are independent, so are the events _A[c] n_[(see][Section][I.3.2), so,][continuing,] 

**==> picture [273 x 30] intentionally omitted <==**

As 1 − _x_ ≤ e[−] _[x]_ for _x_ ≥ 0,[2] 

**==> picture [242 x 32] intentionally omitted <==**

because[�][∞] _n_ =1[Pr] _[(A][n][)]_[ = ∞][implies][that,][for][any] _[k]_[∈][N][,][�][∞] _n_ = _k_[Pr] _[(A][n][)]_[ = ∞][.] 

By imposing independence, the two lemmas can be combined to give a so-called _zero–one law_ : for a sequence { _An_ } of independent events, Pr _(An_ i.o. _)_ = 0 when �∞ _n_ =1[Pr] _[(A][n][)]_[is][finite,][and][equals][one][otherwise.][This,][implies,][for][example,][that][if] one shows Pr _(An_ i.o. _) <_ 1, then Pr _(An_ i.o. _)_ = 0. 

As an example of the lemma, let _Xn_ be a sequence of r.v.s with Pr _(Xn_ = 0 _)_ = _n_[−][2] , _n_ ≥ 1. Then, from (I.A.88) (see also Example 1.26),[�][∞] _n_ =1[Pr] _[(X][n]_[=][ 0] _[)]_[ =] _π_[2] _/_ 6 _<_ ∞, so that, from (4.31) and the first lemma, the probability of event { _Xn_ = 0} occurring for infinitely many _n_ is zero. 

A famous illustration of the second lemma is the _monkey theorem_ , which states that a monkey typing at random (each keystroke is independent of the others) on a typewriter keyboard for an infinite time will, with probability one, type the collected works of William Shakespeare. Limiting the goal to _Hamlet_ , the intuition is that, if there are _k_ keys on the keyboard and a sequence of _s_ letters and punctuation in the desired text, then with _n_ monkeys working independently of one another on their own typewriters, the probability of not a single monkey typing _Hamlet_ is _(_ 1 − _k_[−] _[s] )[n]_ , which, in the limit as _n_ →∞, is zero. For the lemma, let _p_ = Pr _(An)_ , where _An_ is the event that the _n_ th monkey succeeds. As[�][∞] _n_ =1[Pr] _[(A][n][)]_[ =][ �][∞] _n_ =1 _[p]_[= ∞][,][(4.39)][states] that infinity many monkeys will accomplish _Hamlet_ ! Further discussion of this, and an interesting digression of the relevance of this lemma to the so-called Bible Code (finding hidden messages in ancient religious books), as well as much more detail on the lemmas, can be found in Gut (2005, Section 2.18). 

> 2 To see this, with _f (x)_ = e− _x_ and _g (x)_ = 1 − _x_ , _f (_ 0 _)_ = _g (_ 0 _)_ = 1, and _g_ ′ _(x)_ ≤ _f_ ′ _(x)_ because 

**==> picture [212 x 9] intentionally omitted <==**

This is similar to the result shown in Section I.A.2.2.3 (just below Example I.A.12) that, for _x >_ 0, ln _(_ 1 + _x) < x_ . 

142 **Convergence concepts** 

## **4.3 Convergence of sequences of random variables** 

Recall from Section I.4.1.1 that, for the general probability space { Q, _A,_ Pr _(_ · _)_ }, where the _σ_ -field _A_ is the class of subsets of R which can be assigned a probability, the function _X_ : Q → R is a random variable (relative to the collection of measurable events _A_ ) iff, for every _x_ ∈ R, { _ω_ ∈ Q | _X (ω)_ ≤ _x_ } ∈ _A_ . The random variable _X_ induces the probability space {R _, B,_ Pr _(_ · _)_ }, where _B_ is the Borel _σ_ -field, generated by the collection of intervals _(a, b_ ], _a, b_ ∈ R. 

There are several different notions of convergence when it comes to random variables, and some imply one or more of the others. Of critical importance before commencing is to understand the difference between two _random variables_ , say _X_ and _Y_ , ‘being close’ (meaning that, when both are observed, their values coincide with probability one) and their _distributions_ being close. Let _X_ and _Y_ be r.v.s defined on the same probability space {R _, B,_ Pr _(_ · _)_ }. As in (1.17), if Pr _(X_ ∈ _A)_ = Pr _(Y_ ∈ _A)_ for all _A_ ∈ _B_ , then _X_ and _Y_ are said to be _equal in distribution_ , written _X_ = _[d] Y_ . If the set { _ω_ : _X(ω)_ ̸= _Y(ω)_ } is an event in _B_ having probability zero (termed a _null event_ ), then _X_ and _Y_ are said to be _equal almost surely_ or _almost surely equal_ , written _X[a.s.]_ = _Y_ . To emphasize the difference, let _X_ and _Y_ be i.i.d. standard normal. They then have _exactly_ the same distribution, but, as they are independent, they are equal with probability zero. 

## **4.3.1 Convergence in probability** 

The sequence of (univariate) random variables { _Xn_ } is said to _converge in probability_ to the r.v. _X_ iff, for all _ϵ >_ 0, 

**==> picture [276 x 14] intentionally omitted <==**

_p_ and we write _Xn_ → _X_ . More commonly, this is written without reference to _ω_ as 

lim or, equivalently, lim _n_ →∞[Pr] _[ (]_[|] _[X][n]_[ −] _[X]_[|] _[ > ϵ)]_[ =][ 0] _n_ →∞[Pr] _[ (]_[|] _[X][n]_[ −] _[X]_[|] _[ < ϵ)]_[ =][ 1] _[,]_ 

**==> picture [26 x 9] intentionally omitted <==**

_p_ for all _ϵ >_ 0. This can also be expressed by saying _Xn_ → _X_ iff, for all _ϵ >_ 0 and _δ >_ 0, there exists _N_ ∈ N such that Pr _(_ | _Xn_ − _X_ | _> ϵ) < δ_ for all _n_ ≥ _N_ . In the following, we will write ‘Assume _Xn_ → _p X_ ’ to mean ‘Let { _Xn_ } be a sequence of r.v.s which converges in probability to _X_ ’. 

_p_ _**Remark**_ **:** Another common notation for convergence in probability besides _Xn_ → _X_ , particularly in time series analysis and econometrics, is plim _Xn_ = _X_ (read: the _probability limit of Xn is X_ ), which was introduced into the literature by the influential paper of Mann and Wald (1943). ■ 

It is often the case in applications that _X_ is degenerate, i.e., a constant, as in the next example. 

**4.3 Convergence of sequences of random variables** 143 

⊛ _**Example 4.8**_ ( _Weak law of large numbers_ (WLLN) for uncorrelated r.v.s with same, finite, first and second moments) Let { _Xn_ } be a sequence of uncorrelated r.v.s in _L_ 2, each with mean _µ_ and variance _σ_[2] , and let _Xn_ = _n_[−][1][ �] _[n] i_ =1 _[X][i]_[, the average of the first] _p n_ elements of the sequence. The WLLN states that _Xn_ → _µ_ . To prove this, as _Xn_ has mean _µ_ and variance _σ_[2] _/n_ , it follows immediately from Chebyshev’s inequality (4.16) that, for any _ϵ >_ 0, Pr ��� _Xn_ − _µ_ �� ≥ _ϵ_ � ≤ _σ_[2] _/_ � _nϵ_[2][�] , so that, in the limit, from _p_ definition (4.41), _Xn_ → _µ_ . ■ 

_**Remark**_ **:** In the previous example, it was required that the variance of the _Xn_ was finite. This assumption can be relaxed, but then it is necessary to impose that { _Xn_ } be i.i.d. r.v.s. In particular, if { _Xn_ } is a sequence of i.i.d. r.v.s in _L_ 1 with expectation _p µ_ , then _Xn_ → _µ_ . For proof, see Bierens (2004, p. 140) or Rohatgi and Saleh (2001, p. 278). Finally, the existence of the first moment can be relaxed as well; see Resnick (1999, Section 7.2). ■ 

- _p_ 

- ⊖ _**Example 4.9**_ Let _c, k_ ∈ R and assume _Xn_ → _X_ . If _c_ = 0, then it is immediate from _p_ 

- (4.41) that _(cXn_ + _k)_ → _cX_ + _k_ , while for _c_ ̸= 0, observe that, for any _ϵ >_ 0, 

**==> picture [308 x 14] intentionally omitted <==**

_p_ so that, for any _c, k_ ∈ R, _(cXn_ + _k)_ → _cX_ + _k_ . ■ 

- _p_ 

- ⊚ _**Example 4.10**_ Assume _Xn_ → _a_ , let _A_ ⊂ R, and let _g_ : _A_ → R be a function continu- _p_ 

- ous at point _a_ with _a_ ∈ _A_ . We wish to confirm that _g (Xn)_ → _g (a)_ . Recall the definition of continuity from Section I.A.2.1: the function _g_ is continuous at _a_ if, for a given _ϵ >_ 0, there exists _δ >_ 0 (with _δ_ being a function of _a_ and _ϵ_ ) such that, if | _x_ − _a_ | _< δ_ and _x_ ∈ _A_ , then | _g (x)_ − _g (a)_ | _< ϵ_ . The contrapositive of this is: if _g_ is continuous at _a_ , then, for a given _ϵ >_ 0, there exists _δ >_ 0 such that, if | _g (x)_ − _g (a)_ | ≥ _ϵ_ then {| _x_ − _a_ | ≥ _δ_ }. This implies that (recalling that r.v. _Xn_ is a function of _ω_ ∈ _�_ ), 

**==> picture [297 x 10] intentionally omitted <==**

From (4.25), this implies that, for a given _ϵ >_ 0, there exists _δ >_ 0 such that 

**==> picture [194 x 10] intentionally omitted <==**

The r.h.s. probability tends to zero for all _δ_ , including the one corresponding to the _p_ choice of _ϵ_ , so that lim _n_ →∞ Pr {| _g (Xn)_ − _g (a)_ | ≥ _ϵ_ } = 0, i.e., _g (Xn)_ → _g (a)_ . ■ 

- ⊚ _**Example 4.11**_ In Example 4.10, we would like to be able to replace _a_ with _X_ , i.e., _p_ 

- to be able to assume that _Xn_ → _X_ , where _X_ is a (possibly nondegenerate) random variable, thus generalizing the result in Example 4.9 to the nonlinear case: 

**==> picture [277 x 27] intentionally omitted <==**

144 **Convergence concepts** 

The problem is that, unlike _a_ , _X (ω)_ varies according to _ω_ . This is not a problem if _g_ is uniformly continuous: the function _g_ : _A_ → R is uniformly continuous on _A_ ⊂ R if, given _ϵ >_ 0, ∃ _δ >_ 0 such that, for all _x, y_ ∈ _A_ such that | _x_ − _y_ | _< δ_ , | _g (x)_ − _g (y)_ | _< ϵ_ . Also, a continuous, real-valued function on a closed and bounded interval is uniformly continuous (see Stoll, 2001, p. 146). 

To prove (4.43), as in Gut (2005, p. 245), for _g_ ∈ _C_[0] (that is, _g_ is continuous but not necessarily uniform continuous), and given _ϵ >_ 0 and _η >_ 0, choose _L_ ∈ R such that Pr _(_ | _X_ | _> L) < η/_ 2 (note that, because _FX (_ −∞ _)_ = 0 and _FX (_ ∞ _)_ = 1, _L_ exists). Then _g_ is uniformly continuous on [− _L, L_ ], and, for _S_ := { _ω_ : | _X(ω)_ | ≤ _L_ }, (4.42) now reads 

**==> picture [338 x 10] intentionally omitted <==**

Then, from (4.44) and (4.25), 

**==> picture [328 x 46] intentionally omitted <==**

_p_ As _Xn_ → _X_ , ∃ _N_ ∈ N such that, for any _δ_ (in particular, the one corresponding to the chosen _ϵ_ ), for all _n > N_ , Pr _(_ | _Xn_ − _X_ | ≥ _δ) < η/_ 2. Thus, for the chosen _ϵ_ and _η_ , continuing (4.45), 

**==> picture [325 x 20] intentionally omitted <==**

thus verifying (4.43). 

**==> picture [9 x 8] intentionally omitted <==**

**==> picture [378 x 25] intentionally omitted <==**

**==> picture [307 x 10] intentionally omitted <==**

With _A_ = {| _dX_ | _> ϵ/_ 2}, _B_ = {| _dY_ | _> ϵ/_ 2}, Figure 4.1 that _C_ ⊂{ _A_ ∪ _B_ } (Problem 4.11 shows this algebraically) in which case (4.25) implies 

**==> picture [264 x 10] intentionally omitted <==**

so that 

**==> picture [286 x 26] intentionally omitted <==**

**4.3 Convergence of sequences of random variables** 145 

**==> picture [358 x 138] intentionally omitted <==**

**----- Start of picture text -----**<br>
e e<br>d + d<br>X Y [=][ e]<br>dY dY B<br>e/2 C e/2<br>A<br>e/2 e e/2 e<br>d d<br>X X<br>**----- End of picture text -----**<br>


**Figure 4.1** Graphically verifies that _C_ ⊂{ _A_ ∪ _B_ }, where _C_ is the region above the line | _dX_ | + | _dY_ | = _ϵ_ (left), _B_ is the region indicated by horizontal lines, and _A_ is the region indicated by vertical lines 

Combining (4.47) and the result of Example 4.9, we see that convergence in prob- _p p_ ability is closed under linear transformations, i.e., if _Xn_ → _X_ and _Yn_ → _Y_ , then, for _p p_ constants _a, b_ ∈ R, _aXn_ + _bYn_ → _aX_ + _bY_ . More generally, from (4.43), if _Xn_ → _X_ , _p_ 0 _p Yn_ → _Y_ , and _g, h_ ∈ _C_ , then _g(Xn)_ + _h(Yn)_ → _g(X)_ + _g(Y)_ . For example, 

**==> picture [314 x 22] intentionally omitted <==**

**==> picture [360 x 13] intentionally omitted <==**

The concept of convergence in probability is easily extended to sequences of multivariate r.v.s. In particular, the sequence { **X** _n_ } of _k_ -dimensional r.v.s converges in probability to _k_ -dimensional r.v. **X** iff 

**==> picture [242 x 14] intentionally omitted <==**

_p_ and we write **X** _n_ → **X** . Letting _Xnj_ denote the _j_ th marginal random variable in the vector **X** _n_ and _Xj_ denote the _j_ th element of vector **X** , Problem 4.8 verifies that 

**==> picture [280 x 14] intentionally omitted <==**

## **4.3.2 Almost sure convergence** 

Sequence { _Xn_ } is said to converge _almost surely_ to r.v. _X_ iff 

**==> picture [254 x 19] intentionally omitted <==**

146 **Convergence concepts** 

_a.s._ and we write lim _n_ →∞ _Xn_ = _X_ a.s. or _Xn_ → _X_ . Observe how this definition differs from (4.40) for convergence in probability (more on this below). 

_**Remark**_ **:** Other expressions for almost sure convergence are convergence _with probability one_ and convergence _almost everywhere_ . ■ 

Almost sure convergence is similar to pointwise convergence of functions (recall Section I.A.2.4.4); however, it does not impose the condition that lim _n_ →∞ _Xn (ω)_ = _X (ω)_ for _all ω_ ∈ _�_ , but rather only on a set of _ω_ with probability one. In particular, _a.s. Xn_ → _X_ iff there exists a null event _E_ ∈ _A_ (often termed the _exception set_ ) with Pr _(E)_ = 0 and for all _ω_ ∈ _E[c]_ , lim _n_ →∞ _Xn (ω)_ = _X (ω)_ . Observe that the definition allows _E_ to be empty. 

- ⊖ _**Example 4.13**_ Let _ω_ be a random number drawn from the probability space { _�, A,_ Pr _(_ · _)_ } with _�_ = [0 _,_ 1], _A_ the Borel _σ_ -field given by the collection of intervals [ _a, b_ ], _a_ ≤ _b_ , _a, b_ ∈ [0 _,_ 1], and Pr _(_ · _)_ to be uniform, i.e., for event _A_ = [ _a, b_ ] ∈ _A_ , Pr _(A)_ = _b_ − _a_ . (In short, let _ω_ be a uniformly distributed r.v. on the interval [0 _,_ 1].) Let _Xn (ω)_ = _n_ I[0 _,_ 1 _/n_ ] _(ω)_ and let _E_ = {0} be the exception set, with Pr _(E)_ = 0. For _ω_ ∈ _E[c]_ = _(_ 0 _,_ 1], lim _n_ →∞ _Xn (ω)_ → 0, but as _Xn (_ 0 _)_ = _n_ , lim _n_ →∞ _Xn (ω)_ ↛ 0 for all _ω_ ∈ _�_ . Thus, the sequence { _Xn_ } converges almost surely to zero. See Resnick (1999, p. 168) for further discussion and a less trivial example. ■ 

- ⊚ _**Example 4.14**_ We wish to confirm that (i) _X_ in (4.50) is unique up to a set of measure zero, (ii) almost sure convergence is preserved under addition, and (iii) almost sure convergence is preserved under continuous transformation. We use the notation _N(_ { _Zn_ } _, Z)_ to denote the exception set with respect to sequence { _Zn_ } and random variable _Z_ , i.e., _N(_ { _Zn_ } _, Z)_ = { _ω_ : lim _n_ →∞ _Zn(ω)_ ̸= _Z(ω)_ }. 

_a.s. a.s._ (i) Assume _Xn_ → _X_ and _Xn_ → _Y_ . We wish to show that Pr _(X_ = _Y)_ = 1. Let _NX_ = _N(_ { _Xn_ } _, X)_ and _NY_ = _N(_ { _Xn_ } _, Y)_ , with Pr _(NX)_ = Pr _(NY )_ = 0. Choose an _ω_ ∈ _(NX_ ∪ _NY )[c]_ , so that, using the triangle inequality and taking the limit as _n_ →∞, definition (4.50) implies 

| _X(ω)_ − _Y(ω)_ | ≤| _X(ω)_ − _Xn(ω)_ | + | _Xn(ω)_ − _Y(ω)_ | → 0 _._ 

Thus, _(NX_ ∪ _NY )[c]_ ⊂{ _ω_ : _X(ω)_ = _Y(ω)_ }, and using (4.28) then gives 

Pr _(X_ ̸= _Y)_ ≤ Pr _(NX_ ∪ _NY )_ ≤ Pr _(NX)_ + Pr _(NY )_ = 0 _,_ 

or Pr _(X_ = _Y)_ = 1. 

_a.s. a.s. a.s._ (ii) Now assume _Xn_ → _X_ and _Yn_ → _Y_ . To show that _Xn_ + _Yn_ → _X_ + _Y_ , let _NX_ = _N(_ { _Xn_ } _, X)_ and _NY_ = _N(_ { _Yn_ } _, Y)_ . Then, for all _ω_ ∈ _(NX_ ∪ _NY )[c]_ , 

_Xn(ω)_ + _Yn(ω)_ = _(Xn_ + _Yn)(ω)_ → _(X_ + _Y)(ω)_ = _X(ω)_ + _Y(ω)._ 

_a.s._ As Pr _(NX_ ∪ _NY )_ ≤ Pr _(NX)_ + Pr _(NY )_ = 0, _Xn_ + _Yn_ → _X_ + _Y_ . 

**4.3 Convergence of sequences of random variables** 

147 

(iii) We wish to show that 

**==> picture [276 x 13] intentionally omitted <==**

For _g_ ∈ _C_[0] , similar to (4.44), 

**==> picture [233 x 11] intentionally omitted <==**

which, from (4.27), is equivalent to 

**==> picture [235 x 10] intentionally omitted <==**

and as the first set has probability one, so must the second, thus proving (4.51). Alternatively, let _NX_ = _N(_ { _Xn_ } _, X)_ and _ω_ ∈ _/ NX_ , so that 

**==> picture [194 x 16] intentionally omitted <==**

from the continuity of _g_ ; see also (I.A.12). This is true for all _ω_ ∈ _/ NX_ and Pr _(N)_ = 0, which establishes almost sure convergence. ■ 

To help exemplify the difference between almost sure convergence and convergence _a.s._ in probability, we use a statement equivalent to (4.50). Sequence _Xn_ → _X_ iff, for every _ϵ >_ 0, 

**==> picture [339 x 31] intentionally omitted <==**

or, equivalently, 

**==> picture [257 x 32] intentionally omitted <==**

Using (4.34) with _An_ = | _Xn_ − _X_ | _> ϵ_ , (4.52) states that 

**==> picture [289 x 31] intentionally omitted <==**

while (4.35) implies that 

**==> picture [216 x 31] intentionally omitted <==**

Informally speaking, the latter statement, for example, says that, with probability one, an _ω_ occurs such that, for any _ϵ >_ 0, | _Xn_ − _X_ | ≤ _ϵ_ for all _n_ sufficiently large. A detailed proof of (4.52) can be found in Gut (2005, Section 5.1.2). 

148 **Convergence concepts** 

_a.s._ Based on (4.52), almost sure convergence can also be expressed by saying _Xn_ → _X_ iff ∀ _ϵ >_ 0 and ∀ _δ_ ∈ _(_ 0 _,_ 1 _)_ , ∃ _N_ ∈ N such that, ∀ _m_ ≥ _N_ , Pr �� _n_ ≥ _m_[{|] _[X][n]_[ −] _[X]_[|] _[ < ϵ]_ � _< a.s. p_ 1 − _δ_ . This is easily used to show that _Xn_ → _X_ implies _Xn_ → _X_ as follows. Let _a.s. Xn_ → _X_ and define _An_ := {| _Xn_ − _X_ | _> ϵ_ }. Clearly, for all _n_ ∈ N, _An_ ⊂[�][∞] _k_ = _n[A][k]_[.] Using (4.25) on, and taking limits of, the latter expression, and using (4.52), we have 

**==> picture [273 x 31] intentionally omitted <==**

i.e., 

**==> picture [244 x 27] intentionally omitted <==**

## _**Remark**_ **:** 

- _p_ 

- **(a)** A converse of (4.55) exists: if { _Xn_ } is a _monotone_ sequence of r.v.s, then _Xn_ → _a.s._ 

- _X_ ⇒ _Xn_ → _X_ . See Gut (2005, p. 213) for proof. 

_c.c._ **(b)** There is an even stronger form of convergence called _complete convergence_ , _Xn_ → _X_ . Problem 4.10 shows that it implies almost sure convergence. ■ 

- ⊖ _**Example 4.15**_ To see that the converse of (4.55) does not hold in general, as in Gut (1995, p. 156), let { _Xn, n_ ∈ N} be a sequence of _independent_ r.v.s such that Pr _(Xn_ = 1 _)_ = 1 − _n_[−][1] and Pr _(Xn_ = _n)_ = _n_[−][1] . Then, for every _ϵ >_ 0, 

**==> picture [242 x 22] intentionally omitted <==**

_p_ so that _Xn_ → 1. Now choose an _ϵ >_ 0, _δ_ ∈ _(_ 0 _,_ 1 _)_ , and _n_ ∈ N. In light of (4.53) and using the continuity property (4.29) and the independence of the _Xn_ , with _Am_ := �| _Xm_ − 1| _< ϵ_ �, 

**==> picture [324 x 113] intentionally omitted <==**

_a.s._ so that _Xn_ ↛ 1. 

- ⊖ _**Example 4.16**_ (Example 4.15 cont.) Now let { _Xn, n_ ≥ 1} be a sequence of r.v.s, not necessarily independent, such that Pr _(Xn_ = 1 _)_ = 1 − _n_[−] _[α]_ and Pr _(Xn_ = _n)_ = _n_[−] _[α]_ for 

**4.3 Convergence of sequences of random variables** 149 

_α >_ 1. Combining the Borel–Cantelli lemma (4.38) (using _An_ = | _Xn_ − 1| _> ϵ_ ) with (4.54) and the convergence result in Example I.A.34, 

**==> picture [287 x 29] intentionally omitted <==**

Observe that this holds for any _α >_ 1, and also the independence of the _Xn_ is not required. If we assume independence, and take _α_ ∈ _(_ 0 _,_ 1], then the second Borel– _a.s._ Cantelli lemma (4.39) can similarly be used to prove that _Xn_ ↛ 1, thus generalizing the result in Example 4.15. ■ 

⊛ _**Example 4.17**_ ( _Strong law of large numbers_ (SLLN)) Let { _Xn_ } be a sequence of i.i.d. r.v.s in _L_ 4 with expected value _µ_ and _K_ := E[ _X_ 1[4][],][and][let] _[S][r]_[=][ �] _[r] i_ =1 _[X][i]_[and] _a.s. Xr_ = _r_[−][1] _Sr_ . The SLLN states that _Xn_ → _µ_ . To prove this, first take _µ_ = 0. As in Karr (1993, Section 5.5.1) and Ross (2006, Section 8.4), from the multinomial theorem (I.1.34), expanding _Sr_[4][yields][terms] 

**==> picture [336 x 38] intentionally omitted <==**

where the second sum is over all[�] 2 _[r]_ � pairs of _(i, j)_ subscripts such that _i_ ̸= _j_ , and the additional terms are of the form _Xi_[3] _[X][j]_[,] _[X] i_[2] _[X][j][X][k]_[and] _[X][i][X][j][X][k][X][ℓ]_[,][where][all][subscripts] are different. The independence assumption and zero mean of the { _Xn_ } imply that the expected values of these terms are all zero. Thus, from the i.i.d. assumption, 

**==> picture [296 x 25] intentionally omitted <==**

2 From (I.4.46), �E � _X_ 1[2] �� ≤ E � _X_ 1[4] � = _K_ , so E � _Sr_[4] � ≤ _rK_ + 3 _r (r_ − 1 _) K_ ≤ _rK_ + 3 _r_[2] _K_ and 

**==> picture [108 x 27] intentionally omitted <==**

Since[�][∞] _r_ =1 _[r]_[−] _[α]_[is a convergent series for] _[ α][>]_[ 1 (see Section][I.A.2.4) and since, for] ∞ the sequence { _Yn_ } of nonnegative r.v.s in _L_ 1, E �� _n_ =1 _[Y][n]_ � =[�][∞] _n_ =1[E][ [] _[Y][n]_[] (see Fristedt] and Gray, 1997, p. 50, or Resnick, 1999, p. 131), we have, with _S_ so defined, 

**==> picture [173 x 32] intentionally omitted <==**

150 **Convergence concepts** 

Then 

**==> picture [290 x 56] intentionally omitted <==**

where the first implication follows from the fact that, for nonnegative r.v. _S_ , E[ _S_ ] _<_ ∞⇒ Pr _(S <_ ∞ _)_ = 1 (which is intuitively seen by considering its contrapositive, and proven in, for example, Gut, 2005, p. 52), and the second implication follows from properties of convergence series (see Section I.A.2.4). For general _µ_ ∈ R, apply the _a.s._ proof to { _Xn_ − _µ_ } to see that _Xn_ → _µ_ . ■ 

_**Remark**_ **:** As with the WLLN, the SLLN holds if just the first moment exists: if { _Xn_ } _a.s._ is a sequence of i.i.d. r.v.s in _L_ 1 with expectation _µ_ , then _Xn_ → _µ_ . The proof when assuming { _Xn_ } are i.i.d. and in _L_ 2 is instructive and still straightforward; see Jacod and Protter (2000, p. 169). The general proof is more advanced and can be found in virtually all advanced probability textbooks. ■ 

## **4.3.3 Convergence in** _**r**_ **-mean** 

So far, convergence in probability and almost sure convergence have involved statements of probability. Convergence in _r_ -mean involves expectations and is common in the literature on time series analysis. 

The sequence { _Xn_ } in _Lr_ is said to _converge in r-mean_ to _X_ ∈ _Lr_ iff 

**==> picture [232 x 16] intentionally omitted <==**

_Lr L[r]_ In this case, we write _Xn_ → _X_ , alternative popular notation being _Xn_ → _X_ or just _r Xn_ → _X_ . 

_**Remark**_ **:** Convergence in _r_ -mean is also referred to as _convergence in Lr_ . A common case is when _r_ = 2, in which case one speaks of _mean square convergence_ or _q.m. convergence in quadratic mean_ and sometimes writes _Xn_ → _X_ . ■ 

Problem 4.9 shows that: (i) r.v. _X_ in (4.56) is unique up to a set of measure zero, _r r r r_ i.e., if _Xn_ → _X_ and _Xn_ → _Y_ , then Pr _(X_ = _Y)_ = 1; (ii) if _Xn_ → _X_ and _Yn_ → _Y_ , then _r Xn_ + _Yn_ → _X_ + _Y_ . 

- ⊚ _**Example 4.18**_ With { _Xn_ } an i.i.d. sequence in _L_ 2 with E[ _Xn_ ] = _µ_ and V _(Xn)_ = _σ_[2] , and _X_ = _n_[−][1] _Sn_ , _Sn_ =[�] _[n] i_ =1 _[X][i]_[, recall that the WLLN and SLLN in Examples][4.8 and] 

**4.3 Convergence of sequences of random variables** 151 

_p a.s._ 4.17 state that _Xn_ → _µ_ and _Xn_ → _µ_ , respectively, with the latter implying the former from (4.55). Now observe that 

**==> picture [218 x 25] intentionally omitted <==**

_L_ 2 so that _X_ → _µ_ . ■ 

⊚ _**Example 4.19**_ Directly from Markov’s inequality (4.13), for any _ϵ >_ 0, 

**==> picture [148 x 22] intentionally omitted <==**

_L_ 1 _p_ from which it follows that _Xn_ → _X_ ⇒ _Xn_ → _X_ . 

_L_ 2 If _Xn_ → _X_ , the Cauchy–Schwarz inequality (4.3) with _U_ = | _Xn_ − _X_ | and _V_ = 1 _L_ 2 _L_ 1 gives E [| _Xn_ − _X_ |] ≤ �E �| _Xn_ − _X_ |[2][�] , so that _Xn_ → _X_ ⇒ _Xn_ → _X_ . Recall that, _b b_ if function _f_ is Riemann integrable over [ _a, b_ ], then ��� _a[f]_ �� ≤ � _a_[|] _[f]_[ |][.][Thus,] _L_ 1 ��E [ _Xn_ − _X_ ] �� ≤ E [| _Xn_ − _X_ |], implying _Xn_ → _X_ ⇒ E[ _Xn_ ] → E[ _X_ ]. Similarly, writing E� _Xn_[2] � = E� _(Xn_ − _X)_[2][�] + E� _X_[2][�] + 2E� _X(Xn_ − _X)_ �, (4.3) implies 

**==> picture [340 x 20] intentionally omitted <==**

**==> picture [360 x 15] intentionally omitted <==**

The results from the previous example might suggest that 

**==> picture [263 x 28] intentionally omitted <==**

**==> picture [277 x 27] intentionally omitted <==**

and 

**==> picture [288 x 30] intentionally omitted <==**

These are true, and the first result (4.57) follows directly from Markov’s inequality (4.12). The second result (4.58) follows easily from Lyapunov’s inequality (4.9), i.e., ∥ _X_ ∥ _r_ ≤∥ _X_ ∥ _s_ , recalling that the _r_ -norm of r.v. _X_ is ∥ _X_ ∥ _r_ = E[| _X_ | _[r]_ ][1] _[/r]_ , _r_ ≥ 1. To prove the third result (4.59), first take _r_ ≥ 1. Recall that Minkowski’s inequality (4.11) is ∥ _U_ + _V_ ∥ _r_ ≤∥ _U_ ∥ _r_ + ∥ _V_ ∥ _r_ . Then with _U_ = _Xn_ − _X_ and _V_ = _X_ , this is 

152 **Convergence concepts** 

∥ _Xn_ ∥ _r_ ≤∥ _Xn_ − _X_ ∥ _r_ + ∥ _X_ ∥ _r_ , and with _U_ = _Xn_ and _V_ = _X_ − _Xn_ , we get ∥ _X_ ∥ _r_ ≤ ∥ _Xn_ − _X_ ∥ _r_ + ∥ _Xn_ ∥ _r_ , and combining, 

**==> picture [136 x 14] intentionally omitted <==**

_Lr_ As _Xn_ → _X_ , the r.h.s. converges to zero in the limit, showing that ∥ _Xn_ ∥ _r_ →∥ _X_ ∥ _r_ , or E�| _Xn_ | _[r]_[�] → E�| _X_ | _[r]_[�] . For _r_ ∈ _(_ 0 _,_ 1], inequality (4.5) with _U_ = _Xn_ − _X_ and _V_ = _X_ gives E�| _Xn_ | _[r]_[�] − E�| _X_ | _[r]_[�] ≤ E�| _Xn_ − _X_ | _[r]_[�] . Using _U_ = _Xn_ and _V_ = _X_ − _Xn_ then leads to 

**==> picture [164 x 13] intentionally omitted <==**

showing the result. 

_a.s. Lr_ The next two examples are standard for showing that _Xn_ → _X_ ⇏ _Xn_ → _X_ . 

⊖ _**Example 4.20**_ Recall Example 4.13, in which _ω_ is a uniform r.v. on [0 _,_ 1] and _Xn (ω)_ = _n_ I[0 _,_ 1 _/n_ ] _(ω)_ converges almost surely to zero. Then, for all _n_ ∈ N, 

**==> picture [204 x 10] intentionally omitted <==**

so that { _Xn_ } does not converge in _L_ 1. Note that, if instead _Xn (ω)_ =[√] _n_ I[0 _,_ 1 _/n_ ] _(ω)_ , then { _Xn_ } still converges almost surely to zero, and E[ _Xn_ ] = _n_[−][1] _[/]_[2] , which in the limit _L_ 1 2 2 is zero, so that _Xn_ → 0. However, E[| _Xn_ − 0| ] = E[ _Xn_[]][ =][ 1,][so][that][{] _[X][n]_[}][does][not] converge in _L_ 2. ■ 

⊖ _**Example 4.21**_ As in Example 4.16, let { _Xn_ } be a sequence of r.v.s with Pr _(Xn_ = 1 _)_ = 1 − _n_[−] _[α]_ and Pr _(Xn_ = _n)_ = _n_[−] _[α]_ for _α >_ 0. Then 

**==> picture [278 x 22] intentionally omitted <==**

and, with _ℓr_ = lim _n_ →∞ E[�] | _Xn_ − 1| _[r]_[�] , _ℓr_ = 0 for _r < α_ , _ℓr_ = 1 for _r_ = _α_ , and _ℓr_ = ∞ _Lr a.s._ for _r > α_ , showing that _Xn_ → 1 for _r < α_ . If _α >_ 1, then _Xn_ → 1, but does not converge in _r_ -mean for any _r_ ≥ _α_ . ■ 

_p Lr Lr a.s._ Examples demonstrating that _Xn_ → _X_ ⇏ _Xn_ → _X_ and _Xn_ → _X_ ⇏ _Xn_ → _X_ can be found in Resnick (1999, p. 182) and Gut (2005, p. 211). Observe that almost sure convergence and _r_ -mean convergence cannot be ranked in terms of which is stronger (i.e., one implies the other), unless further conditions are imposed (see Gut, 2005, p. 221). 

⊚ _**Example 4.22**_ To show that 

**==> picture [277 x 28] intentionally omitted <==**

**4.3 Convergence of sequences of random variables** 153 

use the triangle inequality (4.10) and the Cauchy–Schwarz inequality (4.3) twice to write 

**==> picture [287 x 58] intentionally omitted <==**

_L_ 2 The first term goes to zero in the limit because _Yn_ → _Y_ and because, from Ex- _L_ 2 2 ample 4.19, _Xn_ → _X_ ⇒ E[ _Xn_[]][ →][E][[] _[X]_[2][].][The][second][term][converges][to][zero][in][the] _L_ 2 limit because _Xn_ → _X_ . ■ 

## **4.3.4 Convergence in distribution** 

For a given c.d.f. _F_ , let _C(F)_ = { _x_ : _F(x)_ is continuous at _x_ }. The sequence { _Xn_ } is said to _converge in distribution_ to _X_ iff 

**==> picture [258 x 14] intentionally omitted <==**

_d_ and we write _Xn_ → _X_ . Convergence in distribution is the weakest form of convergence. 

_**Remark**_ **:** In somewhat older texts, convergence in distribution may be referred to as _convergence in law_ or _weak convergence_ . ■ 

_d_ Similar to the other types of convergence, if _Xn_ → _X_ , then _X_ is unique. For suppose _d d_ that _Xn_ → _X_ and _Xn_ → _Y_ . Then, for an _x_ ∈ _C(FX)_ ∩ _C(FY )_ , the triangle inequality (4.10) implies that 

**==> picture [248 x 11] intentionally omitted <==**

and in the limit, the r.h.s. goes to zero. It can also be shown that _FX(x)_ = _FY (x)_ for all _x_ ∈ R; see Gut (2005, p. 208). 

_d Lr p_ The next two examples verify, respectively, that _Xn_ → _X_ ⇏ _Xn_ → _X_ and _Xn_ → _d X_ ⇒ _Xn_ → _X_ . 

⊖ _**Example 4.23**_ Let { _Xn_ } be a sequence of discrete r.v.s such that Pr _(Xn_ = 0 _)_ = 1 − _n_[−][1] and Pr _(Xn_ = _n)_ = _n_[−][1] , so that _FXn(x)_ = �1 − _n_[−][1][�] I[0 _,n)(x)_ + I[ _n,_ ∞ _)(x)_ . Then lim _n_ →∞ _FXn(x)_ = _FX(x)_ at all points of continuity of _Fn_ , where _FX(x)_ = I[0 _,_ ∞ _)(x)_ , and _FX_ is the c.d.f. of the r.v. _X_ which is degenerate at zero, i.e., Pr _(X_ = 0 _)_ = 1. Then, for all _k_ ∈ N, E[ _X[k]_ ] = 0 but E[ _Xn[k]_[]][ =] _[ n][k]_[−][1][,][so][that,][for] _[r][>]_[ 0,][E] �| _Xn_ | _[r]_[�] ↛E�| _X_ | _[r]_[�] , and thus, from (4.59), _Xn_ does not converge in _r_ -mean to _X_ . ■ 

154 **Convergence concepts** 

- _p d_ 

- ⊚ _**Example 4.24**_ To show that _Xn_ → _X_ ⇒ _Xn_ → _X_ , let _Fn_ and _F_ denote the c.d.f.s of _Xn_ and _X_ respectively, and let _x_ be a point of continuity of _F_ . As in Fristedt and Gray (1997, p. 249), let _δ >_ 0 and event _B_ = {| _Xn_ − _X_ | ≤ _δ_ }. We can split _FXn (x)_ into the two disjoint events 

**==> picture [240 x 13] intentionally omitted <==**

and observe (draw a line) that 

**==> picture [222 x 10] intentionally omitted <==**

and, trivially, { _Xn_ ≤ _x_ } ∩ _B[c]_ ⊂ _B[c]_ . Thus, 

**==> picture [174 x 13] intentionally omitted <==**

For any _ϵ >_ 0, choose a _δ >_ 0 such that _F(x_ + _δ)_ − _F(x_ − _δ) < ϵ/_ 2 , and choose _N_ ∈ N such that, for _n_ ≥ _N_ , Pr _(B[c] )_ = Pr _(_ | _Xn_ − _X_ | _> δ) < ϵ/_ 2. Then 

**==> picture [170 x 31] intentionally omitted <==**

Similarly, 

**==> picture [330 x 49] intentionally omitted <==**

As _ϵ >_ 0 is arbitrary, we have shown that 

**==> picture [244 x 27] intentionally omitted <==**

A converse of (4.62) exists if the limiting random variable is degenerate: if { _Xn_ } is a sequence of r.v.s and _X_ is a degenerate r.v. with Pr _(X_ = _c)_ = 1 for some _c_ ∈ R, then _d p Xn_ → _X_ ⇒ _Xn_ → _X_ . To prove this, for any _ϵ >_ 0, as _c_ ± _ϵ_ ∈ _C(FX)_ = { _x_ : _x_ ̸= _c_ }, we have 

**==> picture [286 x 65] intentionally omitted <==**

so that lim _n_ →∞ Pr _(_ | _Xn_ − _c_ | _> ϵ)_ = 0. 

**4.3 Convergence of sequences of random variables** 155 

Another converse of theoretical importance exists; see Fristedt and Gray (1997, p. 250) or Gut (2005, p. 258). ■ 

Similar to (4.48) for convergence in probability, the concept of convergence in distribution is easily extended in a natural way to sequences of multivariate r.v.s: the sequence { **X** _n_ } of _k_ -dimensional r.v.s, with distribution functions _F_ **X** _n_ , converges in distribution to the _k_ -dimensional r.v. **X** with distribution _F_ **X** if 

**==> picture [257 x 14] intentionally omitted <==**

- _d_ 

- and we write **X** _n_ → **X** . Some further important results regarding convergence in distribution are as follows. 

- _d d_ 

- 1. If _Xn_ → _X_ , _Yn_ → _Y_ , _X_ ⊥ _Y_ ( _X_ is independent of _Y_ ), and _Xn_ ⊥ _Yn_ for all _n_ , then _d_ 

- _Xn_ + _Yn_ → _X_ + _Y_ . 

- _d_ 0 

- 2. Suppose _Xn_ → _X_ . If _h_ ∈ _C_ [ _a, b_ ] with _a, b_ ∈ _C(FX)_ , then E[ _h(Xn)_ ] → E[ _h(X)_ ]. 

- _d_ 0 

- 3. Suppose _Xn_ → _X_ . If _h_ ∈ _C_ and bounded, then E[ _h(Xn)_ ] → E[ _h(X)_ ]. 

- _d_ 0 _d_ 

- 4. (Continuous mapping theorem) Suppose _Xn_ → _X_ . If _g_ ∈ _C_ , then _g(Xn)_ → _g(X)_ . 

5. (Scheff´e’s lemma) Suppose that _X, X_ 1 _, X_ 2 _, . . ._ are continuous r.v.s with respective p.d.f.s _fX, fX_ 1 _, fX_ 2 _, . . . ,_ and such that _fXn_ → _fX_ for ‘almost all’ _x_ (for all _x_ ∈ R _d_ 

except possibly on a set of measure zero). Then _Xn_ → _X_ . 

- _d p_ 

- 6. (Slutsky’s theorem) Suppose _Xn_ → _X_ and _Yn_ → _a_ for some _a_ ∈ R. Then 

**==> picture [283 x 14] intentionally omitted <==**

**==> picture [278 x 15] intentionally omitted <==**

7. (Continuity theorem for c.f.) For r.v.s _X, X_ 1 _, X_ 2 _, . . ._ with respective characteristic functions _ϕX, ϕX_ 1 _, ϕX_ 2 _, . . . ,_ 

**==> picture [260 x 19] intentionally omitted <==**

Moreover, if the c.f.s of the _Xn_ converge, for all _t_ ∈ R, to some function _ϕ_ which _d_ is continuous at zero, then there exists an r.v. _X_ with c.f. _ϕ_ such that _Xn_ → _X_ . 

8. (Continuity theorem for m.g.f.) Let _Xn_ be a sequence of r.v.s such that the corresponding m.g.f.s M _Xn(t)_ exist for | _t_ | _< h_ , for some _h >_ 0, and all _n_ ∈ N. If _X_ is an r.v. whose m.g.f. M _X(t)_ exists for | _t_ | ≤ _h_ 1 _< h_ for some _h_ 1 _>_ 0, then 

**==> picture [283 x 19] intentionally omitted <==**

156 **Convergence concepts** 

9. (Cram´er–Wold device) Let **X** and { **X** _n_ } be _k_ -dimensional r.v.s. Then 

**==> picture [260 x 14] intentionally omitted <==**

Proofs of these results can be found in Gut (2005) on pp. 247, 222, 223, 246, 227, 249, 238, 242, and 246, respectively. Some examples of the use of (4.67) were given in Section 1.1.3. 

⊖ _**Example 4.25**_ Let _Xi_ i _._ ∼i _._ d _._ N _(_ 2 _,_ 2 _)_ , _i_ = 1 _,_ 2 _, . . . ,_ with _Sn_ =[�] _[n] i_ =1 _[X][i]_[and] _[Q][n]_[=] � _ni_ =1 _[X] i_[2][.][Then][E][[] _[S][n]_[]][ =] _[ n]_[E][[] _[X]_[1][]][ =][ 2] _[n]_[and][E][[] _[Q][n]_[]][ =] _[ n]_[E][[] _[X]_ 1[2][]][ =] _[ n(]_[2][2][ +][ 2] _[)]_[ =][ 6] _[n]_[.][From] the SLLN applied to both the numerator and denominator of _Sn/Qn_ and using Slutsky’s theorem (4.65), 

**==> picture [200 x 24] intentionally omitted <==**

Now let _Xi_ i _._ ∼i _._ d _._ N _(_ 0 _,_ 1 _)_ . With _Kn_ =[�] _[n] i_ =1 _[X] i_[4][,][E][[] _[Q][n]_[]][ =] _[ n]_[E][[] _[X]_ 1[2][]][ =] _[ n]_[and][E][[] _[K][n]_[]][ =] _n_ E[ _X_ 1[4][]][ =][ 3] _[n]_[,][a][similar][application][of][the][SLLN][and][Slutsky’s][theorem][gives] 

**==> picture [138 x 24] intentionally omitted <==**

Finally, again with _Xi_ i _._ ∼i _._ d _._ N _(_ 0 _,_ 1 _)_ , lim _n_ →∞ _Qn/n_ = 1 and 

**==> picture [180 x 25] intentionally omitted <==**

**==> picture [360 x 15] intentionally omitted <==**

⊖ _**Example 4.26**_ Recall the construction of a Student’s _t_ random variable in Example I.9.7: if _G_ ∼ _N (_ 0 _,_ 1 _)_ independent of _Cn_ ∼ _χn_[2][,][then] _[T][n]_[:][=] _[ G/]_[√] _Cn/n_ ∼ _tn_ . From result (ii) of Example 2.3, _Cn_ = _d_[�] _ni_ =1 _[X][i]_[, where] _[ X][i]_ i _._ ∼i _._ d _. χ_ 1[2][, so that the WLLN implies] _p p_ that _Cn/n_ → E [ _X_ 1] = 1. Next, the result of Example 4.10 implies that √ _Cn/n_ → √1 = 1. Thus, applying Slutsky’s theorem (4.65) to _T_ and using the fact that, trivially, _d d G_ → N _(_ 0 _,_ 1 _)_ , we see that that _Tn_ → N _(_ 0 _,_ 1 _)_ . ■ 

All the relationships discussed above (or in the problems below) between the various methods of convergence are embodied in the following diagram, for a sequence { _Xn_ } and constant _c_ ∈ R. 

**==> picture [355 x 83] intentionally omitted <==**

**4.4 The central limit theorem** 157 

## **4.4 The central limit theorem** 

Although this may seem a paradox, all exact science is dominated by the idea of approximation. (Bertrand Russell) 

Recalling Example 1.9 in Section 1.1.3 and the fact that, for _Bi_ i _._ ∼i _._ d _._ Ber _(p)_ , _n n d i_ =1 _[B][i]_[∼][Bin] _[ (n, p)]_[,] we can conclude that, as _n_ →∞, _i_ =1 _[B][i]_ → ue ue N _(np, np(_ 1 − _p))_ . Similarly, Example 1.10 and result (i) of Example 2.3 imply that, if _Xi_ i _._ ∼i _._ d _._ Exp _(λ)_ , then, as _n_ →∞, ue _ni_ =1 _[X][i]_ → _d_ N _n/λ, n/λ_ 2 . This is interesting, for it says that, properly standardized, the sums of i.i.d. Bernoulli and the sums of i.i.d. exponential r.v.s converge to the same distribution. This fact behoves us to search for other r.v.s, or, better yet, necessary conditions in general, for which this holds. It turns out that it works for _any_ i.i.d. r.v.s _Xi_ with mean _µ_ and finite variance _σ_[2] . This fascinating limiting result is so theoretically important and central to much applied work that it is referred to as the _central limit theorem_ (CLT), a term coined by George P´olya in 1920. 

A common application of the CLT, usually adequately emphasized in introductory statistics courses, is that, for certain r.v.s, such as binomial, Poisson, and negative binomial, the c.d.f. at _x_ can be approximated by D ((x − _µ) /σ)_ , where _µ_ and _σ_[2] are the mean and variance, respectively. This is put to good use when constructing confidence intervals and tests of hypotheses. With modern computing power and more recent theoretical developments, the distribution of, say, a test statistic can often be accurately approximated without appeal to asymptotic arguments. Nevertheless, the use of asymptotics is ubiquitous in virtually all branches of statistical data analysis (not to mention probability theory), and so a basic understanding of its major concepts is crucial. 

Arguably more useful is that the i.i.d. assumption in the CLT can be relaxed to a certain extent. The ability to allow for certain forms of covariance between the _Xi_ is valuable for, among other things, the analysis of time series and other stochastic processes which evolve in space or time. Being able to relax the identical assumption 

in the CLT implies, for example, that the distribution of ue _ni_ =1 _[X][i]_[for] _[ X][i]_ ind∼ Bin _(ni, pi)_ or _ni_ =1 _[Y][i]_[for] _[Y][i]_ ind∼ NBin _(ri, pi)_ can be approximated, or even Xu _ni_ =1 _[X][i]_[+] _mi_ =1 _[Y][i]_[,] etc. All that is required is the mean and variance of the components in the sum. This justifies the normal approximation entertained in Problem I.6.7. 

One of the most fundamental applications of the CLT makes use of the fact that the distribution of the components need not be known, but only that they have finite variance. In many statistical models, the error term is assumed to be the accumulation of all other factors of possible influence that are not explicitly taken into account. As an example, the change in the closing price _Pt_ on day _t_ of a heavily traded stock consists of the buying and selling actions of thousands of market participants, many of them acting independently, but certainly not all with identical ‘trading inclinations’. Ironically in this example, empirical evidence shows that, even with the very large number of components that contribute to the change in the price of the financial asset, the daily returns, _(Pt_ +1 − _Pt ) /Pt_ , do not follow a normal distribution! There are, however, other limit theorems which can better accommodate this phenomenon – but we are getting ahead of ourselves (see Chapter 8 for more information). 

158 **Convergence concepts** 

We now outline the usual proof assuming that the m.g.f. of the _Xi_ exist. Let _Xi_ i _._ ∼i _._ d _._ � _µ, σ_[2][�] , i.e., { _Xi_ } is a sequence of i.i.d. r.v.s with common mean _µ_ and variance _σ_[2] , and let _Zi_ = _(Xi_ − _µ) /σ_ with common m.g.f. M _Z(t)_ , which exists for _t_ in a neighbourhood of zero. Let _Sn_ = _n_[−][1] _[/]_[2][ �] _[n] i_ =1 _[Z][i]_[=] _[ n]_[1] _[/]_[2] _Zn_ , where _Zn_ = _n_[−][1][ �] _[n] i_ =1 _[Z][i]_[.] As the _Zi_ are also i.i.d. M _Sn(t)_ =[�] M _Z_ � _tn_ −1 _/_ 2�� _n_ , and, from (1.3), 

**==> picture [308 x 30] intentionally omitted <==**

where _µ_[′] _k_[=][M] _[(k)] Z[(t)]_ ��� _t_ =0 with _µ_[′] 0[=][ 1,] _µ_[′] 1[=][ E][ [] _[Z][i]_[]][ =][ 0,] and _µ_[′] 2[=][ V] _[ (Z][i][)]_[ +] _(_ E [ _Zi_ ] _)_[2] = 1. As 

**==> picture [120 x 26] intentionally omitted <==**

for _p >_ 1, 

**==> picture [314 x 27] intentionally omitted <==**

Then, assuming the characterizing property of m.g.f.s, as discussed in Section 1.1.3, the result follows. (Problem 4.15 shows another method of proof.) Summarizing, 

**==> picture [292 x 39] intentionally omitted <==**

_d_ This can also be expressed informally as[�] _[n] i_ =1 _[X][i]_ → N � _nµ, nσ_[2][�] as _n_ →∞, but with the understanding that (4.69) is the correct statement. 

Although for many applications of interest, the CLT ‘kicks in’ quickly, i.e., it approximates quite accurately the random variable of interest, there are situations for which this will not be the case, particularly in the tails of the distribution. This is illustrated in the following example. 

- ⊖ _**Example 4.27**_ Consider the sum of i.i.d. Student’s _t_ r.v.s with 3 degrees of freedom. As the m.g.f. of each component does not exist, the previous proof does not apply, but a similar analysis can be applied to the c.f. Let _Xi_ i _._ ∼i _._ d _. t_ 3, each with E [ _X_ ] = 0, V _(X)_ = 3 _/ (_ 3 − 2 _)_ = 3 and c.f. 

**==> picture [152 x 14] intentionally omitted <==**

(see Johnson, Kotz and Balakrishnan, 1994, p. 367), which is real because _X_ is symmetric. The c.f. of the standardized sum _S_ = _S (n)_ = _(_ 3 _n)_[−][1] _[/]_[2][ �] _[n] i_ =1 _[X][i]_[is][then] 

**4.4 The central limit theorem** 159 

**==> picture [285 x 14] intentionally omitted <==**

or, with _m_ = _n_[−][1] _[/]_[2] , 

**==> picture [347 x 22] intentionally omitted <==**

which, for constant _t_ , approaches − _t_[2] _/_ 2 as _n_ →∞, which is the log of the c.f. of a standard normal random variable. A similar result holds for _t_ ≤ 0. 

The density of _S_ can be computed by applying (1.59) to (4.70); Figure 4.2 shows the density in the right tail region for _n_ = 1 _,_ 3 _,_ 5 _,_ 7 _,_ 9 _,_ 11, 40 and 100. As _n_ increases, the density indeed decreases in the tails, albeit extremely slowly. Even for _n_ = 100 the density in the tails is far closer to a _t_ 3 than a normal density, which is 2 _._ 1 × 10[−][32] at _x_ = 12. See also Problem 4.19. 

Nevertheless, the density where most of the mass lies is quite close to the normal for much smaller values of _n_ . Figure 4.3 shows, for _n_ = 5 _,_ 10 _,_ 20 and 100, the true density (dashed) and the standard normal (solid) along with a histogram (truncated at −6 and 6) based on 30 000 simulated replications. ■ 

**==> picture [207 x 173] intentionally omitted <==**

**----- Start of picture text -----**<br>
3 [x 10][−][5]<br>2<br>1<br>0<br>12 13 14 15 16 17 18 19 20<br>**----- End of picture text -----**<br>


**Figure 4.2** Density for scaled sums of _t(_ 3 _)_ r.v.s; the solid lines from top to bottom correspond to _n_ = 1, 3, 5, 7, 9, 11, 40 and 100 

- ⊖ _**Example 4.28**_ To illustrate a random variable which does not converge to a normal, consider Banach’s matchbox problem from Example I.4.13. For given _N_ , the p.m.f. of r.v. _K_ is 

**==> picture [255 x 28] intentionally omitted <==**

and interest centres on what happens as _N_ →∞. As _K_ is not a sum of _N_ r.v.s, the CLT is not applicable and the limiting form of the density is not obvious. Plots of the 

160 **Convergence concepts** 

**==> picture [360 x 285] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.5 0.5<br>0.45 0.45<br>0.4 0.4<br>0.35 0.35<br>0.3 0.3<br>0.25 0.25<br>0.2 0.2<br>0.15 0.15<br>0.1 0.1<br>0.05 0.05<br>0 0<br>−6 −4 −2 0 2 4 6 −6 −4 −2 0 2 4 6<br>0.45 0.45<br>0.4 0.4<br>0.35 0.35<br>0.3 0.3<br>0.25 0.25<br>0.2 0.2<br>0.15 0.15<br>0.1 0.1<br>0.05 0.05<br>0 0<br>−6 −4 −2 0 2 4 6 −6 −4 −2 0 2 4 6<br>**----- End of picture text -----**<br>


**Figure 4.3** True density of _S(n)_ (dashed) and standard normal (solid) for _n_ = 5 (top left), 10 (top right), 20 (bottom left) and 100 (bottom right). Histograms based on 30 000 simulated values of _S(n)_ 

mass function reveal that its shape resembles that of a half bell curve, particularly as _N_ grows. To illustrate, Figure 4.4 shows part of the exact mass function (solid lines) for _N_ = 50 and _N_ = 500 overlaid with the density of the scaled folded normal distribution 

**==> picture [288 x 28] intentionally omitted <==**

The choice of _c_ used in the plots is that obtained by equating E [ _X_ ] = _c_[√] 2 _/π_ with E [ _K_ ], where the latter was given in Problem I.4.13. For large _N_ , _c_ ≈ √2 _N_ −[√] _π/_ 2 or _c_ ≈ √2 _N_ . In addition, E � _X_[2][�] = _c_[2] . 

The absolute relative error of the density approximation, _ARE_ = _(E_ − _A) /E_ , where _E_ denotes the exact and _A_ the approximate density (4.72), appears to take the same shape for all _N_ . Figure 4.5 shows _ARE_ for _N_ -values 50, 500, 5000 and 50 000. It takes on a ‘W’ shape for lower values of _k_ and then continues to increase ‘without bound’ (for _N_ = 50, max _(ARE)_ = 10[7] , for _N_ = 500, max _(ARE)_ = 10[90] ). (An explanation for the poor accuracy as _k_ grows will be given below.) 

**4.4 The central limit theorem** 161 

**==> picture [356 x 123] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.09 0.025<br>0.08<br>0.07 0.02<br>0.06<br>0.015<br>0.05<br>0.04<br>0.01<br>0.03<br>0.02 0.005<br>0.01<br>0 0<br>0 5 10 15 20 25 30 0 20 40 60 80 100<br>**----- End of picture text -----**<br>


**Figure 4.4** The mass function _fk_ (solid) and approximate density _g (x_ ; _c)_ (dashed) for _N_ = 50 (left) and _N_ = 500 (right) 

**==> picture [358 x 269] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.7 0.14<br>0.6 0.12<br>0.5 0.1<br>0.4 0.08<br>0.3 0.06<br>0.2 0.04<br>0.1 0.02<br>0 0<br>0 5 10 15 20 25 30 0 20 40 60 80 100<br>0.06 0.01<br>0.05<br>0.008<br>0.04<br>0.006<br>0.03<br>0.004<br>0.02<br>0.002<br>0.01<br>0 0<br>0 50 100 150 200 250 300 350 0 200 400 600 800 1000<br>**----- End of picture text -----**<br>


**Figure 4.5** The absolute relative error of the density approximation for _N_ = 50 (top left), _N_ = 500 (top right), _N_ = 5000 (bottom left) and _N_ = 50 000 (bottom right) 

To see that the density _g (x_ ; _c)_ is indeed the limiting form of (4.71) as _N_ →∞, begin with Stirling’s formula, which yields 

**==> picture [72 x 26] intentionally omitted <==**

162 **Convergence concepts** 

so that 

**==> picture [90 x 24] intentionally omitted <==**

**==> picture [107 x 10] intentionally omitted <==**

**==> picture [210 x 27] intentionally omitted <==**

Then, similar to a method to show the CLT for binomial random variables (see _N_ −1 Feller, 1968), expand the log of _N_ −1 _/_ 2[in][a][Taylor][series][and][drop][the][higher-order] terms to obtain 

**==> picture [299 x 63] intentionally omitted <==**

or 

**==> picture [268 x 83] intentionally omitted <==**

Similarly for _k_ = 3, from (I.4.22), 

and, with 

**==> picture [275 x 25] intentionally omitted <==**

**==> picture [266 x 64] intentionally omitted <==**

The form for general _k_ is now straightforward: with the factor in (I.4.22) expressible as 

**==> picture [135 x 26] intentionally omitted <==**

**4.5 Problems** 163 

it follows that 

**==> picture [358 x 245] intentionally omitted <==**

and 

is established. As a check, 

so that, as _N_ →∞, V _(K)_ ≈ 2 _N_ − 4 _N/π_ = _(_ 2 − 4 _/π) N_ , as in (I.4.60). 

Finally, note that the second approximation in (4.73) breaks down for _k_ relatively large, so that the density approximation will fail in the right tail. This explains the results in Figure 4.5. ■ 

## **4.5 Problems** 

Most of the important things in the world have been accomplished by people who have kept on trying when there seemed to be no help at all. 

**==> picture [67 x 10] intentionally omitted <==**

(Vernon Law) 

**4.1.** Show that 

**==> picture [116 x 28] intentionally omitted <==**

**4.2.** Using H¨older’s inequality, prove Lyapunov’s inequality. 

**4.3.** ⋆ Verify (4.14) and (4.15). 

164 **Convergence concepts** 

- **4.4.** ⋆ With _Xi_ ∼ Ber _(p)_ , show Pr � _Xn_ ≥ _c_ � ≤ exp _(nK (c))_ , _p_ ≤ _c <_ 1, where 

**==> picture [164 x 10] intentionally omitted <==**

with _q_ := 1 − _p_ and _d_ := 1 − _c_ . 

- **4.5.** Find the Chernoff bound when _Xi_ i _._ ∼i _._ d _._ Poi _(λ)_ , and specify for which values of _c_ the bound is valid. 

- _p p_ 

- **4.6.** ⋆ Assume _Xn_ → _X_ and _Xn_ → _Y_ . Show that (i) Pr _(X_ = _Y)_ = 1 and (ii) as _p_ 

- _n, m_ →∞, _Xn_ − _Xm_ → 0. Hint: Use a result in Example 4.12. 

- **4.7.** Show that, for a set of nonnegative r.v.s _Y_ 1 _, . . . , Yk_ , for any _ϵ >_ 0, 

**==> picture [246 x 38] intentionally omitted <==**

- **4.8.** ⋆ Show (4.49), i.e., with **X** _n_ = _(Xn_ 1 _, Xn_ 2 _, . . . , Xnk)_ , _n_ = 1 _,_ 2 _, . . . ,_ and **X** = _p p_ 

- _(X_ 1 _, X_ 2 _, . . . , Xk)_ , **X** _n_ → **X** ⇔ _Xnj_ → _Xj_ , _j_ = 1 _,_ 2 _, . . . , k_ . Hint: Recall from (I.A.9) that the norm of vector **z** = _(z_ 1 _, . . . , zm)_ ∈ R _[m]_ is ∥ **z** ∥= � _z_ 1[2][+ · · · +] _[ z] m_[2][.][It][is][easy][to][verify][(as][was][done][in][the][proof][of][(I.A.140),][that,] for vector **z** = _(z_ 1 _, . . . , zm)_ ∈ R _[m]_ , 

**==> picture [196 x 9] intentionally omitted <==**

- **4.9.** ⋆ First, show that, if { _Xn_ } converges in _r_ -mean, then the limiting random _r r_ 

- variable is unique, i.e., assume _Xn_ → _X_ and _Xn_ → _Y_ and show that Pr _(X_ = _r r_ 

- _Y)_ = 1. Hint: Use (4.4). Second, show that, if _Xn_ → _X_ and _Yn_ → _Y_ , then _Xn_ + _r_ 

- _Yn_ → _X_ + _Y_ . 

- **4.10.** ⋆ As in Gut (2005, p. 203), the sequence { _Xn_ } is said to _converge completely c.c._ 

- to r.v. _X_ (i.e., _Xn_ → _X_ ) iff, for all _ϵ >_ 0, 

**==> picture [225 x 30] intentionally omitted <==**

Prove that, for { _Xn_ } with the _Xn_ not necessarily independent, 

**==> picture [225 x 12] intentionally omitted <==**

Prove also, for constant _c_ and _Xn_ independent r.v.s, that 

**==> picture [297 x 13] intentionally omitted <==**

_c.c._ Why is it not possible to extend (4.77) to _Xn_ → _X_ instead of using a degenerate random variable? 

**4.5 Problems** 165 

- **4.11.** In Example 4.12, with _A_ = {| _dX_ | _> ϵ/_ 2}, _B_ = {| _dY_ | _> ϵ/_ 2}, and _C_ = {| _dX_ | + | _dY_ | _> ϵ_ }, show algebraically that _C_ implies _A_ ∪ _B_ . 

- **4.12.** Recall the construction of an F _(n_ 1 _, n_ 2 _)_ random variable in Example I.9.8: if ind 

- _Xi_ ∼ _χn_[2] _i_[,][then] _[F][n]_ 1 _[,n]_ 2[=] _[ (X]_[1] _[/n]_[1] _[) / (X]_[2] _[/n]_[2] _[)]_[ ∼][F] _[ (n]_[1] _[, n]_[2] _[)]_[.][Show][that,][as] _[n]_[2][→] ∞, 

**==> picture [70 x 17] intentionally omitted <==**

- **4.13.** ⋆⋆ Let _X_ 1 _, X_ 2 _, . . ._ , be i.i.d. Bernoulli random variables with 

**==> picture [154 x 10] intentionally omitted <==**

_i_ ≥ 1 and let _L_ 1, _L_ 2, _. . ._ etc. As an example, for the sequence 1110110010 · · ·, _L_ 1 = 3, _L_ 2 = 1, _L_ 3 = 2, _L_ 4 = 2, _L_ 5 = 1, etc. It follows that the _Li_ are i.i.d. random variables. 

   - **(a)** Assume _p_ = 1 _/_ 2. What is the distribution of _L_ 1? 

   - **(b)** Calculate the distribution of _L_ 1 for any _p_ , 0 _< p <_ 1. 

   - **(c)** It is of interest to find the distribution of the number of runs, _K_ , in the first _n_ observed values of _X_ . First argue why the relation Pr _(K > m)_ = _m_ 

   - Pr �� _i_ =1 _[L][i][< n]_ � is valid. Then approximate Pr _(K >_ 55 _)_ using the central limit theorem with _n_ = 100 and _p_ = 1 _/_ 2. 

   - **(d)** Let _Mn_ denote the maximum length of the runs in the first _n_ observed values of _X_ . An expression for the c.d.f. of _Mn_ is straightforward if we condition on the number of runs. For example, assume that there are exactly 50 runs and compute Pr _(Mn_ ≤ 6 _)_ for _p_ = 1 _/_ 2.[3] 

- **4.14.** ⋆ A coin with probability _p_ of ‘heads’ will be tossed _n_ times. We want the smallest value _n_ such that Pr _(_ | _p_ ˆ − _p_ | _< ϵ_ 1 _)_ ≥ 1 − _ϵ_ 2, for some _ϵ_ 1 _>_ 0 and _ϵ_ 2 _>_ 0. In terms of the c.d.f. of the binomial, _F (x_ ; _n, p)_ , and the standard normal, _�(x)_ , give (possibly implicit) expressions for _n_ : 

   - **(a)** using the CLT without continuity correction; 

   - **(b)** using the CLT with continuity correction; 

   - **(c)** exactly. 

- **4.15.** Recall the proof of the CLT. An alternative proof uses K _Sn(t)_ = ln M _Sn(t)_ and shows that lim _n_ →∞ K _Sn(t)_ = _t_[2] _/_ 2. Use this method to derive the CLT. Hint: Apply l’Hˆopital’s rule twice. (Tardiff, 1981) 

> 3 Notice that this calculation does not use _n_ . With more work, one could compute the c.d.f. of _Mn_ via (I.8.16), i.e., as a sum of conditional (on the number of runs) probabilities, weighted by the probability of a total number of runs, as given in Section I.6.3. The latter requires, however, knowing (i.e., conditioning on) the total number of successes and failures. This, in turn, could also be used to compute the c.d.f. of _Mn_ via a nested use of (I.8.16), so that only specification of _n_ and _p_ is required. 

166 **Convergence concepts** 

- **4.16.** ⋆ From the CLT, a binomial random variable _X_ with _n_ trials and success probability _p_ can be asymptotically expressed as _Y_ ∼ N _(np, npq)_ , _q_ = 1 − _p_ . For finite samples, the ‘continuity correction’ 

**==> picture [235 x 28] intentionally omitted <==**

can be applied. 

Let _X_ ∼ Bin _(_ 20 _,_ 0 _._ 05 _)_ . 

- **(a)** Calculate the percentage error of approximating Pr _(X >_ 3 _)_ using the Poisson and the normal approximation, the latter both with and without continuity correction. 

- **(b)** Using a computer, calculate the optimal continuity correction value _ν_ = _ν (n, p)_ such that 

**==> picture [86 x 26] intentionally omitted <==**

is as accurate as possible. 

- **4.17.** ⋆ Augment Problem 4.16 using the usual Chebyshev inequality, the one-sided Chebyshev inequality, and Chernoff’s bound. Optionally apply the saddlepoint approximation developed later in Example 5.4. 

- **4.18.** ⋆ A bank employee is responsible for making sacks of coins, _n_ coins per sack. However, in each sack, she puts _m_ fake coins, _m < n_ , and gives the rest to charity. Her boss suspects something and checks a single random coin from each of _n_ bags. Let _Xn_ be the number of fake coins found. 

   - **(a)** What is Pr _(Xn_ = 0 _)_ ? What is it as _n_ →∞? 

   - **(b)** What is the p.d.f. and expected value of _Xn_ ? 

   - **(c)** Evaluate Pr _(Xn_ = E [ _Xn_ ] _)_ for _m_ = 1 and _m_ = 2. 

   - **(d)** Calculate the limiting values as _n_ →∞ in part ( **c** ). 

   - **(e)** In part ( **c** ), using Stirling’s approximation, find _n_ such that Pr _(Xn_ = _m)_ is close to _α_ = 0 _._ 05, for _m_ = � 10 _n_ �, where [ _a_ ] denotes the integer portion of _a_ . 

   - **(f)** Repeat part ( **e** ) using both the Poisson and Stirling approximations _together_ . 

- **4.19.** In Example 4.27, _Xi_ i _._ ∼i _._ d _. t_ 3 and _S_ = _S (n)_ = _(_ 3 _n)_[−][1] _[/]_[2][ �] _[n] i_ =1 _[X][i]_[.][We][would][like] to use simulation to confirm the appearance of the p.d.f. of _S_ . For _n_ = 40 and a grid of _x_ -values between 2.5 and 4.5, simulate 20 000 realizations of _S_ and plot their kernel density, overlaid with the true density computed by inverting the c.f., 

**4.5 Problems** 167 

**==> picture [206 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
x 10 [−][3]<br>kernel<br>14 true<br>normal<br>12<br>10<br>8<br>6<br>4<br>2<br>2.5 3 3.5 4 4.5<br>**----- End of picture text -----**<br>


**Figure 4.6** Kernel density of 20 000 simulations of _S_ (solid curve), true density of _S_ (dashed) and standard normal density (dash-dotted) 

and the standard normal distribution. The resulting plot should look something that in Figure 4.6, showing that the calculation of the true density of _S_ is indeed accurate, and that _S_ , even with _n_ = 40, still has much fatter tails than the normal distribution. 

## _**5**_ 

## **Saddlepoint approximations** 

Any advanced technology is indistinguishable from magic. 

(Arthur C. Clarke) 

For many situations occurring in statistics, the distribution of a random variable _X_ arising from a function of other random variables, or as a test statistic or parameter estimate, is either unknown or is algebraically intractable. Recalling the central limit theorem, if _X_ can be represented as a sum of _n_ (usually independent) r.v.s with finite variance, then, as _n_ increases, the normal distribution is a valid candidate for approximating _fX_ and _FX_ . 

The normal approximation tend to be adequate near the mean of _X_ , but typically breaks down as one moves into the tails. To see this, consider the following two examples. Let _X_ ∼ _t (ν)_ , the Student’s _t_ distribution with _ν >_ 2 degrees of freedom. Recalling its variance from (I.7.46), its c.d.f. can be approximated by that of _Y_ ∼ N _(_ 0 _, ν/ (ν_ − 2 _))_ . Figure 5.1(a) shows the RPE of the approximation for _ν_ = 6; it is zero at the mean, while it increases without bound as | _x_ | increases. 

Now let _X_ ∼ _χ_[2] _(ν)_ , a chi-square r.v. with _ν >_ 0 degrees of freedom. Its distribution is approximated by that of _Y_ ∼ N _(ν,_ 2 _ν)_ . Figure 5.1(b) shows the associated c.d.f. percentage error for _ν_ = 6. As _Y_ is not symmetric, the error is not zero at the mean. Also, because of the truncated true left tail, the percentage error will blow up as _x_ moves towards zero. It also increases without bound as _x_ increases. 

Another illustration of the inaccuracy of the normal approximation was given in Problem I.6.7, where interest centred on the sum of three independent negative binomial random variables with different success probabilities. The exact p.m.f. was calculated by straightforward application of the convolution formula, but, in general, as the number of components in the sum increases, the computation becomes slower and slower. The method of approximation developed in this chapter is applicable to this case (see Example 5.3 and Problem 5.4), and, like the normal approximation, does not become any more complicated as the number of negative binomial components in the sum increases, but – as will be seen – is vastly more accurate. 

Several results in this chapter will be stated without proof. In addition to the original articles we mention, several surveys, textbook chapters, and monographs on the subject 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

170 **Saddlepoint approximations** 

**==> picture [360 x 272] intentionally omitted <==**

**----- Start of picture text -----**<br>
100 70<br>80 60<br>60 50<br>40 40<br>20 30<br>0 20<br>−20 10<br>−40 0<br>−60 −10<br>−80 −20<br>−100 yWS −30<br>−4 −3 −2 −1 0 1 2 3 4 2 4 6 8 10 12 14<br>(a) (b)<br>Figure 5.1 Relative percentage error, defined as 100  ( Approx − − True ) /  min  ( True ,  1 − − True ) ,<br>(a) for the normal approximation to the t ( 6 ) c.d.f., (b) for χ [[2]] ( 6 )<br>are available, including Barndorff-Nielsen and Cox (1989), Field and Ronchetti (1990),<br>Jensen (1995), Reid (1988, 1996, 1997), Kolassa (1997), Pace and Salvan (1997), and<br>Butler (2007).<br>We begin with a detailed exposition of the univariate case in Section 5.1, cover<br>some aspects of the multivariate case in Section 5.2, and provide an introduction to<br>the hypergeometric functions 1 F 1 and 2 F 1 in Section 5.3, which are needed in several<br>exercises and later chapters.<br>**----- End of picture text -----**<br>


**Figure 5.1** Relative percentage error, defined as 100 _(_ Approx − − True _) /_ min _(_ True _,_ 1 − − True _)_ , (a) for the normal approximation to the _t (_ 6 _)_ c.d.f., (b) for _χ_[[2]] _(_ 6 _)_ are available, including Barndorff-Nielsen and Cox (1989), Field and Ronchetti (1990), Jensen (1995), Reid (1988, 1996, 1997), Kolassa (1997), Pace and Salvan (1997), and Butler (2007). 

## **5.1 Univariate** 

## **5.1.1 Density saddlepoint approximation** 

A modern mathematical proof is not very different from a modern machine, or a modern test setup: the simple fundamental principles are hidden and almost invisible under a mass of technical details. (Hermann Weyl) 

With the above quote in mind, we provide only a simple, informal derivation of the density saddlepoint approximation, and refer the reader to the aforementioned texts, particularly Butler (2007), for more formal derivations and much deeper insight into the nature and quality of the approximation. 

The basis of this method is to overcome the inadequacy of the normal approximation in the tails by ‘tilting’ the random variable of interest in such a way that the normal approximation is evaluated at a point near the mean. Let _X_ be a r.v. with p.d.f. or p.m.f. _fX_ and m.g.f. M _X_ existing in a neighbourhood _U_ around zero. From (1.9), the mean and variance of _X_ can be expressed as K _X_[′] _[(]_[0] _[)]_[and][K] _X_[ ′′] _[(]_[0] _[)]_[,][respectively,][where] K _X(s)_ = ln M _X(s)_ is the c.g.f. of _X_ at _s_ ∈ _U_ . If _Ts_ is an r.v. having density 

**==> picture [230 x 25] intentionally omitted <==**

**5.1 Univariate** 171 

for some _s_ ∈ _U_ , then _Ts_ is referred to as an _exponentially tilted_ random variable. Notice that its density integrates to one. Its m.g.f. and c.g.f. are easily seen to be 

**==> picture [228 x 24] intentionally omitted <==**

so that E [ _Ts_ ] = K _T_[′] _[(]_[0] _[)]_[ =][ K] _X_[ ′] _[(s)]_[and][ V] _[ (T][s][)]_[ =][ K] _X_[ ′′] _[(s)]_[. Let] _[ s]_[0][∈] _[U]_[. Now consider using] the normal distribution to approximate the true distribution of _Ts_ 0; it must have mean _x_ 0 := K _X_[′] _[(s]_[0] _[)]_[ and variance] _[ v]_[0][:][=][ K] _X_[ ′′] _[(s]_[0] _[)]_[, and is thus given by] _[ x]_[�→] _[φ (x]_[;] _[ x]_[0] _[, v]_[0] _[)]_[, where] _φ_ is the normal p.d.f. Use of (5.1) then yields an approximation for _fX_ as 

**==> picture [332 x 25] intentionally omitted <==**

The accuracy of this approximation to _fX_ , for a _x_ , depends crucially on the choice of _s_ 0. We know that, in general, the normal approximation to the distribution of an r.v. _X_ is accurate near the mean of _X_ , but degrades in the tails. As such, we are motivated to choose an _s_ 0 such that _x_ is close to the mean of the tilted distribution. In particular, we would like to find a value _s_ ˆ such that 

**==> picture [205 x 12] intentionally omitted <==**

for which it can be shown that a unique solution exists when _s_ ˆ is restricted to _U_ , the convergence strip of the m.g.f. of _X_ . The normal density approximation to the tilted r.v. with mean _x_ at the point _x_ is then _φ_ � _x_ ; K _X_[′] _[(][s) ,]_[ˆ][ K] _X_[ ′′] _[(][s)]_[ˆ] �, and the approximation for _fX_ simplifies to 

**==> picture [302 x 40] intentionally omitted <==**

Approximation _f_ ˆ _X_ is referred to as the _(first-order) saddlepoint approximation_ ˆ ˆ (s.p.a.) to _fX_ , where _s_ = _s (x)_ is the solution to the _saddlepoint equation_ and is referred to as the _saddlepoint_ at _x_ . It is valid for all values of _x_ in the interior of the support of _X_ ; for example, if _X_ follows a gamma distribution, then the s.p.a. is valid only for _x >_ 0, and if _X_ ∼ Bin _(n, p)_ , then the s.p.a. is valid for _x_ = 1 _,_ 2 _, . . . , n_ − 1. 

It is important to emphasize the aforementioned fact that there always exists a unique root to the saddlepoint equation when _s_ ˆ is restricted to the convergence strip of the m.g.f. of _X_ . Numerically speaking, for a variety of practical problems in which the s.p.a. has been implemented, only very close to the borders of the support of _X_ do numerical problems arise in solving the saddlepoint equation. Of course, no problems arise if a closed-form expression for _s_ ˆ is obtainable, as occurs in some simple examples below and in the important context of the noncentral distributions detailed in Chapter 10. 

The saddlepoint method of approximation is attributed to Daniels (1954), though, via its similarity to the _Laplace method_ of approximation, there is evidence that the idea can be traced back to Georg Bernhard Riemann (see the discussion and references in Kass, 1988, p. 235; and also Tierney, 1988). 

172 **Saddlepoint approximations** 

We now illustrate the application of (5.3) using some simple examples for which exact results are available. 

- ⊚ _**Example 5.1**_ Let _X_ ∼ Gam _(a, b)_ with _fX_ = _b[a] x[a]_[−][1] e[−] _[xb]_ I _(_ 0 _,_ ∞ _) (x) / �(a)_ and m.g.f. M _X(s)_ =[�] _b_ − _[b] s_ � _a_ (see Example 1.5). It is easy to verify that the tilted r.v. _T_ is also gamma distributed, though we do not need to calculate it explicitly. We require the solution to the saddlepoint equation _x_ = K _X_[′] _[(][s)]_[ˆ][ =] _[ a/ (b]_[ −] _[s)]_[ˆ][, which is][available as the] ˆ 

- closed-form expression _s_ = _b_ − _a/x_ , valid for _x >_ 0 (which corresponds to the interior of the support of _X_ ). Substituting this into (5.3) and simplifying yields 

**==> picture [269 x 26] intentionally omitted <==**

Approximation _f_[ˆ] _X_ has exactly the same kernel as _fX_ ; both constant terms contain term _b[a]_ ; and, recalling that Stirling’s approximation to _n_ ! is _(_ 2 _π)_[1] _[/]_[2] _n[n]_[+][1] _[/]_[2] e[−] _[n]_ , we see that 

**==> picture [85 x 27] intentionally omitted <==**

where ≈ means that the ratio of the l.h.s. and the r.h.s. converges to one as _a_ →∞. 

Thus, the saddlepoint approximation to the gamma density will be extremely accurate for all _x_ and values of _a_ not too small. As _a_ increases, the relative accuracy increases. This is quite plausible, recalling that _X_ =[�] _[a] i_ =1 _[E][i]_[∼][Gam] _[ (a, b)]_[,][where] _Ei_ i _._ ∼i _._ d _._ Exp _(b)_ ; as _a_ increases, the accuracy of the normal approximation to _X_ via the CLT increases. ■ 

The s.p.a. (5.3) will not, in general, integrate to one, although it will usually not be far off. It will often be possible to renormalize it, i.e., 

**==> picture [235 x 41] intentionally omitted <==**

which is a proper density. In Example 5.1, the renormalized density _f_ ˆ _X_ is exactly equal to _fX_ . 

- ind 

- ⊖ _**Example 5.2**_ Let _Xi_ ∼ Gam _(ai, bi)_ , _i_ = 1 _,_ 2, and _Q_ = _X_ 1 + _X_ 2. If the _ai_ are integer values, then (2.15) can be used. Otherwise, the convolution formula (2.7), or 

**==> picture [154 x 25] intentionally omitted <==**

can be used to exactly evaluate the p.d.f., although this will be relatively slow, as it involves numeric integration for each point of the density. For the s.p.a., the m.g.f. is 

**==> picture [358 x 26] intentionally omitted <==**

**5.1 Univariate** 173 

and straightforward computation yields 

**==> picture [277 x 22] intentionally omitted <==**

The saddlepoint equation is, for a fixed _q_ , K _Q_[′] _[(t)]_[ =] _[ q]_[, or] _[ t]_[2] _[A]_[ +] _[ tB]_[ +] _[ C]_[=][ 0, where] 

**==> picture [121 x 45] intentionally omitted <==**

The two solutions are � − _B_ ± √ _B_[2] − 4 _AC_ � _/ (_ 2 _A)_ , denoted _t_ − and _t_ +, both of which are real.[1] For a given set of parameter values _q, a_ 1 _, b_ 1 _, a_ 2 _, b_ 2, only one of the two roots _t_ − and _t_ + can be in _U_ , the convergence strip of _Q_ , because we know that, in general, there exists a unique solution to the saddlepoint equation which lies in _U_ . If _b_ 1 = _b_ 2 =: _b_ , then it is easy to verify that _t_ + = _b_ ∈ _/ U_ , so that _t_ − must be the root. Computation with several sets of parameter values suggests that _t_ − is always the correct root (the reader is invited to prove this algebraically), so that 

**==> picture [133 x 23] intentionally omitted <==**

and the s.p.a. for _fQ_ is expressible in closed form. ■ 

⊖ _**Example 5.3**_ (Example 2.8 cont.) We return to the occupancy distribution, whereby _Yk_ is the number of cereal boxes to purchase in order to get at least one of _k_ different prizes, 2 ≤ _k_ ≤ _r_ , and _r_ is the total number of different prizes available. From the ind decomposition _Yk_ =[�] _[k] i_ =[−] 0[1] _[G][i]_[, with] _[ G][i]_ ∼ Geo _(pi)_ , the c.f. is simple, and was inverted in Example 2.8 to get the p.m.f. of _Yk_ . 

We now consider the saddlepoint approximation. From the m.g.f. (2.6), the c.g.f. is easily seen to be 

**==> picture [183 x 32] intentionally omitted <==**

> 1 That both roots are real follows because if both were complex, the saddlepoint would not exist. Another way of seeing this is as follows. Let 

**==> picture [247 x 25] intentionally omitted <==**

with _α >_ 0, so that _D_ could be negative when _q_ lies between the two roots of _D_ , or, as _q >_ 0, when 

**==> picture [124 x 15] intentionally omitted <==**

But, as _β_[2] − 4 _αγ_ = −16 _a_ 1 _a_ 2 _(b_ 2 − _b_ 1 _)_[2] _<_ 0, we see that both roots of _D_ are complex, i.e., that _D >_ 0. 

174 **Saddlepoint approximations** 

from which the saddlepoint equation is 

**==> picture [134 x 31] intentionally omitted <==**

which needs to be solved numerically in general. Convergence of the m.g.f. requires 1 − _qi_ e _[t] >_ 0 for each _i_ or 1 − max � _qie[t]_[�] _>_ 0 or 

**==> picture [178 x 10] intentionally omitted <==**

Next, a simple computation reveals that 

**==> picture [108 x 31] intentionally omitted <==**

so that (5.3) is straightforward to calculate for ordinates in the interior of the support, i.e., _y_ = _k_ + 1 _, k_ + 2 _, . . ._ . The program in Listing 5.1 computes the s.p.a., and Figure 5.2 shows the exact and s.p.a. p.m.f. for _k_ = _r_ = 20, and the RPE, given by 100 × _(_ s.p.a. − exact _) /_ exact. Figure 5.3 is similar, but with _k_ = 15. In both cases, the s.p.a. is highly accurate over the whole (interior of the) support. 

function pdf = occupancyspa(yvec,r,k) ivec=0:(k-1); pvec=(r-ivec)/r; yl=length(yvec); pdf=zeros(yl,1); for loop=1:yl y=yvec(loop); shat = occspe(y,pvec); qet=(1-pvec)*exp(shat); - Ks=k*shat+sum(log(pvec)) sum(log(1-qet)); Kpp = sum(qet./(1-qet).^2); pdf(loop) = exp(Ks-y*shat) / sqrt(2*pi*Kpp); end function spe=occspe(y,pvec) q=1-pvec; opt=optimset(’Display’,’none’,’TolX’,1e-6); uplim = -log(max(q)); lolim = -1e1; spe=fzero(@speeq,[lolim,0.9999*uplim],opt,q,y); function dd=speeq(t,q,y) k=length(q); et=exp(t); kp = k+et*sum(q./(1-q*et)); dd = y-kp; 

**Program Listing 5.1** Computes the p.m.f. s.p.a. of _Yk_ for a vector of values of _y_ (yvec). The lower limit for the saddlepoint, lolim, was arbitrarily chosen (and is really −∞), and might need to be changed for other _k_ and _r_ 

## _**Remarks**_ **:** 

**(a)** The degenerate case _k_ = 1 corresponds to _p_ 0 = 1, or _Y_ 1 ≡ 1, and the saddlepoint solution 

**==> picture [67 x 25] intentionally omitted <==**

is not valid. But _Y_ 1 = 1 is not in the interior of the support, where the saddlepoint is not defined. 

**5.1 Univariate** 175 

**==> picture [358 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
9<br>0.02<br>8<br>0.018<br>7<br>0.016<br>6<br>0.014<br>5<br>0.012<br>4<br>0.01 3<br>0.008 2<br>0.006 1<br>0.004 0<br>0.002 −1<br>0 −2<br>50 100 150 200 250 50 100 150 200 250<br>**----- End of picture text -----**<br>


**Figure 5.2** Exact (solid) and s.p.a. (dashed) of the p.m.f. of _Yk_ with _k_ = _r_ = 20 (left) and the s.p.a. relative percentage error (right) 

**==> picture [358 x 157] intentionally omitted <==**

**----- Start of picture text -----**<br>
10<br>0.08<br>8<br>0.07<br>0.06 6<br>0.05<br>4<br>0.04<br>0.03 2<br>0.02<br>0<br>0.01<br>0 −2<br>15 20 25 30 35 40 45 50 15 20 25 30 35 40 45 50<br>Figure 5.3 Same as Figure 5.2, but with r = 20 and k = 15<br>**----- End of picture text -----**<br>


**(b)** The accuracy of the s.p.a. in this example can be increased without much more work: (5.10) below gives a higher-order s.p.a. expansion, which the reader is encouraged to use and compare. 

**(c)** Kuonen (2000) has also looked at the use of the s.p.a. in this context, where further detail can be found. ■ 

## **5.1.2 Saddlepoint approximation to the c.d.f.** 

The approximate c.d.f. of the r.v. _X_ could be obtained by numerically integrating _f_[ˆ] or _f_ ˆ . However, in a celebrated paper, Lugannani and Rice (1980) derived a simple expression for the s.p.a. to the c.d.f. of _X_ , given by 

**==> picture [302 x 38] intentionally omitted <==**

176 **Saddlepoint approximations** 

where _FX_ � _x_[−][�] = Pr _(X < x)_ (strict inequality), _�_ and _φ_ are the c.d.f. and p.d.f. of the standard normal distribution respectively, 

**==> picture [288 x 27] intentionally omitted <==**

and 

**==> picture [288 x 44] intentionally omitted <==**

## _**Remarks**_ **:** 

**(a)** It is important to keep in mind that (5.6) is an approximation to Pr _(X < x)_ and not _FX(x)_ = Pr _(X_ ≤ _x)_ . This is, of course, only relevant when _X_ is discrete. There are other expressions for the c.d.f. approximation in the discrete case, and these exhibit different accuracies depending on the distribution of _X_ and choice of _x_ ; see Butler (2007) for a very detailed and accessible discussion. 

**(b)** If _x_ = E [ _X_ ], then K _X_[′] _[(]_[0] _[)]_[ =][ E][ [] _[X]_[]][and] _[s]_[ˆ][=][ 0][is][the][saddlepoint][for][E][ [] _[X]_[].][Thus,][at] ˆ the mean, K _X(_ 0 _)_ = 0, so that _w_ = 0, rendering _F_[ˆ] in (5.6) useless. This singularity is removable, however, and can be shown to be 

**==> picture [254 x 28] intentionally omitted <==**

For practical use, it is numerically wiser to use linear interpolation based on the s.p.a. to E [ _X_ ] ± _ϵ_ , where _ϵ_ is chosen small enough to ensure high accuracy, but large enough to ensure numerical stability of (5.7) and (5.6). 

**(c)** Approximation (5.6) could be used in conjunction with Example 5.1 to deliver an accurate approximation to the incomplete gamma function _γ (x, a)_ , discussed in Section I.1.5. ■ 

⊖ _**Example 5.4**_ (Binomial s.p.a.) Let _X_ ∼ Bin _(n, p)_ , so that, with _q_ = 1 − _p_ , M _X(s)_ = _(q_ + _p_ e _[s] )[n]_ , as was shown in Problem 1.4. With 

**==> picture [172 x 24] intentionally omitted <==**

we get the closed-form solution for _s_ ˆ as 

**==> picture [138 x 26] intentionally omitted <==**

where _m_ = _n_ − _x_ . Also, 

K _X(s)_ ˆ = _n (_ ln _n_ + ln _q_ − ln _m)_ and K _X_[′′] _[(s)]_[ =] _[ np]_[e] _[s][q]_ � _q_ + _p_ e _[s]_[�][−][2] _,_ 

**5.1 Univariate** 177 

so that K _X_[′′] _[(][s)]_[ˆ][ =] _[ xm/n]_[.][The][s.p.a.][density][(5.3)][simplifies][to] 

**==> picture [319 x 58] intentionally omitted <==**

where the hatted quantity is Stirling’s formula applied to each factorial, i.e., 

**==> picture [241 x 63] intentionally omitted <==**

It is quite remarkable that the form of (5.9) is so close to the true mass function. For the c.d.f., with 

**==> picture [132 x 25] intentionally omitted <==**

and using the fact that ln _(_ · _)_ is monotonic, 

**==> picture [318 x 126] intentionally omitted <==**

because 

**==> picture [161 x 11] intentionally omitted <==**

so that (5.6) is readily computable. 

_**Remark**_ **:** Of course, the value of this example is not in offering an approximation to the p.m.f. or c.d.f. of a binomially distributed random variable, for which readily computed exact expressions exist (although the c.d.f. approximation will indeed be much faster than an exact calculation for large _n_ ), but rather to further demonstrate the mechanics of the saddlepoint procedure and the high accuracy of the approximation, as is evident from (5.9). Moreover, this hints at the possible high accuracy of the s.p.a. when working with _sums_ of independent binomial r.v.s, which involve only a simple generalization of the above results (though the saddlepoint is no longer available as a closed-form solution). The reader is encouraged to investigate this case, and compare the accuracy to the exact results obtained via c.f. inversion developed in Example 2.7.■ 

178 **Saddlepoint approximations** 

Expression (5.3) is the leading term in an asymptotic expansion; the second-order approximation is given by (see Daniels, 1987) 

**==> picture [259 x 38] intentionally omitted <==**

where 

**==> picture [72 x 31] intentionally omitted <==**

Similarly, 

**==> picture [337 x 38] intentionally omitted <==**

for _x_ ̸= E [ _X_ ]. As with the first-order approximation (5.6), linear interpolation around _x_ = E [ _X_ ] is most effective for obtaining the continuity point of the approximation at the mean of _X_ . 

We next present several examples in which an exact solution would be more challenging and/or computationally more intensive than the saddlepoint approximation. 

⊖ _**Example 5.5**_ (Differences of Poisson means) Let _Xi_ i _._ ∼i _._ d _._ Poi _(λ_ 1 _)_ , _i_ = 1 _, . . . , n_ 1 i _._ i _._ d _._ independent of _Yi_ ∼ Poi _(λ_ 2 _)_ , _i_ = 1 _, . . . , n_ 2. From (1.11), M _Xi(s)_ = exp _(λ_ 1 _(_ e _[s]_ − 1 _))_ , from which it follows that the m.g.f. of _X_ − _Y_ is 

**==> picture [248 x 14] intentionally omitted <==**

implying K _X_[′] − _Y[(s)]_[ =] _[ λ]_[1][e] _[s/n]_[1][−] _[λ]_[2][e][−] _[s/n]_[2][,][with][higher-order][derivatives][easily][derived.] For _n_ 1 = _n_ 2 = _n_ , a closed-form solution to _x_ = K _X_[′] − _Y[(s)]_[is] 

**==> picture [131 x 31] intentionally omitted <==**

For _n_ 1 = _n_ 2 = 1, the exact density of _X_ − _Y_ was given in (I.6.35). ■ 

⊖ _**Example 5.6**_ (Differences of Bernoulli means) Let _Xi_ i _._ ∼i _._ d _._ Ber _(p_ 1 _)_ , _i_ = 1 _, . . . , n_ 1, independent of _Yi_ i _._ ∼i _._ d _._ Ber _(p_ 2 _)_ , _i_ = 1 _, . . . , n_ 2. Then 

**==> picture [202 x 14] intentionally omitted <==**

**5.1 Univariate** 179 

with 

**==> picture [215 x 26] intentionally omitted <==**

and 

**==> picture [266 x 30] intentionally omitted <==**

In this case, the saddlepoint equation does not have a closed-form solution, but is readily computed numerically. ■ 

⊖ _**Example 5.7**_ (Saddlepoint approximation to sum of normal and gamma) As in Example 2.19, let _Z_ ∼ N �0 _, σ_[2][�] independent of _G_ ∼ Gam _(a, c)_ , for _σ, a, c_ ∈ R _>_ 0, and let _X_ = _Z_ + _G_ . We wish to derive the s.p.a. to _fX(x)_ for _x >_ 0. The m.g.f. of _X_ is given by 

**==> picture [226 x 26] intentionally omitted <==**

which easily leads to 

**==> picture [129 x 20] intentionally omitted <==**

implying that the saddlepoint _s_ ˆ is given by the single real root of the quadratic 

**==> picture [231 x 14] intentionally omitted <==**

Both roots are given by 

√ _C_ 2 _s_ ± = _[σ]_[ 2] _[c]_[ +] _[ x]_[ ±] _, C_ = � _σ_[2] _c_ − _x_ � + 4 _σ_ 2 _a._ 2 _σ_[2] Clearly, _C >_ 0, and √ _C_ ≥ _σ_[2] _c_ − _x_ . From the constraint _s < c_ , this rules out use ˆ of _s_ +, i.e., _s_ = _s_ − = � _σ_[2] _c_ + _x_ − √ _C_ � _/_ 2 _σ_[2] , and the saddlepoint equation gives rise to a closed-form solution. Higher-order derivatives of K _X(s)_ are easily obtained; in particular, K _X_[′′] _[(s)]_[ =] _[ a (s]_[ −] _[c)]_[−][2][ +] _[ σ]_[ 2][.] ■ 

## **5.1.3 Detailed illustration: the normal–Laplace sum** 

Recall Example 2.16 in which _Z_ ∼ NormLap _(c)_ , i.e., _Z_ = _X_ + _Y_ , whereby _X_ ∼ N �0 _, c_[2][�] independent of _Y_ ∼ Lap _(_ 0 _, k)_ , _k_ = 1 − _c_ , 0 ≤ _c_ ≤ 1. To compute the s.p.a. of _fZ_ , note that the m.g.f. of _X_ is exp � _c_[2] _s_[2] _/_ 2�, while the m.g.f. of _Y_ is 

**==> picture [230 x 57] intentionally omitted <==**

180 **Saddlepoint approximations** 

**==> picture [266 x 51] intentionally omitted <==**

provided _sk >_ −1 and _sk <_ 1, i.e., | _s_ | _<_ 1 _/k_ . It follows that 

**==> picture [282 x 22] intentionally omitted <==**

so that, for 0 _< c <_ 1, the solution to the saddlepoint equation 

**==> picture [122 x 25] intentionally omitted <==**

involves the single real root of the cubic 

**==> picture [261 x 13] intentionally omitted <==**

which | _s_ | _<_ 1 _/k_ . There are three cases of interest: 

- If _c_ = 1, then _Z_ ∼ N _(_ 0 _,_ 1 _)_ and _s_ ˆ = _z_ . 

- If _c_ = 0, then _Z_ ∼ Lap _(_ 0 _,_ 1 _)_ and K _Z_[′] _[(s)]_[ =][ 2] _[s / (]_[1][ −] _[s]_[2] _[)]_[.][For] _[z]_[ =][ 0,] _[s]_[ˆ][=][ 0][is][the] only solution to the saddlepoint equation, while for _z_ ̸= 0, the two roots are _s_ ± = −[�] 1 ± √1 + _z_[2][�] _/z_ . As _s_ + _<_ −1, the valid solution is _s_ ˆ = _s_ − when _z_ ̸= 0 and _c_ = 0. 

- For 0 _< c <_ 1, (5.14) needs to be solved. One way is, for each value of _z_ , to use Matlab’s roots command to compute the three roots and then decide which one is correct. The following piece of code shows how this might be done: 

shat = roots([(c*k)^2,-x*k^2,-(2*k^2+c^2),x])’; s1=shat(1); s2=shat(2); s3=shat(3); bool1 = ( abs(imag(s1)) < 1e-8 ) & ( abs(real(s1))<1/k ); bool2 = ( abs(imag(s2)) < 1e-8 ) & ( abs(real(s2))<1/k ); bool3 = ( abs(imag(s3)) < 1e-8 ) & ( abs(real(s3))<1/k ); bs=bool1+bool2+bool3; if (bs>1), disp([’Multiple roots for x=’,int2str(x)]), end if (bs==0), disp([’No roots for x=’,int2str(x)]), end s=bool1.*real(s1) + bool2.*real(s2) + bool3.*real(s3); 

This is for two reasons. Firstly, the fact that the solution of a cubic can be expressed algebraically means that we could avoid the general polynomial root calculation, thus saving some time, and, more importantly, also compute the _vector_ of _s_ ˆ-values corresponding to the vector of _z_ -values ‘in one shot’ using the vector-calculation capabilities of Matlab (thus securing an enormous time saving). 

Secondly, trial and error demonstrates that, of the three roots, the desired saddlepoint is always the same one, so that the boolean checking in the above code segment can also be avoided, thus saving even more time and programming complexity.[2] This is 

> 2 This can, in fact, be proven. The method will be discussed in the context of the noncentral distributions in Chapter 10. 

**5.1 Univariate** 181 

another example where the saddlepoint takes on a closed-form solution which can be ‘vectorized’, so that the p.d.f. s.p.a. calculation is ‘practically instantaneous’.[3] 

This is implemented in Listing 5.2. The code for the saddlepoint is based on the notation of Abramowitz and Stegun (1972, p. 17), as the solution to the cubic _s_[3] + _a_ 2 _s_[2] + _a_ 1 _s_ + _a_ 0. 

function [pdf,cdf]=normlapvec(x,c,acclevel) % uses s.p.a. to compute pdf (and cdf if nargout>1) of mixture of % c*normal plus (1-c)*laplace, 0<=c<=1 at x, which can be a vector. % Set acclevel to 2 to use the higher order s.p.a. if nargin<3, acclevel=2; end if c==0 % pure Laplace pdf=exp(-abs(xvec))/2; return elseif c==1 % pure normal pdf=normpdf(xvec); return end b1 = [0.98288003175962; -0.00098815145737; 0.04020574131157; ... 0.01053174029526; 0.00580768773849; 0.67360537495647; ... -0.96740007771465]; b2=[19.321676; -127.31933; 351.36036; -481.0206; 326.6766; -88.0728]; b3=[15.020794; -73.994190; 156.20436; -164.87816; 87.016516; -18.36932]; k=1-c; X2 = [1 c c^2 c^3 c^4 c^5]; X1=[X2 c^6]; if c<=0.65, kon=X1*b1; elseif c<=0.85, kon=X2*b2; elseif c<=0.946, kon=X2*b3; else kon=1; end % 3rd regression gives 1 at 0.946 a2 = (-x*k^2)./(c*k)^2; a1 = -(2*k^2+c^2)/(c*k)^2; a0 = x./(c*k)^2; q = a1/3 -a2.^2/9; r = (a1.*a2-3*a0)/6 - a2.^3/27; m = q.^3 + r.^2; s1 = (r+sqrt(m)).^(1/3); s2 = (r-sqrt(m)).^(1/3); sps = s1+s2; sms = s1-s2; z3 = -sps/2 - a2/3 - sqrt(-3).*sms/2; % z1 = sps - a2/3; z2 = -sps/2 - a2/3 + sqrt(-3).*sms/2; s = z3; K=0.5*s.^2.*c^2 - log(1-s.^2.*k.^2); Kpp=c.^2+2*k.^2 * (s.^2*k.^2+1) ./ (1-s.^2*k.^2).^2; pdf = exp(K - s.*x)./sqrt(2*pi*Kpp); 

**Program Listing 5.2** Computes the first-order and renormalized second-order s.p.a. to the p.d.f. and c.d.f. of the normal–Laplace weighted sum; continued in Listing 5.3 

The s.p.a. density is then given by (5.3), with 

**==> picture [129 x 30] intentionally omitted <==**

> 3 With 10 000 data points, about 0.1 second is required on a 1 GHz Pentium machine. 

182 **Saddlepoint approximations** 

if acclevel==2 K3 = 4*s.*k.^4 .* (3+s.^2.*k.^2) ./ (1-s.^2.*k.^2).^3; K4 = 12*k.^4 .* (1+6*s.^2.*k.^2+s.^4.*k.^4) ./ (1-s.^2.*k.^2).^4; kap3= K3./(Kpp).^(3/2); kap4=K4./(Kpp).^(4/2); pdf = pdf .* (1 + kap4/8 - 5*(kap3.^2)/24); pdf = pdf / kon; else pdf = pdf; % No correction done. The constant of integration % drops to about 0.85 as c -> 0. end if nargout>1 bad=find(abs(s)<1e-8); cdf(bad)=0.5; good=find(abs(s)>=1e-8); x=x(good); s=s(good); K=K(good); Kpp=Kpp(good); w=sign(s).*sqrt(2*(s.*x-K)); u=s.*sqrt(Kpp); npdf=normpdf(w); if acclevel==2 kap3=kap3(good); kap4=kap4(good); O1 = -npdf.*((kap4/8-5*kap3.^2/24)./u ... - 1./u.^3 - kap3/2./u.^2 + 1./w.^3); else O1=0; end cdf(good)=normcdf(w) + npdf.*(1./w - 1./u) + O1; bad=find(abs(x)<0.02); % some polishing near the mean. if any(bad) xx=[-0.02 0 0.02]; [garb,cdf02]=normlapvec(0.02,c,acclevel); yy=[1-cdf02 0.5 cdf02]; cdf(bad) = interp1(xx’,yy’,x(bad)); end end 

**Program Listing 5.3** Continuation of the program in Listing 5.2 

The second-order approximation entails use of (5.10), where 

**==> picture [278 x 30] intentionally omitted <==**

Near the mean of _Z_ (which is obviously zero), the c.d.f. approximations (5.6) and (5.11) cannot be used. Of course, (5.8) could be used to approximate the c.d.f. at _z_ = 0, but there is no need, as the true value is clearly 1/2. However, numeric problems with (5.6) and (5.11) will occur for values of _z close to_ zero. One straightforward way to circumvent this is simply to set the c.d.f. to 1/2 if _Z_ ≈ 0, which we take to be when | _s_ ˆ| _<_ 10[−][8] . Alternatively (and better), for | _z_ | _<_ 0 _._ 02, the c.d.f. is approximated by linear interpolation, based on the s.p.a. c.d.f. values at −0 _._ 02, 0, and 0 _._ 02. This is implemented at the end of the program. 

Because the s.p.a. is exact for the normal, we would expect the accuracy of _f_ ˆ _Z_ to increase as _c_ → 1. One way of seeing this is to examine the values of _I_ 1 _(c)_ = 

**5.1 Univariate** 183 

� _f_ ˆ _Z (z_ ; _c)_ d _z_ . These were computed for several _c_ and are shown as the circles in Figure 5.4. Indeed, as _c_ moves away from one, _I_ 1 _(c)_ deviates considerably from unity. A simple function in _c_ could be fitted to the curve and used to obtain the correct integrating constant. However, given that K _[(] Z_[3] _[)]_[and][K] _[(] Z_[4] _[)]_[are][easily][calculated,][the][second-order] approximation could be used instead. The crosses in Figure 5.4 show _I_ 2 _(c)_ based on (5.10); they are indeed much closer to one. Using a finer grid of values, piecewise polynomials in _c_ were fitted to _I_ 2 _(c)_ via least squares. The results are implemented in the program given in Listing 5.2. The difference between unity and the integrated density using this method is quite small and is shown in Figure 5.5.[4] 

**==> picture [200 x 154] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.02<br>1<br>0.98<br>0.96<br>0.94<br>0.92<br>0.9<br>0.88<br>0.86<br>0.84<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 5.4** Numerically computed integral of _f_[ˆ] _Z_ based on the first-order (circles) and secondorder (crosses) s.p.a. as a function of _c_ 

**==> picture [198 x 165] intentionally omitted <==**

**----- Start of picture text -----**<br>
5 [x 10][−][5]<br>4<br>3<br>2<br>1<br>0<br>−1<br>−2<br>−3<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 5.5** The constant of integration minus one of the second-order s.p.a. normalized with a piecewise polynomial approximation, as a function of _c_ 

> 4 This discrepancy implies an integration accuracy which is higher than the accuracy of the s.p.a. itself and so would seem unnecessary. It turns out to be helpful when numerically maximizing the likelihood function associated with the model _Zi_ i _._ ∼i _._ d _._ NormLap _(c)_ . 

184 **Saddlepoint approximations** 

It is illustrative to compare the accuracy of the and second-order s.p.a.s after both have been appropriately normalized. Figure 5.6(a) shows the percentage error of the normalized first- and second-order saddlepoint approximations of _f_[ˆ] _Z_ for _c_ = 0 _._ 3. It is clear that the second-order density is vastly more accurate. Figure 5.6(b) is similar, but uses _c_ = 0 _._ 05; as _c_ moves towards zero, even the renormalized second-order s.p.a. suffers near the mean. 

**==> picture [358 x 149] intentionally omitted <==**

**----- Start of picture text -----**<br>
30 30<br>25<br>20<br>20<br>10<br>15<br>10 0<br>5 −10<br>0<br>−20<br>5<br>−10 −30<br>−15 −40<br>−5 0 5 −5 0 5<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 5.6** Percentage error of normalized first-order s.p.a. of _fZ (z)_ (solid) and normalized second-order s.p.a. of _fZ (z)_ (dashed) as a function of _z_ , for (a) _c_ = 0 _._ 3 and (b) _c_ = 0 _._ 05 

## **5.2 Multivariate** 

The p.m.f. or p.d.f. saddlepoint approximation (5.3) generalizes naturally to the multivariate case. For a _d_ -dimensional random vector **X** having joint c.g.f. K with gradient K[′] and Hessian K[′′] , the approximation is given by 

**==> picture [280 x 13] intentionally omitted <==**

ˆ ˆ where the multivariate saddlepoint satisfies K[′] _(_ **s** _)_ = **x** for **s** in the convergence region of the m.g.f. of **X** . Saddlepoint c.d.f. approximations for the general multivariate setting are less straightforward, and we restrict ourselves to the bivariate case. Section 5.2.1 illustrates the s.p.a. for the conditional distribution _X_ | _Y_ , Section 5.2.2 details the c.d.f. approximation in the continuous bivariate case, and Section 5.2.3 shows a method for approximating the marginal distribution. 

## **5.2.1 Conditional distributions** 

Let K _(s, t)_ denote the joint c.g.f. for continuous random variables _X_ and _Y_ , assumed convergent over _S_ , an open neighbourhood of _(_ 0 _,_ 0 _)_ . The gradient of K is K[′] _(s, t)_ = _(_ K[′] _s[(s, t) ,]_[ K][′] _t[(s, t))]_[′][,][where] 

**==> picture [210 x 22] intentionally omitted <==**

**5.2 Multivariate** 185 

and 

**==> picture [347 x 26] intentionally omitted <==**

is the Hessian. 

Let _X_ be the interior of the convex hull[5] of the joint support of _(X, Y)_ . Skovgaard (1987) derived a _double-saddlepoint_ approximation for the conditional c.d.f. of _X_ at _x_ given _Y_ = _y_ , for _(x, y)_ ∈ _X_ . In this case, the gradient is a one-to-one mapping from the convergence strip _S_ onto _X_ . As the name implies, there are two saddlepoints to compute when using this approximation. The first is the unique pre-image of _(x, y)_ in _S_ , denoted � _s,_ ˜ ˜ _t_ �, computed as the solutions to 

**==> picture [249 x 14] intentionally omitted <==**

This is the numerator saddlepoint in the approximation. The second saddlepoint˜ is found by fixing _s_ = 0 and solving K[′] _t_ �0 _,_ ˜ _t_ 0� = _y_ for the unique value of _t_ 0 in { _t_ : _(_ 0 _, t)_ ∈ _S_ }. This is the denominator saddlepoint. The c.d.f. approximation is then given by 

**==> picture [326 x 13] intentionally omitted <==**

where 

**==> picture [294 x 19] intentionally omitted <==**

**==> picture [292 x 19] intentionally omitted <==**

## _**Remarks**_ **:** 

**(a)** Because of the name ‘double-saddlepoint approximation’, the Lugannani–Rice c.d.f. approximation (5.6) is sometimes referred to as the ‘single-saddlepoint approximation’. 

**(b)** To see that _w_ ˜ makes sense, note that 

**==> picture [234 x 21] intentionally omitted <==**

thanoccurs atthe constrained� _s,_ ˜ ˜ _t_ �, as (5.17) is its critical value. Also, the supremum (5.21) must be greatersupremum over { _(_ 0 _, t)_ ∈ _S_ }, which occurs at _t_ ˜0. Thus, the term inside the square root is positive. The term _u_ ˜ is also well defined because K[′′] _(s, t)_ is positive definite for all _(s, t)_ ∈ _S_ . 

˜ **(c)** Expression (5.18) is not meaningful when _s_ = 0. In this case, Skovgaard (1987) has shown that the singularity of (5.18) is removable and its value is defined by continuity. ■ 

- ⊖ _**Example 5.8**_ As in Example 1.11, let _fX,Y (x, y)_ = e[−] _[y]_ I _(_ 0 _,_ ∞ _) (x)_ I _(x,_ ∞ _) (y)_ . The conditional distribution is easily seen to be _fX_ | _Y (x_ ; _y)_ = _y_[−][1] I _(_ 0 _,y) (x)_ , i.e., uniform on 

> 5 Recall that a set _S_ is _convex_ if, for every pair of points _P, Q_ ∈ _S_ , the entire line segment _P Q_ is also in _S_ . The _convex hull_ of a set _S_ is the smallest convex set that contains _S_ . 

186 **Saddlepoint approximations** 

_(_ 0 _, y)_ , with c.d.f. _FX_ | _Y (x_ ; _y)_ = _(x/y)_ I _(_ 0 _,y) (x)_ + I[ _y,_ ∞ _) (x)_ . From (1.22) and using _s_ and _t_ instead of _t_ 1 and _t_ 2, 

**==> picture [260 x 10] intentionally omitted <==**

so that 

**==> picture [233 x 22] intentionally omitted <==**

and 

**==> picture [249 x 26] intentionally omitted <==**

with det K[′′] = _(t_ − 1 _)_[−][2] _(s_ + _t_ − 1 _)_[−][2] _>_ 0. From (5.17), the numerator saddlepoint ˜ ˜ solves K[′] _s_ � _s,_ ˜ _t_ � = _x_ and K[′] _t_ � _s,_ ˜ _t_ � = _y_ , which gives 

**==> picture [140 x 25] intentionally omitted <==**

˜ and the denominator saddlepoint solves K[′] _t_ �0 _,_ ˜ _t_ 0� = _y_ , or _t_ 0 = 1 − 2 _/y_ . The reader is encouraged to verify that K[′′][ �] _s,_ ˜ ˜ _t_ � simplifies to 

**==> picture [276 x 26] intentionally omitted <==**

while _w_ ˜ and _u_ ˜ simplify to 

**==> picture [320 x 24] intentionally omitted <==**

With _x_ = 0 _._ 8 and _y_ = 1, (5.18) returns 0.7970, which compares well with the true c.d.f. value of 0.8. Figure 5.7 shows the relative absolute percentage error of (5.18) for _y_ = 1. ■ 

An example of an important and far less trivial application of the conditional s.p.a. will be given in a chapter on ratios of quadratic forms in normal variables in a forthcoming book. 

## **5.2.2 Bivariate c.d.f. approximation** 

Wang (1990) shows that a saddlepoint approximation to the c.d.f. of **X** = _(X, Y)_ at **x** = _(x, y)_ is given by 

**==> picture [290 x 12] intentionally omitted <==**

where 

**==> picture [318 x 19] intentionally omitted <==**

**5.2 Multivariate** 187 

**==> picture [192 x 157] intentionally omitted <==**

**----- Start of picture text -----**<br>
8<br>7<br>6<br>5<br>4<br>3<br>2<br>1<br>0<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 5.7** The relative absolute percentage error of the conditional c.d.f. approximation (5.18) of _X_ | _(Y_ = 1 _)_ 

**==> picture [319 x 63] intentionally omitted <==**

_w_ ˜ and the saddlepoints _(s,_ ˜ ˜ _t)_ and _t_ ˜0 are as in the Skovgaard approximation from Section 5.2.1, and _�_ 2 _(x, y, ρ)_ denotes the bivariate standard normal c.d.f. with correlation _ρ_ . 

## _**Remarks**_ **:** 

˜ ˜ **(a)** If _t_ = 0, then _n_ 0 should be replaced by its limiting value, given by 

**==> picture [78 x 24] intentionally omitted <==**

˜ ˜ The same applies for quantities _n_ and _b_ if _s_ = 0; while their limiting value can, in theory, be derived by applying l’Hˆopital’s rule twice to _(w_ ˜ −˜ _u)/(w_ ˜ ˜ _u)_ and _b_ , respectively, this is an extremely tedious task, so that it appears more practical to instead apply approximation (5.22)˜to the vector _(X_[∗] _, Y_[∗] _)_ = _(Y, X)_ with c.g.f. K[∗] _(s, t)_ = K _(t, s)_ , which will result in _t_[∗] = 0. Wang also recommends use of (5.22) with the order _X_ and _Y_ interchanged when _w_ ˜ 0 is ‘large’ and positive. One possible strategy is to do so whenever _w_ ˜ 0 is bigger than the respective quantity of the reversed-variable approximation, 

**==> picture [173 x 19] intentionally omitted <==**

**(b)** Wang derives approximation (5.22) only for the case where E[ _X_ ] = E[ _Y_ ] = 0. To circumvent this, note that the c.d.f. of **X** can be approximated by 

**==> picture [108 x 13] intentionally omitted <==**

188 **Saddlepoint approximations** 

i.e., approximation (5.22) applied to the demeaned random variable 

**==> picture [262 x 13] intentionally omitted <==**

and evaluated at _(x_ 0 _, y_ 0 _)_ = _(x_ − E[ _X_ ] _, y_ − E[ _Y_ ] _)_ . As **X** 0 has c.g.f. 

**==> picture [152 x 12] intentionally omitted <==**

the saddlepoint equation becomes 

**==> picture [246 x 13] intentionally omitted <==**

unchanged.Plugging Thein _x_ same0 andis _y_ true0 fromfor their _t_ ˜0. Finally, evaluatingshows _x_ ˜that1, _w_ ˜ ,theandsaddlepoint _w_ ˜ 0 in (5.22)remainsusing K **X** 0, _x_ 0, and _y_ 0, the terms containing _s_ ˜K[′] _t[(]_[0] _[,]_[ 0] _[)]_[,] _[t]_[˜][K][′] _t[(]_[0] _[,]_[ 0] _[)]_[,][and] _[t]_[˜][0][K][′] _t[(]_[0] _[,]_[ 0] _[)]_[cancel,][so] that _F_[ˆ] _X_ 0 _(x_ 0 _, y_ 0 _)_ = _F_[ˆ] _X(x, y)_ . **(c)** Kolassa (2003) gives an approximation valid for _d >_ 2. ■ 

⊖ _**Example 5.9**_ As in Wang (1990), let _X_ = _U_ 1 + _U_ 2 and _Y_ = _U_ 2 + _U_ 3, where _Ui_ i _._ ∼i _._ d _._ Exp _(_ 1 _)_ . Note that, being sums of i.i.d. exponentials, the marginal distributions of _X_ and _Y_ are gamma. Their joint m.g.f. is 

**==> picture [327 x 72] intentionally omitted <==**

and the c.g.f. is 

**==> picture [226 x 10] intentionally omitted <==**

with gradient 

**==> picture [338 x 66] intentionally omitted <==**

and Hessian 

The saddlepoint _(s,_ ˜ ˜ _t)_ solves 

**==> picture [253 x 24] intentionally omitted <==**

With the convenient help of Maple, it is found that _t_ ˜ is a root of the cubic 

**==> picture [120 x 12] intentionally omitted <==**

**5.2 Multivariate** 189 

where 

**==> picture [355 x 33] intentionally omitted <==**

**==> picture [217 x 24] intentionally omitted <==**

and 

**==> picture [280 x 23] intentionally omitted <==**

Then, if _m <_ 0, as is the case here, all three roots _zj_ , _j_ ∈{1 _,_ 2 _,_ 3}, are real and given by 

**==> picture [218 x 21] intentionally omitted <==**

from which the one satisfying _s_ ˜˜ _<_ 1, _t_ ˜ _<_ 1, and _s_ ˜ + _t_ ˜ _<_ 1 has to be selected. The second saddlepoint is given by _t_ 0 = _y/(y_ − 2 _)_ , so that all quantities entering (5.22) are readily computed; Listing 5.4 contains the requisite Matlab code, and Figure 5.8 illustrates the accuracy of the approximation. Evaluation of (5.22) requires a means to compute the bivariate standard normal p.d.f.; this is achieved by the program in Listing 3.3. ■ 

## **5.2.3 Marginal distributions** 

Let **X** = _(X_ 1 _, X_ 2 _)_ be a continuous bivariate random variable with joint cumulant generating function K _(_ **t** _)_ ≡ K _(s, t)_ . Consider a bijection 

**==> picture [192 x 14] intentionally omitted <==**

so that **X** = _g(_ **Y** _)_ = _(g_ 1 _(_ **Y** _), g_ 2 _(_ **Y** _))_[′] , and denote by 

**==> picture [290 x 33] intentionally omitted <==**

the vectors of and second derivatives of _g_ with respect to _Yi_ . Interest centres on the marginal distribution of _Y_ 1. Daniels and Young (1991) show that saddlepoint approximations to the marginal p.d.f. and c.d.f. of _y_ 1 are given by 

**==> picture [215 x 23] intentionally omitted <==**

and 

**==> picture [259 x 31] intentionally omitted <==**

190 **Saddlepoint approximations** 

function cdf= bivgammaspa(xvec,yvec) cdf=zeros(length(xvec),length(yvec)); for xloop=1:length(xvec), for yloop=1:length(yvec) x=xvec(xloop); y=yvec(yloop); if x==0 | y==0, cdf(xloop,yloop)=0; else a3=(-y.^2 + x.*y); h=(x-2*y);a2=(2*h -2*a3); a1=(-3 - 3*h + a3); a0=(2 + h); if a3==0 % we have a quadratic c1=a1/a2;c0=a0/a2; ts=-c1/2+(-1).^[1:2]*sqrt(c1^2/4-c0); else c2=a2/a3;c1=a1/a3;c0=a0/a3; q=c1/3-(c2.^2)/9; r=1/6*(c1.*c2-3.*c0)-1/27.*c2.^3; ts=sqrt(-4*q).*cos((acos(r./sqrt(-q.^3))+2*[1:3]*pi)/3)-c2/3; end ss=1-1./(x-y+1./(1-ts)); which=(ts<1 & ss<1 & ts+ss<1); t=ts(which); s=ss(which); %choose right sp t0=(y-2)/y; Kt0=-2*log(1-t0); Kst=-log(1-s)-log(1-t)-log(1-s-t); K0t=-2*log(1-t); K0s=-2*log(1-s); x1=real(sign(t0)*sqrt(2*(t0*y-Kt0))); w0=real(sign(t)*sqrt(2*(t*y-Kst+K0s))); w0star=real(sign(s)*sqrt(2*(s*x-Kst+K0t))); if (abs(s)<1e-6 & abs(t)>1e-6) | (abs(t)>1e-6 & w0>w0star+1e-6), cdf(xloop,yloop)=bivgammaspa(y,x); else w=real(sign(s)*sqrt(2*((t-t0)*y+s*x-Kst+Kt0))); b=(w0-x1)/w;rho=-b/sqrt(1+b^2); y1=(w-b*x1)/sqrt(1+b^2); K_ss=1/(1-s)^2+1/(1-s-t)^2;K_tt=1/(1-t)^2+1/(1-s-t)^2; K_st=1/(1-s-t)^2;K_ttt=2*(1-s)^-3+2*(1-s)^-3; u=s*sqrt((K_ss-(K_st^2)/K_tt)); if abs(t)<1e-6 w1=0; n0=normpdf(x1)*K_ttt/K_tt^(3/2)/6; else, n0=normpdf(x1)*(1/w0-1/(t*sqrt(K_tt))); end n=normpdf(w)*(1/w-1/u); cdf(xloop,yloop)=bvncdf(x1,y1,rho) + ... normcdf(w0)*n+normcdf(w)*n0+n*n0; end end end, end 

**Program Listing 5.4** Matlab code for the bivariate gamma s.p.a. 

respectively, where 

**==> picture [258 x 91] intentionally omitted <==**

**5.2 Multivariate** 191 

**==> picture [283 x 179] intentionally omitted <==**

**----- Start of picture text -----**<br>
25<br>20<br>15<br>10 SSTSS A\A \z,<br>\ Yi e552><br>5 Ss OSS SEOs SEE2Se><br>0<br>4<br>IN<br>3 ELON 4<br>3.5<br>2 3<br>2.5<br>2<br>1 1.5<br>1<br>0 0.5<br>y x<br>absolute relative percentage error<br>**----- End of picture text -----**<br>


**Figure 5.8** Absolute relative percentage error, defined as (s.p.a. − True _)/_ min _(_ True _,_ 1 − True), of the bivariate gamma s.p.a. The true values have been obtained from simulation with 500 000 replications 

and, for each value of _y_ 1,[˜] **t** and _y_ ˜2 solve the system 

**==> picture [72 x 32] intentionally omitted <==**

As usual in saddlepoint applications, if additional accuracy is desired, the p.d.f. approximation can be renormalized by numerically integrating it over its support. A formula valid for the general multivariate case can be found in DiCiccio and Martin (1991). 

⊖ _**Example 5.10**_ Let _X_ 1 ∼ N _(_ 0 _,_ 1 _)_ , independent of _X_ 2 ∼ _χn_[2][,][and][let] **[X]**[ =] _[ g(]_ **[Y]** _[)]_[ =] _(Y_ 1 _Y_ 2 _, nY_ 2[2] _[)]_[,][so][that] _[(Y]_[1] _[, Y]_[2] _[)]_[ =] _[ g]_[−][1] _[(X]_[1] _[, X]_[2] _[)]_[ =] _[X]_[1] √ _X_ 2 _/n,_[√] _X_ 2 _/n_[′] , and _Y_ 1 has a Student’s _t_ distribution with _n_ degrees of freedom. The joint cumulant generating function of _(X_ 1 _, X_ 2 _)_ is, from independence, 

**==> picture [208 x 22] intentionally omitted <==**

_(_ where _s,_ ˜ ˜ _t, y_ ˜ K2 _)X_ , 1 _t_ ˜ and _<_[1] 2 K[,] _[y]_[˜] _X_[2] 2 _[>]_ are the c.g.f.s of[ 0,][solves][the] _X_[system] 1 and _X_[of] 2[equations] , respectively. The saddlepoint _(_ **t**[˜] _, y_ ˜2 _)_ = 

**==> picture [82 x 55] intentionally omitted <==**

192 **Saddlepoint approximations** 

which can be solved to give 

**==> picture [188 x 32] intentionally omitted <==**

The other required quantities are given by 

**==> picture [241 x 14] intentionally omitted <==**

and, plugging in, the p.d.f. approximation becomes 

**==> picture [150 x 31] intentionally omitted <==**

which is exact after renormalization. Figure 5.9 shows that the c.d.f. approximation, which was computed using the program in Listing 5.5, is remarkably accurate even for _n_ = 2. 

**==> picture [357 x 154] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 8<br>0.9<br>6<br>0.8<br>4<br>0.7<br>0.6 2<br>0.5 0<br>0.4 −2<br>0.3<br>−4<br>0.2<br>0.1 −6<br>0 −8<br>−5 0 5 −5 0 5<br>y1 y1<br>(a) (b)<br>)F(y1<br>% relative error<br>**----- End of picture text -----**<br>


**Figure 5.9** (Left) Exact (solid) and approximate (dashed) _t_ 2 c.d.f. (Right) Relative percentage error of the approximation 

function [pdf,cdf]=tspa(y,n) y2=sqrt(n./(y.^2+n)); w=sqrt(-2*n*log(y2)).*sign(y); u=1./y2;d=1./(y.*y2.^2); pdf=normpdf(w)./u; cdf=normcdf(w)+normpdf(w).*(1./w-d./u); 

**Program Listing 5.5** Matlab code to compute the s.p.a. to the Student’s _t_ distribution 

Of course, via the c.d.f. expression (I.7.47) involving the incomplete beta ratio, fast and reliable algorithms are available for computing the Student’s _t_ c.d.f. to machine precision, so this approximation, while extraordinary accurate, is not needed. The real benefit of this exercise will be seen when working with the singly and doubly noncentral _t_ distributions, which are important extension of the _t_ , but whose exact c.d.f. calculation 

**5.3 The hypergeometric functions 1** _**F**_ **1 and 2** _**F**_ **1** 193 

entails (particularly in the doubly noncentral case) a very large amount of computation. For these, the s.p.a. is not only also applicable, but also results in a closed-form solution for the saddlepoint equation, thus yielding an easily computed and highly accurate method of calculation which is considerably faster than exact calculations. 

■ 

## **5.3 The hypergeometric functions 1** _**F**_ **1 and 2** _**F**_ **1** ha 

A number of exercises below (Problems 5.7, 5.8, 6.6, and 7.2) will require knowledge of the 1 _F_ 1 and 2 _F_ 1 functions, and these also arise prominently in the study of noncentral distributions, discussed in detail in Chapter 10. The following brief outline discusses the basics of these functions and how to compute and approximate them. 

The _generalized hypergeometric function_ is denoted _j Fk_ , with the low-order cases 1 _[F]_ 1[and] 2 _[F]_ 1[being][the][most][popular.][For] _[a, b, c, z]_[ ∈][R][,][they][are][given][by] 

**==> picture [334 x 30] intentionally omitted <==**

respectively, where 

**==> picture [282 x 22] intentionally omitted <==**

is the ascending factorial. The function 1 _F_ 1 is also referred to as the _hypergeometric function_ . Lebedev (1972, Ch. 9) provides a detailed, accessible discussion of these functions, as does Abadir (1999), who also discusses some applications in economics and finance. For a more detailed, high-level textbook treatment of special functions, including the hypergeometric functions, see Andrews, Askey and Roy (1999). 

Recall from Section I.1.5.2 that the beta function is 

**==> picture [324 x 106] intentionally omitted <==**

with the relation to the gamma function given by _B (a, b)_ = l(a) P(b)/T (a + _b)_ . Valuable both analytically and for numerical evaluation are the integral equations 

and 

**==> picture [334 x 43] intentionally omitted <==**

194 **Saddlepoint approximations** 

but note their parameter restrictions. These were given by Euler in 1769, and can be derived as follows. For 1 _F_ 1 _(a, b_ ; _z)_ , expand e _[zy]_ to get 

**==> picture [280 x 158] intentionally omitted <==**

where, for example, 

**==> picture [278 x 96] intentionally omitted <==**

with higher-order terms given similarly. (See Lebedev, 1972, p. 239, for for reversing the summation and integral.) Similarly, for 2 _F_ 1 _(a, b_ ; _c_ ; _z)_ , (I.1.12) shows that, for | _z_ | _<_ 1, 

**==> picture [262 x 30] intentionally omitted <==**

Then the r.h.s. of (5.28) is given by 

**==> picture [319 x 106] intentionally omitted <==**

**5.3 The hypergeometric functions 1** _**F**_ **1 and 2** _**F**_ **1** 195 

⊖ _**Example 5.11**_ Substituting _w_ = 1 − _y_ in (5.28) and noting that 

**==> picture [180 x 26] intentionally omitted <==**

we can write 

**==> picture [361 x 90] intentionally omitted <==**

Of value is , given by 

**==> picture [260 x 11] intentionally omitted <==**

as in Abramowitz and Stegun (1972, eq. 13.1.27), and by expanding both sides and comparing coefficients of powers of _x_ ; see Andrews, Askey and Roy (1999, p. 191) for derivation.[6] 

For the derivative of 1 _F_ 1 _(a, b_ ; _z)_ , 

**==> picture [260 x 158] intentionally omitted <==**

Similar calculations verify that 

**==> picture [293 x 27] intentionally omitted <==**

> 6 But note the typographical error in their eq. 4.1.11. 

196 **Saddlepoint approximations** 

and 

**==> picture [303 x 26] intentionally omitted <==**

The functions 1 _F_ 1 and 2 _F_ 1 can be approximated by truncating the sum or applying numerical integration to (5.27) and (5.28). The Maple toolbox in Matlab can be used to compute them by calling mfun(’Hypergeom’,a,b,x) and mfun(’Hypergeom’,[a,b],c,x) for 1 _F_ 1 _(a, b_ ; _x)_ and 2 _F_ 1 _(a, b_ ; _c_ ; _x)_ , respectively. This is much faster than ‘doing it yourself’ and the results are near machine precision. 

Of some use is the approximation 

**==> picture [255 x 26] intentionally omitted <==**

which increases in accuracy as _n_ 2 →∞; see Problem 5.8. 

Closed-form approximations to 1 _F_ 1 and 2 _F_ 1 based on a Laplace approximation have been derived by Butler and Wood (2002) and are given by 

**==> picture [335 x 27] intentionally omitted <==**

where 

**==> picture [268 x 63] intentionally omitted <==**

and 

**==> picture [302 x 82] intentionally omitted <==**

Programs for their computation are given in Listings 5.6 and 5.7. 

⊚ _**Example 5.12**_ Using the Taylor series expansion e[−] _[t]_ = 1 − _t_ +[1] 2 _[t]_[2][ −][1] 6 _[t]_[3][ + · · ·][ and] integrating termwise, 

**==> picture [98 x 24] intentionally omitted <==**

**5.3 The hypergeometric functions 1** _**F**_ **1 and 2** _**F**_ **1** 197 

**==> picture [262 x 61] intentionally omitted <==**

From (5.26), for _i_ ∈ N0 = {0 _,_ 1 _,_ 2 _, . . ._ }, 

**==> picture [232 x 26] intentionally omitted <==**

and we can write 

**==> picture [239 x 30] intentionally omitted <==**

which can be approximated with (5.33). ■ 

function out=f11(a,b,xvec) raw=[]; for loop=1:length(xvec) raw(loop)= doit(a,b,xvec(loop)); end out= raw / doit(a,b,0); function loc=doit(a,b,x) if abs(x)<1e-8 y=a/b; else y=( (x-b) + sqrt((x-b)^2 + 4*a*x) ) / (2*x); end w=a*(1-y)^2 + (b-a)*y^2; loc= (1 / sqrt(w)) * y^a * (1-y)^(b-a) * exp(x*y); 

**Program Listing 5.6** The Laplace approximation to the 1 _F_ 1 function. The last argument in the function call can be a vector 

function out=f21(a,b,c,xvec) raw=[]; for loop=1:length(xvec) raw(loop)= doit21(a,b,c,xvec(loop)); end out = raw / doit21(a,b,c,0); function loc=doit21(a,b,c,x) tau=x*(b-a)-c; if abs(x)<1e-8 y=a/c; else y=( tau+sqrt(tau^2-4*a*x*(c-b)) ) / ( 2*x*(b-c) ); end w=a*(1-y)^2 + (c-a)*y^2 - b*x^2*y^2*(1-y)^2 / (1-x*y)^2; loc= (1 / sqrt(w)) * y^a * (1-y)^(c-a) / (1-x*y)^b; 

**Program Listing 5.7** The Laplace approximation to the 2 _F_ 1 function 

198 **Saddlepoint approximations** 

- ⊖ _**Example 5.13**_ From (I.7.34), the standard normal c.d.f. can be expressed as 

**==> picture [123 x 30] intentionally omitted <==**

Writing out a couple of terms that choosing _a_ = 1 _/_ 2 and _b_ = 3 _/_ 2 gives 

**==> picture [137 x 27] intentionally omitted <==**

or, applying (5.29), 

**==> picture [129 x 24] intentionally omitted <==**

where _φ(z)_ is the standard normal p.d.f. The approximation (5.33) could be used with this, though for _z_ around 2.8 and larger, it returns a value larger than one. ■ 

## **5.4 Problems** 

Success usually comes to those who are too busy to be looking for it. 

(Henry David Thoreau) 

I’m a great believer in luck, and I the harder I work the more I have of it. (Thomas Jefferson) 

- **5.1.** Calculate the p.d.f. and c.d.f. s.p.a. for the standard normal distribution evaluated at _x_ . 

- **5.2.** ⋆ Let _Y_ be a continuous random variable whose p.d.f. _fY_ is symmetric about 0, so that _fY (y)_ = _fY (_ − _y)_ for all _y_ ∈ R, and whose m.g.f. exists. Show that 

**==> picture [211 x 26] intentionally omitted <==**

where _f_[ˆ] is the p.d.f. s.p.a. (5.3). Also show that the c.d.f. s.p.a. (5.6) also obeys the symmetry property. 

- **5.3.** ⋆ Let _X_ be a continuous r.v. with support _SX_ and whose m.g.f. exists. Define _Y_ = _aX_ + _b_ , for _a >_ 0. Show that the first-order s.p.a. to the p.d.f. is _equivariant_ , i.e., for each _x_ in the interior of _SX_ and _y_ = _ax_ + _b_ , 

**==> picture [94 x 25] intentionally omitted <==**

**5.4 Problems** 199 

Also show that 

**==> picture [101 x 26] intentionally omitted <==**

where _F_[ˆ] refers to the first-order saddlepoint approximation to the c.d.f. 

- ind 

- **5.4.** ⋆ Let _S_ = _X_ 1 + _X_ 2, where _Xi_ ∼ NBin _(ri, pi)_ , with _ri_ = 2 _i_ , _pi_ = _i/_ 3, _i_ = 1 _,_ 2. Compare (via plots) the performance of the normal approximation and the s.p.a. to the exact mass function of _S_ . 

- **5.5.** ⋆⋆ (Saddlepoint approximation to the beta distribution) Let 

**==> picture [275 x 25] intentionally omitted <==**

for _α, β_ ∈ R _>_ 0, so that, from Example I.9.11 and its subsequent remark, _X_ ∼ Beta _(α, β)_ . 

- **(a)** Write an expression for r.v. _Zx_ in terms of _x_ , _Yα_ and _Yβ_ , where _Zx_ satisfies 

**==> picture [219 x 10] intentionally omitted <==**

- **(b)** Derive the m.g.f. M _Zx(s)_ and the c.g.f. K _Zx(s)_ = ln M _Zx(s)_ . 

- **(c)** Verify that the solution to the equation K _Z_[′] _x[(s)]_[ =][ 0][is][given][by] 

**==> picture [226 x 24] intentionally omitted <==**

- **(d)** Using the s.p.a., approximate Pr _(X <_ 0 _._ 3 _)_ , where _X_ ∼ Beta _(_ 10 _,_ 5 _)_ and calculate the RPE with the exact answer 0.00166566. 

- **(e)** Express the c.d.f. of _R_ ∼ F _(n_ 1 _, n_ 2 _)_ at _r_ , where _R_ follows an F distribution with _n_ 1 = 2 _α_ and _n_ 2 = 2 _β_ degrees of freedom, in terms of the c.d.f. of _X_ , a beta r.v., at _x_ . 

- **(f)** Use the previous result and (5.35) to express the c.d.f. of _R_ in terms of that of _Z_ and provide simplified expressions for _s_ ˆ, K _Zx(s)_ , K _Z_[′] _x[(][s)]_[ˆ][,][K][ ′′] _Zx[(][s)]_[ˆ][and][thus] verify that 

**==> picture [280 x 64] intentionally omitted <==**

200 **Saddlepoint approximations** 

   - **(g)** Using these results, calculate the s.p.a. of F _(_ 1 _,_ 12 _)_ at _r_ = 4 _._ 75 and compute its RPE with the true answer 0.950057. 

- **5.6.** ⋆ (Saddlepoint approximation to the central F distribution) Instead of using the approach in Problem 5.5 to get the c.d.f. of the F distribution indirectly (via the ind 

- beta), one could proceed directly. Let _Ci_ ∼ _χ_[2] _(ni)_ , _i_ = 1 _,_ 2, 

**==> picture [54 x 25] intentionally omitted <==**

and _r >_ 0. 

- **(a)** Write an expression for r.v. _Z_ such that 

**==> picture [216 x 10] intentionally omitted <==**

Then derive M _Z(s)_ , K _Z(s)_ , K _Z_[′] _[(s)]_[and][K] _Z_[ ′′] _[(s)]_[.] 

**(b)** Derive a closed-form expression for the saddlepoint _s_ ˆ which solves K _Z_[′] _[(s)]_[ =][ 0.] 

- **(c)** Recompute the example in Problem 5.5() using this direct method. 

- **(d)** As the manipulation in (5.35) and (5.39) are the same, one would expect that the two s.p.a. approaches are identical. Show this algebraically, i.e., that _w_ ˆ and _u_ ˆ are the same. 

_**Remark**_ **:** When working with products of (independent) r.v.s, or distributions which do not possess an m.g.f., it is convenient to work with the _Mellin transform_ , given by 

**==> picture [146 x 24] intentionally omitted <==**

which is the m.g.f. of ln _(X)_ when it converges over a neighbourhood of _s_ around zero. (Actually, the Mellin transform is defined as �0∞ _[x][s]_[−][1] _[f][(x)]_[ d] _[x]_[, but the above] form will be more convenient for our purposes.) ■ 

- ind 

- **5.7.** ⋆⋆ Let _Xi_ ∼ B _(pi, qi)_ , i.e., independently distributed beta random variables, _i_ = 1 _, . . . , n_ , and consider the distribution of _P_ =[�] _[n] i_ =1 _[X][i]_[.] This product is connected to the likelihood ratio test for hypothesis testing in 

- MANOVA models. Dennis (1994) has derived infinite-sum recursive expressions for both the p.d.f. and c.d.f. of _P_ by inverting the Mellin transform, while, for _pi_ and _qi_ integer-valued, Springer (1978) gives a method for expressing the density as a finite-order polynomial in _x_ and log _x_ . Pham-Gia and Turkkan (2002) derive the density of the product and quotient of two location- and scale-independent beta r.v.s and discuss applications in operations reseach and management science. 

**5.4 Problems** 201 

- **(a)** Derive the distribution of _P_ = _X_ 1 _X_ 2 for the special case with _p_ 1 = _p_ 2 = _q_ 1 = _q_ 2 = 1. For general _p_ 1, _p_ 2, _q_ 1 and _q_ 2, Steece (1976) showed that _fP (p)_ is given by 

**==> picture [269 x 41] intentionally omitted <==**

where 2 _F_ 1 is the hypergeometric function; see Section 5.3 for details. 

- **(b)** Derive the s.p.a. of _P_ via the Mellin transform and simplify the result for the special case with _n_ = 2 and _p_ 1 = _p_ 2 = _q_ 1 = _q_ 2 = 1. (For further details, see Srivastava and Yao, 1989; and Butler, Huzurbazar and Booth, 1992.) The s.p.a. could also be used to provide much easier expressions than those for the product considered in Pham-Gia and Turkkan (2002), and also generalize their results to the product of more than two r.v.s. 

- **(c)** By equating the first two moments, Fan (1991) derived a simple approximation to the density of _P_ . He showed that 

**==> picture [201 x 13] intentionally omitted <==**

- i.e., _P_ approximately follows a beta distribution, where 

**==> picture [269 x 16] intentionally omitted <==**

and 

**==> picture [216 x 30] intentionally omitted <==**

(see also Johnson, Kotz and Balakrishnan, 1995, p. 262, though note that the expression for _p_ contains a typo). Using the method in Springer (1978), it can be shown (see Johnson, Kotz and Balakrishnan, 1995, p. 261) that the true density of _P_ for _n_ = 3, _p_ 1 = 9, _p_ 2 = 8, _p_ 3 = 4, _q_ 1 = 3, _q_ 2 = 3 and _q_ 3 = 2 is given by 

**==> picture [311 x 50] intentionally omitted <==**

Compare the accuracy of the s.p.a. and (5.41) for this case by plotting the RPE, where 

**==> picture [248 x 26] intentionally omitted <==**

202 **Saddlepoint approximations** 

   - **(d)** Discuss how you would develop a saddlepoint approximation to the distribution of _S_ =[�] _[n] i_ =1 _[X][i]_[.] 

- **5.8.** ⋆ Show that 1 _F_ 1 _(a, b/_ 2; − _z/_ 2 _)_ ≈ _(_ 1 + _z/b)_[−] _[a]_ (in the sense that the ratio of the two terms approaches one) as _b_ →∞. 

## _**6**_ 

## **Order statistics** 

Congratulations. I knew the record would stand until it was broken. 

(Yogi Berra) 

Recall the statistics _Xn_ and _Sn_[2][discussed][in][Section][3.7.][While][these][are][of][great] importance for ascertaining basic properties about the underlying distribution from which an i.i.d. sample has been observed, there are many occasions on which the _extremes_ of the sample, or the smallest and largest observations, are more relevant. One might imagine an electrical device which is triggered when the current exceeds a certain threshold. How often this is expected to occur may not have much to do with the average current, but rather the behaviour (or probability distribution) of the largest values that are anticipated to occur. The choice of height of a water dam, the size of a military force, or an optimal financial strategy to avoid bankruptcy will be at least influenced, if not dictated, not by average or typical behaviour, but by consideration of maximal occurrences. Similar arguments can be made for the behaviour of the minimum; the saying about a chain’s strength being only that of its weakest link comes to mind. There are other ordered values besides the extremes which are useful for inference. For example, another _measure of central tendency_ besides the sample mean is the sample median, or the middle observation of the ordered set of observations. It is useful when working with heavy-tailed data, such as Cauchy, and plays a prominent role in _robust_ statistical inference, which is designed to minimize the influence of contaminated or suspect data. 

The _order statistics_ of a random i.i.d. sample _Xi_ , _i_ = 1 _, . . . , n_ , are the _n_ values arranged in ascending order. Several common notations exist, including _X_ 1: _n_ ≤ _X_ 2: _n_ ≤ _. . ._ ≤ _Xn_ : _n_ or _X(_ 1 _)_ ≤ _X(_ 2 _)_ ≤ _. . ._ ≤ _X(n)_ or _Y_ 1 ≤ _Y_ 2 ≤ _. . ._ ≤ _Yn_ , the first of these being preferred when the sample size _n_ is to be emphasized in the analysis. The first and second notational options tend to make complicated expressions even less readable, while the third can become cumbersome when the discussion involves two or more sets of random variables. In what follows, we concentrate on univariate samples and so use mostly use the _Y_ notation. 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

204 **Order statistics** 

## **6.1 Distribution theory for i.i.d. samples** 

## **6.1.1 Univariate** 

The _i_ th order statistic of the i.i.d. sample _Xi_ , _i_ = 1 _, . . . , n_ , from distribution _F_ = _FX_ (and density _f_ = _fX_ ) is distributed with c.d.f. 

**==> picture [303 x 31] intentionally omitted <==**

To understand this, let _Zi_ = I _(_ −∞ _,y_ ] _(Xi)_ so that the _Zi_ are i.i.d. Bernoulli and _n Sy_ = _i_ =1 _[Z][i]_[∼][Bin] _[ (n, F][(y))]_[is][the][number][of] _[X][i]_[which][are][less][than][or][equal][to] _[y]_[.] Then 

**==> picture [306 x 11] intentionally omitted <==**

Special cases of interest are the sample minimum 

**==> picture [237 x 13] intentionally omitted <==**

and sample maximum 

**==> picture [222 x 13] intentionally omitted <==**

Expressions (6.3) and (6.4) for the case with _n_ = 2 were derived using basic principles of conditioning in Example I.8.19. 

⊖ _**Example 6.1**_ Let _Xi_ i _._ ∼i _._ d _._ Par II _(_ 1 _)_ , _i_ = 1 _, . . . , n_ , each with c.d.f. _F(x)_ = [1 − _(_ 1 + _x)_[−][1] ]I _(_ 0 _,_ ∞ _)(y)_ . Then, with _Sn_ = _nX_ 1: _n_ and using (6.3), 

**==> picture [360 x 147] intentionally omitted <==**

**6.1 Distribution theory for i.i.d. samples** 205 

**==> picture [378 x 59] intentionally omitted <==**

_d_ and lim _n_ →∞ _FLn (y)_ = exp �−e[−] _[y]_[�] , or _Ln_ → Gum _(_ 0 _,_ 1 _)_ , i.e., the Gumbel, or extreme value, distribution. The construction of _Ln_ suggests a way of simulating a Gum _(_ 0 _,_ 1 _)_ random variable: take the maximum of a set of (say, _n_ = 20 000) i.i.d. Exp _(_ 1 _)_ r.v.s and subtract ln _n_ . Alternatively, the use of the probability integral transform for simulation, as discussed in Section I.7.4, is applicable and vastly simpler; we solve _x_ = exp �−e[−] _[y]_[�] to get _y_ = − ln _(_ − ln _x)_ . Both methods were used and produced the histograms shown in Figure 6.1. They do indeed appear indistinguishable. ■ 

**==> picture [356 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
800 800<br>700 700<br>600 600<br>500 500<br>400 400<br>300 300<br>200 200<br>100 100<br>0 0<br>−2 0 2 4 6 8 −2 0 2 4 6 8<br>**----- End of picture text -----**<br>


**Figure 6.1** Histogram of simulated Gum _(_ 0 _,_ 1 _)_ r.v.s using the probability integral transform (left) and using the sample maximum of _n_ = 20 000 i.i.d. Exp _(_ 1 _)_ r.v.s (right) 

_**Remark**_ **:** The previous example is a special case of the general asymptotic distributional result for maxima of i.i.d. samples, known as the Fisher–Tippett theorem. It is the cornerstone of what is referred to as _extreme value theory_ , incorporating both distributional limit theory, and statistical methods for working with real data sets. To do the subject the proper justice it deserves, a book-length treatment is required, and a handful of good ones exist. Books which emphasize applications include Beirlant, Teugels and Vynckier (1996), Coles (2001), and the edited volume by Finkenst¨adt and Rootz´en (2004), while Embrechts, Kl¨uppelberg and Mikosch (2000) and Beirlant _et al._ (2004) cover both applications as well as the theoretical underpinnings. ■ 

For computing _fYi_ , we consider the discrete and continuous cases separately. If _X_ is discrete with _k_ distinct support points { _x_ 1 _, . . . , xk_ } such that _xi < xj_ for _i < j_ , then the mass function _fYi_ can be evaluated as 

**==> picture [314 x 38] intentionally omitted <==**

which we justify using the following example as a special case. 

206 **Order statistics** 

- ⊖ _**Example 6.3**_ Recall the discrete uniform distribution, with c.d.f. given in (I.4.4). Let _Xi_ i _._ ∼i _._ d _._ DUnif _(_ 6 _)_ , _i_ = 1 _, . . . ,_ 20, as would arise, for example, when a fair, six-sided die is tossed 20 times, and denote their order statistics as _Yi_ , _i_ = 1 _, . . . ,_ 20. To calculate _fY_ 3 _(y)_ = Pr _(Y_ 3 = _y)_ for _y_ = 1, note that 

{ _Y_ 3 = 1} = {at least 3 of the _Xi_ are equal to 1} = {at least 3 of the _Xi_ are ≤ 1} _,_ 

and using (6.2), it follows that _fY_ 3 _(_ 1 _)_ = _FY_ 3 _(_ 1 _)_ . For _y_ ∈{2 _, . . . ,_ 6}, the p.m.f. is defined in the usual way as the difference between the c.d.f. at _y_ and the c.d.f. at _y_ − 1, though this can also be motivated as follows. To compute _fY_ 10 _(_ 4 _)_ = Pr _(Y_ 10 = 4 _)_ , let _C_ 1 = {at least 10 of the _Xi_ are ≤ 4} and _C_ 2 = {at most 9 of the _Xi_ are ≤ 3} _._ 

Observe that _C_ 1 ⇔{ _Y_ 10 ≤ 4} and _C_ 2 ⇔{ _Y_ 10 ≥ 4} so that { _Y_ 10 = 4} ⇔ _C_ 1 ∩ _C_ 2. But 

**==> picture [245 x 11] intentionally omitted <==**

so that Pr _(Y_ 10 = 4 _)_ = Pr � _C_ 1 _C_ 3 _[c]_ �, and as (the occurrence of the event) _C_ 3 implies _C_ 1, it follows from (I.2.8)[1] that Pr � _C_ 1 _C_ 3 _[c]_ � = Pr _(C_ 1 _)_ − Pr _(C_ 3 _)_ = _FY_ 10 _(_ 4 _)_ − _FY_ 10 _(_ 3 _)_ . ■ 

When _X_ is a continuous r.v., the easiest way to derive the p.d.f. of _Yi_ is by using a limiting argument based on the multinomial distribution, i.e., 

**==> picture [29 x 11] intentionally omitted <==**

**==> picture [346 x 26] intentionally omitted <==**

shown graphically as the partition 

**==> picture [228 x 44] intentionally omitted <==**

where _z_ = _y_ + _�y_ . This implies 

**==> picture [283 x 38] intentionally omitted <==**

In addition to (6.1), the c.d.f. of _Yi_ can be expressed as 

**==> picture [287 x 26] intentionally omitted <==**

> 1 Equation (I.2.8) states that, for _sets A_ and _B_ such that _B_ ⊂ _A_ , Pr _(ABc)_ = Pr _(A)_ − Pr _(B)_ . Let _A_ be the set of all outcomes of _X_ 1 _, . . . , X_ 20 such that event _C_ 1 is true, and let _B_ be the set of all outcomes such that _C_ 3 is true. Then _B_ ⊂ _A_ because _C_ 3 ⇒ _C_ 1. 

**6.1 Distribution theory for i.i.d. samples** 207 

(see Problem 6.3) so that differentiating (6.7) with respect to _y_ immediately gives (6.6). The p.d.f. of _Yi_ could also be derived directly by differentiating (6.1) (see Casella and Berger, 1990, p. 232) or by use of a multivariate transformation (see Roussas, 1997, p. 248). 

Two special cases are of great interest: 

**==> picture [345 x 28] intentionally omitted <==**

⊖ _**Example 6.4**_ Let _Xi_ i _._ ∼i _._ d _._ DUnif _(θ)_ . From (6.5) and (6.4), the p.m.f. of the maximum, _Xn_ : _n_ , is easily seen to be 

**==> picture [207 x 29] intentionally omitted <==**

Note that 

**==> picture [200 x 76] intentionally omitted <==**

Also, for _θ_ , 

**==> picture [314 x 44] intentionally omitted <==**

i.e., the p.m.f. of _Xn_ : _n_ ‘piles up’ at _t_ = _θ_ as _n_ →∞, as would be expected. 

- ⊚ _**Example 6.5**_ For _Xi_ i _._ ∼i _._ d _._ Unif _(_ 0 _,_ 1 _)_ , it is straightforward to verify that _Yi_ ∼ Beta _(i, n_ − _i_ + 1 _)_ , where _Yi_ denotes the _i_ th order statistic. Hence, the c.d.f. of _Yi_ can be expressed using (6.1) or integrating (6.6), i.e., for 0 ≤ _y_ ≤ 1, 

**==> picture [346 x 57] intentionally omitted <==**

which gives rise to an interesting identity as well as a computation method for evaluating the incomplete beta function. ■ 

⊖ _**Example 6.6**_ Let _Y_ = _Xr_ : _n_ denote the median of an i.i.d. N � _µ, σ_[2][�] sample for _n_ odd, i.e., _r_ = _(n_ + 1 _) /_ 2. Then 

**==> picture [251 x 24] intentionally omitted <==**

208 **Order statistics** 

which can only be numerically evaluated but is (intuitively) symmetric about _µ_ . Figure 6.2(a) plots the density for _µ_ = 0, _σ_[2] = 1 and _n_ = 3; it looks just like a normal density! The difference between _fY_ and _φ (x_ ; 0 _,_ 0 _._ 448 _)_ , a normal density with mean zero and variance 0.448, is shown in Figure 6.2(b) and verifies that _Y_ is indeed reasonably close to being normally distributed. 

**==> picture [360 x 156] intentionally omitted <==**

**----- Start of picture text -----**<br>
3 [×][ 10][−][3]<br>0.6<br>2.5<br>0.5 2<br>1.5<br>0.4<br>1<br>0.3 0.5<br>0<br>0.2 −0.5<br>−1<br>0.1<br>−1.5<br>0 −2<br>−4 −2 0 2 4 −4 −2 0 2 4<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 6.2** (a) Exact density of _X_ 2:3 and (b) discrepancy from a normal distribution with mean zero and variance 0.448 

However, examination of the relative error _(f_ − _φ) /f_ that the approximation worsens as we go farther into the tails. It can be shown that _Y_ is asymptotically normal; but apparently, even for minuscule sample sizes, the normal approximation to the median is quite good. The value 0.448 can be obtained by numerically integrating _y_[2] _fY (y)_ or by simulation, the latter being faster, both to program and to run, for small _n_ . 

The following table reports the ratio _ρ_ = V � _X_ � _/_ V _(Y)_ for several values of _n_ , where V � _X_ � = _n_[−][1] and V _(Y)_ is approximated by the sample variance of 50,000 sample medians, each 50 000 sample medians, each computed from a simulated _n_ - length vector of random draws. 

**==> picture [361 x 24] intentionally omitted <==**

The asymptotic variance of _Y_ is _π/ (_ 2 _n)_ so that _ρ_ → 0 _._ 6366. ■ 

- ⊚ _**Example 6.7**_ Recall that the quantile _ξp_ of the continuous r.v. _X_ is that value such that _FX_ � _ξp_ � = _p_ for given probability 0 _< p <_ 1. To calculate Pr � _Yi_ ≤ _ξp_ ≤ _Yj_ � for 1 ≤ _i < j_ ≤ _n_ , let _Ui_ = _FX (Yi)_ and use a similar derivation to that for the probability integral transform (I.7.66), i.e., 

**==> picture [342 x 20] intentionally omitted <==**

**6.1 Distribution theory for i.i.d. samples** 209 

Continuing with (6.1), _FUi (u)_ is given by 

**==> picture [284 x 70] intentionally omitted <==**

Now we see from the l.h.s. of (6.9) that the _FX (Y_ 1 _) , . . . , FX (Yn)_ have the same distribution as order statistics from an i.i.d. uniform sample. Thus, with _ξp_ = _FX_[−][1] _[(p)]_[,] 

**==> picture [341 x 113] intentionally omitted <==**

because, with _i < j_ , Pr � _Ui_ ≤ _p_ ∪ _p_ ≤ _Uj_ � = 1, i.e., 

**==> picture [329 x 32] intentionally omitted <==**

**==> picture [26 x 9] intentionally omitted <==**

where _B_ ∼ Bin _(n, p)_ and _FB_ is the c.d.f. of _B_ . 

_**Remark**_ **:** A natural (and popular) use of (6.10) is to construct a _nonparametric confidence interval_ for _ξp_ . While confidence intervals will not be formally defined and used in this book, it is worth mentioning at this point that this method is attractive because it is nonparametric, meaning that _fX_ and _FX_ are not needed (and in reality, _FX_ is not known!) For example, to construct a 95 % confidence interval for the population median based on _n_ = 100 i.i.d. samples of data, we require values _i_ and _j_ such that 

**==> picture [195 x 10] intentionally omitted <==**

which need to be found numerically. With 

**==> picture [279 x 14] intentionally omitted <==**

210 **Order statistics** 

(computed using the binoinv function in Matlab), we calculate 

**==> picture [194 x 10] intentionally omitted <==**

Thus, Pr _(Y_ 40 _< ξ_ 0 _._ 5 _< Y_ 59 _)_ = 0 _._ 94 based on _n_ = 100. ■ 

⊖ _**Example 6.8**_ Let _X_ and _Y_ be independent, continuous r.v.s, but not necessarily identically distributed. Then the survivor function of _M_ = min _(X, Y)_ is 

**==> picture [282 x 30] intentionally omitted <==**

and the p.d.f. of _M_ is 

**==> picture [222 x 14] intentionally omitted <==**

as _fM (m)_ = −d Pr _(M > m)/_ d _m_ . ■ 

## **6.1.2 Multivariate** 

The joint c.d.f. and p.d.f. of several order statistics are also of interest. For the bivariate case, consider the order statistics _Yi_ and _Yj_ with _i < j_ . For _x_ ≥ _y_ , _Yi_ ≤ _Yj_ and Pr[�] _Yi_ ≤ _x, Yj_ ≤ _y_[�] = Pr[�] _Yj_ ≤ _y_[�] , so that the c.d.f. is _FYi ,Yj (x, y)_ = _FYj (y)_ , also easily seen by placing _Yi_ , _Yj_ , _x_ and _y_ along a line. For _x < y_ (again, draw a line marked with _x_ and _y_ ), 

**==> picture [300 x 12] intentionally omitted <==**

**==> picture [282 x 31] intentionally omitted <==**

or, using a multinomial argument as in the univariate case (6.1), 

**==> picture [346 x 47] intentionally omitted <==**

⊖ _**Example 6.9**_ Let _n_ = 2, _i_ = 1, _j_ = 2, _V_ = min _(X_ 1 _, X_ 2 _)_ and _W_ = max _(X_ 1 _, X_ 2 _)_ . For _v < w_ , (6.11) gives 

**==> picture [362 x 70] intentionally omitted <==**

**6.1 Distribution theory for i.i.d. samples** 211 

**==> picture [162 x 12] intentionally omitted <==**

**==> picture [112 x 12] intentionally omitted <==**

which can also be written as 

**==> picture [341 x 32] intentionally omitted <==**

Problem 6.9 extends this to the case where the two r.v.s are independent but not identically distributed. ■ 

The extension of (6.11) to the general _k_ th-order case, i.e., 

**==> picture [183 x 12] intentionally omitted <==**

follows along similar lines. For the joint density when _FX_ is discrete (continuous), appropriate differencing (differentiation) of the c.d.f. will yield the density. For the continuous case, use of the multinomial method considered above proves to be easiest. In particular, for two order statistics _Yi_ and _Yj_ with _i < j_ and _x < y_ , we obtain 

**==> picture [348 x 63] intentionally omitted <==**

For three order statistics _Yi_ , _Yj_ and _Yk_ , with _i < j < k_ and _x < y < z_ , an expression corresponding to (6.13) can be found in a similar way. The exponents in the expression are most easily obtained with the help of the line graph, i.e., 

**==> picture [342 x 36] intentionally omitted <==**

where _A_ = _i_ − 1 is the number of values strictly less than _x_ , and _B_ is the number of values strictly between _x_ and _y_ , this being given by the total of _j_ − 1 which are strictly less than _y_ , minus the _i_ values less than or equal to _x_ , or _B_ = _j_ − _i_ − 1. Similarly, _C_ = _k_ − 1 − _(j_ − _i_ − 1 _)_ − _(i_ − 1 _)_ − 1 − 1 = _k_ − _j_ − 1, and _D_ is the number of values strictly greater than _z_ , or _D_ = _n_ − _k_ . As a check, _A_ + _B_ + _C_ + _D_ = _n_ − 3. 

- ⊖ _**Example 6.10**_ Let _Xi_ i _._ ∼i _._ d _._ Exp _(_ 1 _)_ , _i_ = 1 _, . . . ,_ 6, with order statistics _Y_ 1 _, . . . , Y_ 6. Then, as _FX (x)_ = 1 − e[−] _[x]_ , (6.13) is easily computed. Figure 6.3 shows a contour plot of the joint p.d.f. of _Y_ 3 and _Y_ 4 computed by calling 

biv=bivorder(0:0.01:2,0:0.01:2,6,3,4); contour(0:0.01:2,0:0.01:2,biv’,20) 

212 **Order statistics** 

**==> picture [217 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.6<br>1.4<br>1.2<br>1<br>0.8<br>0.6<br>0.4<br>0.2<br>0<br>0 0.2 0.4 0.6 0.8 1 1.2 1.4 1.6<br>x<br>y<br>**----- End of picture text -----**<br>


**Figure 6.3** Joint p.d.f. of _Y_ 3 and _Y_ 4 for _n_ = 6 i.i.d. Exp(1) r.v.s; see Example 6.10. The ‘extra’ line segment starting at _(x, y)_ = _(_ 0 _._ 6 _,_ 1 _._ 14 _)_ plots _x_ against _y_ , where _y_ solves _FY_ 3 _,Y_ 4 _(x, y)_ = 0 _._ 5 which uses the program in Listing 6.1. From (6.11), the joint c.d.f. of _Y_ 3 and _Y_ 4 is given by 

**==> picture [336 x 30] intentionally omitted <==**

Just for fun, if _x_ = 0 _._ 6, then numerically solving _FY_ 3 _,Y_ 4 _(_ 0 _._ 6 _, y)_ = 0 _._ 5 yields _y_ = 1 _._ 13564. This was computed for several values of _x_ (using Maple’s numeric solver) and is shown as a line in Figure 6.3. ■ 

function biv=bivorder(xvec,yvec,n,i,j) lx=length(xvec); ly=length(yvec); biv=zeros(lx,ly); logkon= gammaln(n+1) - gammaln(i) - gammaln(j-i) - gammaln(n-j+1); for xl=1:lx x=xvec(xl); for yl=1:lx y=yvec(yl); if (x<y) & (x>0) & (y>0) % for Exp r.v.s, we need x>0 and y>0 main=(i-1)*log(F(x)) + (j-i-1)*log(F(y)-F(x)) + (n-j)*log(1-F(y)); main=main+log(f(x))+log(f(y)); biv(xl,yl)=exp(logkon+main); else biv(xl,yl)=0; end end end function den=f(x) % the pdf of the underlying i.i.d.\ r.v.s lambda=1; den=lambda*exp(-lambda*x); function cdf=F(x) % the cdf of the underlying i.i.d.\ r.v.s lambda=1; cdf=1-exp(-lambda*x); 

**Program Listing 6.1** Computes (6.13) 

**6.1 Distribution theory for i.i.d. samples** 213 

Density (6.13) will also be algebraically tractable when working with uniformly distributed r.v.s, as shown in the next example. 

⊖ _**Example 6.11**_ Let _Xi_ i _._ ∼i _._ d _._ Unif _(_ 0 _,_ 1 _)_ , _i_ = 1 _, . . . , n_ , with order statistics _Y_ 1 _, . . . , Yn_ . From (6.13), 

**==> picture [278 x 15] intentionally omitted <==**

where 

**==> picture [150 x 25] intentionally omitted <==**

For _i_ = 1 and _j_ = _n_ , _fY_ 1 _,Yn (x, y)_ = _n (n_ − 1 _) (y_ − _x)[n]_[−][2] I _(_ 0 _,_ 1 _) (x)_ I _(x,_ 1 _) (y)_ . The density of _P_ = _Y_ 1 _Yn_ follows from (2.9), i.e., 

**==> picture [278 x 28] intentionally omitted <==**

where the lower bound on _Y_ 1 is _p_ because 

**==> picture [196 x 10] intentionally omitted <==**

while the upper bound is[√] _p_ because _Y_ 1[2] _[< Y]_[1] _[Y][n]_[=] _[ P]_[ .][Now][let] _[v]_[=] _[ x]_[2] _[/p]_[,][for][which] 0 _< v <_ 1, so that _x_ = _p_[1] _[/]_[2] _v_[1] _[/]_[2] and 

**==> picture [290 x 27] intentionally omitted <==**

Either of these formulae could be used in conjunction with numerical integration to evaluate _fP (p)_ . Figure 6.4 illustrates _fP_ for _n_ = 4 and a (scaled) histogram of 10 000 simulated values of _P_ . Problem 6.6 considers the more general case of _P_ = _YiYj_ (and also gives the Matlab code to produce the figure). ■ 

Taking _i_ = 1 and _j_ = 2 in (6.13) gives the joint density of the two order statistics as 

**==> picture [259 x 24] intentionally omitted <==**

and generalizing this to the _k_ order statistics gives 

**==> picture [352 x 44] intentionally omitted <==**

Taking _k_ = _n_ in (6.16) gives the p.d.f. of the whole sample of order statistics, 

**==> picture [331 x 44] intentionally omitted <==**

214 **Order statistics** 

**==> picture [206 x 167] intentionally omitted <==**

**----- Start of picture text -----**<br>
6<br>5<br>4<br>3<br>2<br>1<br>0<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 6.4** Density (6.14) for _n_ = 4 overlaid with a scaled histogram of simulated values of _P_ 

This seems reasonable, as there are _n_ ! different ways of arranging the observed **x** vector to give rise to the observed **y** vector. It is straightforward to formally prove this fact using a multivariate transformation; see e.g., Roussas (1997, pp. 245–247). 

_**Remark**_ **:** Inspection of (6.17) sometimes leads students to erroneously believe that � ··· � _f_ **Y** _(_ **y** _) d_ **y** = _n_ !. It is worth emphasizing that, while 

**==> picture [353 x 33] intentionally omitted <==**

it is not the case that � ··· � _f_ **Y** _(_ **y** _)_ d **y** = _n_ ! because **Y** has support _S_ := � **y** ∈ R _[n]_ : _y_ 1 _<_ · · · _< yn_ � ∈ R _[n] ,_ 

i.e., 

**==> picture [282 x 31] intentionally omitted <==**

As an illustration, let _Xi_ i _._ ∼i _._ d _._ Exp _( λ)_ , _i_ = 1 _, . . . , n_ . Then the joint density of the corresponding order statistics **Y** = _(Y_ 1 _, . . . , Yn)_ is, with _s_ =[�] _[n] i_ =1 _[x][i]_[=][ �] _[n] i_ =1 _[y][i]_[, given][by] 

**==> picture [262 x 30] intentionally omitted <==**

To verify that _f_ **Y** indeed integrates to one, note that, for _n_ = 3, 

**==> picture [295 x 26] intentionally omitted <==**

**6.1 Distribution theory for i.i.d. samples** 215 

**==> picture [182 x 85] intentionally omitted <==**

with the pattern for higher _n_ being clear. 

■ 

## **6.1.3 Sample range and midrange** 

Let _Xi_ , _i_ = 1 _, . . . , n_ , be an i.i.d. sample from a population with density _f_ and c.d.f. _F_ , and denote the order statistics as _Y_ 1 _, . . . , Yn_ . The _sample range_ is defined to be _R_ = _Yn_ − _Y_ 1, and provides a measure of the length of the support, or range, of the underlying distribution. The _sample midrange_ is defined to be _T_ = _(Y_ 1 + _Yn) /_ 2, and is a measure of central tendency. Depending on the presence and extent of asymmetry and tail thickness in _f_ , the central tendency measures _X_ , med _(X)_ , and _T_ could be quite different from one another. 

The joint distribution of the sample range and midrange is given by 

**==> picture [359 x 46] intentionally omitted <==**

which will be derived in Problem 6.4. The marginals are computed in the usual way as 

**==> picture [329 x 38] intentionally omitted <==**

The _m_ th raw moment of _R_ can be expressed as 

**==> picture [300 x 25] intentionally omitted <==**

Of course, from (I.6.1), the expected values of _R_ and _T_ can be computed without recourse to double integration, e.g., using (6.8), 

**==> picture [323 x 25] intentionally omitted <==**

Moreover, recalling (I.7.71), which states that, for continuous r.v. _X_ , 

**==> picture [349 x 27] intentionally omitted <==**

216 **Order statistics** 

we have, from (6.3) and (6.4), i.e., 

**==> picture [292 x 14] intentionally omitted <==**

that 

**==> picture [336 x 138] intentionally omitted <==**

or 

**==> picture [271 x 37] intentionally omitted <==**

first reported in Tippett (1925). Figure 6.5 plots E [ _R_ ] as a function of sample size _n_ for normal and Student’s _t_ i.i.d. data. 

**==> picture [217 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
13<br>12<br>11<br>10<br>9<br>8<br>7<br>6<br>5<br>4<br>3<br>0 100 200 300 400 500<br>**----- End of picture text -----**<br>


**Figure 6.5** Expected range E [ _R_ ] as a function of sample size _n_ for i.i.d. standard normal (bottom curve) and standard Student’s _t_ i.i.d. data with 10 (middle) and 4 (top) degrees of freedom 

## _**Remarks**_ **:** 

**(a)** Tippett (1925) proved (6.22) in two ways, both differing from the previous derivation. The first starts with the result given by Pearson in 1902 for the expected spacing 

**6.1 Distribution theory for i.i.d. samples** 217 

_Si_ := _Yi_ +1 − _Yi_ , 

**==> picture [230 x 25] intentionally omitted <==**

which is interesting in its own right (see also David, 1981; and Jones and Balakrishnan, 2002). Based on this, the result is practically trivial: we have 

**==> picture [233 x 52] intentionally omitted <==**

or, with _p_ = _p (y)_ = _F (y)_ , 

**==> picture [297 x 31] intentionally omitted <==**

from the binomial theorem. The second proof (which was suggested to Tippett by Pearson) is considerably more involved and will not be shown here. **(b)** Expression (6.22) can be generalized to the _m_ th moment, _m_ = 1 _,_ 2 _, . . . ,_ as 

**==> picture [287 x 31] intentionally omitted <==**

where 

**==> picture [257 x 19] intentionally omitted <==**

This can further be generalized to the independent but not (necessarily) identical case, by replacing _G(y_ 1 _, ym)_ in (6.23) by 

**==> picture [231 x 30] intentionally omitted <==**

as shown by Jones and Balakrishnan (2002). ■ 

⊖ _**Example 6.12**_ Let _Xi_ i _._ ∼i _._ d _._ N _(_ 0 _,_ 1 _)_ , _i_ = 1 _, . . . , n_ . Then the joint distribution of _R_ and _T_ is given by (6.18), but replacing _f_ with _φ_ and _F_ with _�_ . From this, the marginals (6.19) can be computed by using numerical integration, which the reader is encouraged to try. Also, a standard numeric computation using (6.21) and (6.22) with _n_ = 10 yields E[ _R_ ] = 3 _._ 0775 in each case. 

The _m_ th raw moment of _R_ can be computed from (6.20) and calculated by bivariate numerical integration. A program to carry this out using Matlab’s built-in function dblquad is shown in Listing 6.2. With _n_ = 10, and assuming the existence of the first 

218 **Order statistics** 

function m=srm(n,mom) xmin=0.2; xmax=8; % range of R, the sample range. ymin=-5; ymax=-ymin; % range of the sample midrange tol=1e-6; m=dblquad(@srmf,xmin,xmax,ymin,ymax,tol,@quadl,n,mom); function z=srmf(r,t,n,mom) part1=( normcdf(t+r/2)-normcdf(t-r/2) ).^(n-2); z = n*(n-1)* (r.^mom) .* part1.*normpdf(t-r/2).*normpdf(t+r/2); 

**Program Listing 6.2** Computes (6.20) 

three moments, this yields E[ _R_ ] = 3 _._ 0775, E[ _R_[2] ] = 10 _._ 1063 (so that V _(R)_ = 0 _._ 6353 and the standard deviation is 0.7971) and E[ _R_[3] ] = 35 _._ 2134.[2] 

As _n_ grows, one would expect the dependency of _Y_ 1 and _Yn_ to fade. Thus, for example, 

E � _R_[2][�] = E � _Yn_[2][−][2] _[Y][n][Y]_[1][ +] _[ Y]_[ 2] 1 � ≈ E � _Yn_[2] � + E � _Y_ 1[2] � − 2E [ _Yn_ ] E [ _Y_ 1] _,_ (6.24) which only requires univariate numeric integration. For _n_ = 10, (6.24) yields 10.1597, which is reasonably close to the true value. 

Simulation offers an alternative method of calculation which is very fast in this case. Using code 

n=10; r=zeros(50000,1); for i=1:50000, s=randn(n,1); r(i)=max(s)-min(s); end mean(r), mean(r.^2), mean(r.^3) 

the moments are approximated by E [ _R_ ] ≈ 3 _._ 0797, E [ _R_[2] ] ≈ 10 _._ 1219 and E [ _R_[3] ] ≈ 35 _._ 2982, which are close to the true values. Of course, the simulated values of _R_ can also be used to construct a histogram, as shown in the top left-hand panel of Figure 6.6. The other left-hand panels use _n_ = 100 (with true E [ _R_ ] = 5 _._ 015 and E [ _R_ ] ≈ 5 _._ 018 empirically) and _n_ = 1000 (E [ _R_ ] = 6 _._ 482 and E [ _R_ ] ≈ 6 _._ 485). 

We now repeat the same exercise but using Student’s _t_ data with 5 degrees of freedom. To avoid confusion with the normal case, we denote the range statistic as _R_ 5. The resulting histograms are shown in the right-hand panels of Figure 6.6, and were truncated at _r_ = 40. As would be expected, we see that the tails of _R_ 5 are much thicker than those for the normal case, so that the existence of higher-order moments could be questioned. For _n_ = 10, calculation with (6.20) (using an integration range for _R_ 5 of 0.1 to 40, and that for _T_ of −12 to 12) gives E [ _R_ 5] = 4 _._ 0052, E [ _R_ 5[2][]][ =][ 18] _[.]_[4316][and] E [ _R_ 5[3][]][ =][ 99] _[.]_[3011,][while][the][empirical][values][are][E][ [] _[R]_[5][]][ ≈][4] _[.]_[0029,][E][ [] _[R]_ 5[2][]][ ≈][18] _[.]_[4094] and E [ _R_ 5[3][]][ ≈][99] _[.]_[6153.] ■ 

2 These calculations take a matter of seconds, as does writing the little program to do them. It is interesting, if not painful, to look at how such calculations were performed in 1925. As Tippett wrote regarding the calculation of E[ _R_[2] ] in the normal case, ‘The work is very laborious, as it involves cubature, and even so, the result can only be given to a few figures. It is believed that the values given in Table IV are correct to the last figure.’ Indeed, for _n_ = 10, Tippett reports a standard deviation for _R_ of 0.797, which we see to be correct to three decimal places. Presumably, he was lucky that a referee did not ask him to repeat the calculations based on Student’s _t_ data with various degrees of freedom! 

**==> picture [396 x 468] intentionally omitted <==**

**----- Start of picture text -----**<br>
6.2 Further examples 219<br>2500 8000<br>7000<br>2000<br>6000<br>5000<br>1500<br>4000<br>1000 3000<br>2000<br>500<br>1000<br>0 AL 0<br>1 2 3 4 5 6 7 8 9 10 5 10 15 20 25 30 35 40<br>2500 12000<br>2000 10000<br>8000<br>1500<br>6000<br>1000<br>4000<br>500<br>2000<br>0 we 0<br>1 2 3 4 5 6 7 8 9 10 5 10 15 20 25 30 35 40<br>2500 6000<br>5000<br>2000<br>4000<br>1500<br>3000<br>1000<br>2000<br>500 1000<br>0 we 0<br>1 2 3 4 5 6 7 8 9 10 5 10 15 20 25 30 35 40<br>Figure 6.6 Empirical density of the sample range, based on standard normal data (left) and<br>Student’s t data (right) for sample sizes n  = 10 (top), n  = 100 (middle) and n  = 1000 (bottom)<br>**----- End of picture text -----**<br>


## **6.2 Further examples** 

The examples in this section combine several techniques just introduced and also further emphasize the importance of simulation for situations in which tractable algebraic expressions are not available. 

220 **Order statistics** 

- ⊖ _**Example 6.13**_ The results in this example are based on Kamara and Siegel (1987), having arisen in the context of optimal hedging strategies in futures markets.[3] Let 

**==> picture [178 x 25] intentionally omitted <==**

and _T_ = _Y_ − _X_ , which is normally distributed with mean _µT_ = _µY_ − _µX_ and variance _σT_[2][=] _[ σ]_[ 2] _X_[+] _[ σ]_[ 2] _Y_[−][2] _[σ][XY]_[.][With] _[t]_[:][=] _[ µ][T][ /σ][T]_[and] _[M]_[:][=][ min] _[(X, Y)]_[,][we][wish][to] show that 

**==> picture [302 x 10] intentionally omitted <==**

**==> picture [347 x 24] intentionally omitted <==**

and 

**==> picture [265 x 13] intentionally omitted <==**

where _�_ and _φ_ are the standard normal c.d.f. and p.d.f., respectively. 

We begin by deriving some preliminary results. Let _R_ ∼ N _(_ 0 _,_ 1 _)_ and _α_ ∈ R. Then 

**==> picture [331 x 9] intentionally omitted <==**

For the expression in (6.28), similar to the numerator in the of expected shortfall (I.8.38), 

**==> picture [350 x 57] intentionally omitted <==**

Similarly, for the second expression in (6.28), E [ _R(R_ − _α)_ I _(R < α)_ ] is 

**==> picture [264 x 25] intentionally omitted <==**

and using integration by parts with _u_ = _(r_ − _α)/_ √2 _π_ and d _v_ = _r_ exp _(_ − _r_[2] _/_ 2 _)_ d _r_ , 

**==> picture [348 x 44] intentionally omitted <==**

having used l’Hˆopital’s rule for the value at −∞. 

> 3 The results were elegantly extended to the general multivariate normal distribution by Siegel (1993), and further extended by Liu (1994) to other order statistics and other distributions. The moment generating function of the minimum of bivariate normal r.v.s is derived in Cain (1994). 

**6.2 Further examples** 221 

The last preliminary result we need is 

**==> picture [259 x 25] intentionally omitted <==**

where 

**==> picture [180 x 26] intentionally omitted <==**

To prove (6.29), write _U_ as a linear combination of _(V_ − _µV )_ and _W_ , where _W_ is a random variable independent of _V_ . In particular, let _c_ 1 _, c_ 2 ∈ R such that _U_ = _c_ 1 _(V_ − _µV )_ + _c_ 2 _W_ . Then, as E[ _U_ ] = 0, we have that 

**==> picture [192 x 10] intentionally omitted <==**

From the definition of covariance, it is simple to confirm that E[ _UV_ ] = _σUV_ , and, as _W_ ⊥ _V_ and E[ _W_ ] = 0, that E[ _WV_ ] = 0. Thus, with V _(V )_ = E[ _V_[2] ] − _µ_[2] _V_[,] 

**==> picture [267 x 43] intentionally omitted <==**

Let _(V_ − _µV )/σV_ =: _R_ ∼ N _(_ 0 _,_ 1 _)_ . Then 

**==> picture [337 x 94] intentionally omitted <==**

and (6.29) follows from (6.28). 

It is now straightforward to show (6.25)–(6.27). First, observe that _M_ = min _(X, Y)_ = _X_ + _T_ I _(T <_ 0 _)_ , _T_ = _Y_ − _X_ . Then, with _R_ := _(T_ − _µT )/σT_ ∼ N _(_ 0 _,_ 1 _)_ , 

**==> picture [318 x 105] intentionally omitted <==**

which is (6.25), using the fact that _φ(α)_ = _φ(_ − _α)_ , _α_ ∈ R. 

222 **Order statistics** 

Next, from (I.6.3), 

**==> picture [300 x 30] intentionally omitted <==**

For the covariance term, 

**==> picture [271 x 28] intentionally omitted <==**

Let _U_ := _X_ − _µX_ , a mean-zero normal variate, and apply (6.29) to get, with _t_ := _µT /σT_ , 

**==> picture [342 x 69] intentionally omitted <==**

The variance term in (6.31) can be expressed as 

**==> picture [356 x 12] intentionally omitted <==**

**==> picture [266 x 24] intentionally omitted <==**

where, from (6.30), 

**==> picture [172 x 10] intentionally omitted <==**

Then applying (6.29) to the expectation gives 

**==> picture [306 x 49] intentionally omitted <==**

Substituting these results into (6.31) and using the fact that 

**==> picture [275 x 13] intentionally omitted <==**

yields (6.26). Finally, from (I.6.5) and (6.32), 

**==> picture [327 x 51] intentionally omitted <==**

which is (6.27). 

**6.2 Further examples** 223 

**==> picture [373 x 37] intentionally omitted <==**

( _S_ standing for ‘smallest’, _L_ for ‘largest’, and _R_ for ‘ratio’). The c.d.f. of _X_ is 

**==> picture [169 x 25] intentionally omitted <==**

so that, from (6.8), 

**==> picture [270 x 14] intentionally omitted <==**

It follows that 

**==> picture [182 x 25] intentionally omitted <==**

**==> picture [152 x 23] intentionally omitted <==**

and, similarly, _µL_ = 11 _/_ 4 and _σL_[2][=][ 35] _[/]_[16.] From (6.13), the joint distribution of _S_ and _L_ is given by 

_fS,L (s, l)_ = 2! _fX (s) fX (l)_ I _(_ 0 _,_ ∞ _) (s)_ I _(s,_ ∞ _) (l)_ = 2 _sl_ e[−] _[(s]_[+] _[l)]_ I _(_ 0 _,_ ∞ _) (s)_ I _(s,_ ∞ _) (l)_ 

and, using the equation in (2.10), the density of ratio _R_ is 

**==> picture [339 x 57] intentionally omitted <==**

with straightforward integration yielding 

**==> picture [210 x 22] intentionally omitted <==**

Figure 6.7 compares the kernel density estimate (see Section I.7.4.2) of 2000 independent draws of _S/L_ with the theoretical density (6.33); they are indeed quite close, but notice that the estimated density is less accurate in the tails. The sample means and ˆ ˆ variances of the drawn sample were _µS_ = 1 _._ 28, _σS_[2][=][ 0] _[.]_[688,] _[µ]_[ˆ] _[L]_[=][ 2] _[.]_[78,] _[σ]_[ˆ][ 2] _L_[=][ 2] _[.]_[23,] ˆ ˆ _µR_ = 0 _._ 506, and _σR_[2][=][ 0] _[.]_[0664,][which][are][very][close][to][their][theoretical][values.] 

The sample covariance between _S_ and _L_ was 0.582, which compares well with the exact value 

**==> picture [272 x 42] intentionally omitted <==**

224 **Order statistics** 

**==> picture [212 x 167] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.4<br>Kernel<br>Theoretical<br>1.2<br>1<br>0.8<br>0.6<br>0.4<br>0.2<br>0<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 6.7** Theoretical density (6.33) and kernel density estimate from 2000 simulated Gam(2,1) draws 

An approximation to _c_ = Cov _(S, L)_ can be obtained by equating the two-term Taylor series approximation (2.32) of E [ _R_ ] to the true value: 

**==> picture [350 x 28] intentionally omitted <==**

which yields _c_ ≈ 0 _._ 651. Similarly, using (2.33), the Taylor series approximation to V _(R)_ gives 

**==> picture [248 x 31] intentionally omitted <==**

or _c_ ≈ 0 _._ 690, with the approximation using E [ _R_ ] being somewhat better. Usually of more interest is the correlation: 

**==> picture [214 x 36] intentionally omitted <==**

as compared to the empirical value of 0.4694. 

**==> picture [9 x 8] intentionally omitted <==**

⊚ _**Example 6.15**_ Let _Xi_ i _._ ∼i _._ d _._ exp _(α)_ , _i_ = 1 _, . . . , n_ , with _Yi_ the _i_ th order statistic. From (6.6) the density of _Y_ 1 is 

**==> picture [222 x 15] intentionally omitted <==**

or _Y_ 1 ∼ exp _(nα)_ while, from (6.13), the joint density of _Y_ 1 and _Y_ 2 is 

**==> picture [343 x 15] intentionally omitted <==**

**6.2 Further examples** 225 

The density of the difference _D_ 1 = _Y_ 2 − _Y_ 1 can be obtained via transformation. In particular, with _Z_ = _Y_ 2, we have _y_ 2 = _z_ , _y_ 1 = _z_ − _d_ 1, and 

**==> picture [254 x 46] intentionally omitted <==**

so that 

**==> picture [288 x 34] intentionally omitted <==**

where the indicator function is I _(_ 0 _,z) (d_ 1 _)_ because _D_ 1 is positive but bounded above by _Y_ 2 = _Z_ . Then, as _Z > D_ 1, 

**==> picture [268 x 54] intentionally omitted <==**

i.e., _D_ 1 ∼ exp _(α (n_ − 1 _))_ . 

From (6.18), the joint density of _R_ = _Yn_ − _Y_ 1 and _T_ = _(Y_ 1 + _Yn) /_ 2 is given by 

**==> picture [350 x 70] intentionally omitted <==**

where the requirement _T > R/_ 2 follows because _Yn_ = _Y_ 1 + _R_ and _Yn_ = 2 _T_ − _Y_ 1 imply that _Y_ 1 + _R_ = 2 _T_ − _Y_ 1 or _Y_ 1 = _T_ − _R/_ 2, but _Y_ 1 _>_ 0 so that _T > R/_ 2. Thus, 

**==> picture [336 x 136] intentionally omitted <==**

226 **Order statistics** 

To check that this is a valid density, note that, with _y_ = e[−] _[rα]_ , _r_ = − _(_ ln _y)/α_ and d _r_ = − _(yα)_[−][1] d _y_ , 

**==> picture [356 x 26] intentionally omitted <==**

Figure 6.8 shows the density of _R_ for several parameter combinations. From (6.35) the m.g.f. of the range _R_ is 

**==> picture [208 x 24] intentionally omitted <==**

∞ which, for _n_ = 2, simplifies to M _R(s)_ = _α_ �0[e][−] _[r(α]_[−] _[s)]_[d] _[r]_[=] _[ α/(α]_[ −] _[s)]_[when] _[s][< α]_[,] while, for _n_ = 3, 

**==> picture [209 x 52] intentionally omitted <==**

when _s < α_ and _s <_ 2 _α_ , which is satisfied when _s < α_ . In general, using _u_ = e[−] _[rα]_ , _r_ = − _α_[−][1] ln _u_ and d _r_ = − _(uα)_[−][1] d _u_ , 

**==> picture [352 x 58] intentionally omitted <==**

so that 

**==> picture [359 x 96] intentionally omitted <==**

having used the recursion _�(x)_ = _(x_ − 1 _) �(x_ − 1 _)_ . 

**==> picture [9 x 8] intentionally omitted <==**

⊚ _**Example 6.16**_ (Example 6.15 cont.) The joint density of the _n_ order statistics **Y** = _(Y_ 1 _, . . . , Yn)_ is 

**==> picture [138 x 31] intentionally omitted <==**

**6.2 Further examples** 227 

**==> picture [207 x 7] intentionally omitted <==**

**----- Start of picture text -----**<br>
n  = 3 n  = 100<br>**----- End of picture text -----**<br>


**==> picture [360 x 138] intentionally omitted <==**

**----- Start of picture text -----**<br>
2.5 2<br>a = 1 1.8 a = 1<br>a = 3 a = 3<br>2 a = 5 1.6 a = 5<br>1.4<br>1.5 1.2<br>1<br>1 0.8<br>0.6<br>0.5 0.4<br>0.2<br>0 0<br>0 1 2 3 4 5 0 1 2 3 4 5 6 7 8 9<br>**----- End of picture text -----**<br>


**Figure 6.8** Density _fR (r)_ of range _R_ for _Xi_ i _._ ∼i _._ d _._ exp _(α)_ , _i_ = 1 _, . . . , n_ 

**==> picture [63 x 45] intentionally omitted <==**

**==> picture [4 x 10] intentionally omitted <==**

**==> picture [78 x 9] intentionally omitted <==**

implies that _Yj_ =[�] _i[j]_ =[−] 0[1] _[D][i]_[, so that the Jacobian is a lower triangular matrix with ones] on the diagonal, i.e., 

**==> picture [268 x 89] intentionally omitted <==**

and |det **J** | = 1. From (6.17), 

**==> picture [322 x 13] intentionally omitted <==**

which factors into _n_ separate distributions, showing that _D_ 0 _, . . . , Dn_ −1 are independent (not just pairwise). From this, one also sees that _Dj_ ∼ Exp _(α (n_ − _j))_ , _j_ = 0 _, . . . , n_ − 1. (See Problem 6.11 as well.) These facts can be used as follows. Recalling the c.d.f. and expectation of an exponential r.v., (6.6) implies that 

**==> picture [244 x 26] intentionally omitted <==**

228 **Order statistics** 

but as 

**==> picture [328 x 94] intentionally omitted <==**

we arrive at the pleasant identity 

for 1 ≤ _k_ ≤ _n_ and _any α >_ 0 (via a simple transformation, _α_ can be removed from the integral). Likewise, for the second moment (and setting _α_ = 1 without loss of generality), 

**==> picture [217 x 25] intentionally omitted <==**

and, as E[�] _Di_[2] � = 2 _/_ � _α_ 2 _(n_ − _i)_ 2�, this integral is the same as 

**==> picture [222 x 78] intentionally omitted <==**

The range can be expressed in terms of the _Di_ as 

**==> picture [177 x 31] intentionally omitted <==**

and, as the _Di_ are independent with _Dj_ ∼ Exp _(α (n_ − _j))_ , 

**==> picture [260 x 58] intentionally omitted <==**

which agrees with (6.36). 

**==> picture [9 x 8] intentionally omitted <==**

⊚ _**Example 6.17**_ (Example 6.16 cont.) For the continuous random variable _Z_ , recall that its _p_ th _quantile ξp_ is the value such that _FZ_ � _ξp_ � = _p_ for a given 0 _< p <_ 1. If _Z_ ∼ Exp _(α)_ , then solving _p_ = _FZ_ � _ξp_ � = 1 − e[−] _[αξ][p]_ gives the closed-form solution _ξp_ = − _α_[−][1] ln _(_ 1 − _p)_ . Also, E [ _Z_ ] = _α_[−][1] and V _(Z)_ = _α_[−][2] . Thus, from the results in 

**6.2 Further examples** 229 

Example 6.16, for _j_ = 1 _, . . . , n_ , 

**==> picture [324 x 32] intentionally omitted <==**

and, because of independence, 

**==> picture [334 x 31] intentionally omitted <==**

For _n_ ∈ N, we know from Example I.A.38 that _γn_ := 1 + 2[−][1] + 3[−][1] + · · · + _n_[−][1] − ln _n_ converges to Euler’s constant _γ_ ≈ 0 _._ 5772 as _n_ →∞. Thus, for large _n_ and _j_ small relative to _n_ , 

**==> picture [354 x 32] intentionally omitted <==**

so that _ξj/n_ ≈ E � _Yj_ �. In words, as _n_ grows, for _j_ such that _j/n_ is small, the _Yj_ serve as unbiased estimators for the quantiles _ξj/n_ . Figure 6.9 confirms this by plotting _ξj/n_ versus _Yj_ for simulated samples of _n_ i.i.d. r.v.s from an Exp _(_ 1 _)_ distribution. For _n_ = 40 (Figure 6.9(a)) the accuracy is not great even for small _j_ , while for _n_ = 1000 (Figure 6.9(b)) _ξj/n_ and _Yj_ are nearly equal for 1 ≤ _j < n/_ 3. 

**==> picture [359 x 156] intentionally omitted <==**

**----- Start of picture text -----**<br>
4 7<br>3.5 6<br>3<br>5<br>2.5<br>4<br>2<br>3<br>1.5<br>2<br>1<br>0.5 1<br>0 0<br>0 1 2 3 4 0 1 2 3 4 5 6 7<br>x = ln(1−j/n), j = 1,...,n−1 x = ln(1−j/n), j = 1,...,n−1<br>(a) (b)<br>,...,Yorder statistics Y11n− ,...,Yorder statistics Y11n−<br>**----- End of picture text -----**<br>


**Figure 6.9** Plot of _ξp_ = − ln _(_ 1 − _p)_ versus _Yj_ , for _p_ = _j/n_ and _j_ = 1 _, . . . , n_ − 1, where the _Yj_ are _n_ order statistics from an Exp _(_ 1 _)_ distribution: (a) _n_ = 40, (b) _n_ = 1000 

From (3.6) and the independence of the _Di_ , with _m_ = min _(i, j)_ , 

**==> picture [343 x 33] intentionally omitted <==**

230 **Order statistics** 

> In particular, V () _Yj_ = _α_[−][2] os _hj_ −=10 _[(n]_[ −] _[h)]_[−][2][, which is small for] _[ n]_[ large and] _[ j]_[small,] also explains the behaviour of the _Yj_ in Figure 6.9. As ∞ _k_ =1 _[k]_[−][2][=] _[ π]_[2] _[/]_[6 (see][(I.A.88)] and Example 1.26), V _(Yn)_ → _π_[2] _/(_ 6 _α_[2] _)_ as _n_ →∞. ■ **6.3 Distribution theory for dependent samples** ee 

Not surprisingly, matters become more complicated when abandoning the i.i.d. assumption. Let **X** = _(X_ 1 _, . . . , Xn)_ be a multivariate r.v. with c.d.f. _F_ **X** , and denote the order statistics of **X** by **Y** = _(Y_ 1 _, . . . , Yn)_ . As before, Pr _(Yi_ ≤ _y)_ = Pr _(_ at least _i_ of the _X_ s are ≤ _y)_ . From the De Moivre–Jordan theorem (I.2.13), 

**==> picture [268 x 31] intentionally omitted <==**

where 

**==> picture [236 x 23] intentionally omitted <==**

**==> picture [360 x 75] intentionally omitted <==**

thus giving rise to (yet another) nontrivial combinatoric identity for 0 _< py <_ 1. This was algebraically proven in Problem I.1.7. 

⊖ _**Example 6.18**_ (Zielinski, 1999) For vector **X** = _(X_ 1 _, . . . , Xn)_ with continuous joint p.d.f. and order statistics **Y** , if _c_ is the median of each _Xi_ , i.e., Pr _(Xi_ ≤ _c)_ = 1 _/_ 2, _i_ = 1 _, . . . , n,_ and, for every _m_ = 1 _, . . . , n_ , every set of indices _i_ 1 _, . . . , im_ with 1 ≤ _i_ 1 _< i_ 2 _<_ · · · _< im_ ≤ _n_ , and every _(x_ 1 _, . . . , xm_ −1 _)_ ∈ R _[m]_[−][1] , 

**==> picture [287 x 12] intentionally omitted <==**

then Pr _(_ med _(_ **X** _)_ ≤ _c)_ = 1 _/_ 2, where med _(_ **X** _)_ is the sample median, i.e., med _(_ **X** _)_ = _Yk_ for _n_ = 2 _k_ − 1 and med _(_ **X** _)_ = _V Yk_ + _(_ 1 − _V ) Yk_ +1, where _V_ ∼ Ber _(_ 1 _/_ 2 _)_ independent of **X** . The result clearly holds in the important special case when the _Xi_ are i.i.d. with median _c_ , because, from (6.7) and (I.1.49), 

**==> picture [238 x 27] intentionally omitted <==**

**6.4 Problems** 231 

To prove the general case, use (I.8.15) and (6.42) recursively to obtain 

**==> picture [239 x 160] intentionally omitted <==**

**==> picture [348 x 269] intentionally omitted <==**

For _n_ = 2 _k_ , let _Z_ = med _(_ **X** _)_ = _V Yk_ + _(_ 1 − _V ) Yk_ +1, so that 

Similar calculations to (6.43) reveal that Pr _(_ med _(_ **X** _)_ ≤ _c)_ = 1 _/_ 2. ■ 

## **6.4 Problems** 

Human beings, who are almost unique in having the ability to learn from the experience of others, are also remarkable for their apparent disinclination to do so. (Douglas Adams, _Last Chance to See_ ) 

232 **Order statistics** 

The greatest obstacle to discovery is not ignorance – it is the illusion of knowledge. (Daniel J. Boorstin) 

- **6.1.** Let _X_ 1 _, X_ 2 _, X_ 3 be i.i.d. r.v.s, each with continuous density _fX_ . Compute 

   - **(a)** _p_ 0 = Pr _(X_ 1 _> X_ 2 _)_ , 

   - **(b)** _p_ 1 = Pr _(X_ 1 _> X_ 2 | _X_ 1 _> X_ 3 _)_ , 

   - **(c)** _p_ 2 = Pr _(X_ 1 _> X_ 2 | _X_ 1 _< X_ 3 _)_ . 

- ind 

- **6.2.** Let _Xi_ ∼ Exp _(λi)_ , _i_ = 1 _, . . . , n_ , and let _S_ = min _(Xi)_ . Derive a simple expression for Pr _(Xi_ = _S)_ . Hint: Use the conditional probability formula (I.8.40). The case with _n_ = 2 was illustrated in Example I.8.17 (taking _r_ = 1). 

- **6.3.** ⋆ Use repeated integration by parts to show that (6.1) is equivalent to (6.7). 

- **6.4.** Derive (6.18). 

- **6.5.** Let _X_ be an r.v. with p.d.f. _fX (x)_ = 2 _θ_[−][2] _x_ I _(_ 0 _,θ) (x)_ , for _θ >_ 0. 

   - **(a)** Derive E [ _X_ ] and the c.d.f. of _X_ . 

   - **(b)** Let _X_ 1 _, . . . , Xn_ be i.i.d. r.v.s each with p.d.f. _fX_ . Calculate _fM_ and E[ _M_ ], where _M_ = min _Xi_ . 

   - **(c)** Repeat for _M_ = max _Xi_ . 

- **6.6.** ⋆ Recall Example 6.11. The integral in (6.15) can be alternatively expressed as follows. Let _u_ = _(_ 1 − _v) / (_ 1 − _p)_ (so that _v_ = 1 − _u (_ 1 − _p)_ and d _v_ = − _(_ 1 − _p)_ d _u_ ) and use the hypergeometric function (5.28) (see Section 5.3) to obtain 

**==> picture [323 x 45] intentionally omitted <==**

or[4] 

**==> picture [247 x 20] intentionally omitted <==**

Following similar steps, derive the p.d.f. of _P_ for the more general case in which _P_ = _YiYj_ , 1 ≤ _i < j_ ≤ _n_ . 

Also construct a program to calculate the exact density (using the built-in function quadl to do numerical integration) and one to simulate _P_ . For _n_ = 8, _i_ = 3, and _j_ = 6, the density and a (scaled) histogram of simulated values of _P_ should look like those in Figure 6.10. 

- 4 Note the minor misprint in Johnson, Kotz and Balakrishnan (1994, p. 281, eq. 26.13b). 

**6.4 Problems** 233 

**==> picture [246 x 193] intentionally omitted <==**

**----- Start of picture text -----**<br>
3.5<br>3<br>2.5<br>2<br>1.5<br>1<br>0.5<br>0<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 6.10** Density for _n_ = 8, _i_ = 3, and _j_ = 6, along with a (scaled) histogram of simulated values of _P_ 

- **6.7.** Assume _X_ has density _fX (x)_ = _(_ 1 + _x)_[−][2] I _(_ 0 _,_ ∞ _) (x)_ . Define _Y_ = min _(X,_ 1 _)_ and _Z_ = max _(X,_ 1 _)_ . 

   - **(a)** What is _FY (y)_ , the c.d.f. of _Y_ ? 

   - **(b)** What is E [ _Y_ ]? 

   - **(c)** What is E [ _Z_ ]? 

   - **(d)** What is _fG (g)_ , where _G_ = ln _(_ 1 + _X)_ ? 

- **6.8.** Let _Xi_ i _._ ∼i _._ d _._ Unif _(_ 0 _,_ 1 _)_ with corresponding order statistics _X(i)_ , _i_ = 1 _,_ 2 _,_ 3. Calculate **(a)** Pr � _X(_ 1 _)_ + _X(_ 2 _) >_ 1�, **(b)** Pr � _X(_ 2 _)_ + _X(_ 3 _) >_ 1�, **(c)** E[�] _X(_ 1 _)_ � and V � _X(_ 1 _)_ �. 

- **6.9.** ⋆⋆ Let _X_ and _Y_ be independent random variables and set _V_ = min _(X, Y)_ and _W_ = max _(X, Y)_ . (Contributed by Walther Paravicini) 

   - **(a)** Derive the joint c.d.f. of _(V, W)_ . 

   - **(b)** If _X_ and _Y_ have a p.d.f., calculate the joint p.d.f. of _(V, W)_ . 

   - **(c)** Give explicit expressions for the joint c.d.f. and p.d.f. of _(V, W)_ when _X_ ∼ exp _(α)_ and _Y_ ∼ exp _(β)_ . 

- **6.10.** ⋆⋆ Assume _X_ 1 _, . . . , Xn_ i _._ ∼i _._ d _._ Unif _(α_ − _β, α_ + _β)_ with order statistics _X_ 1: _n_ ≤ · · · ≤ _Xn_ : _n_ and _n_ is odd, say _n_ = 2 _k_ + 1, _k_ ∈ N[+] . 

234 **Order statistics** 

   - **(a)** From the _Xi_ , construct random variables _Ui_ and _Ui_ : _n_ , _i_ = 1 _, . . . , n_ such that _Ui_ i _._ ∼i _._ d _._ Unif _(_ 0 _,_ 1 _)_ . 

   - ˆ 

   - **(b)** Compute the mean and variance of _α_ 1 := _Xn_ . 

   - **(c)** Find the distribution of _U(k_ +1 _)_ : _(_ 2 _k_ +1 _)_ . 

   - ˆ 

   - **(d)** Compute the mean and variance of _α_ 2 := _X(k_ +1 _)_ : _(_ 2 _k_ +1 _)_ . 

   - **(e)** Show that Cov _(U_ 1: _n, Un_ : _n)_ = _(n_ + 1 _)_[−][2] _(n_ + 2 _)_[−][1] . 

   - ˆ 

   - **(f)** Compute the mean and variance of _T_ = _α_ 3 :=[1] 2 _[(X]_[1:] _[n]_[ +] _[ X][n]_[:] _[n][)]_[.] 

   - **(g)** The three sample statistics _α_ ˆ _i_ provide an estimate of the population value of _α_ . Compare their variances for sample sizes _n_ = 1 _,_ 2 _, . . . ._ 

- **6.11.** ⋆ As a generalization of Example 6.15, derive the density of _Dj_ = _Yj_ +1 − _Yj_ for any _j_ , _j_ = 1 _, . . . , n_ − 1. 

- **6.12.** ⋆ Again recalling Example 6.15, derive both the density of _D_ 1 and that of _R_ using the difference formula (2.8). 

- **6.13.** ⋆⋆ Let _X_ 1 _, X_ 2 i _._ ∼i _._ d _._ Beta _(_ 2 _,_ 2 _)_ , i.e., _fX (x)_ = 6 _x (_ 1 − _x)_ I _(_ 0 _,_ 1 _) (x)_ , and define _S_ = min _(X_ 1 _, X_ 2 _)_ , _L_ = max _(X_ 1 _, X_ 2 _)_ and _R_ = _S/L_ . 

   - **(a)** Derive the p.d.f.s of _S_ and _L_ and their means and variances. 

   - **(b)** Explain (informally) why V _(S)_ = V _(L)_ . 

   - **(c)** Show that _fR (r)_ =[6] 5 _[r (]_[3][ −][2] _[r)]_[ I] _[(]_[0] _[,]_[1] _[)][ (r)]_[and][compute][E][ [] _[R]_[]][and][V] _[ (R)]_[.] 

   - **(d)** By simulating draws from _fR_ , compare the resulting kernel density to the algebraic one and examine the empirical mean and variance. 

   - **(e)** Calculate _c_ = Cov _(S, L)_ and Corr _(S, L)_ . 

   - **(f)** Obtain estimates of _c_ by equating the Taylor series approximations of _µR_ and _σR_[2][to][their][respective][true][values.] 

- **6.14.** ⋆⋆ Let _X_ 1 _, . . . , Xn_ i _._ ∼i _._ d _. fX (x)_ = _aθ_[−] _[a] x[a]_[−][1] I _(_ 0 _,θ) (x)_ and let _Yi_ be the _i_ th order statistic. 

   - **(a)** Derive the joint density _f_ **Z** _(_ **z** _)_ of the _Zj_ , _j_ = 1 _, . . . , n_ , where 

**==> picture [154 x 25] intentionally omitted <==**

- **(b)** State the density of each _Zj_ and verify that they are proper. 

- **(c)** Compute the expected value of _Zj_ . 

- **(d)** Verify that _(Y_ 1 _/Yn, . . . , Yn_ −1 _/Yn)_ is independent of _Yn_ . 

**6.4 Problems** 235 

- **6.15.** ⋆ Derive a closed-form expression for E [ ln _X_ ], where _X_ ∼ Beta _(a, b)_ and _b_ ≥ 1 is an integer. Confirm your result for the special case _a_ = _b_ = 1. 

- **6.16.** ⋆ Consider a circle with perimeter one, i.e., radius 1 _/_ 2 _π_ . Define the distance between two points on the circle as being the length of the shorter arc connecting the points.[5] 

   - **(a)** Two points are randomly and independently chosen on the circle. Calculate the probability that the two points are _not_ within a distance of _d_ from each other, 0 _< d <_ 1 _/_ 2. What if, instead of a circle, the two points are randomly and independently placed on a straight line of unit length? 

   - **(b)** Similarly, _n_ points, _n_ ≥ 2, are randomly and independently chosen on the circle. Calculate the probability that no two points are within a distance of _d_ from each other, 0 _< d <_ 1 _/n_ . (Take _n_ = 3 to begin with.) As before, what if a straight line is used? 

> 5 This is similar to Example 6a of Ross (1988, p. 225), which considers points on a straight line instead of a circle. 

## **PART III** 

# MORE FLEXIBLE AND ADVANCED RANDOM VARIABLES 

**==> picture [15 x 19] intentionally omitted <==**

**----- Start of picture text -----**<br>
7<br>**----- End of picture text -----**<br>


## **Generalizing and mixing** 

Normality is a myth; there never was, and never will be, a normal distribution. (Geary, 1947) 

In this and the subsequent chapters, we examine a selection of univariate distributions which extend, generalize, and/or nest some of the ones previously introduced. Those ‘more basic’ distributions encountered earlier are still of fundamental importance and arise ubiquitously in applications, but there is also a large number of settings in which more general structures are required. 

This chapter concentrates on some basic ideas concerning how distributions can be generalized. Section 7.1 illustrates some rudimentary methods, Section 7.2 considers r.v.s formed by taking a weighted sum of (usually simple and independent) r.v.s, and Section 7.3 is similar, but lets the _density_ of an r.v. be a weighted sum of (usually simple) densities. 

## **7.1 Basic methods of extension** 

Any Riemann integrable function _f_ on the real line which is positive over a support _S_ and such that _S[f (x)]_[ d] _[x]_[=][ 1][can][be][interpreted][as][a][p.d.f.,][and][similarly] for a mass function. It is, however, more appealing (and more practical) if the mass or density function _f_ possesses a tractable algebraic representation over the whole support. This is the case for most distributions encountered, though notable exceptions include the so-called class of Tukey lambda distributions, discussed in Section 7.1.4, and the class of stable Paretian distributions, discussed in Chapter 8.[1] In order to understand 

> 1 For an overview of the hundreds of known distributions, see, for example, Johnson, Kotz and Kemp (1993), Johnson, Kotz and Balakrishnan (1994, 1995) and Stuart and Ord (1994). Kleiber and Kotz (2003) provide a very nice survey of selected distributions appropriate for certain applications in economics and actuarial science. Some of the techniques discussed in this chapter are also applicable in the multivariate setting, and the interested reader is encouraged to begin with Kotz and Nadarajah (2004) and Genton (2004) and the references therein. 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

240 **Generalizing and mixing** 

how some of these distributions were derived, we present some basic methods for generalizing common distributions, such as those presented in Chapter I.7. 

## **7.1.1 Nesting and generalizing constants** 

Two or more families of distributions can often be _nested_ by constructing a probability density or mass function with one or more parameters such that, when these assume specific values, the p.d.f. or p.m.f. reduces to one of the special nested cases. 

- ⊖ _**Example 7.1**_ Consider the binomial and hypergeometric distributions. Their corresponding sampling schemes are quite disparate, and their p.m.f.s accordingly so. However, they can both be nested under the sampling scheme whereby, from an urn with _w_ white and _b_ black balls, a ball is drawn, and then replaced, _along with s balls of the same colour_ . This is repeated _n_ times. Let _X_ be the number of black balls drawn. Taking _s_ = 0 yields the binomial, while _s_ = −1 gives the hypergeometric. The p.m.f. of the general case is quite straightforward to derive, and can be expressed compactly as 

**==> picture [353 x 34] intentionally omitted <==**

this is referred to as the P´olya–Eggenberger distribution. this p.m.f. sums to one, use (I.9.7); see Stuart and Ord (1994, Section 5.13) or Johnson and Kotz (1977, Section 4.2), and the references therein for further detail. ■ 

- ⊚ _**Example 7.2**_ Recall that the location-zero, scale-one kernels of the normal and Laplace distributions are given by exp �− _x_[2] _/_ 2� and exp {−| _x_ |} _/_ 2, respectively. By replacing the fixed exponent values (2 and 1) with power _p_ , _p_ ∈ R _>_ 0, the two become nested. The resulting distribution is known as the _generalized exponential distribution_ (GED), with density 

**==> picture [275 x 24] intentionally omitted <==**

(recall also Problem I.7.16). The choice of name is unfortunate, but standard; it refers to the generalization of the exponent, _not_ the exponential distribution! It dates back at least to Subbotin (1923) and work by M.S. Bartlett (see Mudholkar, Freimer and Hutson, 1997) and was popularized within a Bayesian context in the classic 1973 book on Bayesian inference by George Box and George Tiao, where it is referred to as the exponential power distribution (see Box and Tiao, 1992, p. 157, and the references therein). 

The GED is commonly used in applications where model residuals have excess kurtosis relative to the normal distribution (or fat tails). Another distribution which nests the Laplace and normal is the hyperbolic, discussed in Sections I.7.2 and 9.5. ■ 

**7.1 Basic methods of extension** 241 

⊖ _**Example 7.3**_ The _generalized gamma_ distribution has p.d.f. 

**==> picture [332 x 27] intentionally omitted <==**

for _α, β, c_ ∈ R _>_ 0, and dates back at least to 1925. Special cases include the gamma _c_ ( _c_ = 1) and Weibull ( _α_ = 1). The reader should quickly verify that _Y_ = � _(X_ − _γ )/β_ � ∼ Gam _(α,_ 1 _)_ . See Johnson, Kotz and Balakrishnan (1994, p. 388) for details on the history, applications, and estimation issues. ■ 

The next two examples show how a constant numeric value (usually an integer) in the density can be replaced by a parameter which takes values in R or R _>_ 0. 

⊖ _**Example 7.4**_ Recall that the Student’s _t_ density with _n_ degrees of freedom is given by _ft (x_ ; _n)_ ∝[�] 1 + _x_[2] _/n_[�][−] _[(n]_[+][1] _[)/]_[2] . The exponent of 2 can be replaced by a parameter, say _d_ ; this gives rise to the _generalized Student’s t_ (GT) distribution, given by 

**==> picture [298 x 34] intentionally omitted <==**

with _Kd,ν_[−][1][=][ 2] _[d]_[−][1] _[ν]_[1] _[/d]_[B] � _d_[−][1] _, ν_ �, which the reader is invited to verify. This appears to have first been proposed by McDonald and Newey (1988). When a scale parameter is introduced, the Student’s _t_ becomes a special case, or is nested by, the GT (take _d_ = 2 and _ν_ = _n/_ 2). Also, just as the Student’s _t_ p.d.f. converges pointwise to the normal as _n_ →∞, _f_ GT → _f_ GED as _ν_ →∞. See Butler _et al._ (1990) and Bollerslev, Engle and Nelson (1994) for discussion of applications. ■ 

⊖ _**Example 7.5**_ Recall the type II Pareto distribution, with p.d.f. (I.7.29), 

**==> picture [223 x 27] intentionally omitted <==**

which can be written as 

**==> picture [347 x 38] intentionally omitted <==**

An _x_[0] term was introduced in the numerator of (7.4), which can be generalized to _x_ to a positive power. In particular, the r.v. _X_ is said to follow a _generalized (type II) Pareto distribution_ , denoted _X_ ∼ GPar II _(a, b, c)_ , if its density takes the form 

**==> picture [254 x 26] intentionally omitted <==**

242 **Generalizing and mixing** 

where _a_ and _b_ are shape parameters and _c_ is the scale parameter. To derive the constant of integration required in (7.5), let _u_ = _x/(c_ + _x)_ , which the reader can easily verify leads to 

**==> picture [271 x 27] intentionally omitted <==**

If _a_ = 1, then _B (_ 1 _, b)_ = _b_[−][1] and (7.6) reduces to (I.7.29). Using the same substitution, it is easy to see that 

**==> picture [193 x 26] intentionally omitted <==**

which implies, after a little that 

**==> picture [299 x 25] intentionally omitted <==**

which reduce to the moments given in (I.7.32) for _a_ = 1 and _c_ = 1. 

_**Remark**_ **:** The extension to (7.5) actually involved a change of the functional form of density (I.7.29), and so is not as immediate as the Student’s _t_ extension above, but Example 7.18 below will demonstrate how the generalized Pareto arises in a natural way. In fact, one could have taken a different functional form which nests (I.7.29); see Example 7.6 below. ■ 

The previous examples worked directly with the p.m.f. or p.d.f. to arrive at more general distributions, but use of any one-to-one function of a density can be used, most notably the c.d.f. or the characteristic function (c.f.). Both of these, however, are subject to constraints (see Section I.4.1.1 for the c.d.f., and Section 1.2.3 for the c.f.). Use of these is demonstrated in the next few examples. 

- ⊚ _**Example 7.6**_ As introduced in Section I.7.1, the type II Pareto survivor function is given by _F(x_ ; _b)_ = 1 − _F(x_ ; _b)_ = I _(_ −∞ _,_ 0] _(x)_ + _(_ 1 + _x)_[−] _[b]_ I _(_ 0 _,_ ∞ _)(x)_ . This can be generalized to 

**==> picture [282 x 26] intentionally omitted <==**

for _(a, b)_ ∈ R[2] ≥0[\] _[ (]_[0] _[,]_[ 0] _[),][c]_[ ∈][R] _[>]_[0][,][which nests][the][exponential and][the][type][II Pareto,] and is referred to as the _type III Pareto distribution_ ; see Johnson, Kotz and Balakrishnan (1994, p. 575).[2] Observe that the tail behaviour for _a_ and _b_ nonzero is neither exponential nor power; one could describe the distribution as having ‘semi-heavy tails’. 

Figure 7.1 plots the tail probabilities (survivor function) in several ways to indicate the interesting behaviour of this c.d.f. ■ 

> 2 Johnson, Kotz and Balakrishnan (1994, p. 575) have _c_ in the numerator of (7.7) instead of _cb_ , which would imply that lim _x_ →0 _F(x_ ; _a, b, c)_ ̸= 1, so presumably the use of _c[b]_ is correct. 

**7.1 Basic methods of extension** 243 

**==> picture [358 x 324] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.2<br>0.15<br>0.1 NK WY<br>CUNY,<br>0.05 MAAGWCA<br>PYRRRRQ<br>0<br>2<br>1.5 1<br>0.8<br>0.6<br>0.4<br>1 0 0.2<br>b<br>a<br>0.5 0.35<br>a = 0.0 b = 0<br>0.45 Pr(X>x) vs. x a = 0.1 0.3 Pr(X>x) vs. x b = 1<br>0.4 a = 0.5 b = 2<br>- _ |<br>0.25<br>0.35<br>0.3 0.2<br>0.25<br>0.15<br>0.2<br>0.15 0.1<br>0.1<br>0.05<br>0.05<br>0 0<br>1 2 3 4 5 6 7 8 1 K 1.5 2 2.5 e 3 3.5 4 4.5 5<br>**----- End of picture text -----**<br>


**Figure 7.1** (Top) Pr _(X >_ 4 _)_ , as given by (7.7), with _c_ = 1, as a function of parameters _a_ and _b_ . (Bottom) Pr _(X > x)_ versus _x_ for _b_ = 1 (left) and _a_ = 1 (right) 

⊚ _**Example 7.7**_ The c.d.f. of the exponential distribution, 1 − e[−] _[λx]_ , is naturally generalized to 

**==> picture [231 x 25] intentionally omitted <==**

which is a proper c.d.f. for _β >_ 0. It is the c.d.f. of a Weibull random variable, where _x_ 0 and _σ >_ 0 are location and scale parameters respectively, and _β >_ 0 is the ‘power’ parameter. This easily leads to the p.d.f. as given in (I.7.19), i.e., 

**==> picture [298 x 25] intentionally omitted <==**

which itself is not an ‘immediate’ generalization of the exponential p.d.f. obtained just by introducing an exponent. ■ 

244 **Generalizing and mixing** 

**==> picture [182 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.8<br>1.6<br>1.4<br>1.2<br>1<br>0.8<br>0.6<br>0.4<br>0.2<br>0<br>0 0.5 1 1.5 2 2.5 3<br>**----- End of picture text -----**<br>


**Figure 7.2** The density on the half line corresponding to _ϕY (t)_ = _(_ 1 + | _t_ | _[α] )_[−][1] , 0 _< α_ ≤ 2, for _α_ = 1 (solid), _α_ = 1 _._ 5 (dashed) and _α_ = 2 (dash-dotted). The latter corresponds to the Laplace 

- ⊖ _**Example 7.8**_ The c.f. of a standard Laplace random variable _X_ is 

**==> picture [113 x 24] intentionally omitted <==**

from (5.12). A natural generalization is to relax the quadratic exponent, giving _ϕY (t)_ = _(_ 1 + | _t_ | _[α] )_[−][1] . This is a valid c.f. for 0 _< α_ ≤ 2 (shown by Y. Linnik), and the corresponding p.d.f. is unimodal (shown by R. Laha); see Lukacs (1970, p. 97) for details and references. The p.d.f. must also be symmetric, because the c.f. is real (see Section 1.2.3). 

Use of the p.d.f. inversion formula and a program similar to that in Listing 1.3 allows the density to be computed. Figure 7.2 shows (half of) the p.d.f. for several values of _α_ . As _α_ decreases from 2, the centre becomes more peaked and the tails become heavier. ■ 

⊛ _**Example 7.9**_ Recall Example 1.21, which inverted the characteristic function (c.f.) _ϕZ (t)_ = e[−] _[t]_[2] _[/]_[2] to show that _Z_ ∼ N _(_ 0 _,_ 1 _)_ , and Example 1.22, which inverted the c.f. _ϕX (t)_ = e[−] _[c]_[|] _[t]_[|] , for _c >_ 0, to show that _X_ ∼ Cau _(c)_ . The two c.f.s are easily nested as (omitting the scale parameter) _ϕ (t_ ; _α)_ = exp {−| _t_ | _[α]_ }. It turns out that this is a valid c.f. for 0 _< α_ ≤ 2, and is the c.f. of a random variable which is very important both in theory and in practice, and which we will further discuss in Chapter 8. ■ 

## **7.1.2 Asymmetric extensions** 

Many stochastic phenomena exhibit an asymmetric probability structure, i.e., their densities are skewed. A variety of ways of introducing asymmetry into an existing density exist, several of which are now discussed. Note that some methods are more general than others. 

**7.1 Basic methods of extension** 245 

1. O’Hagan and Leonard (1976) and, independently and in more detail, Azzalini (1985) consider the asymmetric generalization of the normal distribution given by 

**==> picture [253 x 11] intentionally omitted <==**

where, adopting the notation in Azzalini (1985), SN stands for ‘skew normal’, and _φ_ and _�_ are the standard normal p.d.f. and c.d.f., respectively. Clearly, for _λ_ = 0, _f_ SN reduces to the standard normal density, while for _λ_ ̸= 0, it is skewed. To see that (7.8) is a proper density function, we first prove a simple and intuitive result. Let _X_ and _Y_ be independent, continuous r.v.s, both with p.d.f.s symmetric about zero. From (I.8.41), 

**==> picture [179 x 25] intentionally omitted <==**

and setting _z_ = − _y_ and using the facts from symmetry that, for any _z_ ∈ R, _FX (_ − _z)_ = 1 − _FX (z)_ and _fY (y)_ = _fY (_ − _y)_ , 

**==> picture [306 x 25] intentionally omitted <==**

so that _P_ = 1 _/_ 2. 

Based on this result, as in Azzalini (1985, Lemma 1), and noting that the density of _λY_ is symmetric about zero, (I.8.41) and the previous result imply 

**==> picture [185 x 25] intentionally omitted <==**

so that, from the symmetry of the standard normal distribution, the integral over R of _f_ SN _(z_ ; _λ)_ is unity. 

One of the appealing properties of the SN distribution which separates it from alternative, more _ad hoc_ methods of inducing skewness into a symmetric density is that, if _X_ ∼ SN _(λ)_ , then _X_[2] ∼ _χ_ 1[2][.][This][is][valuable][for][statistical][inference,][and][is] proven in Azzalini (1985). 

_**Remark**_ **:** Further aspects of the SN distribution, including more detailed derivation of the moments, methods of simulation, and the relation to truncated normal, are investigated by Henze (1986), while Azzalini (1986) proposes a skewed extension of the GED class of distributions. An extension to the multivariate normal setting, with emphasis on the bivariate case, is detailed in Azzalini and Dalla Valle (1996), and also discussed in the review article of Dalla Valle (2004). Azzalini and Capitanio (2003) develop a method of extension which gives rise to a multivariate skewed Student’s _t_ distribution. ■ 

2. Fern´andez and Steel (1998) popularized the simple method of introducing asymmetry into a symmetric, continuous density by taking 

**==> picture [300 x 24] intentionally omitted <==**

246 **Generalizing and mixing** 

where _f (z)_ = _f (_ | _z_ | _)_ and _θ >_ 0. For _θ_ = 1, the density is symmetric, while for 0 _< θ <_ 1, the distribution is skewed to the left and otherwise to the right. Examples include application to the Student’s _t_ distribution, resulting in, say, the Fern´andez– Steel4 _t_ distribution _f_ FS−t _(z_ ; _ν, θ)_ , given by (7.9) with _f (z_ ; _ν)_ from (I.7.45). This was applied in Fern´andez and Steel (1998), and even earlier in Hansen (1994, p. 710). Another popular case is application to the GED (7.1), resulting in the p.d.f. 

**==> picture [311 x 32] intentionally omitted <==**

_θ, d_ ∈ R _>_ 0, and where _Kd,θ_[−][1][=] � _θ_ + _θ_[−][1][�] _d_[−][1] _�_ � _d_[−][1][�] . This distribution is applied in Fern´andez, Osiewalski and Steel (1995) and similar constructions are examined in great detail in Ayebo and Kozubowski (2003) and Komunjer (2006). Problem 7.7 discusses properties of a distribution which nests those given in (7.3) and (7.10) and has been found to be particularly useful in certain financial applications. 

3. From the so-called generalized exponential family of distributions, Lye and Martin (1993) derive a variety of flexible distributions, one class of which is given by 

**==> picture [341 x 32] intentionally omitted <==**

_**θ**_ = _(θ_ 1 _, . . . , θM )_ , with integrating constant _K_ not available in closed form. This nests the Student’s _t_ , for which _θ_ 1 = 0, _θ_ 2 = − �1 + _γ_[2][�] _/_ 2 and _θi_ = 0, _i >_ 2. The highly parsimonious special case of (7.11) takes _θi_ = 0 for _i >_ 2, i.e., with a slight change of notation, 

**==> picture [325 x 27] intentionally omitted <==**

with _θ_ ∈ R, _ν_ ∈ R _>_ 0 and the constant _K_ obtained through numerical integration. For _θ_ = 0, density (7.12) coincides with that of a Student’s _t_ with _ν >_ 0 degrees of freedom, and is otherwise skewed to the left (right) for negative (positive) _θ_ . As a simple extension of (7.12), consider 

**==> picture [331 x 42] intentionally omitted <==**

_d_ ∈ R _>_ 0, which is still asymmetric for _θ_ ̸= 0, but now nests the GT density (7.3) as well. Figure 7.3 shows the density for a several parameter constellations. 

4. Jones and Faddy (2003) suggest an asymmetric generalization of Student’s _t_ , with density 

**==> picture [334 x 45] intentionally omitted <==**

**7.1 Basic methods of extension** 247 

**==> picture [195 x 295] intentionally omitted <==**

**----- Start of picture text -----**<br>
v = 3  d = 1<br>0.6 v = 3  d = 2<br>v = 3  d = 3<br>0.5<br>0.4<br>0.3<br>0.2<br>0.1<br>0<br>−8 −6 −4 −2 0 2<br>0.5<br>v = 1  d = 2<br>0.45 v = 2  d = 2<br>0.4 v = 3  d = 2<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−8 −6 −4 −2 0 2<br>**----- End of picture text -----**<br>


**Figure 7.3** Density (7.13) with skewness parameter _θ_ = −2 

where _a, b_ ∈ R _>_ 0 and _C_[−][1] = _B (a, b) (a_ + _b)_[1] _[/]_[2] 2 _[a]_[+] _[b]_[−][1] . If _a < b_ ( _a > b_ ), then _S_ is negatively (positively) skewed, while _S_ ∼ _t (_ 2 _a)_ if _a_ = _b_ . Further properties of this interesting density are explored in Problem 7.8. 

5. Via continuous mixture distributions, the topic of Section 7.3.2 and Chapter 9, asymmetry can be incorporated into certain densities in a very natural way. 

The generalized logistic (GL) distribution is another example of an asymmetric extension. It is discussed in Problem 7.6. 

## **7.1.3 Extension to the real line** 

Let _X_ be a continuous r.v. with p.d.f. _fX_ and support on R _>_ 0 and define _Y_ to be an r.v. with p.d.f. 

**==> picture [86 x 22] intentionally omitted <==**

248 **Generalizing and mixing** 

Then the distribution of _Y_ is obtained by the p.d.f. of _X_ onto _(_ −∞ _,_ 0 _)_ and rescaling. The Laplace is probably the most prominent example, whereby _X_ ∼ Exp _(λ)_ with _fX(x)_ = _λ_ e[−] _[λx]_ and _Y_ ∼ Lap _(_ 0 _, σ)_ with _σ_ = 1 _/λ_ and _fY (y)_ = exp {−| _y_ | _/σ_ } _/(_ 2 _σ)_ . 

- ⊖ _**Example 7.10**_ The _double Weibull_ distribution with location zero can also be derived from the usual Weibull distribution via this type of extension. If _Y_ is an r.v. which follows the double Weibull distribution with shape _β >_ 0 and scale _σ >_ 0, we write _Y_ ∼ DWeib _(β, σ)_ , where 

**==> picture [310 x 25] intentionally omitted <==**

When _β_ = 1, _Y_ reduces to a Laplace random variable. Dividing _Y_ by _σ_ removes the scale term, say _S_ = _Y/σ_ ∼ DWeib _(β,_ 1 _)_ . Its c.d.f. _FS_ is straightforwardly obtained; for _x_ ≤ 0, use _u_ = _(_ − _y)[β]_ to get 

**==> picture [310 x 57] intentionally omitted <==**

and for _x_ ≥ 0, a similar calculation (or, better, use of the symmetry relation _FS(x)_ = 1 − _FS(_ − _x)_ ) gives _FS (x)_ = 1 − exp �− _x[β]_[�] _/_ 2. 

From the symmetry of the density, the mean of _Y_ is clearly zero, though a location parameter _µ_ could also be introduced in the usual way. Estimation of the resulting three parameters and the distribution of the order statistics from an i.i.d. sample were investigated by Balakrishnan and Kocherlakota (1985). 

For the variance, as _σ_ is a scale parameter, V _(Y)_ = _σ_[2] V _(S)_ = _σ_[2] E � _S_[2][�] . Similar to the derivation in (I.7.21) and using symmetry, it follows with _u_ = _s[β]_ that 

**==> picture [326 x 25] intentionally omitted <==**

or V _(Y)_ = _σ_[2] _�(_ 1 + 2 _/β)_ . As a check, when _β_ = 1, this reduces to 2 _σ_[2] , the variance of the Laplace distribution. ■ 

- ⊖ _**Example 7.11**_ (Example 7.10 cont.) One simple method of introducing asymmetry into (7.15) is the following. Define the _asymmetric double Weibull_ density as 

**==> picture [254 x 32] intentionally omitted <==**

where _β_[−] and _β_[+] denote the shape parameters on the left ( _z <_ 0) and right support ( _z_ ≥ 0), respectively. Clearly, if _β_[−] ̸= _β_[+] , the density will be asymmetric. Letting _Z_ ∼ 

**7.1 Basic methods of extension** 249 

ADWeib � _β_[−] _, β_[+] _,_ 1�, the c.d.f. is straightforwardly seen to be _FZ (x)_ = exp�− _(_ − _x)[β]_[−][�] _/_ 2 for _x_ ≤ 0 and _FZ (x)_ = 1 − exp�− _x[β]_[+][�] _/_ 2 for _x >_ 0. Similarly, 

**==> picture [180 x 25] intentionally omitted <==**

and 

**==> picture [191 x 26] intentionally omitted <==**

from which the variance can be calculated. The expected shortfall (I.8.38) of _Z_ is also easily derived: for _x <_ 0, 

**==> picture [253 x 24] intentionally omitted <==**

The ADWeib has been found useful for modelling asset returns, particularly extreme events; see Mittnik, Paolella and Rachev (1998). ■ 

## **7.1.4 Transformations** 

Nonlinear transformations of r.v.s can give rise to more complicated (and often quite interesting) density functions. We consider two such cases. 

The is a particularly well-known one, and takes the form 

**==> picture [236 x 13] intentionally omitted <==**

for _U_ ∼ Unif _(_ 0 _,_ 1 _)_ , where _a >_ 0 and _λ_ ̸= 0. This results in the _Tukey lambda_ class of distributions (Tukey, 1962).[3] In the limiting case of _λ_ → 0, _X_ = ln _(U[a] / (_ 1 − _U))_ . For _a_ = 1, the density is symmetric. If _λ_ ̸= 0, then 

**==> picture [264 x 26] intentionally omitted <==**

where _u_ = _u (x)_ is given implicitly by the solution to _x_ = _(au[λ]_ − _(_ 1 − _u)[λ] )/λ_ . This will not have a closed-form solution in general. For _a_ = 1 and _λ_ = 2 it does, with _x_ = _(u_[2] − _(_ 1 − _u)_[2] _)/_ 2 = _u_ − 1 _/_ 2, so that _fX (x_ ; _λ_ = 2 _)_ = I _(_ −0 _._ 5 _,_ 0 _._ 5 _) (x)_ , i.e., a locationshifted uniform. Generalizations of (7.18) and other transformations of uniform deviates have been proposed; see Johnson, Kotz and Balakrishnan (1994, Ch. 12, Section 4.3). 

To view the Tukey lambda density graphically, take a grid of values over the interval _(_ 0 _,_ 1 _)_ , say _u_ = 0 _._ 01 _,_ 0 _._ 02 _, . . . ,_ 0 _._ 99, compute the corresponding vector of _x_ -values, 

> 3 After John W. Tukey, 1915–2000. Articles honoring Tukey’s accomplishments include Kafadar (2001) and Thompson (2001), as well as the set of memorial articles in Vol. 30 of _Annals of Statistics_ , December 2002. 

250 **Generalizing and mixing** 

and plot _x_ against _fX (x)_ . Except for the two cases _λ_ = 1 and _(a_ = 1 _, λ_ = 2 _)_ , the resulting grid of _x_ -values will not be equally spaced. When using a tight enough grid of _u_ -values, however, this will not be (visually) important. Matlab code for doing this is as follows: 

a=1; lam=0.135; u=0.01:0.01:0.99; xgrid=(a * u.^lam - (1-u).^lam)/lam; f = 1./( a * u.^(lam-1) + (1-u).^(lam-1) ); plot(xgrid,f) 

Clearly, a grid of (equally spaced) _x_ -values over (a certain portion of) the support could be chosen and, for each point, _u (x)_ obtained numerically, from which _fX (x_ ; _λ)_ can then be computed. This entails much more computation, though it might be desirable in certain contexts. Listing 7.1 gives a Matlab program to do this. 

function u=tukeysolve(a,lambda,xgrid) u=zeros(length(xgrid),1); old=0.001; % just a guess opts = optimset(’Display’,’Off’,’tolf’,1e-6); for i=1:length(xgrid) x=xgrid(i); u(i) = fsolve(@tukeysolve_,old,opts,x,a,lambda); old=u(i); % use previous value as new start value end function f=tukeysolve_(u,x,a,lambda) f = x - (a * u^lambda - (1-u)^lambda)/lambda; 

**Program Listing 7.1** Solves for a vector of _u_ -values, given a vector of _x_ -values, to be used with the Tukey lambda density 

Figure 7.4 shows _fX (x_ ; _a, λ)_ for three combinations of _a_ and _λ_ , exhibiting its ability to (i) approach normality,[4] (ii) exhibit excess kurtosis (fat tails), and (iii) be skewed. 

One of the most important uses of the Tukey lambda and similar distributions arises in simulation. In particular, if details of the small-sample behaviour (i.e., distributional properties) of a statistical procedure or test statistic are desired for which analytic results are not available, one can simulate its performance using computer-generated r.v.s. As uniform transformed r.v.s such as Tukey lambda are simple to generate, they are a useful candidate. Furthermore, it is often the case that the theoretical properties of a particular statistic are known under, say, the assumption that the errors in the model are precisely normally distributed, but not otherwise (a good example being the classic _t_ -statistic for normal means). The researcher can then choose parameter values (such as _a_ and _λ_ for the Tukey lambda distribution) which correspond to the properties of interest, e.g., approximately normally distributed but with ‘fat tails’ and negative skewness. 

> 4 In fact, values _a_ = 1 and _λ_ = 0 _._ 135 are those for which the density is closest to a (scaled) normal distribution; see Johnson, Kotz and Balakrishnan (1994, p. 41) for discussion and references. 

**7.1 Basic methods of extension** 251 

**==> picture [181 x 138] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−6 −4 −2 0 2 4 6<br>**----- End of picture text -----**<br>


**Figure 7.4** Tukey lambda density for _a_ = 1 and _λ_ = 10[−][7] (solid), _a_ = 1 and _λ_ = 0 _._ 135 (dashed) and _a_ = 2 and _λ_ = 0 _._ 1 (dotted) 

Our second example is the _inverse hyperbolic sine_ (IHS) distribution, introduced by Johnson (1949), and also referred to as the _SU_ distribution. It is a flexible, asymmetric and leptokurtic distribution whose inverse c.d.f. is straightforwardly calculated, and has found recent use in empirical finance studies; see Brooks _et al._ (2005) and Choi, Nam and Arize (2007). The r.v. _Y_ ∼ IHS _(λ, θ)_ if 

**==> picture [287 x 12] intentionally omitted <==**

or, with _Z_ ∼ N _(_ 0 _,_ 1 _)_ , _Y_ = sinh _(λ_ + _θZ)_ . As sinh[−][1] is a nondecreasing function of its argument, the p.d.f. is straightforwardly obtained by transformation, giving 

**==> picture [305 x 38] intentionally omitted <==**

From the relation between _Z_ and _Y_ , the c.d.f. is also easily derived, using the substitution 

**==> picture [317 x 25] intentionally omitted <==**

to get 

**==> picture [353 x 61] intentionally omitted <==**

where _�_ is the standard normal c.d.f., and the median of _Y_ is sinh _(λ)_ . For the inverse c.d.f., 

**==> picture [316 x 14] intentionally omitted <==**

252 **Generalizing and mixing** 

**==> picture [194 x 144] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−5 0 5 10<br>**----- End of picture text -----**<br>


**Figure 7.5** Kernel density (solid) based on 5000 simulated IHS r.v.s, for _λ_ = 2 _/_ 3 and _θ_ = 1, computed via relation (7.19) and using the Matlab sinh function, and the true density (7.20) (dashed) 

The formulae for the mean, variance, and the third and fourth central moments were given in Johnson (1949) to be, with _ω_ = exp _(θ_[2] _)_ , 

**==> picture [302 x 98] intentionally omitted <==**

Figure 7.5 shows the true and simulated density for _λ_ = 2 _/_ 3 and _θ_ = 1. To verify the c.d.f. (7.21) graphically, let _Y_ be a vector of _n_ simulated _SU_ r.v.s. The empirical c.d.f. is obtained by plotting the sorted _Y_ values on the _x_ -axis against the vector _(_ 1 _,_ 2 _, . . . , n)/n_ . This can then be compared to an overlaid plot of (7.21). 

## **7.1.5 Invention of flexible forms** 

Yet another possibility for creating density functions is ‘simply’ to suggest a mathematical function which possesses a desirable set of characteristics. A nice example of this is the so-called _generalized lambda distribution_ (GLD), introduced by Ramberg and Schmeiser (1974). Let _X_ ∼ GLD _(λ_ 1 _, λ_ 2 _, λ_ 3 _, λ_ 4 _)_ . The distribution of _X_ is not defined by its p.d.f. _fX_ or its c.d.f. _FX_ , but rather by its quantile function 

**==> picture [281 x 26] intentionally omitted <==**

**7.1 Basic methods of extension** 253 

where this _FX (QX (p))_ = _p_ . Let _**λ**_ = _(λ_ 1 _, λ_ 2 _, λ_ 3 _, λ_ 4 _)_ . The support of _X_ is given by the interval[�] lim _p_ →0+ _fX (QX (p)) ,_ lim _p_ →1− _fX (QX (p))_ �, and can have finite or infinite left or right tails, depending on _**λ**_ . Regions of R[4] for which _**λ**_ gives rise to proper densities are somewhat complicated and are discussed in detail in the book-length treatment of the GLD by Karian and Dudewicz (2000). 

Letting _xp_ = _QX (p)_ , we have _FX_ � _xp_ � = _p_ , so that d _p/_ d _xp_ = _fX_ � _xp_ �. Thus, the density can be expressed as 

**==> picture [348 x 25] intentionally omitted <==**

a large number of shapes typically associated with traditional density functions, such as uniform, beta, gamma, Weibull, normal, Student’s _t_ , F, and Pareto, and so provides the researcher with a single distribution capable of modelling data with a wide variety of possible characteristics. This is valuable because, for many statistical applications, it is not clear _a priori_ what distribution (if any) is appropriate for the data at hand. Karian and Dudewicz (2000) demonstrate the GLD’s ability to closely approximate the aforementioned densities (and others), as well as discussing applications to real data sets and methods of parameter estimation. 

Furthermore, it is straightforward to generate GLD r.v.s, so that it can be used for simulation studies (as discussed above in Section 7.1.4). Similar to the discussion of the probability integral transform in Chapter I.7, let _QX_ be the quantile function for _X_ ∼ GLD _(_ _**λ** )_ . If _U_ ∼ Unif _(_ 0 _,_ 1 _)_ , then _QX (U)_ is an r.v. such that 

**==> picture [302 x 29] intentionally omitted <==**

i.e., _QX (U)_ has the same c.d.f. as _X_ . Thus, if _Ui_ i _._ ∼i _._ d _._ Unif _(_ 0 _,_ 1 _)_ and _Xi_ = _QX (Ui)_ , then _Xi_ i _._ ∼i _._ d _._ GLD _(λ)_ . 

_**Remark**_ **:** Keep in mind that the GLD and similar ‘flexible forms’ are parametric in nature, i.e., no matter how flexible they are, they are still functions of a finite number of parameters (e.g., four in the case of the GLD) and are limited in their variety of shapes and properties. As an important example, the GLD is unimodal, but there are situations for which bimodal (or multimodal) data exist. There do exist parametric forms which are extremely flexible and multimodal, such as the mixed normal (see Section 7.3 below), but gain this flexibility by having a potentially large number of parameters; this is a problem when they need to be estimated from a relatively small amount of data. 

An alternative is to employ so-called _nonparametric methods_ , which ‘let the data speak for themselves’ by not imposing a particular form. They too, however, require ‘tuning parameters’ to be specified, which embody certain assumptions about the data which might not be known. As in all situations involving uncertainty, there are no ‘best’ methods in all senses. ■ 

254 **Generalizing and mixing** 

## **7.2 Weighted sums of independent random variables** 

_n_ Define the r.v. _X_ as _X_ = »u _i_ =1 _[a][i][X][i]_[,][where][the] _[X][i]_[are][independent][r.v.s][and][the] _[a][i]_ are known, real constants, _i_ = 1 _, . . . , n_ . Various well-known distributions are such that their r.v.s can be expressed as such a weighted sum, including the binomial, negative binomial, and gamma distributions, the properties of which should already be familiar. These cases just mentioned all require constraints on the parameters of the components, e.g., the binomial is a sum of independent Bernoulli r.v.s, each of which has the same probability parameter _p_ . By relaxing this assumption, quite a variety of flexible and useful distributions can be obtained. 

ind Note that, if _Xi_ ∼ N _µi, σi_[2][,] _[i]_[=][ 1] _[, . . . , n]_[,][then] _[X]_[is][also][normally][distributed] with parameters E [ _X_ ] = _ni_ =1 _[a][i][µ][i]_[and][V] _[ (X)]_[ =] _n_ =1 _[a] i_[2] _[σ]_[ 2][.][More][generally,][if] **[X]**[ =] _n (X_ 1 _, . . . , Xn)_ ∼ N _(_ _**µ** ,_ zy _)_ , then _X_ = _i_ =1 _[a][i][X][i]_[∼][N] _[µ, σ]_[ 2][,][with][expressions][for] _[µ]_ and _σ_[2] given in fact 6 of Section 3.2. Such convenient results rarely hold. 

⊖ _**Example 7.12**_ The exact p.m.f. and c.d.f. of the sum of two independent binomially distributed r.v.s with different values of _p_ were developed using the discrete convolution formula in Section I.6.5. More generally, if _Xi_ ind∼ Bin _(ni, pi)_ and _X_ = »u _ki_ =1 _[X][i]_[,] _k_ then, with _qi_ = 1 − _pi_ , the m.g.f. of _X_ is M _X(s)_ = I] _i_ =1 _[(p][i]_[e] _[s]_[+] _[ q][i][)][n][i]_[,][and][the][c.f.][is] _ϕX(t)_ = M _X(it)_ . The m.g.f. was used in Example 2.7 to compute the p.m.f. Similarly, the sum of geometric (or negative binomial) r.v.s with different success probabilities was examined in Examples 2.8 and 5.3 (in the context of the occupancy distribution) and Problems I.6.7 and 5.4. ■ 

The previous example considered discrete r.v.s. Sums of continuous random variables are computed similarly, examples of which were the convolution of independent normal and Laplace r.v.s (Example 2.16) and the convolution of independent normal and gamma r.v.s (Example 2.19). The important case of weighted sums of independent _χ_[2] r.v.s arises when studying the linear regression and time series models; this will be examined in detail in Section 10.1. 

## **7.3 Mixtures** 

If you are out to describe the truth, leave elegance to the tailor. 

(Albert Einstein) 

Mixtures are a very general class of distributions which has enormous scope for application. We present the basic details for two special cases, namely countable and continuous mixtures, and refer the reader to other sources for more information, in particular, Johnson, Kotz and Kemp (1993, Ch. 8) for a solid introduction and overview, and the books by Everitt and Hand (1981), Titterington, Smith and Makov (1985) and McLachlan and Peel (2000). See also Bean (2001, Section 4.6). 

**7.3 Mixtures** 255 

## **7.3.1 Countable mixtures** 

There are many situations in which the random variable of interest, _X_ , is actually the realization of one of _k_ random variables, say _X_ 1 _, . . . , Xk_ , but from which one it came is unknown. The resulting r.v. is said to follow a _finite mixture distribution_ . Denote the p.m.f. or p.d.f. of _Xi_ as _fX_ | _i_ , _i_ = 1 _, . . . , k_ , to make the dependence on _i_ explicit. Then the p.m.f. or p.d.f. of _X_ is given by 

**==> picture [297 x 47] intentionally omitted <==**

where the _λi_ are referred to as the _mixture component weights_ . 

- ⊛ _**Example 7.13**_ A popular and very useful model is the _k_ -component mixed normal, _k_ ∈ N, with _k_ in practice often very small, usually not more than 4. An r.v. _X_ with this distribution is designated as _X_ ∼ MixN _(_ _**µ** ,_ _**σ** ,_ _**λ** )_ , with density 

**==> picture [343 x 46] intentionally omitted <==**

As a simple illustration, imagine an electronic device which records outcomes _X_ which are N _(_ 0 _,_ 1 _)_ , but occasionally makes an error, the outcomes of which are random and distributed N _(_ 0 _,_ 5 _)_ . Then, if the ‘success rate’ is _λ_ , 0 _< λ <_ 1, the p.d.f. of _X_ is _λφ (x_ ; 0 _,_ 1 _)_ + _(_ 1 − _λ) φ (x_ ; 0 _,_ 5 _)_ , where _φ_ denotes the normal p.d.f. This is sometimes referred to as a _contaminated normal distribution_ . It is crucial to realize that _X_ is _not_ the weighted sum of two normal random variables (and thus itself normally distributed) but rather a random variable whose p.d.f. is a weighted sum of two p.d.f.s. The distinction lies in the fact that only one of the two random variables is realized, which one, however, not being known. 

Figure 7.6 shows a mixed normal density with three components (and two modes). The right tail is relatively much fatter than the left one and, with enough components, can mimic a true fat-tailed density (with a power law) for a given range of _x_ , but, as _x_ increases, the tail eventually resumes its exponential behaviour and dies out quickly.[5] ■ 

The form (7.24) of the p.m.f. or p.d.f. of an r.v. _X_ with can be further understood by introducing a discrete random variable, _C_ , with support _C_ = {1 _, . . . , k_ }, and p.m.f. _fC (c)_ = Pr _(C_ = _c)_ = _λc_ , _c_ ∈ _C_ , _λc_ ∈ _(_ 0 _,_ 1 _)_ ,[�] _[k] c_ =1 _[λ][c]_[=][ 1.] 

> 5 For further details on the history of the mixed normal and its range of applications, see McLachlan and Peel (2000, Sections 1.5, 3.6 and 4.7) and the references therein. Schilling, Watkins and Watkins (2002) provide an interesting and informative discussion of the two-component case in the context of human heights and the conditions for bimodality of the distribution. For a brief survey of the use of the mixed normal distribution in finance, see Haas, Mittnik and Paolella (2004a,b), in which conditional time-varying mixed normal structures are used for modelling the volatility dynamics of financial markets. 

256 **Generalizing and mixing** 

**==> picture [186 x 142] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.2<br>0.18<br>0.16<br>0.14<br>0.12<br>0.1<br>0.08<br>0.06<br>0.04<br>0.02<br>0<br>−8 −6 −4 −2 0 2 4 6 8<br>**----- End of picture text -----**<br>


**Figure 7.6** Mixed normal density (7.25) with _**µ**_ = _(_ −2 _,_ 1 _,_ 1 _)_ , _**σ**_ = _(_ 1 _,_ 1 _,_ 3 _)_ and _**λ**_ = _(_ 0 _._ 4 _,_ 0 _._ 3 _,_ 0 _._ 3 _)_ (solid) and the individual weighted components (dotted) 

The realization of _C_ indicates the component p.m.f. or p.d.f. from which _X_ is to be drawn. Thus, the p.m.f. or p.d.f. of _X_ is, from the total probability formula (I.8.16),[6] 

**==> picture [345 x 44] intentionally omitted <==**

That is, _X_ is nothing but a marginal distribution computed from the joint distribution of _X_ and _C_ , _fX,C_ = _fX_ | _CfC_ . 

For any _k_ ∈ N, _X_ is a finite mixture; with _k_ = ∞, _C_ becomes countably infinite (e.g., Poisson), and _X_ is then said to follow a _countable mixture distribution_ .[7] Notice that a finite mixture distribution is a special case of a countable mixture distribution. 

Another consequence of _X_ being the marginal distribution from _fX,C_ = _fX_ | _CfC_ is that the iterated expectation (I.8.31) and conditional variance formula (I.8.37) are applicable, i.e., 

**==> picture [341 x 10] intentionally omitted <==**

More generally, to compute the _r_ th raw moment of _X_ , denoted _µ_[′] _r[(X)]_[from][the] notation in (I.4.38), first recall (I.8.26), which states that the expected value of function _g (X)_ conditional on _Y_ is given by 

**==> picture [275 x 31] intentionally omitted <==**

> 6 In the first integral in (7.26), we use the notation d _FC_ , introduced and defined in (I.4.31), because the same formula, and all subsequent ones which use it, will be applicable in the continuous case, discussed below in Section 7.3.2. 

> 7 When working with infinite sums, the question arises regarding the validity of exchanging sum and integral. This is allowed, and is a consequence of the dominated convergence theorem. See, for example, Hijab (1997, p. 171) for a basic account with applications. 

**7.3 Mixtures** 257 

in particular, for a fixed _r_ ∈ N and _c_ ∈ _C_ , 

**==> picture [246 x 24] intentionally omitted <==**

Taking expectations of both sides of (7.28) with respect to _Y_ leads to the law of the iterated expectation E E � _g (X)_ | _Y_ � = E � _g (X)_ �, i.e., 

**==> picture [342 x 32] intentionally omitted <==**

Similarly, the m.g.f. of _X_ is the weighted average of the conditional m.g.f.s: 

**==> picture [354 x 32] intentionally omitted <==**

⊚ _**Example 7.14**_ Let _X_ ∼ MixN _(_ _**µ** ,_ _**σ** ,_ _**λ** )_ , with density (7.25). Then, from the moments of the normal distribution and (7.29), 

**==> picture [205 x 31] intentionally omitted <==**

from which V _(X)_ = E � _X_[2][�] − _(_ E [ _X_ ] _)_[2] can be computed. 

**==> picture [9 x 8] intentionally omitted <==**

⊖ _**Example 7.15**_ Let _X_ be an r.v. with c.d.f. _FX (x)_ = �2 _x_ − _x_[2][�] _[v]_ I _(_ 0 _,_ 1 _) (x)_ + I[1 _,_ ∞ _) (x)_ , for _v >_ 0, as was considered by Topp and Leone (1955). The p.d.f. of _X_ is 

**==> picture [278 x 16] intentionally omitted <==**

which is plotted in Figure 7.7 for several _v_ . It is interesting because _fX_ can be expressed as a mixture of beta densities when _v_ ∈ N, seen by writing 

**==> picture [346 x 74] intentionally omitted <==**

where 

**==> picture [358 x 25] intentionally omitted <==**

258 **Generalizing and mixing** 

**==> picture [176 x 142] intentionally omitted <==**

**----- Start of picture text -----**<br>
9<br>8<br>7<br>6<br>5<br>4<br>3<br>2<br>1<br>0<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 7.7** Density (7.31) shown for _v_ = 0 _._ 5, 1, 5, 10, 50 and 100. As _v_ increases, the mode of the density moves from left to right 

i.e., _fX_ | _j_ is the Beta _(v, j_ + 2 _)_ density.[�] _j[v]_[−] =[1] 0 _[w][j][(v)]_[ =][ 1,][a][bit][of][rearranging][and] setting _k_ = _j_ + 1 implies the nonobvious combinatoric identity 

**==> picture [154 x 30] intentionally omitted <==**

or, multiplying both sides by _(_ 2 _v_ ! _)_ and simplifying, 

**==> picture [148 x 30] intentionally omitted <==**

which is proven directly in Riordan (1968, pp. 34 and 84). 

■ 

## **7.3.2 Continuous mixtures** 

The extension of (7.24) to the case with _C_ a continuous random variable with support _C_ follows naturally from the integral expression in (7.26). The random variable _X_ is said to follow a _continuous mixture distribution_ if its (marginal) p.d.f. can be expressed as 

**==> picture [256 x 37] intentionally omitted <==**

or, equivalently, if its c.d.f. is _FX (x)_ = � _C[F][X]_[|] _[C][ (x]_[|] _[ c) f][C][ (c)]_[ d] _[c]_[.][The][mean][and][vari-] ance in the continuous mixture case are again given by (7.27), while the raw moments are given by the integral expression in (7.29). Similarly, the m.g.f. of _X_ is given by 

**==> picture [250 x 24] intentionally omitted <==**

**7.3 Mixtures** 259 

- ⊚ _**Example 7.16**_ Let _(X_ | _R_ = _r)_ ∼ Poi _(r)_ , _r_ ∈ R _>_ 0, and _R_ ∼ Gam _(a, b)_ . Then, from (1.11), 

**==> picture [129 x 13] intentionally omitted <==**

and (7.33) implies that, with _k_ = _b_ + 1 − e _[t]_ , 

**==> picture [305 x 57] intentionally omitted <==**

Setting _p_ = _b/ (b_ + 1 _)_ , _b_ = _p/ (_ 1 − _p)_ and simplifying gives 

**==> picture [256 x 26] intentionally omitted <==**

from (1.97). Of course, we could also compute _fX (x)_ = �0∞ _[f][X]_[|] _[R][ (x]_[|] _[ r) f][R][ (r)]_[ d] _[r]_[and] use _p_ = _b/ (b_ + 1 _)_ to arrive at the p.m.f. of the negative binomial, which the reader is encouraged to do.[8] ■ 

- ⊚ _**Example 7.17**_ (Dubey, 1968; Johnson, Kotz and Balakrishnan, 1994, p. 686) Let _X_ be a Weibull r.v. with location zero and p.d.f. 

**==> picture [194 x 14] intentionally omitted <==**

which is a different parameterization than that used in (I.7.19). Assume that _θ_ is not a constant, but rather a realization of a gamma r.v. _�_ with shape parameter _b_ and scale _c_ , i.e., 

**==> picture [275 x 26] intentionally omitted <==**

Denote the conditional p.d.f. of _X_ given _�_ = _θ_ by _fX_ | _� (x_ | _β, θ)_ . From (7.34), the marginal distribution of _X_ depends on _β_ , _b_ , and _c_ , and we write its p.d.f. with three parameters as _fX (x_ ; _β, b, c)_ . Then, with _u_ = _θ_[�] _x[β]_ + _c_[�] , 

**==> picture [274 x 57] intentionally omitted <==**

> 8 A generalization of the negative binomial distribution useful for modelling a variety of data sets arises by letting _R_ follow a type of generalized gamma distribution; see Gupta and Ong (2004) for details. 

260 **Generalizing and mixing** 

**==> picture [235 x 99] intentionally omitted <==**

Carrying out the univariate transformation shows that the density of _Y_ = _X[β]_ is _fY (y_ ; _b, c)_ = _bc[b] (y_ + _c)_[−] _[(b]_[+][1] _[)]_ I _(_ 0 _,_ ∞ _) (y)_ , i.e., from (I.7.29), _Y_ ∼ Par II _(b, c)_ , which implies that _X_ can be interpreted as a ‘power transformation’ of a type II Pareto random variable. 

It is worth drawing attention to the important special case with _β_ = 1: if _(X_ | _�_ = _θ)_ ∼ Exp _(θ)_ and _�_ ∼ Gam _(b, c)_ , then, unconditionally, _X_ ∼ Par II _(b, c)_ . ■ 

- ⊚ _**Example 7.18**_ As in the last example, let _�_ ∼ Gam _(b, c)_ , with p.d.f. (7.34), and let _(X_ | _�_ = _θ)_ ∼ Gam _(a, θ)_ , so that 

**==> picture [307 x 57] intentionally omitted <==**

and, from the gamma density, the integral is just _�(a_ + _b) / (x_ + _c)[a]_[+] _[b]_ , so that 

**==> picture [199 x 27] intentionally omitted <==**

which is the type II generalized Pareto density (7.6). It is also referred to as the gamma–gamma distribution and expressed as 

**==> picture [318 x 28] intentionally omitted <==**

see Bernardo and Smith (1994, Ch. 3). 

**==> picture [9 x 8] intentionally omitted <==**

- ⊚ _**Example 7.19**_ Let _(X_ | _V_ = _v)_ ∼ N _(µ, v)_ and _V_ ∼ Exp _(λ)_ . From (7.33) and the m.g.f. of the normal, given in (1.10), the m.g.f. of _X_ is, with _T_ = _λ_ − _t_[2] _/_ 2 and _T >_ 0 (i.e., | _t_ | _<_ √2 _λ_ ), 

**==> picture [310 x 56] intentionally omitted <==**

**7.3 Mixtures** 261 

n=10000; lam=1/2; unitexp = exprnd(1,n,1); % unitexp are scale-one i.i.d. exponential r.v.s. This avoids having to % figure out which parameterization Matlab uses, and makes the code % more portable to other platforms V=unitexp/lam; Z=randn(n,1); X=Z.*sqrt(V); % When calculating the variance V, we divide by lam because, % in our notation, lambda is an ’inverse’ scale parameter [pdf,grd]=kerngau(X); % The following code thins out the output from kerngau. % The plot looks the same, but takes up less memory as a graphic. ind=kron(ones(1,floor(n/3)),[1 0 0])’; use=zeros(n,1); use(1:length(ind))=ind; use=logical(use); thingrd=grd(use); thinpdf=pdf(use); % Now compute the Laplace pdf for half the graph, and plot them. xx=0:0.1:6; ff=0.5*exp(-xx); h=plot(xx,ff,’r-’,thingrd,thinpdf,’g-’); set(gca,’fontsize’,16), axis([-6 6 0 0.5]) 

**Program Listing 7.2** Generates i.i.d. location-zero, scale-one Laplace r.v.s via the mixture relationship discussed in Example 7.19, and plots their kernel density and the true density (see Figure 7.8) 

From (1.5), _µ_ is just a location parameter and can be set to zero without loss of generality, and _λ_ serves as a scale parameter (the scaling parameter is 1 _/_ √2 _λ_ ), so it suffices to examine M _X(t)_ = 1 _/(_ 1 − _t_[2] _)_ for | _t_ | _<_ 1. Recalling (5.12), we see that this is the m.g.f. of a Laplace random variable. It is an example of a _normal variance mixture_ , which is discussed at length in Chapter 9. Normal variance mixtures are a very general class of distributions which are highly capable of modelling the variation in a wide variety of real data sets; Romanowski (1979) provides some intuition as to why this is true. 

Simulation can easily be used to verify that _X_ ∼ Lap. In particular, the mixture result has the interpretation that, if _V_ ∼ Exp _(_ 1 _/_ 2 _)_ is drawn, followed by _(X_ | _V_ = _v)_ ∼ N _(µ, v)_ , then the latter will be an observation from a standard Laplace distribution. The code in Listing 7.2 implements this, and creates Figure 7.8, which plots a kernel density estimate of 10 000 simulated draws, and, on the positive axis, the true p.d.f. They are clearly the same. 

Now consider a simple generalization. Let _(X_ | _�_ = _θ)_ ∼ N _(_ 0 _, θ)_ and _�_ ∼ Gam _(b, c)_ with p.d.f. (7.34), so that, as before, and with _H_ = _c_ − _t_[2] _/_ 2 and _H >_ 0 (i.e., | _t_ | _<_ √2 _c_ ), 

**==> picture [293 x 79] intentionally omitted <==**

Of course, as before, _c_ serves as a scale parameter, and 1 _/_ √2 _c_ could be set to unity without loss of generality. This m.g.f. is not recognizable, but Example 2.10 showed 

262 **Generalizing and mixing** 

**==> picture [236 x 182] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.5<br>0.45<br>0.4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−6 −4 −2 0 2 4 6<br>**----- End of picture text -----**<br>


**Figure 7.8** Output from Listing 7.2. The solid curve is the true Laplace p.d.f., shown just on the positive half line, and the dashed curve is the kernel density estimate of 10 000 simulated draws 

that (7.35) coincides with the m.g.f. of the difference between two i.i.d. scaled gamma r.v.s. 

That _fX_ is symmetric about zero follows immediately from its construction as a mixture of symmetric-about-zero densities, and also from the fact that _t_ enters the m.g.f. only as a square, so that its c.f. is real (see the end of Section 1.2.3), i.e., from (7.35), 

**==> picture [248 x 16] intentionally omitted <==**

Example 1.23 discussed the use of the inversion formulae applied to the c.f. of _X_ to calculate its p.d.f. and c.d.f. The saddlepoint approximation offers an alternative. Basic calculation shows that 

**==> picture [263 x 25] intentionally omitted <==**

and simplifying _t_[2] _<_ 2 _c_ with Maple easily shows that the value of _t_ with the plus sign is the correct one. Thus, a closed-form s.p.a. can be computed for _x_ ̸= 0, which can be ‘vector programmed’ in Matlab for virtually instantaneous evaluation over a grid of _x_ -values, without any numeric problems. Similarly, 

**==> picture [356 x 31] intentionally omitted <==**

the latter two required for the second-order s.p.a. 

**7.3 Mixtures** 263 

The symmetry of _fX_ and the existence of the m.g.f. imply that all odd positive moments exist and are zero. For the even moments, (I.1.12) implies that 

**==> picture [292 x 93] intentionally omitted <==**

so that, from (1.3), 

**==> picture [213 x 23] intentionally omitted <==**

and, thus, 

**==> picture [242 x 27] intentionally omitted <==**

This shows that the mixture has higher kurtosis than the normal distribution and, in the limit as _b_ →∞, the kurtosis agrees with that of the normal. In fact, letting _c_ = _b_ (which gives a unit variance), the asymptotic distribution is standard normal, because of 

**==> picture [205 x 29] intentionally omitted <==**

and (1.10). 

Thus, the s.p.a. will become increasingly accurate as _b_ increases, recalling that the s.p.a. is exact for the normal density, and might be expected to break down as _b_ → 0. To verify this, the p.d.f. inversion formula could be used, but it can exhibit numerical problems for small _b_ . It turns out, however, that an expression for the density in terms of a Bessel function is possible. In particular, working with the conditional p.d.f. via (7.32) instead of the m.g.f., setting _θ_ = _ux/_ √2 _c_ and using (I.7.61) gives, for _x >_ 0, 

**==> picture [341 x 99] intentionally omitted <==**

as first given by Teichroew (1957), who also provides expressions for the c.d.f. An expression for _x_ = 0 is easily obtained from (7.37) for _b >_ 1 _/_ 2; otherwise, use of the 

264 **Generalizing and mixing** 

**==> picture [357 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.5 0.012<br>b = c = 0.4<br>b = c = 1.0<br>b = c = 100 0.01<br>1 0.008<br>0.006<br>0.5 0.004<br>0.002<br>0 0<br>0 0.5 1 1.5 2 3 3.5 4 4.5 5 5.5 6<br>**----- End of picture text -----**<br>


**Figure 7.9** (Left) The exact p.d.f. of r.v. _X_ , where _(X_ | _�_ = _θ)_ ∼ N _(_ 0 _, θ)_ and _�_ ∼ Gam _(b, c)_ . With _b_ = _c_ , the variance is unity. (Right) The ‘view from the tail’ 

relation _Kv(z)_ = _K_ − _v(z)_ and (I.7.62) show that lim _x_ ↓0 _fX(x)_ = ∞, which the reader should verify. 

Because specialized numeric routines are available for the highly accurate evaluation of the Bessel functions, the p.d.f. of _X_ can indeed be evaluated ‘exactly’. Moreover, because _Kv(x)_ is evaluated so quickly in Matlab, particularly for vector arguments, the s.p.a. is superfluous in this context (but the reader is invited to study its accuracy). 

Figure 7.9 shows parts of the p.d.f. for three values of _b_ , with _c_ = _b_ , so that the variance is unity and the p.d.f.s are comparable. ■ 

⊚ _**Example 7.20**_ A natural way of introducing asymmetry into the previously studied normal–gamma mixture is to take 

**==> picture [299 x 10] intentionally omitted <==**

so that, for _mt/c_ + _t_[2] _/(_ 2 _c) <_ 1, 

**==> picture [334 x 29] intentionally omitted <==**

The Taylor series expansion of M _X(t)_ (easily computed with Maple) is 

**==> picture [352 x 58] intentionally omitted <==**

from which we get (painlessly, with the assistance of Maple), 

**==> picture [210 x 25] intentionally omitted <==**

**7.3 Mixtures** 265 

**==> picture [252 x 31] intentionally omitted <==**

and 

**==> picture [204 x 65] intentionally omitted <==**

which simplify to the expressions for the _m_ = 0 case given in Example 7.19 above. The derivation of the density is similar to that in Example 7.19; with _k_ = � _m_[2] _/_ 2 + _c_ �, 

**==> picture [340 x 64] intentionally omitted <==**

which is the same form as (7.37) but with _k_ in place of _c_ , so that, for _x >_ 0, 

**==> picture [342 x 29] intentionally omitted <==**

For _x <_ 0, inspection of (7.40) shows that 

**==> picture [258 x 10] intentionally omitted <==**

For _x_ = 0 and _b >_ 1 _/_ 2, 

**==> picture [357 x 30] intentionally omitted <==**

otherwise, _fX (_ 0; _m, b, c)_ = ∞. 

Random variable _X_ is said to follow the _variance–gamma_ distribution, and was popularized by its use for modelling financial returns data by Madan and Seneta (1990). It is a special case of the generalized hyperbolic distribution, examined in great detail in Chapter 9. Setting _λ_ = _b_ , _β_ = _m_ , _α_ = √ _m_[2] + 2 _c_ and _µ_ = 0 yields the variance gamma density as given in (9.43). 

Figure 7.10 the correctness of the derivation by plotting the algebraic p.d.f. and a kernel density estimate of _n_ = 30 000 draws based on (7.39).[9] Figure 7.11 plots 

> 9 Note that the difference between the two is negligible in the right tail, where the slope of the p.d.f. is not large, but is somewhat apparent in the left part of the density, where the slope is very high. This is an artefact of kernel density estimation, and gets worse as _n_ is reduced. 

266 **Generalizing and mixing** 

**==> picture [211 x 158] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−2 0 2 4 6 8 10<br>**----- End of picture text -----**<br>


**Figure 7.10** The solid curve is the true p.d.f. given in (7.41) and (7.42), based on _m_ = 2 and _b_ = _c_ = 1 _._ 5. The dashed curve is the kernel density estimate based on 30 000 simulated draws from (7.39) 

**==> picture [198 x 315] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>b = c = 0.8, m = 0<br>b = c = 0.8, m = 1<br>0.8 b = c = 0.8, m = 2<br>0.6<br>0.4<br>0.2<br>0<br>−5 0 5<br>0.5<br>b = c = 1, m = 2<br>b = c = 2, m = 2<br>0.4 b = c = 4, m = 2<br>0.3<br>0.2<br>0.1<br>0<br>−2 0 2 4 6 8 10<br>**----- End of picture text -----**<br>


**Figure 7.11** The exact p.d.f. of r.v. _X_ , where _(X_ | _�_ = _θ)_ ∼ N _(mθ, θ)_ and _�_ ∼ Gam _(b, c)_ 

**7.3 Mixtures** 267 

the density for several parameter constellations, illustrating the great of this distribution. ■ 

Instead of using a gamma distribution for the conditional normal variance, as in the previous examples, one might entertain the – arguably less natural – choice of an inverse gamma. Perhaps surprisingly, use of a special case of the inverse gamma leads to a quite common distribution: the Student’s _t_ . By taking _µ_ ̸= 0, we obtain an important generalization of the _t_ , referred to as the _noncentral Student’s t_ , which will be discussed in detail in Chapter 10. 

**==> picture [321 x 13] intentionally omitted <==**

**==> picture [278 x 27] intentionally omitted <==**

Then 

**==> picture [328 x 90] intentionally omitted <==**

or, with _z_ = _v_[1] _[/]_[2] , 

**==> picture [345 x 26] intentionally omitted <==**

The random variable _X_ is said to follow the so-called _(singly) noncentral t_ distribution with _k_ degrees of freedom and _noncentrality parameter µ_ . 

Imagine how a realization _x_ from the unconditional distribution of _X_ would be generated. As _kV_ ∼ _χk_[2][, let] _[ v]_[ be drawn from a] _[ χ]_[ 2] _k_[r.v., then divided by] _[ k]_[. Conditionally,] _(X_ | _V_ = _v)_ ∼ N � _µv_[−][1] _[/]_[2] _, v_[−][1][�] , so we would set 

**==> picture [78 x 22] intentionally omitted <==**

where _z_ is a realization from a standard normal distribution. We can write this procedure in terms of the r.v.s _kV_ ∼ _χk_[2][and] _[Z]_[∼][N] _[ (]_[0] _[,]_[ 1] _[)]_[as] 

**==> picture [55 x 24] intentionally omitted <==**

268 **Generalizing and mixing** 

and note that _V_ is independent of _Z_ . This is precisely how a (singly) noncentral Student’s _t_ random variable is constructed, and observe that when _µ_ = 0, this reduces to the usual Student’s _t_ distribution, as was shown via multivariate transformation in Example I.9.7. In particular, for _µ_ = 0, using the substitution _y_ = _z_[2][ �] _x_[2] + _k_ � _/_ 2 in (7.44) and the fact that _z_ is positive yields 

**==> picture [264 x 27] intentionally omitted <==**

i.e., when _µ_ = 0, _X_ is Student’s _t_ distributed with _k_ degrees of freedom. The moments of _X_ can also be straightforwardly computed using (7.29). For example, with _µ_[′] 1 _[(X]_[|] _[ V]_[=] _[ v)]_[ =][ E][ [] _[X]_[|] _[ V]_[=] _[ v]_[]][ =] _[ µv]_[−][1] _[/]_[2][ and density (7.43), a simple integration] shows that 

**==> picture [232 x 29] intentionally omitted <==**

Similarly, with _µ_[′] 2 _[(X]_[|] _[ V]_[=] _[ v)]_[ =] _[ v]_[−][1][ �] 1 + _µ_[2][�] , 

**==> picture [249 x 25] intentionally omitted <==**

which the reader should verify. Alternatively, with _C_ = _kV_ and from (I.7.42), (7.27) yields 

**==> picture [232 x 62] intentionally omitted <==**

and, using the conditional variance formula (I.8.37), 

**==> picture [280 x 84] intentionally omitted <==**

so that 

**==> picture [198 x 22] intentionally omitted <==**

which agrees with the previous results. 

■ 

**7.4 Problems** 269 

## **7.4 Problems** 

Usually when people are sad, they don’t do anything. They just cry over their condition. But when they get angry, they bring about a change. (Malcolm X) 

Tears will get you sympathy; sweat will get you change. (Jesse Jackson) 

- **7.1.** ⋆ Let _Z_ ∼ NormLap _(c)_ as introduced in Example 2.16; let _X_ ∼ GED _(p)_ with density given in (I.7.73) and (7.1); and let _Y_ be a continuous random variable with density given by 

**==> picture [319 x 26] intentionally omitted <==**

i.e., the p.d.f. of _Y_ is a weighted sum of a normal and Laplace density. This weighted sum was first proposed and used by Kanji (1985) and subsequently by Jones and McLachlan (1990). Each of these random variables nests the normal and Laplace as special cases. Show that for the kurtosis of _Z_ , _X_ and _Y_ we respectively obtain 

**==> picture [251 x 58] intentionally omitted <==**

and 

**==> picture [74 x 27] intentionally omitted <==**

These are graphically shown in Figure 7.12. For _Y_ , interestingly enough, the plot reveals that the kurtosis exceeds 6. Differentiating shows that the maximum occurs at _w_ = 2 _/_ 7, for which the kurtosis is 49 _/_ 8 = 6 _._ 125. 

**==> picture [182 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
6.5<br>6<br>5.5<br>5<br>4.5<br>4<br>3.5<br>3<br>2.5<br>0 0.2 0.4 0.6 0.8 1<br>**----- End of picture text -----**<br>


**Figure 7.12** Kurtosis of _Z_ versus _c_ (solid); kurtosis of _X_ versus _p_ − 1 (dashed); and kurtosis of _Y_ versus _w_ (dash-dotted) 

270 **Generalizing and mixing** 

## **7.2.** ⋆ If _X_ ∼ Beta _(α, β)_ , then 

**==> picture [75 x 23] intentionally omitted <==**

is said to follow a _generalized three-parameter beta distribution_ , which is written _Y_ ∼ G3B _(α, β, λ)_ , for _α, β, λ >_ 0 (see Johnson, Kotz and Balakrishnan, 1995, p. 251 and the references therein). The p.d.f. of _Y_ is given by 

**==> picture [284 x 30] intentionally omitted <==**

It has, for example, been used by Lee, Lee and Wei (1991) in the context of option pricing. It simplifies to the standard beta density for _λ_ = 1. 

This can be generalized to what we call the G4B distribution; if _Z_ ∼ G4B _(α, β, λ, κ)_ with _α, β, λ, κ >_ 0, then 

**==> picture [269 x 26] intentionally omitted <==**

where _C_[−][1] = _B (α, β)_ · 2 _F_ 1 _(α, κ, α_ + _β,_ 1 − _λ)_ , and 2 _F_ 1 is the hypergeometric function; see Section 5.3. 

Figure 7.13(a)plots(7.46)for _α_ = _β_ = 3and _λ_ = 0 _._ 5 _,_ 1.0and1.5.Figure 7.13(b) plots (7.47) for _α_ = _β_ = 3, _λ_ = 0 _._ 5, and _κ_ = 3 _,_ 6, and 12, with _κ_ = 6 = _α_ + _β_ corresponding to the G3B density. 

**==> picture [360 x 152] intentionally omitted <==**

**----- Start of picture text -----**<br>
2.5 3.5<br>l = 0.5<br>κ = 6<br>l = 1.5 3 κ = 3<br>2 l = 1 κ = 12<br>2.5<br>1.5<br>2<br>1.5<br>1<br>1<br>0.5<br>0.5<br>0 0<br>0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1 0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 7.13** Generalized beta distributions: (a) (7.46) for _α_ = _β_ = 3; (b) (7.47) for _α_ = _β_ = 3 and _λ_ = 0 _._ 5 

- **(a)** Verify via transformation the p.d.f. of _Y_ . 

- **(b)** Give an expression for the _m_ th moment of _Y_ in terms of the 2 _F_ 1 function. 

- **(c)** Give an expression for the c.d.f. of _Y_ . 

**7.4 Problems** 271 

_**Remark**_ **:** It can be shown that, with _λ_ = _α/β_ , the mode of the G3B density occurs at _y_ = 0 _._ 5 when _α >_ 1 and _β >_ 1. To see this with Maple, issue the commands 

**==> picture [255 x 10] intentionally omitted <==**

compute 

**==> picture [110 x 31] intentionally omitted <==**

set the resulting expression to zero and solve for _y_ . This yields the two roots _y_ = 0 _._ 5 and 

**==> picture [97 x 24] intentionally omitted <==**

For _α >_ 1 and _β >_ 1, the mode occurs at _y_ = 0 _._ 5 _._ For 0 _< β <_ 1 and _α >_ 1 _,_ the density has its mode at 1, a local _minimum_ at 0.5, and a local maximum at _β α[α]_ −[−] _β_[1][.][The][same][holds][for] _[β][>]_[ 1][and][0] _[ < α][<]_[ 1,][but][the][density][has][its] mode at 0. ■ 

   - **(d)** Give an expression for the _m_ th moment of _Z_ in terms of 2 _F_ 1 functions. 

- **7.3.** ⋆⋆ Let _Y_ ∼ G3B _(α, β, λ)_ . The random variable _W_ = _Y/ (_ 1 − _Y)_ is said to follow the generalized F distribution, denoted G3F _(α, β, λ)_ (Dyer, 1982). 

   - **(a)** Express the c.d.f. of _W_ in terms of the c.d.f. of _Y_ . 

   - **(b)** Derive the density of _W_ . 

   - **(c)** For what parameter values _α_ , _β_ , and _λ_ does the density of _W_ coincide with that of a standard F distribution F _(x_ ; _n_ 1 _, n_ 2 _)_ ? Denote the values (as functions of _n_ 1 and _n_ 2) as _α_[′] , _β_[′] , and _λ_[′] . 

   - **(d)** Let _U_ = _cW_ for _c >_ 0. Derive the p.d.f. _fU (u_ ; _α, β, λ, c)_ of _U_ . Next, derive values _A_ , _B_ , and _C_ such that _fU (u_ ; _α, β, λ, c)_ and _fW (u_ ; _A, B, C)_ coincide. Finally, derive that value _c_ such that _U_ follows a standard F random variable. 

   - **(e)** Calculate the _r_ th raw moment of _W_ ∼ G3F _(α, β, λ)_ . 

   - **(f)** Verify that the mean and variance of _W_ ∼ G3F � _α_[′] _, β_[′] _, λ_[′][�] coincide with those of the standard F distribution. 

- ind 

- **7.4.** ⋆⋆ Let _Gi_ ∼ Gam _(ni, si)_ , with 

**==> picture [216 x 25] intentionally omitted <==**

(Note that _s_ is the scale and _n_ the shape _R_ = _G_ 1 _/ (G_ 1 + _G_ 2 _)_ , _Y_ = 1 _/R_ , _W_ = _G_ 1 _/G_ 2 and _V_ = 1 _/W_ = _G_ 2 _/G_ 1 = _Y_ − 1. 

272 **Generalizing and mixing** 

- **(a)** From Example I.9.11, we know that, if _s_ 1 = _s_ 2 = _s_ , then _R_ ∼ Beta _(n_ 1 _, n_ 2 _)_ . By calculating the density of _R_ for _s_ 1 ̸= _s_ 2, show that _R_ ∼ G3B _(n_ 1 _, n_ 2 _, s_ 1 _/s_ 2 _)_ (see also Bowman, Shenton and Gailey, 1998). 

- **(b)** State an expression for the _j_ th raw moments of _R_ . 

- **(c)** For _s_ = _s_ 1 = _s_ 2, derive the p.d.f. of _Y_ , compute E � _Y[j]_[�] and simplify E [ _Y_ ]. 

- **(d)** For _s_ 1 ̸= _s_ 2, derive the p.d.f.s of _Y_ and _V_ . Then show that 

**==> picture [107 x 10] intentionally omitted <==**

   - **(e)** Calculate the _j_ th raw moment of _W_ . 

   - **(f)** Give (i) the mean, (ii) an expression for the higher _integer_ raw moments, and (iii) the variance of _Y_ . 

   - **(g)** Derive an expression for E � _Y[j]_[�] for _j_ ∈ R and specify when it is valid. 

   - **(h)** Derive the p.d.f. of _R_ =[�] _[h] i_ =1 _[G][i][/]_[ �] _[k] i_ =1 _[G][i]_[for known 1][ ≤] _[h]_[ ≤] _[k]_[ and assum-] ing _s_ = _si_ ∀ _i_ . 

- **7.5.** ⋆⋆ Let _X_ ∼ Log _(x_ ; _α, β)_ with p.d.f. given in (I.7.51) by 

**==> picture [312 x 28] intentionally omitted <==**

for _α_ ∈ R and _β_ ∈ R _>_ 0, and support on the whole real line. 

- **(a)** First verify that 

**==> picture [235 x 26] intentionally omitted <==**

Then evaluate E [ _X_ ] = �−∞∞ _[xf][X][ (x)]_[ d] _[x]_[by][using][the][transformation] 

**==> picture [69 x 30] intentionally omitted <==**

   - **(b)** From M _Y(t)_ , the m.g.f. of _Y_ = _β_[−][1] _(X_ − _α)_ , calculate E [ _Y_ ] and V _(Y)_ and, hence, E [ _X_ ] and V _(X)_ . 

- **7.6.** ⋆⋆ The so-called type IV generalized logistic distribution is a useful generalization of (7.48), with (location zero, scale one) density 

**==> picture [311 x 25] intentionally omitted <==**

studied by Ahuja and Nash (1967), Prentice (1975), Barndorff-Nielsen, Kent and Sørensen (1982), and McDonald (1991, 1997). 

**7.4 Problems** 273 

Let _X_ ∼ GLog _(x_ ; _p, q,_ 0 _,_ 1 _)_ . 

- ∞ 

- **(a)** Show that �−∞ _[f][X][ (x)]_[ d] _[x]_[=][ 1.] 

- **(b)** More generally, derive an expression for the c.d.f. of _X_ in terms of the incomplete beta ratio. 

- **(c)** Calculate the m.g.f. of _X_ . 

- **(d)** Calculate E [ _X_ ] and V _(X)_ in terms of the digamma function (see Problem 2.19). Hint: 

**==> picture [150 x 24] intentionally omitted <==**

where _ψ_[′] _(s)_ = d[2] ln _�(s) /_ d _s_[2] is the _trigamma_ function. 

- **7.7.** ⋆⋆ The generalized asymmetric _t_ (GAt) density is given by 

**==> picture [320 x 75] intentionally omitted <==**

_d, ν, θ_ ∈ R _>_ 0. It is noteworthy because limiting cases include the GED (7.1), and hence the Laplace and normal, while the Student’s _t_ (and, thus, the Cauchy) distributions are special cases. For _θ >_ 1 ( _θ <_ 1) the distribution is skewed to the right (left), while for _θ_ = 1 it is symmetric. It has been shown by Mittnik and Paolella (2000) and Giot and Laurent (2004) to be of great use in the context of modelling the conditional returns on financial assets, and Paolella (2004) for socalled partially adaptive estimation of a macroeconomic model of money demand. Let _Z_ ∼ GAt _(d, ν, θ)_ . 

- **(a)** Calculate the _r_ th raw integer moment (0 _< r < νd_ ) and, in doing so, derive the constant _K_ . Hint: One possible substitution for the integral over _z <_ 0 is _u_ = 1 + _(_ − _zθ)[d] ν_[−][1] followed by _x_ = _(u_ − 1 _) u_[−][1] . As a special case, the mean of _Z_ is 

**==> picture [247 x 26] intentionally omitted <==**

when _νd >_ 1. 

- **(b)** Derive an expression for E � _(_ | _Z_ | − _γ Z)[r]_[�] for | _γ_ | _<_ 1. Hint: Use the previous result. 

274 **Generalizing and mixing** 

- **(c)** Show that the c.d.f. of _Z_ is 

**==> picture [214 x 53] intentionally omitted <==**

where _B_ is the incomplete beta ratio, 

**==> picture [185 x 28] intentionally omitted <==**

Relate this to the c.d.f. of a Student’s _t_ random variable. Program the c.d.f. in Matlab. 

- **(d)** Show that _Sr (c)_ = E [ _Z[r]_ | _Z < c_ ] for _c <_ 0 is given by 

**==> picture [324 x 29] intentionally omitted <==**

- **7.8.** ⋆⋆ Let _T_ ∼ JoF _(a, b)_ , _a, b_ ∈ R _>_ 0, with p.d.f. (7.14). 

   - **(a)** Verify that, for _a_ = _b_ , the distribution of _T_ reduces to that of a Student’s _t_ r.v. with 2 _a_ degrees of freedom. 

   - **(b)** Let _B_ ∼ Beta _(a, b)_ , _k_ = _a_ + _b_ , and define _S_ to be the r.v. given by 

**==> picture [299 x 27] intentionally omitted <==**

Show that (i) _B_ = _g_[−][1] _(S)_ , where _g_[−][1] _(s)_ = 1 _/_ 2 + _s_[�] _s_[2] + _k_[�][−][1] _[/]_[2] _/_ 2, −3 _/_ 2 (ii) d _g_[−][1] _(s)/_ d _s_ = _k_ � _s_[2] + _k_ � _/_ 2, (iii) _S_ ∼ JoF _(a, b)_ and −1 _/_ 2 (iv) _FS (t)_ = _By (a, b)_ , where _y_ = 1 _/_ 2 + _t_ � _t_[2] + _k_ � _/_ 2 and _B_ is the incomplete beta ratio. 

- **(c)** Let _U_ ∼ _χ_[2] _(_ 2 _a)_ independent of _V_ ∼ _χ_[2] _(_ 2 _b)_ and define 

**==> picture [230 x 27] intentionally omitted <==**

Show that _R_ ∼ JoF _(a, b)_ . Similarly, let _W_ = _aF/b_ , where _F_ ∼ F _(_ 2 _a,_ 2 _b)_ . Show that 

**==> picture [167 x 25] intentionally omitted <==**

Hint: State and use well-known relationships between beta, gamma, _χ_[2] , and F random variables. 

**7.4 Problems** 275 

- **(d)** Derive a general expression for the integer moments of _S_ and show that, as a special case, 

**==> picture [272 x 26] intentionally omitted <==**

from which it is clear that, for _a_ = _b_ , E [ _S_ ] = 0. 

   - **(e)** Compute the expected shortfall of _S_ ∼ JoF _(a, b)_ , i.e., _E_ = E [ _S_ | _S < c_ ]. 

- **7.9.** ⋆ Let _(X_ | _P_ = _p)_ ∼ Bin _(n, p)_ independent of _P_ ∼ Beta _(a, b)_ . The unconditional distribution of _X_ is often referred to as the _beta-binomial distribution_ , denoted BetaBin _(n, a, b)_ , with _n_ ∈ N and _a, b_ ∈ R _>_ 0. 

   - **(a)** Calculate _fX (x)_ . 

   - **(b)** Calculate E [ _X_ ] and V _(X)_ . 

   - **(c)** For _n_ = 15, compute values _a_ and _b_ such that E [ _X_ ] = 6 and V _(X)_ = 9 and plot the resulting mass function. 

## _**8**_ 

## **The stable Paretian distribution** 

For tests of maximum likelihood estimation, the comprehensive assumption of normally-distributed variables seems ubiquitous, even to the extent of being unstated in many articles and research reports! 

**==> picture [159 x 10] intentionally omitted <==**

The stable distribution exhibits heavy tails and possible skewness, making it a useful candidate for modelling a variety of data which exhibit such characteristics. However, there is another property of the stable which separates its use from that of other, _ad hoc_ distributions which also possess fat tails and skewness. This is the result of the _generalized central limit theorem_ , which, as its name suggests, generalizes the standard central limit theorem (Section 4.4). In particular, it relaxes the finite-mean and finitevariance constraints, allowing the sequence of r.v.s in the sum to be _any_ set of i.i.d. r.v.s. 

This chapter provides a very basic introduction to the univariate stable Paretian distribution. The emphasis is on its computation and basic properties. Detailed monographs and collections on various aspects of stable Paretian distributions include Zolotarev (1986), Samorodnitsky and Taqqu (1994), Janicki and Weron (1994), Nikias and Shao (1995), Adler, Feldman and Taqqu (1998), Uchaikin and Zolotarev (1999) and Nolan (2007). Those which concentrate more on the applications of stable Paretian r.v.s in finance include Rachev and Mittnik (2000), Rachev (2003) and the contributions in the special issues of _Mathematical and Computer Modelling_ , volumes 29 (1999) and 34 (2001). 

## **8.1 Symmetric stable** 

Example 7.9 demonstrated how the Cauchy and normal r.v.s could be easily nested via use of their characteristic functions, i.e., by taking 

**==> picture [262 x 11] intentionally omitted <==**

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

278 **The stable Paretian distribution** 

For _α_ = 2, _ϕX (t_ ; _α)_ = exp �− _t_[2][�] , which is the same as exp �− _t_[2] _σ_[2] _/_ 2� with _σ_[2] = 2, i.e., as _α_ → 2, _X_ approaches the N _(_ 0 _,_ 2 _)_ distribution. 

Listing 8.1 uses the inversion formulae from Chapter 1 to compute the p.d.f. and c.d.f. corresponding to _ϕX (t_ ; _α)_ . Equivalently, as in Example 1.22 for the Cauchy c.f. but using (8.1), 

**==> picture [260 x 88] intentionally omitted <==**

or 

**==> picture [249 x 25] intentionally omitted <==**

Location and scale parameters are incorporated as usual by setting _Y_ = _cX_ + _µ_ , _c >_ 0, and using _fY (y_ ; _α, µ, c)_ = _c_[−][1] _fX ((y_ − _µ) /c)_ . For numerically computing (8.2), use of the substitution _u_ = 1 _/ (_ 1 + _t)_ as in (1.60) leads to 

**==> picture [305 x 27] intentionally omitted <==**

while use of _u_ = _t/ (_ 1 + _t)_ leads to 

**==> picture [317 x 26] intentionally omitted <==**

about _u_ = 1 _/_ 2. When a large number of p.d.f. points is desired, use of the FFT and linear interpolation will be (much) faster, as discussed in Section 1.3. The c.d.f. is computed via (1.71). 

It can be shown (see Lukacs, 1970, Section 5.7, and the references therein) that only values of _α_ such that 0 _< α_ ≤ 2 give rise to a valid c.f. For illustration, the ‘p.d.f.’ corresponding to _α_ = 25 is shown in Figure 8.1; it is negative for intervals of _x_ . While no density can be negative, multimodality is, in general, certainly possible. However, for 0 _< α_ ≤ 2, it can be shown (Lukacs, 1970, Section 5.10) that the p.d.f. is unimodal (this also holds for the asymmetric case discussed below). 

The characteristic function (8.1) with 0 _< α_ ≤ 2 a class of distributions which nests the Cauchy and normal; it is called the _symmetric stable Paretian distribution with tail index α_ , or the _α_ -stable distribution for short. Note that, as _ϕX (t_ ; _α)_ is real, _fX_ must be symmetric about zero. The study of this, and the more general asymmetric case shown below, goes back to the work of Paul L´evy in the 1920s and 1930s. 

**8.1 Symmetric stable** 279 

**==> picture [190 x 142] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−0.05<br>−0.1<br>0 5 10 15 20 25 30<br>**----- End of picture text -----**<br>


**Figure 8.1** Inversion of the c.f. exp{−| _t_ |[25] }, which does not lead to a proper p.d.f. 

We will write _Sα (µ, c)_ , where _µ_ and _c >_ 0 are location and scale parameters, though the notation S _α_ S (‘symmetric alpha stable’) is also popular and emphasizes the symmetry. Note that, if _Z_ ∼ _Sα (_ 0 _,_ 1 _)_ and _X_ = _µ_ + _cZ_ , then _X_ ∼ _Sα (µ, c)_ and _ϕX (t)_ = exp _(iµt_ − _c[α]_ | _t_ | _[α] )_ . 

One of the most important properties of the stable distribution is summability (or ind _stability_ , hence part of the name): with _Xi_ ∼ _Sα (µi, ci)_ and _S_ =[�] _[n] i_ =1 _[X][i]_[,] 

**==> picture [274 x 50] intentionally omitted <==**

i.e., 

**==> picture [292 x 29] intentionally omitted <==**

The word ‘Paretian’ in the name the fact that the asymptotic tail behaviour of the _Sα_ distribution is the same as that of the Pareto distribution, i.e., _Sα_ has power tails, for 0 _< α <_ 2. In particular, it can be shown that, for _X_ ∼ _Sα (_ 0 _,_ 1 _)_ , 0 _< α <_ 2, as _x_ →∞, 

**==> picture [346 x 36] intentionally omitted <==**

and _a_ ≈ _b_ means that _a/b_ converges to unity as _x_ →∞. Informally, differentiating the limiting value of 1 − _F X (x)_ gives the asymptotic density in the right tail, 

**==> picture [229 x 12] intentionally omitted <==**

Expressions for the asymptotic left-tail behaviour follow from the symmetry of the density about zero, i.e., _fX (x)_ = _fX (_ − _x)_ and _FX (x)_ = _F X (_ − _x)_ . The term Paretian 

280 **The stable Paretian distribution** 

goes back to Mandelbrot (1960), who pointed out that Vilfredo Pareto had suggested the use of distributions with power tails at the end of the nineteenth century (far before the stable class was characterized) for modelling a variety of economic phenomena. 

Recall the discussion in Chapter I.7 on power tails and how the thickness of the tails dictates the maximally existing moment. From the Pareto moments (I.7.25) and result (8.5), it follows that, for 0 _< α <_ 2, the (fractional absolute) moments of _X_ ∼ _Sα_ of order _α_ and higher do not exist, i.e., E�| _X_ | _[r]_[�] is finite for _r < α_ , and infinite otherwise. (We will detail this below in Section 8.3.) For _α_ = 2, all positive moments exist. This indeed coincides with the special cases Cauchy ( _α_ = 1) and normal ( _α_ = 2). If _α >_ 1, then the mean exists,[1] and, from the symmetry of the density, it is clearly zero. The variance does not exist unless _α_ = 2. 

Figure 8.2 shows the densities of _X_ ∼ _Sα (_ 0 _,_ 1 _)_ (on the half line) corresponding to several values of _α_ . The plot on the right better illustrates the power-tail behaviour of the density, and the increasing weight of the tails as _α_ moves from 2 to 0. 

**==> picture [359 x 153] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.014<br>a = 0.9<br>a = 1.0<br>0.3 a = 1.3 0.012<br>a = 1.9<br>0.25 0.01<br>0.2 0.008<br>0.15 0.006<br>0.1 0.004<br>0.05 0.002<br>0 0<br>0 1 2 3 4 5 5 10 15<br>Figure 8.2 Density functions of symmetric stable Paretian r.v.s<br>**----- End of picture text -----**<br>


Numeric calculation of the density is unfortunately not as simple as it appears. As _α_ moves from 2 towards 0, and as | _x_ | increases, the integrand in (1.60) begins to exhibit increasingly problematic oscillatory behaviour. Thus, in the worst case, the tail of the density for small values of _α_ is practically impossible to determine numerically via (1.60). The use of the FFT to obtain the density will also suffer accordingly; see Menn and Rachev (2006) and Mittnik, Doganoglu and Chenyao (1999) for further details on the use of the FFT in this context. Fortunately, for most applied work, interest centres on values of _α_ larger than 1, and observations ( _x_ -values) ‘excessively’ far into the tail do not occur.[2] Moreover, the simple limiting approximation for the p.d.f. from (8.6) 

> 1 Distributions with _α_ ≤ 1 might appear to be of only academic interest, but there exist data sets, such as file sizes of data downloaded from the World Wide Web, whose tails are so heavy that the mean does not exist; see Resnick and Rootz´en (2000) and the references therein. 

> 2 Of course, all values on R are possible, and for small _α_ , values ‘extremely’ far from zero have nonnegligible probability. In practice, use of _Sα_ is only an approximation to the distribution of real data, which are often restricted to a finite-length interval. For example, the lowest return on a financial asset (say, a stock price) is −100 %, while an upper limit could be approximated based on structural characteristics of the relevant financial and monetary institutions. Note that such constraints will ultimately apply to all conceivable situations in the universe, so that _any_ distribution with infinite support can only be an approximation. 

**8.2 Asymmetric stable** 281 

becomes increasingly accurate as one moves further into the tails, obviating the need to grapple with the numeric complexities of exact evaluation. 

## **8.2 Asymmetric stable** 

The symmetric stable Paretian distribution can be extended to allow for asymmetry. To help motivate the (much less intuitive) c.f. in this case, let _X_ be Cauchy, or _S_ 1 _(_ 0 _,_ 1 _)_ , and consider introducing a parameter, say _β_ , into the c.f. such that, for _β_ ̸= 0, _X_ is skewed. If we take the form _ϕ(t)_ = exp{−| _t_ | _(_ 1 + _βh(t))_ }, where _h(t)_ is some function, _n_ then summability still holds. Let _S_ = _i_ =1 _[X][i]_[,][where] _[X][i]_[are][independent][r.v.s][with] _n ϕXi (t)_ = exp{−| _t_ | _(_ 1 + _βih(t))_ }. Then, with _β_ = _n_[−][1] _i_ =1 _[β][i]_[,] 

**==> picture [256 x 13] intentionally omitted <==**

i.e., the c.f. of _S_ is still of the form _ϕ(t)_ = exp{−| _t_ | _(_ 1 + _βh(t))_ }, but with the introduction of a scale parameter _n_ . 

The c.f. of the _asymmetric stable Paretian distribution_ with tail index _α_ = 1 and skewness parameter _β_ , −1 ≤ _β_ ≤ 1, takes _h(t)_ to be _(_ 2 _i/π)_ sgn _(t)_ ln | _t_ |, where sgn _(_ · _)_ is the sign (or signum) function, so that 

ln _ϕ (t)_ = − _c_ | _t_ | f=] 1 + _iβ π_[2][sgn] _[(t)]_[ ln][ |] _[t]_[|][+] _[ iµt,]_ (8.7) designated _S_ 1 _,β(µ, c)_ . Thus, with _Xi_ ind∼ _S_ 1 _,βi (_ 0 _,_ 1 _)_ , _S_ = _ni_ =1 _[X][i]_[,][and] _β_ = _n_[−][1] _n i_ =1 _[β][i]_[,] 

**==> picture [178 x 52] intentionally omitted <==**

i.e., _S_ ∼ _S_ 1 _,β[(]_[0] _[, n)]_[.][The][density][is][clearly][symmetric][for] _[β]_[=][ 0][and][skewed][to][the] right (left) for _β >_ 0 ( _β <_ 0). When | _β_ | = 1, the density is said to be maximally or totally skewed. The p.d.f. and c.d.f. can be computed by computing the usual inversion formulae applied to (8.7). Figure 8.3 plots the density corresponding to _β_ = 0 (Cauchy) and _β_ = 1. Numerically speaking, in this case, the integral is quite ‘stable’ (pun intended) for the _x_ -range shown, and all | _β_ | ≤ 1. 

The most general case is the _asymmetric stable Paretian distribution_ , with tail index _α_ , 0 _< α_ ≤ 2, and skewness parameter _β_ , −1 ≤ _β_ ≤ 1. For brevity, we refer to this as just the stable distribution, and write _X_ ∼ _Sα,β (µ, c)_ . The stable c.f. is given by 

**==> picture [328 x 53] intentionally omitted <==**

282 **The stable Paretian distribution** 

**==> picture [226 x 170] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−5 0 5 10<br>**----- End of picture text -----**<br>


**Figure 8.3** Cauchy (solid) and ‘totally skewed Cauchy’ (dashed) computed by inverting (8.7) with _β_ = 1 

As _α_ → 2, the effect of _β_ diminishes because tan _(πα/_ 2 _)_ → 0; and when _α_ = 2, tan _(π)_ = 0, and _β_ has no effect. Thus, there is no ‘skewed normal’ distribution within the stable family. 

The form of (8.8) does not lend itself to much intuition. It arises from characterizing the class of distributions for which summability holds, and is quite an involved derivation well beyond the scope of this text; see Lukacs (1970, Section 5.7) and the references therein for details. As in the symmetric case, summability means that the sum of independent stable r.v.s, _each with the same tail index α_ , also follows a stable distribution. In particular, 

**==> picture [250 x 30] intentionally omitted <==**

where 

**==> picture [303 x 30] intentionally omitted <==**

The class of stable distributions is the only one which has the property of summability (or stability). Of course, it also holds for the normal and Cauchy, which are nested in the stable family. (Recall that sums of independent gamma r.v.s are also gamma, but only if their scale parameters are the same.) 

Using the program in Listing 8.1, Figure 8.4 shows the p.d.f. for various _α_ and _β_ = 0 _._ 9 (and location zero, scale one). It appears somewhat strange but it is correct: for positive _β_ , as _α_ ↑ 1, the mode drifts to +∞, while for _α_ ↓ 1, the mode drifts to −∞. 

**8.2 Asymmetric stable** 283 

function [f,F] = asymstab(xvec,a,b) bordertol=1e-8; lo=bordertol; hi=1-bordertol; tol=1e-7; xl=length(xvec); F=zeros(xl,1); f=F; for loop=1:length(xvec) x=xvec(loop); dopdf=1; f(loop)= quadl(@fff,lo,hi,tol,[],x,a,b,1) / pi; if nargout>1 F(loop)=0.5-(1/pi)* quadl(@fff,lo,hi,tol,[],x,a,b,0); end end; function I=fff(uvec,x,a,b,dopdf); for ii=1:length(uvec) u=uvec(ii); t = (1-u)/u; if a==1 cf = exp( -abs(t)*( 1 + i*b*(2/pi)*sign(t) * log(t) ) ); else cf = exp( - ((abs(t))^a) *( 1 - i*b*sign(t) * tan(pi*a/2) ) ); end z = exp(-i*t*x) .* cf; if dopdf==1, g=real(z); else g=imag(z)./t; end I(ii) = g / u^2; end 

**Program Listing 8.1** Computes the p.d.f. and c.d.f. of the asymmetric stable Paretian distribution. The value of bordertol dictates how close the range of integration comes to the edges of [0 _,_ 1]; a value of 10[−][8] was found to work well in practice. The tolerance on the integration error is passed as tol to the function quadl; its optimal value depends on _x_ , _α_ , and _β_ , with too small a value resulting in ‘chaotic’ behaviour and gross errors. Values between 10[−][7] and 10[−][9] appear to work best 

**==> picture [222 x 168] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.35<br>0.3 a = 1.1 1.2 1.9 0.8 0.9<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−10 −5 0 5 10<br>**----- End of picture text -----**<br>


**Figure 8.4** Densities of _Sα,_ 0 _._ 9 _(_ 0 _,_ 1 _)_ for various _α_ 

284 **The stable Paretian distribution** 

At _α_ = 1, the mode is near zero (and depends on _β_ ). This phenomenon is of course less pronounced when _β_ is not so extreme; Figure 8.5 shows p.d.f.s using the same values of _α_ as in Figure 8.4, but with _β_ = 0 _._ 2. There are other parameterizations of the _Sα,β_ c.f. which are more advantageous, depending on the purpose; Zolotarev’s ( _M_ ) parameterization (Zolotarev, 1986, p. 11) avoids the ‘erratic mode’ problem. Nolan (2007) offers a detailed discussion of the various parameterizations and their respective advantages. 

**==> picture [222 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−10 −5 0 5 10<br>**----- End of picture text -----**<br>


**Figure 8.5** Same as Figure 8.4, but with _β_ = 0 _._ 2 

The same power law (rate of decay) applies to the tail behaviour of the asymmetric stable Paretian distribution, but the parameter _β_ dictates the ‘relative heights’ of the two tails. In particular, for _X_ ∼ _Sα,β (_ 0 _,_ 1 _)_ , as _x_ →∞, 

**==> picture [275 x 25] intentionally omitted <==**

and 

**==> picture [248 x 13] intentionally omitted <==**

where _k (α)_ is given in (8.5). For the left tail, the symmetry relations _fX (x_ ; _α, β)_ = _fX (_ − _x_ ; _α,_ − _β)_ and _FX (x_ ; _α, β)_ = _F X (_ − _x_ ; _α,_ − _β)_ can be used. Figure 8.6 shows an example of the quality of these asymptotic results by plotting the RPE of using (8.10) to approximate the density, with _α_ = 1 _._ 5 and _β_ = 0 _._ 5. The magnitude of the ordinate _x_ in each tail was chosen such that, for larger values, the numeric integration (8.2) began to break down.[3] 

> 3 Obviously, this is not an absolute statement on the use of (8.2) (via (1.60)) for these parameter values, but rather an artefact of the simple implementation we used, based on Matlab’s general integration routine quadl with convergence tolerance 10[−][9] and range of integration 0 + _ϵ_ to 1 − _ϵ_ , with _ϵ_ = 10[−][8] , in (1.60). More sophisticated methods of integration exist which are designed for oscillatory integrands, though, for our purposes, this is adequate. Of course, use of better routines would also prevent the glitches in accuracy which are apparent in Figure 8.6. 

**8.2 Asymmetric stable** 285 

**==> picture [358 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>0<br>0 −0.5<br>−1<br>−1<br>−1.5<br>−2 −2<br>−2.5<br>−3<br>−3<br>−4 −3.5<br>−4<br>−5<br>−4.5<br>−6 −5<br>−120 −100 −80 −60 −40 −20 0 20 40 60 80 100 120 140<br>**----- End of picture text -----**<br>


**Figure 8.6** Relative percentage error of using (8.10) to approximate the _S_ 1 _._ 5 _,_ 0 _._ 5 density in the left and right tails 

From the asymptotic tail behaviour, we can ascribe a particular meaning to parameter _β_ . Let _α <_ 2 and _X_ ∼ _Sα,β (_ 0 _,_ 1 _)_ . Then, from (8.9) and the symmetry relation _FX (x_ ; _α, β)_ = _F X (_ − _x_ ; _α,_ − _β)_ , a calculation devoid of any mathematical rigour suggests (correctly), as _x_ →∞, 

**==> picture [281 x 56] intentionally omitted <==**

i.e., _β_ measures the asymptotic difference in the two tail masses, scaled by the sum of the two tail areas. 

There is one more special case of the stable distribution for which a closed-form expression for the density exists, namely when _α_ = 1 _/_ 2 and _β_ = 1, which is often referred to as the L´evy, or Smirnov, distribution. If _X_ ∼ _S_ 1 _/_ 2 _,_ 1 _(_ 0 _,_ 1 _)_ , then 

**==> picture [265 x 13] intentionally omitted <==**

The L´evy distribution arises in the context of hitting times for Brownian motion (see, for example, Feller, 1971, pp. 52, 173). Example I.7.6 showed that it arises as a limiting case of the inverse Gaussian distribution, and Example I.7.15 showed that, if _Z_ ∼ N _(_ 0 _,_ 1 _)_ , then _Z_[−][2] follows a L´evy distribution. Example 1.19 discussed the relationship between its m.g.f. and its c.f. 

Two applications of l’Hˆopital’s rule show that _fX(x)_ ↓ 0 as _x_ ↓ 0. The exact density (8.11) is plotted in Figures 8.7 and 8.8. (Numeric inversion of the c.f. also works in this rather extreme case, but only for about _x <_ 10.) The tail approximation (8.10) simplifies in this case to _(_ 2 _π)_[−][1] _[/]_[2] _x_[−][3] _[/]_[2] , which should be obvious from the density (8.11). It is also shown in Figure 8.8. 

286 **The stable Paretian distribution** 

**==> picture [222 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.5<br>0.45<br>0.4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>0 2 4 6 8 10<br>**----- End of picture text -----**<br>


**Figure 8.7** The p.d.f. of the L´evy distribution (8.11) 

**==> picture [211 x 173] intentionally omitted <==**

**----- Start of picture text -----**<br>
14 [×][ 10][−][3]<br>12<br>10<br>8<br>6<br>4<br>2<br>10 15 20 25 30<br>**----- End of picture text -----**<br>


**Figure 8.8** L´evy p.d.f. (solid) and tail approximation (dashed) 

Other than the normal, Cauchy and L´evy distributions, no other cases exist with closed-form p.d.f.s, although in 1954 Zolotarev expressed the p.d.f. of a handful of other cases in terms of higher transcendental functions, these being _(α_ = 2 _/_ 3 _, β_ = 1 _)_ , _(α_ = 2 _/_ 3 _, β_ = 0 _)_ , _(α_ = 3 _/_ 2 _, β_ = 1 _)_ , _(α_ = 1 _/_ 3 _, β_ = 1 _)_ , and _(α_ = 1 _/_ 2, −1 ≤ _β_ ≤ 1 _)_ (see Lukacs, 1970, p. 143). 

**8.3 Moments** 

287 

## **8.3 Moments** a 

## **8.3.1 Mean** 

As in the symmetric case, it is clear from (8.10) that moments of _X_ ∼ _Sα,β_ of order _α_ and higher do not exist when _α <_ 2. When 1 _< α_ ≤ 2, the mean of _X_ ∼ _Sα,β (µ, c)_ is _µ_ , irrespective of _β_ . This appears implausible for _β_ ̸= 0, but recall Figure 8.4, which shows that, for _β >_ 0, the mode of the density is negative, and continues to move left as _α_ ↓ 1, so that the mass in the thicker right tail is balanced out by the mass around the mode. Consider how this would be numerically verified: using (8.10), the p.d.f. can be approximated by _K_ − _(_ − _x)_[−] _[(α]_[+][1] _[)]_ as _x_ →−∞, and by _K_ + _(x)_[−] _[(α]_[+][1] _[)]_ as _x_ →+ ∞, where 

**==> picture [340 x 12] intentionally omitted <==**

so that the mean (for _α >_ 1) can be approximated by 

**==> picture [345 x 38] intentionally omitted <==**

where the interval _ℓ< x < h_ denotes the region for which the c.f. inversion formula for the p.d.f. _fX_ can be accurately evaluated. Writing the first integral as 

**==> picture [320 x 195] intentionally omitted <==**

and the third as 

(8.12) reduces to 

Evaluating (8.13) for _α_ = 1 _._ 5 and _β_ = 0 _._ 5, with _ℓ_ = −120 and _h_ = 140 (these low and high cutoff values were found during the exercise which produced Figure 8.6) and 

288 **The stable Paretian distribution** 

an integration error tolerance of 10[−][6] , we get −8 _._ 5 × 10[−][6] , which seems quite good, given the use of the tail approximation.[4] 

## **8.3.2 Fractional absolute moment proof I** 

In empirical applications, the quantity E[�] | _X_ | _[r]_[ �] , i.e., the _r_ th fractional absolute moment, _r < α_ , is often of value.[5] We derive an expression for E� | _X_ | _r_ � via two methods, restricting attention to the case of _α_ ̸= 1, _µ_ = 0, and _c_ = 1. The derivations are somewhat long, but just involve a variety of basic concepts from calculus which we give in great detail, so that they are both readable and instructive. They can, of course, be skipped; the final result is given below in (8.26). 

The proof we illustrate follows that given in Kuruoglu (2001) and the references therein, and involves a nonobvious trick, namely working with a particular function times E[�] | _X_ | _[r]_[�] . The interested reader could also pursue the references given in Samorodnitsky and Taqqu (1994, p. 18). 

First we consider the case of _r >_ 0. Let 

**==> picture [247 x 25] intentionally omitted <==**

A closed-form expression for (8.14) is given in Hoffmann-Jørgensen (1994, p. 128) and can be easily derived from the general result in Gradshteyn and Rynhik (2007, formula 3.823, p. 460), which states that 

**==> picture [348 x 36] intentionally omitted <==**

By setting _b_ = 1 and _µ_ = − _r_ , _r_ ∈ _(_ 0 _,_ 2 _)_ \ {1}, in (8.15), we have 

**==> picture [261 x 23] intentionally omitted <==**

It can be shown (e.g., using the dominated convergence theorem) that _ρ (r)_ depends continuously on _r_ , and the expression for _ρ(_ 1 _)_ is then obtained as follows. From Euler’s reflection formula (1.14) and the well-known relation 

**==> picture [239 x 10] intentionally omitted <==**

> 4 To illustrate just how heavy the tails are, integrating ‘only’ from −10 000 to 10 000 (replacing the ±∞ with ±10 000 in (8.12)) results in −0 _._ 0060. This accuracy of this result is questionable, however, depending on numerical issues inherent in the procedures and tolerances used for c.f. inversion and numeric integration. The interested reader is encouraged to investigate this in further detail, possibly using more sophisticated software for its evaluation. 

> 5 For example, in empirical finance, it plays a central role in the so-called stable GARCH process; see Mittnik, Paolella and Rachev (2002) for details. 

**8.3 Moments** 289 

we have 

**==> picture [348 x 26] intentionally omitted <==**

so that, for _r_ = 1, 

**==> picture [126 x 23] intentionally omitted <==**

Thus, 

**==> picture [270 x 26] intentionally omitted <==**

Then 

**==> picture [300 x 86] intentionally omitted <==**

or, with _t_ = _u/x_ , 

**==> picture [315 x 56] intentionally omitted <==**

The integral �0∞[sin][2] _[(tx)f][X][(x)]_[ d] _[x]_[is][clearly][convergent][for] _[t]_[∈][R][,][and][as] 

**==> picture [308 x 26] intentionally omitted <==**

we have 

**==> picture [302 x 57] intentionally omitted <==**

where the exchange of integrals can be validated by Fubini’s theorem. 

290 **The stable Paretian distribution** 

Next, as sin _(z)_ = �e _[iz]_ − e[−] _[iz]_[�] _/ (_ 2 _i)_ , 

**==> picture [358 x 93] intentionally omitted <==**

where _ϕX_ is the stable c.f. (8.8), for _µ_ = 0 and _c_ = 1. 

Observe that, up to this point, neither the particular form of the p.d.f. nor of the c.f. of the stable distribution has been used, so that (8.17) is actually a general result, perhaps of use (algebraic or computational) with other distributions. 

It is now convenient to write the c.f. as 

**==> picture [327 x 14] intentionally omitted <==**

where 

**==> picture [297 x 12] intentionally omitted <==**

Use of the transformation _w_ = _(_ 2 _t)[α]_ then gives 

**==> picture [359 x 92] intentionally omitted <==**

Now let 

**==> picture [262 x 14] intentionally omitted <==**

so that 

**==> picture [291 x 20] intentionally omitted <==**

Integration by parts then gives 

**==> picture [347 x 90] intentionally omitted <==**

**8.3 Moments** 291 

Term (8.21) evaluated at _w_ = ∞ is clearly zero. For _w_ = 0, 

**==> picture [271 x 25] intentionally omitted <==**

and l’Hˆopital’s rule is applicable.[6] Using it gives 

**==> picture [300 x 42] intentionally omitted <==**

This explicitly shows why moments for _r > α_ do not exist. For the term (8.22), use of the transformations _m_ = _zpw_ and _m_ = _znw_ easily leads to 

**==> picture [324 x 22] intentionally omitted <==**

This is essentially the result: together with (8.19), (8.23) can be used to evaluate E� | _X_ | _r_ � numerically if complex arithmetic is supported. If desired, the term _zp[r/α]_ + _zn[r/α]_ can be simplified so that complex numbers are not needed. Let _θ_ := arctan { _β_ tan _(πα/_ 2 _)_ }. Then, as 

**==> picture [216 x 29] intentionally omitted <==**

we have 

**==> picture [256 x 110] intentionally omitted <==**

But, as cos _z_ = �e _[iz]_ + e[−] _[iz]_[�] _/_ 2, 

**==> picture [298 x 25] intentionally omitted <==**

where the latter equality follows by dividing cos[2] _x_ + sin[2] _x_ = 1 by cos[2] _x_ and taking square roots. 

> 6 Notice that _w_ is real, and only the numerator contains complex numbers. The numerator approaches zero iff its real and imaginary parts do, and is differentiable iff its real and imaginary parts are (real) differentiable. A version of l’Hˆopital’s rule applicable when both the numerator and denominator are complex analytic functions of complex argument _w_ , nonconstant in a disc around zero, is given in Palka (1991, p. 304). 

292 **The stable Paretian distribution** 

Finally, let _τ_ := tan _θ_ , so that 

**==> picture [275 x 20] intentionally omitted <==**

and, thus, 

**==> picture [327 x 22] intentionally omitted <==**

or (writing the result with the wider range −1 _< r < α_ instead of 0 _< r < α_ , as will be verified below) 

**==> picture [352 x 33] intentionally omitted <==**

where 

**==> picture [170 x 26] intentionally omitted <==**

It is easy to see that (8.26) is also valid for _r_ = 0, and the extension in (8.26) to −1 _< r < α_ instead 0 _< r < α_ is now shown. Let −1 _< r <_ 0. From the inversion formula (1.54), 

**==> picture [281 x 118] intentionally omitted <==**

Gradshteyn and Ryzhik (2007, formula 3.761(9), p. 437) give the result 

**==> picture [296 x 24] intentionally omitted <==**

from which, for _a_ = _u_ (0 _< u <_ ∞) and _µ_ = _r_ + 1 (−1 _< r <_ 0), we obtain 

**==> picture [186 x 25] intentionally omitted <==**

so that 

**==> picture [290 x 25] intentionally omitted <==**

**8.3 Moments** 293 

Now, from (8.18), the transformations _w_ = _zpu[α]_ and _w_ = _znu[α]_ , and (8.24), 

**==> picture [333 x 80] intentionally omitted <==**

From Euler’s formula (1.14) and basic properties of the gamma and sine functions, 

**==> picture [351 x 33] intentionally omitted <==**

giving 

**==> picture [296 x 24] intentionally omitted <==**

or, via (8.16), 

**==> picture [351 x 35] intentionally omitted <==**

which (8.26). 

## **8.3.3 Fractional absolute moment proof II** 

The second method of proving (8.26) is outlined in Zolotarev (1986, Sections 2.1 and 2.2), and also uses a nonobvious trick. One starts with the general relation 

**==> picture [340 x 25] intentionally omitted <==**

which we first prove, using (8.15).[7] Using the identity 2 sin[2] _z_ = 1 − cos _(_ 2 _z)_ , we can write (8.15) as 

**==> picture [252 x 53] intentionally omitted <==**

> 7 This is from Zolotarev (1986, p. 63, eq. 2.1.10), but his equation is erroneously missing the _π_ in the denominator. 

294 **The stable Paretian distribution** 

or, because cos _(z)_ = cos _(_ − _z)_ , as 

**==> picture [252 x 55] intentionally omitted <==**

Setting _b_ = _x/_ 2 and _µ_ = − _r_ , 0 _< r <_ 2, leads to 

**==> picture [337 x 25] intentionally omitted <==**

or 

**==> picture [311 x 25] intentionally omitted <==**

Finally, using (8.16) and the relation _�(z)�(_ − _z)_ = − _π/_ [ _z_ sin _(zπ)_ ], which easily follows from (8.27) and _�(z_ + 1 _)_ = _z�(z)_ , we get 

**==> picture [237 x 55] intentionally omitted <==**

which is (8.29). 

Thus, for any random variable _X_ , taking expectations on both sides gives 

**==> picture [349 x 89] intentionally omitted <==**

or, switching the order of integration, 

**==> picture [335 x 56] intentionally omitted <==**

**8.3 Moments** 295 

Using (1.45), we arrive at 

**==> picture [342 x 36] intentionally omitted <==**

which is of interest in itself.[8] 

Now let _X_ be a stable Paretian random variable. Using (8.18), 

**==> picture [354 x 55] intentionally omitted <==**

Using the transformation _w_ = _t[α]_ , 

**==> picture [350 x 83] intentionally omitted <==**

This integral is the same as that in (8.20), so, following the same derivation which led to (8.25) and again using _τ_ = tan _θ_ , 

**==> picture [338 x 82] intentionally omitted <==**

Using (8.27) with _z_ = _r_ − 1 now gives 

**==> picture [293 x 54] intentionally omitted <==**

which is (8.26). 

> 8 Equation (8.30) differs from Zolotarev (1986, p. 63, eq. 2.1.9) because the latter contains two errors: the _π_ in the denominator is missing, and the exponent of _t_ in the integral is erroneously _r_ − 1. 

296 **The stable Paretian distribution** 

- ⊖ _**Example 8.1**_ With _α_ = 1 _._ 5 and _β_ = 0 _._ 5, (8.26) with _r_ = 1 gives E [ | _X_ | ] = 1 _._ 75009. For numeric evaluation, take 

**==> picture [305 x 119] intentionally omitted <==**

or, via a similar calculation which led to (8.13), 

Computing this for _α_ = 1 _._ 5, _β_ = 0 _._ 5 and _r_ = 1 with the same low and high cutoff values as before yields E | _X_ | ≈ 1 _._ 749996, which is virtually the same as the exact answer. 

A program to compute the exact and numeric values is given in Listing 8.2. ■ 

function m=stabmom(r,a,b,l,h) if r==1, k=pi/2; else, k=gamma(1-r)*cos(pi*r/2); end m=gamma(1-r/a)/k; if (b~=0) tau=b * tan(a*pi/2); f1 = (1 + tau^2)^( r/(2*a) ); f2 = cos( (r/a) * atan( tau ) ); m=m*f1*f2; end mexact=m if nargin>3 % compute numerically also tmp = a*gamma(a)*sin(pi*a/2)/pi; Km=tmp*(1-b); Kp=tmp*(1+b); d=r-a; I=-(Km/d)*((-l)^d); III=-(Kp/d)*(h^d); II=quadl(@ff,l,h,1e-6,1,r,a,b); m=I+II+III; end function I=ff(xvec,r,a,b) % compute |x|^r * f(x) I=zeros(size(xvec)); for ii=1:length(xvec) x=xvec(ii); f = asymstab(x,a,b); I(ii) = ((abs(x))^r) .* f; end 

**Program Listing 8.2** Computes (8.26) and, optionally, (8.31) 

## **8.4 Simulation** 

A method for simulating stable Paretian r.v.s was developed in Chambers, Mallows and Stuck (1976); see also Janicki and Weron (1994) and Weron (1996). Let _U_ ∼ 

**8.5 Generalized central limit theorem** 297 

Unif _(_ − _π/_ 2 _, π/_ 2 _)_ independent of _E_ ∼ Exp _(_ 1 _)_ . Then _Z_ ∼ _Sα,β (_ 0 _,_ 1 _)_ , where 

**==> picture [305 x 58] intentionally omitted <==**

and _θ_ = arctan _(β_ tan _(πα/_ 2 _)) /α_ for _α_ ̸= 1. Incorporation of location and scale changes is done as usual when _α_ ̸= 1, i.e., _X_ = _µ_ + _cZ_ ∼ _Sα,β (µ, c)_ , but for _α_ = 1, _X_ = _µ_ + _cZ_ + _(_ 2 _βc_ ln _c)/π_ ∼ _S_ 1 _,β (µ, c)_ (note that the latter term is zero for _β_ = 0 or _c_ = 1). 

For example, Figure 8.9 plots a kernel density estimate (see Section I.7.4.2), truncated to _(_ −10 _,_ 10 _)_ , of a simulated i.i.d. data set of 20 000 observations for _α_ = 1 _._ 2 and _β_ = 0 _._ 9. Overlaid is the true density, which is indeed very close to the kernel density, even in the tails. 

**==> picture [222 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>\\<br>0<br>−10 −5 0 5 10<br>**----- End of picture text -----**<br>


**Figure 8.9** Kernel density estimate (solid) of the _S_ 1 _._ 2 _,_ 0 _._ 9 _(_ 0 _,_ 1 _)_ p.d.f. based on an i.i.d. sample of size 20 000, and the true density (dashed) 

## **8.5 Generalized central limit theorem** 

Let _X_ 1 _, X_ 2 _, . . ._ be an i.i.d. sequence of r.v.s (with or without means and variances). The generalized central limit theorem states that there exist real constants _an >_ 0 and _bn_ , and a nondegenerate r.v. _Z_ such that, as _n_ →∞, 

**==> picture [97 x 31] intentionally omitted <==**

iff _Z_ ∼ _Sα,β (µ, c)_ . In the standard CLT, _an_ = _n_[−][1] _[/]_[2] . In the generalized CLT, _an_ is of the form _n_[−][1] _[/α]_ , which nests the _α_ = 2 case. 

298 **The stable Paretian distribution** 

This can be invoked in practice in the same way that the CLT is used. The normal distribution is justified as the appropriate error distribution in many applications with the reasoning that the discrepancy between the model and the observations is the cumulative result of many independent random factors (too numerous and/or difficult to capture in the model). If these factors have finite variance, then the CLT states that their sum will approach a normal distribution (and no other). Based on the same reasoning and assumptions, except allowing for infinite variances of the random factors, the generalized CLT states that the asymmetric stable Paretian distribution (with special case the normal) is the only possible candidate for modelling the error term. 

It is indeed the case that there are many data sets, from a variety of disciplines, for which the data points consist of a set of independent observations[9] but exhibit much fatter tails than the normal, and sometimes considerable skewness as well. Such data are much better modelled by use of a stable distribution instead of the normal. The most notable example is in the field of finance, where many observed quantities, such as the daily returns on financial assets (stock prices, exchange rates, etc.) deviate remarkably from the normal distribution, but are quite well fitted by a stable distribution. This also holds for the returns on real estate (see Young and Graff, 1995). Even Hollywood is far from ‘normal’: De Vany and Walls (2004) demonstrate the outstanding ability of the asymmetric stable distribution to model the profit in the motion picture business, and provide reasons for its success (see also Walls, 2005, for use of the skewed _t_ distribution for modelling box-office revenue). Other fields include telecommunications, biology, and geology; see, for example, Uchaikin and Zolotarev (1999) for a variety of examples. 

> 9 The extent of the observations being identically distributed is more of a modelling assumption, and depends on what other r.v.s are being conditioned on. 

## _**9**_ 

## **Generalized inverse Gaussian and generalized hyperbolic distributions** 

The problems we face cannot be solved at the same level of thinking we were at when we created them. (Albert Einstein) 

(Albert Einstein) 

_This chapter, and its problems and solutions, were written by Walther Paravicini._ 

## **9.1 Introduction** 

Chapter ones with skewness and fatter tails than the normal, resulting in, for example, numerous _ad hoc_ generalizations of the Student’s _t_ . Chapter 8 introduced the asymmetric stable Paretian, which is theoretically well motivated, but has the drawback that the variance does not exist, an assumption which might be deemed too extreme for certain applications. 

This chapter discusses the family of generalized inverse Gaussian distributions, which generalize the inverse Gaussian distribution presented in Section I.7.2, and the family of generalized hyperbolic distributions, which generalize the hyperbolic distribution, also introduced in Section I.7.2. The GHyp are fat-tailed and skewed, but with a finite variance, and also possess other interesting and desirable properties. Also recall that the logarithm of the hyperbolic density function is a (possibly skewed) hyperbola, while that of the normal density is a parabola. 

The GHyp was introduced in Barndorff-Nielsen (1977) and has since found a great variety of applications. For a recent discussion of its multivariate extension, see Menc´ıa and Sentana (2004). A standard reference for the GIG is still Jørgensen (1982). 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

300 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

In discussing the properties of the GIG and GHyp families, use of continuous mixture distributions (introduced in Section 7.3.2) and the modified Bessel function of the third kind (mentioned in the context of the hyperbolic distribution in Section I.7.2) will be omnipresent. We begin with a more detailed discussion of the latter. 

## **9.2 The modified Bessel function of the third kind** ae 

The integral representation of the Bessel function is the one most suitable for our purposes, so we simply take (I.7.61) as its definition: for every _ν_ ∈ R, the modified Bessel function of the third kind, here simply called the Bessel function, with index _ν_ is defined as 

**==> picture [274 x 25] intentionally omitted <==**

This choice of integral representation is interesting, because it is similar to the gamma function. Below, we will discuss how the two functions are related. As with the gamma function, values of the Bessel function can sometimes be computed explicitly, but in general, numerical methods are necessary. In Matlab, _Kν (x)_ is computed with the built-in function besselk(v,x). 

We can deduce some simple computational rules that enable us to treat the Bessel function analytically. For example, we have 

**==> picture [264 x 10] intentionally omitted <==**

To derive this, substitute _s_ = _t_[−][1] in the integral expression (9.1) to get 

**==> picture [200 x 57] intentionally omitted <==**

Also, the Bessel function can be stated explicitly for _ν_ = 1 _/_ 2, with 

**==> picture [291 x 93] intentionally omitted <==**

In addition, a recursive formula that can be used to derive explicit expressions for the Bessel function is given by 

**9.2 The modified Bessel function of the third kind** 301 

This can be derived as follows. If _ν_ = 0 we just have to show that _K_ −1 _(x)_ = _K_ 1 _(x)_ , a fact we already know. So let _ν_ ̸= 0. Let 0 _< a < b <_ ∞. Then, using integration by parts, 

**==> picture [358 x 62] intentionally omitted <==**

Now if _a_ → 0 and _b_ →∞, the l.h.s. approaches _Kν(x)_ , whereas the second term on the r.h.s. converges to 2 _[x] ν[(K][ν]_[+][1] _[(x)]_[ −] _[K][ν]_[−][1] _[(x))]_[. The first term on the r.h.s. vanishes.] By rearranging the equation, we get (9.4). See also Problem 9.2. 

For _x_ = 0, the Bessel function has a singularity. The following formulae explain how the function behaves for small values of _x_ . For _ν_ = 0, 

**==> picture [258 x 10] intentionally omitted <==**

whereas for _ν_ ̸= 0, 

**==> picture [273 x 13] intentionally omitted <==**

Further information on Bessel functions can be found in Lebedev (1972), Andrews, Askey and Roy (1999), and also Appendix C of Menc´ıa and Sentana (2004). 

Later in this chapter, we will frequently meet the following integral which is closely related to the Bessel function: 

**==> picture [294 x 38] intentionally omitted <==**

This integral converges for arbitrary _λ_ ∈ R and _χ, ψ >_ 0. In this case we have, using the notation _η_ :=[√] _χ/ψ_ and _ω_ :=[√] _χψ_ and the substitution _x_ = _ηy_ , 

**==> picture [343 x 105] intentionally omitted <==**

302 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

so that 

**==> picture [291 x 40] intentionally omitted <==**

The integral in (9.7) also converges in two ‘boundary cases’. If _χ_ = 0 and _ψ >_ 0, it converges if and only if (iff) _λ >_ 0. On the other hand, if _χ >_ 0 and _ψ_ = 0, it converges iff _λ <_ 0. In the first boundary case one gets 

**==> picture [270 x 28] intentionally omitted <==**

whereas, in the second case, we use the substitution _y_ = _ψx_[−][1] _/_ 2 to compute 

**==> picture [272 x 25] intentionally omitted <==**

Hence we have 

**==> picture [241 x 40] intentionally omitted <==**

and 

**==> picture [241 x 34] intentionally omitted <==**

The function k _λ (χ, ψ)_ possesses some symmetries, namely 

**==> picture [231 x 10] intentionally omitted <==**

and 

**==> picture [246 x 14] intentionally omitted <==**

for all _r >_ 0. To prove the latter formula, one could either check that it is true for the three explicit expressions for k _λ (χ, ψ)_ that we have just derived, or proceed as follows: substitute _x_ with _ry_ in the definition of k _λ (χ, ψ)_ to get 

**==> picture [254 x 107] intentionally omitted <==**

**9.3 Mixtures of normal distributions** 

303 

## **9.3 Mixtures of normal distributions** 

## **9.3.1 Mixture mechanics** 

The technique of constructing (countable or continuous) mixture distributions was introduced in Section 7.3, and will be used heavily in what follows. Here we consider a special type of mixture, called the _variance–mean mixture of normals_ , which will be seen to give rise to a variety of interesting examples. As the name suggests, it is a mixture of normal distributions such that the mean and variance of the mixed distributions are in a special (affine-linear) relation. But let us be more precise. 

Suppose _Z_ is a positive random variable and _µ_ and _β_ are constants. If _X_ is a random variable satisfying 

**==> picture [103 x 10] intentionally omitted <==**

then we can calculate the density function _fX_ of _X_ as follows. If _Z_ is a continuous random variable with p.d.f. _fZ_ , then 

**==> picture [168 x 25] intentionally omitted <==**

and if _Z_ is a discrete r.v. with mass function _fZ_ , then 

**==> picture [166 x 29] intentionally omitted <==**

The distribution of _X_ is thus constructed by taking normal distributions and mixing them together using the random variable _Z_ . The density of _X_ depends on _Z_ only via the p.d.f. or p.m.f. of _Z_ , hence only through the distribution of _Z_ . To streamline the notation, we will denote the distribution of _X_ by Mix _π (µ, β)_ , where _π_ is the distribution of _Z_ , subsequently called the _weight_ , and _X_ | _Z_ ∼ N _(µ_ + _βZ, Z)_ . The distribution of _X_ has _µ_ as a location parameter, seen by setting _Y_ = _X_ − _µ_ , _y_ = _x_ − _µ_ , and, in the continuous case, using the usual univariate transformation (I.7.65) to get 

**==> picture [358 x 25] intentionally omitted <==**

which does not involve _µ_ . If the parameter _β_ is nonzero, then the distribution will usually be skewed. In the simplest case, the random variable _Z_ has finitely many possible values, i.e., the weight _π_ has finite support, and we are mixing a finite number of normal distributions, as in Example 7.13. 

The situation is far more interesting with continuous weights, as the next example shows. 

304 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

⊚ _**Example 9.1**_ Let _Z_ ∼ Exp _(λ)_ and _µ_ = _β_ = 0. Then 

**==> picture [318 x 186] intentionally omitted <==**

This is the Laplace density with scale parameter 1 _/_ √2 _λ_ , as was obtained in Example 7.19 via use of the m.g.f. ■ 

Now the question arises as to which distributional class is obtained when taking a more general distribution family as mixing weights, such as gamma. Before treating this problem, a rather general distribution family is introduced which nests the gamma. Plugging this family into the mixing procedure will provide the vast class of distributions referred to as generalized hyperbolic. 

## **9.3.2 Moments and generating functions** 

One of the features of constructing a distribution by mixing is that one can essentially read off the properties of the distribution given the properties of the chosen weight. The central tools we require for the moments and generating functions are as follows. Suppose _Z_ ∼ _π_ and _X_ ∼ Mix _π (µ, β)_ . Then we have expected value 

**==> picture [231 x 22] intentionally omitted <==**

variance 

**==> picture [240 x 25] intentionally omitted <==**

**9.3 Mixtures of normal distributions** 305 

third central moment 

**==> picture [250 x 24] intentionally omitted <==**

moment generating function 

**==> picture [248 x 27] intentionally omitted <==**

and characteristic function 

**==> picture [251 x 27] intentionally omitted <==**

In these formulae, if the right-hand side exists then so does the left-hand side. Furthermore, the mixed distribution Mix _π (µ, β)_ depends on _π, µ_ , and _β_ in a continuous fashion. This makes it easier to determine the limiting cases of certain families of mixed distributions by analysing the limiting cases of the family of mixing weights involved. 

- ⊚ _**Example 9.2**_ To prove (9.13) when _Z_ is a continuous random variable, first note that, for every _z >_ 0, the integral 

**==> picture [108 x 25] intentionally omitted <==**

is just the mean of a normal distribution with parameters _µ_ + _βz_ and _z_ , so an application of Fubini’s theorem gives 

**==> picture [303 x 86] intentionally omitted <==**

which is (9.13). ■ 

⊚ _**Example 9.3**_ Analogously, to prove (9.16) when _Z_ is a continuous random variable, we use the equation 

**==> picture [232 x 25] intentionally omitted <==**

306 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

which is just the moment generating function for a normal distribution with parameters _µ_ + _βz_ and _z_ , where _z >_ 0 is arbitrary (see Example 1.3 or Table I.C.7). Thus 

**==> picture [306 x 88] intentionally omitted <==**

which is (9.16). ■ 

One can derive the other equations in a very similar fashion (see Problem 9.3). 

## **9.4 The generalized inverse Gaussian distribution** 

## **9.4.1 Definition and general formulae** 

The generalized inverse Gaussian (GIG) p.d.f. is given by 

**==> picture [292 x 24] intentionally omitted <==**

where k _λ (χ, ψ) λ, χ_ , and _ψ_ . We denote the parameter space by ; GIG[,][which][consists][of][three][cases][given][by] 

**==> picture [312 x 48] intentionally omitted <==**

One can show that the GIG distribution depends continuously on its parameters _λ, χ_ , and _ψ_ . The GIG distribution generalizes quite a number of distribution families; for example, the GIG reduces to the gamma distribution in boundary case I. The normal case of the GIG distribution, i.e., if the parameters have values _λ_ ∈ R and _χ, ψ >_ 0, is usually considered to be the GIG distribution in the strict sense. The boundary cases are included in the definition of GIG because it helps organize all the interesting subfamilies and limit cases that we will detail in the next section. 

The simple program in Listing 9.1 computes the GIG density in the normal case. Numerically integrating the density via quadl(@gigpdf,lo,hi,1e8,0,lambda,chi,psi) (where lo and hi specify the range of integration) indeed yields 1.0 to (over) eight significant digits. Figure 9.1 shows the GIG density for several parameter values. 

**9.4 The generalized inverse Gaussian distribution** 307 

function f=gigpdf(x,lambda,chi,psi) eta = sqrt(chi/psi); omega = sqrt(chi*psi); c = 1 / (2 * eta^lambda * besselk(lambda,omega)); p1 = c * x.^(lambda-1); p2 = -0.5 * (chi ./ x + psi * x); f = p1 .* exp(p2); 

**Program Listing 9.1** Computes the GIG p.d.f. in the normal case ( _λ_ ∈ R _, χ >_ 0 _, ψ >_ 0) 

**==> picture [190 x 437] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.3 l = 1<br>l = 2<br>l = 3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>0 5 10 15<br>0.3 c = 1<br>c = 10<br>0.25 c = 30<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>0 5 10 15<br>0.3<br>y = 1<br>y = 1/2<br>0.25 y = 1/4<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>0 5 10 15<br>**----- End of picture text -----**<br>


**Figure 9.1** The GIG p.d.f.: in all cases, nonspecified parameters are unity, e.g., in the top graph, _χ_ = _ψ_ = 1 

308 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

We will now compute general expressions for the moments and the m.g.f. of the GIG distribution using the function k _λ (χ, ψ)_ . Afterwards, we will apply these results to the subclasses of GIG and discuss the actual _existence_ of the moments – in general, a somewhat precarious[1] endeavour. 

Assume that _(λ, χ, ψ)_ ∈ _�_ GIG and _X_ ∼ GIG _(λ, χ, ψ)_ . Then the _r_ th raw moment of _X_ is 

**==> picture [304 x 85] intentionally omitted <==**

It follows that 

**==> picture [224 x 24] intentionally omitted <==**

and 

**==> picture [337 x 26] intentionally omitted <==**

The moment generating function of _X_ can also be determined: 

**==> picture [336 x 86] intentionally omitted <==**

## **9.4.2 The subfamilies of the GIG distribution family** 

For an overview consult Table 9.1 and Figure 9.2. 

_9.4.2.1 The proper_ GIG _distribution (if λ_ ∈ R _, χ >_ 0 _, ψ >_ 0 _)_ 

Here, in the normal case, an interesting alternative parameterization of the GIG distribution is available: set _η_ :=[√] _χ/ψ_ and _ω_ :=[√] _χψ_ . Then the parameters _λ_ and _ω_ are 

> 1 _Precarious_ is a word that contains all vowels exactly once, like equation, Austin Powers, Julia Roberts, sequoia, and behaviour (at least in the UK). There are words in foreign languages as well: Alufolie (German, ‘tin foil’), vino spumante (Italian, ‘sparkling wine’) and lu´om`and`ık`e (Chinese, ‘romantic’), and, among the shortest, oiseau (French, ‘bird’) and aiuole (Italian, ‘flower bed’). 

**9.4 The generalized inverse Gaussian distribution** 309 

**Table 9.1** Special cases of GIG 

|**Table 9.1**<br>Special cases of GIG||||
|---|---|---|---|
|Name|Parameter range|||
|normal case|_λ_∈R|_χ >_0|_ψ >_0|
|gamma (Gam)|_λ >_0|_χ_ =0|_ψ >_0|
|inverse gamma (IGam)|_λ <_0|_χ >_0|_ψ_ =0|
|exponential (Exp)|_λ_=1|_χ_ =0|_ψ >_0|
|positive hyperbolic (pHyp)|_λ_=1|_χ >_0|_ψ >_0|
|L´evy|_λ_= −1_/_2|_χ >_0|_ψ_ =0|
|inverse Gaussian (IG)|_λ_= −1_/_2|_χ >_0|_ψ >_0|
|limiting case Dirac _�x_, _x_ ≥0|_λ_∈R|_η_ →_x_|_ω_→∞|



**==> picture [191 x 92] intentionally omitted <==**

**----- Start of picture text -----**<br>
GIG<br>Gam proper GIG IGam<br>pHyp IG<br>Exp Dirac Lévy<br>**----- End of picture text -----**<br>


**Figure 9.2** The subclasses of the GIG distribution: solid arrows point to subclasses, dashed arrows indicate limits 

scale-invariant, and _η_ is a scale parameter (see Problem 9.5). We will switch between the parameterizations throughout this chapter whenever it seems useful. Note that, in the normal case, the p.d.f. of the GIG distribution can be expressed as 

**==> picture [326 x 32] intentionally omitted <==**

which, recalling the location–scale form (I.7.1), confirms that _η_ =[√] _χ/ψ_ is a scale parameter. This distribution possesses all moments, and a moment generating function on a neighbourhood of zero: if _r_ ∈ R, then the _r_ th raw moment of _X_ ∼ GIG _(λ, χ, ψ)_ is 

**==> picture [290 x 25] intentionally omitted <==**

This equation can be derived by plugging (9.8) into (9.18). In Problem 9.8 we use this equation to prove 

**==> picture [239 x 27] intentionally omitted <==**

310 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

By making use of (9.19), (9.20), and (9.21), the following can be shown: 

**==> picture [326 x 26] intentionally omitted <==**

and 

**==> picture [324 x 28] intentionally omitted <==**

_9.4.2.2 The gamma distribution_ Gam _(if λ >_ 0 _, χ_ = 0 _, ψ >_ 0 _)_ In boundary case I, the GIG distribution reduces to the gamma distribution 

**==> picture [128 x 10] intentionally omitted <==**

It possesses a moment generating function on a neighbourhood of zero, and all positive, but not all negative moments. Let _r_ ∈ R. Then the _r_ th raw moment of _X_ ∼ GIG _(λ,_ 0 _, ψ)_ exists iff _r >_ − _λ_ , and then 

**==> picture [302 x 26] intentionally omitted <==**

This formula is well known, and we can easily read it off equation (9.18) using (9.9). Similarly, 

**==> picture [252 x 24] intentionally omitted <==**

and 

**==> picture [291 x 28] intentionally omitted <==**

_9.4.2.3 The inverse gamma distribution_ IGam _(if λ <_ 0 _, χ >_ 0 _, ψ_ = 0 _)_ In boundary case II, the GIG distribution reduces to the inverse gamma distribution 

**==> picture [138 x 10] intentionally omitted <==**

with density 

**==> picture [282 x 39] intentionally omitted <==**

**9.4 The generalized inverse Gaussian distribution** 311 

(see Problem I.7.9). It possesses all negative, but not all positive moments. Its m.g.f. is only defined on the negative half-line. Let _r_ ∈ R. Then the _r_ th raw moment of _X_ ∼ GIG _(λ, χ,_ 0 _)_ exists iff _r <_ − _λ_ , and 

**==> picture [301 x 24] intentionally omitted <==**

The mean (and variance) exist if _λ <_ −1 (and _λ <_ −2); these are 

**==> picture [325 x 24] intentionally omitted <==**

The preceding equations follow from (9.18), (9.19), and (9.20), respectively, by an application of (9.10). The moment generating function can be computed from (9.21), but we have to be somewhat careful. The numerator of (9.21) has to be computed using (9.8), whereas (9.10) is needed for the denominator: 

**==> picture [298 x 28] intentionally omitted <==**

where MGIG _(_ 0; _λ, χ,_ 0 _)_ = 1. 

_9.4.2.4 The exponential distribution_ Exp _(if λ_ = 1 _, χ_ = 0 _, ψ >_ 0 _)_ If _λ_ = 1, _χ_ = 0 and _ψ >_ 0, then the p.d.f. of the GIG distribution reduces to 

**==> picture [244 x 25] intentionally omitted <==**

i.e., an exponential distribution with parameter _ψ/_ 2, 

**==> picture [114 x 10] intentionally omitted <==**

this being a special case of the gamma distribution mentioned above. 

_9.4.2.5 The positive hyperbolic distribution_ pHyp _[if λ_ = 1 _, χ >_ 0 _, ψ >_ 0 _]_ 

The log-density of this distribution is a hyperbola and, like all GIG distributions, it is positive (i.e., it is supported on the positive half-line), hence the name. Below, we detail the hyperbolic distribution family Hyp, the log-density of which is also a hyperbola, but living on the whole real line. To avoid possible confusion, one could alternatively deem the GIG distribution with _λ_ = 1 a generalized exponential distribution, because we have just seen that GIG _(_ 1 _,_ 0 _, ψ)_ is an exponential distribution. However, we have already given this name to the GED distribution we met in (I.7.73) and (7.1). Moreover, the name _positive hyperbolic distribution_ is widespread in the literature, where it is, for instance, used to model particle size data collected by the Viking Mars landers (see Garvin, 1997; and Christiansen and Hartmann, 1991, pp. 237–248, and the references therein). 

312 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

We parameterize it as follows: 

**==> picture [200 x 10] intentionally omitted <==**

It is a matter of taste whether to include the case _χ_ = 0 in the pHyp family; to be consistent with the literature, we treat GIG _(_ 1 _,_ 0 _, ψ)_ , i.e., the exponential distribution Exp _(ψ/_ 2 _)_ , as a limiting case ( _χ_ → 0) rather than a subcase of the positive hyperbolic distribution. The p.d.f. of pHyp is given by 

**==> picture [309 x 42] intentionally omitted <==**

The moments and the m.g.f. of the pHyp distribution can be obtained by evaluating the formulae for the normal case stated above for _λ_ = 1. 

Note that the parameter space of the exponential distribution, considered as a subfamily of GIG, is located precisely where the parameter spaces of the gamma distribution ( _χ_ = 0) and the positive hyperbolic distribution ( _λ_ = 1) meet. 

_9.4.2.6 The L´evy distribution (if λ_ = −1 _/_ 2 _, χ >_ 0 _, ψ_ = 0 _)_ The L´evy distribution is a very interesting subfamily of the inverse gamma distribution, 

**==> picture [224 x 11] intentionally omitted <==**

which we have already encountered in (I.7.56) and (8.11). Its p.d.f. is 

**==> picture [291 x 23] intentionally omitted <==**

The moment generating function of this distribution can be calculated as follows for _t_ ≤ 0: 

**==> picture [345 x 55] intentionally omitted <==**

This formula implies that the sum of independent L´evy-distributed random variables again follows a L´evy distribution. We will show how to derive this fact when we discuss the analogous result for the IG distribution. As we saw in Example I.7.6, the L´evy distribution is a limiting case of the inverse Gaussian distribution, which in turn can be found to be a subfamily of GIG, as detailed next. 

**9.4 The generalized inverse Gaussian distribution** 313 

_9.4.2.7 The inverse Gaussian distribution_ IG _(if λ_ = −1 _/_ 2 _, χ >_ 0 _, ψ >_ 0 _)_ If _λ_ = −1 _/_ 2, then the GIG distribution in the normal case reduces to the inverse Gaussian distribution: 

**==> picture [191 x 10] intentionally omitted <==**

Note that we introduced an alternative parameterization, IG2 _(λ, µ)_ , in (I.7.54). The p.d.f. of a IG1 _(χ, ψ)_ random variable is 

**==> picture [296 x 42] intentionally omitted <==**

with 

**==> picture [343 x 29] intentionally omitted <==**

where _ω_ :=[√] _χψ_ and _η_ :=[√] _χ/ψ_ . That is, 

**==> picture [342 x 26] intentionally omitted <==**

as in (I.7.55). 

## _**Remarks**_ **:** 

**(a)** Expressing (9.35) as 

**==> picture [302 x 57] intentionally omitted <==**

using the relation 

**==> picture [235 x 25] intentionally omitted <==**

and _ψ_ = _χ/η_[2] (from the definition of _η_ above), the IG density can also be written as 

**==> picture [184 x 31] intentionally omitted <==**

which is (the same form as) (I.7.54). 

314 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

**(b)** As in the case of pHyp and Exp, it is again a matter of taste whether one should consider the limiting case _λ_ = −1 _/_ 2, _χ >_ 0, _ψ_ = 0, i.e., the L´evy distribution, to be a subclass of IG. We decided, for the sake of consistency with the literature, to exclude the L´evy distribution from IG, so it is just a limiting case. However, there are some conceptual properties that both distribution families share, indicating that L´evy and IG could also be put into a single family. ■ 

The moments of the IG distribution are calculated in Problem 9.12. The m.g.f. of the IG distribution can be expressed in the following simple form: 

**==> picture [332 x 19] intentionally omitted <==**

Indeed, from (9.25) and (9.3), the m.g.f. of the IG distribution reduces as follows: 

**==> picture [318 x 133] intentionally omitted <==**

This makes sense whenever _t_ ≤ _ψ/_ 2. Note that this formula also makes sense for = _ψ_ 0, and, in this case, we get the m.g.f. of the L´evy distribution. We now discuss the distribution of the sum of independent IG r.v.s by analysing the m.g.f. The following argument also holds for the L´evy distribution by plugging in _ψ_ = 0. 

Recalling from (2.2) that, for independent r.v.s _X_ and _Y_ , M _X_ + _Y(t)_ = M _X(t)_ M _Y(t)_ , ind it follows that, if _Xi_ ∼ IG1 _(χi, ψ)_ , then the m.g.f. of _S_ = _X_ 1 + _X_ 2 + · · · + _Xn_ is given by 

**==> picture [348 x 68] intentionally omitted <==**

2 for all _t_ ∈ _(_ −∞ _, ψ/_ 2 _)_ , where _χ_ = � _χ_ 1[1] _[/]_[2] + _χ_ 2[1] _[/]_[2] + · · · + _χn_[1] _[/]_[2] � . Because the m.g.f. of a nonnegative r.v. uniquely determines its distribution, as discussed in Section 1.2.4, we can conclude that _S_ ∼ IG1 _(χ, ψ)_ . If we let _ψ_ = 0, then the same argument shows that the sum of independent L´evy r.v.s also follows a L´evy distribution. 

**9.5 The generalized hyperbolic distribution** 315 

_9.4.2.8 The degenerate or Dirac distribution as a limiting case_ 

Suppose that _X_ is a _constant_ r.v. having some constant value _x_ ∈ R. Then _X_ has a distribution which we call the _degenerate_ or _Dirac distribution_ with value _x_ , and denoteLet _λ_ it ∈byR A and _x_[.] _x_ ∈ [0 _,_ ∞ _)_ . Then, with _ω_ =[√] — _χψ_ and _η_ =[√] _χ/ψ_ , 

**==> picture [328 x 10] intentionally omitted <==**

These special cases are presented in Table 9.1, and a synopsis of the connections between the various special cases is given in Figure 9.2. 

## **9.5 The generalized hyperbolic distribution** 

The family of generalized hyperbolic (GHyp) distributions is obtained by mixing normals using the GIG family as weights. This approach would give us a natural parameterization of the GHyp family, taking the three parameters _λ_ , _χ_ , and _ψ_ of the GIG distribution plus the parameters _β_ and _µ_ appearing in the mixing procedure. But historically, another parameterization has dominated the literature, which we will also use. As such, we show how to convert between the two parameterizations. This enables us to work with either of them, switching from one to the other whenever it is convenient. 

## **9.5.1 Definition, parameters and general formulae** 

For given parameters _α, β_ , and _δ_ , set _χ_ := _δ_[2] and _ψ_ := _α_[2] − _β_[2] . Now define the generalized hyperbolic distribution (GHyp) as follows. Let _α, δ_ ∈ R≥0, _λ, µ_ ∈ R and _β_ ∈ [− _α, α_ ]. For _(λ, χ, ψ)_ ∈ ©) GIG[,][we][define][the][generalized][hyperbolic][distribution] GHyp _(λ, α, β, δ, µ)_ as a GIG _(λ, χ, ψ)_ –variance–mean mixture of normal distributions, i.e., 

**==> picture [282 x 12] intentionally omitted <==**

The domain of variation of the parameters of the GHyp distribution is _λ, µ_ ∈ R, _α, δ_ ≥ 0, _β_ ∈ [− _α, α_ ] such that the following conditions are satisfied: 

**==> picture [200 x 34] intentionally omitted <==**

In order to calculate the p.d.f. of the GHyp distribution, we have to solve the integrals appearing in the mixing procedure. At first glance, this does not appear to be an attractive activity! In order to save time and effort, we do the calculation just once, in its most general form, giving us a somewhat mysterious formula for the 

316 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

p.d.f. involving the function k _λ (χ, ψ)_ (which has already appeared as the normalizing constant of the GIG distribution). When discussing the subfamilies of GHyp, we will deduce more explicit formulae for the p.d.f. 

Let _λ, µ_ ∈ R, _α, δ_ ≥ 0, _β_ ∈ [− _α, α_ ] such that _(λ, δ_[2] _, α_[2] − _β_[2] _)_ ∈ _�_ GIG. Then from (9.39), 

**==> picture [336 x 199] intentionally omitted <==**

or 

**==> picture [324 x 45] intentionally omitted <==**

Before we arrive at more explicit, but less general, expressions for the density, we derive the general formulae for the mean, variance, and m.g.f. of GHyp. To calculate the expected value, we use (9.13) for mixtures of normals, and the expression calculated for the mean of the GIG distribution. Suppose _X_ ∼ GHyp _(λ, α, β, δ, µ)_ , and define _χ_ := _δ_[2] and _ψ_ := _α_[2] − _β_[2] . For _Z_ ∼ GIG _(λ, χ, ψ)_ , we proved above that 

**==> picture [92 x 24] intentionally omitted <==**

so, by the mean equation (9.13), it follows that 

**==> picture [178 x 24] intentionally omitted <==**

Similarly, it follows from 

**==> picture [206 x 26] intentionally omitted <==**

**9.5 The generalized hyperbolic distribution** 317 

and (9.14) that 

**==> picture [360 x 26] intentionally omitted <==**

Admittedly, this latter expression is somewhat complicated and not particularly handy.[2] But this complexity precisely illustrates the utility of the mixture approach, via the GIG distribution. Attempting to calculate the variance of the GHyp distribution directly would be clumsy and unnecessarily difficult. 

Analogously to the above computations, we use (9.16) and the general formula (9.21) for the m.g.f. of the GIG distribution to get 

**==> picture [258 x 27] intentionally omitted <==**

Now 

**==> picture [245 x 12] intentionally omitted <==**

so 

**==> picture [152 x 29] intentionally omitted <==**

This holds for all _t_ such that − _α_ − _β < t < α_ − _β_ . 

## **9.5.2 The subfamilies of the GHyp distribution family** 

However, we can use the mixing mechanics as a tool to get an overview of the vast number of important subfamilies. As GHyp is constructed as a GIG mixture of normals, it follows that to every subfamily of GIG there corresponds a subfamily of GHyp, and, moreover, this GHyp subfamily inherits properties from the mixing weights used. This is the reason for having discussed the subfamilies of GIG in such detail. 

_9.5.2.1 The proper_ GHyp _distribution (if λ_ ∈ R _, α >_ 0 _, β_ ∈ _(_ − _α, α), δ >_ 0 _, µ_ ∈ R _)_ 

_It follows that χ_ := _δ_[2] _>_ 0 _and ψ_ := _α_[2] − _β_[2] _>_ 0 _, so we have a mixture of proper_ GIG _distributions._ The normal case ( _χ >_ 0 _, ψ >_ 0) can be considered to be a GHyp distribution in the strict sense, and we can use (9.8) to derive its p.d.f. from the general formula (9.40), 

> 2 Menc´ıa and Sentana (2004) give impressive expressions even for the skewness and kurtosis of GHyp in the multivariate case. 

318 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

**==> picture [294 x 97] intentionally omitted <==**

**==> picture [360 x 98] intentionally omitted <==**

_**Remark**_ **:** There is a considerable amount of confusion in the literature about the suitable domain of variation for the parameters of the GHyp distribution. Because we have introduced GHyp as a GIG mixture of normals, we decided to give GHyp the rather complicated parameter space which is described on page 315, reflecting the fact that the natural domain of variation for the parameters of the GIG distribution comprises two boundary cases. Various authors give GHyp this larger parameter space but introduce it having the p.d.f. (9.41), which does not make sense on the boundary, e.g., for _α_ = _β_ = 0. In fact, the general formula (9.40) represents the p.d.f. of GHyp on the whole parameter space and (9.41) is only true for the ‘normal case’ which we termed the _proper_ GHyp distribution. ■ 

Listing 9.2 gives a program which computes the GHyp p.d.f. in the normal case. Numerically integrating the density via quadl(@ghyppdf,lo,hi,1e8,0,lambda,alpha,beta) (where lo and hi specify the range of integration) verifies that the density is proper. Numeric integration can also be used to calculate the c.d.f. Figure 9.3 shows the GHyp density for several parameter values. 

function f=ghyppdf(x,lambda,alpha,beta,delta,mu) if nargin<6, mu=0; end if nargin<5, delta=1; end a=alpha; b=beta; lam=lambda; % just easier to work with c=sqrt(a^2 - b^2); y = sqrt(delta^2 + (x-mu).^2); t1=c^lam * y.^(lam - 0.5); t2=sqrt(2*pi) * a^(lam-0.5) * delta^lam * besselk(lam,delta*c); d1=besselk(lam-0.5,a*y) .* exp(b*(x-mu)); f = (t1./t2) .* d1; 

**Program Listing 9.2** Computes the GHyp p.d.f. in the normal case 

**9.5 The generalized hyperbolic distribution** 319 

**==> picture [186 x 434] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.4<br>l = 1<br>0.35 l = 2<br>l = 4<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−2 0 2 4 6 8 10<br>a = 2<br>1 a = 4<br>a = 8<br>0.8<br>0.6<br>0.4<br>0.2<br>0<br>−2 −1 0 1 2 3 4 5<br>0.5<br>b = 9/5<br>0.45 b = 6/5<br>b = 1/5<br>0.4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−4 −2 0 2 4 6 8 10<br>**----- End of picture text -----**<br>


**Figure 9.3** The GHyp p.d.f. for _δ_ = 1 and _µ_ = 0: (top) _α_ = 2 and _β_ = 1; (middle) _λ_ = 1 and _β_ = 1; (bottom) _λ_ = 1 and _α_ = 2 

In the normal case, we use the abbreviations 

**==> picture [320 x 31] intentionally omitted <==**

320 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

Suppose _X_ ∼ GHyp _(λ, α, β, δ, µ)_ and _Z_ ∼ GIG _(λ, χ, ψ)_ . To deduce an expression for the mean, we could either use the general formula for the mean of GHyp derived above, or apply equation (9.13) for mixtures of normals and the expression calculated for the mean of the GIG distribution in the normal case, 

**==> picture [84 x 24] intentionally omitted <==**

implying 

**==> picture [170 x 24] intentionally omitted <==**

By a similar argument, 

**==> picture [318 x 26] intentionally omitted <==**

An expression for the m.g.f. of the GHyp distribution in the normal case can be derived in the same way using (9.16) and (9.25), but we can also directly deduce it from the general formula. In any case, 

**==> picture [278 x 44] intentionally omitted <==**

with convergence strip given by those values of _t_ such that − _α_ − _β < t < α_ − _β_ . Using the abbreviation _ψt_ := _α_[2] − _(β_ + _t)_[2] , and recalling that _χ_ = _δ_[2] _>_ 0 and _ψ_ = _α_[2] − _β_[2] _>_ 0, this can also be expressed as 

**==> picture [150 x 29] intentionally omitted <==**

_9.5.2.2 The variance–gamma distribution_ VG _(if λ >_ 0 _, α >_ 0 _, β_ ∈ _(_ − _α, α), δ_ = 0 _, µ_ ∈ R _)_ 

_Then χ_ = _δ_[2] = 0 _and ψ_ = _α_[2] − _β_[2] _>_ 0 _, resulting in a gamma mixture of normals._ If we want to apply the general formula (9.40) to compute the p.d.f. in this case, we have to be careful. As _δ_ = 0, we have to use (9.9) rather than (9.8) to compute the denominator in (9.40), whereas the numerator can be calculated as in the normal case: 

**==> picture [343 x 48] intentionally omitted <==**

**9.5 The generalized hyperbolic distribution** 321 

We will refer to this as the _variance–gamma_ distribution (VG), so that 

VG _(λ, α, β, µ)_ := GHyp _(λ, α, β,_ 0 _, µ)._ 

It was derived directly in Example 7.20, with _µ_ = 0, and substituting _b_ = _λ_ , _m_ = _β_ , and _c_ = _(α_[2] − _β_[2] _)/_ 2 yields (7.41). 

This distribution was popularized by Madan and Seneta (1990) in their study of financial returns data,[3] and continues to receive attention in this context; see Seneta (2004) and the references therein. Bibby and Sørensen (2003) also propose the name normal–gamma (NG) distribution. See Problem 9.9 for expressions for mean, variance, and m.g.f. of the GHyp distribution in boundary case I, i.e., of the variance–gamma distribution. 

## _9.5.2.3 The hyperbolic asymmetric (Student’s) t distribution_ HA _t (if λ <_ 0 _, β_ ∈ R _, α_ = | _β_ | _, δ >_ 0 _, µ_ ∈ R _)_ 

_Now, χ_ = _δ_[2] _>_ 0 _and ψ_ = _α_[2] − _β_[2] = 0 _, and we have an inverse gamma mixture of normals._ There are two cases to distinguish, _α_ = | _β_ | _>_ 0 and _α_ = _β_ = 0. 

For the former, note that the denominator of (9.40) has to be computed using (9.10), and the numerator can be treated as above to get 

**==> picture [343 x 30] intentionally omitted <==**

where 

**==> picture [90 x 13] intentionally omitted <==**

In the second case, where _α_ = _β_ = 0, the equation changes quite dramatically. Both the numerator and the denominator of (9.40) have to be calculated by the use of (9.10), yielding 

**==> picture [327 x 145] intentionally omitted <==**

> 3 Madan and Seneta (1990) only consider the symmetric case, and use a different parameterization than the one we adopt. To convert _to_ their notation, set _v_ = 1 _/λ_ , _σ_[2] = _(_ 2 _λ)/α_[2] , and _m_ = 1. To convert _from_ their notation, set _β_ = 0, _λ_ = 1 _/v_ , and _α_[2] = 2 _/(σ_[2] _v)_ . 

322 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

which (as _β_ = 0) is symmetric about _µ_ . If _δ_[2] = −2 _λ_ =: _n_ , then this is a Student’s _t_ density with _n_ degrees of freedom. The parameter _δ_ is just a scale parameter of the distribution GHyp _(λ,_ 0 _,_ 0 _, δ, µ)_ , and _µ_ is a location parameter. 

In light of (9.45), we see that (9.44) can be interpreted as (yet another) skewed _t_ distribution. Running out of names for generalized _t_ distributions, we term this the _hyperbolic asymmetric_ (Student’s) _t_ , or HA _t_ , given by 

**==> picture [174 x 10] intentionally omitted <==**

where _n_ = −2 _λ_ , _n >_ 0, _β, µ_ ∈ R, _δ >_ 0, and _λ_ = − _n/_ 2. Bibby and Sørensen (2003) refer to it as the _asymmetric scaled t distribution_ , whereas Aas and Haff (2005, 2006), who have also analysed its applications to skewed financial data, name it the _(generalized hyperbolic) skew Student’s t_ . For _β_ ̸= 0, this distribution has p.d.f. 

**==> picture [336 x 30] intentionally omitted <==**

where, as before, _yx_ = � _δ_[2] + _(x_ − _µ)_[2] . As in (9.45), if _β_ = 0, it reduces to the Student’s _t_ p.d.f. 

**==> picture [256 x 36] intentionally omitted <==**

More precisely, this is the usual _t_ distribution with _n_ degrees of freedom if we set _δ_[2] = _n_ . Figure 9.4 illustrates the density of HA _t_ for three values of _β_ . 

For a discussion of the mean, variance, and m.g.f. of GHyp in boundary case II, the reader is referred to Problem 9.10. 

**==> picture [210 x 165] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.8<br>b = 0<br>0.7 b = 2<br>b = 4<br>0.6<br>0.5<br>0.4<br>0.3<br>0.2<br>0.1<br>0<br>−3 −2 −1 0 1 2 3 4 5 6<br>**----- End of picture text -----**<br>


**Figure 9.4** Hyperbolic asymmetric _t_ density (9.46) for _µ_ = 0 and _δ_ = 1 

**9.5 The generalized hyperbolic distribution** 323 

_9.5.2.4 The asymmetric Laplace distribution_ ALap _(if λ_ = 1 _, α >_ 0 _, β_ ∈ _(_ − _α, α), δ_ = 0 _, µ_ ∈ R _)_ 

_Then χ_ = 0 _, ψ >_ 0 _, and λ_ = 1 _, i.e., we have an exponential mixture of normals._ This is a subfamily of the variance–gamma distribution, the resulting density being 

**==> picture [342 x 24] intentionally omitted <==**

with distributional notation 

**==> picture [162 x 10] intentionally omitted <==**

Note that, with _β_ = 0, this to 

**==> picture [48 x 20] intentionally omitted <==**

which is the usual location–scale Laplace p.d.f. (I.7.17); more precisely, 

**==> picture [154 x 14] intentionally omitted <==**

This agrees with Example 9.1, which showed that the exponential mixture of normals results in a Laplace distribution. So the question arises as to what we get if we take the positive hyperbolic distribution, which generalizes the exponential distribution, as the mixing weight. The answer is Hyp, the hyperbolic distribution, which we discuss next. 

_**Remark**_ **:** The density of the asymmetric Laplace distribution can be reparameterized in the case _µ_ = 0 as follows. Define _β_[+] := _α_ − _β_ and _β_[−] := _α_ + _β_ , then 

**==> picture [197 x 31] intentionally omitted <==**

So the asymmetric Laplace can be constructed by taking two Laplace densities with parameters _β_[+] and _β_[−] , one for the positive and one for the negative half-line. We have met this way of producing asymmetric from symmetric distributions in Chapter 7, and indeed, if we apply the formula (7.9) of Fern´andez and Steel to the Laplace distribution, we get ALap. More precisely, remembering that the density of Laplace is _f_ Lap _(x_ ; _σ)_ = 1 _/(_ 2 _σ)_ e[|] _[x]_[|] _[/σ]_ , we are looking for _θ_ and _σ_ such that _β_[+] = 1 _/(σθ)_ and _β_[−] = _θ/σ_ . It is straightforward to check that 

**==> picture [163 x 30] intentionally omitted <==**

give the solution. 

**==> picture [9 x 8] intentionally omitted <==**

324 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

_9.5.2.5 The hyperbolic distribution_ Hyp _(if λ_ = 1 _, α >_ 0 _, β_ ∈ _(_ − _α, α), δ >_ 0 _, µ_ ∈ R _)_ 

_Here λ_ = 1 _, χ >_ 0 _, ψ >_ 0 _, so this is a_ pHyp _mixture of normals._ The hyperbolic distribution, Hyp, is defined as the distribution[4] 

**==> picture [170 x 10] intentionally omitted <==**

The density, as derived in Problem 9.11, is 

**==> picture [353 x 41] intentionally omitted <==**

In the boundary case _δ_ → 0, we have � _δ_[2] + _(x_ − _µ)_[2] →| _x_ − _µ_ | and we get the skewed Laplace distribution we met in (9.47), this being an Exp mixture of normals as we have seen above. 

As already mentioned, the name of this family originates from the shape of the logdensity. The log-densities of the hyperbolic distribution are hyperbolae, even in the skewed case ( _β_ ̸= 0), while the log-density of the normal distribution is a parabola. Exactly as parabolae are limits of hyperbolae, the normal distribution is a limit of hyperbolic distributions. 

## _9.5.2.6 An asymmetric Cauchy distribution (if λ_ = −1 _/_ 2 _, β_ ∈ R _, α_ = | _β_ | _, δ >_ 0 _, µ_ ∈ R _)_ 

This is a special case of the hyperbolic asymmetric _t_ distribution HA _t_ , discussed above. If we use the L´evy distribution as a mixing weight, then we get a distribution having the following p.d.f. (just take the p.d.f. of HA _t_ for _λ_ = −1 _/_ 2): 

**==> picture [284 x 60] intentionally omitted <==**

for _β_ ̸= 0 and letting 

**==> picture [94 x 13] intentionally omitted <==**

In the symmetric case, i.e., with _β_ = 0, we get 

**==> picture [188 x 27] intentionally omitted <==**

i.e., HA _t(_ −1 _/_ 2 _,_ 0 _, δ, µ)_ is a Cauchy distribution. The Cauchy distribution does not possess a moment generating function, but we can prove that, if _X_ follows 

> 4 We write Hyp3 for this parameterization because, in Chapter I.7, we have already introduced two alternative parameterizations, called Hyp1 and Hyp2. 

**9.5 The generalized hyperbolic distribution** 325 

_f_ HA _t(x_ ; −1 _/_ 2 _, β, δ, µ)_ with _β_ ̸= 0 and − _α_ − _β_ ≤ _t_ ≤ _α_ + _β_ , then 

**==> picture [238 x 15] intentionally omitted <==**

Note that, as _α_ = | _β_ |, the m.g.f. is not on a neighbourhood of zero but rather on a closed interval such that one of the borders is zero. 

We do not bother to give HA _t(_ −1 _/_ 2 _, β, δ, µ)_ a name of its own. It is a subfamily of the hyperbolic asymmetric _t_ distribution HA _t_ and a limiting case of the following, rather general subfamily of GHyp, which is of much greater importance in our context, and the calculations concerning the m.g.f. can be done in this more general situation. 

_9.5.2.7 The normal inverse Gaussian distribution_ NIG _(if λ_ = −1 _/_ 2 _, α >_ 0 _, β_ ∈ _(_ − _α, α), δ >_ 0 _, µ_ ∈ R _)_ 

The normal inverse Gaussian (NIG) distribution is as 

NIG _(α, β, δ, µ)_ := GHyp _(_ −1 _/_ 2 _, α, β, δ, µ),_ 

and has density 

**==> picture [350 x 38] intentionally omitted <==**

The preceding formula still makes sense if _α_ = | _β_ | _>_ 0 and it is then just the p.d.f. of the asymmetric Cauchy distribution that we have just met. So the asymmetric Cauchy distribution is a limiting case of NIG, and if _α, β_ → 0, we get the usual Cauchy distribution. 

The formulae for the mean, variance, and skewness for the NIG distribution take a much simpler form than for the general case of GHyp. If _X_ ∼ NIG _(α, β, δ, µ)_ , then 

**==> picture [336 x 24] intentionally omitted <==**

where _η_ = _δ/_ � _α_[2] − _β_[2] and _ω_ = _δ_ � _α_[2] − _β_[2] . For the m.g.f., we obtain 

**==> picture [309 x 17] intentionally omitted <==**

Problems 9.11 and 9.12 derive these results. 

seen that the family of inverse Gaussian distributions has a stability property in that the sum of independent IG r.v.s is again IG distributed. This carries over to the NIG distribution, as we shall see in the last section of this chapter. 

_**Remark**_ **:** Above we have seen that the L´evy distribution is a limit of IG distributions and could even be considered as a subcase. In the same way, the (asymmetric) Cauchy distribution could be considered a subfamily of the NIG distribution with _α_ = | _β_ |. That this would make sense can be underpinned by the fact that the Cauchy distribution and the NIG distribution share important properties such as stability under sums of independent r.v.s. However, we decided to exclude the Cauchy distribution from NIG to be consistent with the literature, and also to ensure that it is easier to reparameterize the NIG, as we will see below. ■ 

326 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

Tables 9.2 and 9.3 and Figure 9.5 provide an overview of the results pertaining to the GHyp distributional class. 

**Table 9.2** Special cases of GHyp 

|**Table 9.2**<br>Special cases of|GHyp|||||||
|---|---|---|---|---|---|---|---|
|Name|Abbrev.||Parameter range|||||
|variance–gamma|VG|_λ >_0|_α >_0|_β_ ∈_(_−_α, α)_||_δ_ =0|_µ_∈R|
|asymmetric Laplace|ALap|_λ_=1|_α >_0|_β_ ∈_(_−_α, α)_||_δ_ =0|_µ_∈R|
|Laplace|Lap|_λ_=1|_α >_0|_β_ =0||_δ_ =0|_µ_∈R|
|hyperbolic|Hyp|_λ_=1|_α >_0|_β_ ∈_(_−_α, α)_||_δ >_0|_µ_∈R|
|hyperbolic asymmetric _t_|HA_t_|_λ <_0|_α_ = |_β_||_β_ ≥0||_δ >_0|_µ_∈R|
|Student’s _t_|_t_|_λ <_0|_α_ =0|_β_ =0||_δ >_0|_µ_∈R|
|Cauchy|Cau|_λ_= −1_/_2|_α_ =0|_β_ =0||_δ >_0|_µ_∈R|
|normal inverse Gaussian<br>NIG||_λ_= −1_/_2|_α >_0|_β_ ∈_(_−_α, α)_||_δ >_0|_µ_∈R|
|normal (as a limit)|N|_λ_∈R|_α_ →∞|_β_ →_β_0|_δ_<br>_α_|→_σ_2|_µ_∈R|



**Table 9.3** Connections between GIG and GHyp 

|Mixing weight|Resulting distribution|
|---|---|
|proper GIG|proper GHyp|
|gamma (Gam)|variance–gamma (VG)|
|exponential (Exp)|asymmetric Laplace (ALap)|
|exponential (Exp) with _β_ =0|Laplace (Lap)|
|positive hyperbolic (pHyp)|hyperbolic (Hyp)|
|inverse gamma (IGam)|hyperbolic asymmetric _t_ (HA_t_)|
|inverse gamma with _β_ =0|Student’s _t_|
|L´evy|an asymmetric Cauchy|
|L´evy with _β_ =0|Cauchy|
|inverse Gaussian (IG)|normal inverse Gaussian (NIG)|
|Dirac _�x_ with _x >_0|normal distribution|



**==> picture [218 x 120] intentionally omitted <==**

**----- Start of picture text -----**<br>
GHyp<br>VG proper  GHyp HA t<br>Hyp NIG Student's  t<br>ALap<br>Lap Normal Cauchy<br>**----- End of picture text -----**<br>


**Figure 9.5** The subclasses of the GHyp distribution: solid arrows point to subclasses, dashed arrows indicate limits 

**9.5 The generalized hyperbolic distribution** 

327 

## **9.5.3 Limiting cases of GHyp** 

There are two limiting cases of the GHyp distribution which are noteworthy: the normal distribution and the GIG distribution. The first is of obvious practical and theoretical interest, whereas the second limit just shows what happens as the GHyp distribution becomes maximally skewed, and is primarily of ‘academic interest’. 

As mentioned in (9.38), the one-point distribution is a limiting case of the GIG distribution family. Taking the one-point distribution as a mixing weight results in a degenerate mixture, i.e., just a normal distribution. To be more precise, let _µ, β_ 0 ∈ R and _σ_[2] ∈ R _>_ 0, so that 

**==> picture [150 x 15] intentionally omitted <==**

As the mixture depends continuously[5] on the weight and the mixing parameters, we can conclude that, if GIG converges to a Dirac distribution, then GHyp converges to a normal distribution; hence the following convergence behaviour of GHyp. 

**Normal distribution as a limiting case:** Let _σ_ 0[2] _[>]_[ 0][and] _[µ]_[0] _[, β]_[0][∈][R][.][Then,][for][all] _λ_ ∈ R, 

**==> picture [176 x 13] intentionally omitted <==**

as _α_ →∞, _δ_ →∞, _µ_ → _µ_ 0, and _β_ → _β_ 0 with _δ/α_ → _σ_ 0[2][.] 

Similarly, as is shown in Eberlein and Hammerstein (2004) for the proper GIG distribution, direct calculation reveals the following. 

**GIG distribution as a limiting case** : Let _λ_ 0 ∈ R and _ψ_ 0 _, χ_ 0 ≥ 0 such that _(λ_ 0 _, χ_ 0 _, ψ_ 0 _)_ is in the parameter space _�_ GIG of the GIG distribution. Then 

**==> picture [172 x 10] intentionally omitted <==**

as _α_ →∞, _β_ →∞, and _δ_ → 0 such that _α_ − _β_ → _ψ_ 0 _/_ 2 and _αδ_[2] → _χ_ 0. 

Note that the condition _α_ − _β_ → _ψ_ 0 _/_ 2 means that _β_ and _α_ converge ‘at the same speed’ to infinity, so the GHyp distribution with these parameter values becomes more and more skewed to the right until there is no mass remaining on the negative halfline; this results in a positive GIG distribution. Doing the same thing, but bending the GHyp distribution more and more to the left, we get a symmetric picture, namely the reflected GIG distribution on the negative half-line, which we denote by − GIG: 

**The reflected GIG distribution as a limiting case** : Let _λ_ 0 ∈ R and _ψ_ 0 _, χ_ 0 ≥ 0 such that _(λ_ 0 _, χ_ 0 _, ψ_ 0 _)_ ∈ _�_ GIG. Then 

GHyp _(λ_ 0 _, α, β, δ,_ 0 _)_ →− GIG _(λ_ 0 _, χ_ 0 _, ψ_ 0 _)_ 

as _α_ →∞, _β_ →−∞, and _δ_ → 0 such that _α_ + _β_ → _ψ_ 0 _/_ 2 and _αδ_[2] → _χ_ 0. 

> 5 The notion of continuity (or convergence) that has to be used at this point is the notion of _weak continuity_ (or _weak convergence_ ) which also gives rise to the term _convergence in distribution_ for random variables (see, for example, Fristedt and Gray, 1997). As we do not want to say too much about this topic here, we prefer not to give the precise definitions and proofs. If desired, the reader may consider checking that the density functions converge pointwise in the two cases of convergence that we mention in this paragraph. 

328 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

In both cases, if _µ_ ̸= 0, we have to shift the resulting distribution by _µ_ (yielding a shifted GIG or − GIG distribution). 

## **9.6 Properties of the GHyp distribution family** 

## **9.6.1 Location–scale behaviour of GHyp** 

If _X_ ∼ GHyp _(λ, α, β, δ, µ)_ and _a, b_ ∈ R with _a_ ̸= 0, then 

**==> picture [280 x 10] intentionally omitted <==**

This fact can be proved in several ways. We choose the brute force method and calculate the p.d.f. of _aX_ + _b_ using the general formula (9.40) for the p.d.f. of GHyp (we use the abbreviations _α_[′] = _α/_ | _a_ |, _β_[′] = _β/a_ , and _δ_[′] = _δ_ | _a_ | as well as _µ_[′] = _aµ_ + _b_ ): 

**==> picture [341 x 259] intentionally omitted <==**

_**Remark**_ **:** There is another way to analyse the location–scale behaviour of GHyp which gives us more insight than the direct calculation. By our construction, GHyp is a mixture with mixing weight GIG, and there is close relation between the scale behaviour of the weight and the location–scale behaviour of the resulting mixed distribution that we will now outline. 

First, an obvious bit of notation. If _π_ is a distribution on R and _a, b_ ∈ R, then we write _aπ_ + _b_ for the distribution with the property that, if _Z_ ∼ _π_ , then _aZ_ + _b_ ∼ _aπ_ + _b_ . Now the following theorem is true. 

**9.6 Properties of the GHyp distribution family** 329 

If _π_ is a positive (continuous) distribution and _a, b_ ∈ R such that _a_ ̸= 0, then for all _β, µ_ ∈ R: 

**==> picture [189 x 11] intentionally omitted <==**

To see this, let _X_ and _Z_ be random variables such that _Z_ ∼ _π_ and _(X_ | _Z)_ ∼ N _(µ_ + _βZ, Z)_ . Then, by definition, _X_ ∼ Mix _π (µ, β)_ . To derive the distribution of _aX_ + _b_ we use 

**==> picture [276 x 14] intentionally omitted <==**

Because _aX_ + _b_ | _Z_ and _aX_ + _b_ | _a_[2] _Z_ describe the same distribution, we can rewrite the formula for it as 

**==> picture [214 x 25] intentionally omitted <==**

**==> picture [139 x 10] intentionally omitted <==**

If we use _π_ = GIG _(λ, δ_[2] _, α_[2] − _β_[2] _)_ as a mixing weight, then we can use the formula 

**==> picture [158 x 12] intentionally omitted <==**

proved in Problem 9.5, to get 

**==> picture [256 x 14] intentionally omitted <==**

**==> picture [155 x 12] intentionally omitted <==**

**==> picture [185 x 12] intentionally omitted <==**

**==> picture [153 x 10] intentionally omitted <==**

providing a conceptual proof of the above result. 

**==> picture [9 x 8] intentionally omitted <==**

## **9.6.2 The parameters of GHyp** 

The GHyp parameters admit the following interpretations. 

- _α_ is the tail parameter, in the sense that it dictates their fatness. The larger _α_ is, the lighter are the tails of the GHyp distribution. When _α_ = 0 and −2 _λ_ = _δ_ =: _n_ , the GHyp reduces to a _t_ distribution with _n_ degrees of freedom. 

- _β_ ∈ [− _α, α_ ] is the skewness parameter. As | _β_ | grows (compared to _α_ ), so does the amount of skewness, and the distribution is symmetric when _β_ = 0. 

330 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

Note that _β_ also the fatness of the tails of the GHyp distribution in that it can shift mass from one tail to the other. More precisely, 

**==> picture [292 x 13] intentionally omitted <==**

Observe how the limiting form of the p.d.f. is the product of the function | _x_ | _[λ]_[−][1] and an exponential-tail law (at least if | _β_ | _< α_ ); hence, the tails are referred to as ‘semi-heavy’ (see Barndorff-Nielsen, 1998; Prause, 1999, eq. 1.19). 

If | _β_ | = _α >_ 0, then one of the tails is a (heavy) power-tail and the other is semiheavy, while, if _α_ = _β_ = 0, then both tails are heavy. Note that | _β_ | = _α_ means that we are in boundary case II (with _λ <_ 0), so we are talking about the hyperbolic asymmetric _t_ distribution HA _t_ . Aas and Haff (2005, 2006) discuss the unbalanced tails of the HA _t_ distribution and demonstrate its usefulness for modelling financial data. 

- _µ_ is a location parameter. When _β_ = 0, the distribution is symmetric, and _µ_ coincides with the mean, if the first moment of the distribution exists. 

- _δ_ is a ‘peakedness’ parameter, and controls the shape of the p.d.f. near its mode. The larger _δ_ is, the flatter the peak of the density becomes. If _δ_ assumes its minimum allowed value of zero, then the GHyp reduces to a (generalized) Laplace distribution, with its characteristic pointed peak. 

- _λ_ is a shape parameter which the p.d.f. in a way. 

## **9.6.3 Alternative parameterizations of GHyp** 

There is one obvious parameterization for GHyp that we have already used in Section 9.5.1 when we first introduced GHyp and calculated its moments: 

**==> picture [196 x 12] intentionally omitted <==**

In our context of representing GHyp as a GIG mixture of normals, this is the _natural parameterization_ . It is obviously quite close to our _standard parameterization (λ, α, β, δ, µ)_ and we only use the variables _χ_ and _ψ_ as abbreviations to streamline our formulae. 

There are at least four alternative parameterizations, three of which can be found throughout the literature. They differ from the parameterizations given above in that they parameterize _just the proper_ GHyp _distribution_ with | _β_ | _< α_ and _δ >_ 0. 

1. The proper GHyp distribution has the feature that _χ >_ 0, _ψ >_ 0, so the mixing weights are proper GIG distributions. So we can use the alternative parameterization for proper GIG to get an alternative parameterization for proper GHyp: 

**9.6 Properties of the GHyp distribution family** 331 

**==> picture [317 x 27] intentionally omitted <==**

This parameterization was introduced on page 319 and facilitates calculations for the proper GHyp distribution. 

2. As we have seen in (9.53), the standard parameters of GHyp cannot be divided up into a location parameter, a scale parameter, and three location- and scaleinvariant parameters. However, quite obviously, _µ_ is a location parameter and a direct consequence of (9.53) is that 

**==> picture [167 x 11] intentionally omitted <==**

is a parameterization such that _δ_ is a scale parameter and _λ, α, β_ are location- and scale-invariant. 

3. Another common parameterization of proper GHyp is 

**==> picture [223 x 22] intentionally omitted <==**

Again, _µ_ and _δ_ are location and scale parameters, respectively, and _λ, ζ, ρ_ are location- and scale-invariant. This can be deduced from the fact that _ζ_ and _ρ_ can be expressed in terms of _α_ and _β_ , namely _ζ_ = _(α_[2] − _β_ 2 _)(_ 1 _/_ 2 _)_ and _ρ_ = _β/α_ . As _α_ and _β_ are both location- and scale-invariant, so are _ζ_ and _ρ_ . The parameter _ρ_ is already a good measure for the skewness of the distribution: if _ρ_ → 1, then the right tail of the distribution becomes heavy, whereas the left tail stays light, and vice versa if _ρ_ →−1. 

4. A rather instructive reparameterization of the proper GHyp distribution is 

**==> picture [208 x 13] intentionally omitted <==**

with _ζ_ and _ρ_ in case 3 above. Because _p_ and _q_ are formed out of the location- and scale-invariant parameters _ζ_ and _ρ_ , they (and _λ_ as well) are again location- and scale-invariant; _µ_ and _δ_ are a location and a scale parameter, respectively. Let us describe the domain of variation of these parameters. Obviously, _λ, µ_ ∈ R, _δ >_ 0. The parameter _ζ_ is allowed to be any positive number, so 0 _< p <_ 1. As −1 _< ρ <_ 1, we get − _p < q < p_ . So the parameters _p_ and _q_ vary in the so-called _shape triangle_ defined by 

**==> picture [143 x 14] intentionally omitted <==**

which we analyse in the next section. 

Note that, whenever _β_ = _β_ = _ρ_ = _q_ = 0, the GHyp distribution is symmetric. Thus, in the respective parameterizations, these parameters measure the asymmetry of GHyp. 

332 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

## **9.6.4 The shape triangle** 

The shape triangle was introduced by Barndorff-Nielsen, Blæsild, Jensen and Sørensen (1985), who realized that the skewness ( _γ_ 1) and the kurtosis ( _γ_ 2) of the GHyp distribution behave like 

**==> picture [86 x 13] intentionally omitted <==**

for small values of _q_ and _p_ . So it seems natural to take the parameters _q_ and _p_ to measure asymmetry and kurtosis of the (proper) GHyp distributions. As mentioned above, the parameters _(q, p)_ vary in the triangle � _(q, p)_ ∈ R[2] | 0 ≤| _q_ | _< p <_ 1�, referred to as the shape triangle of the (proper) GHyp distribution. 

What is it good for? Imagine you are working with a particular data set which lends itself to modelling with a GHyp distribution, or, better, several such data sets. To get an impression of the shapes of the estimated GHyp distributions, represent the estimated parameters _q_ and _p_ corresponding to each data set as points in the shape triangle. If the point is in the middle, the density is symmetric, while the more to the left or right the point is, the more the distribution is skewed. The further down the point is located, the less excess kurtosis is present in the distribution, and the lower value ( _q_ = 0 _, p_ = 0) represents the normal distribution. The upper boundary ( _p_ = 1) is, for _λ >_ 0, formed by the variance–gamma distribution; in particular, we find the Laplace distribution at the upper boundary. 

Let us be more precise. We have already analysed the various limiting cases of the generalized hyperbolic distribution for our standard parameterization. Now we want to find the limiting cases again in the shape triangle parameterization _(λ, p, q, δ, µ)_ ; this is done in great detail in Eberlein and Hammerstein (2004), and an instructive illustration can be found in Bibby and Sørensen (2003, p. 217). 

For convergence considerations, it is convenient to look at the GHyp distribution for fixed _λ, µ_ ∈ R, to let the parameters _q_ and _p_ vary in the shape triangle, and to use the parameter _δ_ to rescale the distributions if necessary to achieve convergence when approaching the boundary of the triangle. 

Before we discuss the behaviour of the GHyp distribution at the boundary of the shape triangle, have a look at Figure 9.6. This depicts the domain of variation of the parameters _p_ and _q_ for various choices of _λ_ . The upper edge corresponds to _p_ = 1, the dashed line in the middle corresponds to the case _q_ = 0, i.e., distributions with parameters on this line will be symmetric. On the right-hand side, they will be skewed to the right; on the left-hand side, to the left. 

Note that, for _λ <_ 0, there are many different distributions that are concentrated in the upper left-hand and and upper right-hand corners. For _δ >_ 0, we get hyperbolic asymmetric _t_ distributions, depending on _δ_ . For _δ_ → 0, the distribution gets more skewed, and, for _δ_ = 0, we have an IGam distribution in the upper right-hand corner, and the reflected distribution, − IGam, in the upper left-hand corner. 

To get a better idea of the boundary behaviour, consider Figure 9.7. This displays the domain of variation not only of the parameters _p_ and _q_ , but also of the scale parameter _δ >_ 0. In this diagram, which might be called the _shape prism_ of the GHyp distribution, we have the shape triangle as the top view of the prism. Note that distributions 

**9.6 Properties of the GHyp distribution family** 333 

**==> picture [360 x 274] intentionally omitted <==**

**----- Start of picture text -----**<br>
HA t HA t<br>Variance–Gamma (skewed to the left) Student’s  t (skewed to the right)<br>−Gam Gam −IGam IGam<br>GHyp<br>GHyp<br>−GIG GIG −GIG GIG<br>l >  0 l <  0<br>Normal Normal<br>Asymmetric Cauchy Asymmetric Cauchy<br>ALap (skewed to the left) Cauchy (skewed to the right)<br>Lap<br>−Exp Exp −Levy Levy<br>Hyp NIG<br>−pHyp pHyp −IG IG<br>l =  1 l = − 1/2<br>Normal Normal<br>**----- End of picture text -----**<br>


**Figure 9.6** The shape triangle for _λ >_ 0, _λ <_ 0 and the special cases _λ_ = 1 (Hyp) and _λ_ = − 2[1] (NIG) 

which are at opposite parts of the prism, such as the normal distribution and the GIG distribution, are very close to each other in the triangle. 

- **The lower corner:** If _p_ → 0, _ζ_ = _δ_ � _α_[2] − _β_[2] →∞, so we need to inspect the cases _α_ →∞ and _δ_ →∞. A way (and presumably the only nontrivial way) to achieve convergence of the distributions is in fact 

**==> picture [193 x 13] intentionally omitted <==**

with _β_ 0 ∈ R and _σ_ 0 _>_ 0. As we have seen in Section 9.5.3, this implies _convergence to the normal distribution_ N _(µ_ + _β_ 0 _σ_ 0[2] _[,][σ]_[ 2] 0 _[)]_[.] 

## • **The upper boundary:** 

– If _λ >_ 0, we can achieve convergence at the upper boundary by considering 

**==> picture [208 x 10] intentionally omitted <==**

Note that _ζ_ = _δ_ � _α_[2] − _β_[2] → 0 and, hence, _p_ → 1, as well as _q_ → _β_ 0 _/α_ 0, so _(q, p)_ indeed converges to some point in the upper boundary. In this case we get as a limit distribution simply GHyp _(λ, α_ 0 _, β_ 0 _,_ 0 _, µ)_ , i.e., a _variance–gamma distribution_ . 

334 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

**==> picture [241 x 415] intentionally omitted <==**

**----- Start of picture text -----**<br>
l > 0<br>d = ∞<br>Normal<br>VarianceGamma<br>−Gam<br>−GIG<br>d = 0<br>Gam<br>GIG<br>Student’s  t<br>l < 0<br>HA t<br>(skewed to the left) d = ∞<br>Normal HA t<br>(skewed to the right)<br>−IGam<br>−GIG<br>d = 0<br>IGam<br>GIG<br>**----- End of picture text -----**<br>


**Figure 9.7** The shape prism for _λ >_ 0 (top) and _λ <_ 0 (bottom). The top view yields the shape triangle 

- If _λ_ = 0, there seems to be no interesting convergence behaviour at the upper boundary. 

- If _λ <_ 0, we can consider the case 

   - _α_ →| _β_ 0| _, β_ → _β_ 0 _, δ_ → _δ_ 0 _, β/α_ → _ρ_ 0 _,_ 

with −1 ≤ _ρ_ 0 ≤ 1, _δ_ 0 _>_ 0, _β_ 0 ∈ R. If _β_ 0 ̸= 0, then _ρ_ 0 is automatically either −1 or 1. On the other hand, if _β_ 0 = 0, then this means that both _α_ and _β_ converge 

**9.6 Properties of the GHyp distribution family** 335 

to zero, but their quotient, _β/α_ , converges to some number _ρ_ 0 ∈ [−1 _,_ 1]. Now _ζ_ = _δ_ � _α_[2] − _β_[2] → 0 and _p_ → 1. On the other hand, _q_ → _ρ_ 0, so we are at the point _(ρ_ 0 _,_ 1 _)_ of the upper boundary. The resulting distribution is GHyp _(λ,_ | _β_ 0| _, β_ 0 _, δ_ 0 _, µ)_ , i.e., a _hyperbolic asymmetric Student’s t distribution_ . If _β_ 0 = 0, we get the (symmetric) _Student’s t distribution_ as a special case. Note that, if _β_ 0 = 0, then the distribution does not depend on _ρ_ 0, so at the whole upper boundary we get the same, symmetric distribution depending only on _λ_ , _δ_ and _µ_ . 

If _β_ 0 ̸= 0, then we are either in the upper left-hand corner ( _β_ 0 _<_ 0), and the distribution is skewed (heavily) to the left, or we are in the upper right-hand corner ( _β_ 0 _>_ 0), and the distribution is skewed to the right. 

- **The right boundary:** To achieve convergence in this case, we want to ensure that _ζ_ = _δ_ � _α_[2] − _β_[2] converges to some _ζ_ 0 ≥ 0. We do this by letting 

**==> picture [258 x 22] intentionally omitted <==**

where _χ_ 0 _, ψ_ 0 ≥ 0 are such that _(λ, χ_ 0 _, ψ_ 0 _)_ is in the parameter space of the GIG distribution. Then 

**==> picture [108 x 23] intentionally omitted <==**

and, hence, 

**==> picture [240 x 22] intentionally omitted <==**

so that 

**==> picture [227 x 21] intentionally omitted <==**

On the other hand, 

**==> picture [135 x 23] intentionally omitted <==**

so that _ρ_ → 1 and hence _q_ → _p_ 0. So we get something (namely _(p_ 0 _, p_ 0 _)_ ) on the right boundary, the limiting distribution being a _shifted generalized inverse Gaussian distribution_ GIG _(λ, χ_ 0 _, ψ_ 0 _)_ + _µ_ ; see also Section 9.5.3. 

Pay particular attention to the upper right-hand corner: _p_ 0 = 1 is equivalent to _χ_ 0 _ψ_ 0 = 0. If _λ >_ 0, this can be achieved if _χ_ 0 = 0, resulting in a _gamma distribution_ in the upper right-hand corner. If _λ <_ 0, this is possible for _ψ_ 0 = 0, giving us an _inverse gamma distribution_ in the upper right-hand corner. 

- **The left boundary:** By an argument completely symmetric to the one for the righthand boundary, we can achieve convergence to − GIG _(λ, χ_ 0 _, ψ_ 0 _)_ + _µ_ at the lefthand boundary. 

336 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

## **9.6.5 Convolution and infinite divisibility** 

Suppose _X_ and _Y_ are independent random variables with distributions _π_ and _ρ_ , respectively. The distribution of _X_ + _Y_ is obtained using the convolution formula, as introduced in Section I.8.2.6 and used subsequently in many chapters. Note that the distribution of _X_ + _Y_ depends on _X_ and _Y_ only through their distributions _π_ and _ρ_ . As such, a popular notation to designate the convolution of two r.v.s is _π ⋆ρ_ , read as the _convolution of π and ρ_ . If _π_ and _ρ_ have probability density functions _fπ_ and _fρ_ , then the p.d.f. of _π ⋆ρ_ is, from (I.8.42), 

**==> picture [147 x 25] intentionally omitted <==**

If _π, ρ_ and _σ_ are distributions, then the following rules easily carry over from the addition of random variables: 

**==> picture [224 x 10] intentionally omitted <==**

The _n_ -fold convolution of _π_ with itself is abbreviated by _π[⋆n]_ , i.e., 

**==> picture [96 x 23] intentionally omitted <==**

A distribution _ρ_ is called an _n_ th _convolution root of π_ if _ρ[⋆n]_ = _π_ . If _π_ is a distribution on _(_ 0 _,_ ∞ _)_ , i.e., _π_ is positive with probability one, then we want _ρ_ to be positive as well. There are distributions which do not possess convolution roots. A distribution _π_ is called _infinitely divisible_ if, for every _n_ , an _n_ th convolution root of _π_ exists (see also Problem 1.13). 

⊚ _**Example 9.4**_ Suppose _µ_ ∈ R and _σ >_ 0. Then the normal distribution N _(µ, σ_[2] _)_ is ind infinitely divisible. To see this, let _n_ ∈ N. If _Xi_ ∼ N _(µ/n, σ_[2] _/n)_ , then 

**==> picture [222 x 12] intentionally omitted <==**

So N _(µ/n, σ_[2] _/n)_ is an _n_ th convolution root of N _(µ, σ_[2] _)_ . ■ 

A mixture of normals behaves well under convolution. In particular, suppose _π_ and _ρ_ are distributions on _(_ 0 _,_ ∞ _)_ and _µπ , µρ, β_ ∈ R. Then 

**==> picture [290 x 11] intentionally omitted <==**

mix, or mix first and subsequently build the convolution product. 

**9.6 Properties of the GHyp distribution family** 337 

To show (9.55) if _π_ and _ρ_ have p.d.f.s _fπ_ and _fρ_ , respectively, write 

**==> picture [343 x 296] intentionally omitted <==**

Barndorff-Nielsen and Halgreen (1977) show that the GIG distribution is indeed infinitely divisible. In the special case of the IG distribution, we have derived above the explicit formula (9.37) which shows that the convolution of two IG distributions is again IG: 

**==> picture [287 x 13] intentionally omitted <==**

This applies also to the limiting case _ψ_ → 0, i.e., the L´evy distribution is also invariant under convolution. Analogous statements were shown to be true for the Cauchy (Example I.8.16) and normal (Examples I.9.6 and 2.5). All three cases are nested in the stable Paretian family, which is invariant under convolution; see Chapter 8. 

From the result of Barndorff-Nielsen and Halgreen (1977) mentioned above, it follows directly that the GHyp distribution is infinitely divisible (see Problem 9.13). Again, we have an explicit formula if _λ_ = −1 _/_ 2, i.e., for the NIG distribution, which is derived in Problem 9.14. This indicates why the NIG is an important subfamily: 

**==> picture [337 x 10] intentionally omitted <==**

This result also applies to the limiting case _α_ = | _β_ |, i.e., for the (asymmetric) Cauchy distribution. 

338 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

## **9.7 Problems** eee 

Success is a matter of luck. Just ask any failure. (Earl Wilson) 

Some succeed because they are destined to, but most succeed because they are determined to. (Roscoe Dunjee) 

Das Wort Schwierigkeit muß gar nicht f¨ur einen Menschen von Geist als existent gedacht werden. Weg damit! (Georg Christoph Lichtenberg) 

- **9.1.** ⋆ Prove the following convenient expression for the derivative of the Bessel function: 

**==> picture [279 x 12] intentionally omitted <==**

Hint: Use Leibniz’ rule for differentiating under the integral sign. 

- **9.2.** ⋆ Show the equations 

**==> picture [312 x 26] intentionally omitted <==**

Hint: Use equations (9.3) and (9.4). 

- **9.3.** ⋆⋆ Proceed as in Section 9.3.2 to prove the equations for the variance and the third moment, when _Z_ is a continuous random variable. 

- **9.4.** Show that, if _X_ ∼ GIG _(λ, χ, ψ)_ , then 

**==> picture [100 x 12] intentionally omitted <==**

This means that _X_ follows boundary case I iff _X_[−][1] follows boundary case II. In this sense, they are inverses to each other. Because of this, the GIG distribution in boundary case II is the inverse gamma distribution (IGam). 

- **9.5.** Show that, if _X_ ∼ GIG _(λ, χ, ψ)_ and _r >_ 0, then 

**==> picture [107 x 12] intentionally omitted <==**

- **9.6.** Verify the formulae for the raw moments and the m.g.f. of the GIG distribution for boundary case I and II, i.e., for the gamma and the inverse gamma distribution. 

- **9.7.** ⋆ Assume _λ_ ∈ R _>_ 0 and _r_ ∈ R with _r >_ − _λ_ . Let _ψ >_ 0. Show that, as _χ_ ↓ 0, the _r_ th raw moment of GIG _(λ, χ, ψ)_ as given in formula (9.22) converges to the _r_ th raw moment of the gamma distribution GIG _(λ,_ 0 _, ψ)_ given in (9.26). Use the relation given in formula (9.6). 

**9.7 Problems** 339 

- **9.8.** ⋆⋆ Assume _X_ ∼ GIG _(λ, χ, ψ)_ with _λ_ ∈ R and _χ, ψ >_ 0. 

   - **(a)** Let _Z_ := ln _X_ . Give a formula for M _Z(t)_ for all _t_ ∈ R. Hint: Equation (9.22). 

   - **(b)** Prove formula (9.23) for E[ _Z_ ] = E[ln _X_ ] using the cumulant generating function of _Z_ . 

   - **(c)** Use the same trick to determine E[ln _X_ ] when _X_ is a Gamma r.v. Compare your result with Example 1.8, where the special case _X_ ∼ _χν_[2][is][treated.] 

   - **(d)** Do the same for an inverse gamma r.v. 

- **9.9.** Show that the mean, variance, and m.g.f. of the GHyp distribution for boundary case I, i.e., for the variance–gamma distribution, are given by 

**==> picture [184 x 26] intentionally omitted <==**

and 

**==> picture [138 x 28] intentionally omitted <==**

where _X_ ∼ GHyp _(λ, α, β,_ 0 _, µ)_ , − _α_ − _β < t < α_ − _β_ , and _ψ_ = _α_[2] − _β_[2] . 

- **9.10.** Show that the mean and variance of the GHyp distribution for boundary case II, i.e., for the HA _t_ distribution, are given by 

**==> picture [256 x 52] intentionally omitted <==**

where _X_ ∼ GHyp _(λ, α, β, δ, µ)_ , writing _χ_ = _δ_[2] and _α_ = | _β_ |. 

Note that substituting _λ_ = − _n/_ 2 yields the expressions for the mean and variance found in Aas and Haff (2005, 2006); they also give expressions for the skewness and kurtosis of HA _t_ . 

Show that the m.g.f. is 

**==> picture [169 x 45] intentionally omitted <==**

where −2 _β < t_ ≤ 0. 

Discuss what happens if _β_ = 0, i.e., if _X_ is symmetric. 

340 **Generalized inverse Gaussian and generalized hyperbolic distributions** 

- **9.11.** Verify the formulae (9.48) and (9.50) for the densities of the Hyp and the NIG distribution. 

- **9.12. (a)** ⋆ Suppose that _X_ ∼ IG1 _(χ, ψ)_ , where _χ >_ 0 and _ψ >_ 0. Show that 

**==> picture [196 x 24] intentionally omitted <==**

where _η_ =[√] _χ/ψ_ and _ω_ =[√] _χψ_ . Hint: Use the explicit formula (9.3) for the Bessel function. 

   - **(b)** ⋆ Calculate the mean, variance, skewness, and m.g.f. of the NIG distribution as given in (9.51) and (9.52). Hint: Use the equations from Section 9.3.2 and the results of part ( **a** ). 

- **9.13. (a)** Show that, if _ρ_ is a distribution on _(_ 0 _,_ ∞ _)_ and _β, µ_ ∈ R, then 

**==> picture [134 x 12] intentionally omitted <==**

   - **(b)** Argue that, if _π_ is an infinitely divisible distribution on _(_ 0 _,_ ∞ _)_ and _µ, β_ ∈ R, then Mix _π (µ, β)_ is also infinitely divisible. 

- **9.14. (a)** Show the convolution (9.57) formula for the NIG distribution using the convolution formula (9.56) for the IG distributions and our knowledge of mixtures. 

   - **(b)** Show (9.57) using the formula (9.52) for the m.g.f. of the NIG distribution. 

   - **(c)** ⋆⋆ Show the following formula for the variance–gamma distribution: 

VG _(λ_ 1 _, α, β, µ_ 1 _) ⋆_ VG _(λ_ 2 _, α, β, µ_ 2 _)_ = VG _(λ_ 1 + _λ_ 2 _, α, β, µ_ 1 + _µ_ 2 _)_ 

for all _λ_ 1 _, λ_ 2 _>_ 0, _α >_ 0, _β_ ∈ _(_ − _α, α)_ , _µ_ 1 _, µ_ 2 ∈ R. 

## _**10**_ 

## **Noncentral distributions** 

The intelligent man almost everything ridiculous, the sensible man hardly anything. (Johann Wolfgang von Goethe) 

Seriousness is the only refuge of the shallow. 

(Oscar Wilde) 

The derivations of the Student’s _t_ and F densities in Examples I.9.7 and I.9.8, along with result (2.4) for the _χ_[2] distribution, hinge on (i) independence and (ii) zero means of the relevant normal random variables. The _noncentral χ_[2] , F and _t_ distributions relax the mean-zero assumption. They arise in a variety of statistical contexts, most notably for determining the power function of certain popular test statistics, though they also crop up in numerous other areas, such as engineering and finance applications. We will see that accurate calculation of their density and distribution functions entails much higher computation cost than that associated with their central counterparts, though in each noncentral case a saddlepoint approximation is applicable, underscoring once again their value. The p.d.f.s, c.d.f.s, and moments of the noncentral distributions are summarized in Tables A.9 and A.10. 

## **10.1 Noncentral chi-square** 

The noncentral _χ_[2] distribution arises directly in goodness-of-fit tests for contingency tables and likelihood ratio tests, and is fundamental for constructing the noncentral F distribution, which is ubiquitous in statistics. Perhaps somewhat unexpectedly, the noncentral _χ_[2] also has a number of uses in finance; see Johnson, Kotz and Balakrishnan (1994, pp. 467–470) for an overview. 

## **10.1.1 Derivation** 

ind Let _Xi_ ∼ N _(µi,_ 1 _)_ , _µi_ ∈ R, _i_ = 1 _, . . . , n_ , or **X** = _(X_ 1 _, . . . , Xn)_ ∼ N _n (_ _**µ** ,_ **I** _)_ , with _**µ**_ = _(µ_ 1 _, . . . , µn)_[′] ∈ R _[n]_ , so that _f_ **X** _(_ **x** _)_ = _(_ 2 _π)_[−] _[n/]_[2] exp{− _ni_ =1 _[(x][i]_[−] _[µ][i][)]_[2] _[ /]_[2][}][.] 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

342 **Noncentral distributions** 

Interest centres on the distribution of _X_ =[�] _[n] i_ =1 _[X] i_[2][.][Define] _[θ]_[=] _**[ µ]**_[′] _**[µ]**_[ =][ �] _[n] i_ =1 _[µ]_[2] _i_[,] which is referred to as the _noncentrality parameter_ . Starting as in Rao (1973, p. 181) and Stuart, Ord and Arnold (1999, Section 22.4), let **B** be an orthogonal _n_ × _n_ matrix (i.e., **B**[′] **B** = **BB**[′] = **I** ) with first row given by _**µ**_[′] _θ_[−][1] _[/]_[2] if _θ >_ 0, and take **B** = **I** _n_ if _θ_ = 0. These conditions imply that **B** _**µ**_ = _(θ_[1] _[/]_[2] _,_ 0 _, . . . ,_ 0 _)_[′] .[1] For example, with _n_ = 2 and _n_ = 3, and assuming _θ >_ 0, 

**==> picture [357 x 49] intentionally omitted <==**

where _U_ = � _µ_[2] 1[+] _[ µ]_[2] 3[,][satisfy][the][constraints][(though][are][not][unique);][see][Prob-] lem 10.4. Let **Y** = **BX** , with E [ **Y** ] = **B** _**µ**_ and _(_ **B** _**µ** )_[′] **B** _**µ**_ = _**µ**_[′] _**µ**_ = _θ_ . From the results in Section 3.2, **Y** ∼ N _(_ **B** _**µ** ,_ **I** _)_ , so that the _Yi_ are independent, unit variance, normal r.v.s with E [ _Y_ 1] = _θ_[1] _[/]_[2] , and E[ _Yi_ ] = 0, _i_ = 2 _, . . . , n_ . They have joint density 

**==> picture [232 x 29] intentionally omitted <==**

Thus, 

**==> picture [269 x 14] intentionally omitted <==**

where _Z_ := � _Y_ 2[2][+ · · · +] _[ Y]_[ 2] _n_ � ∼ _χn_[2] −1[(see][Example][2.3)][with][density] 

**==> picture [232 x 24] intentionally omitted <==**

and, from Problem I.7.6, 

**==> picture [338 x 63] intentionally omitted <==**

noting that 

**==> picture [203 x 24] intentionally omitted <==**

From (2.7) with 

**==> picture [137 x 26] intentionally omitted <==**

> 1 To see this, let **b** _j_ denote the _j_ th row of **B** . Then, from the condition on the first row of **B** , _**µ**_ ′ = **b** ′1 _[θ]_[1] _[/]_[2] and, from the orthogonality of **B** , **b** 1 _**µ**_ = **b** 1 **b**[′] 1 _[θ]_[1] _[/]_[2][=] _[ θ]_[1] _[/]_[2][and,][for] _[j]_[=][ 2] _[, . . . , n]_[,] **[b]** _[j]_ _**[µ]**_[ =] **[ b]** _[j]_ **[b]**[′] 1 _[θ]_[1] _[/]_[2][=][ 0,][i.e.,] **B** _**µ**_ = _(θ_[1] _[/]_[2] _,_ 0 _, . . . ,_ 0 _)_[′] . 

**10.1 Noncentral chi-square** 343 

and substituting _u_ = _(x_ − _y) /x_ , 

**==> picture [308 x 93] intentionally omitted <==**

or 

**==> picture [357 x 143] intentionally omitted <==**

Then, using the relations 

**==> picture [348 x 37] intentionally omitted <==**

from (I.1.3) and (I.1.51) respectively, we obtain 

**==> picture [351 x 106] intentionally omitted <==**

where _gν_ denotes the _χν_[2][density][and] _[ω][i,θ]_[=][ e][−] _[θ/]_[2] _[ (θ/]_[2] _[)][i][/i]_[!][are weights][corresponding] to a Poisson distribution. Thus, _X_ is a countable mixture distribution, as introduced in Section 7.3.1. 

344 **Noncentral distributions** 

The c.d.f. _FX_ can thus be expressed as 

**==> picture [342 x 42] intentionally omitted <==**

where _Gν_ is the c.d.f. of a _χν_[2][random variable. We will use the notation] _[ X]_[∼] _[χ]_[2] _[ (n, θ)]_ to denote a _χ_[2] r.v. with _n_ degrees of freedom and noncentrality parameter _θ_ . Thus, the notation _X_ ∼ _χn_[2][is][equivalent][to] _[X]_[∼] _[χ]_[2] _[ (n,]_[ 0] _[)]_[.] Starting from (10.3), simple manipulations show that the p.d.f. of _X_ ∼ _χ_[2] _(n, θ)_ can be represented as 

**==> picture [339 x 58] intentionally omitted <==**

where 

**==> picture [119 x 30] intentionally omitted <==**

is the Bessel function of the kind (which also arose in Example I.6.11 for the difference of two independent Poisson r.v.s, and in Example I.8.9 for Moran’s bivariate exponential). 

ind Analogous to the central _χ_[2] case, it should be clear that, if _Xi_ ∼ _χ_[2] _(νi, θi)_ , then � _ki_ =1 _[X][i]_[∼] _[χ]_[2] _[ (ν, θ)]_[,][where] _[ν]_[=][ �] _[k] i_ =1 _[ν][i]_[and] _[θ]_[=][ �] _[k] i_ =1 _[θ][i]_[.] 

## **10.1.2 Moments** 

The expected value of _X_ ∼ _χ_[2] _(n, θ)_ is, with _P_ ∼ Poi _(θ/_ 2 _)_ , 

**==> picture [302 x 67] intentionally omitted <==**

using (I.7.42) and (I.4.34).[2] Similarly, 

> 2 Note that, if _W_ ∼ N � _µ, σ_[2][�] , then _W/σ_ ∼ N _(µ/σ,_ 1 _)_ and _(W/σ)_[2] ∼ _χ_[2][ �] 1 _, µ_[2] _/σ_[2][�] . Thus, from (10.6), 

**==> picture [226 x 19] intentionally omitted <==**

which agrees with the former expression in (I.7.67). 

**10.1 Noncentral chi-square** 345 

**==> picture [290 x 87] intentionally omitted <==**

so that 

**==> picture [244 x 12] intentionally omitted <==**

∞ More generally, for _s_ ∈ R with _s >_ − _n/_ 2, E [ _X[s]_ ] = �0 _[x][s][f][X][ (x)]_[ d] _[x]_[is][given][by] 

**==> picture [351 x 43] intentionally omitted <==**

From the relation _a_[[] _[j]_[]] _�(a)_ = _�(a_ + _j)_ and (5.25), this can be written as 

**==> picture [290 x 61] intentionally omitted <==**

where 1 _F_ 1 is the confluent hypergeometric function (see Section 5.3 for details). For _s_ = −1, (10.8) simplifies to 

**==> picture [132 x 30] intentionally omitted <==**

i.e., E[ _X_[−][1] ] = E[ _(n_ + 2 _P_ − 2 _)_[−][1] ], where _P_ is a Poisson random variable. Furthermore, using the integral form of 1 _F_ 1 from (5.27), 

**==> picture [167 x 27] intentionally omitted <==**

_n_ even. For example, with _n_ = 4, this simplifies to �1 − e[−] _[θ/]_[2][�] _/θ_ for _θ >_ 0. For _θ_ = 0 and _n_ ≥ 3, it simplifies to 1 _/(n_ − 2 _)_ . 

For _s_ ∈ N, it can be shown (see Johnson, Kotz and Balakrishnan, 1994, p. 448) that 

**==> picture [273 x 30] intentionally omitted <==**

346 **Noncentral distributions** 

This yields _n_ + _θ_ for _s_ = 1 while, for _s_ = 2, (10.10) indeed to (10.7). Problem 10.6 shows that the m.g.f. of _X_ is[3] 

**==> picture [282 x 26] intentionally omitted <==**

With c.g.f. K _X(t)_ = ln M _X(t)_ , it follows that K _X_[′] _[(t)]_[ =] _[ n (]_[1][ −][2] _[t)]_[−][1][ +] _[ θ (]_[1][ −][2] _[t)]_[−][2][,] with higher-order terms easily computed, from which we obtain 

**==> picture [158 x 14] intentionally omitted <==**

For _i_ = 1 and _i_ = 2, this immediately yields the mean and variance. For the third central moment, _µ_ 3 = _κ_ 3 = 8 _(n_ + 3 _θ)_ while, from (10.10), 

**==> picture [356 x 74] intentionally omitted <==**

Of course, using this in conjunction with (I.4.49) yields _µ_ 3 = _µ_[′] 3[−][3] _[µ]_[′] 2 _[µ]_[ +][ 2] _[µ]_[3][=] 8 _(n_ + 3 _θ)_ after simplifying. 

## **10.1.3 Computation** 

Both _fX_ and _FX_ can be computed to any desired degree of accuracy by directly evaluating (10.3) and (10.4) using a finite number of terms in the sum. Alternatively, the expression in (1.74), obtained by inverting the characteristic function of _X_ , can be evaluated with numerical integration. Other methods exist, along with a variety of approximations (see Johnson, Kotz and Balakrishnan, 1994, pp. 458–467 and the references therein). The simplest approximation is to use a multiple of a central _χ_[2] ; equating the first two moments of _X_ ∼ _χ_[2] _(n, θ)_ and _Y_ ∼ _cχ_[2] _(k)_ implies _n_ + _θ_ = _ck_ and 2 _n_ + 4 _θ_ = 2 _c_[2] _k_ , or 

**==> picture [126 x 25] intentionally omitted <==**

Thus, _FX (x)_ = Pr _(X_ ≤ _x)_ is approximated by _Gk (x/c)_ , where _Gk_ is the c.d.f. of a _χ_[2] _(k)_ random variable. 

The simple form of the cumulative generating function obtained from (10.11) implies that the saddlepoint approximation can be easily implemented. In particular, we require 

> 3 This was also derived for _n_ = 1 in Problem I.7.18, which directly computed E� exp � _t(Z_ + _b)_[2][��] , where _Z_ ∼ N _(_ 0 _,_ 1 _)_ and _Y_ = _(Z_ + _b)_[2] ∼ _χ_[2][ �] 1 _, b_[2][�] . 

**10.1 Noncentral chi-square** 347 

the solution to _x_ = K _X_[′] _[(t)]_[,][or][the][zeros][of][4] _[xt]_[2][ −][2] _[t (]_[2] _[x]_[ −] _[n)]_[ −] _[n]_[ −] _[θ]_[+] _[ x]_[,][given][by] 

**==> picture [143 x 22] intentionally omitted <==**

Rearranging and using the facts that (i) the constraint _t <_ 1 _/_ 2 from (10.11), (ii) _θ_ ≥ 0, and (iii) the interior of the support of _X_ is R _>_ 0 (i.e., _x >_ 0), easily shows that _t_ − is always the correct solution. This is another example of when a closed-form solution to the saddlepoint equation and, thus, the approximate p.d.f. exists. It appears that this application of the s.p.a. was first observed by Hougaard (1988). 

## **10.1.4 Weighted sums of independent central** _**χ**_ **[2] random variables** 

There are many examples of test statistics (in particular, when working with linear regression models and time series analysis) in which the distribution of a weighted sum of independent _χ_[2] r.v.s arises. The special case with central _χ_[2] r.v.s is of most importance, so we consider it separately now; the general case is discussed below. 

ind Let _Xi_ ∼ _χ_[2] _(ni)_ and define _X_ =[�] _[k] i_ =1 _[a][i][X][i]_[,] _[a][i]_[̸=][ 0.][No][simple][expression][exists] for _fX_ or _FX_ , although several numerical methods exist for their approximation. First observe that the m.g.f. takes on a very amenable form: with _ϑi_ = _ϑi (s)_ = _(_ 1 − 2 _sai)_[−][1] , the m.g.f. of _X_ is 

**==> picture [347 x 31] intentionally omitted <==**

which is valid for _s_ such that 1 − 2 _ais >_ 0, _i_ = 1 _, . . . , k_ . The saddlepoint approximation is clearly applicable. To use it, it is necessary to consider the following three cases, depending on the _ai_ . Let _a_ = 2 min _ai_ and _a_ = 2 max _ai_ . If _a >_ 0, i.e., all _ai_ −1 are positive, then _s < a_[−][1] . If _a <_ 0, i.e., all _ai_ are negative, then _s > a_ . Otherwise, −1 _a < s < a_[−][1] . It is easy to verify that 

**==> picture [302 x 31] intentionally omitted <==**

so that the s.p.a. can be straightforwardly applied. For _k_ = 2, an explicit expression for the solution to the saddlepoint equation K _X_[′] _[(][s)]_[ˆ][ =] _[ x]_[can][be][obtained.][Otherwise,][it] needs to be solved numerically. The most important applications are such that _a <_ 0 −1 ˆ ˆ and _a >_ 0, in which case _a < s < a_[−][1] . Knowing bounds for _s_ (along with the fact that a unique value of _s_ ˆ which satisfies the saddlepoint equation exists in that range) greatly simplifies the numerical search for the saddlepoint. 

348 **Noncentral distributions** 

The c.f. of _X_ is given by 

**==> picture [353 x 37] intentionally omitted <==**

(the r.h.s. is better suited for numerical purposes), so that the inversion formulae for the p.d.f. and c.d.f. can be evaluated. 

To illustrate, let _k_ = 5, **a** = _(a_ 1 _, . . . , a_ 5 _)_ = _(_ −3 _,_ −2 _,_ −1 _,_ 1 _,_ 2 _)_ and each _ni_ = 1. The density over a large range of _x_ is shown in Figure 10.1(a) (solid line) along with the first- and second-order saddlepoint approximations. Figure 10.1(b) shows the RPE of the latter approximation along with the asymptote of −2 _._ 843, obtained by evaluating the RPE for _x_ = −450. 

**==> picture [359 x 147] intentionally omitted <==**

**----- Start of picture text -----**<br>
6<br>0.1<br>4<br>0.09<br>2<br>0.08<br>0<br>0.07<br>−2<br>0.06<br>−4<br>0.05<br>−6<br>0.04<br>−8<br>0.03<br>−10<br>0.02<br>−12<br>0.01<br>−14<br>0<br>−20 −15 −10 −5 0 5 10 15 20 −120 −100 −80 −60 −40 −20 0 20 40<br>(a) (b)<br>**----- End of picture text -----**<br>


**Figure 10.1** (a) Density of[�][5] _i_ =1 _[a][i][X][i]_[,][where] **[a]**[ =] _[ (]_[−][3] _[,]_[ −][2] _[,]_[ −][1] _[,]_[ 1] _[,]_[ 2] _[)]_[and] _[X][i]_ i _._ ∼i _._ d _. χ_[2] _(_ 1 _)_ . Solid line computed as _(FX(x_ + _δ)_ − _FX(x_ − _δ))/(_ 2 _δ)_ for _δ_ = 10[−][7] and _FX_ computed using Pan’s procedure. Dashed and dash-dotted lines are the first- and second-order saddlepoint approximations computed with Program 10.3 given in Section 10.1.5. (b) Relative percentage error of the secondorder s.p.a. 

A specific method for the c.d.f. has been developed by Grad and Solomon (1955) and Pan (1968) and is valid for this case (i.e., a weighted sum of independent central _χ_[2] r.v.s), but also with the restriction that all the degrees of freedom are one, and that the weights are all distinct, i.e., _X_ =[�] _[k] i_ =1 _[a][i][X][i]_[for] _[X][i]_ i _._ ∼i _._ d _. χ_[2] _(_ 1 _)_ and _ai_ ̸= _aj_ . The derivation involves contour integration applied to the inversion formula, and we omit it and just state the result (see also Durbin and Watson, 1971, for a proof, and an improvement, which we implement below). Let the _ai_ be in descending order, i.e., _a_ 1 _> a_ 2 _>_ · · · _> ak_ , and let _δv_ = _(_ 1 − _(_ −1 _)[v] )/_ 2 and _v_ such that _av_ +1 _<_ 0 _< av_ . Then 

**==> picture [336 x 63] intentionally omitted <==**

**10.1 Noncentral chi-square** 349 

Because the integrals in (10.15) can also be expressed as 

**==> picture [346 x 65] intentionally omitted <==**

where 

**==> picture [232 x 39] intentionally omitted <==**

and 

**==> picture [274 x 22] intentionally omitted <==**

they can be approximated via (see Farebrother, 1980a) 

**==> picture [347 x 33] intentionally omitted <==**

where _f_ denotes the functional form in (10.16) without the term _(_ 1 − _t_[2] _)_[−][1] _[/]_[2] . A value of only _N_ = 20 has been found to yield quite high accuracy in typical cases. 

Durbin and Watson (1971) recommend using (10.15) if _x >_ 0, or if _x_ = 0 and _v_ ≤ _k_ − _v_ . Otherwise, one should use 

**==> picture [338 x 64] intentionally omitted <==**

The integrals in this expression can also be transformed so that (10.17) can be applied. The program in Listing 10.1 implements this method. 

function F=pan(xvec,a,N) if nargin<3, N=20; end; a=reshape(a,length(a),1); F=zeros(size(xvec)); yin=cos((2*cumsum(ones(N,1))-1)*pi/(2*N)); for loop=1:length(xvec) x=xvec(loop); if all(a<0), F(loop)=1-AS_R52(-x,-a,yin); else, F(loop)=AS_R52(x,a,yin); end; end 

**Program Listing 10.1** Computes the c.d.f. of _X_ =[�] _[k] i_ =1 _[a][i][X][i]_[at] _[ x]_[, for] _[ X][i]_ i _._ ∼i _._ d _. χ_[2] _(_ 1 _)_ and _ai_ ̸= _aj_ . The _ai_ are input as vector a, and vector x indicates the points at which to evaluate the c.d.f. Input N dictates the number of terms in the sum (10.17), with default value 20. The program is continued in Listing 10.2 

350 **Noncentral distributions** 

function F = AS_R52(c,lambda,yin) lambda=-sort(-lambda); m=length(lambda);n=length(yin); v=min(find(lambda<=0))-1; if isempty(v),v=m; end; deltav=0.5*(1-(-1)^v); deltamv=0.5*(1-(-1)^(m-v)); F=0; if c>=0 | (c==0 & v<=m-v) for j=1:floor(0.5*v) F=F+((-1)^j) * mean(panintegrand(yin,c,lambda,[2*j,2*j-1])); end F=1+F; if deltav>0 F=F+(deltav)*(-1)^(0.5*(v+1))*mean(panintegrand(yin,c,lambda,v)); end else for j=1:floor(0.5*(m-v)) F = F + ((-1)^j) * ... mean(panintegrand(yin,c,lambda,[m-2*j+1,m-2*j+2])); end; if deltamv>0 F=F+(deltamv)*(-1)^(0.5*(m-v+1)) ... *mean(panintegrand(yin,c,lambda,v+1)); end F=-F; end; function I=panintegrand(tvec,c,lambda,outind) m=length(lambda); outnumber=length(outind); inind=1:m; for i=1:outnumber; inind=inind(find(inind~=outind(i))); end sv=1; if outnumber==2, sv=[1 ;-1]; end I=zeros(size(tvec)); for tloop=1:length(tvec) t=tvec(tloop); yv=0.5*(sum(lambda(outind)))-0.5*(lambda(outind)’*sv)*t; if yv==0 helper=0; else helper=(exp(-c/(2*(yv)))); end I(tloop)=helper ... *sqrt(abs(((yv)^(m-outnumber))/prod(yv-lambda(inind)))); end; **Program Listing 10.2** Continuation of the program in Listing 10.1 

The following code provides an example of Pan’s procedure. The output can be compared to the call to myimhof, which is a more general (but far slower) routine developed below. The last line computes the saddlepoint approximation, also discussed below. 

lambda=[-3,-1,3,4]; xvec=-10:4:20; df=ones(1,length(lambda)); noncen=zeros(1,length(lambda)); pan(xvec,lambda)’ myimhof (xvec,lambda,df,noncen,500) [pdf,cdf] = spaweightedsum(2,xvec,lambda, df, noncen); cdf 

**10.1 Noncentral chi-square** 351 

## **10.1.5 Weighted sums of independent** _**χ**_ **[2]** _**(ni**_ **,** _**θi)**_ **random variables** 

ind Generalizing the central case, let _Xi_ ∼ _χ_[2] _(ni, θi)_ and define _X_ =[�] _[k] i_ =1 _[a][i][X][i]_[,] _[a][i]_[̸=][ 0.] Notice that, because of the independence, the moments of _X_ are just straightforward functions of those of the _Xi_ . However, as before, tractable expressions for _fX_ and _FX_ are not available. From (10.11), 

**==> picture [325 x 25] intentionally omitted <==**

so that 

**==> picture [228 x 31] intentionally omitted <==**

for _s_ in a small neighbourhood of zero – the conditions for which are stated below equation (10.13). For convenience, let _ϑi_ = _ϑi (s)_ = _(_ 1 − 2 _sai)_[−][1] . Then straightforward calculation yields 

**==> picture [290 x 32] intentionally omitted <==**

and 

**==> picture [296 x 31] intentionally omitted <==**

and K _[(] X_[4] _[)][(s)]_[ =][ 48][ �] _i[k]_ =1 _[a] i_[4] _[ϑ] i_[4] _[(n][i]_[+][ 4] _[θ][i][ϑ][i][)]_[, from which the s.p.a. can be calculated once] _s_ ˆ is determined. 

Observe that, as _θi_ ≥ 0, _i_ = 1 _, . . . , k_ , K _X_[′′] _[(s) >]_[ 0, and][ K][ ′] _X[(s)]_[ is monotone increasing.] Thus, the saddlepoint equation K _X_[′] _[(][s)]_[ˆ][ =] _[ x]_[always][has][a][unique][solution][for] _[x]_[in][the] interior of the support of _X_ . The situation with min _ai <_ 0 and max _ai >_ 0 arises often and so is of particular importance. In that case, with _a_ = 2 min _ai_ and _a_ = 2 max _ai_ , −1 ˆ _a < s < a_[−][1] , i.e., _s_ lies in a known, finite-length region, which can greatly assist its numerical determination. 

A program for calculating the saddlepoint approximation to the p.d.f. and c.d.f. of _X_ is given in Listings 10.3–10.5. The saddlepoint is obtained using Newton’s (or the Newton–Raphson) method.[4] 

The s.p.a. in this context is computationally fast and yields high relative accuracy which is usually enough for practical work. However, there are situations in which 

> 4 That is, if _f_ : [ _a, b_ ] �→ R is a continuously differentiable function on the closed interval [ _a, b_ ] such that ∃ _z_ ∈ [ _a, b_ ] such that _f (z)_ = 0 and _f_[′] _(z)_ ̸= 0, and { _xn_ } is a sequence in [ _a, b_ ] defined by the recursion _xn_ +1 = _xn_ − _f (xn)/f_[′] _(xn)_ (where _x_ 1 is an arbitrary starting value in [ _a, b_ ]), then _xn_ will converge (quadratically) to _z_ . 

352 **Noncentral distributions** 

function [pdf,cdf,svec] = spaweightedsum(daniels,xvec,a,df,q,s); if nargin<6, s=0; end if nargin<5, q = zeros(length(a),1); end if nargin<4, df = ones(length(a),1); end alo=2*min(a) ; ahi=2*max(a); if alo>0 lower=-Inf; upper = 1/ahi; boundtype=1; elseif ahi<0 lower=1/alo; upper=Inf; boundtype=2; else lower=1/alo; upper=1/ahi; boundtype=3; end sstart=s; pdf=zeros(length(xvec),1); cdf=pdf; svec=pdf; for i=1:length(xvec) x=xvec(i); [s,report]=spaweightedsumsadroot(sstart,x,a,df,q,lower,upper); if (report>0) & (boundtype==3) % try again, using a grid of s values ss=lower:(upper-lower)/200:upper; x for j=2:length(ss)-1 [s,report]=spaweightedsumsadroot(ss(j),x,a,df,q,lower,upper); if report==0, disp(’valid saddlepoint found’), break, end end end svec(i)=s; %sstart=s; % turn on to use shat from xvec(i-1) as starting value if ((report==0) | (report==5)) v = 1./(1-2*s*a); K = 0.5 * sum(df .* log(v)) + s*sum(a .* q .* v); Kpp = 2 * sum(a.^2 .* v.^2 .* (df + 2 * q .* v)); pdf(i) = exp(K - x*s) / sqrt(2*pi*Kpp); fac = 2*s*x-2*K; ww=sign(s)*sqrt(fac); u=s*sqrt(Kpp); 

ind **Program Listing 10.3** The s.p.a. of the p.d.f. and c.d.f. of[�] _aiXi_ , _ai_ ̸= 0, for _Xi_ ∼ _χ_[2] _(dfi, qi)_ , where _dfi_ and _qi_ denote the degrees of freedom and noncentrality parameters, respectively. Pass _a_ , _df_ and _q_ as column vectors. Optionally pass scalar _s_ as a starting value for _s_ ˆ. The program is continued in Listing 10.4. Function spaweightedsumsadroot is given in Listing 10.5 

more precise calculations are required (such as assessing the accuracy of the s.p.a.). As was discussed in Section 10.1.4 for the central _χ_[2] case, the p.d.f. and c.d.f. inversion formulae (1.59) and (1.70) can be straightforwardly evaluated numerically using software which supports complex numbers and offers built-in numerical integration routines. Recall Example 1.25 in which the characteristic function inversion formula (1.70) was used to obtain a noncomplex integral expression for the c.d.f. of a noncentral _χ_[2] random variable. The generalization to the weighted sum _X_ is straightforward and is useful for computing environments which do not support complex arithmetic. 

**10.1 Noncentral chi-square** 353 

if ((report==5) | (abs(ww)<1e-7)) disp([’x = ’,num2str(x),’ is close to the expected value’]) Kpp0 = 2 * sum(a.^2 .* (df + 2 * q)); Kppp0 = 8 * sum(a.^3 .* (df + 3 * q)); cdf(i)=0.5+Kppp0/6/sqrt(2*pi)/Kpp0^(3/2); else - npdf=normpdf(ww); tempcdf=normcdf(ww)+npdf*(1/ww 1/u); if daniels==2 K3= 8*sum(a.^3 .* v.^3 .* (df + 3*q.*v)); K4=48*sum(a.^4 .* v.^4 .* (df+4*q.*v)); kap3= K3/(Kpp)^(3/2); kap4=K4/(Kpp)^(4/2); forboth = (kap4/8 - 5*kap3^2/24); % the cdf correction can be problematic! bigterm = forboth/u - 1/u^3 - kap3/2/u^2 + 1/ww^3; correction=npdf * bigterm; if abs(correction)/tempcdf > 0.1 disp(’The 2nd order CDF correction term is being ditched!’) correction=0; end cdf(i) = tempcdf - correction; if ((cdf(i)<0) | (cdf(i)>1)) disp(’The 2nd order CDF correction term is being ditched!’) cdf(i) = tempcdf; end else cdf(i) = tempcdf; end end if daniels==2 pdf(i) = pdf(i) * (1+forboth); end else pdf(i)=0; cdf(i)=0; end end 

**Program Listing 10.4** Continuation of Listing 10.3 

In particular, taking _ϕX (t)_ = M _X(it)_ , 

**==> picture [326 x 38] intentionally omitted <==**

and letting _zx(t)_ := e[−] _[itx] ϕX(t)_ , extending the results in Example 1.25 yields 

**==> picture [272 x 37] intentionally omitted <==**

354 **Noncentral distributions** 

function [s,report]=spaweightedsumsadroot(s0,x,a,df,q,lower,upper) tol1 = 1e-8; % how close to the edge of the support tol2 = 1e-12; % how close to zero Kpp can be in the Newton step tol3 = 1e-12; % when to stop the root search tol4 = 1e-8; % how close to zero shat may be MAXIT = 200; s=0; iter=0; derivOK=1; disc=10; report=0; while ( (iter<=MAXIT) & (derivOK==1) & (disc>=tol3) ) iter=iter+1; v = 1./(1-2*s0*a); kp = sum(a .* v .* (df + q .* v)); kpp= 2 * sum(a.^2 .* v.^2 .* (df + 2 * q .* v)); derivOK = (kpp > tol2); if derivOK s = s0 - (kp-x) / kpp; disc = abs(s-s0); s0 = s; else, report=6; break, end end if report==0 if s<lower+tol1, report = 11; elseif s>upper-tol1, report = 12; elseif iter==MAXIT, report = 3; elseif abs(s) < tol4, report = 5; end end 

**Program Listing 10.5** Called by program spaweightedsum to get _s_ ˆ 

and 

**==> picture [336 x 33] intentionally omitted <==**

Letting _u_ = 2 _t_ things a little. Then (1.70) gives 

**==> picture [259 x 25] intentionally omitted <==**

where, incorporating the product term in | _zx(t)_ | into the exponent to improve numerical accuracy, 

and 

**==> picture [232 x 86] intentionally omitted <==**

with _pj_ = _aj u_ , _bj_ = _pj_[2][and] _[c][j]_[=][ 1][ +] _[ b][j]_[.][Expression][(10.22)][is][due][to][Imhof][(1961),] which is still a very fequently cited article because of the vast number of statistical applications which require evaluation of the c.d.f. of _X_ . The method was particularly popularized by the econometric examples and Fortran programs given in Koerts and Abrahamse (1969). 

**10.1 Noncentral chi-square** 355 

As discussed in Section 1.2.5, one way of evaluating (10.22) is just to replace the indefinite integral with a definite one, by choosing an appropriate upper bound for the integral, while the second way is to transform the integrand so that the range of integration is over a finite interval, say _(_ 0 _,_ 1 _)_ , as in (1.71). For certain parameter constellations, such as small _k_ , this transformation could induce high oscillatory behavior in the integrand, making numerical integration difficult. The program in Listing 10.6 allows both ways, depending on how parameter uplim is passed. To illustrate, we use the sum of _k_ independent _χ_ 1[2][r.v.s, each with unit weight (and noncentrality parameter zero), so that] the resulting distribution is just _χk_[2][, with a c.d.f. available to machine precision. Running] 

x=1; k=1; true=chi2cdf(x,k) 

m=myimhof(x,ones(k,1),ones(k,1),zeros(k,1),-1), m-true m=myimhof(x,ones(k,1),ones(k,1),zeros(k,1),2000), m-true 

illustrates the problem with transforming to _(_ 0 _,_ 1 _)_ when _k_ is small. With _k_ = 5 instead of 1, the transformation is successful, and obviates the need to determine an appropriate upper limit. 

function cdf = myimhof (xvec,wgt,df,nc,uplim) if nargin<5, uplim=-1; end k=length(wgt); tol=1e-8; if nargin < 3, df=ones(k,1); end if nargin < 4, nc=zeros(k,1); end lx=length(xvec); cdf=zeros(lx,1); for i=1:lx, x=xvec(i); if uplim<0 cdf(i)=0.5-(1/pi)*quadl(@ff,tol,1-tol,tol,0,x,wgt,df,nc,uplim); else cdf(i)=0.5-(1/pi)*quadl(@ff,tol,uplim,tol,0,x,wgt,df,nc,uplim); end end function I = ff(tvec,x,wgt,df,nc,uplim) vlen=length(tvec); I=zeros(1,vlen); usetransform=(uplim<0); for ii=1:vlen, t=tvec(ii); if usetransform, u=(1-t)/t; else u=t; end p = u*wgt; b=p.^2; c=1+b; ss0=sum(df.*atan(p) + nc.*p./c); beta = (ss0 - x*u)/2; ss1=sum(nc.*b./c); ss2=sum(df.*log(c)); gam=exp(0.5*ss1 + 0.25*ss2); I(ii) = sin(beta) / (u*gam); if usetransform, I(ii) = I(ii) / t^2; end % don’t forget du/dt end 

**Program Listing 10.6** Implementation of (10.22). Pass uplim as a negative value to transform to interval _(_ 0 _,_ 1 _)_ , otherwise it calculates the integral as in (10.22), with upper limit uplim. Inputs wgt, df and nc refer to the weights _ai_ , the degrees of freedom _ni_ , and the noncentrality parameters _θi_ in (10.21), respectively. Pass them as column vectors 

_**Remark**_ **:** Another approach for dealing with the upper limit in the indefinite integral (10.22) is to analytically derive an upper bound to � _U_ ∞ _f (u)_ d _u_ , which then allows 

356 **Noncentral distributions** 

determination of _U_ (1961). Using this upper bound in conjunction with a chosen tolerance on the numerical integration will, in theory, ensure an upper bound on the error. However, implementations of this method which are commonly used in practice can still fail to deliver the c.d.f. with the desired accuracy. In particular, the popular Pascal implementation given in Farebrother (1990), and direct Matlab interpretations of it available from the internet, can perform so poorly as to return c.d.f. values outside [0 _,_ 1]. See Farebrother (1980, 1990) and Davies (1973, 1980) for further issues regarding the computation method.■ 

⊖ _**Example 10.1**_ To illustrate the accuracy of the s.p.a. method, let **a** = _(_ −5 _,_ −4 _, . . . ,_ 4 _,_ 5 _)_ and _Xi_ i _._ ∼i _._ d _. χ_ 1[2][.][(The][zero][weight][on] _[X]_[6][is][not][problematic][for][the][s.p.a.][or] c.f. inversion.) The density of _X_ =[�][11] _j_ =1 _[a][i][X][i]_[is][clearly][symmetric][about][zero][with] variance 2[�][11] _j_ =1 _[a] i_[2][=][ 220.] 

**==> picture [358 x 272] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.035 1<br>0.95<br>0.03<br>0.9<br>0.025 0.85<br>0.02 0.8<br>0.75<br>0.015 0.7<br>0.01 0.65<br>0.6<br>0.005<br>0.55<br>0 0.5<br>0 10 20 30 40 50 0 10 20 30 40 50<br>80 3<br>70<br>2.5<br>60<br>2<br>50<br>1.5<br>40<br>30 1<br>20 0.5<br>10 0<br>0 −0.5<br>−10<br>−1<br>−20<br>0 10 20 30 40 50 0 10 20 30 40 50<br>**----- End of picture text -----**<br>


**Figure 10.2** Accuracy of s.p.a. and normal approximation for the symmetric (about zero) r.v. _X_ = 11 � _j_ =1 _[a][i][X][i]_[,][as][given][in][Example][10.1.][(Top][left)][The][p.d.f.][of] _[X]_[using][second-order][s.p.a.][(solid)] and normal approximation (dashed). (Top right) The exact c.d.f. (solid) computed using (10.22) and the normal approximation (dashed). The s.p.a. to the c.d.f. is graphically indistinguishable from the true values and is not shown. (Bottom left) The RPE, defined as 100 _(A_ − _E)/_ min _(E,_ 1 − _E)_ , of the first-order s.p.a. (solid) and normal (dashed) approximation, where _A_ denotes the approximation and _E_ the exact c.d.f. values. (Bottom right) The RPE for the first-order (solid) and second-order (dashed) c.d.f. s.p.a. 

**10.2 Singly and doubly noncentral F** 357 

Figure 10.2 shows the quality of the s.p.a. and normal approximation. In terms of relative error, note how poorly the normal approximation performs, even though (i) _X_ is symmetric, (ii) _X_ consists of the sum of 10 independent r.v.s, each with finite variance, and (iii) the _Xi_ have exponential (as opposed to power) tails. ■ 

## **10.2 Singly and doubly noncentral F** 

The price one pays for pursuing any profession or calling is an intimate knowledge of its ugly side. (James Arthur Baldwin) 

The singly noncentral F distribution plays a central role in the analysis of variance, where it determines the power for tests of linear hypotheses. The doubly noncentral F generalizes the singly noncentral case, and also arises in such contexts; see Scheff´e (1959, pp. 134–135). In econometrics, the doubly noncentral F arises naturally in simultaneous equation models, in testing linear models with proxy variables (Kurumai and Ohtani, 1998) and in Ramsey’s (1969) popular regression specification error (RESET) test (see also DeBenedictis and Giles, 1998). It is also of use in signal processing and pattern recognition applications (Price, 1964; Helstrom and Ritcey, 1985). 

## **10.2.1 Derivation** 

**==> picture [343 x 15] intentionally omitted <==**

**==> picture [334 x 26] intentionally omitted <==**

It is straightforward to show (Problem 10.8) that the density of _F_ , _fF (x_ ; _n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ = _fF (x)_ , is given by 

**==> picture [346 x 32] intentionally omitted <==**

and _F_ is said to follow a _doubly noncentral F distribution_ , F _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ . If _θ_ 2 = 0, then this reduces to _fF (x)_ = _fF (x_ ; _n_ 1 _, n_ 2 _, θ_ 1 _,_ 0 _)_ = _fF (x_ ; _n_ 1 _, n_ 2 _, θ_ 1 _)_ , where 

**==> picture [320 x 31] intentionally omitted <==**

(taking _(θ_ 2 _/_ 2 _)_[0] = 1), which is the p.d.f. associated with the _(singly) noncentral F distribution_ .[5] Of course, with _θ_ 1 = 0, the singly noncentral F p.d.f. reduces to the 

> 5 If the noncentrality is desired only in the denominator, recall that Pr _(F < x)_ = Pr _(_ 1 _/F >_ 1 _/x)_ and use the ratio construction of _F_ given above, i.e., _F_ = _(X_ 1 _/n_ 1 _)/(X_ 2 _/n_ 2 _)_ , so that the noncentrality parameter appears in the numerator term. 

358 **Noncentral distributions** 

usual (central) F distribution (I.7.48), i.e., 

**==> picture [222 x 61] intentionally omitted <==**

The c.d.f. _FF (x_ ; _n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ = _FF (x)_ can be expressed as 

**==> picture [349 x 31] intentionally omitted <==**

where _B_ is the incomplete beta function ratio. For _θ_ 2 = 0, 

**==> picture [321 x 30] intentionally omitted <==**

which reduces to (I.7.49) in the central case. 

## **10.2.2 Moments** 

We will denote the _r_ th raw (central) moment of a doubly noncentral F r.v. as 2 _µ_[′] _r_ (2 _µr_ ), and that of a singly noncentral F as 1 _µ_[′] _r_[(][1] _[µ][r]_[).] 

From the independence of _X_ 1 and _X_ 2, the _r_ th raw moment of _X_ ∼ F _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ , is,[6] for _r < n_ 2 _/_ 2, 

**==> picture [343 x 76] intentionally omitted <==**

If _X_ ∼ F _(n_ 1 _, n_ 2 _, θ_ 1 _,_ 0 _)_ , i.e., only singly noncentral, then its _r_ th raw moment is 

**==> picture [334 x 63] intentionally omitted <==**

> 6 Note the minor typo in the bottom equation on p. 500 of Johnson, Kotz and Balakrishnan (1994). 

**10.2 Singly and doubly noncentral F** 359 

so that, recalling (10.8) and the simple expressions for the two moments of _χ_[2] _(n, θ)_ , 

**==> picture [338 x 25] intentionally omitted <==**

and 

**==> picture [276 x 61] intentionally omitted <==**

or 

**==> picture [330 x 28] intentionally omitted <==**

Also, from (10.28) and (10.12), 

**==> picture [289 x 63] intentionally omitted <==**

so that, from (I.4.49)[7] 

**==> picture [347 x 59] intentionally omitted <==**

where _ℓ_ = _θ_ 1 _/n_ 1 and _k_ = _(_ 2 _n_ 1 + _n_ 2 − 2 _)_ . Finally, it can be shown that 

**==> picture [345 x 28] intentionally omitted <==**

where 

**==> picture [305 x 65] intentionally omitted <==**

> 7 This equation is also given in the middle of p. 482 of Johnson, Kotz and Balakrishnan (1994). However, the top equation for _µ_ 3 on that same page is erroneous. 

360 **Noncentral distributions** 

Now returning to the doubly noncentral case, from (10.27), 

**==> picture [313 x 64] intentionally omitted <==**

or, using (10.28), 

**==> picture [272 x 69] intentionally omitted <==**

as _a_[[] _[i]_[]] = _�(a_ + _i) / �(a)_ and using the Kummer transformation (5.29), i.e., 1 _F_ 1 _(a, b, x)_ = e _[x]_ 1 _F_ 1 _(b_ − _a, b,_ − _x)_ . Given the simple expressions for the lower-order moments in the singly noncentral case, (10.32) is clearly more useful for computational purposes than the r.h.s. of (10.27). Furthermore, Section 5.3 gives a highly accurate and easily computed approximation to the 1 _F_ 1 function, so that, unless high accuracy is required, the moments of the doubly noncentral F are easily computed. Unfortunately, using (I.4.47), it is easy to see that (10.32) does not hold for the central moments. 

## **10.2.3 Exact computation** 

Both (10.25) and (10.26) can be directly evaluated, terminating the infinite sum when the desired degree of accuracy is reached. Consider first the singly noncentral case. Schader and Schmid (1986), Lenth (1987), and Randall (1994) made use of recursions for the incomplete beta ratio to help speed up the ‘bottleneck’ part of the evaluation of (10.26) (see also Kn¨usel and Bablok, 1996, and the references therein). The main difficulty nevertheless is that the summands, say _ci_ , are not necessarily monotonically decreasing, implying that a finite upper limit on _i_ cannot be determined simply by checking for a small enough relative _ci_ -value. As an illustration, Figure 10.3 plots the _ci_ for values 

**==> picture [276 x 9] intentionally omitted <==**

which correspond to an application in Chow and Shao (1990). The summand _ci_ reaches its maximum at _i_ = 1149 ≈ _θ_ 1 _/_ 2. A somewhat obvious strategy then suggests itself: start the sum in (10.26) at _i_ = _θ_ 1 _/_ 2 and sum in both directions (increasing and decreasing _i_ ) until the desired degree of accuracy is obtained. Particularly for large _θ_ 1, this ‘summing outwards’ is both time-saving and numerically more stable. 

**10.2 Singly and doubly noncentral F** 361 

**==> picture [261 x 196] intentionally omitted <==**

**----- Start of picture text -----**<br>
10 [0]<br>10 [−][100]<br>10 [−][200]<br>10 [−][300]<br>0 200 400 600 800 1000 1200 1400 1600 1800 2000<br>8 [×][ 10][−][5]<br>6<br>4<br>2<br>0<br>0 200 400 600 800 1000 1200 1400 1600 1800 2000<br>**----- End of picture text -----**<br>


**Figure 10.3** The summands _ci_ in (10.26) for _n_ 1 = 1, _n_ 2 = 12, _θ_ 1 = 2316 and _f_ = 990 as in (10.33). The top panel uses log10 scale 

Similar results also hold for the p.d.f. Denoting the summands in (10.24) by _di_ , empirical evidence suggests that 

**==> picture [253 x 14] intentionally omitted <==**

for _x_ ≥ E [ _F_ ], with both arg max _i (di)_ and arg max _i (ci)_ decreasing as _x_ moves to the left of E [ _F_ ]. To increase numerical precision, _di_ should be evaluated as exp {ln _di_ }. 

_**Remark**_ **:** The calculation of the singly noncentral F c.d.f. provides a good illustration of the errors and oversights in popular statistical software. 

The relevance of the nonmonotonic behaviour of summands _di_ and _ci_ is seen in the implementation in function ncfcdf of Matlab, version 5. Summing is stopped when _ci/(Ci_ + _ϵ_[1] _[/]_[4] _) < ϵ_[1] _[/]_[2] , where _ϵ_ = 2 _._ 2 × 10[−][16] represents machine tolerance and _Ci_ =[�] _[i] j_ =0 _[c][j]_[.][For][the][example][in][(10.33),][the][cutoff][value][for] _[i]_[would][be][set][to][zero] and the algorithm fails. (It now works correctly in versions 6 and 7.) 

Kn¨usel (1995) reported erroneous results in Gauss-386 (version 3.2.6) using parameters _x_ = 100, _n_ 1 = 10, _n_ 2 = 1, and _θ_ 1 = 38. The true c.d.f. is 0.828266; the s.p.a., detailed below, returns 0.825842. 

McCullough (2000) noted that, after 2.5 minutes of computing, Mathematica version 4 failed with an error message for _x_ = 1, _n_ 1 = _n_ 2 = 1000, and _θ_ 1 = 200. The true c.d.f. is 0.001860337908; the s.p.a. returns 0.001860337910. 

With these errors in mind, one can only speculate what could go wrong with the calculations in the doubly noncentral F case. This emphasizes that one should never put complete trust in even well-established computational and statistical software. ■ 

362 **Noncentral distributions** 

For the doubly noncentral case, a similar result to (10.34) applies, so that each sum in (10.23) and (10.25) may be evaluated by summing outwards, i.e., _j_ would start at _θ_ 2 _/_ 2 and work outwards and, for each _j_ , _i_ would work outwards from _θ_ 1 _/_ 2. 

This method of ‘summing outwards’ works well in terms of accuracy and stability and can readily be programmed in ‘low-level’ languages which are compiled, such as C++ or Pascal. However, in an interpreted language such as Matlab or S-Plus, it will be very slow, because it does not take advantage of the pre-compiled vectorized routines native to these languages. As such, it is much faster in Matlab to compute the p.d.f. and c.d.f. in the singly noncentral case by summing all terms from zero to, say, 3 ⌈ _θ_ 1 _/_ 2⌉ (which should catch most of the ‘mass’ in the summands) and then, if the last term is still larger than some tolerance (say, 10[−][14] ), add the terms up to, say, 10 ⌈ _θ_ 1 _/_ 2⌉. This is implemented in Listing 10.7 for the p.d.f. This approach is somewhat rudimentary and could easily be improved.[8] 

Evaluation in the doubly noncentral case just involves repeated evaluation of the singly noncentral case. This is done in the program given in Listing 10.8, though in a simple way. (A more sophisticated implementation would generalize the vectorized elements to matrices and avoid the FOR loop over _k_ .) 

function pdf = ncf1pdf(xvec,nu1,nu2,theta1,k) if nargin<5, k=0; end if (theta1==0), pdf=fpdf(xvec,nu1,nu2); return, end xlen=length(xvec); pdf=zeros(xlen,1); n12=nu1/2; n22=nu2/2; n1n22=(nu1+nu2)/2; rndtheta=round(theta1+1); for xloop=1:xlen, x=xvec(xloop); tmp=nu1*x/nu2; tmp1=tmp+1; ltmp=log(tmp); ltmp1=log(tmp1); up=3*rndtheta; c=0:up; % This upper limit is often adequate... ppln=ppdfln(c,theta1/2); bbln=gammaln(n12+c)+gammaln(n22+k)-gammaln(n1n22+c+k); dln = ppln - bbln + (n12+c-1)*ltmp - (n1n22+c+k)*ltmp1; pdf(xloop) = sum(exp(dln)); if exp(dln(end))>1e-14 % ...but if NOT enough, use a large value. c=(up+1):(10*rndtheta); ppln=ppdfln(c,theta1/2); bbln=gammaln(n12+c)+gammaln(n22)-gammaln(n12+c+n22); dln = ppln - bbln + (n12+c-1)*ltmp - (n1n22+c)*ltmp1; extra = sum(exp(dln)); pdf(xloop) = pdf(xloop) + extra; end end pdf=pdf*nu1/nu2; function y=ppdfln(x,lambda) y = -lambda + x .* log(lambda) - gammaln(x + 1); 

**Program Listing 10.7** Computes the exact p.d.f. of the singly noncentral F distribution. Argument _k_ should be ignored; it is used by program ncfpdf in Listing 10.8 

> 8 Moreover, without knowledge of the speed of decay of the terms in the sum, so that an upper bound on the sum of the infinite number of neglected terms could be computed, it is not apparent when summing should stop. It _appears_ that the algorithm employed here is adequate, but this should only be seen as a rule of thumb. To do things correctly, the skills of numerical analysis should be invoked. 

**10.2 Singly and doubly noncentral F** 363 

function pdf = ncfpdf(xvec,nu1,nu2,theta1,theta2) if nargin<5, theta2=0; end xlen=length(xvec); pdf=zeros(xlen,1); if (theta2==0) pdf = ncf1pdf(xvec,nu1,nu2,theta1); return end rndtheta2=round(theta2+1); for xloop=1:xlen x=xvec(xloop); for k=0:rndtheta2 poiswgt=exp(ppdfln(k,theta2/2)); single=ncf1pdf(x,nu1,nu2,theta1,k); val=poiswgt*single; pdf(xloop)=pdf(xloop)+val; end while val>1e-14 k=k+1; poiswgt=exp(ppdfln(k,theta2/2)); single=ncf1pdf(x,nu1,nu2,theta1,k); val=poiswgt*single; pdf(xloop)=pdf(xloop)+val; end end function y=ppdfln(x,lambda) y = -lambda + x .* log(lambda) - gammaln(x + 1); 

**Program Listing 10.8** Computes the exact p.d.f. of the doubly noncentral F distribution. Uses program ncf1pdf given in Listing 10.7 

The c.d.f. of _F_ = _(X_ 1 _/n_ 1 _) / (X_ 2 _/n_ 2 _)_ can also be computed by writing 

**==> picture [291 x 26] intentionally omitted <==**

where _Yx_ is the so-defined linear combination of _k_ = 2 independent noncentral _χ_[2] r.v.s, and then using the inversion method for weighted sums, given in (10.22). This has the advantage that the computation time involved is not a function of the noncentrality terms as it is in the outward summing method, and is thus of particular use in the doubly noncentral case with large noncentrality parameters.[9] 

## **10.2.4 Approximate computation methods** 

A popular and straightforward method based on matching moments has been given by Tiku (1972) and is discussed first. The use of the saddlepoint approximation in this context proves to be far more accurate and is developed subsequently. 

> 9 Based on this computation of the c.d.f., the p.d.f. could be approximated by numerical differentiation, though this can be problematic and is not recommended. 

364 **Noncentral distributions** 

## _10.2.4.1 three moments_ 

Tiku (1972) proposed approximating the distribution of _X_ ∼ F _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ with that of a location- and scale-shifted central F distribution, i.e., with _Fk_ 1 _,k_ 2 ∼ F _(k_ 1 _, k_ 2 _,_ 0 _,_ 0 _)_ , 

**==> picture [262 x 14] intentionally omitted <==**

by matching the mean, variance, and third central moment of _X_ and _Y_ := _hFv_ 1 _,n_ 2 − _a_ . From (10.29)–(10.31), the first three moments of _Y_ are given by 

**==> picture [302 x 61] intentionally omitted <==**

provided _n_ 2 _>_ 6. Denote the _r_ th central moment of _X_ as 2 _µr_ and define _β_ 1 = 2 _µ_[2] 3 _[/]_[ 2] _[µ]_[3] 2 and _µX_ = E [ _X_ ]. Then, with the convenient help of Maple, we obtain[10] 

**==> picture [228 x 27] intentionally omitted <==**

and 

**==> picture [194 x 32] intentionally omitted <==**

To make this operational without having to compute the 1 _F_ 1 function, Tiku (1972) used the approximation (5.32), i.e., 

**==> picture [255 x 26] intentionally omitted <==**

which increases in accuracy as _n_ 2 →∞, so that, recalling (10.32), 

**==> picture [235 x 26] intentionally omitted <==**

Notice that (10.38) contains two approximations – one is (10.37) and the other is the fact that (10.32) does not hold for the central moments. Naturally, the accuracy of the method will increase if exact values for 2 _µr_ are used instead (computed via (10.32) and (I.4.47)), which, however, somewhat defeats the object of computational simplicity. The reader may verify, however, that the increase turns out to be small, except in cases when _θ_ 2 _/n_ 2 _>_ 1 _/_ 2, in which case the method is still not particularly accurate, most notably so as _n_ 2 approaches 6. 

> 10 Although his calculations are correct, the formula for _v_ ˆ1 in Tiku (1972, eq. 8) contains a misprint. Also, the expressions for _v_ ˆ1 and _h_[ˆ] given in Johnson, Kotz and Balakrishnan (1994, p. 501) both contain misprints, and the _M_ function in equation (30.52)[′] on the same page refers to the 1 _F_ 1 function, and not to 2 _F_ 0. 

**10.2 Singly and doubly noncentral F** 365 

Tiku and Yip (1978) extended the method to the use of four moments, which does increase the accuracy in some, but not all cases. A detailed study of the accuracy of these moment-based methods is given in Butler and Paolella (1999). 

## _10.2.4.2 Saddlepoint approximation to the c.d.f._ 

By (approximately) inverting the moment generating function, the s.p.a. takes _all_ the moments into account, not just the first several. As such, we expect it to perform better than the previous method. This is indeed true, by several orders of magnitude in fact. Also, the previous method using three (four) moments is only valid for _n_ 2 _>_ 6 ( _n_ 2 _>_ 8), while the s.p.a. can be used for any _n_ 2 _>_ 0. 

ind As throughout this section, let _Xi_ ∼ _χ_[2] _(ni, θi)_ , so that _F_ = _(X_ 1 _/n_ 1 _)/(X_ 2 _/n_ 2 _)_ ∼ F _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ . Recall from (10.35) that the c.d.f. of _F_ can be expressed as Pr _(F_ ≤ _x)_ = Pr _(Yx_ ≤ 0 _)_ , where _Yx_ is defined in (10.35). The m.g.f. of _Yx_ is given by the tractable expression 

**==> picture [346 x 32] intentionally omitted <==**

from (2.1), so that the s.p.a. of _Yx_ is readily calculated. As Pr _(F_ ≤ _x)_ = Pr _(Yx_ ≤ 0 _)_ , the saddlepoint equation is K _Y_[′] _x[(s)]_[ =][ 0,][and] 

**==> picture [343 x 32] intentionally omitted <==**

By defining _ℓ_ 1 = _n_ 2 _/n_ 1, _ℓ_ 2 = − _x_ and _ϑi_ = _ϑi(s)_ = _(_ 1 − 2 _sℓi)_[−][1] , the _d_ th-order derivative of the c.g.f. of _Yx_ can be conveniently expressed as 

**==> picture [276 x 31] intentionally omitted <==**

where _k_ 1 = 1 and, for _d_ ≥ 2, _kd_ = 2 _(d_ − 1 _) kd_ −1, i.e., 

**==> picture [124 x 12] intentionally omitted <==**

Note that M _Yx(s)_ is convergent on the neighbourhood of zero given by − _(_ 2 _x)_[−][1] _< s < n_ 1 _/ (_ 2 _n_ 2 _)_ , which does not depend upon the noncentrality parameters. The saddleˆ point _s_ = 0 occurs for that value of _x_ such that K _Y_[′] _x[(]_[0] _[)]_[ =][ 0,][easily][seen][from][(10.40)] to be 

**==> picture [106 x 24] intentionally omitted <==**

For this value of _x_ (and, for numerical reasons, a small neighbourhood around it), the limiting approximation (5.8) could be used, or, more accurately, linear interpolation based on adjacent points _x_ − _ϵ_ and _x_ + _ϵ_ , where _ϵ_ is a small positive value such that the s.p.a. still delivers numerically stable results. 

366 **Noncentral distributions** 

Conveniently, even for the doubly noncentral case, an explicit form of _s_ ˆ is available. Using the notation of Abramowitz and Stegun (1972, p. 17), the solution to K _Y_[′] _x[(s)]_[ =][ 0] can be expressed as the root of the cubic _s_[3] + _a_ 2 _s_[2] + _a_ 1 _s_ + _a_ 0, where 

**==> picture [264 x 70] intentionally omitted <==**

Upon further 

**==> picture [331 x 23] intentionally omitted <==**

> [√] 3 and the two values _s_ 1 _,_ 2 = _r_ ± _m_[1] _[/]_[2] , the three roots to the cubic equation are 

**==> picture [335 x 24] intentionally omitted <==**

It turns out that, for any _x, n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 ∈ R _>_ 0, the three roots are real and ordered according to _z_ 2 _< z_ 3 ≤ _z_ 1. Furthermore, the saddlepoint solution is always 

**==> picture [277 x 25] intentionally omitted <==**

_z_ 3 is the only root in the convergence strip of M _Yx(s)_ , −1 _/ (_ 2 _x) < s < n_ 1 _/ (_ 2 _n_ 2 _)_ , and the only root for which K _Y_[′′] _x[(z][i][) >]_[ 0.][The][proof][of][this][result][is][given][in][Butler][and] Paolella (2002) and is repeated in Section 10.5 below. An alternative expression for the saddlepoint that is useful with software not supporting complex arithmetic is 

**==> picture [276 x 20] intentionally omitted <==**

where 

**==> picture [264 x 26] intentionally omitted <==**

and _m_ and _q_ are always negative. For the singly noncentral case in which _θ_ 2 = 0, this simplifies to 

**==> picture [269 x 24] intentionally omitted <==**

where 

_y_ = _x_[2] _n_[3] 1[+][ 2] _[x]_[2] _[n]_ 1[2] _[θ]_[1][ +][ 2] _[n]_[2] 1 _[xn]_[2][ +][ 4] _[x]_[2] _[n]_[1] _[n]_[2] _[θ]_[1][ +] _[ n]_[1] _[θ]_ 1[2] _[x]_[2][ +][ 2] _[n]_[1] _[θ]_[1] _[xn]_[2][ +] _[ n]_[2] 2 _[n]_[1][ +][ 4] _[xn]_[2] 2 _[θ]_[1] _[.]_ 

**10.2 Singly and doubly noncentral F** 367 

Finally, for the central F case with _θ_ 1 = 0 = _θ_ 2, we obtain 

**==> picture [219 x 24] intentionally omitted <==**

which was also noted by Marsh (1998). 

This is straightforward to implement in Matlab, and is very similar to the program shown below which computes the s.p.a. to the p.d.f. 

## _10.2.4.3 Saddlepoint approximation to the density_ 

The s.p.a. to the density of _F_ ∼ F _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ is not as straightforward as the c.d.f. because the ‘trick’ used via _Yx_ is not available. Using (1.63) and (1.64), it can be shown that 

**==> picture [240 x 27] intentionally omitted <==**

where 

**==> picture [343 x 63] intentionally omitted <==**

function _M_[∗] is _M_ in (10.49), ignoring the term in (10.50), and the density saddlepoint _s_ ˆ is the same as the c.d.f. saddlepoint given above; see Marsh (1998) and Butler and Paolella (2002) for further details. Listing 10.9 implements (10.48), and also the extension to the higher-order s.p.a. based on (5.10). 

It is noteworthy that the approximate density for both the singly and doubly noncentral cases is a closed-form expression which is trivial to evaluate on a computer, in stark comparison to the exact expressions, particularly in the doubly noncentral case. Furthermore, in the central case with _θ_ 1 = _θ_ 2 = 0 and using the saddlepoint in (10.47), (10.48) reduces to 

**==> picture [321 x 29] intentionally omitted <==**

where _B (n_[ˆ] 1 _/_ 2 _, n_ 2 _/_ 2 _)_ is Stirling’s approximation to the beta function. Thus, the normalized density s.p.a. is exact for the central F distribution. From this result, one might expect the s.p.a. to exhibit high accuracy in the noncentral cases as well. This is indeed the case. As an example, let _F_ ∼ F _(_ 1 _,_ 12 _,_ 2316 _)_ , which are the parameters in (10.33). Figure 10.4 shows the normalized density _f_[ˆ] _F_ (with constant of integration 1.00161574, so that normalization is hardly necessary), which is graphically indistinguishable from the exact density _fF_ . Superimposed on the graph is the RPE, which is seen to be between 0.0005 and −0 _._ 003 for _x_ -values for which _fF (x) >_ 10[−][10] . 

368 **Noncentral distributions** 

function f=SPncfpdf(xords,n1,n2,theta1,theta2,acclevel) if nargin<6, acclevel=2; end if nargin<5, theta2=0; end xlen=length(xords); f=zeros(1,xlen); for xloop=1:xlen x=xords(xloop); if x<1e-30, f(xloop)=0; else l1= n2/n1; l2=-x; if (theta2==0) x2=x^2; a=n1; a2=n1^2; a3=a*a2; b=n2; b2=n2^2; t=theta1; t2=t^2; y=x2 * a3 + 2*x2*a2*t + 2*a2*x*b + 4*x2*a*b*t ... + a*t2*x2 + 2*a*t*x*b + b2*a + 4*x*b2*t; num=x*a*(a+2*b+t) - a*b - sqrt(a*y); den=4*b*x*(a+b); s=num/den; roots=s; else x2=x^2; n12=n1^2; n22=n2^2; n13=n1^3; n23=n2^3; t1=theta1; t2=theta2; a=8*(n23*x2+n22*n1*x2); b=4*(-2*n22*n1*x2 + x*n23 + 2*x*n1*n22 ... + x*t2*n22 - n12*n2*x2 - n1*n2*t1*x2); c=2*(n22*n1 + n12*n2*x2) - 4*(x*n12*n2 ... + n1*n2*t1*x + x*t2*n1*n2 + x*n1*n22); d=-n12*n2 + x*n12*n2 + x*t2*n12 - n1*n2*t1; % Abramowitz and Stegun notation a2=b/a; a1=c/a; a0=d/a; q=a1/3 -a2^2/9; r=(a1*a2-3*a0)/6 - a2^3/27; m=q^3 + r^2; if m >= 0, error (’this should not happen!’), end s1=(r+sqrt(m))^(1/3); s2=(r-sqrt(m))^(1/3); sps=s1+s2; sms=s1-s2; z3=-sps/2 - a2/3 - sqrt(-3)*sms/2; roots=z3; end 

**Program Listing 10.9** Computes the s.p.a. of the p.d.f. of the doubly noncentral F distribution. Continued in Listing 10.10 

s=roots; v1 = 1/(1-2*s*l1); v2 = 1/(1-2*s*l2); K=0.5*(n1*log(v1) + n2*log(v2)) + s*(l1*theta1*v1 + l2*theta2*v2); kpp=2*(l1^2*v1^2*(n1+2*theta1*v1) + l2^2*v2^2*(n2+2*theta2*v2) ); M=exp(K) * ( theta2/(1+2*s*x)^2 + n2/(1+2*s*x) ); f(xloop)=M/sqrt(2*pi*kpp); if acclevel==2 K3= 8*(l1^3*v1^3*(n1+3*theta1*v1) + l2^3*v2^3*(n2+3*theta2*v2) ); K4=48*(l1^4*v1^4*(n1+4*theta1*v1) + l2^4*v2^4*(n2+4*theta2*v2) ); kap3= K3/(kpp)^(3/2); kap4=K4/(kpp)^(4/2); O1= 1 + kap4/8 - 5*kap3^2/24; else, O1=1; end f(xloop)=f(xloop)*O1; end end 

**Program Listing 10.10** Continued from Listing 10.9 

**10.3 Noncentral beta** 369 

**==> picture [241 x 166] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 1000 2000 3000 4000 5000 6000 7000 8000 9000 10000<br>4.5 0.5<br>4 0<br>3.5 −0.5<br>3<br>−1<br>2.5<br>−1.5<br>2<br>−2<br>1.5<br>−2.5<br>1<br>0.5 −3<br>0 −3.5<br>0 1000 2000 3000 4000 5000 6000 7000 8000 9000 10000<br>pdf * 10,000<br>Relative Percentage Error * 1000<br>**----- End of picture text -----**<br>


**Figure 10.4** Density function (solid) and 1000 times the RPE of the saddlepoint approximation (dashed) for the singly noncentral F with parameters _n_ 1 = 1, _n_ 2 = 12, _θ_ 1 = 2316, and _f_ = 990 as in (10.33), where RPE = 100 _(_ s.p.a. − exact _) /_ min _(_ exact _,_ 1 − exact _)_ 

## **10.3 Noncentral beta** 

Problem I.7.20 showed that, if _X_ ∼ F _(n_ 1 _, n_ 2 _)_ , then 

**==> picture [147 x 23] intentionally omitted <==**

where _n_ = _n_ 1 _/n_ 2. This relationship can be used as the basis for the of the noncentral beta distribution: if _X_ ∼ F _(_ 2 _n_ 1 _,_ 2 _n_ 2 _, θ_ 1 _, θ_ 2 _)_ , then 

**==> picture [129 x 23] intentionally omitted <==**

is said to follow a _doubly noncentral beta distribution_ , Beta _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ . Going the other way, if _B_ ∼ Beta _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ , then 

**==> picture [227 x 24] intentionally omitted <==**

With 

**==> picture [256 x 25] intentionally omitted <==**

370 **Noncentral distributions** 

it follows from the univariate transformation formula (I.7.65) and the density of the doubly noncentral F distribution (10.23), after simplifying, that 

**==> picture [320 x 99] intentionally omitted <==**

where _ωi,θ_ = e[−] _[θ/]_[2] _(θ/_ 2 _)[i] / i_ ! and _f_ Beta _(b_ ; _p, q)_ denotes the central beta density with parameters _p_ and _q_ . Via relation (10.53), computation of _fB_ can be done via that of _fX_ , using either exact methods or with the s.p.a. Similarly, for the c.d.f., 

**==> picture [336 x 57] intentionally omitted <==**

In particular, if SPncfpdf and SPncf denote the programs which compute the s.p.a. of the doubly noncentral F density and distribution, respectively, then the program in Listing 10.11 will compute the p.d.f. and c.d.f. of the noncentral beta. 

function [pdf,cdf] = ncbeta(bvec,n1,n2,theta1,theta2) n=n1/n2; xvec=( bvec./(1-bvec) ) / n; dxdb = (1-bvec).^(-2) / n; pdf = SPncfpdf(xvec,2*n1,2*n2,theta1,theta2) .* dxdb; if nargout>1 cdf = SPncf(xvec,2*n1,2*n2,theta1,theta2); end 

**Program Listing 10.11** Computes the s.p.a. to the p.d.f. and, optionally, the c.d.f. of the noncentral beta distribution using programs for the s.p.a. of the noncentral F distribution 

## **10.4 Singly and doubly noncentral** _**t**_ 

Similar to the noncentral F, the noncentral _t_ distribution arises in power calculations for statistical hypothesis testing and also in construction of certain confidence intervals. It 

**10.4 Singly and doubly noncentral** _**t**_ 371 

has also found use in a large variety of other contexts; see the examples and references in Johnson, Kotz and Balakrishnan (1994, p. 512). 

## **10.4.1 Derivation** 

Let _X_ ∼ N _(µ,_ 1 _)_ independent of _Y_ ∼ _χ_[2] _(k, θ)_ . The random variable _T_ = _X/_[√] _Y/k_ is said to follow a _doubly noncentral t distribution_ with _k_ degrees of freedom, numerator noncentrality parameter _µ_ and denominator noncentrality parameter _θ_ . We write _T_ ∼ _t_[′′] _(k, µ, θ)_ . If _θ_ = 0, then _T_ is singly noncentral _t_ with noncentrality parameter _µ_ , and we write _T_ ∼ _t_[′] _(k, µ)_ . 

## _10.4.1.1 Singly noncentral t_ 

Consider first the singly noncentral _t_ distribution. From Problem I.7.5, the density of _Z_ =[√] _Y/k_ is given by 

**==> picture [198 x 26] intentionally omitted <==**

From (I.8.41) with _X_ and _Z_ independent, the c.d.f. of _T_ = _X/_[√] _Y/k_ = _X/Z_ is therefore 

_FT (t_ ; _k, µ)_ = Pr _(X_ ≤ _tZ)_ 

**==> picture [269 x 88] intentionally omitted <==**

where 

**==> picture [362 x 26] intentionally omitted <==**

As the standard normal c.d.f. _�(_ · _)_ is a pre-programmed function (in Matlab, S-Plus, R, etc.) which is evaluated quickly and to machine precision, the integral in (10.54) can be computed numerically to a high degree of accuracy. The program in Listing 10.12 can be used to compute (10.54). However, Matlab’s implementation in its function nctcdf appears not to suffer from faulty convergence criteria (as does its p.d.f. implementation; see footnote 11 below) and is both more accurate than our program in Listing 10.12 (because it uses the infinite-sum representation) and faster, and so is preferred. 

372 **Noncentral distributions** 

function cdf = tcdfsing(tvec,k,mu) cdf=zeros(length(tvec),1); for tloop=1:length(tvec) t=tvec(tloop); intsum=0; lo=0; up=1; done=0; while ~done s = quadl(@ff,lo,up,1e-10,0,t,k,mu); intsum=intsum+s; if (s<1e-12) & (ff(up,t,k,mu) <= ff(up,t,k,mu)), done=1; end % this piece of the integrand is extremely small and decreasing lo=up; up=2*up; end cdf(tloop) = intsum * 2^(1-k/2) * k^(k/2) / gamma(k/2); end function s=ff(z,t,k,mu) s=normcdf(t*z,mu,1) .* z.^(k-1) .* exp(-0.5 * k * z.^2); 

**Program Listing 10.12** Computes the singly noncentral _t_ c.d.f. (10.54). The practical upper limit on the integral is a function of the parameters, so a while loop is used to sum over disjoint parts of it (which double in size, starting with _(_ 0 _,_ 1 _)_ ) until convergence (when the integrand is decreasing and close enough to zero). Alternatively, the transformation _t_ = _(_ 1 + _z)_[−][1] could be used to map the integrand to _(_ 0 _,_ 1 _)_ 

Differentiating (10.54) using Leibniz’ rule (see Section I.A.3.4.3) yields an expression for the p.d.f. as 

**==> picture [349 x 98] intentionally omitted <==**

which can also be readily evaluated using numerical integration. Note that, in the central case with _µ_ = 0, this integral expression reduces to precisely that given in (2.17), which can be further simplified. With _µ_ ̸= 0, matters are more complicated. We can, however, write 

**==> picture [348 x 93] intentionally omitted <==**

**10.4 Singly and doubly noncentral** _**t**_ 373 

so that 

**==> picture [341 x 30] intentionally omitted <==**

Standard manipulations (Problem 10.10) show that 

**==> picture [326 x 61] intentionally omitted <==**

This expression immediately yields the central _t_ density when _µ_ = 0. It also lends itself well to numerical computation, given that the gamma function can be quickly and accurately evaluated in numerical software packages.[11] As an illustration, Figure 10.5 shows the singly noncentral _t_ density for _µ_ = 1 and _k_ = 1 _,_ 4 and 40. The _k_ = 1 ( _k_ = ∞) case can be seen as a skewed generalization of the Cauchy (normal) distribution. 

**==> picture [216 x 168] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.4<br>df = 1<br>0.35<br>df = 4<br>df = 40<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−5 0 5 10<br>**----- End of picture text -----**<br>


**Figure 10.5** The singly noncentral _t_ density for _µ_ = 1 and three different values for the degrees of freedom 

The numerical integration associated with evaluation of the c.d.f. expression (10.54) can also be avoided. From (10.58), Pr _(_ 0 ≤ _T_ ≤ _t)_ for _t >_ 0 can be expressed as 

> 11 Expression (10.58) is used, for example, by the program nctpdf in Matlab 6, where summing starts from _i_ = 0 and is terminated when the absolute value of the _i_ th term divided by the current total is ‘small’ relative to machine precision. This can fail, however, when the initial summands (and, hence, the current total) are negative. For example, take _t_ = −3, _k_ = 4 and _µ_ = 1, which results in a negative p.d.f. value. The patch is easy: replace the convergence test if all(abs(newterm(:))./infsum(:) < eps^ (3/4)) with if all(abs(newterm(:)./infsum(:)) < eps^ (3/4)). 

374 **Noncentral distributions** 

**==> picture [320 x 57] intentionally omitted <==**

From this, we obtain (Problem 10.11) 

**==> picture [349 x 68] intentionally omitted <==**

where _B_ is the incomplete beta ratio and _m(t)_ = _t_[2] _/_ � _k_ + _t_[2][�] . Similar to (10.58), this expression lends itself well to numerical computation. 

Recall the construction of the r.v. _T_ ∼ _t_[′] _(k, µ)_ as _T_ = _X/_[√] _Y/k_ , where _X_ ∼ N _(µ,_ 1 _)_ , independent of _Y_ ∼ _χ_[2] _(k,_ 0 _)_ . Then 

**==> picture [257 x 10] intentionally omitted <==**

so that, for _t >_ 0, we can compute the c.d.f. using (10.61) and (10.62), i.e., 

**==> picture [218 x 10] intentionally omitted <==**

For _t <_ 0, start with the relationship between the _t_[′] _(k, µ)_ and F distributions 

Pr _(_ − _s_ ≤ _T_ ≤ _s)_ = Pr _(_ | _T_ | ≤ _s)_ = Pr � _T_[2] ≤ _s_[2][�] = _F_ F � _s_[2] ; 1 _, k, µ_[2] _,_ 0� _, s >_ 0 _,_ 

so that Pr _(_ − _s_ ≤ _T_ ≤ _s)_ can be computed using the methods for the singly noncentral F distribution. Thus, for _t <_ 0, we can evaluate 

**==> picture [116 x 10] intentionally omitted <==**

**==> picture [273 x 10] intentionally omitted <==**

_**Remark**_ **:** An interesting result emerges by using the fact that Pr _(T >_ 0 _)_ = 1 − _�(_ − _µ)_ = _�(µ)_ and taking _t_ →∞ in (10.61), so that _m(t)_ → 1, _B m(t)(_ · _,_ · _)_ → 1, and 

**==> picture [258 x 30] intentionally omitted <==**

as noted by Hawkins (1975). As 

**==> picture [196 x 32] intentionally omitted <==**

**10.4 Singly and doubly noncentral** _**t**_ 375 

separating the even and odd terms in (10.63) and replacing _µ_ with _z_ yields 

**==> picture [309 x 77] intentionally omitted <==**

Similar to (I.7.34), besides being of theoretical interest, (10.64) can also be used to numerically evaluate the normal c.d.f., without requiring a routine for the gamma function, recalling its recursive property and the l.h.s. of (10.2). For example, with _z_ = −1 _._ 64485362695147, the exact value of _�(z)_ is 0 _._ 05 to 14 significant digits. With only 6 terms in the sum, (10.64) yields 0 _._ 0506; with 11 terms, we obtain 0 _._ 05000003; and, to 14 significant digits, 0.05 using 18 terms. The expression is obviously exact for _z_ = 0 and, to obtain a given accuracy level, we expect more terms in the sum to be necessary as | _z_ | increases. ■ 

## _10.4.1.2 Doubly noncentral t_ 

We now turn to the doubly noncentral _t_ distribution, in which case _T_ = _X/_[√] _Y/k_ , where _X_ ∼ N _(µ,_ 1 _)_ , independent of _Y_ ∼ _χ_[2] _(k, θ)_ , so that _T_ ∼ _t_[′′] _(k, µ, θ)_ . Using the representations in (10.5) and (10.3), the density of _W_ = √ _Y_ is 

**==> picture [280 x 78] intentionally omitted <==**

Then, similar calculations to those for deriving (10.58) yield 

**==> picture [336 x 59] intentionally omitted <==**

and, numerically more useful, 

**==> picture [263 x 36] intentionally omitted <==**

376 **Noncentral distributions** 

where 

**==> picture [348 x 116] intentionally omitted <==**

(see Problem 10.12). If _µ_ = 0, then, as 0[0] = 1 by convention, (10.66) reduces to 

For _t <_ 0, the terms (10.67) oscillate. Figure 10.6 shows these terms (as a function of _j_ ) for _t_ = −2, _µ_ = 3, _k_ = 10, and _θ_ = 5, computed using the approximation to 1 _F_ 1 given in Section 5.3 (see Programs 10.13 and 5.6). Notice that the integral representation of the 1 _F_ 1 function is not valid for any _j_ in (10.66), which otherwise could have be used to evaluate it numerically to a high degree of precision. Thus, the approximation is quite convenient in this case. It is used via Program 10.14 to compute the doubly noncentral _t_ densities illustrated in Figure 10.7. 

**==> picture [226 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.05<br>0.04<br>0.03<br>0.02<br>0.01<br>0<br>−0.01<br>−0.02<br>−0.03<br>−0.04<br>−0.05<br>0 5 10 15 20 25 30 35 40<br>**----- End of picture text -----**<br>


**Figure 10.6** Terms in (10.66) for _µ_ = 3, _k_ = 10, and _θ_ = 5, calculated from (10.66) using an approximation to 1 _F_ 1. The dashed curve plots the absolute value of the terms 

While various expressions for the c.d.f. of the doubly noncentral _T_ , denoted _FT (t_ ; _k, µ, θ)_ , are available (see the references in Johnson, Kotz and Balakrishnan, 1994, pp. 536–537), we present the one derived in Kocherlakota and Kocherlakota (1991), which is convenient for numerical computation. They show that 

**==> picture [318 x 32] intentionally omitted <==**

**10.4 Singly and doubly noncentral** _**t**_ 377 

function y=doubnoncentterm(j,t,k,mu,theta) a=t*mu*sqrt(2/k); if a==0 if j==0, term1=0; %%% a^j = 0^0 = 1 and log(1)=0 else, y=0; return, end else term1=j*log(a); end kon = (-(theta+mu^2)/2) - log(pi*k)/2; z=(k+j+1)/2; w=1+t^2/k; term=kon+term1+gammaln(z)-gammaln(j+1)-gammaln(k/2)-z*log(w); f = real(f11(z,k/2,theta/(2*w)) ); y=real(exp(term + log(f))); 

**Program Listing 10.13** Computes terms (10.67) for calculating (10.66), using the approximation to 1 _F_ 1 given in Listing 5.6. Roundoff error sometimes induces tiny imaginary components, so just use the real component 

function f=doubnoncent(tvec,k,mu,theta) f=zeros(length(tvec),1); for loop=1:length(tvec) t=tvec(loop); kum=0; for j=0:300, kum=kum+doubnoncentterm(j,t,mu,k,theta); end f(loop)=kum; end 

**Program Listing 10.14** Uses Program 10.13 to compute (10.66). Values for j have been arbitrarily chosen as 0 to 300, which were adequate for the example shown. A smarter algorithm (such as used in Listings 10.12 and 10.15) will be required to compute the density for any parameter values 

**==> picture [226 x 171] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.45<br>q = 0<br>0.4 q = 2<br>q = 4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−1 0 1 2 3 4 5 6 7 8<br>**----- End of picture text -----**<br>


**Figure 10.7** Doubly noncentral _t_ density for _µ_ = 2, _k_ = 5, and three values of _θ_ 

i.e., an Poisson weighted sum of _singly_ noncentral _t_ c.d.f. values (see Problem 10.13 for derivation). This is implemented in a program given in Listing 10.15. 

378 **Noncentral distributions** 

function cdf = tcdfdoub(tvec,k,mu,theta) if theta==0; cdf=nctcdf(tvec,k,mu); return, end cdf=zeros(length(tvec),1); for tloop=1:length(tvec) t=tvec(tloop); partsum=0; inc=50; % calculate the sum in chunks of inc to lo=0; hi=inc; done=0; % capitalize on Matlab’s vector computing while ~done ivec=lo:hi; lnw = -theta/2 + ivec*log(theta/2) - gammaln(ivec+1); k2i=k+2*ivec; logcdfpart = log(nctcdf(t*sqrt(k2i/k),k2i,mu)); newpartvec = exp(lnw + logcdfpart); newpartsum = sum(newpartvec); partsum = partsum + newpartsum; lo=hi+1; hi=hi+inc; if ( newpartvec(1) >= newpartvec(end) ) & ( newpartsum<1e-12 ) done=1; end end cdf(tloop) = real(partsum); % roundoff error produces imaginary comp end % of the order of 1e-28. Just delete it. 

**Program Listing 10.15** Computes 10.69 using Matlab’s program for computing the singly noncentral _t_ c.d.f., though the simple program in Listing 10.12 could also be used 

## **10.4.2 Saddlepoint approximation** 

The s.p.a. for the singly and doubly noncentral _t_ is a direct extension of Example 5.10, which applied the Daniels and Young (1991) marginal s.p.a. to the central Student’s _t_ . As in Broda and Paolella (2007), let _X_ 1 ∼ N _(µ,_ 1 _)_ , independent of _X_ 2 ∼ _χ_[2] _(k, θ)_ . Let _g_ : R × R _>_ 0 → R × R _>_ 0, _(y_ 1 _, y_ 2 _)_ �→ _(y_ 1 _y_ 2 _, ky_ 2[2] _[)]_[. Then] _[ g]_[is bijective and smooth,] with a smooth inverse. Define **Y** = _(Y_ 1 _, Y_ 2 _)_ = _g_[−][1] _(X_ 1 _, X_ 2 _)_ = � _X_ 1�√ _X_ 2 _/k,_[√] _X_ 2 _/k_ �′, so that **X** = _(X_ 1 _, X_ 2 _)_ = _g(_ **Y** _)_ = _(Y_ 1 _Y_ 2 _, kY_ 2[2] _[)]_[.][Then] _[Y]_[1][∼] _[t]_[′′] _[(k, µ, θ)]_[.] 

The joint cumulant generating function of **X** = _(X_ 1 _, X_ 2 _)_ at **t** = _(t_ 1 _, t_ 2 _)_ is, from independence, 

**==> picture [289 x 24] intentionally omitted <==**

_(_ where _t_ ˆ1 _,_ ˆ _t_ 2 _,_ K _y_ ˆ2 _X)_ ,1and _t_ ˆ2 _<_ K 1 _X/_ 22,are the c.g.f.s of _y_ ˆ2 _>_ 0, solves _X_ the1 andsystem _X_ 2, respectively. The saddlepointof equations _(_ **t**[ˆ] _, y_ ˆ2 _)_ = 

**==> picture [120 x 57] intentionally omitted <==**

**10.4 Singly and doubly noncentral** _**t**_ 379 

Straightforward calculation reveals that 

**==> picture [249 x 25] intentionally omitted <==**

ˆ and _y_ 2 solves the cubic _s(y_ 2 _)_ := _a_ 3 _y_ 2[3][+] _[ a]_[2] _[y]_ 2[2][+] _[ a]_[1] _[y]_[2][ +] _[ a]_[0][=][ 0,][where] 

**==> picture [330 x 13] intentionally omitted <==**

and _a_ 0 = _y_ 1 _kµ_ . Upon 

**==> picture [217 x 24] intentionally omitted <==**

**==> picture [280 x 23] intentionally omitted <==**

the roots of the cubic are given by 

**==> picture [315 x 25] intentionally omitted <==**

The saddlepoint solution is always _z_ 1, as proved in Broda and Paolella (2007). With 

**==> picture [187 x 12] intentionally omitted <==**

**==> picture [301 x 15] intentionally omitted <==**

**==> picture [196 x 13] intentionally omitted <==**

and after some simplification, the quantities entering approximations (5.23) and (5.24) take the simple form 

**==> picture [296 x 21] intentionally omitted <==**

**==> picture [236 x 20] intentionally omitted <==**

**==> picture [252 x 12] intentionally omitted <==**

**==> picture [273 x 20] intentionally omitted <==**

With these quantities, (5.23) and (5.24) can be computed. The program in Listing 10.16 implements the approximation. 

380 **Noncentral distributions** 

function [pdf,cdf] = nctspa(x,k,mu,theta,renorm,rec); % pass renorm=1 to renormalize the SPA to the pdf. % There is a last argument called rec. DO NOT PASS it! if nargin<3, mu=0; end; if nargin<4, theta=0; end; if nargin<5, renorm=0; end; if nargin<6, rec=0; end n=k; a=x; alpha=mu/sqrt((1+theta/n)); normconst=1; if renorm==1 & rec==0 term1 = quadl(@nctspa,alpha-1e+10,alpha,[],[],n,mu,theta); term2 = quadl(@nctspa,alpha,alpha+1e+10,[],[],n,mu,theta); normconst=1/(term1+term2); end cdf=zeros(size(a));pdf=cdf; c3=n^2+2*n.*a.^2+a.^4;c2=(-2*mu*(a.^3+n.*a))./c3; c1=(-n^2-n*a.^2-n*theta+a.^2*mu^2)./c3;c0=(n*a*mu)./c3; q=c1/3-(c2.^2)/9;r=1/6*(c1.*c2-3.*c0)-1/27.*c2.^3; b0=sqrt(-4*q).*cos(acos(r./sqrt(-q.^3))/3)-c2/3; t1=-mu+a.*b0;t2=-a.*t1./b0/n/2;nu=1./(1-2*t2); w=sqrt(-mu*t1-n*log(nu)-2*theta*nu.*t2).*sign(a-alpha); u=sqrt((a.^2+2*n.*t2).*(2*n*nu.^2+4*theta*nu.^3) ... +4*n^2*b0.^2)./(2*n*b0.^2); pdf=normconst*normpdf(w)./u; if nargout==2 nz=(abs(t1.*b0)>=1e-10);iz=(abs(t1.*b0)<=1e-10); if any(nz) d(nz)=1./(t1(nz).*b0(nz)); cdf(nz)=normcdf(w(nz))+normpdf(w(nz)).*(1./w(nz)-d(nz)./u(nz)); end if any(iz) n=sum(iz==1); [garb cdfiz]=nctspa([a(iz)-1e-4 a(iz)+1e-4],n,mu,theta,0,rec+1); if rec>5 cdf(iz)=0.5; warning(’Too many recursions’); else cdf(iz)=.5*(cdfiz(1:n)+cdfiz(n+1:end)); end end end 

**Program Listing 10.16** Computes the s.p.a. to the doubly noncentral _t_ at value _x_ 

_**Remark**_ **:** In the singly noncentral case with _θ_ = 0, _u_ and _w_ reduce to 

**==> picture [344 x 19] intentionally omitted <==**

where _d_ , _t_ ˆ1 and _t_ ˆ2 are as before, and 

**==> picture [146 x 34] intentionally omitted <==**

as given in DiCiccio and Martin (1991, p. 897). 

**==> picture [9 x 8] intentionally omitted <==**

**10.4 Singly and doubly noncentral** _**t**_ 381 

## **10.4.3 Moments** 

First consider the singly noncentral case. Let _Z_ = _X_ − _µ_ ∼ N _(_ 0 _,_ 1 _)_ , independent of _Y_ ∼ _χk_[2][. Then, for integer] _[ s]_[,][recalling (I.7.38) and that][E] � _Z[i]_[�] = 0 for _i_ = 1 _,_ 3 _,_ 5 _, . . . ,_ 

**==> picture [304 x 72] intentionally omitted <==**

where the last equality follows from (10.2). Thus, using (I.7.42), the raw moments of the singly noncentral _t_ r.v. _T_ = _X/_[√] _Y/k_ are, for _k > s_ and _s_ ∈ N, 

**==> picture [329 x 32] intentionally omitted <==**

In particular, with _T_ ∼ _t_[′] _(k, µ)_ , for _k >_ 1 and _k >_ 2 respectively, 

**==> picture [334 x 65] intentionally omitted <==**

Now consider the doubly noncentral case, for which _T_ = _X/_[√] _Y/k_ with _Z_ = _X_ − _µ_ ∼ N _(_ 0 _,_ 1 _)_ , independent of _Y_ ∼ _χ_[2] _(k, θ)_ . Then E [ _T[s]_ ] = _k[s/]_[2] E[�] _Y_[−] _[s/]_[2][�] E [ _X[s]_ ], and the moments of _Y_ are given in (10.9); in particular, 

**==> picture [297 x 56] intentionally omitted <==**

where the second equality follows from using the Kummer transformation (5.29), i.e., 1 _F_ 1 _(a, b, x)_ = e _[x]_ 1 _F_ 1 _(b_ − _a, b,_ − _x)_ . Thus, for _k > s_ and _s_ ∈ N, 

**==> picture [321 x 32] intentionally omitted <==**

as was derived in Krishnan (1967). For _s_ = 1, 

**==> picture [278 x 27] intentionally omitted <==**

382 **Noncentral distributions** 

while for _s_ = 2,[12] 

**==> picture [226 x 23] intentionally omitted <==**

The absolute moments are also straightforward to derive. First, let _Z_ ∼ N _(µ,_ 1 _)_ so that, from (10.9) with _n_ = 1 and _s_ = _m/_ 2, and applying the Kummer transformation, 

**==> picture [227 x 57] intentionally omitted <==**

Using this in conjunction with (10.73) yields, after a bit of simplifying, that 

**==> picture [361 x 46] intentionally omitted <==**

for 0 _< m < k_ . 

## **10.5 Saddlepoint uniqueness for the doubly noncentral F** 

For computing the s.p.a. to the doubly noncentral F distribution, the saddlepoint equation is a cubic polynomial with roots _z_ 1, _z_ 2, and _z_ 3, given in (10.43), but the correct root for use in the approximation is always _z_ 3, in (10.44). This was proved in Butler and Paolella (2002) and is reproduced here. The method of proof is of value, because it is applicable to similar situations, such as the s.p.a. to the normal–Laplace sum considered in Section 5.1.3 and the doubly noncentral _t_ distribution in Section 10.4.2. 

Recall that _F_ ∼ F _(n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 _)_ , for _n_ 1 _, n_ 2 _, θ_ 1 _, θ_ 2 ∈ R _>_ 0, and _x >_ 0 denotes the value at which the c.d.f. of _F_ is to be evaluated (the case _x_ = 0 is excluded because it is not in the interior of the support of _F_ ). Also, recall from (10.35) that the c.d.f. of _F_ can be expressed as Pr _(F_ ≤ _x)_ = Pr _(Yx_ ≤ 0 _)_ , where _Yx_ is defined in (10.35). 

The proof hinges on the important general fact mentioned in Section 5.1.1 that the unique root of the saddlepoint equation exists in _Ux_ := { _s_ : − _(_ 2 _x)_[−][1] _< s < n_ 1 _/ (_ 2 _n_ 2 _)_ }, the open convergence strip of the m.g.f. of _Yx_ , so that, in this setting, one may take any real _zi_ that is in _Ux_ . Proving that _z_ 3 is always the correct root (i.e., the unique saddlepoint solution) is done in three steps. First, we show that all three roots are real. The second step demonstrates that, if the roots are ordered along the real line, then K _Y_[′′] _x[(s)]_[is][positive][for][the][middle][root][and][negative][at][the][other][two:] 

> 12 These expressions, along with those for _s_ = 3 and _s_ = 4, are also given in Krishnan (1967). Kocherlakota and Kocherlakota (1991) and Johnson, Kotz and Balakrishnan (1995, p. 534) give them too, but, in both of these sources, the expressions for E _T_[2] are not correct. 

**10.5 Saddlepoint uniqueness for the doubly noncentral F** 383 

recall from Section 5.1.1 that, if _s_ ∈ _Ux_ , then K _Y_[′′] _x[(s)]_[is][a][variance][of][the][tilted][ran-] dom variable _Ts_ in (5.1), so it must be nonnegative, but this is not true for K _Y_[′′] _x_ when viewed as a function with domain R instead of _Ux_ , and evaluated at values of _s_ ∈ _/ Ux_ . The third and last step shows that _z_ 2 _< z_ 3 ≤ _z_ 1. Combining these results demonstrates that _z_ 1 and _z_ 2 cannot be the saddlepoints, i.e., _z_ 3 is always the correct root. 

**Step 1** . Showing that all three roots in (10.43) are real is equivalent to showing that _m_ in (10.42) is negative (Abramowitz and Stegun, 1972, p. 17). Using Maple, _m_ can be factored as 

**==> picture [210 x 26] intentionally omitted <==**

where _Q_ consists of the sum of 47 terms in _n_ 1, _n_ 2, _θ_ 1, _θ_ 2 and _x_ , all of which are positive, except for one, given by −8 _θ_ 2[2] _[n]_[2] _[x]_[2] _[θ]_ 1[2] _[n]_[1][.][By][combining][this][term][with][two] other (positive) terms 4 _n_[2] 2 _[θ]_ 2[3] _[θ]_[1] _[x]_[and][4] _[θ]_[2] _[n]_[2] 1 _[θ]_ 1[3] _[x]_[3][in] _[Q]_[(found][by][trial][and][error),][we] have 

**==> picture [303 x 13] intentionally omitted <==**

showing that _Q >_ 0, so that _m <_ 0, and all three roots are real. **Step 2** . Define 

**==> picture [169 x 27] intentionally omitted <==**

and note that a root of K _Y_[′] _x_[is][also][a][root][for] _[L]_[.][Differentiating][gives] 

**==> picture [345 x 31] intentionally omitted <==**

and, when evaluated at roots _zi_ , _i_ = 1 _,_ 2 _,_ 3, 

**==> picture [189 x 28] intentionally omitted <==**

so that 

**==> picture [243 x 13] intentionally omitted <==**

Now _L (s)_ is a cubic polynomial whose leading term is −8 _n_[2] 2 _[x]_[2] _[ (n]_[1][ +] _[ n]_[2] _[) n]_ 1[−][2] _[s]_[3] with a negative coefficient; thus _L_[′] _(s) >_ 0 when _s_ is the middle root and negative at the first and third ordered roots. From (10.74), the same holds for K _Y_[′′] _x[(s)]_[ so the middle] root must be the saddlepoint. 

384 **Noncentral distributions** 

**Step 3** . To prove that _z_ 2 _< z_ 3 ≤ _z_ 1, first note that _r_ in (10.42) is real and that _m <_ 0, implying that _q <_ 0. Then 

**==> picture [347 x 263] intentionally omitted <==**

where _λ_ = arg (>) _r_ +[√] _m_ ∈ _(_ 0 _, π)_ and, more specifically, if _r <_ 0, then _λ_ ∈ _(π/_ 2 _, π)_ . Then 

and, thus, 

is real and positive, as 0 ≤ _λ/_ 3 _< π/_ 3 = 60[◦] . Similarly, 

so that 

From (10.76) it follows directly that _z_ 2 _< z_ 3. Now, comparing _z_ 1 and _z_ 3, 

? ? or √3[√] − _q_ sin _(λ/_ 3 _)_ ≤ 3√− _q_ cos _(λ/_ 3 _)_ or tan _(λ/_ 3 _)_ ≤ √3. But tan _(λ/_ 3 _)_ ≤ tan _(π/_ 3 _)_ = √3, so that _z_ 3 ≤ _z_ 1 and _z_ 2 _< z_ 3 ≤ _z_ 1. ■ 

## **10.6 Problems** ha 

Every day[13] you may make progress. Every step may be fruitful. Yet there will stretch out before you an ever-lengthening, ever-ascending, ever-improving path. You know you will never get to the end of the journey. But this, so far from discouraging, only adds to the joy and glory of the climb. 

(Sir Winston Churchill) 

Personally I’m always ready to learn, although I do not always like being taught. (Sir Winston Churchill) A pessimist sees the difficulty in every opportunity; an optimist sees the opportunity in every difficulty. (Sir Winston Churchill) 

> 13 Reproduced with permission from (From “Painting as a Pastime” by Winston Churchill. Reproduced with permission of Curtis Brown Ltd, London on behalf of The Estate of Winston Churchill Copyright Winston S. Churchill) 

**10.6 Problems** 385 

- **10.1.** ⋆ Relate the incomplete gamma function to the ‘Imhof method’ developed in Section 10.1.5. 

- **10.2.** ⋆ Use the fact that the multivariate normal density function integrates to one to derive M _S(s)_ , the moment generating function of _S_ =[�] _[n] i_ =1 _[λ][i][Q][i]_[,][where] _[λ][i]_ are known, nonzero weights and _Qi_ i _._ ∼i _._ d _. χ_[2] _(_ 1 _)_ , i.e., i.i.d. central _χ_[2] r.v.s, each with one degree of freedom. 

- **10.3.** ⋆ Generalizing the previous question, let **X** ∼ N _n_ � **0** _, σ_[2] **I** � and **A** be a real, symmetric _n_ × _n_ matrix. Show that the m.g.f. of _S_ = **X**[′] **AX** _/σ_[2] is 

**==> picture [228 x 30] intentionally omitted <==**

where { _λi_ } are the eigenvalues of **A** and | _s_ | is sufficiently small. 

- **10.4.** ⋆⋆ It is easy to _confirm_ that the matrix **B** 3 in (10.1) is orthogonal with first row _**µ**_[′] _θ_[−][1] _[/]_[2] , but it is not as simple to _derive_ such a matrix. Using, say, Maple, derive a matrix **B** 3 such as the one in (10.1). 

- **10.5.** ⋆ Confirm that setting _s_ = 1 in (10.9) simplifies to E [ _X_ ] = _n_ + _θ_ . 

- ind 

- **10.6.** ⋆ Compute the m.g.f. of _X_ =[�] _[n] i_ =1 _[X] i_[2][,] _[X][i]_ ∼ N _(µi,_ 1 _)_ , _n_ = 1 _, . . . , n_ , in two ways: first, by simplifying M _X(t)_ = E �e _[t][(]_ **[X]**[′] **[X]** _[)]_ �, where **X** = _(X_ 1 _, . . . Xn)_[′] ; and second, by simplifying M _Y(t)_ = E �e _[tY]_[�] , where r.v. _Y_ has p.d.f. (10.3). 

Hint: For the former, use the following general result. Let _A(_ **x** _)_ = **x**[′] **Ax** + **x**[′] **a** + _a_ and _B(_ **x** _)_ = **x**[′] **Bx** + **x**[′] **b** + _b_ be functions of **x** , where _a, b_ ∈ R, **x** _,_ **a** , and **b** are _n_ × 1 real vectors, and **A** and **B** are symmetric _n_ × _n_ matrices with **B** positive definite. Then 

**==> picture [339 x 67] intentionally omitted <==**

For proof of (10.78), see Graybill (1976, p. 48). 

**==> picture [357 x 28] intentionally omitted <==**

**==> picture [218 x 27] intentionally omitted <==**

386 **Noncentral distributions** 

**10.8.** ⋆ Derive (10.23) and (10.25). 

- **10.9.** Prove that expression (10.54) for _FT (t)_ can also be written as 

**==> picture [232 x 27] intentionally omitted <==**

where _�(q)_ is the standard normal c.d.f. 

- **10.10.** Derive (10.58) from (10.57). 

- **10.11.** ⋆⋆ Derive (10.60) from (10.59) and (10.61) from (10.60). 

- **10.12.** ⋆⋆ Derive (10.65) and (10.66). 

**10.13.** ⋆ Derive (10.69). 

- **10.14.** ⋆⋆ Recall from (1.100) and (1.101) that, for continuous r.v. _X_ with c.g.f. K _X(s)_ converging on _(c_ 1 _, c_ 2 _)_ , 

**==> picture [245 x 26] intentionally omitted <==**

and 

**==> picture [247 x 26] intentionally omitted <==**

with _c_ 1 _<_ 0 _< c_ 2. (Contributed by Simon Broda) 

- **(a)** Denote the integrand in the above equations by 

**==> picture [251 x 11] intentionally omitted <==**

Show that, with _s_ = _a_ + _ib_ and _s_ = _a_ − _ib_ , 

**==> picture [99 x 10] intentionally omitted <==**

so that the integrals can be written 

**==> picture [284 x 89] intentionally omitted <==**

**10.6 Problems** 387 

where _s_ = _c_ + _it_ , and _H(_ · _)_ is the Heaviside step function, i.e., 

**==> picture [93 x 44] intentionally omitted <==**

Hint: First show that, if the m.g.f. of _X_ exists, then 

**==> picture [195 x 10] intentionally omitted <==**

- **(b)** Using (10.80), compute the c.d.f. of _Q_ =[�] _[N] j_ =1 _[λ][j][χ] j_[2] _[(ν][j][, θ][j][)]_[, i.e., a weight-] ed sum of noncentral chi-square r.v.s with degrees of freedom _νj_ and noncentrality parameter _θj_ . Recall from (10.19) and (10.20) that the m.g.f. of _Q_ is 

**==> picture [267 x 31] intentionally omitted <==**

Choose _c_ = 0 _._ 25, and plot the integrand for the c.d.f. of _X_ = _X_ 1 − _X_ 2, where _X_ 1 _, X_ 2 are central chi-square with one degree of freedom, at _x_ = 4, over the range [0 _,_ 5]. 

- **(c)** In (1.100) and (1.101), integration is carried out along the so-called _Bromwich contour (c_ − _i_ ∞; _c_ + _i_ ∞ _)_ . Helstrom (1996) suggests deforming the contour in such a fashion that it closely resembles the path of steepest descent of the integrand. This path crosses the real axis at a point _s_ 0 in the convergence strip _(c_ 1 _, c_ 2 _)_ of K, called a saddlepoint, where the integrand attains its minimum on the real axis; it is given by 

**==> picture [185 x 27] intentionally omitted <==**

where _I(s)_ is as in (10.79). There are two saddlepoints, one to the left and one to the right of the origin, each between the origin and the nearest singularity of the m.g.f. If all the singularities are positive (negative), it is therefore advantageous to use the positive (negative) saddlepoint, in order to have a bracketing interval for the required root search. If there are singularities on either side of the origin, Helstrom suggests using _s_ 0 _>_ 0 if _x >_ E[ _X_ ], and _s_ 0 _<_ 0 otherwise. 

For a particular quadratic form (the least squares estimator in an AR(1) model), Helstrom finds that the path of steepest descent has roughly the form of the parabola given by 

**==> picture [294 x 26] intentionally omitted <==**

388 **Noncentral distributions** 

superscripts in parentheses denoting derivatives. Using (10.81), the integral in (10.80) becomes 

**==> picture [303 x 25] intentionally omitted <==**

(10.84) Make a program that evaluates the c.d.f. of _Q_ from part ( **b** ) using the above method. Plot the integrand for _x_ = 4, and compare. 

## _**A**_ 

## **Notation and distribution tables** 

**Table A.1** Abbreviations 

||Description|||
|---|---|---|---|
|c.d.f.|cumulative distribution function|||
|c.f.|characteristic function|||
|c.g.f.|cumulant generating function|||
|CLT|central limit theorem|||
|i.i.d.|independently and identically distributed|||
|l.h.s. (r.h.s.)|left- (right-)hand side|||
|m.g.f.|moment generating function|||
|p.d.f. (p.m.f.)|probability density (mass) function|||
|p.g.f.|probability generating function|||
|RPE|relative percentage error|||
|r.v.|random variable|||
|SLLN|strong law of large numbers|||
|s.p.a.|saddlepoint approximation|||
|WLLN|weak law of large numbers|||
|∃|there exists|||
|∀|for each|||
|iff, ⇔|if and only if|||
|:=|_a_ :=_b_ or _b_=:_a_ defines _a_ to be|_b_|(e.g., 0! :=1)|
|C_,_N_,_Q_,_R_,_R_>_0_,_Z|sets of numbers (see Section I.A.1)|||
||−1_,_||if _x <_0_,_|
|sgn_(x)_|signum function; sgn_(x)_=|0_,_<br>1_,_|if _x_ =0_,_<br>if _x >_0_._|



_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

390 **Notation and distribution tables** 

||Alternative formula|_�(n_+1_)_|�∞<br>0 _ta_−1e−_t_d_t_|1_F_1_(a, a_+1; −_x)_|�∞<br>0<br>�e−_t_<br>_t_<br>−<br>e−_zt_<br>1−e−_t_<br>�<br>d_t_|_�(p) �(q) / �(p_+_q)_;|and for _p, q_ ∈N,|_B (p, q)_= _(p_−1_)_!_(q_−1_)_!<br>_(q_+_p_−1_)_!|[_B (a, b_−_a)_]−1×<br>�1<br>0 _ya_−1_(_1−_y)b_−_a_−1e_zy_d_y_|for _a >_0_,_<br>_b_−_a >_0|[_B (a, c_−_a)_]−1��1<br>0 _ya_−1×<br>_(_1−_y)c_−_a_−1_(_1−_zy)_−_b_ d_y_�|[_B (a, c_−_a)_]−1��1<br>0 _ya_−1×<br>_(_1−_y)c_−_a_−1_(_1−_zy)_−_b_ d_y_�|for _a >_0_, c_−_a >_0_, z <_1|cos_t_<br>_t_2+_z_2�_v_+1_/_2 d_t_||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||||||||||||||�||
||Defnition|_n(n_−1_)(n_−2_)_· · ·1|lim<br>_k_→∞_k_!_kx_−1_/x_[_k_]|�_x_<br>0 _ta_−1e−_t_d_t_|d<br>d_s_ ln_�(s)_= _�_′_(s)_<br>_�(s)_|�1<br>0 _tp_−1_(_1−_t)q_−1 d_t_|||∞<br>�<br>_n_=0<br>_a_[_n_]<br>_b_[_n_]<br>_zn_<br>_n_!||∞<br>�<br>_a_[_n_]_b_[_n_]<br>_c_[_n_]<br>_zn_<br>_n_!|_n_=0||_�(v_+1_/_2_) (_2_z)v_<br>√<br>_π_<br>�∞<br>0|(see Section 9.2)|
||Notation|_n_!|_�(a)_|_�x (a)_|_ψ(s)_|_B (p, q)_|||1_F_1_(a, b_;_z)_||2_F_1_(a, b_;_c_;_z)_|||_Kv (z)_||
|**Table A.2**<br>Special functions|Name|factorial|gamma function|incomplete gamma function|digamma function|beta function|||confuent hypergeometric<br>function||hypergeometric function|||modifed Bessel function of<br>the third kind||



**Notation and distribution tables** 391 

|Notation<br>Examples|calligraphic capital letters and Roman<br>_It_−1 ⊂_It_<br>_A_⊂R2|capital letters||_B_<br>{R_, B,_Pr_(_·_)_}|capital Roman letters<br>_A_∈_A_,<br>_A_1 ⊃_A_2 ⊃_A_3· · ·|_Ac_<br>��_n_<br>_i_=1_Ai_<br>�_c_ =�_n_<br>_i_=1_Ac_<br>_i_|capital Roman letters<br>_A_, _G_, _O_, _N_, _Y_|_SX_ or, in context, just _S_<br>�<br>_SX_∪R_>_0_x_2d_FX(x)_|_X_ ⊥_Y_<br>_X_ ∼N_(_0_,_1_)_⊥_Y_ ∼_χ_2<br>_k_|lower-case Roman letter<br>{_X < a_} ∪{_X > b_}<br>Pr_(X > x)_|(usually matching)|�∞<br>−∞_g (x)_d_FX (x)_=<br><br><br><br>�<br>_S g (x) fX (x)_d_x,_<br>_X_ continuous_,_<br>�<br>_i_∈_S_<br>_g (xi) fX (xi) ,_<br>_X_ discrete,|_f (x)_=_O(g(x))_⇔∃_C >_0 s.t. |_f (x)_≤_Cg(x)_|<br>as _x_ →∞_,_<br>_f (x)_=_o(g(x))_⇔_f (x)/g(x)_→0<br>as _x_ →∞_._|_f (x_;_θ)_∝_g(x_;_θ)_⇔_f (x_;_θ)_=_Cg(x_;_θ)_,<br>_f_N_(z_;0_,_1_)_∝exp<br>�<br>−1<br>2_z_2�|where _C_ is a constant|bold lower (upper) case letters<br>**x**′**_�_x**_>_0|**A**′<br>**A**=<br>�_a b_<br>_c d_<br>�<br>_,_**A**′ =<br>�_a c_<br>_b d_<br>�|det_(_**A**_)_, det**A**<br>or<br>|**A**|<br>��_a b_<br>_c d_<br>��=_ad_−_bc_|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|Description|sets (measurable events, r.v. support,|information sets, m.g.f. convergence|strip, etc.)|Borel _σ_-feld|events|event complement|random variables (r.v.s)|support of r.v. _X_|independence of two r.v.s|value or set of values assumed by a r.v.||‘unifed’ sum or integral<br>(Riemann–Stieltjes)|Landau’s order symbol<br>(‘big oh’, ‘little oh’)|proportional to||vectors (matrices)|matrix transpose|determinant of square **A**|



392 **Notation and distribution tables** 

**Table A.4** General notation II 

|Description||Notation|Notation|Notation||Example or defnition|Example or defnition|Example or defnition|
|---|---|---|---|---|---|---|---|---|
|real and imaginary part|Re_(Z)_, Im_(Z)_|||||Im_(x_+_iy)_=_y_|||
|eigenvalues of square **A**|{_λi_} =Eig_(_**A**_)_|||||det_(_**A**_)_= �<br>_i_ Eig_(_**A**_)_|||
|diagonal of square **A**|diag_(_**A**_)_|||||diag<br>�_a b_<br>_c d_<br>�<br>=[_a, d_]′|||
|trace of square **A**|tr_(_**A**_)_=||�diag_(_**A**_)_|||tr_(_**A**_)_= �<br>_i_ Eig_(_**A**_)_|||
|rank of _n_×_m_ matrix **A**|0≤rank_(_**A**_)_|||||rank_(_**A**_)_=rank_(_**AA**′_)_|||
||≤min_(n, m)_|||||=rank_(_**A**′**A**_)_|||
|approximate distribution|app<br>∼D_(θ)_|||||_χ_2<br>_n_<br>app<br>∼N_(n,_2_n)_|||
|of a random variable|||||||||
|_k_-norm of r.v. _X_|∥_X_∥_k_ =<br>�||E[|_X_|_k_]||�1_/k_,|∥_X_∥_r_ ≤∥_X_∥_s,_|||
|||_k_ ≥1||||1≤_r_ ≤_s_|||
|limit superior for sets|_A_∗=lim||sup<br>_Ai_|||_An_ →_A_|||
|||_i_→∞|||||||
|||∞|∞||||||
|||=<br>�|�|_An_||iff<br>_A_=_A_∗=|_A_∗||
|||_k_=1|_n_=_k_||||||
|||||||∞<br>∞|||
|limit inferior for sets|_A_∗=lim inf<br>_i_→∞_Ai_|||||_(A_∗_)c_ =<br>�<br>_k_=1<br>�<br>_n_=_k_|_Ac_<br>_n_||
|||∞|∞||||||
|||=<br>�|�|_An_|||||
|||_k_=1|_n_=_k_||||||
|convergence in|_Xn_|_p_→_X_||||for _An_ = |_Xn_−_X_|||_> ϵ_,|
|probability||||||lim<br>_n_→∞Pr_(An)_=|0||
|almost sure convergence|_Xn_|_a.s._<br>→_X_||||for _An_ = |_Xn_−_X_|||_> ϵ_,|
|||||||lim<br>_m_→∞Pr<br>��∞<br>_n_=_m _|_An_<br>�|=0|
|convergence in _r_-mean|_Xn_|_Lr_→_X_||||lim_n_→∞E�|_Xn_|−_X_|_r_�=0||
|convergence in|_Xn_|_d_→_X_||||lim_n_→∞_FXn(x)_|=_FX(x)_||
|distribution|||||||||
|||||||∀_x_ ∈_C(FX)_|||



**Notation and distribution tables** 393 

|Description<br>Notation, defnition<br>Examples|probability generating function, for lattice r.v.s<br>P_X(t)_=E[_tX_]<br>_µ_′<br>[_g_]_(X)_=P_(g)_<br>_X (_1_)_|moment generating function<br>M_X(t)_=E[exp{_Xt_}]<br>E[_Xr_]=M_(r)_<br>_X (_0_)_|cumulant generating function<br>K_X(t)_=logM_X(t)_<br>_κ_1 =_µ,_<br>_κ_2 =_µ_2,|=:�∞<br>_r_=0_κrtr/r_!<br>_κ_3 =_µ_3_, κ_4 =_µ_4−3_µ_2<br>2|characteristic function<br>_ϕX (t)_=E<br>�<br>exp{_itX_}<br>�<br>_ϕX (t)_=M_X(it)_|p.m.f. inversion<br>_fX(xj)_=lim_T_→∞<br>1<br>2_T_<br>�_T_<br>−_T_ e−_itxj ϕX(t)_d_t_|_fX(xj)_=<br>1<br>2_π_<br>�_π_<br>−_π_e−_itxj ϕX(t)_d_t_ = 1<br>_π_<br>�_π_<br>0 Re<br>�<br>e−_itxj ϕX(t)_<br>�<br>d_t_|p.d.f. inversion<br>_fX(x)_=<br>1<br>2_πi_<br>�_i_∞<br>−_i_∞exp{K_X(s)_−_sx_}d_s_|_fX(x)_=<br>1<br>2_π_<br>�∞<br>−∞e−_itxϕX(t)_d_t_ = 1<br>_π_<br>�∞<br>0 Re<br>�<br>e−_itxϕX(t)_<br>�<br>d_t_|continuous c.d.f. inversion<br>_FX(x)_=<br>1<br>2_πi_<br>�_c_+_i_∞<br>_c_−_i_∞exp<br>�<br>K_X(t)_−_tx_<br>�d_t_<br>_t_|_FX(x)_= 1<br>2 −1<br>_π_<br>�∞<br>0<br>Im<br>�<br>e−_itxϕX(t)_<br>�<br>_t_<br>d_t_|
|---|---|---|---|---|---|---|---|---|---|---|---|



394 **Notation and distribution tables** 

**Table A.6** Conventions for distribution names 

|Description|Examples|
|---|---|
|A ‘simple’ or fundamental|Cau, Exp, Gam, Gum, Lap, Log, N|
|distribution name starts with a||
|capital letter||
|Preface the name with capital G to|GBeta, GGam, GHyp|
|denote a generalization||
|Alternatively, use G_n_ if the|G3B, with 3 parameters, not including|
|generalization has _n_ parameters|location and scale|
|Begin the name with capital I to|IGam (inverse gamma), IG (inverse|
|indicate an inverse relation to|Gaussian)|
|another distribution||
|Add A for ‘asymmetric’|GAt (generalized asymmetric _t_), ADWeib|
||(asymmetric double Weibull)|
|Add D for ‘discrete’ or ‘double’|DUnif (discrete uniform), DWeib (double|
||Weibull)|
|Add H for ‘hyper’|HGeo (hypergeometric), IHGeo (inverse|
||hypergeometric)|
|Add L for ‘log’|LN (log normal)|
|Add N for ‘negative’|NBin (negative binomial)|
|Add N or Norm for ‘normal’|NormLap (normal–Laplace), NIG (normal|
||inverse Gaussian)|
|Some distributions have classical|_χ_2, _t_, F, GED, SN (skew normal), VG|
|names which do not ft in this|(variance–gamma)|
|scheme||



**Table A.7** Some distributional subsets _[a]_ 

|Beta|⊆|G3B|Exp|⊆|Gam|Log|⊂|GLog|
|---|---|---|---|---|---|---|---|---|
|Beta|⊆|G4B|Exp|⊆|Weib|N|⊆|SN|
|Ber|⊆|Bin|F|⊆|G3F|N|⊆|GED|
|Ber|⊆|HGeo|Gam|⊆|GGam|N|⊂|Hyp|
|Geo|⊆|NBin|GED|⊆|FS–GED|N|⊆|S_α_S|
|Geo|⊆|Consec|Lap|⊆|GED|N|⊂|_t_|
|Cau|⊆|S_α_S|Lap|⊆|Hyp|Par II|⊆|GPar II|
|Cau|⊆|_t_|Lap|⊆|DWeib|S_α_S|⊆|_Sα,β_|
|_χ_2|⊆|Gam|Levy|⊂|IG|Unif|⊆|Beta|
|DWeib|⊆|ADWeib|Levy|⊆|_Sα,β_|Weib|⊆|GGam|



> _a_ Use of ⊂ instead of ⊆ means that the special case is attained only asymptotically. See Table A.8 for further subsets involving the Student’s _t_ distribution and Chapter 9 for tables and diagrams giving the subsets of the GIG and GHyp distributions. 

**Notation and distribution tables** 395 

**Table A.8** Student’s _t_ generalizations _[a]_ 

McDonald and Newey 

**==> picture [260 x 58] intentionally omitted <==**

**==> picture [333 x 47] intentionally omitted <==**

Fern´andez and Steel extension 

FSt ⊇ _t_ (Asymmetric) 

**==> picture [254 x 30] intentionally omitted <==**

Generalized asymmetric _t_ GAT ⊇{FSt _,_ GT _,_ GED} (Asymmetric) 

**==> picture [255 x 76] intentionally omitted <==**

Jones and Faddy 

**==> picture [304 x 55] intentionally omitted <==**

Hyperbolic asymmetric _t_ 

HA _t_ ⊃ _t_ (Asymmetric) 

**==> picture [266 x 39] intentionally omitted <==**

Singly noncentral _t_ 

_t_[′] _(k, µ)_ ⊇ _t_ (Asymmetric) 

See Table A.10 

**==> picture [333 x 26] intentionally omitted <==**

> _a_ See Chapter 7 (and its Problems and Solutions) for details on the first five entries. The hyperbolic asymmetric _t_ is discussed in Chapter 9. The noncentral _t_ distributions are discussed in Section 10.4; see also Tables A.9 and A.10 below. 

396 **Notation and distribution tables** 

**Table A.9** Noncentral distributions I _[a]_ 

**==> picture [165 x 50] intentionally omitted <==**

**==> picture [346 x 100] intentionally omitted <==**

**==> picture [190 x 10] intentionally omitted <==**

( _n_ 1 _, n_ 2 degrees of freedom, noncentrality _θ_ 1 _, θ_ 2) 

**==> picture [348 x 113] intentionally omitted <==**

**==> picture [173 x 10] intentionally omitted <==**

**==> picture [189 x 10] intentionally omitted <==**

**==> picture [317 x 144] intentionally omitted <==**

> _a_ Continued in Table A.10. See Chapter 10 (and its Problems and Solutions) for more detail. 

**Notation and distribution tables** 397 

**Table A.10** Noncentral distributions II _[a]_ 

**==> picture [356 x 528] intentionally omitted <==**

> _a_ Continued from Table A.9. See Chapter 10 (and its Problems and Solutions) for more detail. 

398 **Notation and distribution tables** 

**Table A.11** Some relationships among major distributions _[a]_ 

|Input|Input|||Function|Output||Parameters|
|---|---|---|---|---|---|---|---|
|_Bi_|ind<br>∼Bin_(ni, p)_|||_S_ = �_Bi_|Bin_(n, p)_||_n_= �_ni_|
|_Xi_|ind<br>∼NBin_(ri, p)_|||_S_ = �_Xi_|NBin_(r, p)_||_r_ = �_ri_|
|_Pi_|ind<br>∼Poi_(λi)_|||_S_ = �_Pi_|Poi_(λ)_||_λ_= �_λi_|
|_Xi_|iid∼Bin_(n, p)_|||_X_1 |_(X_1+_X_2 =_s)_|HGeo_(n, n, s)_|||
|_Xi_|iid∼Geo_(p)_|||_X_1 |_(X_1+_X_2 =_s)_|DUnif_(_0_, s)_|||
|_Xi_|ind<br>∼Poi_(λi)_|||_X_1 |_(X_1+_X_2 =_s)_|Bin_(s, p)_||_p_=_λ_1_/(λ_1+_λ_2_)_|
|_X,_|_Y_<br>iid∼Gum_(_0_,_1_)_|||_D_ =_X_−_Y_|Log_(_0_,_1_)_|||
|_X,_|_Y_<br>iid∼Exp_(λ)_|||_D_ =_X_−_Y_|Lap_(_0_, λ)_|||
|_X,_|_Y_<br>iid∼Gam_(a, b)_|||_D_ =_X_−_Y_|M_D(t)_=|�<br>1|−_t_2_/b_2�−_a_|
|_Xi_|iid∼N_(_0_,_1_)_|||_X_1_/X_2|Cau_(_0_,_1_)_|||
|_Xi_|ind<br>∼N_(µi, σ_ 2<br>_i )_|||_S_ = �_Xi_|N_(µ, σ_ 2_)_||_µ_= �_µi_,|
||||||||_σ_ 2 = �_σ_ 2<br>_i_|
|_Xi_|iid∼N_(_0_,_1_)_|||_S_ = �_n_<br>_i_=1 _X_2<br>_i_|_χ_2_(n)_|||
|_Xi_|ind<br>∼N<br>�<br>_µi, σ_ 2<br>_i_|�||_S_ = �_n_<br>_i_=1 _Z_2<br>_i_ ,|_χ_2 _(n)_|||
|||||_Zi_ = _Xi_−_µi_<br>_σi_||||
|_Z_ ∼N_(_0_,_1_)_⊥_C_ ∼_χ_2<br>_n_||||_T_ =_Z/_√<br>_C/n_|_tn_|||
|_Ci_|ind<br>∼_χ_2_(νi)_|||�_n_<br>_i Ci_|_χ_2_(ν)_||_ν_ = �_n_<br>_i νi_|
|_Ci_|ind<br>∼_χ_2<br>_ni_|||_F_ =_(C_1_/n_1_) / (C_2_/n_2_)_|F_(n_1_, n_2_)_|||
|_Xi_|iid∼Exp_(λ)_|||_S_ = �_n_<br>_i Xi_|Gam_(n, λ)_|||
|_Gi_|ind<br>∼Gam_(ai, _|_c)_||_S_ = �_Gi_|Gam_(a, c)_||_a_ = �_ai_|
|_Gi_|ind<br>∼Gam_(ai, _|_c)_||_B_ =_G_1_/(G_1+_G_2_)_|Beta_(a_1_, a_2_)_|||
|||||_B_||||
|_B_ ∼Beta_(n_1_, n_2_)_||||_X_ =<br>_n (_1−_B)_,|F_(_2_n_1_,_2_n_2_)_|||
|||||_n_=_n_1_/n_2||||
|||||_nX_||||
|_X_ ∼F_(n_1_, n_2_)_||||_B_ =<br>1+_nX_,|Beta_(p, q)_||_p_ =_n_1_/_2,|
|||||_n_=_n_1_/n_2|||_q_ =_n_2_/_2|
|_Gi_|ind<br>∼Gam_(ni, _|_si)_||_R_ =_G_1_/(G_1+_G_2_)_|G3B_(n_1_, n_2_, s)_||_s_ =_s_1_/s_2|
|_Gi_|ind<br>∼Gam_(ni, _|_si)_||_W_ =_G_1_/G_2|G3F_(n_1_, n_2_, s)_||_s_ =_s_1_/s_2|



> _a_ In the case of _X, Y_ ∼iid Gam _(a, b)_ and _D_ = _X_ − _Y_ , the m.g.f. of _D_ is given, and an expression for the density is available;see case 7 and the footnote in Table A.12 below. 

**Notation and distribution tables** 399 

**Table A.12** Some mixture relationships _[a]_ 

|Case|Input||Distribution of _X_|Distribution of _X_|Distribution of _X_|||Parameters|Parameters|Parameters|
|---|---|---|---|---|---|---|---|---|---|---|
|1|_(X_ |_R_ =_r)_∼Poi_(r)_,||NBin_(a, p)_|||||_p_ =_b/(b_||+1_)_|
||_R_ ∼Gam_(a, b)_||||||||||
|2|_(X_ |_�_=_θ)_∼Exp_(θ)_,|||Par II_(b, c)_|||||||
||_�_∼Gam_(b, c)_||||||||||
|3|_(X_ |_�_=_θ)_∼Gam_(a, θ)_,||GPar II_(a, b, c)_||||||||
||_�_∼Gam_(b, c)_||||||||||
|4|_(X_ |_V_ =_v)_∼N<br>�<br>0_, v_−1�<br>,||Student’s _tk_||||||||
||_kV_ ∼_χ_2<br>_k_||||||||||
|5|_(X_ |_V_ =_v)_∼N<br>�<br>_µv_−1_/_2_, v_−1�|,||_t_′_(k, µ)_|||||||
||_kV_ ∼_χ_2<br>_k_||||||||||
|6|_(X_ |_V_ =_v)_∼N_(_0_, v)_,|||Lap_(_0_, k)_||||_k_ =_(_2_λ)_−1_/_2|||
||_V_ ∼Exp_(λ)_||||||||||
|7|_(X_ |_�_=_θ)_∼N_(_0_, θ)_||M_X(t)_=<br>�<br>1−_t_2_/ (_2_c)_|||�|−_b_||_t_|_<_|√|2_c_|
||_�_∼Gam_(b, c)_||||||||||
|8|_(X_ |_�_=_θ)_∼N_(mθ, θ)_||M_X(t)_=|�<br>1−_mt_<br>_c_ −_t_2<br>2_c_|||�−_b_|for _t_ such that|||
||_�_∼Gam_(b, c)_|||||||_mt/c_+_t_2_/(_2_c) <_1|||
|9|_(X_ |_P_ =_p)_∼Bin_(n, p)_,||BetaBin_(n, a, b)_||||||||
||_P_ ∼Beta_(a, b)_||||||||||



> _a_ See Section 7.3.2 for derivation of these results. Expressions for the p.d.f. in cases 7 and 8 are derived in Examples 7.19 and 7.20, respectively. The beta-binomial distribution in case 9 is discussed in Problem 7.9. More results on normal mean–variance mixtures can be found in Table 9.3. 

## **References** 

Aas, K. and Haff, I. H. (2005). NIG and skew Student’s t: Two special cases of the generalised hyperbolic distribution, Note SAMBA/01/05, Norwegian Computing Center, Oslo. 

Aas, K. and Haff, I. H. (2006). ‘The generalized hyperbolic skew Student’s _t_ -distribution’, _Journal of Financial Econometrics_ , **4(2)** :275–309. 

Abadir, K. M. (1999). ‘An introduction to hypergeometric functions for economists’, _Econometric Reviews_ , **18(3)** :287–330. 

Abadir, K. M. and Magnus, J. R. (2003). ‘Problem 03.4.1. Normal’s deconvolution and the independence of sample mean and variance’, _Econometric Theory_ , **19** :691. 

Abadir, K. M. and Magnus, J. R. (2005). _Matrix Algebra_ , Cambridge University Press, Cambridge. Abramowitz, M. and Stegun, I. A. (1972). _Handbook of Mathematical Functions_ , Dover, New York. 

Adler, R. J., Feldman, R. E., and Taqqu, M. S. (eds.) (1998). _A Practical Guide to Heavy Tails_ , Birkh¨auser, Boston. 

Ahuja, J. C. and Nash, S. W. (1967). ‘The generalized Gompertz–Verhulst family of distributions’, _Sankhya, Series A_ , **29** :141–156. 

Andrews, G. E., Askey, R., and Roy, R. (1999). _Special Functions_ , Cambridge University Press, Cambridge. 

Ayebo, A. and Kozubowski, T. J. (2003). ‘An asymmetric generalization of Gaussian and Laplace laws’, _Journal of Probability and Statistical Science_ , **1(2)** :187–210. 

Azzalini, A. (1985). ‘A class of distributions which includes the normal ones’, _Scandinavian Journal of Statistics_ , **12** :171–178. 

Azzalini, A. (1986). ‘Further results on a class of distributions which includes the normal ones’, _Statistica_ , **46(2)** :199–208, Errata: http://azzalini.stat.unipd.it/SN/errata86. pdf. 

Azzalini, A. and Capitanio, A. (2003). ‘Distributions generated by perturbation of symmetry with emphasis on a multivariate skew _t_ -distribution’, _Journal of the Royal Statistical Society, Series B_ , **65** :367–389. 

Azzalini, A. and Dalla Valle, A. (1996). ‘The multivariate skew-normal distribution’, _Biometrika_ , **83(4)** :715–726. 

Bachman, G., Narici, L., and Beckenstein, E. (2000). _Fourier and Wavelet Analysis_ , SpringerVerlag, New York. 

Balakrishnan, N. and Kocherlakota, S. (1985). ‘On the double Weibull distribution: order statistics and estimation’, _Sankhya, Series B_ , **47** :161–178. 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

402 **References** 

Barndorff-Nielsen, O. E. (1977). ‘Exponentially decreasing distributions for the logarithm of particle size’, _Proceedings of the Royal Society of London, Series A_ , **353** :401–419. Barndorff-Nielsen, O. E. (1998). ‘Processes of normal inverse Gaussian type’, _Finance and Stochastics_ , **2** :41–68. 

Barndorff-Nielsen, O. E., Blæsild, P., Jensen, J. L., and Sørensen, M. (1985). The fascination of sand. In Atkinson, A. C. and Fienberg, D. E. (eds.), _A Celebration of Statistics_ , pp. 57–87. Springer-Verlag, New York. 

Barndorff-Nielsen, O. E. and Cox, D. R. (1989). _Asymptotic Techniques for Use in Statistics_ , Chapman & Hall, London. 

Barndorff-Nielsen, O. E. and Halgreen, C. (1977). alized inverse Gaussian distributions’, _Zeitschrift f¨ur Wahrscheinlichkeitstheorie und Verwandte Gebiete_ , **38(4)** :309–311. 

Barndorff-Nielsen, O. E., Kent, J., and Sørensen, M. (1982). ‘Normal variance–mean mixtures and _z_ distributions’, _International Statistical Review_ , **50** :145–159. 

Bean, M. A. (2001). _Probability: The Science of Uncertainty, with Applications to Investments, Insurance, and Engineering_ , Brooks/Cole, Pacific Grove, CA. 

Beerends, R. J., ter Morsche, H. G., van den Berg, J. C., and van de Vrie, E. M. (2003). _Fourier and Laplace Transforms_ , Cambridge University Press, Cambridge. 

Beirlant, J., Goegebeur, Y., Segers, J., and Teugels, J. (2004). _Statistics of Extremes: Theory and Applications_ , John Wiley & Sons, Inc., Hoboken, NJ. 

Beirlant, J., Teugels, J. L., and Vynckier, P. (1996). _Practical Analysis of Extreme Values_ , Leuven University Press, Leuven, Belgium. 

Berger, M. A. (1993). _An Introduction to Probability and Stochastic Processes_ , Springer-Verlag, New York. 

Bernardo, J. M. and Smith, A. F. M. (1994). _Bayesian Theory_ , John Wiley & Sons, Ltd, Chichester. Bhatti, M. I. (1995). ‘Optimal testing for equicorrelated linear regression models’, _Statistical Papers_ , **36** :299–312. 

Bibby, B. M. and Sørensen, M. (2003). Hyperbolic processes in In Rachev, S. T. (ed.), _Handbook of Heavy Tailed Distributions in Finance_ , pp. 211–248. Elsevier Science, Amsterdam. 

- Bierens, H. J. (2004). _Introduction to the Mathematical and Statistical Foundations of Econometrics_ , Cambridge University Press, Cambridge. 

Billingsley, P. (1995). _Probability and Measure_ , third edn., John Wiley & Sons, Inc., New York. Bollerslev, T., Engle, R. F., and Nelson, D. B. (1994). ARCH models. In Engle, R. and McFadden, 

D. (eds.), _Handbook of Econometrics_ , Volume 4, Chapter 49. Elsevier Science, Amsterdam. 

Bowman, K. O., Shenton, L. R., and Gailey, P. C. (1998). ‘Distribution of the ratio of gamma variates’, _Communications in Statistics – Simulation and Computation_ , **27(1)** :1–19. 

Box, G. E. P. and Tiao, G. C. (1973, 1992), _Bayesian Inference in Statistical Analysis_ , John Wiley & Sons, Inc., New York. 

Boys, R. J. (1989). ‘Algorithm AS R80 – a remark on Algorithm AS76: An integral useful in calculating noncentral- _t_ and bivariate normal probabilities’, _Applied Statistics_ , **38** : 580–582. 

Broda, S. and Paolella, M. S. (2007). ‘Saddlepoint approximations for the doubly noncentral _t_ distribution’, _Computational Statistics and Data Analysis_ , **51** :2907–2918. 

Brooks, C., Clare, A. D., Dalle-Molle, J. W., and Persand, G. (2005). ‘A comparison of extreme value theory approaches for determining value at risk’, _Journal of Empirical Finance_ , **12** : 339–352. 

- Bryc, W. (1995). _The Normal Distribution: Characterizations with Applications_ , Springer-Verlag, New York, See also: http://math.uc.edu/∼brycw/probab/books/. 

- Butler, R. J., McDonald, J. B., Nelson, R. D., and White, S. B. (1990). ‘Robust and partially adaptive estimation of regression models’, _Review of Economics and Statistics_ , **72** :321–327. 

**References** 403 

Butler, R. W. (2007). _An Introduction to Saddlepoint Methods_ , Cambridge University Press, Cambridge. 

Butler, R. W., Huzurbazar, S., and Booth, J. G. (1992). ‘Saddlepoint approximations for the generalized variance and Wilk’s statistic’, _Biometrika_ , **79(1)** :157–169. 

Butler, R. W. and Paolella, M. S. (1999). Calculating the density and distribution function for the singly and doubly noncentral _F_ , Working Paper 120/99, Institute of Statistics and Econometrics, Christian Albrechts University, Kiel, Germany. 

Butler, R. W. and Paolella, M. S. (2002). ‘Calculating the density and distribution function for the singly and doubly noncentral _F_ ’, _Statistics and Computing_ , **12** :9–16. 

Butler, R. W. and Wood, A. T. A. (2002). ‘Laplace approximations for hypergeometric functions with matrix arguments’, _Annals of Statistics_ , **30** :1155–1177. 

Cain, M. (1994). ‘The moment-generating function of the minimum of bivariate normal random variables’, _American Statistician_ , **48(2)** :124–125. 

Carr, P. and Madan, D. B. (1999). ‘Option valuation using the fast Fourier transform’, _Journal of Computational Finance_ , **2(4)** :61–73. 

Casella, G. and Berger, R. L. (1990). _Statistical Inference_ , Wadsworth & Brooks/Cole, Grove, CA. 

Castillo, E. and Galambos, J. (1989). ‘Conditional distributions and the bivariate normal distribution’, _Metrika_ , **36** :209–214. 

ˇCern´y, A. (2004). _Mathematical Techniques in Finance_ , Princeton University Press, Princeton, NJ. Chambers, J. M., Mallows, C. L., and Stuck, B. W. (1976). ‘A method for simulating stable 

random variables’, _Journal of the American Statistical Association_ , **71** :340–344. 

Chen, G. and Adatia, A. (1997). ‘Independence and _t_ distribution’, _American Statistician_ , **51(2)** : 176–177. 

Choi, P., Nam, K., and Arize, A. C. (2007). Flexible Multivariate GARCH Modeling with an Asymmetric and Leptokurtic Distribution, _To Appear in: Studies in Nonlinear Dynamics & Econometrics_ Technical report. 

Chow, S. C. and Shao, J. (1990). ‘On the difference between the classical and inverse methods of calibration’, _Applied Statistics_ , **39** :219–228. 

Christiansen, C. and Hartmann, D. (1991). The hyperbolic distribution. In Syvitski, J. P. M. (ed.), _Principles, Methods and Application of Particle Size Analysis_ . Cambridge University Press, Cambridge. 

Coelho, C. A. (1998). ‘The generalized integer gamma distribution–a basis for distributions in multivariate statistics’, _Journal of Multivariate Analysis_ , **64** :86–102, Addendum, 1999, **69** :281–5. Coles, S. (2001). _An Introduction to Statistical Modeling of Extreme Values_ , Springer-Verlag, London. 

Cressie, N., Davis, A. S., Folks, J. L., and Policello II, G. E. (1981). ‘The moment-generating function and negative integer moments’, _American Statistician_ , **35** :148–150. 

Dalla Valle, A. (2004). The skew-normal distribution. In Genton, M. G. (ed.), _Skew-Elliptical Distributions and their Applications: A Journey beyond Normality_ , Chapter 1. Chapman & Hall/CRC, Boca Raton, FL. 

Daniels, H. E. (1954). ‘Saddlepoint approximation in statistics’, _Annals of Mathematical Statistics_ , **25** :631–650. 

Daniels, H. E. (1987). ‘Tail Probability Approximation’, _International Statistical Review_ , **55** : 37–48. 

Daniels, H. E. and Young, G. A. (1991). ‘Saddlepoint approximation for the Studentized mean, with an application to the bootstrap’, _Biometrika_ , **78** :169–179. 

David, H. A. (1981). _Order Statistics_ , second edn., John Wiley & Sons, Inc., New York. Davies, R. B. (1973). ‘Numerical inversion of a characteristic function’, _Biometrika_ , **60(2)** : 415–417. 

Davies, R. B. (1980). ‘Algorithm AS 155. The distribution of a linear combination of _χ_[2] random variables’, _Applied Statistics_ , **29** :323–333. 

404 **References** 

De Vany, A. S. and Walls, W. D. (2004). ‘Motion picture the stable Paretian hypothesis, and the curse of the superstar’, _Journal of Economic Dynamics and Control_ , **28(6)** :1035–1057. DeBenedictis, L. F. and Giles, D. E. A. (1998). Diagnostic testing in econometrics, variable addition, RESET and Fourier approximations. In Ullah, A. and Giles, D. E. A. (eds.), _Handbook of Applied Economic Statistics_ , pp. 383–417. Marcel Dekker, New York. 

Dennis III, S. Y. (1994). ‘On the distribution of products of independent beta variates’, _Communications in Statistics – Theory and Methods_ , **23(7)** :1895–1913. 

DiCiccio, T. J. and Martin, M. A. (1991). ‘Approximations of marginal tail probabilities for a class of smooth functions with applications to Bayesian and conditional inference’, _Biometrika_ , **78** :891–902. 

Dubey, S. D. (1968). ‘A compound Weibull distribution’, _Naval Research Logistics Quarterly_ , **15** :179–188. 

Durbin, J. and Watson, G. S. (1971). ‘Testing for serial correlation in least squares regression. III’, _Biometrika_ , **58** :1–19. 

Dyer, D. (1982). ‘The convolution of generalized _F_ distributions’, _Journal of the American Statistical Association_ , **77** :184–189. 

Dyke, P. P. G. (2001). _An Introduction to Laplace Transforms and Fourier Series_ , Springer-Verlag, New York. 

Eberlein, E. and von Hammerstein, E. A. (2004). Generalized hyperbolic and inverse Gaussian distributions: limiting cases and approximation of processes. In Dalang, R. C., Dozzi, M., and Russo, F. (eds.), _Seminar on Stochastic Analysis, Random Fields and Applications IV, Progress in Probability_ , Volume 58, pp. 221–264. Birkh¨auser Verlag, Boston. 

Embrechts, P., Kl¨uppelberg, C., and Mikosch, T. (2000). _Modelling Extremal Events for Insurance and Finance_ , Springer-Verlag, New York. 

Everitt, B. S. and Hand, D. J. (1981). _Finite Mixture Distributions_ , Chapman & Hall, London. Faddy, M. J. (2002). ‘Review of “Stochastic Processes: An Introduction”, by P. W. Jones and P. Smith’, _Biometrics_ , **58** :1043. 

Fan, D. Y. (1991). ‘The distribution of the product of independent beta variables’, _Communications in Statistics – Theory and Methods_ , **20** :4043–4052. 

Fang, K.-T., Kotz, S., and Ng, K.-W. (1990). _Symmetric Multivariate and Related Distributions_ , Chapman & Hall, London. 

Farebrother, R. W. (1980a), ‘Algorithm AS 153: Pan’s procedure for the tail probabilities of the Durbin–Watson statistic’, _Applied Statistics_ , **29(2)** :224–227. 

Farebrother, R. W. (1980b), ‘The Durbin–Watson test for serial correlation when there is no intercept in the regression’, _Econometrica_ , **48(6)** :1553–1555, Correction: 1981, **49** :277. Farebrother, R. W. (1990). ‘The distribution of a quadratic form in normal variables’, _Applied Statistics_ , **39** :294–309. 

Feller, W. (1968). _An Introduction to Probability Theory and Its Applications_ , third edn., Volume I, John Wiley & Sons, Inc., New York. 

Feller, W. (1971). _An Introduction to Probability Theory and Its Applications_ , second edn., Volume II, John Wiley & Sons, Inc., New York. 

Fern´andez, C., Osiewalski, J., and Steel, M. F. (1995). ‘Modelling and inference with V-spherical distributions’, _Journal of the American Statistical Association_ , **90** :1331–1340. 

Fern´andez, C. and Steel, M. F. J. (1998). ‘On Bayesian modelling of fat tails and skewness’, _Journal of the American Statistical Association_ , **93** :359–371. 

Field, C. and Ronchetti, E. (1990). _Small Sample Asymptotics_ , Institute of Mathematical Statistics, Hayward, CA. 

Finkenst¨adt, B. and Rootz´en, H. (eds.) (2004). _Extreme Values in Finance, Telecommunications, and the Environment_ , Chapman & Hall/CRC, Boca Raton, FL. 

Fisher, R. A. (1921). ‘On the ‘probable error’ of a of correlation deduced from a small sample’, _Metron_ , **1** :3–32, Reprinted in _Collected Papers of R. A. Fisher_ , University of 

**References** 405 

Adelaide, 1971. The collected papers of R. A. Fisher (relating to statistical and mathematical theory and applications) can also be viewed on line from the University of Adelaide Library, http://www.library.adelaide.edu.au/digitised/fisher/stat math. html. 

Garvin, J. B. (1997). Particle size distribution analysis of Mars Lander sites, 28th Lunar and Planetary Science Conference, LPI Contribution No. 1090. 

Gassmann, H. I., De´ak, I., and Sz´antai, T. (2002). ‘Computing multivariate normal probabilities: a new look’, _Journal of Computational and Graphical Statistics_ , **11** :920–949. 

Geary, R. C. (1944). ‘Extension of a theorem by Harald Cram´er on the frequency distribution of the quotient of two variables’, _Journal of the Royal Statistical Society_ , **17** :56–57. 

Geary, R. C. (1947). ‘Testing for normality’, _Biometrika_ , **34** :209–242. 

Genton, M. G. (ed.) (2004). _Multivariate t Distributions and Their Applications_ , CRC Press, Boca Raton, FL. 

Genz, A. (1992). ‘Numerical computation of the multivariate normal probabilities’, _Journal of Computational and Graphical Statistics_ , **1** :141–150. 

Genz, A. (2004). ‘Numerical computation of rectangular bivariate and trivariate normal and _t_ probabilities’, _Statistics and Computing_ , **14** :251–260. 

Gil-Peleaz, J. (1951). ‘Note on the inversion theorem’, _Biometrika_ , **38** :481–482. 

Giot, P. and Laurent, S. (2004). ‘Modelling daily value-at-risk using realized volatility and ARCH type models’, _Journal of Empirical Finance_ , **11** :379–398. 

Grad, A. and Solomon, H. (1955). ‘Distribution of quadratic forms and some applications’, _Annals of Mathematical Statistics_ , **26** :464–77. 

Gradshteyn, L. S. and Ryzhik, I. M. (2007). _Tables of Integrals, Series and Products_ , seventh edn., Academic Press, New York. 

Graybill, F. A. (1976). _Theory and Application of the Linear Model_ , Duxbury Press, North Scituate, MA. 

Graybill, F. A. (1983). _Matrices with Applications in Statistics_ , Wadsworth, Grove, CA. 

Greenberg, E. and Webster, Jr., C. E. (1983). _Advanced Econometrics: A Bridge to the Literature_ , John Wiley & Sons, Inc., New York. 

Greene, W. H. (1990). ‘A gamma-distributed stochastic frontier model’, _Journal of Econometrics_ , **46** :141–163. 

Gupta, R. C. and Ong, S. H. (2004). ‘A new generalization of the negative binomial distribution’, _Computational Statistics and Data Analysis_ , **45** :287–300. 

Gupta, S. S. (1963). ‘Probability integrals of multivariate normal and multivariate _t_ ’, _Annals of Mathematical Statistics_ , **34(3)** :792–828. 

Gut, A. (1995). _An Intermediate Course in Probability_ , Springer-Verlag, New York. 

Gut, A. (2005). _Probability: A Graduate Course_ , Springer-Verlag, New York. 

Ha, D. M. (2006). _Functional Analysis, Volume I: A Gentle Introduction_ , Matrix Editions, Ithaca, NY. 

Haas, M., Mittnik, S., and Paolella, M. S. (2004a). Mixed normal conditional heteroskedasticity. _Journal of Financial Econometrics_ , **2(2)** :211–250. 

Haas, M., Mittnik, S., and Paolella, M. S. (2004b). A new approach to Markov-switching GARCH models. _Journal of Financial Econometrics_ , **2(4)** :493–530. 

Haas, M., Mittnik, S., and Paolella, M. S. (2006). ‘Modeling and predicting market risk with Laplace-Gaussian mixture distributions’, _Applied Financial Economics_ , **16** :1145–1162. 

Hajivassiliou, V., McFadden, D., and Ruud, P. (1996). ‘Simulation of multivariate normal orthant probabilities: methods and programs’, _Journal of Econometrics_ , **72** :85–134. 

Hamouda, O. and Rowley, R. (1996). _Probability in Economics_ , Routledge, London. 

Hansen, B. E. (1994). ‘Autoregressive conditional density estimation’, _International Statistical Review_ , **35(3)** :705–730. 

Havil, J. (2003). _Gamma: Exploring Euler’s Constant_ , Princeton University Press, Princeton, NJ. 

406 **References** 

Hawkins, D. M. (1975). ‘From the noncentral _t_ to the normal integral’, _American Statistician_ , **29** :42–43. 

Heijmans, R. (1999). ‘When does the expectation of a ratio equal the ratio of expectations?’, _Statistical Papers_ , **40** :107–115. 

Helstrom, C. W. (1996). ‘Calculating the distribution of the serial correlation estimator by saddlepoint integration’, _Econometric Theory_ , **12** :458–80. 

Helstrom, C. W. and Ritcey, J. A. (1985). ‘Evaluation of the noncentral _F_ -distribution by numerical contour integration’, _SIAM Journal on Scientific and Statistical Computing_ , **6(3)** :505–514. 

Henze, N. (1986). ‘A probabilistic representation of the ‘skew-normal’ distribution’, _Scandinavian Journal of Statistics_ , **13** :271–275. 

Hijab, O. (1997). _Introduction to Calculus and Classical Analysis_ , Springer-Verlag, New York. Hinkley, D. V. (1969). ‘On the ratio of two correlated random variables’, _Biometrika_ , **56(3)** : 635–639. 

Hoffmann-Jørgensen, J. (1994). _Probability with a View towards Statistics, Volume I_ , Chapman & Hall, New York. 

Imhof, J. P. (1961). ‘Computing the distribution of quadratic forms in normal variables’, _Biometrika_ , **48** :419–26. 

Jacod, J. and Protter, P. (2000). _Probability Essentials_ , Springer-Verlag, Berlin. Janicki, A. and Weron, A. (1994). _Simulation and Chaotic Behavior of α-Stable Stochastic Processes_ , Marcel Dekker, New York. Jensen, J. L. (1995). _Saddlepoint Approximations_ , Oxford University Press, Oxford. Jørgensen, B. (1982). _Statistical Properties of the Generalized Inverse Gaussian Distribution_ , Lecture Notes in Statistics 9. Springer-Verlag, New York. 

Johnson, N. L. (1949). ‘Systems of frequency curves generated by method of translation’, _Biometrika_ , **36** :149–176. 

Johnson, N. L. and Kotz, S. (1977). _Urn Models and Their Applications_ , John Wiley & Sons, Inc., New York. 

Johnson, N. L., Kotz, S., and Balakrishnan, N. (1994, 1995), _Continuous Univariate Distributions, Volumes 1 and 2_ , second edn., John Wiley & Sons, Inc., New York. 

Jones, F. (2001). _Lebesgue Integration on Euclidean Space_ , revised edn., Jones & Bartlett, Boston. Jones, M. C. and Balakrishnan, N. (2002). ‘How are moments and moments of spacings related to distribution functions?’, _Journal of Statistical Planning and Inference_ , **103** :377–90. 

Jones, M. C. and Faddy, M. J. (2003). ‘A skew extension of the _t_ distribution with applications’, _Journal of the Royal Statistical Society, Series B_ , **65** :159–174. 

Jones, P. N. and McLachlan, G. J. (1990). ‘Laplace-normal mixtures to wind shear data’, _Journal of Applied Statistics_ , **17** :271–276. 

Jones, P. W. and Smith, P. (2001). _Stochastic Processes: An Introduction_ , Oxford University Press, Oxford. 

Kafadar, K. (2001). ‘In memoriam: John Wilder Tukey, June 16, 1915–July 26, 2000’, _Technometrics_ , **43(3)** :251–255. 

Kamara, A. and Siegel, A. F. (1987). ‘Optimal hedging in futures markets with multiple delivery specifications’, _Journal of Finance_ , **42(4)** :1007–1021. 

Kanji, G. K. (1985). ‘A mixture model for wind shear data’, _Journal of Applied Statistics_ , **12** : 49–58. 

Kao, E. P. C. (1996). _An Introduction to Stochastic Processes_ , Duxbury Press, Wadsworth, Belmont, CA. 

Karian, Z. A. and Dudewicz, E. J. (2000). _Fitting Statistical Distributions – The Generalized Lambda Distribution and Generalized Bootstrap Methods_ , CRC Press, Boca Raton, FL. 

Karr, A. F. (1993). _Probability_ , Springer-Verlag, New York. 

Kass, R. E. (1988). ‘Comment on: Saddlepoint Methods and Statistical Inference’, _Statistical Science_ , **3** :234–236. 

**References** 407 

Kleiber, C. and Kotz, S. (2003). _Statistical Size Distributions in Economics and Actuarial Sciences_ , John Wiley & Sons, Inc., Hoboken, NJ. 

Knautz, H. and Trenkler, G. (1993). ‘A note on the correlation between _S_[2] and the least squares estimator in the linear regression model’, _Statistical Papers_ , **34** :237–246. 

Kn¨usel, L. (1995). ‘On the accuracy of the statistical distributions in GAUSS’, _Computational Statistics and Data Analysis: Statistical Software Newsletter_ , **20(6)** :699–702. 

Kn¨usel, L. and Bablok, B. (1996). ‘Computation of the noncentral gamma function’, _SIAM Journal of Scientific Computing_ , **17** :1224–1231. 

Kocherlakota, K. and Kocherlakota, S. (1991). ‘On the doubly noncentral _t_ distribution’, _Communications in Statistics –Simulation and Computation_ , **20(1)** :23–32. 

Koerts, J. and Abrahamse, A. P. J. (1969). _On the Theory and Application of the General Linear Model_ , University Press, Rotterdam. 

Kolassa, J. E. (1997). _Series Approximation Methods in Statistics_ , second edn., Springer-Verlag, New York. 

Kolassa, J. E. (2003). ‘Multivariate saddlepoint tail probability approximations’, _Annals of Statistics_ , **31(1)** :274–286. 

Komunjer, I. (2006). Asymmetric power distribution: theory and applications to risk measurement, Mimeo, University of California, San Diego. 

Kotz, S., Balakrishnan, N., and Johnson, N. L. (2000). _Continuous Multivariate Distributions, Volume 1, Models and Applications_ , second edn., John Wiley & Sons, Inc., New York. 

Kotz, S. and Nadarajah, S. (2004). _Multivariate t Distributions and Their Applications_ , Cambridge University Press, Cambridge. 

Kotz, S., Podgorski, K., and Kozubowski, T. (2001). _The Laplace Distribution and Generalizations: A Revisit with Application to Communication, Economics, Engineering and Finance_ , Birkh¨auser, Boston. 

Kowalski, C. (1973). ‘Non-normal bivariate distributions with normal marginals’, _American Statistician_ , **27** :103–106. 

Krishnan, M. (1967). ‘The moments of a doubly noncentral _t_ distribution’, _Journal of the American Statistical Association_ , **62** :278–287. 

Krzanowski, W. J. and Marriott, F. H. C. (1994). _Multivariate Analysis, Part 1: Distributions, Ordination and Inference_ , Edward Arnold, London. 

Kuester, K., Mittik, S., and Paolella, M. S. (2006). ‘Value-at-risk prediction: a comparison of alternative strategies’, _Journal of Financial Econometrics_ , **4(1)** :53–89. 

Kuonen, D. (2000). ‘A saddlepoint approximation for the collector’s problem’, _American Statistician_ , **54(3)** :165–169. 

Kurumai, H. and Ohtani, K. (1998). ‘The exact distribution and density functions of a pre-test estimator of the error variance in a linear regression model with proxy variables’, _Statistical Papers_ , **39** :163–177. 

Kuruoglu, E. E. (2001). ‘Density parameter estimation of skewed _α_ -stable distributions’, _IEEE Transactions on Signal Processing_ , **49(10)** :2192–2201. 

Lange, K. (2003). _Applied Probability_ , Springer-Verlag, New York. Le Cam, L. (1990). ‘Maximum likelihood: an introduction’, _International Statistical Review_ , **58(2)** : 153–171. 

Lebedev, N. N. (1972). _Special Functions and Their Applications_ , Dover, Mineola, NY. Lee, J. C., Lee, C. F., and Wei, K. C. J. (1991). ‘Binomial option pricing with stochastic parame- 

ters: a beta distribution approach’, _Review of Quantitative Finance and Accounting_ , **1** :435–448. Lenth, R. V. (1987). ‘Computing noncentral beta probabilities’, _Applied Statistics_ , **36** :241–244. L´evy, P. (1925). _Calcul des probabilit´es_ , Gauthier-Villars, Paris. Light, W. A. (1990). _An Introduction to Abstract Analysis_ , Chapman & Hall, London. Liu, J. S. (1994). ‘Siegel’s formula via Stein’s identities’, _Statistics and Probability Letters_ , **21** :247–251. 

408 **References** 

Lugannani, R. and Rice, S. O. (1980). ‘Saddlepoint approximations for the distribution of sums of independent random variables’, _Advances in Applied Probability_ , **12** :475–490. 

Lukacs, E. (1970). _Characteristic Functions_ , second edn., Charles London. 

Lye, J. N. and Martin, V. L. (1993). ‘Robust estimation, nonnormalities, and generalized exponential distributions’, _Journal of the American Statistical Association_ , **88(421)** :261–267. Madan, D. B. and Seneta, E. (1990). ‘The variance gamma (V.G.) model for share market returns’, _Journal of Business_ , **63** :511–524. 

Mandelbrot, B. (1960). ‘The Pareto–Levy law and the distribution of income’, _International Economic Review_ , **1** :79–106. Mann, H. B. and Wald, A. (1943). ‘On stochastic limit and order relationships’, _Annals of Mathematical Statistics_ , **14** :217–226. 

Marsh, P. W. N. (1998). ‘Saddlepoint approximations and non-central quadratic forms’, _Econometric Theory_ , **14** :539–559. 

McCullough, B. D. (2000). ‘The accuracy of Mathematica 4 as a statistical package’, _Computational Statistics_ , **15** :279–299. 

McDonald, J. B. (1991). ‘Parametric models for partially adaptive estimation with skewed and leptokurtic residuals’, _Economics Letters_ , **37** :273–278. 

McDonald, J. B. (1997). Maddala, G. S. and Rao, C. R. (eds.), _Handbook of Statistics_ , Volume 14. Elsevier Science, Amsterdam. 

McDonald, J. B. and Newey, W. K. (1988). ‘Partially adaptive estimation of regression models via the generalized _t_ distribution’, _Econometric Theory_ , **4** :428–457. 

McLachlan, G. J. and Peel, D. (2000). _Finite Mixture Models_ , John Wiley & Sons, Inc., New York. 

Mehta, J. S. and Swamy, P. A. V. B. (1978). ‘The existence of moments of some simple Bayes estimators of coefficients in a simultaneous equation model’, _Journal of Econometrics_ , **7** :1–13. Melnick, E. L. and Tenenbein, A. (1982). ‘Misspecifications of the normal distribution’, _American Statistician_ , **36** :372–373. 

Menc´ıa, F. J. and Sentana, E. (2004). Estimation and testing of dynamic models with generalised hyperbolic innovations, CEMFI Working Paper 0411, Madrid. 

Meng, X.-L. (2005). ‘From unit root to Stein’s estimator to Fisher’s _k_ statistics: if you have a moment, I can tell you more’, _Statistical Science_ , **20(2)** :141–162. 

Menn, C. and Rachev, S. T. (2006). ‘Calibrated FFT-based density approximations for _α_ -stable distributions’, _Computational Statistics & Data Analysis_ , **50** :1891–1904. 

Mittnik, S., Doganoglu, T., and Chenyao, D. (1999). ‘Computing the probability density function of the stable Paretian distribution’, _Mathematical and Computer Modelling_ , **29** :235–240. 

Mittnik, S. and Paolella, M. S. (2000). ‘Conditional density and value-at-risk prediction of Asian currency exchange rates’, _Journal of Forecasting_ , **19** :313–333. 

Mittnik, S., Paolella, M. S., and Rachev, S. T. (1998). ‘Unconditional and conditional distributional models for the Nikkei index’, _Asia-Pacific Financial Markets_ , **5(2)** :99–128. Mittnik, S., Paolella, M. S., and Rachev, S. T. (2002). ‘Stationarity of stable power-GARCH processes’, _Journal of Econometrics_ , **106** :97–107. 

Mudholkar, G. S., Freimer, M., and Hutson, A. D. (1997). ‘On the of some common quick estimators’, _Communications in Statistics – Theory and Methods_ , **26(7)** :1623–1647. Mullen, K. (1967). ‘A note on the ratio of two independent random variables’, _American Statistician_ , **21** :30–31. 

Nikias, C. L. and Shao, M. (1995). _Signal Processing with Alpha-Stable Distributions and Applications_ , Wiley-Interscience, New York. 

Nolan, J. P. (2007). _Stable Distributions – Models for Heavy Tailed Data_ , Birkh¨auser, Boston, To appear. For a preview, see http://academic2.american.edu/∼jpnolan/stable/stable.html. 

O’Hagan, A. and Leonard, T. (1976). ‘Bayes estimation subject to uncertainly about parameter constraints’, _Biometrika_ , **63** :201–203. 

**References** 409 

Pace, L. and Salvan, A. (1997). _Principles of Statistical Inference from a Neo-Fisherian Perspective_ , World Scientific, Singapore. 

Palka, B. P. (1991). _An Introduction to Complex Function Theory_ , Springer-Verlag, New York. Pan, J.-J. (1968). ‘Distribution of the noncircular serial correlation coefficients’, _IMS & AMS Selected Translations in Mathematical Statistics and Probability_ , **7** :281–292. Paolella, M. S. (2004). ‘Modeling higher frequency macroeconomic data: an application to German monthly money demand’, _Applied Economics Quarterly_ , **50(2)** :113–138. Papageorgiou, H. (1997). Multivariate discrete distributions. In Kotz, S., Read, C. B., and Banks, D. L. (eds.), _Encyclopedia of Statistical Sciences, Update Volume 1_ . John Wiley & Sons, Inc., New York. 

Pham-Gia, T. and Turkkan, N. (2002). ‘The product and quotient of general beta distributions’, _Statistical Papers_ , **43** :537–550. 

Pierce, D. A. and Dykstra, R. L. (1969). ‘Independence and the normal distribution’, _American Statistician_ , **23** :39. 

Prause, K. (1999). _The Generalized Hyperbolic Model: Estimation, Financial Derivatives, and Risk Measures_ , PhD thesis, Albert-Ludwigs-Universit¨at Freiburg. Prentice, R. L. (1975). ‘Discrimination among some parametric models’, _Biometrika_ , **62** :607–14. Price, R. (1964). ‘Some non-central _F_ -distributions expressed in closed form’, _Biometrika_ , **51(1–2)** :107–122. 

Rachev, S. T. (ed.) (2003). _Handbook of Heavy Tailed Distributions in Finance_ , Elsevier Science, Amsterdam. 

Rachev, S. T. and Mittnik, S. (2000). _Stable Paretian Models in Finance_ , John Wiley & Sons, Inc., New York. 

Ramberg, J. and Schmeiser, B. (1974). ‘An approximate method for generating asymmetric random variables’, _Communications of the ACM_ , **17** :78–82. 

Ramsey, J. B. (1969). ‘Tests for errors in classical linear least-squares regression analysis’, _Journal of the Royal Statistical Society, Series B_ , **31** :350–371. Randall, J. H. (1994). ‘Calculating central and non-central _F_ probabilities’, _South African Journal of Statistics_ , **28** :67–72. 

Rao, C. R. (1973). _Linear Statistical Inference and Its Applications_ , second edn., John Wiley & Sons, Inc., New York. 

Reid, N. (1988). ‘Saddlepoint methods and statistical inference (with discussion)’, _Statistical Science_ , **3** :213–238. Reid, N. (1996). ‘Likelihood and higher-order approximations to tail areas: a review and annotated bibliography’, _Canadian Journal of Statistics_ , **24(2)** :141–166. Reid, N. (1997). Asymptotic expansions. In Kotz, S., Read, C. B., and Banks, D. L. (eds.), _Encyclopedia of Statistical Sciences, Update Volume 1_ . John Wiley & Sons, Inc., New York. Resnick, S. and Rootz´en, H. (2000). ‘Self-similar communication models and very heavy tails’, _Annals of Applied Probability_ , **10(3)** :753–778. 

Resnick, S. I. (1992). _Adventures in Stochastic Processes_ , Birkh¨auser, Boston. Resnick, S. I. (1999). _A Probability Path_ , Birkh¨auser, Boston. Riordan, J. (1968). _Combinatorical Identities_ , John Wiley & Sons, Inc., New York. Rohatgi, V. K. (1984). _Statistical Inference_ , John Wiley & Sons, Inc., New York. Rohatgi, V. K. and Saleh, A. K. (2001). _An Introduction to Probability and Statistics_ , second edn., John Wiley & Sons, Inc., New York. Romanowski, M. (1979). _Random Errors in Observation and the Influence of Modulation on their Distribution_ , Verlag Konrad Wittwer, Stuttgart. Ross, S. (1988). _A First Course in Probability_ , third edn., Macmillan, New York. Ross, S. (1997). _Introduction to Probability Models_ , sixth edn., Academic Press, San Diego, CA. Ross, S. (2006). _A First Course in Probability_ , seventh edn., Pearson Prentice Hall, Upper Saddle River, NJ. 

410 **References** 

Roussas, G. G. (1997). _A Course in Mathematical Statistics_ , second edn., Academic Press, San Diego, CA. 

Samorodnitsky, G. and Taqqu, M. S. (1994). _Stable Non-Gaussian Random Processes: Stochastic Models with Infinite Variance_ , Chapman & Hall, London. 

Sawa, T. (1972). ‘Finite sample properties of the _k_ -class estimator’, _Econometrica_ , **40(4)** :653–680. Sawa, T. (1978). ‘The exact moments of the least squares estimator for the autoregressive model’, _Journal of Econometrics_ , **8** :159–172. 

Schader, M. and Schmid, F. (1986). ‘Distribution function and percentage points for the central and noncentral _F_ distribution’, _Statistische Hefte_ , **27** :67–74. 

Scheff´e, H. (1959). _The Analysis of Variance_ , John Wiley & Sons, Inc., New York. 

Schiff, J. L. (1999). _The Laplace Transform – Theory and Applications_ , Springer-Verlag, New York. 

Schilling, M. F., Watkins, A. E., and Watkins, W. (2002). ‘Is human height bimodal?’, _American Statistician_ , **56(3)** :223–229. 

Seneta, E. (1982). Bernstein, Sewrgei Natanovich. In Kotz, S. and Johnson, N. L. (eds.), _Encyclopedia of Statistical Sciences_ , Volume 1. John Wiley & Sons, Inc., New York. Seneta, E. (2004). ‘Fitting the variance-gamma model to financial data’, _Journal of Applied Probability_ , **41A** :177–187. 

Shephard, N. (1991). ‘From characteristic function to distribution function: a simple framework for the theory’, _Econometric Theory_ , **7** :519–529. 

Shiryaev, A. N. (1996). _Probability_ , second edn., Springer-Verlag, New York. Siegel, A. F. (1993). ‘A surprising covariance involving the minimum of multivariate normal variables’, _Journal of the American Statistical Association_ , **88(421)** :77–80. Skovgaard, I. M. (1987). ‘Saddlepoint expansions for conditional distributions’, _Journal of Applied Probability_ , **24** :275–287. 

Springer, M. D. (1978). _Algebra of Random Variables_ , John Wiley & Sons, Inc., New York. Srivastava, M. S. and Yao, W. K. (1989). ‘Saddlepoint method for obtaining tail probability of Wilks’ likelihood ratio test’, _Journal of Multivariate Analysis_ , **31** :117–126. 

Steece, B. M. (1976). ‘On the exact distribution for the product of two independent beta-distributed variables’, _Metron_ , **34** :187–190. 

Steele, J. M. (2004). _The Cauchy–Schwarz Master Class: An Introduction to the Art of Mathematical Inequalities_ , Cambridge University Press, Cambridge. 

Stirzaker, D. (2003). _Elementary Probability_ , second edn., Cambridge University Press, Cambridge. Stoll, M. (2001). _Introduction to Real Analysis_ , second edn., Addison-Wesley, Boston. 

Stuart, A. and Ord, J. K. (1994). _Kendall’s Advanced Theory of Statistics, Volume 1: Distributiuon Theory_ , sixth edn., Edward Arnold, London. 

Stuart, A., Ord, J. K., and Arnold, S. F. (1999). _Kendall’s Advanced Theory of Statistics, Volume 2A: Classical Inference and the Linear Model_ , sixth edn., Edward Arnold, London. 

Subbotin, M. T. (1923). ‘On the law of frequency of error’, _Mathematicheskii Sbornik_ , **31** :296–300. Sungur, E. A. (1990). ‘Dependence information in parameterized copulas’, _Communications in Statistics – Simulation and Computation_ , **19(4)** :1339–1360. 

Tardiff, R. M. (1981). ‘L’Hospital’s rule and the central limit theorem’, _American Statistician_ , **35** :43. 

Teichroew, D. (1957). ‘The mixture of normal distributions with different variances’, _Annals of Mathematical Statistics_ , **28** :510–512. 

Thompson, J. R. (2001). ‘The age of Tukey’, _Technometrics_ , **43(3)** :256–265. Tierney, L. (1988). ‘Comment on: Saddlepoint Methods and Statistical Inference’, _Statistical Science_ , **3** :233–234. 

Tiku, M. L. (1972). ‘A note on the distribution of the doubly noncentral _F_ distribution’, _Australian Journal of Statistics_ , **14(1)** :37–40. 

Tiku, M. L. and Yip, D. Y. N. (1978). ‘A four moment approximation based on the _F_ distribution’, _Australian Journal of Statistics_ , **20(3)** :257–261. 

**References** 411 

- Tippett, L. H. C. (1925). ‘On the extreme individuals and the range of samples taken from a normal population’, _Biometrika_ , **17** :364–387. 

- Titterington, D. M., Smith, A. F. M., and Makov, U. E. (1985). _The Statistical Analysis of Finite Mixture Distributions_ , John Wiley & Sons, Inc., New York. 

- Topp, C. W. and Leone, F. C. (1955). ‘A family of _J_ -shaped frequency functions’, _Journal of the American Statistical Association_ , **50** :209–219. 

- Tukey, J. W. (1962). ‘The future of data analysis’, _Annals of Mathematical Statistics_ , **33** :1–67. 

- Uchaikin, V. V. and Zolotarev, V. M. (1999). _Chance and Stability, Stable Distributions and Their Applications_ , VSP, Utrecht, Netherlands. 

- Vasicek, O. A. (1998). A series expansion for the bivariate normal integral, Working Paper 999-0000-043, KMV Corporation, San Francisco. 

Vijverberg, W. P. M. (2000). ‘Rectangular and wedge-shaped multivariate normal probabilities’, _Economics Letters_ , **68** :13–20. 

- Walls, W. D. (2005). ‘Modelling heavy tails and skewness in film returns’, _Applied Financial Economics_ , **15(17)** :1181–1188. 

- Wang, S. (1990). ‘Saddlepoint approximations for bivariate distributions’, _Journal of Applied Probability_ , **27** :586–597. 

- Wang, Y. H. (1993). ‘On the number of successes in independent trials’, _Statistica Sinica_ , **3** : 295–312. 

- Weron, R. (1996). ‘On the Chambers–Mallows–Stuck method for simulating skewed stable random variables’, _Statistics & Probability Letters_ , **28** :165–171. 

- Wilf, H. S. (1994). _generatingfunctionology_ , Academic Press, San Diego, CA. 

- Wilks, S. S. (1963). _Mathematical Statistics (2nd Printing with Corrections)_ , John Wiley & Sons, Inc., New York. 

- Young, M. S. and Graff, R. A. (1995). ‘Real estate is not normal: a fresh look at real estate return distributions’, _Journal of Real Estate Finance and Economics_ , **10** :225–259. 

- Zielinski, R. (1999). ‘A median-unbiased estimator of the AR(1) _Journal of Time Series Analysis_ , **20(4)** :477–481. 

- Zolotarev, V. M. (1986). _One-Dimensional Stable Distributions_ , Translations of Mathematical Monographs 65. American Mathematical Society, Providence, RI, Translated from the original Russian verion (1983). 

## **Index** 

Almost surely equal, 143 

Banach’s matchbox problem, 57, 160 Bayes’ rule, 106 Berra, Yogi, 203 Bessel function modified, 302, 346 Bochner’s theorem, 24 Borel–Cantelli lemmas, 141 Broda, Simon, 57, 62, 63, 388 

Cantelli’s inequality, 135 Cauchy–Schwarz inequality, 130 Central limit theorem, 158 Characteristic function, 17 Characterization, 11, 104 Chebyshev’s inequality, 134 one-sided, 135 order, 135 Chernoff bound, 134 Chernoff’s inequality, 134 Cholesky decomposition, 108, 124 Churchill, Sir Winston, 27, 124, 386 Closed under addition, 66 Confidence interval nonparametric, 209 Confluent hypergeometric function, 193, 347, 362 Continuity correction, 167 Convergence almost surely, 146 complete, 149 in _r_ -mean, 151 

in distribution, 154 in probability, 143 Convolution, 60, 338 Correlation partial, 116 Covariance, 99 Cumulant generating function, 7 De Moivre–Jordan theorem, 230 Digamma function, 67, 95 Discrete Fourier transform, 40 Distribution beta generalized three-parameter, 272 beta-binomial, 277 binomial, 11, 66 sum, 69 bivariate with normal marginals, 104 bivariate normal, 101, 102, 104, 108, 109 Cauchy, 32, 58, 327 asymmetric, 326 consecutive, 9, 29 Dirac, 317 discrete uniform, 5 exponential sum, 68 Fern´andez–Steel generalized exponential, 247 Student’s _t_ , 247 G3B, 272 G3F, 273 G4B, 272 

_Intermediate Probability: A Computational Approach_ M. Paolella  2007 John Wiley & Sons, Ltd 

414 **Index** 

gamma difference, 72 sum, 77 GAt, 275 generalized exponential GED, 240, 271 generalized gamma, 241 generalized lambda, 253 generalized logistic, 249, 274 generalized Student’s _t_ , 241 generalized (type II) Pareto, 241 Gumbel, 67 hyperbolic, 326 asymmetric _t_ , 323 generalized, 317 positive, 313 inverse gamma, 312 inverse Gaussian, 315 generalized, 308 inverse hyperbolic sine, 252 Laplace, 34, 81, 306 asymmetric, 325 L´evy, 26, 287, 314, 316 logistic, 9, 67, 274 generalized, 274 mixture, 256, 305, 345 continuous, 260 countable, 258 finite, 257 multinomial, 56, 98 multivariate normal, 97, 100 negative binomial, 66 noncentral beta, 371 chi-square, 39, 343 F, 359 Student’s _t_ , 270, 372 normal bivariate, 101, 102, 104, 108, 109 multivariate, 100 ratio, 84 skew, 246 normal inverse Gaussian, 327 normal–Laplace convolution, 81, 179, 271 Pareto Type II, 262 Type III, 242 Poisson sum, 66 

P´olya–Eggenberger, 240 stable Paretian, 281 Student’s _t_ , 79 GAt, 275 hyperbolic asymmetric, 323, 324 Jones and Faddy, 248 Lye–Martin, 247 noncentral, 269 symmetric triangular, 93 Tukey lambda, 250 uniform sum, 71 variance–gamma, 267, 323 Weibull, 244, 261 asymmetric double, 250 double, 249 

Einstein, Albert, 65, 256 Equal almost surely, 143 Equal in distribution, 11, 143 Equicorrelated, 120 Equivariance, 198 Euler formula, 18 Euler’s constant, 67 Euler’s reflection formula, 9 Exponential tilting, 171 Extreme value theory, 205 Extremes, 203 

Fast Fourier transform, 40 Fourier transform, 61 Frontier function, 85 

Geary’s ratio result, 34 Generalized central limit theorem, 299 Generalized hypergeometric function, 193 Gramm–Schmidt process, 41 

Haas, Markus, 57 H¨older’s inequality, 131 Homoscedasticity, 115 Howler, 89 Hypergeometric function confluent, 193 generalized, 193 

Imhof’s procedure, 356 Incomplete beta function, 207 

**Index** 415 

Incomplete gamma function, 176 Inequality Cantelli, 135 Cauchy–Schwarz, 130 Chebyshev, 134 one-sided, 135 order, 135 Chernoff, 134 H¨older, 131 Jensen’s, 122, 130 Kolmogorov, 136 other, 136 Markov, 133 Minkowski, 131 triangle, 131 Infinite divisibility, 58 Infinite monkey theorem, 142 Infinitely divisible, 58, 338 Inverse Laplace transform, 22 Inversion formula, 27 Inversion formulae, 68 

Jensen’s inequality, 122, 130 

Kolmogorov’s inequality, 136 other, 136 Kummer transformation, 195, 362, 383 

l’Hˆopital’s rule, 6, 166, 187, 287, 293 Laplace approximation, 171 Laplace transform, 22, 58, 92 inverse, 22 Leibniz’ rule, 79, 81 

MANOVA, 200 Markov’s inequality, 133 Mean approximation, 85 Mellin transform, 200 Midrange, 215 Minkowski’s inequality, 131 Moment generating function, 3 Moments multivariate, 97 

Nonparametrics, 255 Normal variance mixture, 263 Null event, 143 

Occupancy distributions, 69, 173 Order statistics, 203 Orthant probability, 109 

Pan’s procedure, 350 Paravicini, Walther, 62, 233, 301 P´olya, George, 158 Positive definite, 122 Probability integral transform, 254 Probability limit, 143 

Quantile, 228 

Range, 215 Regression function, 114 Runs, 9, 166 

Saddlepoint approximation, 171 c.d.f. approximation, 175 equation, 171 renormalized, 172 second-order approximations, 178 Sample midrange, 215 Sample range, 215 Sawa’s ratio result, 15 Schur’s decomposition theorem, 123 Semi-heavy tails, 332 Shape triangle, 334 Spectral decomposition, 123 Stirling’s approximation, 13, 14, 162, 167, 172, 177, 369 Summability, 281 

Tails semi-heavy, 243 Time series, 125 Triangle inequality, 131 Tukey, John, 251 

Uniqueness theorem, 24, 37 

Variance 

approximation, 85 of a sum, 99 

Weak law of large numbers, 144 

Zero–one law, 142 

