GRADUATE 

Werner Linde PROBABILITY THEORY 

A FIRST COURSE IN PROBABILITY THEORY AND STATISTICS 

Werner Linde **Probability Theory** De Gruyter Graduate 

## **Also of interest** 

_Probability Theory and Statistical Applications. A Profound Treatise for Self-Study_ Peter Zörnig, 2016 ISBN 978-3-11-036319-7, e-ISBN (PDF) 978-3-11-040271-1, e-ISBN (EPUB) 978-3-11-040283-4 

_Stochastic Finance: An Introduction in Discrete Time_ Hans Föllmer, Alexander Schied, 4th Edition, 2016 ISBN 978-3-11-046344-6, e-ISBN (PDF) 978-3-11-046345-3, e-ISBN (EPUB) 978-3-11-046346-0 

_Asymptotic Statistics: With a View to Stochastic Processes_ Reinhard Höpfner, 2014 ISBN 978-3-11-025024-4, e-ISBN (PDF) 978-3-11-025028-2, e-ISBN (EPUB) 978-3-11-036778-2 

_Brownian Motion: An Introduction to Stochastic Processes_ René L.Schilling, Lothar Partzsch, 2nd Edition, 2014 ISBN 978-3-11-030729-0, e-ISBN (PDF) 978-3-11-030730-6, e-ISBN (EPUB) 978-3-11-037398-1 

_Stochastics: Introduction to Probability and Statistics_ Hans-Otto Georgii, 2nd Edition, 2012 ISBN 978-3-11-029254-1, e-ISBN (PDF) 978-3-11-029360-9 

# Werner Linde **Probability Theory** 

A First Course in Probability Theory and Statistics 

## **Mathematics Subject Classification 2010** 

Primary: 60-01, 62-01; Secondary: 60A05 

## **Author** 

Prof. Dr. Werner Linde Friedrich-Schiller-Universität Jena Fakultät für Mathematik & Informatik Institut für Stochastik Prof. für Stochastische Analysis D-07737 Jena Werner.Linde@mathematik.uni-jena.de and University of Delaware Department of Mathematical Sciences 501 Ewing Hall Newark DE, 19716 lindew@udel.edu 

ISBN 978-3-11-046617-1 e-ISBN (PDF) 978-3-11-046619-5 e-ISBN (EPUB) 978-3-11-046625-6 

## **Library of Congress Cataloging-in-Publication Data** 

A CIP catalog record for this book has been applied for at the Library of Congress. 

## **Bibliographic information published by the Deutsche Nationalbibliothek** 

The Deutsche Nationalbibliothek lists this publication in the Deutsche Nationalbibliografie; detailed bibliographic data are available on the Internet at http://dnb.dnb.de. 

© 2016 Walter de Gruyter GmbH, Berlin/Boston Typesetting: Integra Software Services Pvt. Ltd. Printing and binding: CPI books GmbH, Leck Cover image: Werner Linde ⃝ Printed on acid-free paper Printed in Germany 

www.degruyter.com 

To my wife Karin 

## **Preface** 

This book is intended as an introductory course for students in mathematics, physical sciences, engineering, or in other related fields. It is based on the experience of probability lectures taught during the past 25 years, where the spectrum reached from two-hour introductory courses, over Measure Theory and advanced probability classes, to such topics as Stochastic Processes and Mathematical Statistics. Until 2012 these lectures were delivered to students at the University of Jena (Germany), and since 2013 to those at the University of Delaware in Newark (USA). 

The book is the completely revised version of the German edition “Stochastik für das Lehramt,” which appeared in 2014 at De Gruyter. At most universities in Germany, there exist special classes in Probability Theory for students who want to become teachers of mathematics in high schools. Besides basic facts about Probability Theory, these courses are also supposed to give an introduction into Mathematical Statistics. Thus, the original main intention for the German version was to write a book that helps those students understand Probability Theory better. But soon the book turned out to also be useful as introduction for students in other fields, e.g. in mathematics, physics, and so on. Thus we decided, in order to make the book applicable for a broader audience, to provide a translation in the English language. 

During numerous years of teaching I learned the following: 

- Probabilistic questions are usually easy to formulate, generally have a tight relation to everyday problems, and therefore attract the interest of the audience. Every student knows the phenomena that occur when one rolls a die, plays cards, tosses a coin, or plays a lottery. Thus, an initial interest in Probability Theory exists. 

- In contrast, after a short time many students have very serious difficulties with understanding the presented topics. Consequently, a common opinion among students is that Probability Theory is a very complicated topic, causing a lot of problems and troubles. 

Surely there exist several reasons for the bad image of Probability Theory among students. But, as we believe, the most important one is as follows. In Probability Theory, the type of problems and questions considered, as well as the way of thinking, differs considerably from the problems, questions, and thinking in other fields of mathematics, i.e., from fields with which the students became acquainted before attending a probability course. For example, in Calculus a function has a well-described domain of definition; mostly it is defined by a concrete formula, has certain properties as continuity, differentiability, and so on. A function is something very concrete which can be made vivid by drawing its graph. In contrast, in Probability Theory functions are mostly investigated as random variables. They are defined on a completely unimportant, nonspecified sample space, and they generally do not possess a concrete formula for their definition. It may even happen that only the existence of a function (random variable) is known. The only property of a random variable which really matters is 

**VIII** Preface 

the distribution of its values. This and many other similar techniques make the whole theory something mysterious and not completely comprehensible. 

Considering this observation, we organized the book in a way that tries to make probabilistic problems more understandable and that puts the focus more onto explanations of the definitions, notations, and results. The tools we use to do this are examples; we present at least one before a new definition, in order to motivate it, followed by more examples after the definition to make it comprehensible. Here we act upon the maxim expressed by Einstein’s quote[1] : 

## **Example isn’t another way to teach, it is the only way to teach.** 

Presenting the basic results and methods in Probability Theory _without_ using results, facts, and notations from Measure Theory is, in our opinion, as difficult as to square the circle. Either one restricts oneself to discrete probability measures and random variables or one has to be unprecise. There is no other choice! In some places, it is possible to avoid the use of measure theoretic facts, such as the Lebesgue integral, or the existence of infinite product measures, and so on, but the price is high.[2] Of course, I also struggled with the problem of missing facts from Measure Theory while writing this book. Therefore, I tried to include some ideas and some results about _3_ -fields, measures, and integrals, hoping that a few readers become interested and want to learn more about Measure Theory. For those, we refer to the books [Coh13], [Dud02], or [Bil12] as good sources. 

In this context, let us make some remark about the verification of the presented results. Whenever it was possible, we tried to prove the stated results. Times have changed; when I was a student, every theorem presented in a mathematical lecture was proved – really every one. Facts and results without proof were doubtful and soon forgotten. And a tricky and elegant proof is sometimes more impressive than the proven result (at least to us). Hopefully, some readers will like some of the proofs in this book as much as we did. 

One of most used applications of Probability Theory is Mathematical Statistics. When I met former students of mine, I often asked them which kind of mathematics they are mainly using now in their daily work. The overwhelming majority of them answered that one of their main fields of mathematical work is statistical problems. Therefore, we decided to include an introductory chapter about Mathematical Statistics. Nowadays, due to the existence of good and fast statistical programs, it is very easy to analyze data, to evaluate confidence regions, or to test a given hypotheses. But do those who use these programs also always know what they are doing? Since 

> **1** See http://www.alberteinsteinsite.com/quotes/einsteinquotes.html 

> **2** For example, several years ago, to avoid the use of the Lebesgue integral, I introduced the expected value of a random variable as a Riemann integral via its distribution function. This is mathematically correct, but at the end almost no students understood what the expected value really is. Try to prove that the expected value is linear using this approach! 

Preface **IX** 

we doubt that this is so, we stressed the focus in this chapter to the question of why the main statistical methods work and on what mathematical background they rest. We also investigate how precise statistical decisions are and what kinds of errors may occur. 

The organization of this book differs a little bit from those in many other firstcourse books about Probability Theory. Having Measure Theory in the back of our minds causes us to think that probability measures are the most important ingredient of Probability Theory; random variables come in second. On the contrary, many other authors go exactly the other way. They start with random variables, and probability measures then occur as their distribution on their range spaces (mostly R). In this case, a standard normal probability measure does not exist, only a standard normal distributed random variable. Both approaches have their advantages and disadvantages, but as we said, for us the probability measures are interesting in their own right, and therefore we start with them in Chapter 1, followed by random variables in Section 3. 

The book also contains some facts and results that are more advanced and usually not part of an introductory course in Probability Theory. Such topics are, for example, the investigation of product measures, order statistics, and so on. We have assigned those more involved sections with a star. They may be skipped at a first reading without loss in the following chapters. 

At the end of each chapter, one finds a collection of some problems related to the contents of the section. Here we restricted ourselves to a few problems in the actual task; the solutions of these problems are helpful to the understanding of the presented topics. The problems are mainly taken from our collection of homeworks and exams during the past years. For those who want to work with more problems we refer to many books, as e.g. [GS01a], [Gha05], [Pao06], or [Ros14], which contain a huge collection of probabilistic problems, ranging from easy to difficult, from natural to artificial, from interesting to boring. 

Finally I want to express my thanks to those who supported my work at the translation and revision of the present book. Many students at the University of Delaware helped me to improve my English and to correct wrong phrases and wrong expressions. To mention all of them is impossible. But among them were a few students who read whole chapters and, without them, the book would have never been finished (or readable). In particular I want to mention Emily Wagner and Spencer Walker. They both did really a great job. Many thanks! Let me also express my gratitude to Colleen McInerney, Rachel Austin, Daniel Atadan, and Quentin Dubroff, all students in Delaware and attending my classes for some time. They also read whole sections of the book and corrected my broken English. Finally, my thanks go to Professor Anne Leucht from the Technical University in Braunschweig (Germany); her field of work is Mathematical Statistics,and her hints and remarks about Chapter 8 in this book were important to me. 

**X** Preface 

And last but not least I want to thank the Department of Mathematical Sciences at the University of Delaware for the excellent working conditions after my retirement in Germany. 

Newark, Delaware, June 6, 2016 

Werner Linde 

## **Contents** 

|**1**|**Probabilities**<br>**1**||||
|---|---|---|---|---|
|1.1|Probability Spaces<br>**1**||||
|1.1.1|Sample Spaces<br>**1**||||
|1.1.2|_3_-Fields of Events<br>**2**||||
|1.1.3|Probability Measures<br>**5**||||
|1.2|Basic Properties of Probability Measures|||**9**|
|1.3|Discrete Probability Measures|**13**|||
|1.4|Special Discrete Probability Measures|||**18**|
|1.4.1|Dirac Measure<br>**18**||||
|1.4.2|Uniform Distribution on a Finite Set||**18**||
|1.4.3|Binomial Distribution<br>**22**||||
|1.4.4|Multinomial Distribution<br>**24**||||
|1.4.5|Poisson Distribution<br>**27**||||
|1.4.6|Hypergeometric Distribution|**29**|||
|1.4.7|Geometric Distribution<br>**33**||||
|1.4.8|Negative Binomial Distribution||**35**||
|1.5|Continuous Probability Measures||**39**||
|1.6|Special Continuous Distributions||**43**||
|1.6.1|Uniform Distribution on an Interval||**43**||
|1.6.2|Normal Distribution<br>**46**||||
|1.6.3|Gamma Distribution<br>**48**||||
|1.6.4|Exponential Distribution<br>**51**||||
|1.6.5|Erlang Distribution<br>**52**||||
|1.6.6|Chi-Squared Distribution<br>**53**||||
|1.6.7|Beta Distribution<br>**54**||||
|1.6.8|Cauchy Distribution<br>**56**||||
|1.7|Distribution Function<br>**57**||||
|1.8|Multivariate Continuous Distributions|||**64**|
|1.8.1|Multivariate Density Functions|**64**|||
|1.8.2|Multivariate Uniform Distribution||**66**||
|1.9|⋆Products of Probability Spaces||**71**||
|1.9.1|Product_3_-Fields and Measures||**71**||
|1.9.2|Product Measures: Discrete Case||**74**||
|1.9.3|Product Measures: Continuous Case|||**76**|
|1.10|Problems<br>**79**||||
|**2**|**Conditional Probabilities and Independence**|||**86**|
|2.1|Conditional Probabilities<br>**86**||||
|2.2|Independence of Events<br>**94**||||
|2.3|Problems<br>**101**||||



**XII** Contents 

|**3**|**Random Variables and Their Distribution**||**105**|||
|---|---|---|---|---|---|
|3.1|Transformation of Random Values<br>**105**|||||
|3.2|Probability Distribution of a Random Variable|||**107**||
|3.3|Special Distributed Random Variables||**117**|||
|3.4|Random Vectors<br>**119**|||||
|3.5|Joint and Marginal Distributions<br>**120**|||||
|3.5.1|Marginal Distributions: Discrete Case||**123**|||
|3.5.2|Marginal Distributions: Continuous Case||**128**|||
|3.6|Independence of Random Variables|**131**||||
|3.6.1|Independence of Discrete Random Variables|||**134**||
|3.6.2|Independence of Continuous Random Variables|||**138**||
|3.7|⋆Order Statistics<br>**141**|||||
|3.8|Problems<br>**146**|||||
|**4**|**Operations on Random Variables**<br>**149**|||||
|4.1|Mappings of Random Variables<br>**149**|||||
|4.2|Linear Transformations<br>**154**|||||
|4.3|Coin Tossing versus Uniform Distribution||**157**|||
|4.3.1|Binary Fractions<br>**157**|||||
|4.3.2|Binary Fractions of Random Numbers||**160**|||
|4.3.3|Random Numbers Generated by Coin Tossing|||**162**||
|4.4|Simulation of Random Variables<br>**164**|||||
|4.5|Addition of Random Variables<br>**169**|||||
|4.5.1|Sums of Discrete Random Variables|**171**||||
|4.5.2|Sums of Continuous Random Variables||**175**|||
|4.6|Sums of Certain Random Variables|**177**||||
|4.7|Products and Quotients of Random Variables|||**189**||
|4.7.1|Student’s_t_-Distribution<br>**192**|||||
|4.7.2|_F_-Distribution<br>**194**|||||
|4.8|Problems<br>**196**|||||
|**5**|**Expected Value, Variance, and Covariance**||**200**|||
|5.1|Expected Value<br>**200**|||||
|5.1.1|Expected Value of Discrete Random Variables|||**200**||
|5.1.2|Expected Value of Certain Discrete Random|||||
||Variables<br>**203**|||||
|5.1.3|Expected Value of Continuous Random|Variables|||**208**|
|5.1.4|Expected Value of Certain Continuous|Random||||
||Variables<br>**211**|||||
|5.1.5|Properties of the Expected Value<br>**215**|||||
|5.2|Variance<br>**222**|||||
|5.2.1|Higher Moments of Random Variables||**222**|||
|5.2.2|Variance of Random Variables<br>**226**|||||



Contents **XIII** 

|5.2.3|Variance of Certain Random Variables|Variance of Certain Random Variables|Variance of Certain Random Variables||**229**||
|---|---|---|---|---|---|---|
|5.3|Covariance and Correlation|**233**|||||
|5.3.1|Covariance<br>**233**||||||
|5.3.2|Correlation Coeffcient<br>**240**||||||
|5.4|Problems<br>**243**||||||
|**6**|**Normally Distributed Random Vectors**||||**248**||
|6.1|Representation and Density|**248**|||||
|6.2|Expected Value and Covariance|Matrix|||**256**||
|6.3|Problems<br>**262**||||||
|**7**|**Limit Theorems**<br>**264**||||||
|7.1|Laws of Large Numbers<br>**264**||||||
|7.1.1|Chebyshev’s Inequality<br>**264**||||||
|7.1.2|⋆Infnite Sequences of Independent|||Random|||
||Variables<br>**267**||||||
|7.1.3|⋆Borel–Cantelli Lemma<br>**270**||||||
|7.1.4|Weak Law of Large Numbers||**276**||||
|7.1.5|Strong Law of Large Numbers||**278**||||
|7.2|Central Limit Theorem<br>**283**||||||
|7.3|Problems<br>**298**||||||
|**8**|**Mathematical Statistics**<br>**301**||||||
|8.1|Statistical Models<br>**301**||||||
|8.1.1|Nonparametric Statistical Models|||**301**|||
|8.1.2|Parametric Statistical Models||**305**||||
|8.2|Statistical Hypothesis Testing||**307**||||
|8.2.1|Hypotheses and Tests<br>**307**||||||
|8.2.2|Power Function and Signifcance||Tests||**310**||
|8.3|Tests for Binomial Distributed Populations|||||**315**|
|8.4|Tests for Normally Distributed Populations|||||**319**|
|8.4.1|Fisher’s Theorem<br>**320**||||||
|8.4.2|Quantiles<br>**323**||||||
|8.4.3|_Z_-Tests or Gauss Tests<br>**326**||||||
|8.4.4|_t_-Tests<br>**328**||||||
|8.4.5|_7_**2**-Tests for the Variance<br>**330**||||||
|8.4.6|Two-Sample_Z_-Tests<br>**332**||||||
|8.4.7|Two-Sample_t_-Tests<br>**334**||||||
|8.4.8|_F_-Tests<br>**336**||||||
|8.5|Point Estimators<br>**337**||||||
|8.5.1|Maximum Likelihood Estimation||**338**||||
|8.5.2|Unbiased Estimators<br>**346**||||||
|8.5.3|Risk Function<br>**351**||||||



**XIV** Contents 

8.6 Confidence Regions and Intervals **355** 8.7 Problems **362 A Appendix 365** A.1 Notations **365** A.2 Elements of Set Theory **365** A.3 Combinatorics **367** A.3.1 Binomial Coefficients **367** A.3.2 Drawing Balls out of an Urn **373** A.3.3 Multinomial Coefficients **376** A.4 Vectors and Matrices **379** A.5 Some Analytic Tools **382** 

**Bibliography 389 Index 391** 

## **1 Probabilities** 

## **1.1 Probability Spaces** 

The basic concern of Probability Theory is to model experiments involving randomness, that is, experiments with nondetermined outcome, shortly called **random experiments** . The Russian mathematician A.N. Kolmogorov established the modern Probability Theory in 1933 by publishing his book (cf. [Kol33]) _Grundbegriffe der Wahrscheinlichkeitsrechnung_ . In it, he postulated the following: 

Random experiments are described by probability spaces (K, A, P) 

The triple (K, A, P) comprises a **sample space** K, a _3_ **-field** A **of events** , and a mapping P from A to [0, 1], called **probability measure** or **probability distribution** . Let us now explain the three different components of a probability space in detail. We start with the sample space. 

## **1.1.1 Sample Spaces** 

**Definition 1.1.1.** The sample space K is a nonempty set that contains (at least) all possible outcomes of the random experiment. 

**Remark 1.1.2.** Due to mathematical reasons sometimes it can be useful to choose K larger than necessary. It is only important that the sample space contains **all** possible results. 

**Example 1.1.3.** When rolling a die one time the natural choice for the sample space is K = {1, _. . ._ , 6}. However, it would also be possible to take K = {1, 2, _. . ._ } or even K = R. In contrast, K = {1, _. . ._ , 5} is not suitable for the description of the experiment. 

**Example 1.1.4.** Roll a die until the number “6” shows up for the first time. Record the number of necessary rolls until the first appearance of “6.” The suitable sample space in this case is K = {1, 2, _. . ._ }. Any finite set {1, 2, _. . ._ , _N_ } is not appropriate because, even if we choose _N_ very large, we can never be 100% sure that the first “6” really appears during the first _N_ rolls. 

**Example 1.1.5.** A light bulb is switched on at time zero and burns for a certain period of time. At some random time _t_ > 0 it burns out. To describe this experiment we have to take into account all possible times _t_ > 0. Therefore, a natural choice for the sample space in this case is K = (0, ∞), or, if we do not exclude that the bulb is defective from the very beginning, then K = [0, ∞). 

**2** 1 Probabilities 

Subsets of the sample space K are called **events** . In other words, the powerset P(K) is the collection of all possible events. For example, when we roll a die once there are 2[6] = 64 possible events, as, for example, 

**==> picture [291 x 18] intentionally omitted <==**

Among all events there are some of special interest, the so-called **elementary events** . These are events containing exactly one element. In Example 1.1.3 the elementary events are 

**==> picture [126 x 10] intentionally omitted <==**

**Remark 1.1.6.** Never confuse the elementary events with the points that they contain. Look at Example 1.1.3. There we have 6 ∈ K and for the generated elementary event holds {6} ∈P(K). 

Let _A_ ⊆ K be an event. After executing the random experiment one observes a result _9_ ∈ K. Then two cases are possible. 

1. The outcome _9_ belongs to _A_ . In this case we say that the event _A_ **occurred** . 

2. If _9_ is not in _A_ , that is, if _9_ ∈ _A[c]_ , then the event _A_ did _A_ **not occur** . 

**Example 1.1.7.** Roll a die once and let _A_ = {2, 4}. Say the outcome was number “6.” Then _A_ did not occur. But, if we obtained number “2,” then _A_ occurred. 

**Example 1.1.8.** In Example 1.1.5 the occurrence of an event _A_ = [ _T_ , ∞) tells us that the light bulb burned out after time _T_ or, in other words, at time _T_ it still shone. 

Let us formulate some easy **rules** for the occurrence of events. 

1. By the choice of the sample space the event K always occurs. Therefore, K is also called the **certain** event. 

2. The empty set never occurs. Thus it is called the **impossible** event. 

3. An event _A_ occurs if and only if the complementary event _A[c]_ does not, and vice versa, _A_ does not occur if and only if _A[c]_ does. 

4. If _A_ and _B_ are two events, then _A_ ∪ _B_ occurs if at least one of the two sets occurs. Hereby we do not exclude that _A_ and _B_ may both occur. 

5. The event _A_ ∩ _B_ occurs if and only if _A_ and _B_ both occur. 

## **1.1.2** _**3**_ **-Fields of Events** 

The basic aim of Probability Theory is to assign to each event _A_ a number P( _A_ ) in [0, 1], which describes the likelihood of its occurrence. If the occurrence of an event _A_ is very likely, then P( _A_ ) should be close to 1 while P( _A_ ) close to zero suggests that the appearance of _A_ is very unlikely. The mapping _A_ ↦ P( _A_ ) must possess certain natural 

1.1 Probability Spaces **3** 

properties. Unfortunately, by mathematical reason it is not always possible to assign to each event _A_ a number P( _A_ ) such that _A_ ↦ P( _A_ ) has the desired properties. The solution is ingenious and and one of the key observations in Kolmogorov’s approach: one chooses a subset A ⊆P(K) such that P( _A_ ) is only defined for _A_ ∈A. If _A_ ∉A, then P( _A_ ) does not exist. Of course, A should be chosen as large as possible and, moreover, at least “ordinary” sets should belong to A. 

The collection A of events has to satisfy some algebraic conditions. More precisely, the following properties are supposed. 

**Definition 1.1.9.** A collection A of subsets of K is called _3_ **-field** if 

(1) ø ∈A, 

(2) if _A_ ∈A then _A[c]_ ∈A, and (3) for countably many _A_ 1, _A_ 2, _. . ._ in A follows[�][∞] _j_ =1 _[A][j]_[∈A][.] 

Let us verify some easy properties of _3_ -fields. 

**Proposition 1.1.10.** _Let_ A _be a 3-field of subsets of_ K _. Then the following are valid:_ 

- (i) K ∈A _._ 

(ii) _If A_ 1, _. . ._ , _An are finitely many sets in_ A _, then_[�] _[n] j_ =1 _[A][j]_[∈A] _[.]_ 

(iii) _If A_ 1, _A_ 2, _. . . belong to_ A _, then so does_[�][∞] _j_ =1 _[A][j][.]_ (iv) _Whenever A_ 1, _. . ._ , _An_ ∈A _, then_[�] _[n] j_ =1 _[A][j]_[∈A] _[.]_ 

**Proof:** Assertion (i) is a direct consequence of ø ∈A combined with property (2) of _3_ -fields. 

To verify (ii) let _A_ 1, _. . ._ , _An_ be in A. Set _An_ +1 = _An_ +2 = ⋅⋅⋅ = ø. Then for all _j_ = 1, 2, _. . ._ we have _Aj_ ∈A and by property (3) of _3_ -fields also[�][∞] _j_ =1 _[A][j]_[∈A][. But note that][ �][∞] _j_ =1 _[A][j]_[=] � _nj_ =1 _[A][j]_[, hence (ii) is valid.] 

To prove (iii) we first observe that _Aj_ ∈A yields _A[c] j_[∈A][, hence][ �][∞] _j_ =1 _[A][c] j_[∈A][. Another] application of (2) implies ��∞ _j_ =1 _[A][c] j_ � _c_ ∈A. De Morgan’s rule asserts 

**==> picture [75 x 29] intentionally omitted <==**

which completes the proof of (iii). 

Assertion (iv) may be derived from an application of (ii) to the complementary sets as we did in the proof of (iii). Or use the method in the proof of (ii), but this time we choose _An_ +1 = _An_ +2 = ⋅⋅⋅ = K. ∎ 

**Corollary 1.1.11.** _If sets A and B belong to a 3-field_ A _, then so do A_ ∪ _B, A_ ∩ _B, A_ \ _B, and A_ B _B._ 

**4** 1 Probabilities 

The easiest examples of _3_ -fields are either A = {ø, K} or A = P(K). However, the former _3_ -field is much too small for applications while the latter one is generally too big, at least if the sample space is uncountably infinite. We will shortly indicate how one constructs suitable _3_ -fields in the case of “large” sample spaces as, for example, R or R _[n]_ . 

**Proposition 1.1.12.** _Let_ C _be an arbitrary nonempty collection of subsets of_ K _. Then there is a 3-field_ A _possessing the following properties:_ 

1. _It holds_ C ⊆A _or, verbally, each set C_ ∈C _belongs to the 3-field_ A _._ 

2. _The 3-field_ A _is the smallest one possessing this property. That is, whenever_ A[′] _is another 3-field with_ C ⊆A[′] _, then_ A ⊆A[′] _._ 

**Proof:** Let I be the collection of all _3_ -fields A[′] on K for which C ⊆A[′] , that is, 

**==> picture [174 x 10] intentionally omitted <==**

The collection I is nonempty because it contains at least one element, namely the powerset of K. Of course, P(K) is a _3_ -field and C ⊆P(K) by trivial reason, hence P(K) ∈ I. 

Next define A by 

**==> picture [172 x 22] intentionally omitted <==**

It is not difficult to prove that A is a _3_ -field with C ⊆A. Indeed, if _C_ ∈C, then _C_ ∈A[′] for all A[′] ∈ I, hence by construction of A we get _C_ ∈A. 

Furthermore, A is also the smallest _3_ -field containing C. To see this, take an ar˜ bitrary _3_ -field A[˜] containing C. Then A[˜] ∈ I, which implies A ⊆ A because A is the intersection over all _3_ -fields in I. This completes the proof. ∎ 

**Definition 1.1.13.** Let C be an arbitrary nonempty collection of subsets of K. The ~~smallest~~ ~~_3_ -feld containing C is called the~~ ~~_3_~~ ~~**-feld generated by** C. It is denoted~~ by _3_ (C). 

**Remark 1.1.14.** _3_ (C) is characterized by the three following properties: 

1. _3_ (C) is a _3_ -field. 

2. C ⊆ _3_ (C). 

3. If C ⊆A[′] for some _3_ -field A[′] , then _3_ (C) ⊆A[′] . 

1.1 Probability Spaces **5** 

**Definition 1.1.15.** Let C ⊆P(R) be the collection of all finite closed intervals in R, that is, 

**==> picture [116 x 10] intentionally omitted <==**

The _3_ -field generated by C is denoted by B(R) and is called **Borel** _3_ **-field** . If _B_ ∈ B(R), then it is said to be a **Borel set** . 

**Remark 1.1.16.** By construction every closed interval in R is a Borel set. Furthermore, the properties of _3_ -fields also imply that complements of such intervals, their countable unions, and intersections are Borel sets. One might believe that all subsets of R are Borel sets. This is not the case; for the construction of a non-Borel set we refer to [Gha05], Example 1.21, or [Dud02], pages 105–108. 

**Remark 1.1.17.** There exist many other systems of subsets in R generating B(R). Let us only mention two of them: 

**==> picture [199 x 9] intentionally omitted <==**

## **1.1.3 Probability Measures** 

The occurrence of an event in a random experiment is not completely haphazardly. Although we are not able to predict the outcome of the next trial, the occurrence or nonoccurrence of an event follows certain rules. Some events are more likely to occur, others less. The degree of likelihood of an event _A_ is described by a number P( _A_ ), called the probability of the occurrence of _A_ (in short, probability of _A_ ). The most common scale for probabilities is 0 ≤ P( _A_ ) ≤ 1, where the larger P( _A_ ) is the more likely is its occurrence. One could also think of other scales as 0 ≤ P( _A_ ) ≤ 100. In fact, this is even quite often used; in this sense a chance of 50% equals a probability of 1/2. 

What does it mean that an event _A_ has probability P( _A_ )? For example, what does it tell us that an event occurs with probability 1/2? Does this mean a half-occurrence of _A_ ? Surely not. 

To answer this question we have to assume that we execute an experiment not only once[1] but several, say _n_ , times. Thereby we have to ensure that the conditions 

> **1** It does not make sense to speak of the probability of an event that can be executed only once. For example, it is (mathematically) absurd to ask for the probability that the Eiffel Tower will be in Paris for yet another 100 years. 

**6** 1 Probabilities 

of the experiment do not change and that the single results do not depend on each other. Let 

**==> picture [172 x 10] intentionally omitted <==**

The quantity _an_ ( _A_ ) is called **absolute frequency** of the occurrence of _A_ in _n_ trials. Observe that _an_ ( _A_ ) is a random number with 0 ≤ _an_ ( _A_ ) ≤ _n_ . Next we set 

**==> picture [203 x 22] intentionally omitted <==**

and name it **relative frequency** of the occurrence of _A_ in _n_ trials. This number is random as well, but now 0 ≤ _rn_ ( _A_ ) ≤ 1. 

It is somehow intuitively clear[2] that these relative frequencies converge to a (nonrandom) number as _n_ →∞. And this limit is exactly the desired probability of the occurrence of the event _A_ . Let us express this in a different way: say we execute an experiment _n_ times for some large _n_ . Then, on average, we will observe _n_ ⋅ P( _A_ ) the occurrence of _A_ . For example, when rolling a fair die many times, an even number will be given approximately half the cases. 

   - Which natural properties of _A_ ↦ P( _A_ ) may be deduced from lim _n_ →∞ _rn_ ( _A_ ) = P( _A_ )? 

1. Since 0 ≤ _rn_ ( _A_ ) ≤ 1, we conclude 0 ≤ P( _A_ ) ≤ 1. 

2. Because of _rn_ (K) = 1 for each _n_ ≥ 1 we get P(K) = 1. 

3. The property _rn_ (ø) = 0 yields P(ø) = 0. 

4. Let _A_ and _B_ be two disjoint events. Then _rn_ ( _A_ ∪ _B_ ) = _rn_ ( _A_ ) + _rn_ ( _B_ ), hence the limits should satisfy a similar relation, that is, 

**==> picture [214 x 10] intentionally omitted <==**

**Definition 1.1.18.** A mapping P fulfilling eq. (1.2) for disjoint _A_ and _B_ is called **finitely additive** . 

**Remark 1.1.19.** Applying eq. (1.2) successively leads to the following. If _A_ 1, _. . ._ , _An_ are disjoint, then 

**==> picture [92 x 30] intentionally omitted <==**

Finite additivity is a very useful property of probabilities, and in the case of finite sample spaces, it completely suffices to build a fruitful theory. But as soon as the sample space is infinite it is too weak. To see this let us come back to Example 1.1.4. 

**2** We will discuss this question more precisely in Section 7.1. 

**7** 

1.1 Probability Spaces 

Assume we want to evaluate the probability of the event _A_ = {2, 4, 6, _. . ._ }, that is, the first “6” appears at an even number of trials. Then we have to split _A_ into (infinitely) many disjoint events {2}, {4}, _. . ._ . The finite additivity of P does not suffice to get P( _A_ ) = P({2})+ P({4})+ ⋅⋅⋅ . In order to evaluate P( _A_ ) in this way we need the following stronger property of P. 

**Definition 1.1.20.** A mapping P is said to be _3_ **-additive** provided that for countably many disjoint _A_ 1, _A_ 2, _. . ._ in K we get 

**==> picture [86 x 29] intentionally omitted <==**

Let us summarize what we have until now: a mapping P assigning each event its probability should possess the following natural properties: 

1. For all _A_ holds 0 ≤ P( _A_ ) ≤ 1. 

2. We have P(ø) = 0 and P(K) = 1. 

3. The mapping P has to be _3_ -additive. 

Thus, given a sample space K, we look for a function P defined on P(K) satisfying the previous properties. But, as already mentioned, if K is uncountable, for example, K = _R_ , then only very special[3] P with these properties exist. 

To overcome these difficulties, in such cases we have to restrict P to a _3_ -field A ⊆P(K). 

**Definition 1.1.21.** Let K be a sample space and let A be a _3_ -field of subsets of K. A function P : A → [0, 1] is called **probability measure** or **probability distribution** on (K, A) if 

1. P(ø) = 0 and P(K) = 1. 

~~2. P is~~ ~~_3_ -additive, that is, for each sequence of disjoint sets~~ ~~_A_~~ _j_ ~~∈A,~~ ~~_j_ = 1, 2,~~ ~~_. . ._ ,~~ follows 

**==> picture [202 x 29] intentionally omitted <==**

**Remark 1.1.22.** Note that the left-hand side of eq. (1.3) is well-defined. Indeed, since A is a _3_ -field, _Aj_ ∈A implies[�][∞] _j_ =1 _[A][j]_[∈A][ as well.] 

Now we are in a position to define probability spaces in the exact way. 

> **3** Discrete ones as we will investigate in Section 1.3. 

**8** 1 Probabilities 

**Definition 1.1.23.** A **probability space** is a triple (K, A, P), where K is a sample ~~space, A denotes a~~ ~~_3_ -feld consisting of subsets of K and P : A → [0, 1] is a~~ probability measure. 

**Remark 1.1.24.** Given _A_ ∈A, the number P( _A_ ) describes its probability or, more precisely, its probability of occurrence. Subsets _A_ of K with _A_ ∉A do **not** possess a probability. 

Let us demonstrate a simple example on how to construct a probability space for a given random experiment. Several other examples will follow soon. 

**Example 1.1.25.** We ask for a probability space that describes rolling a fair die one time. Of course, K = {1, _. . ._ , 6} and A = P(K). The mapping P : P(K) → [0, 1] is given by 

**==> picture [127 x 22] intentionally omitted <==**

Recall that #( _A_ ) denotes the cardinality of the set _A_ . 

**Remark 1.1.26.** Suppose we want to find a model for some concrete random experiment. How do we do this? In most cases the sample space is immediately determined by the results we will expect. If the question about K is settled, the choice of the _3_ -field depends on the size of the sample space. Is K finite or countably finite, then we may choose A = P(K). If K = R or even R _[n]_ , we take the corresponding Borel _3_ -fields. The challenging task is the determination of the probability measure P. Here the following approaches are possible. 

1. **Theoretically considerations** lead quite often to the determination of P. For example, since the faces of a fair die are all equally likely, this already describes P completely. Similar arguments can be used for certain games or also for lotteries. 

2. If theoretical considerations are neither possible nor available then **statistically investigations** may help. This approach is based on the fact that the relative frequencies _rn_ ( _A_ ) converge to P( _A_ ). Thus, one executes _n_ trials of the experiment and records the relative frequency of the occurrence of _A_ . For example, one may question _n_ randomly chosen persons or one does _n_ independent measurements of the same item. Then _rn_ ( _A_ ) may be used to approximate the value of P( _A_ ). 

3. Sometimes also **subjective or experience-based** approaches can be used to find approximative probabilities. These may be erroneous, but maybe they give some hint for the correct distribution. For example, if a new product is on the market, the distribution of its lifetime is not yet known. At the beginning one uses data of an already existing similar product. After some time data about the new product become available, the probabilities can be determined more accurately. 

**9** 

1.2 Basic Properties of Probability Measures 

## **1.2 Basic Properties of Probability Measures** 

Probability measures obey many useful properties. Let us summarize the most important ones in the next proposition. 

**Proposition 1.2.1.** _Let_ (K, A, P) _be a probability space. Then the following are valid._ 

- (1) P _is also finitely additive._ 

- (2) _If A_ , _B_ ∈A _satisfy A_ ⊆ _B, then_ P( _B_ \ _A_ ) = P( _B_ ) – P( _A_ ) _._ 

- (3) _We have_ P( _A[c]_ ) = 1 – P( _A_ ) _for A_ ∈A _._ 

- (4) _Probability measures are_ _**monotone** , that is, if A_ ⊆ _B for some A_ , _B_ ∈A _, then_ P( _A_ ) ≤ P( _B_ ) _._ 

- (5) _Probability measures are_ _**subadditive** , that is, for all (not necessarily disjoint) events Aj_ ∈A _follows_[4] 

**==> picture [210 x 29] intentionally omitted <==**

- (6) _Probability measures are_ _**continuous from below** , that is, whenever Aj_ ∈A _satisfy A_ 1 ⊆ _A_ 2 ⊆⋅⋅⋅ _, then_ 

**==> picture [94 x 29] intentionally omitted <==**

- (7) _In a similar way each probability measure is_ _**continuous from above** : if Aj_ ∈A _satisfy A_ 1 ⊇ _A_ 2 ⊇⋅⋅⋅ _, then_ 

**==> picture [94 x 29] intentionally omitted <==**

**Proof:** To prove (1) choose disjoint _A_ 1, _. . ._ , _An_ in A and set _An_ +1 = _An_ +2 = ⋅⋅⋅ = ø. Then _A_ 1, _A_ 2, _. . ._ are infinitely many disjoint events in A, hence the _3_ -additivity of P implies 

**==> picture [92 x 30] intentionally omitted <==**

Observe that[�][∞] _j_ =1 _[A][j]_[=][�] _[n] j_ =1 _[A][j]_[and][P][(] _[A][j]_[)][=][0][if] _[j]_[>] _[n]_[,][so][the][previous][equation] reduces to 

**==> picture [91 x 29] intentionally omitted <==**

and P is finitely additive. 

- **4** Estimate (1.4) is also known as Boole’s inequality. 

**10** 1 Probabilities 

To prove (2) write _B_ = _A_ ∪ ( _B_ \ _A_ ) and observe that this is a disjoint decomposition of _B_ . Hence, by the finite additivity of P we obtain 

**==> picture [90 x 10] intentionally omitted <==**

Relocating P( _A_ ) to the left-hand side proves (2). An application of (2) to K and _A_ leads to 

**==> picture [168 x 11] intentionally omitted <==**

which proves (3). 

The monotonicity is an easy consequence of (2). Indeed, 

**==> picture [102 x 11] intentionally omitted <==**

implies P( _B_ ) ≥ P( _A_ ). 

To prove inequality (1.4) choose arbitrary _A_ 1, _A_ 2, _. . ._ in A. Set _B_ 1 := _A_ 1 and, if _j_ ≥ 2, then 

**==> picture [110 x 11] intentionally omitted <==**

Then _B_ 1, _B_ 2, _. . ._ are disjoint subsets in A with[�][∞] _j_ =1 _[B][j]_[=][�][∞] _j_ =1 _[A][j]_[. Furthermore, by the] construction holds _Bj_ ⊆ _Aj_ , hence P( _Bj_ ) ≤ _P_ ( _Aj_ ). An application of all these properties yields 

**==> picture [188 x 29] intentionally omitted <==**

Thus (5) is proved. 

Let us turn now to the continuity from below. Choose _A_ 1, _A_ 2, _. . ._ in A satisfying _A_ 1 ⊆ _A_ 2 ⊆⋅⋅⋅ . With _A_ 0 := ø set 

**==> picture [118 x 9] intentionally omitted <==**

The _Bk_ s are disjoint and, moreover,[�][∞] _k_ =1 _[B][k]_ =[�][∞] _j_ =1 _[A][j]_[.][Furthermore,][because][of] _Ak_ –1 ⊆ _Ak_ from (2) we get P( _Bk_ ) = P( _Ak_ ) – P( _Ak_ –1). When putting this all together, it follows 

**==> picture [216 x 89] intentionally omitted <==**

where we used P( _A_ 0) = P(ø) = 0. This proves the continuity from below. 

**11** 

1.2 Basic Properties of Probability Measures 

Thus it remains to prove (7). To this end choose _Aj_ ∈A with _A_ 1 ⊇ _A_ 2 ⊇⋅⋅⋅ . Then the complementary sets satisfy _A[c]_ 1[⊆] _[A][c]_ 2[⊆⋅⋅⋅][.][The][continuity][from][below][lets][us] conclude that 

**==> picture [287 x 29] intentionally omitted <==**

But 

**==> picture [196 x 29] intentionally omitted <==**

and plugging this into eq. (1.5) gives 

**==> picture [91 x 29] intentionally omitted <==**

as asserted. 

∎ 

**Remark 1.2.2.** Property (2) becomes false without the assumption _A_ ⊆ _B_ . But since _B_ \ _A_ = _B_ \( _A_ ∩ _B_ ) and _A_ ∩ _B_ ⊆ _B_ , we always have 

**==> picture [227 x 10] intentionally omitted <==**

Another useful property of probability measures is as follows. 

**Proposition 1.2.3.** _Let_ (K, A, P) _be a probability space. Then for all A_ 1, _A_ 2 ∈A _it follows_ 

**==> picture [255 x 10] intentionally omitted <==**

**Proof:** Write the union of the two sets as 

**==> picture [116 x 11] intentionally omitted <==**

and note that the two sets on the right-hand side are disjoint. Because of _A_ 1 ∩ _A_ 2 ⊆ _A_ 2 property (2) of Proposition 1.2.1 applies and leads to 

**==> picture [270 x 10] intentionally omitted <==**

This completes the proof. 

∎ 

**12** 1 Probabilities 

Given _A_ 1, _A_ 2, _A_ 3 ∈A an application of the previous proposition to _A_ 1 and _A_ 2 ∪ _A_ 3 implies 

**==> picture [254 x 10] intentionally omitted <==**

Another application of eq. (1.7) to the second and to the third term in the right-hand sum proves the following result. 

**Proposition 1.2.4.** _Let_ (K, A, P) _be a probability space and let A_ 1, _A_ 2 _, and A_ 3 _be in_ A _. Then_ 

**==> picture [238 x 26] intentionally omitted <==**

**Remark 1.2.5.** A generalization of Propositions 1.2.3 and 1.2.4 from 2 or 3 to an arbitrary number of sets can be found in Problem 1.5. It is the so-called inclusion–exclusion formula. 

First, let us explain an easy example of how the properties of probability measures apply. 

**Example 1.2.6.** Let (K, A, P) be a probability space. Suppose two events _A_ and _B_ in A satisfy 

**==> picture [194 x 10] intentionally omitted <==**

Which probabilities do _A_ ∪ _B_ , _A_ \ _B_ , _A[c]_ ∪ _B[c]_ , and _A[c]_ ∩ _B_ possess? 

_Answer:_ An application of Proposition 1.2.4 gives 

**==> picture [227 x 9] intentionally omitted <==**

Furthermore, by eq. (1.6) follows 

**==> picture [173 x 10] intentionally omitted <==**

Finally, by De Morgan’s rules and another application of eq. (1.6) we get 

P( _A[c]_ ∪ _B[c]_ ) = 1 – P( _A_ ∩ _B_ ) = 0.8 and P( _A[c]_ ∩ _B_ ) = P( _B_ \ _A_ ) = P( _B_ ) – P( _A_ ∩ _B_ ) = 0.2 . 

In summary, say one has to take two exams _A_ and _B_ . The probability of passing exam _A_ is 0.5, the probability of passing _B_ equals 0.4, and to pass both is 0.2. Then with probability 0.7 one passes at least one of the exams, with 0.3 exam _A_ , but not _B_ , with 0.8 one fails at least once, and, finally, the probability to pass _B_ but not _A_ is 0.2. 

**13** 

1.3 Discrete Probability Measures 

## **1.3 Discrete Probability Measures** 

We start with the investigation of **finite** sample spaces. They describe random experiments where only finitely many different results may occur, as, for example, rolling a die _n_ times, tossing a coin finitely often, and so on. Suppose the sample space contains _N_ different elements. Then we may enumerate these elements as follows: 

**==> picture [76 x 9] intentionally omitted <==**

As _3_ -field we choose A = P(K). Given an arbitrary probability measure P : P(K) → R set 

**==> picture [233 x 12] intentionally omitted <==**

In this way we assign to each probability measure P numbers _p_ 1, _. . ._ , _pN_ . Which properties do they possess? The answer to this question gives the following proposition. 

**Proposition 1.3.1.** _If_ P _is a probability measure on_ P(K) _, then the numbers pj defined by eq._ (1.8) _satisfy_ 

**==> picture [232 x 31] intentionally omitted <==**

**Proof:** The first property is an immediate consequence of P( _A_ ) ≥ 0 for all _A_ ⊆ K. The second property of the _pj_ s follows by 

**==> picture [264 x 31] intentionally omitted <==**

**Conclusion:** Each probability measure P generates a sequence ( _pj_ ) _[N] j_ =1[of real numbers] satisfying the properties (1.9). Moreover, if _A_ ⊆ K, then we have 

**==> picture [208 x 25] intentionally omitted <==**

In particular, the assignment P → ( _pj_ ) _[N] j_ =1[is one-to-one.] Property (1.10) is an easy consequence of _A_ =[�] { _j_ : _9j_ ∈ _A_ }[{] _[9][j]_[}. Furthermore, it tells us] that P is uniquely determined by the _pj_ s. Note that two probability measures P1 and P2 on (K, A) coincide if P1( _A_ ) = P2( _A_ ) for all _A_ ∈A. 

Now let us look at the reverse question. Suppose we are given an **arbitrary** sequence ( _pj_ ) _[N] j_ =1[of real numbers satisfying the conditions (1.9).] 

**14** 1 Probabilities 

**Proposition 1.3.2.** _Define_ P _on_ P(K) _by_ 

**==> picture [208 x 25] intentionally omitted <==**

_Then_ P _is a probability measure satisfying_ P({ _9j_ }) = _pj for all j_ ≤ _n._ 

**Proof:** P has values in [0, 1] and P(K) = 1 by[�] _[N] j_ =1 _[p][j]_[=][1. Since the summation over] the empty set equals zero, P(ø) = 0. 

Thus it remains to be shown that P is _3_ -additive. Take disjoint subsets _A_ 1, _A_ 2, _. . ._ of K. Since K is finite, there are at most finitely many of the _Aj_ s nonempty. Say, for simplicity, these are the first _n_ sets _A_ 1, _. . ._ , _An_ . Then we get 

**==> picture [222 x 69] intentionally omitted <==**

hence P is _3_ -additive. 

By the construction P({ _9j_ }) = _pj_ , which completes the proof. ∎ 

**Summary:** If K = { _9_ 1, _. . ._ , _9N_ }, then probability measures P on P(K) can be identified with sequences ( _pj_ ) _[N] j_ =1[satisfying conditions (1.9).] 

�Probability measures P on P(K)� ⇐⇒ �Sequences ( _pj_ ) _[N] j_ =1[with (1.9)] � 

Hereby the assignment from the left- to the right-hand side goes via _pj_ = P({ _9j_ }) while in the other direction P is given by eq. (1.11). 

**Example 1.3.3.** Assume K = {1, 2, 3}. Then each probability measure P on P(K) is uniquely determined by the three numbers _p_ 1 = P({1}), _p_ 2 = P({2}), and _p_ 3 = P({3}). These numbers satisfy _p_ 1, _p_ 2, _p_ 3 ≥ 0 and _p_ 1 + _p_ 2 + _p_ 3 = 1. Conversely, any three numbers _p_ 1, _p_ 2, and _p_ 3 with these properties generate a probability measure on P(K) via (1.11). For example, if _A_ = {1, 3}, then P( _A_ ) = _p_ 1 + _p_ 3. 

Next we treat **countably infinite** sample spaces, that is, K = { _9_ 1, _9_ 2, _. . ._ }. Also here we may take P(K) as _3_ -field and as in the case of finite sample spaces, given a probability measure P on P(K), we set 

**==> picture [108 x 11] intentionally omitted <==**

**15** 

1.3 Discrete Probability Measures 

Then ( _pj_ )[∞] _j_ =1[obeys the following properties:] 

**==> picture [235 x 29] intentionally omitted <==**

The proof is the same as in the finite case. The only difference is that here we have to use the _3_ -additivity of P because this time K =[�][∞] _j_ =1[{] _[9][j]_[}. By the same argument follows] for _A_ ⊆ K that 

**==> picture [76 x 25] intentionally omitted <==**

Hence, again the _pj_ s determine P completely. 

Conversely, let ( _pj_ )[∞] _j_ =1[be][an] **[arbitrary]**[sequence][of][real][numbers][with][proper-] ties (1.12). 

**Proposition 1.3.4.** _The mapping_ P _defined by_ 

**==> picture [212 x 25] intentionally omitted <==**

_is a probability measure on_ P(K) _with_ P({ _9j_ }) = _pj,_ 1 ≤ _j_ < ∞ _._ 

**Proof:** The proof is analogous to Proposition 1.3.2 with one important exception. In the case #(K) < ∞ we used that there are at most finitely many disjoint nonempty subsets. This is no longer valid. Thus a different argument is needed. 

Given disjoint subsets _A_ 1, _A_ 2, _. . ._ in K set 

**==> picture [83 x 11] intentionally omitted <==**

Then _Ik_ ∩ _Il_ = ø if _k_ /= _l_ , 

**==> picture [168 x 32] intentionally omitted <==**

where _I_ =[�][∞] _k_ =1 _[I][k]_[.] Since _pj_ ≥ 0, Remark A.5.6 applies and leads to 

**==> picture [178 x 31] intentionally omitted <==**

Thus P is _3_ -additive. 

The equality P({ _9j_ }) = _pj_ , 1 ≤ _j_ < ∞, is again a direct consequence of the definition of P. ∎ 

∎ 

**16** 1 Probabilities 

**Summary:** If K = { _9_ 1, _9_ 2, _. . ._ }, then probability measures P on P(K) can be identified with (infinite) sequences ( _pj_ )[∞] _j_ =1[possessing the properties (1.12).] 

**==> picture [308 x 18] intentionally omitted <==**

Again, the assignment from the left-hand to the right-hand side goes via _pj_ = P({ _9j_ }) while the other direction rests upon eq. (1.13). 

**Example 1.3.5.** For K = N and _j_ ≥ 1 let _pj_ = 2[–] _[j]_ . These _pj_ s satisfy conditions (1.12) (check this!). The generated probability measure P on P(N) is then given by 

**==> picture [61 x 27] intentionally omitted <==**

For example, if _A_ = {2, 4, 6, _. . ._ } then we get 

**==> picture [168 x 29] intentionally omitted <==**

**Example 1.3.6.** Let K = Z\{0}, that is, K = {1, –1, 2, –2, _. . ._ }. With _c_ > 0 specified later on assume 

**==> picture [72 x 19] intentionally omitted <==**

The number _c_ > 0 has to be chosen so that the conditions (1.12) are satisfied, hence it has to satisfy 

**==> picture [110 x 29] intentionally omitted <==**

But as is well known[5] 

**==> picture [54 x 28] intentionally omitted <==**

3 which implies _c_ = _0_[2][. Thus][ P][ on][ P][(][K][) is uniquely described by] 

**==> picture [116 x 21] intentionally omitted <==**

> **5** We refer to [Mor16], where one can find an easy proof of this fact. The problem to compute the value of the sum is known as “Basel problem.” The first solution was found in 1734 by Leonhard Euler. Note that[�] _k_ ≥1[1/] _[k]_[2][=] _[ &]_[(2) with Riemann’s] _[ &]_[-function.] 

**17** 

1.3 Discrete Probability Measures 

For example, if _A_ = N, then 

**==> picture [128 x 27] intentionally omitted <==**

Or if _A_ = {2, 4, 6, _. . ._ }, it follows 

**==> picture [142 x 28] intentionally omitted <==**

For later purposes we want to combine the two cases of finite and countably infinite sample spaces and thereby introduce a slight generalization. 

Let K be an arbitrary sample space. A probability measure P is said to be **discrete** if there is an at most countably infinite set _D_ ⊆ K (i.e., either _D_ is finite or countably infinite) such that P( _D_ ) = 1. Then for _A_ ⊆ K follows 

**==> picture [120 x 22] intentionally omitted <==**

Since P( _D[c]_ ) = 0, this says that P is **concentrated** on _D_ . Of course, all previous results for finite or countably infinite sample space carry over to this more general setting. 

Discrete probability measures P are concentrated on an at most countably infinite set _D_ . They are uniquely determined by the values P({ _9_ }), where _9_ ∈ _D_ . 

Of course, if the sample space is either finite or countably infinite, then **all** probability measures on this space are discrete. Nondiscrete probability measures will be introduced and investigated in Section 1.5 

**Example 1.3.7.** We once more model the one-time rolling of a die, but now we take as sample space K = R. Define P({ _9_ }) = 6[1][if] _[ 9]_[=][1,] _[. . .]_[, 6 and][ P][({] _[9]_[})][=][0 otherwise. If] _D_ = {1, _. . ._ , 6}, then P( _D_ ) = 1, hence P is discrete. Given _A_ ⊆ R, it follows 

**==> picture [70 x 21] intentionally omitted <==**

For example, we have P([–2, 2]) = 3[1][or][ P][([3,][ ∞][)) =] 3[2][.] 

**18** 1 Probabilities 

## **1.4 Special Discrete Probability Measures** 

## **1.4.1 Dirac Measure** 

The simplest discrete probability measure is the one concentrated at a single point. That is, there exists an _9_ 0 ∈ K such that P({ _9_ 0}) = 1. This probability measure is denoted by _$9_ 0 . Consequently, for each _A_ ∈P(K) one has 

**==> picture [219 x 30] intentionally omitted <==**

**Definition 1.4.1.** The probability measure _$9_ 0 defined by eq. (1.14) is called **Dirac measure** or **point measure** at _9_ 0 . 

Which random experiment does (K, P(K), _$9_ 0 ) model? It describes the experiment where with probability one the value _9_ 0 occurs. Thus, in fact it is a deterministic experiment, not random. 

Dirac measures are useful tools to represent general discrete probability measures. Assume P is concentrated on _D_ = { _9_ 1, _9_ 2, _. . ._ } and let _pj_ = P({ _9j_ }). Then we may write 

**==> picture [203 x 29] intentionally omitted <==**

Conversely, if a measure P is represented as in eq. (1.15) with certain _9j_ ∈ K and numbers _pj_ ≥ 0,[�][∞] _j_ =1 _[p][j]_[= 1, then][ P][ is discrete with][ P][(] _[D]_[) = 1, where] _[ D]_[ = {] _[9]_[1][,] _[ 9]_[2][,] _[. . .]_[ }.] 

## **1.4.2 Uniform Distribution on a Finite Set** 

The sample space is finite, say K = { _9_ 1, _. . ._ , _9N_ }, and we assume that all elementary events are equally likely, that is, 

**==> picture [104 x 9] intentionally omitted <==**

A typical example is a fair die, where K = {1, _. . ._ , 6}. 

Since 1 = P(K) =[�] _[N] j_ =1[P][({] _[9][j]_[})][we][immediately][get][P][({] _[9][j]_[})][=][1/] _[N]_[for][all] _[j]_[≤] _[N]_[.][If] _A_ ⊆ K, an application of eq. (1.11) leads to 

**==> picture [217 x 23] intentionally omitted <==**

**19** 

1.4 Special Discrete Probability Measures 

**Definition 1.4.2.** The probability measure P defined by eq. (1.16) is called **uniform distribution** or **Laplace distribution** on the finite set K. 

The following formula may be helpful for remembrance: 

**==> picture [160 x 23] intentionally omitted <==**

**Example 1.4.3.** In a lottery, 6 numbers are chosen out of 49 and each number appears only once. What is the probability that the chosen numbers are exactly the six ones on my lottery coupon? 

_Answer:_ Let us give two different approaches to answer this question. Approach 1: We record the chosen numbers in the order they show up. As a sample space we may take 

**==> picture [217 x 11] intentionally omitted <==**

Then the number of possible cases is 

**==> picture [150 x 21] intentionally omitted <==**

Let _A_ be the event that the numbers on my lottery coupon appear. Which cardinality does _A_ possess? 

Say, for simplicity, in our coupon are the numbers 1, 2, _. . ._ , 6. Then it is favorable for _A_ if these numbers appear in this order. But it is also favorable if (2, 1, 3, _. . ._ , 6) shows up, that is, any permutation of 1, _. . ._ , 6 is favorable. Hence #( _A_ ) = 6! which leads to[6] 

**==> picture [170 x 25] intentionally omitted <==**

Approach 2: We assume that the chosen numbers are already ordered by their size (as they are published in a newspaper). In this case our sample space is 

**==> picture [180 x 10] intentionally omitted <==**

> **6** To get an impression about the size of this number assume we buy lottery coupons with all possible choices of the six numbers. If each coupon is 0.5 mm thick, then all coupons together have a size of 6.992 km, which is about 4.3 miles. And in this row of 4.3 miles there exists exactly one coupon with the six numbers chosen in the lottery. 

**20** 1 Probabilities 

and now 

**==> picture [56 x 23] intentionally omitted <==**

Why? Any set of six different numbers may be written exactly in one way in increasing order and thus, to choose six ordered numbers is exactly the same as to choose a (nonordered) set of six numbers. And there are �496 � possibilities to choose six numbers. In this setting we have #( _A_ ) = 1, thus also here we get 

**==> picture [52 x 26] intentionally omitted <==**

**Example 1.4.4.** A fair coin is labeled with “0” and “1.” Toss it _n_ times and record the sequence of 0s and 1s in the order of their appearance. Thus, 

**==> picture [166 x 10] intentionally omitted <==**

and #(K) = 2 _[n]_ . The coin is assumed to be fair, hence each sequence of 0s and 1s is equally likely. Therefore, whenever _A_ ⊆ K, then 

**==> picture [54 x 21] intentionally omitted <==**

Take, for example, the event _A_ where for some fixed _i_ ≤ _n_ the _i_ th toss equals “0,” that is, 

**==> picture [114 x 10] intentionally omitted <==**

Then #( _A_ ) = 2 _[n]_[–1] leads to the (not surprising) result 

**==> picture [70 x 22] intentionally omitted <==**

Or let _A_ occur if we observe for some given _k_ ≤ _n_ exactly _k_ times the number “1.” Then #( _A_ ) = � _nk_ � and we get 

**==> picture [70 x 24] intentionally omitted <==**

**Example 1.4.5.** We have _k_ particles that we distribute randomly into _n_ boxes. All possible distributions of the particles are assumed to be equally likely. How do we get P( _A_ ) for a given event _A_ ? 

_Answer:_ In this formulation the question is not asked correctly because we did not fix when two distributions of particles coincide. 

**21** 

1.4 Special Discrete Probability Measures 

Let us illustrate this problem in the case of two particles and two boxes. If the particles are **not distinguishable (anonymous)** then there are three different ways to distribute the particles into the two boxes. Thus, assuming that all distributions are equally likely, each elementary event has probability 1/3. 

On the other hand, if the particles are **distinguishable** , that is, they carry names, then there exist four different ways of distributing them (check this!), hence each elementary event has probability 1/4. 

Let us answer the above question in the two cases (distinguishable and anonymous) separately. 

_Distinguishable particles:_ Here we may enumerate the particles from 1 to _k_ and each distribution of particles is uniquely described by a sequence ( _a_ 1, _. . ._ , _ak_ ), where _aj_ ∈ {1, _. . ._ , _n_ }. For example, _a_ 1 = 3 means that particle one is in box 3. Hence, a suitable sample space is 

**==> picture [124 x 10] intentionally omitted <==**

Since #(K) = _n[k]_ for events _A_ ⊆ K follows 

**==> picture [55 x 22] intentionally omitted <==**

_Anonymous particles:_ We record how many of the _k_ particles are in box 1, how many are in box 2 up to box _n_ . Thus as sample space we may choose 

**==> picture [216 x 12] intentionally omitted <==**

The sequence ( _k_ 1, _. . ._ , _kn_ ) occurs if box 1 contains _k_ 1 particles, box 2 contains _k_ 2, and so on. From the results in case 3 of Section A.3.2 we derive 

Hence, if _A_ ⊆ K, then 

**==> picture [124 x 78] intentionally omitted <==**

**Summary:** If we distribute _k_ particles and assume that **all partitions are equally likely**[7] , then in the case of distinguishable or of anonymous particles 

**==> picture [173 x 23] intentionally omitted <==**

respectively. 

> **7** Compare Example 1.4.16 and the following remark. 

**22** 1 Probabilities 

Let us evaluate P( _A_ ) for some concrete event _A_ in both cases. Suppose _k_ ≤ _n_ and select _k_ of the _n_ boxes. Set 

**==> picture [294 x 11] intentionally omitted <==**

To simplify the notation assume that the first _k_ boxes have been chosen. The general case is treated in a similar way. Then in the “distinguishable case” the event _A_ occurs if and only if for some permutation _0_ ∈ _Sk_ the sequence ( _0_ (1), _. . ._ , _0_ ( _k_ ), 0 _. . ._ , 0) appears. Thus #( _A_ ) = _k_ ! and 

**==> picture [197 x 22] intentionally omitted <==**

In the “anonymous case” it follows #( _A_ ) = 1 (why?). Hence here we obtain 

**==> picture [214 x 24] intentionally omitted <==**

_Additional question:_ For _k_ ≤ _n_ define _B_ by 

_B_ := {Each of the _n_ boxes contains at most 1 particle} 

## Find P( _B_ ) in both cases. 

_Answer:_ The event _B_ is the (disjoint) union of the following events: the _k_ particles are distributed in a given collection of _k_ boxes. The probability of this event was calculated in eqs. (1.18) and (1.19), respectively. Since there are � _nk_ � possibilities to choose _k_ boxes of the _n_ we get P( _B_ ) = � _nk_ �P( _A_ ) with _A_ as defined by (1.17), that is, 

**==> picture [188 x 55] intentionally omitted <==**

respectively. 

## **1.4.3 Binomial Distribution** 

The sample space is K = {0, 1, _. . ._ , _n_ } for some _n_ ≥ 1 and _p_ is a real number with 0 ≤ _p_ ≤ 1. 

**Proposition 1.4.6.** _There exists a unique probability measure Bn_ , _p on_ P(K) _satisfying_ 

**==> picture [264 x 24] intentionally omitted <==**

**23** 

1.4 Special Discrete Probability Measures 

**Proof:** In order to use Proposition 1.3.2 we have to verify _Bn_ , _p_ ({ _k_ }) ≥ 0 and � _nk_ =0 _[B][n]_[,] _[p]_[({] _[k]_[}) = 1. The first property is obvious because of 0][ ≤] _[p]_[ ≤][1 and 0][ ≤][1 –] _[ p]_[ ≤][1.] To prove the second one we apply the binomial theorem (Proposition A.3.7) with _a_ = _p_ and with _b_ = 1 – _p_ . This leads to 

**==> picture [221 x 28] intentionally omitted <==**

Hence the assertion follows by Proposition 1.3.2 with _pk_ = _Bn_ , _p_ ({ _k_ }), _k_ = 0, _. . ._ , _n_ . ∎ 

**Definition 1.4.7.** The probability measure _Bn_ , _p_ defined by eq. (1.20) is called **binomial distribution** with parameters _n_ and _p_ . 

**Remark 1.4.8.** Observe that _Bn_ , _p_ acts as follows. If _A_ ⊆ {0, _. . ._ , _n_ }, then 

**==> picture [125 x 27] intentionally omitted <==**

Furthermore, for _p_ = 1/2 we get 

**==> picture [82 x 24] intentionally omitted <==**

As we saw in Example 1.4.4 this probability describes the _k_ -fold occurrence of “1” when tossing a fair coin _n_ times. 

Which random experiment describes the binomial distribution? To answer this question let us first look at the case _n_ = 1. Here we have K = {0, 1} with 

**==> picture [152 x 11] intentionally omitted <==**

If we identify “0” with **failure** and “1” with **success** , then the binomial distribution describes an experiment where either success or failure may occur, and the success probability is _p_ . Now we execute the same experiment _n_ times and every time we may observe either failure or success. If we have _k_ times success, then there are � _nk_ � ways to obtain these _k_ successes during the _n_ trials. The probability for success is _p_ and for failure 1 – _p_ . By the independence of the single trials, the probability for the sequence is _p[k]_ (1 – _p_ ) _[n]_[–] _[k]_ . By multiplying this probability with the number of different positions of successes we finally arrive at � _nk_ � _p[k]_ (1 – _p_ ) _[n]_[–] _[k]_ , the value of _Bn_ , _p_ ({ _k_ }). 

**Summary:** The binomial distribution describes the following experiment. We execute _n_ times independently the same experiment where each time either success or failure 

**24** 1 Probabilities 

may appear. The **success probability** is _p_ . Then _Bn_ , _p_ ({ _k_ }) is the probability **to observe exactly** _k_ **times success** or, equivalently, _n_ – _k_ times failure. 

**Example 1.4.9.** An exam consists of 100 problems where each of the question may be answered either with “yes” or “no.” To pass the exam at least 60 questions have to be answered correctly. Let _p_ be the probability to answer a single question correctly. How big has _p_ to be in order to pass the exam with a probability greater than 75% ? 

_Answer:_ The number _p_ has to be chosen such that the following estimate is satisfied: 

**==> picture [129 x 29] intentionally omitted <==**

Numerical calculations show that this is valid if and only if _p_ ≥ 0.62739. 

**Example 1.4.10.** In an auditorium there are _N_ students. Find the probability that at least two of them have their birthday on April 1. 

_Answer:_ We do not take leap years into account and assume that there are no twins among the students. Finally, we make the (probably unrealistic) assumption that all days of a year are equally likely as birthdays. Say success occurs if a student has birthday on April 1. Under the above assumptions the success probability is 1/365. Hence the number of students having birthday on April 1 is binomially distributed with parameters _N_ and _p_ = 1/365. We ask for the probability of _A_ = {2, 3, _. . ._ , _N_ }. This may be evaluated by 

**==> picture [250 x 59] intentionally omitted <==**

For example, _N_ = 500 this probability is approximately 0.397895. 

## **1.4.4 Multinomial Distribution** 

Given natural numbers _n_ and _m_ , the sample space for the multinomial distribution is[8] 

**==> picture [186 x 11] intentionally omitted <==**

With certain non-negative real numbers _p_ 1, _. . ._ , _pm_ satisfying _p_ 1 + ⋅⋅⋅ + _pm_ = 1 set 

**==> picture [321 x 23] intentionally omitted <==**

**8** By case 3 in Section A.3.2 the cardinality of K is � _n_ + _mn_ –1�. 

**25** 

1.4 Special Discrete Probability Measures 

Recall that the multinomial coefficients appearing in eq. (1.21) were defined in eq. (A.15) as 

**==> picture [119 x 24] intentionally omitted <==**

The next result shows that eq. (1.21) defines a probability measure. 

**Proposition 1.4.11.** _There is a unique probability measure_ P _on_ P(K) _such that_ (1.21) _holds for all_ ( _k_ 1, _. . ._ , _km_ ) ∈ K _._ 

**Proof:** An application of the multinomial theorem (Proposition A.3.18) implies 

**==> picture [266 x 49] intentionally omitted <==**

Since P({( _k_ 1, _. . ._ , _km_ )}) ≥ 0 the assertion follows by Proposition 1.3.2. 

∎ 

In view of the preceding proposition, the following definition is justified. 

**Definition 1.4.12.** The probability measure P defined by eq. (1.21) is called **multinomial distribution** with parameters _n_ , _m_ , and _p_ 1, _. . ._ , _pm_ . 

**Remark 1.4.13.** Sometimes it is useful to regard the multinomial distribution on the larger sample space K = N _[m]_ 0[.][In][this][case][we][have][to][modify][eq.][(1.21)][slightly][as] follows: 

**==> picture [251 x 30] intentionally omitted <==**

Which random experiment does the multinomial distribution describe? To answer this question let us recall the model for the binomial distribution. In an urn are balls of two different colors, say white and red. The proportion of the white balls is _p_ , hence 1 – _p_ of the red ones. If we choose _n_ balls with replacement, then _Bn_ , _p_ ({ _k_ }) is the probability to observe exactly _k_ white balls. 

What happens if in the urn are balls of more than two different colors, say of _m_ ones, and the proportions of the colored balls are _p_ 1, _. . ._ , _pm_ with _p_ 1 + ⋅⋅⋅ + _pm_ = 1? 

As in the model for the binomial distribution we choose _n_ balls with replacement. Given integers _kj_ ≥ 0 one asks now for the probability of the following event: balls of color 1 showed up _k_ 1 times, those of color 2 _k_ 2 times, and so on. Of course, this 

**26** 1 Probabilities 

probability is zero whenever _k_ 1 + ⋅⋅⋅ + _km_ /= _n_ . But if the sum is _n_ , then _p[k]_ 1[1][⋅⋅⋅] _[p] m[k][m]_[is the] probability for _kj_ balls of color _j_ in some fixed order. There are � _k_ 1, _...n_ , _km_ � ways to order the balls without changing the frequency of the colors. Thus the desired probability equals � _k_ 1, _...n_ , _km_ � _p[k]_ 1[1] ⋅⋅⋅ _p[k] m[m]_[.] 

**Summary:** Suppose in an experiment are _m_ different results possible (e.g., _m_ colors) and assume that each time the _j_ th result occurs with probability _pj_ . If we execute the experiment _n_ times, then the multinomial distribution describes the probability of the following event: the first result occurs _k_ 1 times, the second _k_ 2 times, and so on. 

**Remark 1.4.14.** If _m_ = 2, then _p_ 2 = 1 – _p_ 1 as well as � _k_ 1 _n_ , _k_ 2� = � _k_ 1, _nn_ – _k_ 1� = � _kn_ 1�. Consequently, in this case the multinomial distribution coincides with the binomial distribution _Bn_ , _p_ 1 . 

**Remark 1.4.15.** Suppose that all _m_ possible different outcomes of the experiment are equally likely, that is, we have 

**==> picture [84 x 21] intentionally omitted <==**

Under this assumption it follows 

**==> picture [294 x 24] intentionally omitted <==**

**Example 1.4.16.** Suppose we have _m_ boxes _B_ 1, _. . ._ , _Bm_ and _n_ particles that we place successively into these boxes. Thereby _pj_ is the probability to place a single particle into box _Bj_ . What is the probability that after distributing all _n_ particles there are _k_ 1 particles in the first box, _k_ 2 in the second up to _km_ in the last one? 

_Answer:_ This probability is given by formula (1.21), that is, 

**==> picture [328 x 23] intentionally omitted <==**

Suppose now _n_ ≤ _m_ and that all boxes are chosen with probability 1/ _m_ . Find the probability that each of the first _n_ boxes _B_ 1, _. . ._ , _Bn_ contains exactly one particle. _Answer:_ By eq. (1.22) follows 

**==> picture [290 x 35] intentionally omitted <==**

**Remark 1.4.17.** From a different point of view we investigated the last problem already in Example 1.4.5. But why do we get in eq. (1.23) the same answer as in the case of distinguishable particles although the _n_ distributed ones are anonymous? 

**27** 

1.4 Special Discrete Probability Measures 

_Answer:_ The crucial point is that we assumed in the anonymous case that all partitions of the particles are equally likely. And this is not valid when distributing the particles successively. To see this, assume _n_ = _m_ = 2. Then there exist three different ways to distribute the particles, but they have different probabilities. 

**==> picture [208 x 21] intentionally omitted <==**

Thus, although the distributed particles are not distinguishable, they get names due to the successive distribution (first particle, second particle, etc.). 

**Example 1.4.18.** Six people randomly enter a train with three coaches. Each person chooses his wagon independently of the others and all coaches are equally likely to be chosen. Find the probability that there are two people in each coach. 

_Answer:_ We have _m_ = 3, _n_ = 6, and _p_ 1 = _p_ 2 = _p_ 3 = 3[1][. Hence the probability we are] looking for is 

**==> picture [237 x 24] intentionally omitted <==**

**Example 1.4.19.** In a country are 40% of the cars gray, 20% are black, and 10% are red. The remaining cars have different colors. Now we observe by random 10 cars. What is the probability to see two gray cars, four black, and one red? 

_Answer:_ By assumption _m_ = 4 (gray, black, red, and others), _p_ 1 = 2/5, _p_ 2 = 1/5, _p_ 3 = 1/10, and _p_ 4 = 3/10. Thus the probability of the vector (2, 4, 1, 3) is given by 

**==> picture [276 x 40] intentionally omitted <==**

## **1.4.5 Poisson Distribution** 

The sample space for this distribution is N0 = {0, 1, 2, _. . ._ }. Furthermore, _+_ > 0 is a given parameter. 

**Proposition 1.4.20.** _There exists a unique probability measure Pois+ on_ P(N0) _such that_ 

**==> picture [234 x 23] intentionally omitted <==**

**Proof:** Because of e[–] _[+]_ > 0 follows Pois _+_ ({ _k_ }) > 0. Thus it suffices to verify 

**==> picture [60 x 28] intentionally omitted <==**

**28** 1 Probabilities 

But this is a direct consequence of 

**==> picture [247 x 29] intentionally omitted <==**

**Definition 1.4.21.** The probability measure Pois _+_ on P(N0) satisfying eq. (1.24) is called **Poisson distribution** with parameter _+_ > 0. 

The Poisson distribution describes experiments where the number of trials is big, but the single success probability is small. More precisely, the following limit theorem holds. 

**Proposition 1.4.22 (Poisson’s limit theorem).** _Let_ ( _pn_ )[∞] _n_ =1 _[be][a][sequence][of][numbers] with_ 0 < _pn_ ≤ 1 _and_ 

**==> picture [52 x 13] intentionally omitted <==**

_for some +_ > 0 _. Then for all k_ ∈ N0 _follows_ 

**==> picture [110 x 15] intentionally omitted <==**

## **Proof:** Write 

**==> picture [273 x 89] intentionally omitted <==**

and investigate the behavior of the different parts of the last equation separately. Each of the fractions in the bracket tends to 1, hence the whole bracket tends to 1. By assumption we have _n pn_ → _+_ , thus, lim _n_ →∞( _n pn_ ) _[k]_ = _+[k]_ . Moreover, since _n pn_ → _+_ with _+_ > 0 we get _pn_ → 0, which implies lim _n_ →∞(1 – _pn_ )[–] _[k]_ = 1. 

Thus, it remains to determine the behavior of (1 – _pn_ ) _[n]_ as _n_ →∞. Proposition A.5.1 asserts that if a sequence of real numbers ( _xn_ ) _n_ ≥1 converges to _x_ ∈ R, then 

**==> picture [83 x 20] intentionally omitted <==**

**29** 

1.4 Special Discrete Probability Measures 

Setting _xn_ := – _n pn_ by assumption _xn_ → – _+_ , hence 

**==> picture [149 x 20] intentionally omitted <==**

If we combine all the different parts, then this completes the proof by 

**==> picture [252 x 20] intentionally omitted <==**

The previous theorem allows two **conclusions** . 

- (1) Whenever _n_ is large and _p_ is small, without hesitation one may replace _Bn_ , _p_ by Pois _+_ , where _+_ = _n p_ . In this way one avoids the (sometimes) difficult evaluation of the binomial coefficients. 

**Example 1.4.23.** In Example 1.4.10 we found the probability that among _N_ students there are at least two having their birthday on April 1. We then used the binomial distribution with parameters _N_ and _p_ = 1/365. Hence the approximating Poisson distribution has parameter _+_ = _N_ /365 and the corresponding probability is given by 

**==> picture [227 x 24] intentionally omitted <==**

If again _N_ = 500, hence _+_ = 500/365, the approximative probability equals 0.397719. Compare this value with the “precise” probability 0.397895 obtained in Example 1.4.10. 

- (2) Poisson’s limit theorem explains why the Poisson distribution describes experiments with many trials and small success probability. For example, if we look for a model for the number of car accidents per year, then the Poisson distribution is a good choice. There are many cars, but the probability[9] that a single driver is involved in an accident is quite small. 

Later on we will investigate other examples where the Poisson distribution appears in a natural way. 

## **1.4.6 Hypergeometric Distribution** 

Among _N_ delivered machines are _M_ defective. One chooses _n_ of the _N_ machines randomly and checks them. What is the probability to observe _m_ defective machines in the sample of size _n_ ? 

- **9** To call it “success” probability in this case is perhaps not quite appropriate. 

**30** 1 Probabilities 

_N_ First note that there are � _n_ � ways to choose _n_ machines for checking. In order to observe _m_ defective ones these have to be taken from the _M_ defective. The remaining _n_ – _m_ machines are nondefective, hence they must be chosen from the _N_ – _M_ nondefective ones. There are � _Mm_ � ways to take the defective machines and � _Nn_ –– _mM_ � possibilities for the nondefective ones. 

Thus the following approach describes this experiment: 

**==> picture [255 x 29] intentionally omitted <==**

Recall that in Section A.3.1 we agreed that � _nk_ � = 0 whenever _k_ > _n_ . This turns out be useful in the definition of _HN_ , _M_ , _n_ . For example, if _m_ > _M_ , then the probability to observe _m_ defective machines is of course zero. 

We want to prove now that eq. (1.25) defines a probability measure. 

**Proposition 1.4.24.** _There exists a unique probability measure HN_ , _M_ , _n on the powerset of_ {0, _. . ._ , _n_ } _satisfying eq._ (1.25) _._ 

**Proof:** Vandermonde’s identity (cf. Proposition A.3.8) asserts that for all _k_ , _m_ , and _n_ in N0 

**==> picture [230 x 31] intentionally omitted <==**

Now replace _n_ by _M_ , next _m_ by _N_ – _M_ , then _k_ by _n_ , and, finally, _j_ by _m_ . Doing so eq. (1.26) leads to 

**==> picture [110 x 28] intentionally omitted <==**

But this implies 

**==> picture [240 x 28] intentionally omitted <==**

Clearly, _HN_ , _M_ , _n_ ({ _m_ } ≥ 0, which completes the proof by virtue of Proposition 1.41. ∎ 

**Definition 1.4.25.** The probability measure _HN_ , _M_ , _n_ defined by eq. (1.25) is called **hypergeometric distribution** with parameters _N_ , _M_ , and _n_ . 

**31** 

1.4 Special Discrete Probability Measures 

**Example 1.4.26.** A retailer gets a delivery of 100 machines; 10 of them are defective. He chooses by random eight machines and tests them. Find the probability that two or more of the tested machines are defective. 

_Answer:_ The desired probability is 

**==> picture [99 x 29] intentionally omitted <==**

**Remark 1.4.27.** In the daily practice the reversed question is more important. The size _N_ of the delivery is known and, of course, also the size of the tested sample. The number _M_ of defective machines is unknown. Now suppose we observed _m_ defective machines among the _n_ tested. Does this (random) number _m_ lead to some information about the number _M_ of defective machines in the delivery? We will investigate this problem in Proposition 8.5.15. 

**Example 1.4.28.** In a pond are 200 fish. One day the owner of the pond catches 20 fish, marks them, and puts them back into the pond. After a while the owner catches once more 20 fish. Find the probability that among these fish there is exactly one marked. _Answer:_ We have _N_ = 200, _M_ = 20, and _n_ = 20. Hence the desired probability is 

**==> picture [146 x 29] intentionally omitted <==**

**Remark 1.4.29.** The previous example is not very realistic because in general the number _N_ of fish is unknown. Known are _M_ and _n_ , the (random) number _m_ was observed. Also here one may ask whether the knowledge of _m_ leads to some information about _N_ . This question will be investigated later in Proposition 8.5.17. 

**Example 1.4.30.** In a lottery 6 numbers are chosen randomly out of 49. Suppose we bought a lottery coupon with six numbers. What is the probability that exactly _k_ , _k_ = 0, _. . ._ , 6, of our numbers appear in the drawing? 

_Answer:_ There are _n_ = 6 numbers randomly chosen out of _N_ = 49. Among the 49 numbers are _M_ = 6 “defective.” These are the six numbers on our coupon, and we ask for the probability that _k_ of the “defective” are among the chosen six. The question is answered by the hypergeometric distribution _H_ 49,6,6, that is, the probability of _k_ correct numbers on our coupon is given by 

**==> picture [157 x 29] intentionally omitted <==**

The numerical values of these probabilities for _k_ = 0, _. . ._ , 6 are 

**32** 1 Probabilities 

|**_k_**|**Probability**|
|---|---|
|0|0.435965|
|1|0.413019|
|2|0.132378|
|3|0.0176504|
|4|0.00096862|
|5|0.0000184499|
|6|7.15112⋅10–8|



**Remark 1.4.31.** Another model for the hypergeometric distribution is as follows: in an urn are _N_ balls, _M_ of them are white, the remaining _N_ – _M_ are red. Choose _n_ balls out of the urn **without replacing** the chosen ones. Then _HN_ , _M_ , _n_ ({ _m_ }) is the probability to observe _m_ white balls among the _n_ chosen. 

If we do the same experiment, but now **replacing** the chosen balls, then this is described by the binomial distribution. The success probability for a white ball is _p_ = _M_ / _N_ , hence now the probability for _m_ white balls is given by 

**==> picture [168 x 25] intentionally omitted <==**

It is intuitively clear that for large _N_ and _M_ (and comparable small _n_ ) the difference between both models (replacing and nonreplacing) is insignificant. Imagine there are 10[6] white and also 10[6] red balls in an urn. Choosing two balls it does not matter a lot whether the first ball was replaced or not. 

The next proposition makes the previous observation more precise. 

**Proposition 1.4.32.** _If_ 0 ≤ _m_ ≤ _n and_ 0 ≤ _p_ ≤ 1 _, then follows_ 

**==> picture [125 x 22] intentionally omitted <==**

**Proof:** Suppose first 0 < _p_ < 1. Then the definition of the hypergeometric distribution yields 

**==> picture [298 x 99] intentionally omitted <==**

**33** 

1.4 Special Discrete Probability Measures 

Note that if either _m_ = 0 or _m_ = _n_ , then the first or the second bracket in eq. (1.27) become 1, thus they do not appear. 

The cases _p_ = 0 and _p_ = 1 have to be treated separately. For example, if _p_ = 0, the fraction in eq. (1.27) converges to zero provided that _m_ ≥ 1. If _m_ = 0, then 

**==> picture [186 x 30] intentionally omitted <==**

The case _p_ = 1 is treated similarly. Hence, the proposition is also valid in the border cases. ∎ 

**Example 1.4.33.** Suppose there are _N_ = 200 balls in an urn, _M_ = 80 of them are white. Choosing _n_ = 10 balls with or without replacement we get the following numerical values. Note that _p_ = _M_ / _N_ = 2/5. 

|_m_|_HN_,_M_,_n_({_m_})|_Bn_,_p_({_m_})|
|---|---|---|
|1|0.0372601|0.0403108|
|2|0.118268|0.120932|
|3|0.217696|0.214991|
|4|0.257321|0.250823|
|5|0.204067|0.200658|
|6|0.10995|0.111477|
|7|0.0397376|0.0424673|
|8|0.00921879|0.0106168|
|9|0.0012395|0.00157286|



## **1.4.7 Geometric Distribution** 

At a first glance the model for the geometric distribution looks as that for the binomial distribution. In each single trial we may observe “0” or “1,” that is, failure or success. Again the success probability is a fixed number _p_ . While in the case of the binomial distribution, we executed a fixed number of trials, now this number is random. More precisely, we execute the experiment until we observe success for the first time. Recorded is the number of necessary trials until this first success shows up. Or, in other words, a number _k_ ≥ 1 occurs if and only if the first _k_ – 1 trials were all failures and the _k_ th one success, that is, we observe the sequence (0, _. . ._ , 0, 1). Since failure appears ~~� �� �~~ _k_ –1 

with probability 1– _p_ and success shows up with probability _p_ , the following approach is plausible: 

**==> picture [238 x 12] intentionally omitted <==**

**Proposition 1.4.34.** _If_ 0 < _p_ < 1 _, then_ (1.28) _defines a probability measure on_ P(N) _._ 

**34** 1 Probabilities 

**Proof:** Because of _p_ (1 – _p_ ) _[k]_[–1] > 0 it suffices to verify[�][∞] _k_ =1 _[G][p]_[({] _[k]_[})][=][1.][Using][the] formula for the sum of a geometric series this follows directly by 

**==> picture [198 x 28] intentionally omitted <==**

Observe that by assumption 1 – _p_ < 1, thus the formula for geometric series applies. ∎ 

**Definition 1.4.35.** The probability measure _Gp_ on P(N) defined by eq. (1.28) is called **geometric distribution** with parameter _p_ . 

If _p_ = 0, then success will never show up, thus, _Gp_ is not a probability measure. On the other hand, for _p_ = 1, success appears with probability one in the first trial, that is, _Gp_ = _$_ 1. Therefore, this case is of no interest. 

**Example 1.4.36.** Given a number _n_ ∈ N, let _An_ = { _k_ ∈ N : _k_ > _n_ }. Find _Gp_ ( _An_ ). 

_Answer:_ We answer this question by two different approaches. 

At first we remark that _An_ occurs if and only if the first occurrence of success shows up strictly after _n_ trials or, equivalently, if and only if the first _n_ trials were all failures. But this event has probability _Bn_ , _p_ ({0}) = (1 – _p_ ) _[n]_ , hence _Gp_ ( _An_ ) = (1 – _p_ ) _[n]_ . 

In the second approach we use eq. (1.28) directly and obtain 

**==> picture [253 x 54] intentionally omitted <==**

**Example 1.4.37.** Roll a die until number “6” occurs for the first time. What is the probability that this happens in roll _k_ ? 

_Answer:_ The success probability is 1/6, hence the probability of first occurrence of “6” in the _k_ th trial is (1/6)(5/6) _[k]_[–1] . 

|_k_|**Probability**|
|---|---|
|1|0.166667|
|2|0.138889|
|3|0.115741|
|⋅|⋅|
|⋅|⋅|
|⋅|⋅|
|12|0.022431|
|13|0.018693|



**35** 

1.4 Special Discrete Probability Measures 

**Example 1.4.38.** Roll a die until the first “6” shows up. What is the probability that this happens at an even number of trials? 

_Answer:_ The first “6” has to appear in the second or fourth or sixth, and so on, trial. Hence, the probability of this event is 

**==> picture [280 x 28] intentionally omitted <==**

**Example 1.4.39.** Play a series of games where _p_ is the chance of winning. Whenever you put _M_ dollars into the pool you get back 2 _M_ dollars if you win. If you lose, then the _M_ dollars are lost. 

Apply the following strategy. After losing double the amount in the pool in the next game. Say you start with $1 and lose, then next time put $2 into the pool, then $4, and so on until you win for the first time. As easily seen, in the _k_ th game the stakes is 2 _[k]_[–1] dollars. 

Suppose for some _k_ ≥ 1 you lost _k_ – 1 games and won the _k_ th one. How much money did you lose? If _k_ = 1, then you lost nothing, while for _k_ ≥ 2 you spent 

**==> picture [124 x 10] intentionally omitted <==**

dollars. Note that 2 _[k]_[–1] – 1 = 0 if _k_ = 1, hence for all _k_ ≥ 1 the total lost is 2 _[k]_[–1] – 1 dollars. On the other hand, if you win the _k_ th game, you gain 2 _[k]_[–1] dollars. Consequently, no matter what the results are, you will always win 2 _[k]_[–1] – (2 _[k]_[–1] – 1) = 1 dollars[10] . 

Let _X_ ( _k_ ) be the amount of money needed in the case that one wins for the first time in the _k_ th game. One needs 1 dollar to play the first game, 1 + 2 = 3 dollars to play the second, until 

**==> picture [116 x 10] intentionally omitted <==**

to play the _k_ th game. Thus, _X_ ( _k_ ) = 2 _[k]_ – 1 and 

**==> picture [268 x 11] intentionally omitted <==**

= In particular, if _p_ 1/2 then this probability equals 2[–] _[k]_ . For example, if one starts the game with 127 = 2[7] – 1 dollars in the pocket, then one goes bankrupt if the first success appears after game 7. The probability for this equals[�][∞] _k_ =8[2][–] _[k]_[= 2][–7][= 0.0078125.] 

## **1.4.8 Negative Binomial Distribution** 

The geometric distribution describes the probability for having the first success in trial _k_ . Given a fixed _n_ ≥ 1 we ask now for the probability that in trial _k_ success appears 

> **10** Starting the first game with _x_ dollars one will always win _x_ dollars no matter what happens. 

**36** 1 Probabilities 

not for the first but for the _n_ th time. Of course, this question makes only sense if _k_ ≥ _n_ . But how to determine this probability for those _k_ ? 

Thus, take _k_ ≥ _n_ and suppose we had success in trial _k_ . When is this the _n_ th one? This is the case if and only if we had _n_ – 1 times success during the first _k_ – 1 trials or, _k_ –1 equivalently, _k_ – _n_ failures. There exist � _k_ – _n_ � possibilities to distribute the _k_ – _n_ failures among the first _k_ – 1 trials. Furthermore, the probability for _n_ times success is _p[n]_ and for _k_ – _n_ failures it is (1 – _p_ ) _[k]_[–] _[n]_ , hence the probability for observing the _n_ th success in trial _k_ is given by 

**==> picture [280 x 24] intentionally omitted <==**

We still have to verify that there is a probability measure satisfying eq. (1.29). 

**Proposition 1.4.40.** _By_ 

**==> picture [208 x 23] intentionally omitted <==**

_a probability measure B_[–] _n_ , _p[on]_[ P][({] _[n]_[,] _[ n]_[ + 1,] _[. . .]_[ })] _[ is defined.]_ 

**Proof:** Of course, _B_[–] _n_ , _p_[({] _[k]_[})][ ≥][0. Hence it remains to show] 

**==> picture [289 x 28] intentionally omitted <==**

Because of Lemma A.3.9 we get 

**==> picture [262 x 117] intentionally omitted <==**

where the generalized binomial coefficient is defined in eq. (A.13) as 

In Proposition A.5.2 we proved for | _x_ | < 1 

**==> picture [221 x 28] intentionally omitted <==**

**37** 

1.4 Special Discrete Probability Measures 

Note that 0 < _p_ < 1, hence eq. (1.32) applies with _x_ = _p_ – 1 and leads to 

**==> picture [221 x 28] intentionally omitted <==**

Combining eqs. (1.31) and (1.33) implies 

**==> picture [209 x 28] intentionally omitted <==**

thus the equations in (1.30) are valid and this completes the proof. 

∎ 

**Definition 1.4.41.** The probability measure _B_[–] _n_ , _p_[with] 

**==> picture [295 x 23] intentionally omitted <==**

is called **negative binomial distribution** with parameters _n_ ≥ 1 and _p_ ∈ (0, 1). Of course, _B_[–] 1, _p_[=] _[ G][p]_[.] 

**Remark 1.4.42.** We saw in eq. (1.31) that 

**==> picture [286 x 24] intentionally omitted <==**

Alternatively one may define the negative binomial distribution also via eq. (1.34). Then it describes the event that the _n_ th success appears in trial _n_ + _k_ . The advantage of this approach is that now _k_ ∈ N0, that is, the restriction _k_ ≥ _n_ is no longer needed. Its disadvantage is that we are interested in what happens in trial _k_ , not in trial _k_ + _n_ . 

**Example 1.4.43.** Roll a die successively. Determine the probability that in the 20th trial number “6” appears for the fourth time. 

_Answer:_ We have _p_ = 1/6, _n_ = 4, and _k_ = 20. Therefore, the probability for this event is given by 

**==> picture [193 x 26] intentionally omitted <==**

Let us ask now for the probability that the fourth success appears (strictly) before trial 21. This probability is given by 

**==> picture [157 x 30] intentionally omitted <==**

**38** 1 Probabilities 

**Example 1.4.44.** There are two urns, say _U_ 0 and _U_ 1, each containing _N_ balls. Choose one of the two urns by random and take out a ball. Hereby _U_ 0 is chosen with probability 1 – _p_ , hence _U_ 1 with probability _p_ . Repeat the procedure until we choose the last (the _N_ th) ball out of one of the urns. What is the probability that there are left _m_ balls in the other urn, where _m_ = 1, _. . ._ , _N_ ?[11] 

_Answer:_ For _m_ = 1, _. . ._ , _N_ let _Am_ be the event that there are still _m_ balls in one of the urns when choosing the last ball out of the other. Then _Am_ splits into the disjoint events _Am_ = _A_[0] _m_[∪] _[A]_[1] _m_[, where] 

_A_[0] _m_[occurs if we take the last ball out of] _[ U]_[0][ and] _[ U]_[1][ contains] _[ m]_[ balls and] _A_[1] _m_[occurs if choosing the] _[ N]_[th ball out of] _[ U]_[1][ and there are] _[ m]_[ balls in] _[ U]_[0][.] Let us start with evaluating the probability of _A_[1] _m_[. Say success occurs if we choose] urn _U_ 1. Thus, if we take out the last ball of urn _U_ 1, then success occurred for the _N_ th time. On the other hand, if there are still _m_ balls in _U_ 0, then failure had occurred _N_ – _m_ times. Consequently, there are still _m_ balls left in urn _U_ 0 if and only if the _N_ th success shows up in trial _N_ + ( _N_ – _m_ ) = 2 _N_ – _m_ . Therefore, we get 

**==> picture [284 x 24] intentionally omitted <==**

The probability of _A_[0] _m_[may][be][derived][from][that][of] _[A]_[1] _m_[by][interchanging] _[p]_[and][1 –] _[ p]_ (success occurs now with probability 1 – _p_ ). This yields 

**==> picture [287 x 23] intentionally omitted <==**

Adding eqs. (1.35) and (1.36) leads to 

**==> picture [222 x 24] intentionally omitted <==**

_m_ = 1, _. . ._ , _N_ . 

If _p_ = 1/2, that is, both urns are equally likely, the previous formula simplifies to 

**==> picture [239 x 23] intentionally omitted <==**

**Remark 1.4.45.** The case _p_ = 1/2 in the previous problem is known as _Banach’s matchbox problem_ . In each of two matchboxes are _N_ matches. One chooses randomly a matchbox (both boxes are equally likely) and takes out a match. What is the probability that there are still _m_ matches left in the other box when taking the last match out of one of the boxes? The answer is given by eq. (1.37). 

> **11** There exists a slightly different version of this problem. What is the probability that there are _m_ balls left in one of the urns when choosing for the first time an empty one. Note that in this setting also _m_ = 0 may occur. 

**39** 

1.5 Continuous Probability Measures 

**Example 1.4.46.** We continue Example 1.4.44 with 0 < _p_ < 1 and ask the following question: What is the probability that _U_ 1 becomes empty before _U_ 0? 

_Answer:_ This happens if and only if _U_ 0 is nonempty when choosing _U_ 1 for the _N_ th time, that is, when in _U_ 0 there are _m_ balls left for some _m_ = 1, _. . ._ , _N_ . Because of eq. (1.35), this probability is given by 

**==> picture [262 x 68] intentionally omitted <==**

**Remark 1.4.47.** Formula (1.38) leads to an interesting (known) property of the binomial coefficients. Since[�] _[N] m_ =1[P][(] _[A][m]_[) = 1 , by eqs. (1.38) and (1.36) we obtain] 

**==> picture [182 x 29] intentionally omitted <==**

or, setting _n_ = _N_ – 1, to 

**==> picture [181 x 28] intentionally omitted <==**

In particular, if _p_ = 1/2, this yields 

**==> picture [78 x 28] intentionally omitted <==**

for _n_ = 0, 1, _. . ._ . 

## **1.5 Continuous Probability Measures** 

Discrete probability measures are inappropriate for the description of random experiments where uncountably many different results may appear. Typical examples of such experiments are the lifetime of an item, the duration of a phone call, the measuring result of workpiece, and so on. 

Discrete probability measures are concentrated on a finite or countably infinite set of points. An extension to larger sets is impossible. For example, there is no[12] probability measure P on [0, 1] with P({ _t_ }) > 0 for _t_ ∈ [0, 1]. 

**12** Compare Problem 1.31. 

**40** 1 Probabilities 

Consequently, in order to describe random experiments with “many” possible different outcomes another approach is needed. To explain this “new” approach let us shortly recall how we evaluated P( _A_ ) in the discrete case. If K is either finite or countably infinite and if _p_ ( _9_ ) = P({ _9_ }), _9_ ∈ K, then with this _p_ : K → R we have 

**==> picture [208 x 22] intentionally omitted <==**

If the sample space is R or R _[n]_ , then such a representation is no longer possible. Indeed, if P is not discrete, then, we will have _p_ ( _9_ ) = 0 for all possible observations _9_ . Therefore, the sum in eq. (1.39) has to be replaced by an integral over a more general function. We start with introducing functions _p_ , which may be used for representing P( _A_ ) via an integral. 

**Definition 1.5.1.** A Riemann integrable function _p_ : R → R is called **probability density function** or simply **density function** if 

**==> picture [250 x 23] intentionally omitted <==**

**Remark 1.5.2.** Let us more precise formulate the second condition about _p_ in the previous definition. For all finite intervals [ _a_ , _b_ ] in R the function _p_ is Riemann integrable on [ _a_ , _b_ ] and, moreover, 

**==> picture [85 x 27] intentionally omitted <==**

The density functions we will use later on are either continuous or piecewise continuous, that is they are the composition of finitely many continuous functions. These functions are Riemann integrable, hence in this case it remains to verify the two conditions (1.40). 

**Example 1.5.3.** Define _p_ on R by _p_ ( _x_ ) = 0 if _x_ < 0 and by _p_ ( _x_ ) = e[–] _[x]_ if _x_ ≥ 0. Then _p_ is piecewise continuous, _p_ ( _x_ ) ≥ 0 if _x_ ∈ R and satisfies 

**==> picture [256 x 25] intentionally omitted <==**

Hence, _p_ is a density function. 

**41** 

1.5 Continuous Probability Measures 

**Definition 1.5.4.** Let _p_ be a probability density function. Given a finite interval [ _a_ , _b_ ], its probability (of occurrence) is defined by 

**==> picture [93 x 25] intentionally omitted <==**

A graphical presentation of the previous definition is as follows. The probability P([ _a_ , _b_ ]) is the area under the graph of the density _p_ , taken from _a_ to _b_ . 

**==> picture [213 x 130] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.0<br>0.8<br>0.6<br>0.4<br>0.2 P([a,b])<br>a 0.5 1.0 b 1.5 2.0<br>**----- End of picture text -----**<br>


**Figure 1.1:** Probability of the interval [ _a_ , _b_ ]. 

Let us illustrate Definition 1.5.4 by the density function regarded in Example 1.5.3. Then 

**==> picture [174 x 24] intentionally omitted <==**

whenever 0 ≤ _a_ < _b_ < ∞. On the other hand, if _a_ < _b_ < 0, then P([ _a_ , _b_ ]) = 0 while for _a_ < 0 ≤ _b_ the probability of [ _a_ , _b_ ] is calculated by 

**==> picture [118 x 12] intentionally omitted <==**

**Remark 1.5.5.** Definition 1.5.4 of the probability measure P does not fit into the scheme presented in Section 1.1.3. Why? Probability measures are defined on _3_ -fields. But the collection of finite intervals in R is not a _3_ -field. It is neither closed under taking complements nor is the union of intervals in general again an interval. Furthermore, it is far from being clear in which sense P should be _3_ -additive. 

The next result justifies the approach in Definition 1.5.4. Its proof rests upon an extension theorem in Measure Theory (cf. [Coh13] or [Dud02]). 

**42** 1 Probabilities 

**Proposition 1.5.6.** _Let_ B(R) _be the 3-field of Borel sets introduced in Definition 1.1.15. Then for each density function p there exists a unique probability measure_ P : B(R) → [0, 1] _such that_ 

**==> picture [256 x 25] intentionally omitted <==**

**Definition 1.5.7.** A probability measure P on B(R) is said to be **continuous**[13] provided that there exists a density function _p_ such that for _a_ < _b_ 

**==> picture [211 x 25] intentionally omitted <==**

The function _p_ is called **density function** or simply **density** of P. 

**Remark 1.5.8.** Note that changing the density function at finitely many points does not change the generated probability measure. For instance, if we define _p_ ( _x_ ) = 0 if _x_ ≤ 0 and _p_ ( _x_ ) = e[–] _[x]_ if _x_ > 0, then this density function is different from that in Example 1.5.3 but, of course, generates the same probability measure 

Moreover, observe that eq. (1.42) is valid for all _a_ < _b_ if and only if for each _t_ ∈ R 

**==> picture [225 x 24] intentionally omitted <==**

Consequently, P is continuous if and only if there is a density _p_ with eq. (1.43) for _t_ ∈ R. 

**Proposition 1.5.9.** _Let_ P : B(R) → [0, 1] _be a continuous probability measure with density p. Then the following are valid:_ 

1. P(R) = 1 _._ 

2. _For each t_ ∈ R _follows_ P({ _t_ }) = 0 _. More generally, if A_ ⊂ R _is either finite or countably infinite, then_ P( _A_ ) = 0 _._ 

3. _For all a_ < _b we have_ 

**==> picture [223 x 25] intentionally omitted <==**

**Proof:** Let us start with proving P(R) = 1. For _n_ ≥ 1 set _An_ := [– _n_ , _n_ ] and note that _A_ 1 ⊆ _A_ 2 ⊆⋅⋅⋅ as well as[�][∞] _n_ =1 _[A][n]_[=][R][. Thus we may use that][ P][ is continuous from] below and by the properties of the density _p_ we obtain 

> **13** The mathematical correct notation would be “absolutely continuous.” But since we do not treat socalled “singularly continuous” probability measures, there is no need to distinguish between them, and we may shorten the notation to “continuous.” 

**43** 

1.6 Special Continuous Distributions 

**==> picture [220 x 24] intentionally omitted <==**

To verify the second property fix _t_ ∈ R and define for _n_ ≥ 1 intervals _Bn_ by _Bn_ := � _t_ , _t_ + _n_[1] �. Now we have _B_ 1 ⊇ _B_ 2 ⊇⋅⋅⋅ and[�][∞] _n_ =1 _[B][n]_[=][{] _[t]_[}. Use this time the continuity] from above. Then we get 

**==> picture [176 x 27] intentionally omitted <==**

If _A_ = { _t_ 1, _t_ 2, _. . ._ }, then the _3_ -additivity of P together with P({ _tj_ }) = 0 give 

**==> picture [85 x 30] intentionally omitted <==**

as asserted. 

The third property is an immediate consequence of the second one. Observe 

**==> picture [101 x 10] intentionally omitted <==**

hence P([ _a_ , _b_ ]) = P(( _a_ , _b_ )) + P({ _a_ }) + P({ _b_ }) proving (1.42) by P({ _a_ }) = P({ _b_ }) = 0. ∎ 

**Remark 1.5.10.** Say a set _C_ ⊆ R can be represented as _C_ =[�][∞] _j_ =1 _[I][j]_[with disjoint (open] or half-open or closed) intervals _Ij_ , then 

**==> picture [141 x 29] intentionally omitted <==**

More generally, if a set _B_ may be written as _B_ =[�][∞] _n_ =1 _[C][n]_[where the] _[ C][n]_[s are a union of] disjoint intervals, and satisfy _C_ 1 ⊇ _C_ 2 ⊇⋅⋅⋅ , then 

**==> picture [76 x 14] intentionally omitted <==**

In this way, one may evaluate P( _B_ ) for a large class of subsets _B_ ⊆ R. 

## **1.6 Special Continuous Distributions** 

## **1.6.1 Uniform Distribution on an Interval** 

Let _I_ = [ _!_ , _"_ ] be a finite interval of real numbers. Define a function _p_ : R → R by 

**==> picture [223 x 29] intentionally omitted <==**

**44** 1 Probabilities 

**Proposition 1.6.1.** _The mapping p defined by eq._ (1.44) _is a probability density function._ 

**Proof:** Note that _p_ is piecewise continuous, hence Riemann integrable. Moreover, _p_ ( _x_ ) ≥ 0 for _x_ ∈ R and 

**==> picture [186 x 25] intentionally omitted <==**

Consequently, _p_ is a probability density. 

∎ 

**Definition 1.6.2.** The probability measure P generated by the density in eq. (1.44) is called **uniform distribution** on the interval _I_ = [ _!_ , _"_ ]. 

How is P([ _a_ , _b_ ]) evaluated for some interval [ _a_ , _b_ ]? Let us first treat the case [ _a_ , _b_ ] ⊆ _I_ . Then 

**==> picture [278 x 26] intentionally omitted <==**

This explains why P is called “uniform distribution.” The probability of an interval [ _a_ , _b_ ] ⊆ _I_ depends only on its length, not on its position. Shifting [ _a_ , _b_ ] inside _I_ does not change its probability of occurrence. 

If [ _a_ , _b_ ] is arbitrary, not necessarily contained in _I_ , then P([ _a_ , _b_ ]) can be easily calculated by 

**==> picture [94 x 10] intentionally omitted <==**

**Example 1.6.3.** Let P be the uniform distribution on [0, 1]. Which probabilities have 1 [–1, 0.5], [0, 0.25] ∪ [0.75, 1], (–∞, _t_ ] if _t_ ∈ R, and _A_ ⊆ R, where _A_ =[�][∞] _n_ =1 � 2 _[n]_[+1/2][,] 2[1] _[n]_ �? _Answer:_ The first two intervals have probability 2[1][. If] _[ t]_[∈][R][, then] 

**==> picture [109 x 41] intentionally omitted <==**

Finally, observe that the intervals � 2 _[n]_[+1/2] 1[,] 2[1] _[n]_ � are disjoint subsets of [0, 1]. Hence we get 

**==> picture [219 x 27] intentionally omitted <==**

**45** 

1.6 Special Continuous Distributions 

**Example 1.6.4.** A stick of length _L_ is randomly broken into two pieces. Find the probability that the size of one piece is at least twice that of the other one. 

_Answer:_ This event happens if and only if the point at which the stick is broken is either in [0, _L_ /3] or in [2 _L_ /3, _L_ ]. Assuming that the point at which the stick is broken is uniformly distributed on [0, _L_ ], the desired probability is 3[2][. Another way to get this] result is as follows. The size of each piece is less than twice as that of the other one if the point at which the stick is broken is in [ _L_ /3, 2 _L_ /3]. Hence, the probability of the complementary event is 1/3 leading again to 2/3 for the desired probability. 

**Example 1.6.5.** Let _C_ 0 := [0, 1]. Extract from _C_ 0 the interval ( 3[1][,] 3[2][), thus it remains] _[ C]_[1][=] 2 1 7 �0, 3[1] �∪� 3[, 1] �. To construct _C_ 2 extract from _C_ 1 the two middle intervals � 9[,] 9[2] � and � 9[,][8] 9 �, hence _C_ 2 = [0, 9[1][]][ ∪][[] 9[2][,] 3[1][]][ ∪][[] 3[2][,] 9[7][]][ ∪][[][8] 9[, 1].] Suppose that through this method we already got sets _Cn_ which are the union of 2 _[n]_ disjoint closed intervals of length 3[–] _[n]_ . In order to construct _Cn_ +1, split each of the 2 _[n]_ intervals into three intervals of length 3[–] _[n]_[–1] and erase the middle one of these three. In this way we get _Cn_ +1, which consists of 2 _[n]_[+1] disjoint intervals of length 3[–] _[n]_[–1] . Finally, one defines 

**==> picture [44 x 27] intentionally omitted <==**

The set _C_ is known as the **Cantor set** . Let P be the uniform distribution on [0, 1]. Which value does P( _C_ ) have? 

_Answer:_ First observe that _C_ 0 ⊃ _C_ 1 ⊃ _C_ 2 ⊃⋅⋅⋅ , hence, using that P is continuous from above, it follows 

**==> picture [211 x 14] intentionally omitted <==**

The sets _Cn_ are the disjoint union of 2 _[n]_ intervals of length 3[–] _[n]_ . Consequently, it follows P( _Cn_ ) = 3[2] _[n][n]_[, which by eq. (1.46) implies][ P][(] _[C]_[) = 0.] 

One might conjecture that _C_ = ø. On the contrary, _C_ is even uncountably infinite. To see this we have to make the construction of the Cantor set a little bit more precise. Given _n_ ≥ 1 let 

**==> picture [213 x 10] intentionally omitted <==**

If _!_ = ( _!_ 1, _. . ._ , _!n_ ) ∈ _An_ , set _x!_ =[�] _[n] k_ =1 _!_ 3 _[k] k_[and] _[ I][!]_[=] � _x!_ , _x!_ + 3[1] _[n]_ �. In this notation 

**==> picture [321 x 24] intentionally omitted <==**

**46** 1 Probabilities 

Then, if _C_ 0 = [0, 1], for _n_ ≥ 1 we have 

**==> picture [200 x 29] intentionally omitted <==**

Take now any sequence _x_ 1, _x_ 2, _. . ._ with _xk_ ∈ {0, 2} and set _x_ =[�][∞] _k_ =1 _x_ 3 _k[k]_[.][Then] _[x]_[can-] not belong to any _I!_ because otherwise at least one of the _xk_ s should satisfy _xk_ = 1. Thus _x_ ∈ _C_ , and the number of _x_ that may be represented by _xk_ s with _xk_ ∈ {0, 2} is uncountably infinite. 

## **1.6.2 Normal Distribution** 

This section is devoted to the most important probability measure, the normal distribution. Before we can introduce it, we need the following result. 

**Proposition 1.6.6.** _We have_ 

**==> picture [88 x 23] intentionally omitted <==**

## **Proof:** Set 

**==> picture [72 x 23] intentionally omitted <==**

and note that _a_ > 0. Then we get 

**==> picture [264 x 24] intentionally omitted <==**

Change the variables in the right-hand double integral as follows: _x_ := _r_ cos _(_ and _y_ := _r_ sin _(_ , where 0 < _r_ < ∞ and 0 ≤ _(_ < 2 _0_ . Observe that 

**==> picture [84 x 10] intentionally omitted <==**

with 

**==> picture [282 x 31] intentionally omitted <==**

Using _x_[2] + _y_[2] = _r_[2] cos[2] _(_ + _r_[2] sin[2] _(_ = _r_[2] , this change of variables leads to 

**==> picture [203 x 35] intentionally omitted <==**

which by _a_ > 0 implies _a_ = ~~√~~ 2 _0_ . This completes the proof. 

∎ 

**47** 

1.6 Special Continuous Distributions 

Given _,_ ∈ R and _3_ > 0 let 

**==> picture [249 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>p, , 3 ( x ) := e [–(] [x] [–] [,] [)][2][/2] [3] [2] , x  ∈ R . (1.47)<br>√ 2 03<br>**----- End of picture text -----**<br>


**==> picture [209 x 137] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.8<br>0.6<br>0.4<br>0.2<br>–2 2 4 6<br>**----- End of picture text -----**<br>


**Figure 1.2:** The function _p,_ , _3_ with parameters _,_ = 0, 1, 2, 3 and _3_ = 0.5, 0.75, 0.9, 1.1. 

**Proposition 1.6.7.** _If ,_ ∈ R _and 3_ > 0 _, then p,_ , _3 is a probability density function._ 

**Proof:** We have to verify 

**==> picture [208 x 23] intentionally omitted <==**

Setting _u_ := ( _x_ – _,_ )/ _3_ it follows d _x_ = _3_ d _u_ , hence Proposition 1.6.6 leads to 

**==> picture [179 x 23] intentionally omitted <==**

This completes the proof. 

∎ 

**Definition 1.6.8.** The probability measure generated by _p,_ , _3_ is called **normal distribution** with expected value _,_ and variance _3_[2] . It is denoted by N ( _,_ , _3_[2] ), that is, for all _a_ < _b_ 

**==> picture [174 x 25] intentionally omitted <==**

**Remark 1.6.9.** In the moment the numbers _,_ ∈ R and _3_ > 0 are nothing else than parameters. Why they are called “expected value” and “variance” will become clear in Section 5. 

**48** 1 Probabilities 

**Definition 1.6.10.** The probability measure N (0, 1) is called **standard normal distribution** . It is given by 

**==> picture [142 x 25] intentionally omitted <==**

**Example 1.6.11.** For example, we have 

**==> picture [206 x 53] intentionally omitted <==**

## **1.6.3 Gamma Distribution** 

Euler’s **gamma function** is a mapping from (0, ∞) to R defined by 

**==> picture [127 x 23] intentionally omitted <==**

**==> picture [213 x 137] intentionally omitted <==**

**----- Start of picture text -----**<br>
x<br>15<br>10<br>5<br>x<br>1 2 3 4 5<br>**----- End of picture text -----**<br>


**Figure 1.3:** Graph of the gamma function. 

Let us summarize the main properties of the gamma function. 

## **Proposition 1.6.12.** 

1. A _maps_ (0, ∞) _continuously to_ (0, ∞) _and possesses continuous derivatives of any order._ 

2. _If x_ > 0 _, then_ 

A( _x_ + 1) = _x_ A( _x_ ) . 

(1.48) 

**49** 

1.6 Special Continuous Distributions 

3. _For n_ ∈ N _follows_ A( _n_ ) = ( _n_ – 1)! _. In particular,_ A(1) = A(2) = 1 _and_ A(3) = 2 _._ 4. A(1/2) = ~~[√]~~ _0._ 

**Proof:** For the proof of the continuity and differentiability we refer to [Art64] The proof of eq. (1.48) is carried out by integration by parts as follows: 

**==> picture [256 x 22] intentionally omitted <==**

Note that _s[x]_ e[–] _[s]_ = 0 if _s_ = 0 or _s_ →∞. From 

**==> picture [82 x 23] intentionally omitted <==**

and eq. (1.48) follows, as claimed, 

A( _n_ ) = ( _n_ – 1)A( _n_ – 1) = ( _n_ – 1)( _n_ – 2)A( _n_ – 2) = ⋅⋅⋅ = ( _n_ – 1) ⋅⋅⋅ 1 ⋅ A(1) = ( _n_ – 1)! . 

To prove the fourth assertion we use Proposition 1.6.6. Because of 

**==> picture [142 x 22] intentionally omitted <==**

it follows that 

**==> picture [213 x 24] intentionally omitted <==**

Substituting _s_ = _t_[2] /2, thus d _s_ = _t_ d _t_ , by eq. (1.49) the integral for A(1/2) transforms to 

**==> picture [274 x 25] intentionally omitted <==**

This completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

If _x_ →∞, then A( _x_ ) increases very rapidly. More precisely, the following is valid (cf. [Art64]): 

**Proposition 1.6.13 (Stirling’s formula for the A-function).** _For x_ > 0 _there exists a number (_ ∈ (0, 1) _such that_ 

**==> picture [224 x 24] intentionally omitted <==**

**50** 1 Probabilities 

**Corollary 1.6.14 (Stirling’s formula for** _**n**_ **-factorial).** _In view of_ 

**==> picture [82 x 9] intentionally omitted <==**

_formula_ (1.50) _leads to_[14] 

**==> picture [220 x 20] intentionally omitted <==**

_for some (_ ∈ (0, 1) _depending on n. In particular,_ 

**==> picture [86 x 22] intentionally omitted <==**

Our next aim is to introduce a continuous probability measure with density tightly related to the A-function. Given _!_ , _"_ > 0 define _p!_ , _"_ from R to R by 

**==> picture [244 x 35] intentionally omitted <==**

**==> picture [221 x 139] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.2<br>1.0<br>0.8<br>0.6<br>0.4<br>0.2<br>1 2 3 4<br>**----- End of picture text -----**<br>


**Figure 1.4:** The functions _p_ 1, _"_ with _"_ = 0.5, 1, 1.5, 2 and _"_ = 2.5. 

**Proposition 1.6.15.** _For all !_ , _"_ > 0 _the function p!_ , _" in eq._ (1.52) _is a probability density._ 

**Proof:** Of course, _p!_ , _"_ ( _x_ ) ≥ 0. Thus it remains to verify 

**==> picture [211 x 22] intentionally omitted <==**

**14** cf. also [Spi08], Chapter 27, Problem 19. 

**51** 

1.6 Special Continuous Distributions 

By the definition of _p!_ , _"_ we have 

**==> picture [168 x 24] intentionally omitted <==**

Substituting in the right-hand integral _u_ := _x_ / _!_ , thus d _x_ = _!_ d _u_ , the right-hand side becomes 

**==> picture [147 x 23] intentionally omitted <==**

Hence eq. (1.53) is valid, and _p!_ , _"_ is a probability density function. 

∎ 

**Definition 1.6.16.** The probability measure A _!_ , _"_ with density function _p!_ , _"_ is called **gamma distribution** with parameters _!_ and _"_ . For all 0 ≤ _a_ < _b_ < ∞ 

**==> picture [240 x 26] intentionally omitted <==**

**Remark 1.6.17.** Since _p!_ , _"_ ( _x_ ) = 0 for _x_ ≤ 0 it follows that A _!_ , _"_ ((–∞, 0]) = 0. Hence, if _a_ < _b_ are arbitrary, then 

**==> picture [134 x 11] intentionally omitted <==**

**Remark 1.6.18.** If _"_ ∉ N, then the integral in eq. (1.54) cannot be expressed by elementary functions. Only numerical evaluations are possible. 

## **1.6.4 Exponential Distribution** 

An important special gamma distribution is the exponential distribution. This probability measure is defined as follows. 

**Definition 1.6.19.** For _+_ > 0 let _E+_ := A _+_ –1,1 be the **exponential distribution** with parameter _+_ > 0. 

**Remark 1.6.20.** The probability density function _p+_ of _E+_ is given by 

**==> picture [91 x 29] intentionally omitted <==**

**52** 1 Probabilities 

Consequently, if 0 ≤ _a_ < _b_ < ∞, then the probability of [ _a_ , _b_ ] can be evaluated by 

**==> picture [94 x 12] intentionally omitted <==**

Moreover, 

**==> picture [104 x 12] intentionally omitted <==**

**Remark 1.6.21.** The exponential distribution plays an important role for the description of lifetimes. For instance, it is used to determine the probability that the lifetime of a component part or the duration of a phone call exceeds a certain time _T_ > 0. Furthermore, it is applied to describe the time between the arrivals of customers at a counter or in a shop. 

**Example 1.6.22.** Suppose that the duration of phone calls is exponentially distributed with parameter _+_ = 0.1. What is the probability that a call lasts less than two time units? Or what is the probability that it lasts between one and two units? Or more than five units? 

_Answer:_ These probabilities are evaluated by 

**==> picture [290 x 11] intentionally omitted <==**

**==> picture [120 x 11] intentionally omitted <==**

## **1.6.5 Erlang Distribution** 

Another important class of gamma distributions is that of Erlang distributions defined as follows. 

**Definition 1.6.23.** For _+_ > 0 and _n_ ∈ N let _E+_ , _n_ := A _+_ –1, _n_ . This probability measure is called **Erlang distribution** with parameters _+_ and _n_ . 

**Remark 1.6.24.** The density _p+_ , _n_ of the Erlang distribution is 

**==> picture [130 x 29] intentionally omitted <==**

Of course, _E+_ ,1 = _E+_ . Thus the Erlang distribution may be viewed as generalized exponential distribution. 

An important property of the Erlang distribution is as follows. 

**53** 

1.6 Special Continuous Distributions 

**Proposition 1.6.25.** _If t_ > 0 _, then_ 

**==> picture [111 x 31] intentionally omitted <==**

**Proof:** We have to show that for _t_ > 0 

**==> picture [290 x 31] intentionally omitted <==**

This is done by induction over _n_ . If _n_ = 1 then eq. (1.55) is valid by 

**==> picture [149 x 22] intentionally omitted <==**

Suppose now eq. (1.55) is proven for some _n_ ≥ 1. Next, we have to show that it is also valid for _n_ + 1. Thus, we know 

**==> picture [255 x 31] intentionally omitted <==**

and want 

**==> picture [247 x 30] intentionally omitted <==**

Let us integrate the integral in eq. (1.57) by parts as follows. Set _u_ := _x[n]_ , hence _u_[′] = _n x[n]_[–1] , and _v_[′] = e[–] _[+][x]_ , thus _v_ = – _+_[–1] e[–] _[+][x]_ . Doing so and using eq. (1.56) the left-hand side of eq. (1.57) becomes 

**==> picture [261 x 60] intentionally omitted <==**

This proves eq. (1.57) and, consequently, eq. (1.55) is valid for all _n_ ≥ 1. 

∎ 

## **1.6.6 Chi-Squared Distribution** 

Another important class of gamma distributions is that of _7_[2] -distributions. These probability measures play a crucial role in Mathematical Statistics (cf. Chapter 8). 

**54** 1 Probabilities 

**Definition 1.6.26.** For _n_ ≥ 1 let 

**==> picture [48 x 13] intentionally omitted <==**

This probability measure is called _7_[2] **-distribution** with _n_ degrees of freedom. 

**Remark 1.6.27.** In the moment the integer _n_ ≥ 1 in Definition 1.6.26 is only a parameter. The notation “degree of freedom” will become clear when we apply the _7_[2] -distribution for statistical problems. 

**Remark 1.6.28.** The density _p_ of a _7n_[2][-distribution is given by] 

**==> picture [105 x 30] intentionally omitted <==**

i.e., if 0 ≤ _a_ < _b_ , then 

**==> picture [164 x 25] intentionally omitted <==**

## **1.6.7 Beta Distribution** 

Tightly connected with the gamma function is Euler’s **beta function** _B_ . It maps (0, ∞) × (0, ∞) to R and is defined by 

**==> picture [256 x 24] intentionally omitted <==**

The link between gamma and beta function is the following important identity: 

**==> picture [237 x 24] intentionally omitted <==**

For a proof of eq. (1.59) we refer to Problem 1.27. 

Further properties of the beta function are either easy to prove or follow via eq. (1.59) by those of the gamma function. 

1. The beta function is continuous on (0, ∞) × (0, ∞) with values in (0, ∞). 

2. For _x_ , _y_ > 0 one has _B_ ( _x_ , _y_ ) = _B_ ( _y_ , _x_ ). 

3. If _x_ , _y_ > 0, then 

**==> picture [218 x 21] intentionally omitted <==**

4. For _x_ > 0 follows _B_ ( _x_ , 1) = 1/ _x_ . 

**55** 

1.6 Special Continuous Distributions 

5. if _n_ , _m_ ≥ 1 are integers, then 

**==> picture [107 x 23] intentionally omitted <==**

**==> picture [69 x 13] intentionally omitted <==**

**Definition 1.6.29.** Let _!_ , _"_ > 0. The probability measure B _!_ , _"_ defined by 

**==> picture [238 x 26] intentionally omitted <==**

is called **beta distribution** with parameters _!_ and _"_ . 

The density function _q!_ , _"_ of B _!_ , _"_ is given by 

**==> picture [168 x 29] intentionally omitted <==**

**==> picture [255 x 156] intentionally omitted <==**

**----- Start of picture text -----**<br>
3.0<br>2.5<br>2.0<br>1.5<br>1.0<br>0.5<br>0.2 0.4 0.6 0.8 1.0<br>**----- End of picture text -----**<br>


**Figure 1.5:** Density functions of the beta distribution with parameters (0.5, 1.5), (1.5, 2.5), (2.5, 2), (1.5, 2), (2, 1.5), and (2.5, 2.5). 

**Remark 1.6.30.** It is easy to see that _q!_ , _"_ is a density function. 

**==> picture [235 x 25] intentionally omitted <==**

**56** 1 Probabilities 

Furthermore, since _q!_ , _"_ ( _x_ ) = 0 if _x_ ∉ [0, 1], the probability measure B _!_ , _"_ is concentrated on [0, 1], that is, B _!_ , _"_ ([0, 1]) = 1 or, equivalently, B _!_ , _"_ (R\[0, 1]) = 0. 

**Example 1.6.31.** Choose independently _n_ numbers _x_ 1, _. . ._ , _xn_ in [0, 1] according to the uniform distribution. Ordering these numbers by their size we get _x_ 1[∗][≤⋅⋅⋅≤] _[x] n_[∗][. In] Example 3.7.8 we will show that the _k_ th largest number _xk_[∗][is][B] _[k]_[,] _[n]_[–] _[k]_[+1][-distributed.][In] other words, if 0 ≤ _a_ < _b_ ≤ 1, then 

**==> picture [278 x 25] intentionally omitted <==**

## **1.6.8 Cauchy Distribution** 

We start with the following statement. 

**Proposition 1.6.32.** _The function p defined by_ 

**==> picture [227 x 21] intentionally omitted <==**

_is a probability density._ 

∞ **Proof:** Of course, _p_ ( _x_ ) > 0 for _x_ ∈ R. Let us now investigate �–∞ _[p]_[(] _[x]_[) d] _[x]_[. Because of] lim _b_ →∞ arctan( _b_ ) = _0_ /2 and lim _a_ →–∞ arctan( _a_ ) = – _0_ /2 follows 

**==> picture [292 x 25] intentionally omitted <==**

Thus, as asserted, _p_ is a probability density. 

∎ 

**==> picture [209 x 138] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.30<br>0.25<br>0.20<br>0.15<br>0.10<br>0.05<br>–6 –4 –2 2 4 6<br>**----- End of picture text -----**<br>


**Figure 1.6:** The density function of the Cauchy distribution. 

**57** 

1.7 Distribution Function 

**Definition 1.6.33.** The probability measure P with density _p_ from eq. (1.61) is called **Cauchy distribution** . In other words, the Cauchy distribution P is characterized by 

**==> picture [224 x 25] intentionally omitted <==**

## **1.7 Distribution Function** 

In this section we always assume that the sample space is R, even if the random experiment has only finitely or countably infinite many different outcomes. For example, rolling a die once is modeled by (R, P(R), P), where P({ _k_ }) = 1/6, _k_ = 1, _. . ._ , 6, and P({ _x_ }) = 0 whenever _x_ ∉ {1, _. . ._ , 6}. 

Thus, let P be a probability measure either defined on B(R) (continuous case) or on P(R) (discrete case) . 

**Definition 1.7.1.** The function _F_ : R → [0, 1] defined by 

**==> picture [110 x 10] intentionally omitted <==**

**==> picture [216 x 11] intentionally omitted <==**

**Remark 1.7.2.** If P is discrete, that is, P( _D_ ) = 1 for some _D_ = { _x_ 1, _x_ 2, _. . ._ }, then its distribution function can be evaluated by 

**==> picture [105 x 25] intentionally omitted <==**

where _pj_ = P({ _xj_ }), while for continuous P with probability density _p_ 

**==> picture [77 x 24] intentionally omitted <==**

**Example 1.7.3.** Let P be the uniform distribution on {1, _. . ._ , 6}. Then 

**==> picture [160 x 41] intentionally omitted <==**

**15** To shorten the notation, mostly we will call it “distribution function” instead of, as often used in the literature, “cumulative distribution function” or, abbreviated, CDF. 

**58** 1 Probabilities 

**Example 1.7.4.** The distribution function of the binomial distribution _Bn_ , _p_ is given by 

**==> picture [162 x 27] intentionally omitted <==**

and _F_ ( _t_ ) = 0 if _t_ < 0. 

**==> picture [199 x 123] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.0<br>0.8<br>0.6<br>0.4<br>0.2<br>5 10 15 20 25<br>**----- End of picture text -----**<br>


**Figure 1.7:** Distribution function of the binomial distribution _B_ 25,0.4. 

**Example 1.7.5.** The distribution function of the exponential distribution _E+_ equals 

**==> picture [91 x 30] intentionally omitted <==**

**==> picture [189 x 125] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.0<br>0.8<br>0.6<br>0.4<br>0.2<br>–4 –2 2 4 6 8 10<br>**----- End of picture text -----**<br>


**Figure 1.8:** Distribution function of _E_ 0.5. 

**Example 1.7.6.** The distribution function of the standard normal distribution is denoted[16] by I, therefore also called **Gaussian** I **-function** . 

**==> picture [245 x 25] intentionally omitted <==**

**16** Sometimes also denoted as “norm(⋅).” 

1.7 Distribution Function **59** 

**==> picture [211 x 139] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.0<br>0.8<br>0.6<br>0.4<br>0.2<br>–4 –2 2 4<br>**----- End of picture text -----**<br>


**Figure 1.9:** Distribution function of the standard normal distribution (I-function). 

**Remark 1.7.7.** The Gaussian I-function is tightly related to the **Gaussian error function** defined by 

**==> picture [128 x 25] intentionally omitted <==**

Observe that erf(– _t_ ) = –erf( _t_ ). The link between the I and the error function is 

**==> picture [301 x 24] intentionally omitted <==**

**Example 1.7.8.** Let P be the uniform distribution on the interval [ _!_ , _"_ ]. Then its distribution function is 

**==> picture [93 x 47] intentionally omitted <==**

In particular, for the uniform distribution on [0, 1] one obtains 

**==> picture [84 x 47] intentionally omitted <==**

The next proposition lists the main properties of distribution functions. 

**60** 1 Probabilities 

**Proposition 1.7.9.** _Let F be the distribution function of a probability measure_ P _on_ R _, discrete or continuous. Then F possesses the following properties._ 

- (1) _F is nondecreasing._ 

- (2) _F_ (–∞) = lim _t_ →–∞ _F_ ( _t_ ) = 0 _and F_ (∞) = lim _t_ →∞ _F_ ( _t_ ) = 1 _._ 

- (3) _F is continuous from the right._ 

**Proof:** Suppose _s_ < _t_ . This implies (–∞, _s_ ] ⊂ (–∞, _t_ ], hence, since P is monotone, we obtain 

**==> picture [150 x 10] intentionally omitted <==**

Thus _F_ is nondecreasing. 

Take any sequence ( _tn_ ) _n_ ≥1 that decreases monotonely to –∞. Set _An_ := (–∞, _tn_ ]. Then _A_ 1 ⊇ _A_ 2 ⊇⋅⋅⋅ as well as[�][∞] _n_ =1 _[A][n]_[= ø. Since][ P][ is continuous from above it follows] 

**==> picture [140 x 14] intentionally omitted <==**

This being true for any sequence ( _tn_ ) _n_ ≥1 tending to –∞ implies _F_ (–∞) = 0. 

The proof for _F_ (∞) = 1 is very similar. Now ( _tn_ ) _n_ ≥1 increases monotonely to ∞. If as before _An_ := (–∞, _tn_ ], this time _A_ 1 ⊆ _A_ 2 ⊆⋅⋅⋅ and[�][∞] _n_ =1 _[A][n]_[=][R][. By the continuity] of P from below now we obtain 

**==> picture [140 x 14] intentionally omitted <==**

Again, since the _tn_ s were arbitrary, _F_ (∞) = 1. 

Thus it remains to prove that _F_ is continuous from the right. To do this, we take _t_ ∈ R and a decreasing sequence ( _tn_ ) _n_ ≥1 tending to _t_ . We have to show that if _n_ →∞, then _F_ ( _tn_ ) → _F_ ( _t_ ). 

As before set _An_ := (–∞, _tn_ ]. Again _A_ 1 ⊇ _A_ 2 ⊇⋅⋅⋅ , but now[�][∞] _n_ =1 _[A][n]_[=][(–][∞][,] _[ t]_[].] Another application of the continuity from above implies 

**==> picture [172 x 14] intentionally omitted <==**

This is valid for each _t_ ∈ R, hence _F_ is continuous from the right. ∎ 

Properties (1), (2), and (3) in Proposition 1.7.9 characterize distribution functions. More precisely, the following result is true. Its proof is based on an extension theorem in Measure Theory. Therefore, we can show here only its main ideas. 

**Proposition 1.7.10.** _Let F_ : R → R _be an arbitrary function possessing the properties stated in Proposition 1.7.9. Then there exists a unique probability measure_ P _on_ B(R) _such that_ 

**==> picture [106 x 9] intentionally omitted <==**

**61** 

1.7 Distribution Function 

**Idea of the proof:** If _a_ < _b_ set 

**==> picture [100 x 10] intentionally omitted <==**

In this way we get a mapping P0 defined on the collection of all half-open intervals {( _a_ , _b_ ] : _a_ < _b_ }. The key point is to verify that P0 can be uniquely extended to a probability measure P on B(R). One way to do this is to introduce a so-called outer measure P[∗] defined on P(R) by 

**==> picture [187 x 29] intentionally omitted <==**

Generally, this outer measure is not _3_ -additive. Therefore, one restricts P[∗] to B(R). If P denotes this restriction, the most difficult part of the proof is to verify that P is _3_ - additive. After this has been done, by the construction, P is the probability measure possessing distribution function _F_ . 

The uniqueness of P follows by a general uniqueness theorem for probability measures asserting the following. 

Let P1 and P2 be two probability measures on (K, A) and let E ⊆A be a collection of events closed under taking intersections and generating A. If P1( _E_ ) = P2( _E_ ) for all _E_ ∈E, then P1 = P2. In our case E = {(–∞, _t_ ] : _t_ ∈ R}. 

**Conclusion:** If the outcomes of a random experiment are real numbers, then this experiment can also be described by a function _F_ : R → R possessing the properties in Proposition 1.7.9. Then _F_ ( _t_ ) is the probability to observe a result that is less than or equal to _t_ . 

Let us state further properties of distribution functions. 

**Proposition 1.7.11.** _If F is the distribution function of a probability measure_ P _, then for all a_ < _b_ 

**==> picture [92 x 10] intentionally omitted <==**

**Proof:** Observing that (–∞, _a_ ] ⊆ (–∞, _b_ ] this is an immediate consequence of 

_F_ ( _b_ ) – _F_ ( _a_ ) = P((–∞, _b_ ]) – P((–∞, _a_ ]) = P�(–∞, _b_ ]\(–∞, _a_ ]� = _P_ (( _a_ , _b_ ]) . ∎ 

Since _F_ is nondecreasing and bounded, for each _t_ ∈ R the left-hand limit 

**==> picture [76 x 21] intentionally omitted <==**

exists and, moreover, _F_ ( _t_ – 0) ≤ _F_ ( _t_ ). Furthermore, by the right continuity of _F_ one has _F_ ( _t_ – 0) = _F_ ( _t_ ) if and only if _F_ is continuous at the point _t_ . 

**62** 1 Probabilities 

If this is not so, then _h_ = _F_ ( _t_ ) – _F_ ( _t_ – 0) > 0, that is, _F_ possesses at _t_ a **jump** of height _h_ > 0. This height is directly connected with the value of P({ _t_ }). 

**Proposition 1.7.12.** _The distribution function F of a probability measure_ P _has a jump of height h_ ≥ 0 _at t_ ∈ R _if and only if_ P({ _t_ }) = _h._ 

**Proof:** Let ( _tn_ ) _n_ ≥1 be a sequence of real numbers increasing monotonely to _t_ . Then, using that P is continuous from above, it follows 

**==> picture [250 x 15] intentionally omitted <==**

Observe that[�][∞] _n_ =1[(] _[t][n]_[,] _[ t]_[] = {] _[t]_[}. This proves the assertion.] ∎ 

**Corollary 1.7.13.** _The function F is continuous at t_ ∈ R _if and only if_ P({ _t_ }) = 0 _._ 

**Example 1.7.14.** Suppose the function _F_ is defined by 

**==> picture [96 x 63] intentionally omitted <==**

Then _F_ fulfils the assumptions of Proposition 1.7.10. Hence there is a probability measure P with _F_ ( _t_ ) = P{(–∞, _t_ ]). What does P look like? 

_Answer:_ The function _F_ has jumps at –1, 0, 1, and 2 with heights 1/3, 1/6, 1/6, and 1/3. Therefore, 

**==> picture [230 x 10] intentionally omitted <==**

hence P is the discrete probability measure concentrated on _D_ = {–1, 0, 1, 2} with P({ _t_ }), _t_ ∈ _D_ , given above. 

Suppose now that P is continuous with density function _p_ . Recall that then 

**==> picture [256 x 24] intentionally omitted <==**

In particular, since _F_ is the function of the upper bound in an integral, it is continuous. 

Next we investigate the question whether we may evaluate the density _p_ knowing _F_ . 

**Proposition 1.7.15.** _Suppose p is continuous at some t_ ∈ R _. Then F is differentiable at t with_ 

**==> picture [86 x 22] intentionally omitted <==**

**63** 

1.7 Distribution Function 

**Proof:** This follows immediately by an application of the fundamental theorem of Calculus to representation (1.64) of _F_ . ∎ 

**Remark 1.7.16.** Let _F_ be the distribution function of a probability measure P. If _F_ is continuous, then P({ _t_ }) = 0 for all _t_ ∈ R. But does this also imply that P is continuous, that is, that P has a density? The answer is negative. There exist probability measures P on (R, B(R)) with a continuous distribution function but without possessing a density. Such probability measures are called **singularly continuous** . 

To get an impression of how such probability measures look, let us shortly sketch the construction of an example. Let _C_ be the Cantor set introduced in Example 1.6.5. The basic idea is to transfer the uniform distribution on [0, 1] to a probability measure P with P( _C_ ) = 1. The transformation is done by the function _f_ defined as follows. If _x_ ∈ [0, 1] is represented as _x_ =[�][∞] _k_ =1 _x_ 2 _[k] k_[with] _[ x][k]_[∈][{0, 1}, then] _[ f]_[(] _[x]_[) =][ �][∞] _k_ =1 23 _x[k] k_[. Note that] _[ f]_ maps [0, 1] into _C_ . If P[˜] denotes the uniform distribution on [0, 1], define the probability measure P by 

**==> picture [118 x 12] intentionally omitted <==**

Then for all _t_ ∈ R we have P({ _t_ }) = 0, but since P( _C_ ) = 1, P cannot have a density. Indeed, such a density should vanish outside _C_ . But, as we saw, the probability of _C_ with respect to the uniform distribution is zero. Hence the only possible density would be _p_ ( _t_ ) = 0, _t_ ∈ R. This contradiction shows that P is not continuous in our sense. 

Assuming a little bit more than the continuity of _F_ , the corresponding probability measure possesses a density (cf. [Coh13]). 

**Proposition 1.7.17.** _Let F be the distribution function of a probability measure_ P _. If F is continuous and continuously differentiable with the exception of at most finitely many points, then_ P _is continuous. That is, there is a density function p such that_ 

**==> picture [163 x 24] intentionally omitted <==**

**Remark 1.7.18.** Proposition 1.7.15 implies _p_ ( _t_ ) = _F_[′] ( _t_ ) for those _t_ where _F_[′] ( _t_ ) exists. If _F_ is not differentiable at _t_ , define _p_ ( _t_ ) somehow, for example, _p_ ( _t_ ) = 0. 

**Example 1.7.19.** For some _!_ , _"_ > 0 define _F_ by 

**==> picture [97 x 29] intentionally omitted <==**

**64** 1 Probabilities 

It is easy to see that this function satisfies the properties of Proposition 1.7.9. Moreover, it is continuous and continuously differentiable on R\{0}. By Proposition 1.7.17 the corresponding probability measure P is continuous and since 

**==> picture [118 x 30] intentionally omitted <==**

a suitable density function is _p_ ( _t_ ) = _F_[′] ( _t_ ), _t_ /= 0, and _p_ (0) = 0. 

## **1.8 Multivariate Continuous Distributions** 

## **1.8.1 Multivariate Density Functions** 

In this section we suppose that K = R _[n]_ . A subset _Q_ ⊂ R _[n]_ is called a (closed, _n_ -dimensional) **box**[17] provided that for some real numbers _ai_ < _bi_ , 1 ≤ _i_ ≤ _n_ , 

**==> picture [268 x 10] intentionally omitted <==**

**Definition 1.8.1.** A Riemann integrable function _p_ : R _[n]_ → R is said to be an _n_ -dimensional **probability density function** or shorter _n_ -dimensional **density function** if _p_ ( _x_ ) ≥ 0 for _x_ ∈ R _[n]_ and, furthermore, 

**==> picture [236 x 23] intentionally omitted <==**

Suppose a box _Q_ is represented with certain _ai_ < _bi_ as in eq. (1.65). Then we set 

**==> picture [295 x 26] intentionally omitted <==**

In analogy to Definition 1.1.15 we introduce now the Borel _3_ -field B(R _[n]_ ). 

**Definition 1.8.2.** Let C be the collection of all boxes in R _[n]_ . Then _3_ (C) := B(R _[n]_ ) de- ~~notes the~~ ~~**Borel**~~ ~~_3_~~ ~~**-feld**~~[18] ~~. In other words, B(R~~ _[n]_ ~~) is the smallest~~ ~~_3_ -feld containing~~ all (closed) boxes in R _[n]_ . Sets in B(R _[n]_ ) are called ( _n_ -dimensional) **Borel sets** . 

> **17** Also called “hyper-rectangle.” 

> **18** Recall that the existence of _3_ (C) was proven in Proposition 1.1.12. 

**65** 

1.8 Multivariate Continuous Distributions 

**Remark 1.8.3.** As in the univariate case there exist several other collections of subsets in R _[n]_ generating B(R _[n]_ ). For example, one may choose the collection of open boxes or the sets, which may be written as 

**==> picture [176 x 9] intentionally omitted <==**

With the previous notations, the following multivariate extension theorem is valid. Compare Proposition 1.5.6 for the univariate case. 

**Proposition 1.8.4.** _Let_ P _be defined on boxes by eq._ (1.66) _. Then_ P _admits a unique extension to a probability measure_ P _on_ B(R _[n]_ ) _._ 

**Definition 1.8.5.** A probability measure P on B(R _[n]_ ) is called **continuous** provided that there exists a probability density _p_ : R _[n]_ → R such that P( _Q_ ) = � _Q[p]_[(] _[x]_[)][ d] _[x]_[ for] all boxes _Q_ ⊆ R _[n]_ . The function _p_ is said to be the **density function** or simply **density** of P. 

**Remark 1.8.6.** It is easy to see that the validity of eq. (1.66) for all boxes is equivalent to the following. If _tj_ ∈ R and _Bt_ 1, _..._ , _tn_ := (–∞, _t_ 1] × ⋅⋅⋅× (–∞, _tn_ ], then 

**==> picture [329 x 27] intentionally omitted <==**

Thus P is continuous if and only if eq. (1.67) is satisfied for all _tj_ ∈ R. 

Let us first give an example of a multivariate probability density function. 

**Example 1.8.7.** Regard _p_ : R[3] → R defined by 

**==> picture [188 x 30] intentionally omitted <==**

Of course, _p_ ( _x_ ) ≥ 0 for _x_ ∈ R[3] . Moreover, 

**==> picture [240 x 58] intentionally omitted <==**

**66** 1 Probabilities 

hence it is a density function on R[3] . For example, if P is the generated probability measure, then 

**==> picture [217 x 36] intentionally omitted <==**

## **1.8.2 Multivariate Uniform Distribution** 

Our next aim is the introduction and the investigation of a special multivariate distribution, the _uniform distribution_ on a set _K_ in R _[n]_ . To do so we remember as we defined the uniform distribution on an interval _I_ in R. Its density _p_ is given by 

**==> picture [69 x 30] intentionally omitted <==**

Here | _I_ | denotes the length of the interval _I_ . Let now _K_ ⊂ R _[n]_ be bounded. In order to introduce a similar density for the uniform distribution on _K_ , the length of the underlying set has to be replaced by the _n_ -dimensional volume, which we will denote by vol _n_ ( _K_ ). But how is this volume defined? 

To answer this question let us first investigate a box _Q_ represented as in eq. (1.65). It is immediately clear that its _n_ -dimensional volume is evaluated by 

**==> picture [90 x 29] intentionally omitted <==**

If _n_ = 1, then _Q_ is an interval and its one-dimensional volume is nothing else as its length. For _n_ = 2 the box _Q_ is the rectangle [ _a_ 1, _b_ 1] × [ _a_ 2, _b_ 2] and 

**==> picture [108 x 10] intentionally omitted <==**

coincides with the area of _Q_ . If _n_ = 3, then vol3( _Q_ ) is the ordinary volume of bodies in R[3] . 

For arbitrary _K_ ⊂ R _[n]_ the definition of its volume vol _n_ ( _K_ ) is more involved. Let us shortly sketch one way how this can be done. Setting 

**==> picture [277 x 35] intentionally omitted <==**

at least for Borel sets _K_ ⊆ R _[n]_ a suitable volume is defined. In the case of “ordinary” sets as balls, ellipsoids, or similar bodies this approach leads to the known values. Background is the basic formula 

**==> picture [238 x 28] intentionally omitted <==**

**67** 

1.8 Multivariate Continuous Distributions 

valid for Borel sets _K_ ⊆ R _[n]_ . For example, if _K_ is the cube in R[2] with corner points (1, 0), (0, 1), (–1, 0), and (0, –1), then 

**==> picture [273 x 67] intentionally omitted <==**

**Example 1.8.8.** Let _Kn_ ( _r_ ) be the _n_ -dimensional ball of radius _r_ > 0, that is, 

**==> picture [266 x 12] intentionally omitted <==**

If 

**==> picture [117 x 10] intentionally omitted <==**

denotes the _n_ -dimensional volume of this ball, an easy change of variables implies _Vn_ ( _r_ ) = _Vn_ ⋅ _r[n]_ , where _Vn_ = _Vn_ (1). But for _Kn_ = _Kn_ (1) eq. (1.69) gives 

**==> picture [274 x 69] intentionally omitted <==**

Hence, by _Vn_ –1( _r_ ) = _r[n]_[–1] _Vn_ –1(1) = _r[n]_[–1] _Vn_ –1 we obtain 

**==> picture [241 x 24] intentionally omitted <==**

The change of the variables _s_ = _y_[1/2] , thus d _s_ = 2[1] _[y]_[–1/2][ d] _[y]_[, yields] 

**==> picture [216 x 65] intentionally omitted <==**

Hereby we used eq. (1.59) as well as A(1/2) = ~~[√]~~ _0_ . Starting with _V_ 1 = 2, a recursive application of the last formula finally leads to 

**==> picture [223 x 32] intentionally omitted <==**

**68** 1 Probabilities 

If we distinguish between even and odd dimensions, properties of the A-function imply 

**==> picture [190 x 25] intentionally omitted <==**

where (2 _k_ + 1)!! = 1 ⋅ 3 ⋅ 5 ⋅⋅⋅ (2 _k_ – 1)(2 _k_ + 1). 

After the question about the volume is settled we are now in the position to introduce the uniform distribution on bounded Borel sets in R _[n]_ . Thus let _K_ ⊆ R _[n]_ be a bounded Borel set in R _[n]_ with volume vol _n_ ( _K_ ). Define _p_ : R _[n]_ → R by 

**==> picture [224 x 29] intentionally omitted <==**

**Proposition 1.8.9.** _The function p defined by eq._ (1.70) _is an (n-dimensional) probability density function._ 

**Proof:** By virtue of eq. (1.69) follows 

**==> picture [244 x 56] intentionally omitted <==**

Since _p_ ( _x_ ) ≥ 0 if _x_ ∈ R _[n]_ , as asserted, _p_ is a probability density function. 

∎ 

**Definition 1.8.10.** The probability measure P on (R _[n]_ , B(R _[n]_ )) with density _p_ given by eq. (1.70) is said to be the (multivariate) **uniform distribution on** _K_ . 

Let P be the uniform distribution on _K_ . How do we get P( _B_ ) for a Borel set _B_ ? Let us first assume _B_ ⊆ _K_ . Then 

**==> picture [246 x 30] intentionally omitted <==**

If _B_ ⊆ R _[n]_ is arbitrary, that is, _B_ is not necessarily a subset of _K_ , by P( _B_ ) = P( _B_ ∩ _K_ ) it follows that[19] 

**19** This is an alternative way to introduce the uniform distribution on _K_ . 

**69** 

1.8 Multivariate Continuous Distributions 

**==> picture [82 x 24] intentionally omitted <==**

If _n_ = 1 and _K_ is an interval the last formula coincides with eq. (1.45). 

**Example 1.8.11.** Two friends agree to meet each other in a restaurant between 1 and 2 pm. Both friends go to the restaurant randomly during this hour. After they arrive they wait 20 minutes each. What is the probability that they meet each other? 

_Answer:_ Let _t_ 1 be the moment where the first of the two friends enters the restaurant, while _t_ 2 is the arrival time of the second one. They arrive independently of each other, thus we may assume that the point _t_ := ( _t_ 1, _t_ 2) is uniformly distributed in the square _Q_ := [1, 2][2] . Observing that 20 minutes are a third of an hour, they meet each other if and only if | _t_ 1 – _t_ 2| ≤ 1/3. 

Setting _B_ := {( _t_ 1, _t_ 2) ∈ R[2] : | _t_ 1 – _t_ 2| ≤ 1/3}, it is easy to see that vol2( _B_ ∩ _Q_ ) = 5/9. Hence, if P is the uniform distribution on _Q_ , because of vol2( _Q_ ) = 1 it follows P( _B_ ) = 5/9. Therefore, the probability that the friends meet each other equals 5/9. 

**Example 1.8.12.** Suppose _n_ particles are uniformly distributed in a ball _KR_ of radius _R_ > 0. Let _Kr_ be a smaller ball of radius _r_ > 0 contained in _KR_ . Find the probability that exactly _k_ of the _n_ particles are inside _Kr_ for some _k_ = 0, _. . ._ , _n_ . 

_Answer:_ In a first step we determine the probability that a single particle is in _Kr_ . Since we assumed that the particles are uniformly distributed in _KR_ , this probability equals 

**==> picture [142 x 24] intentionally omitted <==**

For each of the _n_ particles this _p_ is the “success” probability to be inside _Kr_ , hence the number of particles in _Kr_ is _Bn_ , _p_ -distributed with _p_ = ( _r_ / _R_ )[3] . Thus, 

**==> picture [299 x 27] intentionally omitted <==**

If the number _n_ of particles is big and _r_ is much smaller than _R_ , then the number of particles in _Kr_ is approximately Pois _+_ distributed, where _+_ = _n p_ = _[nr] R_[3][3][. In other words,] 

**==> picture [168 x 27] intentionally omitted <==**

**70** 1 Probabilities 

**Example 1.8.13 (Buffon’s needle test).** Take a needle of length _a_ < 1 and throw it randomly on a lined sheet of paper. Say the distance between two lines on the paper is 1. Find the probability that the needle cuts a line. 

_Answer:_ What is random in this experiment? Choose the two lines such that between them the midpoint of the needle lies. Let _x_ ∈ [0, 1] be the distance of the midpoint of the needle to the lower line. Furthermore, denote by _(_ ∈ [– _0_ /2, _0_ /2] the angle of the needle to a line perpendicularly to the lines on the paper. For example, if _(_ = 0, then the needle is perpendicular to the lines on the paper while for _(_ = ± _0_ /2 it lies parallel. 

Hence, to throw a needle randomly is equivalent to choosing a point ( _(_ , _x_ ) uniformly distributed in _K_ = [– _0_ /2, _0_ /2] × [0, 1]. 

The needle cuts the lower line if and only if _[a]_ 2[cos] _[ (]_[≥] _[x]_[ and it cuts the upper line] provided that _[a]_ 2[cos] _[ (]_[ ≥][1 –] _[ x]_[.] If 

**==> picture [266 x 20] intentionally omitted <==**

then we get 

**==> picture [218 x 23] intentionally omitted <==**

But it follows 

**==> picture [134 x 26] intentionally omitted <==**

hence 

**==> picture [46 x 20] intentionally omitted <==**

**Remark 1.8.14.** Suppose we throw the same needle _n_ times. Let _rn_ be the relative frequency of the occurrence of _A_ , that is, 

**==> picture [214 x 21] intentionally omitted <==**

As mentioned in Section 1.1.3, if _n_ →∞, then _rn_ approaches P( _A_ ) =[2] _0[a]_[. Thus for large] _[ n]_ we have _rn_ ≈[2] _0[a]_[or, equivalently,] _[ 0]_[ ≈][2] _rn[a]_[. Consequently, throwing the needle sufficiently] often,[2] _rn[a]_[should be close to] _[ 0]_[.] 

**71** 

1.9[⋆] Products of Probability Spaces 

## **1.9** ⋆ **Products of Probability Spaces** 

## **1.9.1 Product** _**3**_ **-Fields and Measures** 

Suppose we execute _n_ (maybe different) random experiments so that the outcomes do not depend on each other. In order to describe these _n_ experiments two different approaches are possible. Firstly, we record each single result separately, that is, we have _n_ (maybe different) probability spaces (K1, A1, P1) to (K _n_ , A _n_ , P _n_ ) modeling the outcomes of the first up to the _n_ th experiment. 

A second possible approach is that we combine the _n_ experiments into a single one. Thus, instead of _n_ different outcomes _9_ 1 to _9n_ , we observe now a vector _9_ = ( _9_ 1, _. . ._ , _9n_ ). The sample space in this approach is given by K = K1 × ⋅⋅⋅× K _n_ . 

**Example 1.9.1.** When rolling a die _n_ times the outcome is a series of _n_ numbers _9_ 1 to _9n_ , each in {1, _. . ._ , 6}. Now, imagine we have a die with 6 _[n]_ equally likely faces. On these faces, all possible sequences of length _n_ with entries from {1, _. . ._ , 6} are written. Roll this die **once** . The first experiment may be described by _n_ probability spaces, one for each roll. The second experiment involves only one probability space. Nevertheless, both experiments lead to the same result, a random sequence of numbers from 1 to 6. 

It is intuitively clear that both approaches to this experiment (rolling a die _n_ times) are equivalent; they differ only by the point of view. But how to come from one model to the other? One direction is immediately clear. If the random result is a vector _9_ = ( _9_ 1, _. . ._ , _9n_ ), then its coordinates may be taken as the results of the single experiments[20] . But how about the other direction? That is, we are given _n_ probability spaces (K1, A1, P1), _. . ._ , (K _n_ , A _n_ , P _n_ ) and have to construct a model for the joint execution of these experiments. 

Of course, the “new” sample space is 

**==> picture [214 x 10] intentionally omitted <==**

but what are A and P ? We start with the construction of the product _3_ -field. 

**Definition 1.9.2.** Let A _j_ be _3_ -fields on K _j_ , 1 ≤ _j_ ≤ _n_ . Set K = K1 × ⋅⋅⋅× K _n_ . Then 

**==> picture [124 x 11] intentionally omitted <==**

is called the **product** _**3**_ **-field** of A1 to A _n_ . It is denoted by A = A1 ⊗⋅⋅⋅⊗A _n_ . 

> **20** Of course, one still has to verify that the distribution of the coordinates is the same as in the single experiments. But before we can do this we need a probability measure describing the distribution of the vectors (cf. Proposition 1.9.8). 

**72** 1 Probabilities 

**Remark 1.9.3.** In other words, A is the smallest _3_ -field containing measurable rectangle sets, that is, sets of the form _A_ 1 × ⋅⋅⋅× _An_ with _Aj_ ∈A _j_ , 1 ≤ _j_ ≤ _n_ . 

It is easy to see that P(K1) ⊗⋅⋅⋅⊗P(K _n_ ) = P(K). A more complicated example is as follows. 

**Proposition 1.9.4.** _Suppose_ K1 = ⋅⋅⋅ = K _n_ = R _, hence_ K = R _[n] . Then the 3-field_ B(R _[n]_ ) _of Borel sets in_ R _[n] is the n-fold product of the 3-fields_ B(R) _of Borel sets in_ R _, that is,_ 

**==> picture [120 x 25] intentionally omitted <==**

**Proof:** We only give a sketch of the proof. Let _Q_ be a box as in eq. (1.65). Then _Q_ = _A_ 1 × ⋅⋅⋅× _An_ , where the _Aj_ s are intervals, hence in B(R). By the construction of the product _3_ -field it follows that _Q_ ∈B(R) ⊗⋅⋅⋅⊗B(R). But B(R _[n]_ ) is the smallest _3_ -field containing all boxes, which lets us conclude 

**==> picture [118 x 10] intentionally omitted <==**

The inclusion in the other direction may be proved as follows: fix _a_ 2 < _b_ 2 to _an_ < _bn_ and let 

**==> picture [206 x 10] intentionally omitted <==**

It is not difficult to prove that C1 is a _3_ -field. If _C_ = [ _a_ 1, _b_ 1], then _C_ × [ _a_ 2, _b_ 2] × ⋅⋅⋅ [ _an_ , _bn_ ] is a box, thus in B(R _[n]_ ). Consequently, C1 contains closed intervals, hence, since B(R) is the smallest _3_ -field with this property, it follows C1 = B(R). This tells us that for all _B_ 1 ∈B(R) and all _aj_ < _bj_ 

**==> picture [152 x 10] intentionally omitted <==**

In a next step fix _B_ 1 ∈B(R) and _a_ 3 < _b_ 3 up to _an_ < _bn_ and set 

**==> picture [226 x 11] intentionally omitted <==**

By the same arguments as before, but now using the first step, we get C2 = B(R), that is, 

**==> picture [157 x 10] intentionally omitted <==**

for all _B_ 1, _B_ 2 ∈B(R) and _aj_ < _bj_ . 

Iterating further we finally obtain that for all _Bj_ ∈B(R) it follows that 

**==> picture [94 x 10] intentionally omitted <==**

**73** 

1.9[⋆] Products of Probability Spaces 

Since B(R)⊗⋅⋅⋅⊗B(R) = _3_ { _B_ 1 × ⋅⋅⋅× _Bn_ : _Bj_ ∈B(R)} is the smallest _3_ -field containing sets _B_ 1 × ⋅⋅⋅× _Bn_ , this implies 

**==> picture [114 x 10] intentionally omitted <==**

and completes the proof. 

∎ 

Let us now turn to the probability measure P on (K, A) that describes the combined experiment. 

**Definition 1.9.5.** Let (K1, A1, P1) to (K _n_ , A _n_ , P _n_ ) be _n_ probability spaces. Define K by eq. (1.71) and endow it with the product _3_ -field A = A1 ⊗⋅⋅⋅⊗A _n_ . A probability measure P on (K, A) is called the **product measure** of P1, _. . ._ , P _n_ if 

**==> picture [279 x 11] intentionally omitted <==**

**==> picture [223 x 10] intentionally omitted <==**

**==> picture [95 x 25] intentionally omitted <==**

It is not clear at all whether product measures exist, and if this is so, whether condition (1.72) determines them uniquely. The next result shows that the answer to both questions is affirmative. Unfortunately, the proof is too complicated to be presented here. The idea is quite similar to that used in the introduction of volumes in eq. (1.68). The boxes appearing there have to be replaced by rectangle sets _A_ 1 ×⋅× _An_ with _Aj_ ∈A _j_ and the volume of the boxes by P1( _A_ 1) ⋅⋅⋅ P _n_ ( _An_ ). We refer to [Dur10], Section 1.7, or [Coh13], for a detailed proof for the existence (and uniqueness) of product measures. 

**Proposition 1.9.6.** _Let_ (K1, A1, P1), _. . ._ , (K _n_ , A _n_ , P _n_ ) _be probability spaces. Define_ K _by eq._ (1.71) _and let_ A _be the product 3-field of the_ A _j. Then there is a unique probability measure_ P _on_ (K, A) _satisfying eq._ (1.72) _. Hence, the product measure_ P = P1 ⊗⋅⋅⋅⊗ P _n always exists and is uniquely determined by eq._ (1.72) _._ 

**Corollary 1.9.7.** _Let_ P1, _. . ._ , P _n be probability measures on_ (R, B(R)) _. Then there is a unique probability measure_ P _on_ (R _[n]_ , B(R _[n]_ ) _such that_ 

**==> picture [236 x 11] intentionally omitted <==**

**Proof:** The proof is a direct consequence of Propositions 1.9.6 and 1.9.4. Indeed, take P = P1 ⊗⋅⋅⋅⊗ P _n_ and observe that B(R _[n]_ ) = B(R) ⊗⋅⋅⋅⊗B(R). ∎ 

**74** 1 Probabilities 

Let us shortly come back to the question asked at the beginning of this section. Suppose we observe a vector _9_ = ( _9_ 1, _. . ._ , _9n_ ). How are the coordinates distributed? 

**Proposition 1.9.8.** _Let_ (K, A, P) _be the product probability space of_ (K1, A1, P1) _to_ (K _n_ , A _n_ , P _n_ ) _. If j_ ≤ _n and A_ ∈A _j, then_ 

**==> picture [150 x 11] intentionally omitted <==**

**Proof:** Observe that 

**==> picture [256 x 11] intentionally omitted <==**

thus eq. (1.72) implies 

**==> picture [316 x 11] intentionally omitted <==**

as asserted. 

∎ 

How do we get product measures in concrete cases? We answer this question for discrete and continuous probability measures separately. 

## **1.9.2 Product Measures: Discrete Case** 

Let K1 to K _n_ be either finite or countably infinite sets. Given probability measures P _j_ defined on P(K _j_ ), 1 ≤ _j_ ≤ _n_ , the following result characterizes the product measure of the P _j_ s. 

**Proposition 1.9.9.** P _is the product measure of_ P1, _. . ._ , P _n if and only if_ 

**==> picture [302 x 10] intentionally omitted <==**

**Proof:** One direction is easy. Indeed, if P = P1 ⊗⋅⋅⋅⊗ P _n_ , given _9_ = ( _9_ 1, _. . ._ , _9n_ ) ∈ K set _A_ = { _9_ } and _Aj_ = { _9j_ }. Then _A_ = _A_ 1 × ⋅⋅⋅× _An_ , hence 

**==> picture [236 x 10] intentionally omitted <==**

proving eq. (1.73). 

To verify the other implication let P be a probability measure on (K, P(K)) satisfying (1.73). We have to show that P fulfills eq. (1.72). Thus choose arbitrary _Aj_ ⊆ K _j_ and set _A_ = _A_ 1 × ⋅⋅⋅× _An_ . By applying eq. (1.73) it follows 

**75** 

1.9[⋆] Products of Probability Spaces 

**==> picture [243 x 90] intentionally omitted <==**

This being true for all _Aj_ ⊆ K _j_ shows that P = P1 ⊗⋅⋅⋅⊗ P _n_ , and the proof is complete. ∎ 

**Summary:** In the discrete case the product measure is characterized as follows. Given _A_ ⊆ K, then 

**==> picture [220 x 24] intentionally omitted <==**

**Example 1.9.10.** Suppose two players, say _U_ and _V_ , each toss simultaneously a biased coin. At both coins appears “0” (failure) with probability 1 – _p_ and “1” (success) with probability _p_ . The pair ( _k_ , _l_ ) ∈ N[2] occurs if player _U_ has his first success in trial _k_ and player _V_ in trial _l_ . Each single experiment is described by the geometric distribution _Gp_ , hence the model for the combined experiment is (N[2] , P(N[2] ), _G_[⊗] _p_[2][).] Here 

**==> picture [245 x 23] intentionally omitted <==**

For example, if _A_ = {( _k_ , _k_ ) : _k_ ≥ 1}, then 

**==> picture [195 x 28] intentionally omitted <==**

Thus in the case of a fair coin, the probability that both players have their first success at the same time equals 1/3. 

**Example 1.9.11.** Toss a biased coin _n_ times. Say the coin is labeled with “0” and “1” and _p_ ∈ [0, 1] is the probability of the occurrence of “1.” Recording each single result separately the describing probability spaces are ({0, 1}, P({0, 1}), P _j_ ), 1 ≤ _j_ ≤ _n_ , with P _j_ ({1}) = _p_ . Which probability space does the combined result describe? 

**76** 1 Probabilities 

_Answer:_ Of course, the sample space is {0, 1} _[n]_ with _3_ -field P(K). Let _9_ = ( _9_ 1, _. . ._ , _9n_ ) be an arbitrary vector in K. Then by Proposition 1.9.9 the product measure P of the P _j_ s is characterized by 

**==> picture [176 x 12] intentionally omitted <==**

where _k_ = #{ _j_ ≤ _n_ : _9j_ = 1} =[�] _[n] j_ =1 _[9][j]_[ .] For example, tossing the coin five times, the sequence (0, 0, 1, 1, 0) occurs with probability _p_[2] (1 – _p_ )[3] . 

## **1.9.3 Product Measures: Continuous Case** 

Here we assume K1 = ⋅⋅⋅ = K _n_ = R, hence the product sample space is K = R _[n]_ . Furthermore, each K _j_ = R is endowed with the Borel _3_ -field. Because of Proposition 1.9.4 the product _3_ -field on K = R _[n]_ is given by B(R _[n]_ ). 

The next proposition characterizes the product measure of continuous probability measures. 

**Proposition 1.9.12.** _Let_ P1, _. . ._ , P _n be probability measures on_ (R, B(R)) _with respective density functions p_ 1, _. . ._ , _pn, that is,_ 

**==> picture [142 x 25] intentionally omitted <==**

_Define p_ : R _[n]_ → [0, ∞) _by_ 

**==> picture [273 x 11] intentionally omitted <==**

_The product measure_ P1 ⊗⋅⋅⋅⊗ P _n is continuous with (n-dimensional) density p defined by_ (1.74) _. In other words, for each Borel set A_ ⊆ R _[n] holds_ 

**==> picture [304 x 36] intentionally omitted <==**

**Proof:** First note that _p_ is a density of the product measure P1 ⊗⋅⋅⋅⊗ P _n_ if 

**==> picture [128 x 29] intentionally omitted <==**

**77** 

1.9[⋆] Products of Probability Spaces 

for all boxes _Q_ = [ _a_ 1, _b_ 1] × ⋅⋅⋅× [ _an_ , _bn_ ]. But this is an immediate consequence of 

**==> picture [294 x 71] intentionally omitted <==**

This completes the proof. 

∎ 

Because of its importance let us explain through several examples how Proposition 1.9.12 applies. Further applications, for example, the characterization of independent random variables, will follow in Sections 3 and 8. 

**Example 1.9.13.** Let the probability measures P _j_ , 1 ≤ _j_ ≤ _n_ , be uniform distributions on [ _!j_ , _"j_ ]. Thus 

**==> picture [105 x 29] intentionally omitted <==**

henceforth, if _x_ = ( _x_ 1, _. . ._ , _xn_ ), then 

**==> picture [202 x 30] intentionally omitted <==**

Here _K_ ⊆ R _[n]_ is the box [ _!_ 1, _"_ 1] × ⋅⋅⋅× [ _!n_ , _"n_ ]. Since[�] _j_ ≤ _n_[(] _["][j]_[ –] _[ !][j]_[) = vol] _[n]_[(] _[K]_[), it follows] that the product measure P1 ⊗⋅⋅⋅⊗ P _n_ is nothing else as the ( _n_ -dimensional) uniform distribution on _K_ as introduced in[21] Definition 1.8.10. 

**Summary:** The product measure of _n_ uniform distributions on intervals [ _!j_ , _"j_ ] is the uniform distribution on the box [ _!_ 1, _"_ 1] × ⋅⋅⋅× [ _!n_ , _"n_ ]. 

**Example 1.9.14.** Assume now P1 = ⋅⋅⋅ = P _n_ = _E+_ , that is, we want to describe the product of _n_ exponential distributions with parameter _+_ > 0. Since _pj_ ( _s_ ) = _+_ e[–] _[+][s]_ if _s_ ≥ 0 and _pj_ ( _s_ ) = 0 if _s_ < 0, their product _E+_[⊗] _[n]_ possesses the density 

**==> picture [194 x 29] intentionally omitted <==**

Which random experiment does _E+_[⊗] _[n]_ describe? Suppose we have _n_ light bulbs of the same type with lifetime distributed according to _E+_ . Switch on all _n_ bulbs at once and 

> **21** This result was already used in Example 1.8.11. Indeed, the arrival times _t_ 1 and _t_ 2 were described by the uniform distributions on [1, 2], thus the pair _t_ = ( _t_ 1, _ts_ ) is distributed according to the product measure, which is the uniform distribution on [1, 2] × [1, 2]. 

**78** 1 Probabilities 

record the times _t_ 1, _. . ._ , _tn_ where the first bulb, the second, and so on burns out. If _t_ = ( _t_ 1, _. . ._ , _tn_ ) ∈ R _[n]_ denotes the generated vector of these times, then for Borel sets _A_ ⊆ [0, ∞) _[n]_ , 

**==> picture [198 x 23] intentionally omitted <==**

For example, if we want to compute the probability for 

**==> picture [152 x 10] intentionally omitted <==**

that is, the second bulb burns longer than the first one, the third longer than the second, and so on, then 

**==> picture [262 x 34] intentionally omitted <==**

Iterative integration leads to _E+_[⊗] _[n]_[(] _[A]_[) = 1/] _[n]_[!. This is more or less obvious by the follow-] ing observation. Each order of the times of failure is equally likely. And since there are _n_ ! different ways to order these times, each order has probability 1/ _n_ !. In particular, this is true for the order _t_ 1 ≤⋅⋅⋅≤ _tn_ . 

Next is given another example of a product measure that will play a crucial role in Sections 6 and 8. 

**Example 1.9.15.** Let P1, _. . ._ , P _n_ be standard normal distributions. The corresponding densities are 

**==> picture [128 x 23] intentionally omitted <==**

Thus, by eq. (1.74) the density _p_ of their product N (0, 1)[⊗] _[n]_ coincides with 

**==> picture [166 x 22] intentionally omitted <==**

where | _x_ | = �� _nj_ =1 _[x] j_[2] �1/2 denotes the Euclidean distance of the vector _x_ to 0 (compare Section A.4). 

**Definition 1.9.16.** The probability measure N (0, 1)[⊗] _[n]_ on B(R _[n]_ ) is called the _n_ - dimensional or **multivariate standard normal distribution** . It is described by 

**==> picture [146 x 23] intentionally omitted <==**

**79** 

1.10 Problems 

**==> picture [215 x 99] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>1<br>–2 Lyane, LYS 0<br>–1<br>HELI<br>0 . –1<br>1 *,<br>2 –2<br>**----- End of picture text -----**<br>


**Figure 1.10:** The density of the two-dimensional standard normal distribution. 

**Example 1.9.17.** Finally we describe the _n_ -fold product measure of the normal distribution N ( _,_ , _3_[2] ) with _,_ ∈ R and _3_[2] > 0. The densities are 

**==> picture [109 x 23] intentionally omitted <==**

⃗ hence, as in Example 1.9.15, setting with _,_ = ( _,_ , _. . ._ , _,_ ) ∈ R _[n]_ , the product N ( _,_ , _3_[2] )[⊗] _[n]_ may be represented as 

**==> picture [289 x 23] intentionally omitted <==**

## **1.10 Problems** 

**Problem 1.1.** Let _A_ , _B_ , and _C_ be three events in a sample space K. Express the following events in terms of these sets: 

- [Only] _[ A]_[ occurs.] 

- [At least one of the three events occurs.] 

- [At most one of the three events occurs.] 

- [Exactly two of the events occur.] 

- _[A]_[ and] _[ B]_[ occur, but] _[ C]_[ does not.] 

- [At least two of the events occur.] 

- [None of the events occurs.] 

- [Not more than two of the events occur.] 

**Problem 1.2.** Suppose an urn contains black and white balls. Successively one draws _n_ balls out of the urn. The event _Aj_ occurs if the ball drawn in the _j_ th trial is white. Hereby 1 ≤ _j_ ≤ _n_ . Express the following events _B_ 1, _. . ._ , _B_ 4 in terms of the _Aj_ s: 

**80** 1 Probabilities 

_B_ 1 = {All drawn balls are white} 

_B_ 2 = {At least one of the balls is white} 

_B_ 3 = {Exactly one of the drawn balls is white} 

_B_ 4 = {All _n_ balls possess the same color} 

Determine the cardinalities #( _Bj_ ), _j_ = 1, _. . ._ , 4. 

**Problem 1.3.** Let P be a probability measure on (K, A). Given _A_ , _B_ ∈A show that 

**==> picture [138 x 10] intentionally omitted <==**

**Problem 1.4.** The events _A_ and _B_ possess the probabilities P( _A_ ) = 1/3 and P( _B_ ) = 1/4. Moreover, we know that P( _A_ ∩ _B_ ) = 1/6. Compute P( _A[c]_ ), P( _A[c]_ ∪ _B_ ), P( _A_ ∪ _B[c]_ ), P( _A_ ∩ _B[c]_ ), P( _A_ B _B_ ), and P( _A[c]_ ∪ _B[c]_ ). 

**Problem 1.5 (Inclusion–exclusion formula).** Let (K, A, P) be a probability space and let _A_ 1, _. . ._ , _An_ ∈A be some (not necessarily disjoint) events. Prove that 

**==> picture [216 x 30] intentionally omitted <==**

_Hint:_ One way to prove this is by induction over _n_ , thereby using Proposition 1.2.3. 

**Problem 1.6.** Use Problem 1.5 to investigate the following question: The numbers from 1 to _n_ are ordered randomly. All orderings are equally likely. What is the probability that there exists an integer _m_ ≤ _n_ so that _m_ is at position _m_ of the ordering? Determine the limit of this probability as _n_ →∞. 

Still another version of this problem. Suppose _n_ persons attend a Christmas party. Each of the _n_ participants brings a present with him. These presents are collected, mixed, and then randomly distributed among the guests. Compute the probability that at least one of the participants gets his own present. 

**Problem 1.7.** Suppose in an urn are _N_ balls; _k_ are white, _l_ are red, and _m_ are black. Thus, _k_ + _l_ + _m_ = _N_ . Choose _n_ balls out of the urn. Find a formula for the probability that among the _n_ chosen balls are those of all three colors. Investigate this problem if 1. the chosen ball is always replaced and 

2. if _n_ ≤ _N_ and the balls are not replaced. 

_Hint:_ If _A_ is the event that all three colors appear then compute P( _A[c]_ ). To this end write _A[c]_ = _A_ 1 ∪ _A_ 2 ∪ _A_ 3 with suitable _Aj_ s and apply Proposition 1.2.4. 

**81** 

1.10 Problems 

**Problem 1.8.** Suppose events _A_ and _B_ occur both with probability 1/2. Prove that then 

**==> picture [219 x 10] intentionally omitted <==**

Does (1.76) remain valid assuming P( _A_ ) + P( _B_ ) = 1 instead of P( _A_ ) = P( _B_ ) = 2[1][?] 

**Problem 1.9.** Three men and three women sit down randomly on six chairs in a row. Find the probability that the three men and the three women sit side by side. What is the probability that next to each woman sits a man (to the right or to the left)? 

**Problem 1.10.** Let (K, A, P) be a probability space. Prove the following: Whenever events _A_ 1, _A_ 2, _. . ._ in A satisfy P( _A_ 1) = P( _A_ 2) = ⋅⋅⋅ = 1, then this implies 

**==> picture [62 x 29] intentionally omitted <==**

**Problem 1.11. (Paradox of Chevalier de Méré).** Chevalier de Méré mentioned that when rolling three fair nondistinguishable dice there are 6 different possibilities for obtaining either 11 or 12 as the sum. Thus he concluded that both events (sum equals 11 or sum equals 12) should be equally likely. But experiments showed that this is not the case. Why he was wrong and what are the correct probabilities for both events? 

**Problem 1.12.** A man has forgotten an important phone number. He only remembers that the seven-digit number contained three times “1” and “4” and “6” twice each. He dials the seven numbers in random order. Find the probability that he dialed the correct one. 

**Problem 1.13.** In an urn are _n_ black and _m_ red balls. One draws successively **all** _n_ + _m_ balls (without replacement). What is the probability that the ball chosen last is red? 

**Problem 1.14.** A man has in his pocket _n_ keys to open a door. Only one of the keys fits. He tries the keys one after the other until he has chosen the correct one. Given an integer _k_ compute the probability that the correct key is the one chosen in the _k_ th trial. 

Evaluate this probability in each of the two following cases: 

- The man always discards wrong keys. 

- The man does not discard them, that is, he puts back wrong keys. 

**Problem 1.15 (Monty Hall problem)** . At the end of a quiz the winner has the choice between three doors, say _A_ , _B_ , and _C_ . Behind two of the doors there is a goat, behind the third one a car. His prize is what is behind the chosen door. 

Say the winner has chosen door _A_ . Then the quizmaster (who knows what is behind each of the three doors) opens one of the two remaining doors (in our case either 

**82** 1 Probabilities 

door _B_ or door _C_ ) and shows that there is a goat behind it. After that the quizmaster asks the candidate whether or not he wants to revise his decision, that is, for example, if _B_ was opened, to switch from _A_ to _C_ , or if he furthermore chooses door _A_ . Find the probabilities to win the car in both cases (switching or nonswitching). 

**Problem 1.16.** In a lecture room are _N_ students. Evaluate the probability that at least two of the students were born at the same day of a year (day and month of their births are the same, but not necessarily the year). Hereby disregard leap years and assume that all days in a year are equally likely. How big must _N_ be in order that this probability is greater than 1/2 ? 

**Problem 1.17.** In an urn are balls labeled from 0 to 6 so that all numbers are equally likely. Choose successively and with replacement three balls. Find the probability that the three observed numbers sum up to 6. 

**Problem 1.18.** When sending messages from A to B on average 3% are transmitted falsely. Suppose 300 messages are sent. What is the probability that at least three messages are transmitted falsely? Evaluate the exact probability by using the binomial distribution as well as the approximate probability by using the Poisson distribution. Compute the probability (exact and approximative one) that all messages arrive correctly. 

**Problem 1.19.** The number of accidents in a city per week is assumed to be Poisson distributed with parameter 5. Find the probability that next week there will be either two or three accidents. How likely is that there will be no accidents? 

**Problem 1.20.** In a room are 12 men and 8 women. One randomly chooses 5 of the 20 persons. Given _k_ ∈ {0, _. . ._ , 5}, what is the probability that among the five chosen are exactly _k_ women? How likely is it that among the five persons are more women than men? 

**Problem 1.21.** Two players _A_ and _B_ take turns rolling a die. The first to roll a “6” wins. Player _A_ starts. Find the probability that _A_ wins. Suppose now there is a third player _C_ and the order of rolling the die is given by _ABCABCA_ ⋅⋅⋅ . Find each players probability of winning. 

**Problem 1.22.** Two players, say _A_ and _B_ , toss a biased coin where “head” appears with probability 0 < _p_ < 1. Winner is who gets the first “head”. _A_ starts, then _B_ tosses twice, then again _A_ once, _B_ twice, and so on. Determine the number _p_ for which the game is fair, that is, the probability that _A_ (or _B_ ) wins is 1/2. 

**Problem 1.23.** In an urn are 50 white and 200 red balls. 

1.10 Problems **83** 

- (1) Take out 10 balls **with** replacement. What is the probability to observe four white balls? Give the exact value via the binomial distribution as well as the approximated one using the related Poisson distribution. 

- (2) Next choose 10 balls **without** replacement. What is the probability to get four white balls in this case? 

- (3) The number of balls in the urn is as above. But now we choose the balls with replacement until for the first time a white ball shows up. Find the probability of the following events: 

   - (a) The first white ball shows up in the fourth trial. 

   - (b) The first white ball appears strictly after the third trial. 

   - (c) The first white ball is observed in an even number of trials, that is, in the second or in the fourth or in the sixth, and so on trial. 

**Problem 1.24.** Place successively and independently four particles into five boxes. Thereby each box is equally likely. Find the probabilities of the following events: 

_A_ := {Each box contains at most one particle} and _B_ := {All 4 particles are in the same box}. 

**Problem 1.25.** Investigate the following generalization of Example 1.4.44: in urn _U_ 0 are _M_ balls and in urn _U_ 1 are _N_ balls for some _N_ , _M_ ≥ 1. Choose _U_ 0 with probability 1– _p_ and _U_ 1 with probability _p_ , and take out a ball from the chosen urn. Given 1 ≤ _m_ ≤ _M_ , find the probability that there are _m_ balls left in _U_ 0 when choosing the last ball out of _U_ 1. How do these probabilities change when 1 ≤ _m_ ≤ _N_ , and we assume that there are _m_ balls in _U_ 1 when choosing the last ball from _U_ 0 ? 

**Problem 1.26.** Use properties of the A-function to compute for _n_ ∈ N 

**==> picture [178 x 22] intentionally omitted <==**

**Problem 1.27.** Prove formula (1.59) that relates the beta and the A-function. _Hint:_ Start with 

**==> picture [138 x 33] intentionally omitted <==**

and change the variables as follows: _u_ = _f_ ( _z_ , _t_ ) = _z t_ and _v_ = _g_ ( _z_ , _t_ ) = _z_ (1 – _t_ ), where 0 ≤ _z_ < ∞ and 0 ≤ _t_ ≤ 1. 

**Problem 1.28.** Prove that for 0 ≤ _k_ ≤ _n_ 

**==> picture [124 x 24] intentionally omitted <==**

where _B_ (⋅, ⋅) denotes Euler’s beta function (cf. formula (1.58)). 

**84** 1 Probabilities 

**Problem 1.29.** Write _x_ ∈ [0, 1) as decimal fraction _x_ = 0. _x_ 1 _x_ 2 ⋅⋅⋅ with _xj_ ∈ {0, _. . ._ , 9}. Let 

**==> picture [94 x 11] intentionally omitted <==**

- If P denotes the uniform distribution on [0, 1], compute P( _Aj_ ) as well as P ��∞ _j_ =1 _[A][j]_ �. Compute the same probabilities if _Aj_ = { _x_ ∈ [0, 1) : _xj_ = _m_ } for some fixed _m_ ∈ 

- {0, _. . ._ 9}. 

**Problem 1.30.** Compute the distribution function of the Cauchy distribution (cf. Definition 1.6.33). 

**Problem 1.31.** Let _F_ : R → [0, 1] be the distribution function of a probability measure. Show that _F_ possesses at most countably many points of discontinuity. Conclude from this and Proposition 1.7.12 the following: If P is a probability measure on B(R), then there are at most countably infinite many _t_ ∈ R such that P({ _t_ }) > 0. 

**Problem 1.32.** Let I be the distribution function of the standard normal distribution introduced in eq. (1.62). Show the following properties of I. 

1. For _t_ ∈ R holds I(– _t_ ) = 1 – I( _t_ ). 

2. If _a_ > 0, then 

**==> picture [115 x 10] intentionally omitted <==**

3. Prove formulas (1.63), that is, 

**==> picture [255 x 24] intentionally omitted <==**

4. Compute 

**==> picture [56 x 22] intentionally omitted <==**

_Hint:_ Use l’Hôpitale’s rule. 

**Problem 1.33 (Bertrand paradox).** Consider an equilateral triangle inscribed in a circle of radius _r_ > 0. Suppose a chord of the circle is chosen at random. What is the probability that the chord is longer than a side of the triangle? 

In this form the problem allows different answers. Why? Because we did not define in which way the random chord is chosen. 

1. The “random endpoints” method: Choose independently two uniformly distributed random points on the circumference of the circle and draw the chord joining them. 

1.10 Problems **85** 

2. The “random radius” method: Choose a radius of the circle, that is, choose a random angle in [0, 2 _0_ ], choose independently a point on the radius according to the uniform distribution on [0, _r_ ], and construct the chord through this point and perpendicular to the radius. 

3. The “random midpoint” method: Choose a point within the circle according to the uniform distribution on the circle and construct a chord with the chosen point as its midpoint. 

Answer the above question about the length of the chord in each of the three cases. 

**Problem 1.34.** A stick of length _L_ > 0 is randomly broken into three pieces. Hereby we assume that both points of break are uniformly distributed on [0, _L_ ] and independent of each other. What is the probability that these three parts piece together to a triangle? 

## **2 Conditional Probabilities and Independence** 

## **2.1 Conditional Probabilities** 

In order to motivate the definition of conditional probabilities, let us start with the following easy example. 

**Example 2.1.1.** Roll a fair die twice. The probability of the event “sum of both rolls equals 5” is 1/9. Suppose now we were told that the first roll was an even number. Does this additional information make the event “sum equals 5” more likely? Or does it even diminish the probability of its occurrence? To answer this question, we apply the so-called technique of “restricting the sample space.” Since we know that the event _B_ = {First roll is even} had occurred, we may rule out elements in _B[c]_ and restrict our sample space. Choose _B_ as new sample space. Its cardinality is 18. Moreover, under this condition, an event _A_ occurs if and only if _A_ ∩ _B_ does so. Hence, the “new” probability of _A_ under condition _B_ , written P( _A_ | _B_ ), is given by 

**==> picture [236 x 24] intentionally omitted <==**

In the question above, we asked for P( _A_ | _B_ ), where 

**==> picture [242 x 10] intentionally omitted <==**

Since _A_ ∩ _B_ = {(2, 3), (4, 1)}, we obtain P( _A_ | _B_ ) = 2/18 = 1/9. Consequently, in this case, condition _B_ does not change the probability of the occurrence of _A_ . 

Define now _A_ as a set of pairs adding to 6. Then P( _A_ ) = 5/36, while the conditional probability remains 1/9. Note that now _A_ ∩ _B_ = {(2, 4), (4, 2)}. Thus, in this case, condition _B_ makes the occurrence of _A_ less likely. 

Before we state the definition of conditional probabilities in the general case, let us rewrite eq. (2.1) as follows: 

**==> picture [266 x 23] intentionally omitted <==**

Equation (2.2) gives us a hint to introduce conditional probabilities in the general setting. 

**Definition 2.1.2.** Let (K, A, P) be a probability space. Given events _A_ , _B_ ∈A with P( _B_ ) > 0, the **probability of** _A_ **under condition** _B_ is defined by 

**==> picture [205 x 23] intentionally omitted <==**

**87** 

2.1 Conditional Probabilities 

**Remark 2.1.3.** If we know the values of P( _A_ ∩ _B_ ) and P( _B_ ), then formula (2.3) allows us to evaluate P( _A_ | _B_ ). Sometimes, it happens that we know the values of P( _B_ ) and P( _A_ | _B_ ) and want to calculate P( _A_ ∩ _B_ ). In order to do this, we rewrite eq. (2.3) as 

**==> picture [222 x 10] intentionally omitted <==**

In this way, we get the desired value of P( _A_ ∩ _B_ ). Formula (2.4) is called the **law of multiplication** . 

The next two examples show how this law applies. 

**Example 2.1.4.** In an urn are two white and two black balls. Choose two balls without replacing the first one. We want to evaluate the probability of occurrence of a black ball in the first draw **and** of a white in the second one. Let us first find a suitable mathematical model that describes this experiment. The sample space is given by K = {( _b_ , _b_ ), ( _b_ , _w_ ), ( _w_ , _b_ ), ( _w_ , _w_ )}, and we regard the events 

_A_ : = {Second ball is white} = {( _b_ , _w_ ), ( _w_ , _w_ )} as well as 

**==> picture [170 x 10] intentionally omitted <==**

The event of interest is then _A_ ∩ _B_ = {( _b_ , _w_ )}. 

Which probabilities can be directly determined? Of course, the probability of occurrence of _B_ equals 1/2 because the number of white and black balls is the same. Furthermore, if _B_ occurred, then in the urn remained two white balls and one black ball. Under this condition, event _A_ occurs with probability 2/3, that is, P( _A_ | _B_ ) = 2/3. Using eq. (2.4), we obtain 

**==> picture [202 x 21] intentionally omitted <==**

**Example 2.1.5.** Among three non-distinguishable coins are two fair and one is biased. Tossing the biased coin “head” appears with probability 1/3, hence “tail” appears with probability 2/3. We choose by random one of the three coins and toss it. Find the probability to observe “tail” at the biased coin. 

To solve this problem, let us first mention that the sample space K = { _H_ , _T_ } is not adequate to describe that experiment. Why? Because the event { _H_ } may have different probabilities depending on occurrence at a biased or at a fair coin. We have to distinguish between the appearance of “head” or “tail” at the different types of coins. Hence, an adequate choice of the sample space is 

**==> picture [136 x 10] intentionally omitted <==**

**88** 2 Conditional Probabilities and Independence 

Here, _B_ stands for biased and _F_ assigns that the coin was fair. The event of interest is {( _T_ , _B_ )}. Set 

**==> picture [214 x 10] intentionally omitted <==**

Then _T_ occurs if “tail” appears regardless of the type of the coin while _B_ occurs if we have chosen the biased coin. Of course, it follows that {( _T_ , _B_ )} = _T_ ∩ _B_ . Since only one of the three coins is biased, we have P( _B_ ) = 1/3. By assumption P( _T_ | _B_ ) = 2/3, hence an application of eq. (2.4) leads to 

**==> picture [152 x 21] intentionally omitted <==**

Next, we present two examples where formula (2.3) applies directly. 

**Example 2.1.6.** Roll a die twice. One already knows that the first number is not “6.” What is the probability that the sum of both rolls is greater than or equal to “10?” 

_Answer:_ The model for this experiment is K = {1, _. . ._ , 6}[2] endowed with the uniform distribution P on P(K). The event _B_ := {First result is not “6”} contains the 30 elements 

**==> picture [150 x 10] intentionally omitted <==**

and if _A_ consists of pairs with sum equal to or larger than 10, then 

_A_ = {(4, 6), (5, 6), (6, 6), (5, 5), (6, 5), (6, 4)} , hence _A_ ∩ _B_ = {(4, 6), (5, 6), (5, 5)} . 

Therefore, it follows 

**==> picture [136 x 23] intentionally omitted <==**

In the case that all elementary events are equally likely, there exists a more direct way to evaluate P( _A_ | _B_ ). We reduce the sample space as we already did in Example 2.1.1. 

**Proposition 2.1.7 (Reduction of the sample space).** _Suppose the sample space_ K _is finite and let_ P _be the uniform distribution on_ P(K) _. Then for all events A and non-empty B in_ K _, we have_ 

**==> picture [213 x 24] intentionally omitted <==**

**Proof:** This easily follows from 

**==> picture [272 x 27] intentionally omitted <==**

**89** 

2.1 Conditional Probabilities 

**Example 2.1.8.** We want to investigate Example 2.1.6 once more, this time using formula (2.5) directly. Since #( _A_ ∩ _B_ ) = 3 and #( _B_ ) = 30, we get as before 

**==> picture [124 x 23] intentionally omitted <==**

**Remark 2.1.9.** It is important to state that Proposition 2.1.7 becomes false for general probabilities P on P(K). Formula (2.5) is **only valid in the case that** P **is the uniform distribution** on P(K). 

**Example 2.1.10.** The duration of a telephone call is exponentially distributed with parameter _+_ > 0. Find the probability that a call does not last more than 5 minutes provided it already lasted 2 minutes. 

_Solution:_ Let _A_ be the event that the call does not last more than 5 minutes, that is, _A_ = [0, 5]. We know it already lasted 2 minutes, hence event _B_ = [2, ∞) has occurred. Thus, under condition _B_ , it follows 

**==> picture [234 x 24] intentionally omitted <==**

Note the interesting fact that this conditional probability equals _E+_ ([0, 3]). What does this tell us? It says that the probability that a call lasts no more than another 3 minutes is independent of the fact that it already lasted 2 minutes. This means that the duration of a call did not “become older.” Independent of the fact that it already lasted 2 minutes, the probability for talking no more than another 3 minutes remains the same. 

Let us come back to the general case. Fix an event _B_ ∈A with P( _B_ ) > 0. Then 

**==> picture [90 x 10] intentionally omitted <==**

is a well-defined mapping from A to [0, 1]. Its main properties are summarized in the next proposition. 

**Proposition 2.1.11.** _Let_ (K, A, P) _be an arbitrary probability space. Then for each B_ ∈A _with_ P( _B_ ) > 0 _, the mapping A_ ↦ P( _A_ | _B_ ) _is a probability measure on_ A _. It is concentrated on B, that is,_ 

**==> picture [174 x 11] intentionally omitted <==**

**Proof:** Of course, one has 

**==> picture [297 x 10] intentionally omitted <==**

Thus, it remains to prove that P(⋅| _B_ ) is _3_ -additive. To this end, choose disjoint _A_ 1, _A_ 2, _. . ._ in A. Then also _A_ 1 ∩ _B_ , _A_ 2 ∩ _B_ , _. . ._ are disjoint and using the _3_ -additivity of P leads to 

**90** 2 Conditional Probabilities and Independence 

**==> picture [244 x 75] intentionally omitted <==**

Consequently, as asserted, P( ⋅ | _B_ ) is a probability. Since the identity P( _B_ | _B_ ) = 1 is obvious, this ends the proof. ∎ 

**Definition 2.1.12.** The mapping P( ⋅ | _B_ ) is called **conditional probability** or also **conditional distribution** (under condition _B_ ). 

**Remark 2.1.13.** The main advantage of Proposition 2.1.11 is that it implies that conditional probabilities share all the properties of “ordinary” probability measures. For example, it holds 

**==> picture [229 x 10] intentionally omitted <==**

or 

**==> picture [195 x 10] intentionally omitted <==**

We come now to the so-called law of total probability. It allows us to evaluate the probability of an event _A_ knowing only its conditional probabilities P( _A_ | _Bj_ ) for certain _Bj_ ∈A. More precisely, the following is valid. 

**Proposition 2.1.14 (Law of total probability).** _Let_ (K, A, P) _be a probability space and let B_ 1, _. . ._ , _Bn in_ A _be disjoint with_ P( _Bj_ ) > 0 _and_[�] _[n] j_ =1 _[B][j]_[=][ K] _[. Then for each A]_[ ∈A] _[ holds]_ 

**==> picture [224 x 30] intentionally omitted <==**

**Proof:** Let us start with the investigation of the right-hand side of eq. (2.6). By the definition of the conditional probability, this expression may be rewritten as 

**==> picture [283 x 30] intentionally omitted <==**

**91** 

2.1 Conditional Probabilities 

The sets _B_ 1, _. . ._ , _Bn_ are disjoint, hence so are _A_ ∩ _B_ 1, _. . ._ , _A_ ∩ _Bn_ . Thus, the finite additivity of P implies 

**==> picture [286 x 31] intentionally omitted <==**

Together with eq. (2.7), this proves eq. (2.6). 

∎ 

**Example 2.1.15.** A fair coin is tossed four times. Suppose we observe exactly _k_ times “heads” for some _k_ = 0, _. . ._ , 4. According to the observed _k_ , we take _k_ dice and roll them. Find the probability that number “6” does not appear. Note that _k_ = 0 means that we do not roll a die, hence in this case “6” cannot appear. 

_Solution:_ As sample space, we choose K = {( _k_ , _Y_ ), ( _k_ , _N_ ) : _k_ = 0, _. . ._ , 4}, where ( _k_ , _Y_ ) means that we rolled _k_ dice and at least at one of them we got a “6.” In the same way ( _k_ , _N_ ) stands for _k_ dice and no “6.” Let _N_ = {(0, _N_ ), _. . ._ , (4, _N_ )} and _Bk_ = {( _k_ , _Y_ ), ( _k_ , _N_ )}, _k_ = 0, _. . ._ , 4. Then _Bk_ occurs if we observed _k_ “heads.” The conditional probabilities equal 

**==> picture [202 x 12] intentionally omitted <==**

while 

**==> picture [130 x 23] intentionally omitted <==**

The events _B_ 0, _. . ._ , _B_ 4 satisfy the assumptions of Proposition 2.1.14, thus eq. (2.6) applies and leads to 

**==> picture [263 x 30] intentionally omitted <==**

**Example 2.1.16.** Three different machines, _M_ 1, _M_ 2 and _M_ 3, produce light bulbs. In a single day, _M_ 1 produces 500 bulbs, _M_ 2 200 and _M_ 3 100. The quality of the produced bulbs depends on the machines: Among the light bulbs produced by _M_ 1 are 5% defective, _M_ 2 10% and _M_ 3 only 2%. At the end of a day, a controller chooses by random one of the 800 produced light bulbs and tests it. Determine the probability that the checked bulb is defective. 

_Solution:_ The probabilities that the checked bulb was produced by _M_ 1, _M_ 2 or _M_ 3 are 5/8, 1/4 and 1/8, respectively. The conditional probabilities for choosing a defective bulb produced by _M_ 1, _M_ 2 or _M_ 3 were given as 1/20, 1/10 and 1/50, respectively. If _D_ is the event that the tested bulb was defective, then the law of total probability yields 

**==> picture [202 x 21] intentionally omitted <==**

**92** 2 Conditional Probabilities and Independence 

Let us look at Example 2.1.16 from a different point of view. When choosing a light bulb out of the 800 produced, there were certain fixed probabilities whether it was produced by _M_ 1, _M_ 2 or _M_ 3, namely with probabilities 5/8, 1/4 and 1/8. These are the probabilities **before** checking a bulb. Therefore, they are called _a priori_ probabilities. After checking a bulb, we obtained the additional information that it was defective. Does this additional information change the probabilities which of the _M_ 1, _M_ 2 or _M_ 3 produced it? More precisely, if as above _D_ occurs if the tested bulb is defective, then we now ask for the conditional probabilities P( _M_ 1| _D_ ), P( _M_ 2| _D_ ) and P( _M_ 3| _D_ ). To understand that these probabilities may differ considerably from the _a priori_ probabilities, imagine that, for example, _M_ 1 produces almost no defective bulbs. Then it will be very unlikely that the tested bulb has been produced by _M_ 1, although P( _M_ 1) may be big. 

Because P( _M_ 1| _D_ ), P( _M_ 2| _D_ ) and P( _M_ 3| _D_ ) are the probabilities **after** executing the random experiment (choosing and testing the bulb), they are called _a posteriori_ probabilities. 

Let us now introduce the exact and general definition of _a priori_ and _a posteriori_ probabilities. 

**Definition 2.1.17.** Suppose there is a probability space (K, A, P) and there are disjoint events _B_ 1, _. . ._ , _Bn_ ∈A satisfying K =[�] _[n] j_ =1 _[B][j]_[. Then we call][ P][(] _[B]_[1][),] _[ . . .]_[ ,][ P][(] _[B][n]_[)] ~~the~~ ~~**a priori** probabilities of~~ ~~_B_~~ 1 ~~,~~ ~~_. . ._ ,~~ ~~_B_~~ _n_ ~~. Let~~ ~~_A_ ∈A with P(~~ ~~_A_ ) > 0 be given. Then~~ the conditional probabilities P( _B_ 1| _A_ ), _. . ._ , P( _Bn_ | _A_ ) are said to be the **a posteriori** probabilities, that is, those after the occurrence of _A_ . 

To calculate the _a posteriori_ probabilities, the next proposition turns out to be very useful. 

**Proposition 2.1.18 (Bayes’ formula).** _Suppose we are given disjoint events B_ 1 _to Bn satisfying_[�] _[n] j_ =1 _[B][j]_[=][K] _[ and]_[ P][(] _[B][j]_[)][>][0] _[. Let A be an event with]_[ P][(] _[A]_[)][>][0] _[. Then for each j]_[≤] _[n] the following equation holds:_ 

**==> picture [232 x 25] intentionally omitted <==**

**Proof:** Proposition 2.1.14 implies 

**==> picture [98 x 29] intentionally omitted <==**

Hence, the right-hand side of eq. (2.8) may also be written as 

**==> picture [201 x 31] intentionally omitted <==**

and the proposition is proven. 

∎ 

**93** 

2.1 Conditional Probabilities 

**Remark 2.1.19.** In the case P( _A_ ) is already known, Bayes’ formula simplifies to 

**==> picture [251 x 23] intentionally omitted <==**

**Remark 2.1.20.** Let us treat the special case of two sets partitioning K. If _B_ 1 = _B_ , then necessarily _B_ 2 = _B[c]_ , hence K = _B_ ∪ _B[c]_ . Then formula (2.8) looks as follows: 

**==> picture [247 x 23] intentionally omitted <==**

and 

**==> picture [251 x 23] intentionally omitted <==**

Again, if the probability of _A_ is known, the denominators in eqs. (2.10) and (2.11) may be replaced by P( _A_ ). 

**Example 2.1.21.** Let us use Bayes’ formula to calculate the _a posteriori_ probabilities in Example 2.1.16. Recall that _D_ occurred if the tested bulb was defective. We already know P( _D_ ) = 47/800, hence we may apply eq. (2.9). Doing so, we get 

**==> picture [185 x 79] intentionally omitted <==**

By assignment of the problem, the _a priori_ probabilities were given by P( _M_ 1) = 5/8, P( _M_ 2) = 1/4 and P( _M_ 3) = 1/8. In the case that the tested light bulb was defective, these probabilities change to 25/47, 20/47 and 2/47. This tells us that it becomes less likely that the tested bulb was produced by _M_ 1 or _M_ 3; their probabilities diminish by 0.0930851 and 0.0824468, respectively. On the other hand, the probability of _M_ 2 increases by 0.175532. 

Finally, note that Proposition 2.1.11 implies that the sum of the _a posteriori_ probabilities has to be 1. Because of 25/47 + 20/47 + 2/47 = 1, this is true in that example. 

**Example 2.1.22.** In order to figure out whether or not a person suffers from a certain disease, say disease _X_ , a test is assumed to give a clue. If the tested person is sick, then the test is positive in 96% of cases. If the person is well, then with 94% accuracy the test will be negative. Furthermore, it is known that 0.4% of the population suffers from _X_ . 

Now a person, chosen by random, is tested. Suppose the result was positive. Find the probability that this person really suffers from _X_ . 

**94** 2 Conditional Probabilities and Independence 

_Solution:_ As sample space, we may choose K = {( _X_ , _p_ ), ( _X_ , _n_ ), ( _X[c]_ , _p_ ), ( _X[c]_ , _n_ )}, where, for example, ( _X_ , _n_ ) means the person suffers from _X_ and the test was negative. Set _A_ := {( _X_ , _p_ ), ( _X[c]_ , _p_ )}. Then _A_ occurs if and only if the test turned out to be positive. Furthermore, event _B_ := {( _X_ , _p_ ), ( _X_ , _n_ )} occurs in the case that the tested person suffers from _X_ . Known are 

P( _A_ | _B_ ) = 0.96 , P( _A_ | _B[c]_ ) = 0.06 and P( _B_ ) = 0.004 , hence P( _B[c]_ ) = 0.996 . 

Therefore, by eq. (2.10), the probability we asked for can be calculated as follows: 

**==> picture [246 x 48] intentionally omitted <==**

That tells us that it is quite unlikely that a randomly chosen person with _A_ positive test is really sick. The chance for this being true is only about 6%. 

## **2.2 Independence of Events** 

What does it mean that two events are independent or, more precisely, that they occur independently of each other? To get an idea, let us look at the following example. 

**Example 2.2.1.** Roll a fair die twice. Event _B_ occurs if the first number is even while event _A_ consists of all pairs ( _x_ 1, _x_ 2), where _x_ 2 = 5 or _x_ 2 = 6. It is intuitively clear that these two events occur independently of each other. But how to express this mathematically? To answer this question, think about the probability of _A_ under the condition _B_ . The fact whether or not _B_ occurred has no influence on the occurrence of _A_ . For the occurrence or nonoccurrence of _A_ , it is completely insignificant what happened in the first roll. Mathematically this means that P( _A_ | _B_ ) = P( _A_ ). Let us check whether this is true in this concrete case. Indeed, it holds P( _A_ ) = 1/3 as well as 

**==> picture [132 x 23] intentionally omitted <==**

The previous example suggests that independence of _A_ of _B_ could be described by 

**==> picture [228 x 24] intentionally omitted <==**

But formula (2.12) has a disadvantage, namely we have to assume P( _B_ ) > 0 to ensure that P( _A_ | _B_ ) exists. To overcome this problem, rewrite eq. (2.12) as 

**==> picture [218 x 10] intentionally omitted <==**

In this form, we may take eq. (2.13) as a basis for the definition of independence. 

**95** 

2.2 Independence of Events 

**Definition 2.2.2.** Let (K, A, P) be a probability space. Two events _A_ and _B_ in A are said to be (stochastically) **independent** provided that 

**==> picture [211 x 10] intentionally omitted <==**

In the case that eq. (2.14) does not hold, the events _A_ and _B_ are called (stochastically) **dependent** . 

**Remark 2.2.3.** In the sequel, we use the notations “independent” and “dependent” without adding the word “stochastically.” Since we will not use other versions of independence, there should be no confusion. 

**Example 2.2.4.** A fair die is rolled twice. Event _A_ occurs if the first roll is either “1” or “2” while _B_ occurs if the sum of both rolls equals 7. Are _A_ and _B_ independent? 

_Answer:_ It holds P( _A_ ) = 1/3, P( _B_ ) = 1/6 as well as P( _A_ ∩ _B_ ) = 2/36 = 1/18. Hence, we get P( _A_ ∩ _B_ ) = P( _A_ ) ⋅ P( _B_ ) and _A_ and _B_ are independent. 

_Question:_ Are _A_ and _B_ also independent if _A_ is as before and _B_ is defined as a set of pairs with sum 4? 

**Example 2.2.5.** In an urn, there are _n_ , _n_ ≥ 2, white balls and also _n_ black balls. One chooses two balls without replacing the first one. Let _A_ be the event that the second ball is black while _B_ occurs if the first ball was white. Are _A_ and _B_ independent? 

_Answer:_ The probability of _B_ equals 1/2. To calculate P( _A_ ), we use Proposition 2.1.14. Then we get 

**==> picture [254 x 20] intentionally omitted <==**

hence, P( _A_ ) ⋅ P( _B_ ) = 1/4. 

On the other hand, we have 

**==> picture [200 x 21] intentionally omitted <==**

Consequently, _A_ and _B_ are dependent. 

**Remark 2.2.6.** Note that, if _n_ →∞, then 

**==> picture [146 x 21] intentionally omitted <==**

This tells us the following: if _n_ is big, then _A_ and _B_ are “almost” independent or, equivalently, the degree of dependence between _A_ and _B_ is very small. This question 

**96** 2 Conditional Probabilities and Independence 

will be investigated more thoroughly in Chapter 5 when a measure for the degree of dependence is available. 

Next, we prove some properties of independent events. 

**Proposition 2.2.7.** _Let_ (K, A, P) _be a probability space._ 

1. _For any A_ ∈A _, the events A and_ ø _as well as A and_ K _are independent_[1] _._ 

2. _If A and B are independent, then so are A and B[c] as well as A[c] and B[c] ._ 

## **Proof:** We have 

**==> picture [176 x 10] intentionally omitted <==**

hence, _A_ and ø are independent. 

In the same way follows the independence of _A_ and K by 

**==> picture [162 x 10] intentionally omitted <==**

To prove the second part, assume that _A_ and _B_ are independent. Our aim is to show that _A_ and _B[c]_ are independent as well. We know that 

**==> picture [84 x 10] intentionally omitted <==**

and we want to show that 

**==> picture [94 x 10] intentionally omitted <==**

Let us start with the right-hand side of the last equation. Using the independence of _A_ and _B_ and _A_ ∩ _B_ ⊆ _B_ , it follows that 

**==> picture [270 x 28] intentionally omitted <==**

Since _A_ \( _A_ ∩ _B_ ) = _A_ \ _B_ = _A_ ∩ _B[c]_ from eq. (2.15), we derive 

**==> picture [100 x 10] intentionally omitted <==**

Consequently, as asserted, _A_ and _B[c]_ are independent. 

If _A_ and _B_ are independent, then so are _B_ and _A_ , and as seen above, so are _B_ and _A[c]_ . Another application of the first step, this time with _A[c]_ and _B_ shows that also _A[c]_ and _B[c]_ are independent. This completes the proof. ∎ 

Suppose we are given _n_ events _A_ 1, _. . ._ , _An_ in A. We want to figure out when they are independent. A first possible approach could be as follows. 

**1** For a more general result, compare Problem 2.10. 

**97** 

2.2 Independence of Events 

**Definition 2.2.8.** Events _A_ 1, _. . ._ , _An_ are said to be **pairwise independent** if, whenever _i_ /= _j_ , then 

**==> picture [102 x 11] intentionally omitted <==**

In other words, for all 1 ≤ _i_ < _j_ ≤ 1 the events _Ai_ and _Aj_ are independent. 

Unfortunately, for many purposes, the property of pairwise independence is too weak. For example, as we will see next, in general it does not imply the important equation 

**==> picture [239 x 10] intentionally omitted <==**

**Example 2.2.9.** Roll a die twice and define events _A_ 1, _A_ 2 and _A_ 3 as follows: 

**==> picture [175 x 48] intentionally omitted <==**

Verbally this says that _A_ 1 occurs if the first roll is even, _A_ 2 occurs if the second one is odd and _A_ 3 occurs if either the first number is odd and the second is even or vice versa. Direct calculations give P( _A_ 1) = P( _A_ 2) = P( _A_ 3) = 1/2 as well as 

**==> picture [169 x 21] intentionally omitted <==**

Hence, _A_ 1, _A_ 2 and _A_ 3 are pairwise independent. Since 

**==> picture [90 x 9] intentionally omitted <==**

it follows 

**==> picture [244 x 21] intentionally omitted <==**

So, we found three pairwise independent events for which eq. (2.16) is not valid. 

After mentioning that pairwise independence of _A_ 1, _. . ._ , _An_ does not imply 

**==> picture [238 x 10] intentionally omitted <==**

it makes sense to ask whether or not pairwise independence can be derived from eq. (2.17). The next example shows that, in general, this is also not true. 

**98** 2 Conditional Probabilities and Independence 

**Example 2.2.10.** Let K = {1, _. . ._ , 12} be endowed with the uniform distribution P, that is, for any _A_ ⊆ K we have P( _A_ ) = #( _A_ )/12. Define events _A_ 1, _A_ 2 and _A_ 3 as _A_ 1 := {1, _. . ._ , 9}, _A_ 2 := {6, 7, 8, 9} and _A_ 3 := {9, 10, 11, 12}. Direct calculations give 

**==> picture [230 x 21] intentionally omitted <==**

Moreover, we have 

**==> picture [256 x 21] intentionally omitted <==**

hence eq. (2.17) is valid. But, because of 

**==> picture [176 x 21] intentionally omitted <==**

the events _A_ 1, _A_ 2 and _A_ 3 are **not** pairwise independent. 

**Remark 2.2.11.** Summing up, Examples 2.2.9 and 2.2.10 show that neither pairwise independence nor eq. (2.17) are suitable to define the independence of more than two events. Why? On the one hand, independence should yield eq. (2.17) and, on the other hand, whenever _A_ 1, _. . ._ , _An_ are independent, then so should be any subcollection of them. In particular, independence should imply pairwise independence. 

A reasonable definition of independence of _n_ events is as follows. 

**Definition 2.2.12.** The events _A_ 1, _. . ._ , _An_ are said to be **independent** provided that for each subset _I_ ⊆ {1, _. . ._ , _n_ } we have 

**==> picture [210 x 24] intentionally omitted <==**

**Remark 2.2.13.** Of course, it suffices that eq. (2.18) is valid for sets _I_ ⊆ {1, _. . ._ , _n_ } satisfying #( _I_ ) ≥ 2. Indeed, if #( _I_ ) = 1, then eq. (2.18) holds by trivial reason. 

**Remark 2.2.14.** Another way to introduce independence is as follows: For all _m_ ≥ 2 and all 1 ≤ _i_ 1 < ⋯< _im_ ≤ _n_ , it follows 

**==> picture [142 x 11] intentionally omitted <==**

Identify _I_ with { _i_ 1, _. . ._ , _im_ } to see that both definitions are equivalent. 

2.2 Independence of Events **99** 

At a first glance, Definition 2.2.12 looks complicated; in fact, it is not. To see this, let us once more investigate the case _n_ = 3. Here exist exactly four different subsets _I_ ⊆ {1, 2, 3} with #( _I_ ) ≥ 2. These are _I_ = {1, 2}, _I_ = {1, 3}, _I_ = {2, 3} and _I_ = {1, 2, 3}. Consequently, three events _A_ 1, _A_ 2 and _A_ 3 are independent if and only if the four following conditions hold **at once** : 

**==> picture [155 x 57] intentionally omitted <==**

Examples 2.2.9 and 2.2.10 show that all four equations are really necessary. None of them is a consequence of the other three ones. 

Independence of _n_ events possesses the following properties: 

## **Proposition 2.2.15.** 

1. _Let A_ 1, _. . ._ , _An be independent. For any J_ ⊆ {1, _. . . n_ } _, the events_ { _Aj_ : _j_ ∈ _J_ } _are independent as well. In particular, independence implies pairwise independence._ 

2. _For each permutation 0 of_ {1, _. . ._ , _n_ } _, the independence of A_ 1, _. . ._ , _An implies that of_[2] _A0_ (1), _. . ._ , _A0_ ( _n_ ) _._ 

3. _Suppose for each_ 1 ≤ _j_ ≤ _n holds either Bj_ = _Aj or Bj_ = _A[c] j[. Then the independence of] A_ 1, _. . ._ , _An implies that of B_ 1, _. . ._ , _Bn._ 

**Proof:** The first two properties are an immediate consequence of the definition of independence. 

To prove the third assertion, reorder _A_ 1, _. . ._ , _An_ such that[3] _B_ 1 = _A[c]_ 1[. In a first step,] we show that _A[c]_ 1[,] _[ A]_[2][,] _[ . . .]_[ ,] _[ A][n]_[ are independent as well, that is, we have] _[ B]_[1][=] _[ A][c]_ 1[,] _[ B]_[2][=] _[ A]_[2] and so on. Given _I_ ⊆ {1, _. . ._ , _n_ }, it has to hold 

**==> picture [88 x 24] intentionally omitted <==**

In the case 1 ∉ _I_ , this follows by the independence of _A_ 1, _. . ._ , _An_ . If 1 ∈ _I_ , we apply Proposition 2.2.7 with[4] _A_ 1 and _C_ =[�] _i_ ∈ _I_ \{1} _[A][i]_[=][�] _i_ ∈ _I_ \{1} _[B][i]_[.][Then] _[A][c]_ 1[=] _[B]_[1][and] _[C]_[are] independent as well. Hence, by the independence of _A_ 2, _. . ._ , _An_ , we get 

**==> picture [271 x 25] intentionally omitted <==**

> **2** For example, in the case _n_ = 3 with _A_ 1, _A_ 2, _A_ 3 also _A_ 3, _A_ 2, _A_ 1 or _A_ 2, _A_ 3, _A_ 1 are independent. 

> **3** If all _Bj_ = _Aj_ , there is nothing to prove. 

> **4** Why are _A_ 1 and _C_ independent? Give a short proof. 

**100** 2 Conditional Probabilities and Independence 

The general case then follows by reordering the _Aj_ s and by an iterative application of the first step. This is exactly the procedure we did in the proof of Proposition 2.2.7 when verifying the independence of _A[c]_ and _B[c]_ for independent _A_ and _B_ . ∎ 

The next two examples show how independence of more than two events appears in a natural way. 

**Example 2.2.16.** Toss a fair coin _n_ times. Let us assume that the coin is labeled with “0” and “1.” Choose a fixed sequence ( _aj_ ) _[n] j_ =1[of numbers in {0, 1} and suppose that the] event _Aj_ occurs if in the _j_ th trial _aj_ comes up. 

We claim now that _A_ 1, _. . ._ , _An_ are independent. To verify this, choose a subset _I_ ⊆ {1, _. . ._ , _n_ } with #( _I_ ) = _k_ for some _k_ = 2, _. . ._ , _n_ . The cardinality of[�] _i_ ∈ _I[A][i]_[equals][2] _[n]_[–] _[k]_[.] Why? At _k_ positions the values of the tosses are fixed; at _n_ – _k_ positions, they still may be either “0” or “1.” Consequently, 

**==> picture [224 x 29] intentionally omitted <==**

The same argument as before gives #( _Aj_ ) = 2 _[n]_[–1] , hence P( _Aj_ ) = 1/2, 1 ≤ _j_ ≤ _n_ . Consequently, it follows 

**==> picture [225 x 30] intentionally omitted <==**

Combining eqs. (2.19) and (2.20) gives 

**==> picture [92 x 29] intentionally omitted <==**

and since _I_ was arbitrary, the sets _A_ 1, _. . ._ , _An_ are independent. 

**Remark 2.2.17.** Even the simple Example 2.2.16 shows that it might be rather complicated to verify the independence of _n_ given events. For example, if we modify the previous example by taking a biased coin, then the _Aj_ s remain independent, but the proof becomes more complicated. 

**Example 2.2.18.** A machine consists of _n_ components. These components break down with certain probabilities _p_ 1, _. . ._ , _pn_ . Moreover, we assume that they break down independently of each other. Find the probability that a chosen machine stops working. Before answering this question, we have to determine the conditions. 

**101** 

2.3 Problems 

_Case 1: The machine stops working provided at least one component breaks down._ 

Let _M_ be the event that the machine stops working. If _j_ ≤ _n_ , assume _Aj_ occurs if component _j_ breaks down. By assumption, P( _Aj_ ) = _pj_ . Since 

**==> picture [46 x 30] intentionally omitted <==**

by the independence[5] it follows that 

**==> picture [318 x 35] intentionally omitted <==**

_Case 2: The machine stops working provided all n components break down._ Using the same notation as in case 1, we now have 

**==> picture [46 x 30] intentionally omitted <==**

Hence, by the independence we obtain 

**==> picture [230 x 36] intentionally omitted <==**

**Remark 2.2.19.** Formula (2.21) tells us the following: If among the _n_ components there is one of bad quality, say the component _j_ 0, then _pj_ 0 is close to one; hence, 1 – _pj_ 0 is close to zero, and so is[�] _[n] j_ =1[(1][–] _[p][j]_[).][Because][of][eq.][(2.21),][P][(] _[M]_[)][is][large,][and][so][the] machine breaks down with large probability. 

In the second case, the conclusion is as follows: if among the _n_ components there is one of high quality, say component _j_ 0, then _pj_ 0 is small and so is[�] _[n] j_ =1 _[p][j]_[. By eq. (2.22),] P( _M_ ) is also small, hence it is very unlikely that the machine stops working. 

## **2.3 Problems** 

**Problem 2.1.** The chance to win a certain game is 50%. One plays six games. Find the probability to win exactly four games. Evaluate the probability of this event under the condition to win at least two games. Suppose one had won exactly one of the two first games. Which probability has the event “winning 4 games” under this condition? 

> **5** In fact, we also have to use Proposition 2.2.15. 

**102** 2 Conditional Probabilities and Independence 

**Problem 2.2.** Toss a fair coin six times. Define events _A_ and _B_ as follows: 

_A_ = {“Head” appears exactly 3 times} 

_B_ = {The first and the second toss are “head”} 

Evaluate P( _A_ ), P( _A_ | _B_ ) and P( _A_ | _B[c]_ ). 

**Problem 2.3.** Let _A_ and _B_ be as in Problem 1.24, that is, _A_ occurs if each box contains at most one particle while _B_ occurs if all four particles are in the same box. 

Find now P( _A_ | _C_ ) and P( _B_ | _C_ ) with _C_ = {The first box remains empty}. 

**Problem 2.4.** Justify why Propositions 2.1.14 and 2.1.18 (Law of total probability and Bayes’ formula) remain valid for **infinitely many** disjoint sets _B_ 1, _B_ 2, _. . ._ satisfying P( _Bj_ ) > 0 and[�][∞] _j_ =1 _[B][j]_[=][ K][.] 

Prove that Proposition 2.1.14 also holds without assuming[�] _[n] j_ =1 _[B][j]_[=][K][. But then] we have to suppose _A_ ⊆[�] _[n] j_ =1 _[B][j]_[.] 

**Problem 2.5.** To go to work, a man can either use the train, the bus or his car. He chooses the train 50%, the bus 30% and the car 20% of work days. If he takes the train, he arrives on time with probability 0.95. By bus, he is on time with probability 0.8, and by car with probability 0.7. 

1. Evaluate the probability that the man is at work on time. 

2. How big is this probability given the man does **not** use the car? 

3. Assume the man arrived at work on time. What are then the probabilities that he came by train, bus or car? 

**Problem 2.6.** Let _U_ 1, _U_ 2 and _U_ 3 be three urns containing each five balls. Urn _U_ 1 contains four white balls and one black ball, _U_ 2 has three white balls and two black balls and, finally, _U_ 3 contains two white balls and three black balls. Choose one urn by random (each urn is equally likely) and without replacing the first ball take two balls out of the chosen urn. 

1. Give a suitable sample space for this random experiment. 

2. Find the probability to observe two balls of different color. 

3. Assume the chosen balls were of different color. What are the probabilities that the balls were taken out of _U_ 1, _U_ 2 or _U_ 3? 

**Problem 2.7.** Suppose we have three nondistinguishable dice. Two of them are fair, the other one is biased. There the number “6” appears with probability 1/5 while all other numbers have probability 4/25. We choose by random one of the dice and roll it. 

1. Find a suitable sample space for the description of this experiment. 

2. Give the probability of occurrence of {1} to {6} in that experiment. 

3. Suppose we have observed the number “2” on the chosen die. Find the probability that this die was the biased one. 

2.3 Problems **103** 

## **Problem 2.8.** 

1. Let (K, A, P) be a probability space. Given events _A_ 1, _. . ._ , _An_ prove the following _chain rule_ for conditional probabilities: 

   - P( _A_ 1 ∩⋯∩ _An_ ) = P( _A_ 1)P( _A_ 2| _A_ 1) ⋯ P( _An_ | _A_ 1 ∩ _A_ 2 ∩⋯∩ _An_ –1) . 

Hereby, we assume that all conditional probabilities are well defined. 

2. Choose by random three numbers out of 1 to 10 without replacement. Find the probability that the first number is even, the second one is odd and the third one is again even. 

3. Compare this probability with that of the following event: among three randomly chosen numbers in {1, _. . ._ , 10} are exactly two even and one odd. 

**Problem 2.9.** Three persons, say _X_ , _Y_ and _Z_ , stand randomly in a row. All ordering are assumed to be equally likely. Event _A_ occurs if _Y_ stands on the right-hand side of _X_ while _B_ occurs in the case that _Z_ is on the right-hand side of _X_ . Hereby, we do not suppose that _Y_ and _X_ nor that _Z_ and _X_ stand directly next to each other. Are events _A_ and _B_ independent or dependent? 

**Problem 2.10.** Prove the following generalization of part 1 in Proposition 2.2.7. Let _A_ ∈ A be an event with either P( _A_ ) = 0 or P( _A_ ) = 1. Then for any _B_ ∈ _A_ , the events _A_ and _B_ are independent. 

**Problem 2.11.** Let (K, A, P) be a probability space. Given independent events _A_ 1, _. . ._ , _An_ in A prove that 

**==> picture [238 x 30] intentionally omitted <==**

Use 1 – _x_ ≤ e[–] _[x]_ , _x_ ≥ 0, to derive from eq. (2.23) the following: If independent events[6] _A_ 1, _A_ 2, _. . ._ satisfy[�][∞] _j_ =1[P][(] _[A][j]_[) =][ ∞][, then][ P] ��∞ _j_ =1 _[A][j]_ � = 1 . 

**==> picture [121 x 110] intentionally omitted <==**

**----- Start of picture text -----**<br>
A B<br>C D<br>**----- End of picture text -----**<br>


**6** Compare Definition 7.1.17: for each _n_ ∈ N, the events _A_ 1, _. . ._ , _An_ are independent. 

**104** 2 Conditional Probabilities and Independence 

**Problem 2.12.** An electric circuit (see the above figure) contains four switches _A_ , _B_ , _C_ and _D_ . Each of the switches is independently open or closed (then electricity flows). The switches are open with probability 1 – _p_ and closed with probability _p_ . Here, 0 ≤ _p_ ≤ 1 is given. Find the probability that electricity flows from the left-hand side to the right-hand one. 

**Problem 2.13.** Let (K, A, P) be a probability space. Suppose _A_ and _B_ are disjoint events with P( _A_ ) > 0 and _P_ ( _B_ ) >0. Is it possible that _A_ and _B_ are independent? 

**Problem 2.14.** Let _A_ , _B_ and _C_ be three independent events. 

1. Show that _A_ ∩ _B_ and _C_ are independent as well. 

2. Even more, show that the independence of _A_ , _B_ and _C_ implies that of _A_ ∪ _B_ and _C_ . 

## **Problem 2.15.** 

1. Suppose that _A_ and _C_ as well as _B_ and _C_ are independent. Furthermore, assume _A_ ∩ _B_ = ø. Show that _A_ ∪ _B_ and _C_ are independent as well. 

2. Give an example that shows that the preceding assertion becomes false without the assumption _A_ ∩ _B_ = ø. 

_Remark:_ To construct such an example, because of Problem 2.14, the events _A_ , _B_ and _C_ cannot be chosen to be independent. Therefore, the sets defined in Example 2.2.9 are natural candidates for such an example. 

**Problem 2.16.** Suppose P( _A_ | _B_ ) = P( _A_ | _B[c]_ ) for some events _A_ and _B_ with 0 < P( _B_ ) < 1. Does this imply that _A_ and _B_ are independent? 

**Problem 2.17.** Is it possible that an event _A_ is independent of itself? If yes, which events _A_ have this property? Similarly, which _A_ are independent of _A[c]_ ? 

**Problem 2.18.** Let _A_ , _B_ and _C_ be three **independent** events with 

**==> picture [98 x 21] intentionally omitted <==**

Evaluate 

P�( _A_ ∩ _B_ ) ∪ ( _A_ ∩ _C_ )� . 

## **3 Random Variables and Their Distribution** 

## **3.1 Transformation of Random Values** 

Assume the probability space (K, A, P) describes a certain random experiment, for example, rolling a die or tossing a coin. If the experiment is executed, a random result _9_ ∈ K shows up. In a second step we transform this observed result via a mapping _X_ : K → R. In this way we obtain a (random) real number _X_ ( _9_ ). Let us point out that _X_ is a fixed, nonrandom function from K into R; the randomness of _X_ ( _9_ ) stems from the input _9_ ∈ K. 

**Example 3.1.1.** Toss a fair coin, labeled on one side with “0” and on the other side with “1”, exactly _n_ times. The appropriate probability space is (K, P(K), P), where K = {0, 1} _[n]_ and P is the uniform distribution on K. The result of the experiment is a vector _9_ = ( _9_ 1, _. . ._ , _9n_ ) with _9j_ = 0 or _9j_ = 1. Let _X_ from K → R be defined by 

**==> picture [161 x 10] intentionally omitted <==**

Then _X_ ( _9_ ) tells us how often “1” occurred, but we do no longer know in which order this happened. Of course, _X_ ( _9_ ) is random because, if one tosses the coin another _n_ times, it is very likely that _X_ attains a value different from that in the first trial. 

Here we state the most important question in this topic: how are the values of _X_ distributed? In our case _X_ attains the values _k_ ≤ _n_ with probabilities � _nk_ �2[–] _[n]_ . 

**Example 3.1.2.** Roll a fair die twice. The sample space describing this experiment consists of pairs _9_ = ( _9_ 1, _9_ 2), where _9_ 1, _9_ 2 ∈ {1, _. . ._ , 6}. Now define the mapping _X_ : K → R by _X_ ( _9_ ) := max{ _9_ 1, _9_ 2}. Thus, instead of recording the values of both rolls, we are only interested in the larger one. 

Other possible transformations are, for example, _X_ 1( _9_ ) := min{ _9_ 1, _9_ 2} or also _X_ 2( _9_ 1, _9_ 2) := _9_ 1 + _9_ 2. 

Let _A_ ∈A be an event. Recall that this event _A_ occurs if and only if we observe an _9_ ∈ _A_ . Suppose now _X_ : K → R is a given mapping from K into R and let _B_ ⊆ R be some event. When do we observe an _9_ ∈ K for which we have _X_ ( _9_ ) ∈ _B_ or, equivalently, when does the event 

**==> picture [114 x 9] intentionally omitted <==**

occur? To answer this question, let us recall the definition of the preimage of _B_ with respect to _X_ as given in eq. (A.1): 

**==> picture [116 x 11] intentionally omitted <==**

**106** 3 Random Variables and Their Distribution 

We observe an _9_ ∈ K for which _X_ ( _9_ ) ∈ _B_ if and only if _9_ ∈ _X_[–1] ( _B_ ). In other words, the event { _X_ ∈ _B_ } occurs if and only if _X_[–1] ( _B_ ) does so. Consequently, the probability to observe an _9_ ∈ K with _X_ ( _9_ ) ∈ _B_ should be P( _X_[–1] ( _B_ )). But to this end, we have to know that _X_[–1] ( _B_ ) ∈A; otherwise P( _X_[–1] ( _B_ )) is not defined at all. Thus, a natural condition for _X_ is _X_[–1] ( _B_ ) ∈A for “sufficiently many” subsets _B_ ⊆ R. The precise mathematical condition reads as follows. 

**Definition 3.1.3.** Let (K, A, P) be a probability space. A mapping _X_ : K → R is called a (real-valued) **random variable** (sometimes also called **random real number** ), provided that it satisfies the following condition: 

**==> picture [227 x 11] intentionally omitted <==**

Verbally, this condition says that for each Borel set _B_ ⊆ R, its preimage _X_[–1] ( _B_ ) has to be an element of the _3_ -field A. 

**Remark 3.1.4.** Condition (3.1) is purely technical and will not be important later on. But, in general, it cannot be avoided, at least if A /= P(K). On the contrary, if A = P(K), for example, if either K is finite or countably infinite, then **every** mapping _X_ : K → R is a random variable. Indeed, by trivial reason, in this case the condition _X_[–1] ( _B_ ) ∈A is always satisfied. 

**Remark 3.1.5.** In order to verify that a given mapping _X_ : K → R is a random variable, it is not necessary to show _X_[–1] ( _B_ ) ∈A for all Borel sets _B_ ⊆ R. It suffices to prove this only for some special Borel sets _B_ . More precisely, the following proposition holds. 

**Proposition 3.1.6.** _A function X_ : K → R _is a random variable if and only if, for all t_ ∈ R _, we have_ 

**==> picture [251 x 13] intentionally omitted <==**

_The assertion remains valid when we replace the intervals_ (–∞, _t_ ] _with intervals of the form_ (–∞, _t_ ) _, or we may take intervals_ [ _t_ , ∞) _and also_ ( _t_ , ∞) _._ 

**Proof:** Suppose first that _X_ is a random variable. Given _t_ ∈ R, the interval (–∞, _t_ ] is a Borel set, hence _X_[–1][�] (–∞, _t_ ]� ∈A. Thus, each random variable satisfies condition (3.2). To prove the converse implication, let _X_ be a mapping from K to R satisfying condition (3.2) for each _t_ ∈ R. Set 

**==> picture [116 x 11] intentionally omitted <==**

**107** 

3.2 Probability Distribution of a Random Variable 

In a first step, one proves[1] that C is a _3_ -field. Moreover, property (3.2) implies (–∞, _t_ ] ∈ C for each _t_ ∈ R. But B(R) is the smallest _3_ -field containing all these intervals. Since C is another _3_ -field containing the intervals (–∞, _t_ ], it has to be larger[2] than the smallest one, that is, we have C ⊇B(R). In other words, every Borel set belongs to C or, equivalently, for all _B_ ∈B(R) it follows _X_[–1] ( _B_ ) ∈A. Thus, as asserted, _X_ is a random variable. The proof for intervals of the other types goes along the same line. Here one has to use that these intervals generate the _3_ -field of Borel sets as well. ∎ 

## **3.2 Probability Distribution of a Random Variable** 

Suppose we are given a random variable _X_ : K → R. We define now a mapping P _X_ from B(R) to [0, 1] as follows: 

**==> picture [218 x 13] intentionally omitted <==**

Observe that P _X_ is well-defined. Indeed, since _X_ is a random variable, for all Borel sets _B_ ⊆ R we have _X_[–1] ( _B_ ) ∈A, hence P� _X_[–1] ( _B_ )� makes sense. To simplify the notation, given _B_ ∈B(R), we will often write 

**==> picture [127 x 10] intentionally omitted <==**

That is generally used and does not lead to any confusion. Having said this we may now define P _X_ also by 

**==> picture [71 x 10] intentionally omitted <==**

A first easy example shows how P _X_ is calculated in concrete cases. Other, more interesting examples will follow after some necessary preliminary considerations. 

**Example 3.2.1.** Toss a fair coin, labeled on one side by “0” and on the other side by “1,” three times. The sample space is K = {0, 1}[3] with the uniform distribution P describing probability measure. Let the random variable _X_ on K be defined by 

**==> picture [226 x 10] intentionally omitted <==**

> **1** Use Proposition A.2.1 to verify this. 

> **2** By the construction of C, it even coincides with B(R). 

**108** 3 Random Variables and Their Distribution 

It follows 

**==> picture [217 x 92] intentionally omitted <==**

Of course, these values describe the distribution of _X_ completely. Indeed, whenever _B_ ⊆ R, then 

**==> picture [82 x 35] intentionally omitted <==**

The proof of the next result heavily depends on properties of the preimage proved in Proposition A.2.1. 

**Proposition 3.2.2.** _Let_ (K, A, P) _be a probability space. For each random variable X_ : K → R _the mapping_ P _X_ : B(R) → [0, 1] _is a probability measure._ 

**Proof:** Using property (1) in Proposition A.2.1 one easily gets 

**==> picture [118 x 11] intentionally omitted <==**

as well as 

**==> picture [124 x 11] intentionally omitted <==**

Thus it remains to verify the _3_ -additivity of P _X_ . Take any sequence of disjoint Borel sets _B_ 1, _B_ 2, _. . ._ in R. Then also _X_[–1] ( _B_ 1), _X_[–1] ( _B_ 2), _. . ._ are disjoint subsets of K. To see this apply Proposition A.2.1, which, if _i_ /= _j_ , implies 

**==> picture [182 x 13] intentionally omitted <==**

Another application of Proposition A.2.1 and of the _3_ -additivity of P finally gives 

**==> picture [194 x 63] intentionally omitted <==**

Hence, P _X_ is a probability measure as asserted. 

∎ 

**109** 

3.2 Probability Distribution of a Random Variable 

**Definition 3.2.3.** The probability measure P _X_ on (R, B(R)) defined by 

**==> picture [262 x 13] intentionally omitted <==**

is called **probability distribution** of _X_ (with respect to P) or, in short, only **distribution** of _X_ . 

**Remark 3.2.4.** The distribution P _X_ is the most important characteristic of a random variable _X_ . In general, it is completely unimportant how a random variable is defined analytically; only its distribution matters. Thus, two random variables with identical distributions may be regarded as equivalent because they describe the same random experiment. 

Remark 3.2.4 leads us to the following definition: 

**Definition 3.2.5.** Two random variables _X_ 1 and _X_ 2 are said to be **identically distributed** provided that P _X_ ~~1~~ = P _X_ ~~2~~ . Hereby, it is not necessary that _X_ 1 and _X_ 2 are defined on the same sample space. Only their distributions have to coincide. In _d_ the case of identically distributed _X_ 1 and _X_ 2 one writes _X_ 1 = _X_ 2 . 

**Example 3.2.6.** Toss a fair coin, labeled on each side by “0” or “1,” twice. Let _X_ 1 be the value of the first toss and _X_ 2 that of the second one. Then 

**==> picture [203 x 21] intentionally omitted <==**

_d_ Hence, _X_ 1 and _X_ 2 are identically distributed or _X_ 1 = _X_ 2 . Both random variables describe the same experiment, namely to toss a fair coin one time. Now, toss the coin a _d_ third time and let _X_ 3 be the result of the third trial. Then we also have _X_ 1 = _X_ 3, but note that _X_ 1 and _X_ 3 are defined on different sample spaces. 

Next, we state and prove some general rules for evaluating the probability distribution of a given random variable. Here we have to distinguish between two different types of random variables, namely between discrete and continuous ones. Let us start with the discrete case. 

**Definition 3.2.7.** A random variable _X_ is **discrete** provided there exists an at most countably infinite set _D_ ⊂ R such that _X_ : K → _D_ . 

In other words, a random variable is discrete if it attains at most countably infinite many different values. 

**110** 3 Random Variables and Their Distribution 

**Remark 3.2.8.** If a random variable _X_ is discrete with values in _D_ ⊂ R, then, of course, 

**==> picture [88 x 10] intentionally omitted <==**

Consequently, in this case its probability distribution P _X_ is a discrete probability measure on R. In general, the converse is not valid as the next example shows. 

**Example 3.2.9.** We model the experiment of rolling a fair die by the probability space (R, P(R), P), where P({1}) = ⋅⋅⋅ = P({6}) = 1/6 and P({ _x_ }) = 0 whenever _x_ /= 1, _. . ._ , 6. If _X_ : R → R is defined by _X_ ( _s_ ) = _s_[2] then, of course, P _X_ is discrete. Indeed, we have P _X_ ( _D_ ) = 1, where _D_ = {1, 4, 9, 16, 25, 36}. On the other hand, _X_ does not attain values in a countably infinite set; its range is [0, ∞). 

**Remark 3.2.10.** If we look at Example 3.2.9 more thoroughly, then it becomes immediately clear that the values of _X_ outside of {1, _. . ._ , 6} are completely irrelevant. With a small change of _X_ , it will attain values in _D_ . More precisely, let _X_[˜] ( _9_ ) = 1 if _9_ /= 1, _. . ._ , 6 _d_ ˜ ˜ and _X_[˜] ( _k_ ) = _k_[2] , _k_ = 1, _. . ._ , 6; then _X_ = _X_ and _X_ has values in {1, 4, 9, 16, 25, 36}. 

This procedure is also possible in general: if P _X_ is discrete with P _X_ ( _D_ ) = 1 for some _d_ ˜ ˜ countable set _D_ , then we may change _X_ to _X_[˜] such that _X_ = _X_ and _X_ : K → _D_ . Indeed, choose some fixed _d_ 0 ∈ _D_ and set _X_[˜] ( _9_ ) = _X_ ( _9_ ) if _9_ ∈ _X_[–1] ( _D_ ) and _X_[˜] ( _9_ ) = _d_ 0 otherwise. Then P _X_ = P ˜ _X_ and _X_[˜] has values in _D_ . 

**Convention 3.1.** _Without losing generality we may always assume the following: if a random variable X has a discrete probability distribution, that is,_ P{ _X_ ∈ _D_ } = 1 _for some finite or countably infinite set D, then X attains values in D._ 

The second type of random variables we investigate is that of continuous ones.[3] 

**Definition 3.2.11.** A random variable _X_ is said to be **continuous** provided that its distribution P _X_ is a continuous probability measure. That is, P _X_ possesses a density _p_ . This function _p_ is called the **density function** or, in short, **density** of the random variable _X_ . 

**Remark 3.2.12.** One should not confuse the continuity of a random variable with the continuity of a function as taught in Calculus. The latter is an (analytic) property of a function, while the former is a property of its distribution. Moreover, whether or not 

> **3** The precise notation would be “absolutely continuous”; but for simplicity let us call them “continuous.” 

**111** 

3.2 Probability Distribution of a Random Variable 

a random variable _X_ is continuous depends not only on _X_ , but also on the underlying probability space. 

**Remark 3.2.13.** Another way to express that a random variable is continuous is as follows: there exists a function _p_ : R → [0, ∞) (the density of _X_ ) such that 

**==> picture [211 x 34] intentionally omitted <==**

or, equivalently, for all real numbers _a_ < _b_ , 

**==> picture [209 x 35] intentionally omitted <==**

How do we determine the probability distribution of a given random variable? To answer this question, let us first consider the case of **discrete** random variables. 

Thus, let _X_ be discrete with values in _D_ = { _x_ 1, _x_ 2, _. . ._ } ⊂ R. Then, as observed above, it follows P _X_ ( _D_ ) = 1, and, consequently, P _X_ is uniquely determined by the numbers 

**==> picture [303 x 11] intentionally omitted <==**

Moreover, for any _B_ ⊆ R it follows that 

**==> picture [150 x 24] intentionally omitted <==**

Consequently, in order to determine P _X_ for discrete _X_ it completely suffices to determine the _pj_ s defined by eq. (3.3). If we know ( _pj_ ) _j_ ≥1, then the probability distribution P _X_ of _X_ is completely described. 

**Remark 3.2.14.** In the literature, quite often, one finds a slightly different approach for the description of P _X_ . Define _p_ : R → [0, 1] by 

**==> picture [225 x 10] intentionally omitted <==**

This function _p_ is then called the **probability mass function** of _X_ . Note that _p_ ( _x_ ) = 0 whenever _x_ ∉ _D_ . This function _p_ satisfies _p_ ( _x_ ) ≥ 0,[�] _x_ ∈R _[p]_[(] _[x]_[) = 1 and] 

**==> picture [81 x 22] intentionally omitted <==**

In this setting, the numbers _pj_ in eq. (3.3) coincide with _p_ ( _xj_ ). 

**112** 3 Random Variables and Their Distribution 

**Example 3.2.15.** Roll a fair die twice. Let _X_ on {1, _. . ._ , 6}[2] be defined by 

_X_ ( _9_ ) = _X_ ( _9_ 1, _9_ 2) := _9_ 1 + _9_ 2 , _9_ = ( _9_ 1, _9_ 2) . 

Which distribution does _X_ possess? 

_Answer:_ The very first question one has to answer is always about the possible values of _X_ . In our case, _X_ attains values in _D_ = {2, _. . ._ , 12}, thus it suffices to determine 

**==> picture [270 x 10] intentionally omitted <==**

One easily gets 

**==> picture [232 x 70] intentionally omitted <==**

**==> picture [253 x 22] intentionally omitted <==**

**==> picture [224 x 45] intentionally omitted <==**

hence P _X_ is completely described. For example, it follows that 

**==> picture [298 x 21] intentionally omitted <==**

**Example 3.2.16.** A coin is labeled on one side by by “0” and and on the other side by “1” and biased as follows: for some _p_ ∈ [0, 1], number “1” shows up with probability _p_ , thus “0” with probability 1 – _p_ . We toss the coin _n_ times. The result is a sequence _9_ = ( _9_ 1, _. . ._ , _9n_ ), where _9i_ ∈ {0, 1}, hence the describing sample space is 

**==> picture [180 x 10] intentionally omitted <==**

For _i_ ≤ _n_ let _Xi_ : K → R be defined by _Xi_ ( _9_ ) := _9i_ . That is, _Xi_ ( _9_ ) is the value of the _i_ th trial. What distribution does _Xi_ possess? 

_Answer:_ In Example 1.9.11 we determined the probability measure P on P(K), which describes the _n_ -fold tossing of a biased coin. This probability measure was given by 

**==> picture [303 x 29] intentionally omitted <==**

**113** 

3.2 Probability Distribution of a Random Variable 

The random variable _Xi_ only attains the values “0” and “1.” Thus, in order to determine P _Xi_ it suffices to evaluate P _Xi_ ({0}) = P{ _9_ ∈ K : _9i_ = 0}. Let _9_ ∈ K be a sequence with _9i_ = 0. Then it may contain the value “1” at most _n_ – 1 times. Given _k_ ≤ _n_ – 1, there are exactly � _nk_ –1� such sequences _9_ with _9i_ = 0 and with _k_ times “1.” Therefore, we obtain 

**==> picture [287 x 80] intentionally omitted <==**

Of course, this also implies P _Xi_ ({1}) = _p_ . 

**Remark 3.2.17.** Note that all _X_ 1, _. . ._ , _Xn_ possess the same distribution, that is, 

**==> picture [62 x 13] intentionally omitted <==**

**Summary:** Let _X_ : K → R be a **discrete** random variable. In order to describe its distribution P _X_ , two things have to be done: (1) Determine the finite or countably infinite set _D_ ⊂ R for which _X_ : K → _D_ . (2) For each _x_ ∈ _D_ evaluate 

**==> picture [167 x 10] intentionally omitted <==**

If _B_ ⊆ R, then it follows 

**==> picture [166 x 22] intentionally omitted <==**

How do we determine the probability distribution of a random variable if it is **continuous** ? For each _x_ ∈ R, P{ _X_ = _x_ } = 0, hence the values of P{ _X_ = _x_ } cannot be used to describe P _X_ as they did in the discrete case. Consequently, a different approach is needed, and this approach is based on the use of distribution functions. 

**Definition 3.2.18.** Let _X_ be a random variable, either discrete or continuous. Then its ( **cumulative** ) **distribution function** _FX_ : R → [0, 1] is defined by 

**==> picture [246 x 10] intentionally omitted <==**

**114** 3 Random Variables and Their Distribution 

**Remark 3.2.19.** Observe that for discrete and continuous random variables the distribution function equals 

**==> picture [162 x 34] intentionally omitted <==**

respectively. Here, in the discrete case, the _xj_ s and _pj_ s are as in eq. (3.3), while _p_ denotes the density of _X_ in the continuous case. 

Furthermore, note that _FX_ is nothing else than the distribution function of the probability measure P _X_ , as it was introduced in Definition 1.7.1. Consequently, it possesses all properties of a “usual” distribution function as stated in Proposition 1.7.9. 

**Proposition 3.2.20.** _Let FX be defined by eq._ (3.6) _. Then it possesses the following properties._ 

- (1) _FX is nondecreasing._ 

- (2) _It follows FX_ (–∞) = 0 _as well as FX_ (∞) = 1 _._ 

- (3) _FX is continuous from the right._ 

_Furthermore, if t_ ∈ R _, then_ 

**==> picture [112 x 10] intentionally omitted <==**

_In particular, if X is continuous, then FX is a continuous function from_ R _to_ [0, 1] _._ 

**Remark 3.2.21.** Note that the converse of the last implication does not hold. Indeed, there exist random variables _X_ for which _FX_ is continuous, but _X_ does not possess a density. Such random variables are said to be **singularly continuous** . These are exactly those random variables for which the probability measure P _X_ is singularly continuous in the sense of Remark 1.7.16. 

The next result shows that under slightly stronger conditions about _FX_ a density of _X_ exists. 

**Proposition 3.2.22.** _Let FX be continuous and continuously differentiable with the exception of at most finitely many points. Then X is continuous with density p_ ( _t_ ) = d[d] _t[F][X]_[(] _[t]_[)] _[.] Hereby the values of p may be chosen arbitrarily at points where the derivative does not exist; for example, set p_ ( _t_ ) = 0 _for those points._ 

**Proof:** The proof follows from the corresponding properties of distribution functions for probability measures. Recall that _FX_ is the distribution function of P _X_ . ∎ 

**115** 

3.2 Probability Distribution of a Random Variable 

The previous proposition provides us with a method to determine the density of a given random variable _X_ . Determine the distribution function _FX_ and differentiate it. The obtained derivative is the density function we are looking for. 

The next three examples demonstrate how this method applies. 

**Example 3.2.23.** Let P be the uniform distribution on a sphere _K_ of radius 1. That is, for each Borel set _B_ ∈B(R[2] ) we have 

**==> picture [139 x 23] intentionally omitted <==**

Define the random variable _X_ : R[2] → R by _X_ ( _x_ 1, _x_ 2) := _x_ 1. Of course, we have _FX_ ( _t_ ) = 0 whenever _t_ < –1 and _FX_ ( _t_ ) = 1 when _t_ > 1. Thus, it suffices to determine _FX_ ( _t_ ) if –1 ≤ _t_ ≤ 1. For those _t_ ∈ R we obtain 

**==> picture [79 x 22] intentionally omitted <==**

where _St_ is the half-space {( _x_ 1, _x_ 2) ∈ R[2] : _x_ 1 ≤ _t_ }. 

**==> picture [96 x 96] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.0<br>S_t<br>K 0.5<br>–1.0 –0.5 0.5 1.0<br>–0.5<br>–1.0<br>**----- End of picture text -----**<br>


**Figure 3.1:** The intersecting set between _K_ and the half-space _St_ . 

If | _t_ | ≤ 1, then 

**==> picture [123 x 35] intentionally omitted <==**

hence, 

**==> picture [99 x 35] intentionally omitted <==**

and by the fundamental theorem of Calculus, we finally get 

**==> picture [147 x 21] intentionally omitted <==**

**116** 3 Random Variables and Their Distribution 

Summing up, the random variable _X_ has the density _p_ with 

**==> picture [229 x 29] intentionally omitted <==**

**Example 3.2.24.** The probability space is the same as in Example 3.2.23, but this time we define _X_ by 

**==> picture [148 x 18] intentionally omitted <==**

Of course, it follows _FX_ ( _t_ ) = 0 if _t_ < 0 while _FX_ ( _t_ ) = 1 if _t_ > 1. Take _t_ ∈ [0, 1]. Then 

**==> picture [121 x 24] intentionally omitted <==**

where _K_ ( _t_ ) denotes a sphere of radius _t_ . Differentiating _FX_ with respect to _t_ gives the density 

**==> picture [93 x 30] intentionally omitted <==**

**Example 3.2.25.** Let P be the uniform distribution on [0, 1] and define the random variable _X_ by _X_ ( _s_ ) = min{ _s_ , 1 – _s_ }, _s_ ∈ R. Find the probability distribution of _X_ . 

_Answer:_ 

**==> picture [212 x 10] intentionally omitted <==**

Thus it remains to evaluate _FX_ ( _t_ ) for 0 ≤ _t_ ≤ 1/2. Here we obtain 

**==> picture [250 x 26] intentionally omitted <==**

Differentiating gives _FX_[′][(] _[t]_[)][=][2 if 0][≤] _[t]_[≤][1/2 and] _[ F][X]_[(] _[t]_[)][=][0 otherwise. Hence][ P] _[X]_[is the] uniform distribution on [0, 1/2]. 

**Summary:** To determine the density of a **continuous** random variable, proceed as follows: 

- (1) Determine _FX_ ( _t_ ) = P{ _X_ ≤ _t_ }. 

- (2) Differentiate _FX_ . Then the derivative _p_ ( _t_ ) = _FX_[′][(] _[t]_[) is the desired density.] 

**117** 

3.3 Special Distributed Random Variables 

## **3.3 Special Distributed Random Variables** 

We agree upon the following notation: a random variable _X_ is said to be _ABC_ - distributed (or distributed according to _ABC_ ) if its probability distribution is a probability measure of type _ABC_ . For example, a random variable is **Bn,p-distributed** (or distributed according to _Bn_ , _p_ ) if P _X_ = _Bn_ , _p_ , that is, if 

**==> picture [180 x 24] intentionally omitted <==**

In this way we define the following random variables of special type: _X_ is 

1. **uniformly distributed** on { _x_ 1, _. . ._ , _xN_ } if 

**==> picture [140 x 21] intentionally omitted <==**

2. **Poisson distributed** or Pois _+_ -distributed if 

**==> picture [132 x 23] intentionally omitted <==**

3. **hypergeometric distributed** if 

**==> picture [163 x 29] intentionally omitted <==**

4. **Gp-distributed** or geometric distributed if 

**==> picture [157 x 11] intentionally omitted <==**

5. **B**[–] **n,p[-distributed]**[ or negatively binomial distributed if] 

**==> picture [298 x 24] intentionally omitted <==**

**Remark 3.3.1.** In view of Convention 3.1 we may suppose that all random variables of the preceding type are discrete. More precisely, we even may assume that _X_ has values in the (at most countably infinite) set _D_ with P _X_ ( _D_ ) = 1. For example, if _X_ is _Bn_ , _p_ -distributed we may suppose that _X_ has values in {0, _. . ._ , _n_ }. 

In quite similar way we denote special distributed continuous random variables. A real-valued random variable _X_ is said to be 

**118** 3 Random Variables and Their Distribution 

1. **uniformly distributed** on [ _!_ , _"_ ] if P _X_ is the uniform distribution on [ _!_ , _"_ ]. That is, if [ _a_ , _b_ ] ⊆ [ _!_ , _"_ ], then 

**==> picture [89 x 24] intentionally omitted <==**

2. **normally distributed** or N ( _,_ , _3_[2] )-distributed if 

**==> picture [157 x 35] intentionally omitted <==**

3. **standard normally distributed** if it is N (0, 1)-distributed, that is, 

**==> picture [132 x 35] intentionally omitted <==**

4. **gamma distributed** or A _!_ , _"_ -distributed if for 0 ≤ _a_ < _b_ < ∞ 

**==> picture [158 x 35] intentionally omitted <==**

5. **E** _+_ , **n-distributed** or Erlang distributed if it is A _+_ –1, _n_ -distributed, that is, for 0 ≤ _a_ < _b_ < ∞ 

**==> picture [155 x 35] intentionally omitted <==**

6. **E** _+_ **-distributed** or exponentially distributed if for 0 ≤ _a_ < _b_ < ∞ 

**==> picture [165 x 35] intentionally omitted <==**

7. **Cauchy distributed** if 

**==> picture [214 x 35] intentionally omitted <==**

**Remark 3.3.2.** If a random variable _X_ possesses a special distribution, then all properties of P _X_ carry over to _X_ . For example, in this language we may now formulate Poisson’s limit theorem (Proposition 1.4.22) as follows. 

Let _Xn_ be _Bn_ , _pn_ -distributed and suppose that _n pn_ → _+_ > 0 as _n_ →∞. Then 

**==> picture [170 x 14] intentionally omitted <==**

where _X_ is Pois _+_ -distributed. Or if _X_ is gamma distributed, then P{ _X_ > 0} = P _X_ ((0, ∞)) = 1, and so on. 

**119** 

3.4 Random Vectors 

**Remark 3.3.3.** A common question is **how does one get a random variable** _**X**_ **possessing a certain given distribution** . For example, how do we construct a binomial or a normally distributed random variable? Suppose we want to model the rolling of a die by a random variable _X_ , which is uniformly distributed on {1, _. . ._ , 6}. The easiest solution is to take K = {1, _. . ._ , 6} endowed with the uniform distribution P and define _X_ by _X_ ( _9_ ) = _9_ . But this is not the only way to get such a random variable. One may also roll the die _n_ times and choose _X_ as the value of the first (or of the second, etc.) roll. In a similar way random variables with other probability distribution may be constructed. Further possibilities to model random variables will be investigated in Section 4.4. 

**Summary:** There are two ways to model a random experiment. The **classical approach** is to construct a **probability space** that describes this experiment. For example, if we toss a fair coin _n_ times and record the number of “heads,” then this may be described by the sample space {0, _. . ._ , _n_ } endowed with the probability measure _Bn_ ,1/2. **Another way** to model a certain random experiment is to choose a **random variable** _X_ so that the probability of the occurrence of an event _B_ ⊆ R equals P{ _X_ ∈ _B_ }. For example, the above experiment of tossing a coin may also be described by a binomial distributed random variable _X_ (with parameters _n_ and 1/2). The great advantage of the second approach is that random variables allow algebraic operations. For example, they can be added, multiplied, or linearly combined. We will use this advantage extensively in the following sections. 

## **3.4 Random Vectors** 

Suppose we are given _n_ random variables _X_ 1, _. . ._ , _Xn_ defined on a sample space K. Our objective is to combine these _n_ variables into a single variable. More precisely, we will investigate the following type of vector-valued mappings. 

**Definition 3.4.1.** Let _X_[⃗] be a mapping from K → R _[n]_ represented as 

**==> picture [149 x 14] intentionally omitted <==**

Then, _X_[⃗] is said to be an ( _n_ -dimensional) **random vector** or **vector valued random variable** , provided that each of the _Xj_ s is a (real-valued) random variable. The random variables _Xj_ , 1 ≤ _j_ ≤ _n_ , are called **coordinate mappings** of _X_[⃗] . 

Instead of _X_[⃗] , we may also write ( _X_ 1, _. . ._ , _Xn_ ), that is, 

**==> picture [193 x 10] intentionally omitted <==**

**120** 3 Random Variables and Their Distribution 

A random vector _X_[⃗] maps K into R _[n]_ , that is, we assign to each observed _9_ ∈ K a vector ⃗ _X_ ( _9_ ). The mapping ⃗ _X_ is again fixed and nonrandom. The randomness of ⃗ _X_ ( _9_ ) is caused by the input. 

**Example 3.4.2.** Roll a die two times. Let _X_ 1 be the maximum value, _X_ 2 the minimum and _X_ 3 the sum of both rolls. The three-dimensional vector _X_[⃗] = ( _X_ 1, _X_ 2, _X_ 3) maps K = {1, _. . ._ , 6}[2] into R[3] . For example, the pair (2, 5) is mapped to (5, 2, 7) or (5, 6) to (6, 5, 11). 

**Example 3.4.3.** Suppose there are _N_ people in an auditorium. Enumerate them from 1 to _N_ and choose one person according to the uniform distribution on {1, _. . ._ , _N_ }. Say we have chosen person _k_ . Let _X_ 1( _k_ ) be the height of this person and _X_ 2( _k_ ) his or her weight. As a result, we get a random two-dimensional vector ( _X_ 1( _k_ ), _X_ 2( _k_ )). 

**Example 3.4.4.** We place _n_ balls into _m_ urns successively. Hereby, each urn is equally likely. If _Xj_ denotes the number of balls in urn _j_ , then we get an _m_ -dimensional vector _X_[⃗] = ( _X_ 1, _. . ._ , _Xm_ ). Observe that the values of _X_[⃗] lie in the set _D_ = {( _k_ 1, _. . ._ , _km_ ) : _k_ 1 + ⋅⋅⋅ + _km_ = _n_ } ⊂ N _[m]_ 0[.] 

**Remark 3.4.5.** The preceding examples suggest that the values of the coordinate mappings depend on each other. For instance, in Example 3.4.3 larger values of _X_ 1 make also those of _X_ 2 more likely and vice versa. A basic aim of the following sections is to confirm this guess, that is, we want to find a mathematical formulation that describes whether or not two or more random variables are dependent or independent. 

## **3.5 Joint and Marginal Distributions** 

The values of the vector _X_[⃗] are randomly distributed in R _[n]_ . Consequently, as in the case of random variables, events of the form { _X_[⃗] ∈ _B_ } occur with certain probabilities. But, in contrast to the case of random variables, the event _B_ is now a subset of R _[n]_ , not of R as before. More precisely, for events _B_ ⊆ R _[n]_ we are interested in the following quantity[4] : 

**==> picture [289 x 14] intentionally omitted <==**

The next proposition gives the exact formulation of the problem. 

> **4** For random vectors _X_[⃗] and _B_ ∈B(R _[n]_ ) it follows that _X_[⃗][–1] ( _B_ ) ∈A. This can be proved by similar methods as we used in the proof of Proposition 3.1.6. Thus, if _B_ ∈B(R _[n]_ ), then eq. (3.8) and also eq. (3.9) are well-defined. 

**121** 

3.5 Joint and Marginal Distributions 

**Definition 3.5.1.** Let _X_[⃗] : K → R _[n]_ be a random vector with coordinate mappings _X_ 1, _. . ._ , _Xn_ . For each Borel set _B_ ∈B(R _[n]_ ) we set 

**==> picture [231 x 15] intentionally omitted <==**

The mapping P _X_ ⃗ from B(R _[n]_ ) into [0, 1] is said to be the **probability distribution** , or, in short, the **distribution** of _X_[⃗] . Often, P _X_ ⃗ = P( _X_ 1, _..._ , _Xn_ ) will also be called the **joint distribution** of _X_ 1, _. . ._ , _Xn_ . 

In eq. (3.9) we used the shorter expression 

**==> picture [127 x 12] intentionally omitted <==**

As for random variables the following is also valid in the case of random vectors. 

**Proposition 3.5.2.** _The mapping_ P _X_ ⃗ _is a probability measure defined on_ B(R _[n]_ ) _._ 

**Proof:** The proof is completely analogous to that of Proposition 3.2.2. Therefore, we decide not to present it here. ∎ 

Let us evaluate P _X_ ⃗ ( _B_ ) for special Borel sets _B_ ⊆ R _[n]_ . If _Q_ is a box in R _[n]_ as in eq. (1.65), that is, for certain real numbers _ai_ < _bi_ we have 

**==> picture [116 x 10] intentionally omitted <==**

then it follows that 

**==> picture [276 x 15] intentionally omitted <==**

The last expression may also be written as 

**==> picture [139 x 10] intentionally omitted <==**

Hence, for each box _Q_ = [ _a_ 1, _b_ 1] × ⋅⋅⋅× [ _an_ , _bn_ ], we obtain 

**==> picture [173 x 11] intentionally omitted <==**

**122** 3 Random Variables and Their Distribution 

Thus the quantity P _X_ ⃗ ( _Q_ ) is the probability of the occurrence of the following event: _X_ 1 attains a value in [ _a_ 1, _b_ 1], and **at the same time** _X_ 2 attains a value in [ _a_ 2, _b_ 2], and so on up to _Xn_ attains a value in [ _an_ , _bn_ ]. 

**Example 3.5.3.** Roll a fair die three times. Let _X_ 1, _X_ 2, and _X_ 3 be the observed values in the first, second, and third roll. If _Q_ = [1, 2] × [0, 1] × [3, 4], then it follows 

**==> picture [184 x 21] intentionally omitted <==**

**Remark 3.5.4.** The previous considerations can easily be generalized to sets _B_ ⊆ R _[n]_ of the form _B_ = _B_ 1 × ⋅⋅⋅× _Bn_ with _Bj_ ∈B(R). Then 

**==> picture [238 x 11] intentionally omitted <==**

Next we introduce the notion of marginal distributions of a random vector. 

**Definition 3.5.5.** Let _X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) be a random vector. The _n_ probability measures P _X_ 1 to P _Xn_ are called the **marginal distributions** of _X_[⃗] . 

Observe that each marginal distribution P _Xj_ is a probability measure on B(R), while the joint distribution P( _X_ 1, _..._ , _Xn_ ) is a probability measure defined on B(R _[n]_ ). 

In this context, the following important question arises: does the joint distribution determine the marginal distributions and/or can the joint distribution be derived from the marginal ones? 

The next proposition gives the first answer. 

**Proposition 3.5.6.** _Let X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) _be a random vector. If_ 1 ≤ _j_ ≤ _n and B_ ∈B(R) _, then it follows_ 

**==> picture [188 x 23] intentionally omitted <==**

_In particular, the joint distribution determines the marginal ones._ 

**Proof:** The proof is a direct consequence of formula (3.10). Let us apply it to _Bi_ = R if _i_ /= _j_ and to _Bj_ = _B_ . Then, as asserted, 

**==> picture [295 x 41] intentionally omitted <==**

The question whether or not the marginal distributions determine the joint distribution is postponed for a moment. It will be investigated in Example 3.5.8 and, more 

**123** 

3.5 Joint and Marginal Distributions 

thoroughly, in Section 3.6. Before investigating this problem, let us derive some concrete formulas to evaluate the marginal distributions. Here we consider the two cases of discrete and continuous random variables separately. 

## **3.5.1 Marginal Distributions: Discrete Case** 

To make the results in this subsection easier to understand, we only consider the case of two-dimensional vectors. That is, we investigate two random variables and show how their distributions may be derived from their joint one. We indicate later on how this approach extends to more than two random variables. 

In order to avoid confusing notations with many indices, given a two-dimensional random vector, we denote its coordinate mappings by _X_ and _Y_ and not by _X_ 1 and _X_ 2. This should not lead to mix-ups. Thus, we investigate the random vector ( _X_ , _Y_ ) with joint distribution P( _X_ , _Y_ ) and marginal distributions P _X_ and P _Y_ . This vector acts as 

**==> picture [139 x 10] intentionally omitted <==**

Suppose now that _X_ and _Y_ are discrete. Then, there are finite or countably infinite sets _D_ = { _x_ 1, _x_ 2, _. . ._ } and _E_ = { _y_ 1, _y_ 2, _. . ._ } such that _X_ : K → _D_ as well as _Y_ : K → _E_ . Consequently, the vector ( _X_ , _Y_ ) maps K into the (at most countably infinite) set _D_ × _E_ ⊂ R[2] . Observe that 

**==> picture [128 x 12] intentionally omitted <==**

hence P( _X_ , _Y_ ) is discrete as well and uniquely described by the numbers 

**==> picture [289 x 12] intentionally omitted <==**

More precisely, given _B_ ⊆ R[2] , then 

**==> picture [168 x 26] intentionally omitted <==**

We turn now to the description of the marginal distributions P _X_ and P _Y_ . These are uniquely determined by the numbers 

**==> picture [291 x 11] intentionally omitted <==**

In other words, if _B_ , _C_ ⊆ R, then it follows 

**==> picture [256 x 25] intentionally omitted <==**

**124** 3 Random Variables and Their Distribution 

The next proposition is nothing else than a reformulation of Proposition 3.5.6 in the case of discrete random variables. 

**Proposition 3.5.7.** _Let the probabilities pij, qi, and rj be defined by eqs._ (3.11) _and_ (3.12) _, respectively. Then the qis and rjs may be evaluated by the following equations:_ 

**==> picture [266 x 30] intentionally omitted <==**

**Proof:** As already mentioned, Proposition 3.5.7 is a direct consequence of Proposition 3.5.6. But for better understanding we prefer to give a direct proof. 

By virtue of the _3_ -additivity of P it follows 

**==> picture [240 x 69] intentionally omitted <==**

This proves the first part. The proof for the _rj_ s follows exactly along the same line. Here, one uses 

**==> picture [302 x 49] intentionally omitted <==**

This completes the proof. 

The equations in Proposition 3.5.7 may be represented in table form as follows: 

|_Y_\_X_|_x_1<br>_x_2<br>_x_3<br>⋅<br>⋅||
|---|---|---|
|_y_1<br>_y_2<br>_y_3<br>⋅<br>⋅|_p_11<br>_p_21<br>_p_31<br>⋅<br>⋅<br>_p_12<br>_p_22<br>_p_32<br>⋅<br>⋅<br>_p_13<br>_p_23<br>_p_33<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅|_r_1<br>_r_2<br>_r_3<br>⋅<br>⋅|
||_q_1<br>_q_2<br>_q_3<br>⋅<br>⋅|1|



The entries in the above matrix are the corresponding probabilities. For example, the entry _p_ 32 is put into the row marked by _x_ 3 and into the column where one finds _y_ 2 at the left-hand side. This tells us _p_ 32 is the probability that _X_ attains the value _x_ 3 and, **at the** 

**125** 

3.5 Joint and Marginal Distributions 

**same time** , _Y_ equals _y_ 2. At the right and at the lower margins,[5] one finds the corresponding sums of the columns and of the rows, respectively. These numbers describe the marginal distributions (that of _X_ at the bottom and that of _Y_ at the right margin). Finally, the number “1” at the right lower corner says that both the right column and bottom row have to add up to “1.” 

**Example 3.5.8.** There are four balls in an urn, two labeled with “0” and another two labeled with “1.” Choose two balls without replacing the first one. Let _X_ be the value of the first ball and _Y_ that of the second. Direct calculations (use the law of multiplication) lead to 

**==> picture [172 x 50] intentionally omitted <==**

In tabular form this result reads as follows: 

**==> picture [58 x 58] intentionally omitted <==**

Now suppose that we replace the first ball. This time we denote the values of the first and second ball by _X_[′] and _Y_[′] , respectively. The corresponding table may now be written as follows: 

**==> picture [69 x 58] intentionally omitted <==**

Let us look at Example 3.5.8 more thoroughly. In both cases (nonreplacing and replacing) the marginal distributions coincide, that is, P _X_ = P _X_ ′ and P _Y_ = P _Y_ ′ . But, on the other hand, the joint distributions are different, that is, we have P( _X_ , _Y_ ) /= P( _X_ ′, _Y_ ′). 

**Conclusion:** The marginal distributions do **not** , in general, determine the joint distribution. Recall that Proposition 3.5.6 asserts the converse implication: The marginal distributions can be derived from the joint distribution. 

**5** This explains the name “marginal” for the distribution of the coordinate mappings. 

**126** 3 Random Variables and Their Distribution 

**Example 3.5.9.** Roll a fair die twice. Let _X_ be the minimum value of both rolls and _Y_ the maximum. Then, if _k_ , _l_ = 1, _. . ._ , 6, it is easy to see that 

**==> picture [128 x 52] intentionally omitted <==**

Hence, the joint distribution in table form looks as follows: 

**==> picture [158 x 148] intentionally omitted <==**

If, for example, _B_ = {(4, 5), (5, 4), (6, 5), (5, 6)}, then the values in the table imply P( _X_ , _Y_ )( _B_ ) = 1/9. In the same way, one gets P{2 ≤ _X_ ≤ 4} = (9 + 7+ 5)/36 = 7/12. 

To finish, we shortly go into the case of more than two discrete random variables. Thus, let _X_ 1, _. . ._ , _Xn_ be random variables with _Xj_ : K → _Dj_ , where the sets _Dj_ are either finite or countably infinite. The set _D_ defined by 

**==> picture [173 x 11] intentionally omitted <==**

is at most countably infinite and _X_[⃗] : K → _D_ . Consequently, P _X_ ⃗ is uniquely described by the probabilities 

**==> picture [182 x 12] intentionally omitted <==**

**Proposition 3.5.10.** _For_ 1 ≤ _j_ ≤ _n and x_ ∈ _Dj,_ 

**==> picture [256 x 25] intentionally omitted <==**

**Proof:** The proof is exactly the same as that of Proposition 3.5.7. Therefore, we omit it. ∎ 

Next, we want to state an important example that shows how Proposition 3.5.10 applies. To do so we need the following definition. 

**127** 

3.5 Joint and Marginal Distributions 

**Definition 3.5.11.** Let _n_ and _m_ be integers with _m_ ≥ 2 and let _p_ 1, _. . ._ , _pm_ be certain success probabilities satisfying _pj_ ≥ 0 and _p_ 1 + ⋅⋅⋅ + _pm_ = 1. An _m_ -dimensional random vector _X_[⃗] = ( _X_ 1, _. . ._ , _Xm_ ) is called **multinomial distributed** with parameters _n_ and _p_ 1, _. . ._ , _pm_ if, whenever _k_ 1 + ⋅⋅⋅ + _km_ = _n_ , then 

**==> picture [218 x 23] intentionally omitted <==**

Equivalently, a random vector _X_[⃗] is multinomial distributed if and only if its probability distribution P _X_ ⃗ is a multinomial distribution as introduced in Definition 1.4.12. 

**Remark 3.5.12.** The _m_ -dimensional random vector _X_[⃗] in Example 3.4.4 is multinomial distributed with parameters _n_ and _pj_ = 1/ _m_ . That means 

**==> picture [286 x 24] intentionally omitted <==**

**Example 3.5.13.** Let _X_[⃗] = ( _X_ 1, _. . ._ , _Xm_ ) be a multinomial random vector with parameters _n_ and _p_ 1, _. . ._ , _pm_ . What are the marginal distributions of _X_[⃗] ? 

_Answer:_ To simplify the calculations, we only determine the probability distribution of _Xm_ . The other cases follow in the same way. First note that in the notation of Proposition 3.5.10 

**==> picture [216 x 29] intentionally omitted <==**

Consequently, Proposition 3.5.10 leads to 

**==> picture [271 x 153] intentionally omitted <==**

Hereby, in the last step, we used the multinomial theorem (Proposition A.16) with _m_ –1 summands, with power _n_ – _k_ and entries _p_ 1, _. . ._ , _pm_ –1. 

**128** 3 Random Variables and Their Distribution 

Thus _Xm_ is binomial distributed with parameters _n_ and _pm_ . In the same way one gets that each _Xj_ is _Bn_ , _pj_ -distributed. 

**Remark 3.5.14.** The previous result can also be seen more directly without using Proposition 3.5.10. Assume we place _n_ particles into _m_ boxes, where _pj_ is the probability to put a single particle into box _j_ . Fix some _j_ ≤ _m_ and and let success occur if a particle is placed into box _j_ . Then _Xj_ equals the number of successes, hence it is _Bn_ , _pj_ -distributed. Note that failure occurs if the particle is not placed into box _j_ , and the probability for this is given by 1 – _pj_ =[�] _[n] ii_ =1/= _j[p][i]_[.] 

## **3.5.2 Marginal Distributions: Continuous Case** 

Let us turn now to the continuous case. Analogous to Definition 3.2.7, a random vector is said to be continuous whenever it possesses a density.[6] More precisely, we suppose that a random vector shares the following property. 

**Definition 3.5.15.** A random vector _X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) is said to be **continuous** if there is a function _p_ : R _[n]_ → R such that, for all numbers, _aj_ < _b_ 1, 1 ≤ _j_ ≤ _n_ , 

**==> picture [292 x 36] intentionally omitted <==**

**==> picture [291 x 57] intentionally omitted <==**

The function _p_ is called the **density function** of _X_[⃗] or also the **joint density** of _X_ 1, _. . ._ , _Xn_ . 

**Remark 3.5.16.** Observe that a random vector _X_[⃗] is continuous if and only if its probability distribution P _X_ ⃗ is so, that is, the joint distribution of _X_ 1, _. . . Xn_ , is a continuous probability measure on B(R _[n]_ ) in the sense of Definition 1.8.5. Moreover, its density function coincides with the density of P _X_ ⃗ . 

> **6** The following is true: for continuous random variables the generated vector possesses a density. The proof is far above the scope of this book. Furthermore, we do not need this assertion because we assume _X_[⃗] to be continuous, not the _Xj_ s. 

**129** 

3.5 Joint and Marginal Distributions 

In the case of continuous random variables, the marginal distributions are evaluated by the following rule. 

**Proposition 3.5.17.** _If a random vector X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) _has density p_ : R _[n]_ → R _, then for each j_ ≤ _n the random variable Xj is continuous with density_ 

**==> picture [323 x 49] intentionally omitted <==**

_If n_ = 2 _, the above formula reads as_ 

**==> picture [228 x 32] intentionally omitted <==**

**Proof:** Fix an integer _j_ ≤ _n_ . An application of Proposition 3.5.6 implies 

**==> picture [302 x 150] intentionally omitted <==**

with _pj_ defined by eq. (3.13). The interchange of the integrals was justified by Fubini’s theorem (Proposition A.5.5); note that _p_ is a density, hence it is non-negative. Since the preceding equation holds for all real numbers _a_ < _b_ , the function _pj_ has to be a density of P _Xj_ . This completes the proof. ∎ 

**Remark 3.5.18.** Another way to formulate Proposition 3.5.17 is as follows: if the function _p_ : R _[n]_ → R is a joint density of _X_ 1, _. . ._ , _Xn_ , then _p_ 1, _. . ._ , _pn_ defined in eq. (3.13) are densities of the random variables _X_ 1, _. . ._ , _Xn_ , respectively. 

**Example 3.5.19.** Choose by random a point _x_ = ( _x_ 1, _x_ 2, _x_ 3) in the unit ball of R[3] . How are the coordinates _x_ 1, _x_ 2, and _x_ 3 distributed? 

**130** 3 Random Variables and Their Distribution 

_Answer:_ Let _X_[⃗] = ( _X_ 1, _X_ 2, _X_ 3) be uniformly distributed on the unit ball 

**==> picture [136 x 12] intentionally omitted <==**

Then the joint density is given by[7] 

**==> picture [87 x 29] intentionally omitted <==**

An application of Proposition 3.5.17 leads to _p_ 1( _x_ 1) = 0 whenever | _x_ 1| > 1 and, if | _x_ 1| ≤ 1, then it follows that 

**==> picture [216 x 33] intentionally omitted <==**

Hence, _X_ 1 has the density 

**==> picture [134 x 29] intentionally omitted <==**

Of course, by symmetry _X_ 2 and _X_ 3 possess exactly the same distribution densities. 

**Example 3.5.20.** Suppose the two-dimensional random vector ( _X_ 1, _X_ 2) has the density _p_ defined by[8] 

**==> picture [156 x 29] intentionally omitted <==**

Then, the density _p_ 1 of _X_ 1 is given by 

**==> picture [264 x 36] intentionally omitted <==**

and _p_ 1( _x_ 1) = 0 if _x_ 1 ∉ [0, 1]. 

In the case of _p_ 2, the density of _X_ 2, it follows that 

**==> picture [242 x 34] intentionally omitted <==**

and _p_ 2( _x_ 2) = 0 if _x_ 2 ∉ [0, 1]. 

**7** Recall vol3( _K_ ) =[4] 3 _[0]_[.] 

**8** Check that _p_ is indeed a probability density. 

3.6 Independence of Random Variables **131** 

## **3.6 Independence of Random Variables** 

The central question considered in this section is as follows: when are _n_ given random variables independent? Surely everybody has an intuitive idea about the independence or dependence of random values. But how do we express this property by a mathematical formula? Let us try to approach a solution of this problem with an example. 

**Example 3.6.1.** Roll a fair die twice and define the two random variables _X_ 1 and _X_ 2 as a result of the first and second roll, respectively. These random variables are intuitively independent of each other. But what formulas do these express? Take two subsets _B_ 1, _B_ 2 ∈ {1, _. . ._ , 6} and look at their preimages _A_ 1 = _X_ 1[–1][(] _[B]_[1][) and] _[ A]_[2][=] _[X]_ 2[–1][(] _[B]_[2][). Then] _[ A]_[1] occurs if the first result belongs to _B_ 1 while the same is true for _A_ 2 whenever the second result belongs to _B_ 2. For example, _A_ 1 might be that the first result is an even number while _A_ 2 could occur if the second result equals “4.” The basic observation is, no matter how _B_ 1 and _B_ 2 were chosen, the occurrence of their preimages _A_ 1 and _A_ 2 only depends on the first or second roll, respectively. Therefore, they should be independent (as events) in the sense of Definition 2.2.2, that is, the following equation should hold: 

**==> picture [271 x 39] intentionally omitted <==**

This observation leads us to the following definition of independence. 

**Definition 3.6.2.** Let _X_ 1, _. . ._ , _Xn_ be _n_ random variables mapping K into R. These variables are said to be (stochastically) **independent** if, for all Borel sets _Bj_ ⊆ R, 

**==> picture [270 x 10] intentionally omitted <==**

**Remark 3.6.3.** By virtue of Remark 3.5.4, eq. (3.14) may also be written as 

**==> picture [238 x 12] intentionally omitted <==**

Before proceeding further, we shortly recall Corollary 1.9.7. 

**Corollary 3.6.4.** _Given n probability measures_ P1, _. . ._ , P _n defined on_ B(R) _, there exists a unique probability measure_ P _on_ B(R _[n]_ ) _, the product measure denoted by P_ = P1 ⊗⋅⋅⋅ ⊗ P _n, such that for all Borel sets Bj_ ⊆ R 

**==> picture [252 x 10] intentionally omitted <==**

**132** 3 Random Variables and Their Distribution 

Now, we are prepared to state the characterization of independent random variables by properties of their distributions. 

**Proposition 3.6.5.** _The random variables X_ 1, _. . ._ , _Xn are independent if and only if their joint distribution coincides with the product probability of the marginal distributions. That is, if and only if_ 

**==> picture [120 x 11] intentionally omitted <==**

**Proof:** In view of Corollary 3.6.4, the product probability P of P _X_ 1 , _. . ._ , P _Xn_ is the unique probability measure on B(R _[n]_ ) satisfying 

**==> picture [218 x 11] intentionally omitted <==**

On the other hand, by Remark 3.6.3, the _Xj_ s are independent if and only if 

**==> picture [294 x 11] intentionally omitted <==**

Consequently, eq. (3.16) holds for all Borel sets _Bj_ if and only if P( _X_ 1, _..._ , _Xn_ ) is the product probability P _X_ 1 ⊗⋅⋅⋅⊗ P _Xn_ . This completes the proof. ∎ 

**Corollary 3.6.6.** _If X_ 1, _. . ._ , _Xn are independent, the joint distribution_ P( _X_ 1, _..._ , _Xn_ ) _is uniquely determined by its marginal distributions_ P _X_ 1 , _. . ._ , P _Xn ._ 

**Proof:** Proposition 3.6.5 asserts P( _X_ 1, _..._ , _Xn_ ) = P _X_ 1 ⊗⋅⋅⋅⊗ P _Xn_ . Hence, the joint distribution is uniquely described by the marginal ones. ∎ 

The next proposition clarifies the relation between the properties “independence of events” and “independence of random variables.” At a first glance the assertion looks trivial or self-evident, but it is not at all. The reason is that the definition of independence for more than two events, as given in Definition 2.2.12, is more complicated than in the case of two events. 

**Proposition 3.6.7.** _The random variables X_ 1, _. . ._ , _Xn are independent if and only if for all Borel sets B_ 1, _. . ._ , _Bn in_ R _the events_ 

**==> picture [84 x 12] intentionally omitted <==**

_are stochastically independent in_ (K, A, P) _._ 

**133** 

3.6 Independence of Random Variables 

**Proof**[9] **:** When are _X_ 1[–1][(] _[B]_[1][),] _[. . .]_[,] _[ X] n_[–1][(] _[B][n]_[)][independent?][According][to][Definition][2.2.12] this holds if for all subsets _I_ ⊆ {1, _. . ._ , _n_ } 

**==> picture [239 x 24] intentionally omitted <==**

On the other hand, by Definition 3.6.2, the _X_ 1, _. . ._ , _Xn_ are independent if 

**==> picture [272 x 63] intentionally omitted <==**

Of course, eq. (3.17) implies eq. (3.18); use eq. (3.17) with _I_ = {1, _. . ._ , _n_ }. But it is far from clear why, conversely, eq. (3.18) should imply eq. (3.17). As we saw in Example 2.2.10, for fixed sets _Bj_ this is even false. The key observation is that eq. (3.17) has to be valid for **all** Borel sets _Bj_ . This allows us to choose the Borel sets in an appropriate way. 

**==> picture [348 x 91] intentionally omitted <==**

This proves eq. (3.17) for any subset _I_ of {1, _. . ._ , _n_ }. Hence, _X_ 1[–1][(] _[B]_[1][),] _[. . .]_[,] _[ X] n_[–1][(] _[B][n]_[)][are] independent as asserted. ∎ 

**Remark 3.6.8.** To verify the independence of _X_ 1, _. . ._ , _Xn_ , it is not necessary to check eq. (3.14) for all Borel sets _Bj_ . It suffices if this is valid for real intervals [ _aj_ , _bj_ ]. In other words, _X_ 1, _. . ._ , _Xn_ are independent if and only if, for all _aj_ < _bj_ , 

**==> picture [283 x 27] intentionally omitted <==**

Furthermore, it also suffices to choose the Borel sets as intervals (–∞, _tj_ ] for _tj_ ∈ R, i.e., _X_ 1, _. . ._ , _Xn_ are independent if and only if, for all _tj_ ∈ R, 

**==> picture [206 x 10] intentionally omitted <==**

> **9** The proposition and its proof are not necessarily needed for further reading. But they may be helpful for a better understanding of the independence of events and of random variables. 

**134** 3 Random Variables and Their Distribution 

## **3.6.1 Independence of Discrete Random Variables** 

As in Section 3.5.1, we restrict ourselves to the case of two random variables. The extension to more than two variables is straightforward and will be shortly considered at the end of this section. We use the same notation as in Section 3.5.1. That is, the two random variables are denoted by _X_ and _Y_ , and they map K into _D_ = { _x_ 1, _x_ 2, _. . ._ } and _E_ = { _y_ 1, _y_ 2, _. . ._ }, respectively. The joint distribution ( _X_ , _Y_ ) as well as the marginal distributions, that is, the distributions of _X_ and _Y_ , are described as in eqs. (3.11) and (3.12) by 

**==> picture [246 x 12] intentionally omitted <==**

With these notations the following result is valid. 

**Proposition 3.6.9.** _For the independence of two random variables X and Y, it is necessary and sufficient that_ 

**==> picture [102 x 11] intentionally omitted <==**

**Proof:** The assertion is an immediate consequence of Propositions 1.9.9 and 3.6.5. But, because of the importance of the result, we give an alternative proof avoiding the direct use of product probabilities; only the techniques are similar. 

Let us first show that the condition is necessary. Therefore, choose indices _i_ and _j_ , and put _B_ 1 := { _xi_ } and _B_ 2 := { _yj_ }. Then { _X_ ∈ _B_ 1} occurs if and only if _X_ = _xi_ , and, in the same way, the occurrence of { _Y_ ∈ _B_ 2} is equivalent to _Y_ = _yj_ . Since _X_ and _Y_ are assumed to be independent, as claimed, 

**==> picture [255 x 28] intentionally omitted <==**

To prove the converse implication, assume we have _pij_ = _qi_ ⋅ _rj_ for all pairs ( _i_ , _j_ ) of integers. Let _B_ 1 and _B_ 2 be two arbitrary subsets of R. Then it follows 

**==> picture [214 x 103] intentionally omitted <==**

**135** 

3.6 Independence of Random Variables 

Since _B_ 1 and _B_ 2 were arbitrary, the random variables _X_ and _Y_ are independent. This completes the proof. ∎ 

**Remark 3.6.10.** The previous proposition implies again that for (discrete) independent random variables the joint distribution is determined by the marginal ones. Indeed, in order to know the _pij_ s, it suffices to know the _qi_ s and _rj_ s. 

Let us represent the assertion of Proposition 3.6.9 graphically. It asserts that the random variables _X_ and _Y_ are independent if and only if the table describing their joint distribution may be represented as follows: 

|_Y_\_X_|_x_1<br>_x_2<br>_x_3<br>⋅<br>⋅||
|---|---|---|
|_y_1<br>_y_2<br>_y_3<br>⋅<br>⋅|_q_1_r_1<br>_q_2_r_1<br>_q_3_r_1<br>⋅<br>⋅<br>_q_1_r_2<br>_q_2_r_2<br>_q_3_r_2<br>⋅<br>⋅<br>_q_1_r_3<br>_q_2_r_3<br>_q_3_r_3<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅<br>⋅|_r_1<br>_r_2<br>_r_3<br>⋅<br>⋅|
||_q_1<br>_q_2<br>_q_3<br>⋅<br>⋅|1|



**Example 3.6.11.** Proposition 3.6.9 lets us conclude that _X_ and _Y_ in Example 3.5.8 (without replacing) are dependent while _X_[′] and _Y_[′] (with replacement) are independent. Furthermore, by the same argument, the random variables _X_ and _Y_ in Example 3.5.9 (minimum and maximum value when rolling a die twice) are dependent as well. 

**Example 3.6.12.** Let _X_ and _Y_ be two independent Pois _+_ -distributed random variables. Then the joint distribution of the vector ( _X_ , _Y_ ) is determined by 

**==> picture [183 x 23] intentionally omitted <==**

For example, applying this for P( _X_ , _Y_ )( _B_ ) with _B_ = {( _k_ , _l_ ) : _k_ = _l_ } leads to 

**==> picture [189 x 28] intentionally omitted <==**

**Example 3.6.13.** Suppose _X_ and _Y_ are two independent geometric distributed random variables, with parameters _p_ and _q_ , respectively. Evaluate P( _X_ ≤ _Y_ ) . 

**136** 3 Random Variables and Their Distribution 

_Solution:_ By the independence of _X_ and _Y_ , 

**==> picture [302 x 119] intentionally omitted <==**

_Example of application:_ Player _A_ rolls a die and, simultaneously, player _B_ tosses two fair coins labeled with “0” and “1.” Find the probability that player _A_ observes the number “6” for the first time strictly before player _B_ gets “1” two times. 

_Answer:_ Let { _Y_ = _k_ } be the event that player _A_ observes his first “6” in trial _k_ . Similarly, { _X_ = _k_ } occurs if player _B_ has his first two “ones” in trial _k_ . Then we ask for the probability P{ _Y_ < _X_ }. Note that _X_ is geometrically distributed with parameter _p_ = 1/4, while the success probability for _Y_ is _q_ = 1/6. Hence, by the above calculations, 

**==> picture [204 x 23] intentionally omitted <==**

The next objective is to investigate in which cases two quite special random variables are independent. To this end we need the following notation. 

**Definition 3.6.14.** Let K be a set and _A_ ⊆ K. Then the **indicator function** 1 _A_ : 

K → R of _A_ is defined by 

**==> picture [208 x 29] intentionally omitted <==**

Let us state some basic properties of indicator functions. 

**Proposition 3.6.15.** _Let_ (K, A, P) _be a probability space._ 

- (1) _The indicator function of a set A_ ⊆ K _is a random variable if and only if A_ ∈A _._ 

- (2) _If A_ ∈A _, then_ 1 _A is B_ 1, _p-distributed (binomial) where p_ = P( _A_ ) _._ 

- (3) _If A_ , _B_ ∈A _, then the random variables_ 1 _A and_ 1 _B are independent if and only if the events A and B are so._ 

**137** 

3.6 Independence of Random Variables 

**Proof:** Given _t_ ∈ R, the event { _9_ ∈ K : 1 _A_ ( _9_ ) ≤ _t_ } is either empty, _A[c]_ or K in dependence of _t_ < 0, 0 ≤ _t_ < 1 or _t_ ≥ 1. Consequently, the set { _9_ ∈ K : 1 _A_ ( _9_ ) ≤ _t_ } is in A for all _t_ ∈ R if and only if _A[c]_ ∈A. But this happens if and only if _A_ ∈A, which proves the first assertion. 

To prove the second part we first observe that 1 _A_ attains only the values “0” and “1.” Since 

**==> picture [181 x 10] intentionally omitted <==**

it is _B_ 1, _p_ -distributed with _p_ = P( _A_ ) as claimed. 

Let us turn to the last assertion. Given _A_ , _B_ ∈A their joint distribution in table form is 

**==> picture [144 x 57] intentionally omitted <==**

Consequently, by Proposition 3.6.9 the random variables 1 _A_ and 1 _B_ are independent if and only if the following equations are valid: 

**==> picture [216 x 26] intentionally omitted <==**

Because of Proposition 2.2.7 these four equations are satisfied if and only if the events _A_ and _B_ are independent. This proves the third assertion. ∎ 

Finally, let us shortly discuss the independence of more than two discrete random variables. Hereby we use the same notation as in Proposition 3.5.10, that is, the random variables _X_ 1, _. . ._ , _Xn_ satisfy _Xj_ : K → _Dj_ , where _Dj_ is either finite or countably infinite. Then the following generalization of Proposition 3.6.9 is valid. Its proof is almost identical to that for two variables. Therefore, we omit it. 

**Proposition 3.6.16.** _The random variables X_ 1, _. . ._ , _Xn are independent if and only if for all xj_ ∈ _Dj_ 

**==> picture [213 x 10] intentionally omitted <==**

**Example 3.6.17.** Let us consider the problem of tossing a biased coin _n_ times. The sample space is K = {0, 1} _[n]_ , and the describing probability measure P is as in eq. (3.5). The random variables _Xj_ are defined as results of toss _j_ . Then _Xj_ : K → _Dj_ , where 

**138** 3 Random Variables and Their Distribution 

_Dj_ = {0, 1}. If we choose arbitrary _xj_ ∈ _Dj_ , then either _xj_ = 0 or _xj_ = 1. Let _k_ be the number of those _xj_ , which equals 1, that is, _k_ = _x_ 1 + ⋅⋅⋅ + _xn_ . Formula (3.5) implies 

**==> picture [226 x 12] intentionally omitted <==**

On the other hand, as shown in Example 3.2.16, the probability distribution of each _Xj_ satisfies 

**==> picture [157 x 12] intentionally omitted <==**

Since exactly _k_ of the _xj_ s are “1” and _n_ – _k_ are “0,” this implies 

**==> picture [166 x 12] intentionally omitted <==**

Summing up, for all _xj_ ∈ _Dj_ , 

**==> picture [270 x 12] intentionally omitted <==**

that is, _X_ 1, _. . ._ , _Xn_ are independent. 

## **3.6.2 Independence of Continuous Random Variables** 

We will consider the question in which cases _continuous_ random variables are independent. Thus, let _X_ 1, _. . ._ , _Xn_ be continuous random variables with distribution densities _p_ 1, _. . ._ , _pn_ , that is, for 1 ≤ _j_ ≤ _n_ and real numbers _a_ < _b_ 

**==> picture [160 x 35] intentionally omitted <==**

With this notation the independence of the _Xj_ s may be characterized as follows. 

**Proposition 3.6.18.** _For random variables X_ 1, _. . ._ , _Xn with densities p_ 1, _. . ._ , _pn we define a function p_ : R _[n]_ → R _by_ 

**==> picture [286 x 11] intentionally omitted <==**

_Then the Xjs are independent if and only if p defined by eq._ (3.21) _is a distribution density of the random vector X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) _._ 

**Proof:** As in the discrete case, the result follows directly from Propositions 1.9.12 and 3.6.5. Without using product probabilities, we may argue as follows. 

**139** 

3.6 Independence of Random Variables 

First we observe that _p_ defined by eq. (3.21) is a distribution density of _X_[⃗] if and only if for all _aj_ < _bj_ 

**==> picture [290 x 50] intentionally omitted <==**

The right-hand side of eq. (3.22) coincides with 

**==> picture [219 x 54] intentionally omitted <==**

From this we derive that eq. (3.22) is valid for all _aj_ < _bj_ if and only if 

**==> picture [293 x 10] intentionally omitted <==**

By Remark 3.6.8 this is equivalent to the independence of the _Xj_ s. This completes the proof. ∎ 

∎ 

**Example 3.6.19.** Throw a dart to a target, which is a circle of radius 1. The center of the circle is the point (0, 0) and ( _x_ 1, _x_ 2) ∈ _K_ denotes the point where the dart hits the target. We assume that the point hit is uniformly distributed on _K_ . The question is whether or not the coordinates _x_ 1 and _x_ 2 of the point hit are dependent or independent of each other. 

_Answer:_ Let P be the uniform distribution on _K_ , and define two random variables _X_ 1 and _X_ 2 by _X_ 1( _x_ 1, _x_ 2) = _x_ 1 and _X_ 2( _x_ 1, _x_ 2) = _x_ 2. In this notation, the above question is whether the random variables _X_ 1 and _X_ 2 are independent. The density _p_ 1 of _X_ 1 was found in eq. (3.7). By symmetry, _p_ 2, the density of _X_ 2, coincides with _p_ 1, that is, we have 

**==> picture [268 x 30] intentionally omitted <==**

But _p_ 1( _x_ 1) ⋅ _p_ 2( _x_ 2) cannot be a distribution density of P( _X_ 1, _X_ 2). Indeed, the vector _X_[⃗] = ( _X_ 1, _X_ 2) is uniformly distributed on _K_ , thus its (correct) density is _p_ with 

**==> picture [120 x 29] intentionally omitted <==**

Thus, we conclude that _X_ 1 and _X_ 2 are dependent, hence also the coordinates _x_ 1 and _x_ 2 of the point hit. 

**140** 3 Random Variables and Their Distribution 

**Example 3.6.20.** We suppose now that the dart does not hit a circle but some rectangle set _R_ := [ _!_ 1, _"_ 1] × [ _!_ 2, _"_ 2]. Again we assume that the point ( _x_ 1, _x_ 2) ∈ _R_ is uniformly distributed on _R_ . The posed question is the same as in Example 3.6.19, namely whether _x_ 1 and _x_ 2 are independent of each other. 

_Answer:_ Define _X_ 1 and _X_ 2 as in the previous example. By assumption, the vector ⃗ _X_ = ( _X_ 1, _X_ 2) is uniformly distributed on _R_ , hence its distribution density _p_ is given by 

**==> picture [143 x 30] intentionally omitted <==**

For the density _p_ 1 of _X_ 1 we get 

**==> picture [174 x 33] intentionally omitted <==**

provided that _!_ 1 ≤ _x_ 1 ≤ _"_ 1. Otherwise, we have _p_ 1( _x_ 1) = 0. This tells us that _X_ 1 is uniformly distributed on [ _!_ 1, _"_ 1]. In the same way, we obtain for _x_ 2 ∈ [ _!_ 2, _"_ 2] that 

**==> picture [63 x 23] intentionally omitted <==**

and _p_ 2( _x_ 2) = 0 otherwise. Hence, _X_ 2 is also uniformly distributed, but this time on [ _!_ 2, _"_ 2]. From the equations for _p_ 1 and _p_ 2 it follows that for the joint density _p_ holds 

**==> picture [158 x 11] intentionally omitted <==**

Consequently, by Proposition 3.6.18 the random variables _X_ 1 and _X_ 2 are independent, and so are the coordinates _x_ 1 and _x_ 2 of the point hit. 

**Example 3.6.21.** Let us look at Example 3.6.20 from the reversed side. Now we assume that the coordinates are uniformly distributed, not the vector. Thus let _U_ 1, _. . ._ , _Un_ be independent random variables with _Uj_ uniformly distributed on the interval [ _!j_ , _"j_ ], 1 ≤ _j_ ≤ _n_ . Then the random vector _U_[⃗] = ( _U_ 1, _. . ._ , _Un_ ) is (multivariate) uniformly distributed on the box _K_ = [ _!_ 1, _"_ 1] × ⋅⋅⋅× [ _!n_ , _"n_ ]. This is an immediate consequence of Example 1.9.13 combined with Proposition 3.6.5. A direct proof of this fact, without using product measures, is as follows. 

The density of _Uj_ is _pj_ = _"j_ –1 _!j_[1][[] _[!] j_[,] _["] j_[]][, hence by Proposition 3.6.18 the joint density] _p_ of _U_[⃗] is given by 

**==> picture [298 x 30] intentionally omitted <==**

**141** 

3.7[⋆] Order Statistics 

and _p_ ( _x_ ) = 0 if _x_ ∉ _K_ . Therefore, 

**==> picture [202 x 30] intentionally omitted <==**

and _U_[⃗] is uniformly distributed on _K_ as asserted. 

**Example 3.6.22.** Let _X_ 1, _. . ._ , _Xn_ be independent standard normally distributed. Which joint density does the vector _X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) possess? 

_Answer:_ The densities _pj_ of each of the _Xj_ s are 

**==> picture [112 x 23] intentionally omitted <==**

Consequently, by the independence of the _Xj_ s the joint density _p_ equals 

**==> picture [186 x 48] intentionally omitted <==**

This tells us that P _X_ ⃗ = N (0, 1)[⊗] _[n]_ (cf. Definition 1.9.16) or, equivalently, _X_[⃗] is _n_ - dimensional standard normally distributed. 

**Example 3.6.23.** If _X_ 1, _. . ._ , _Xn_ are independent _E+_ -distributed, then 

**==> picture [84 x 29] intentionally omitted <==**

hence, the random vector _X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) has the joint density 

**==> picture [189 x 13] intentionally omitted <==**

and _p_ ( _t_ ) = 0 if one of the _tj_ s is negative. 

## **3.7** ⋆ **Order Statistics** 

This section is devoted to a quite practical problem. Suppose we execute a random experiment _n_ times so that different trials are independent of each other. The results of these trials are _x_ 1, _. . ._ , _xn_ . For example, one may think of _n_ different measurements of the same item, and _x_ 1, _. . ._ , _xn_ are the observed values. After getting _x_ 1, _. . ._ , _xn_ we reorder them by their size. These “new” numbers are denoted by _x_ 1[∗][≤⋅⋅⋅≤] _[x] n_[∗][. In] other words, the numbers are the same as before but in nondecreasing order. We now ask for the distribution of the ordered _x_[∗] _k_[s.] 

**142** 

3 Random Variables and Their Distribution 

The precise mathematical formulation of this problem is as follows: let _X_ 1, _. . ._ , _Xn_ be _n_ independent identically distributed random variables defined on a sample space K. For each fixed _9_ ∈ K, we choose a permutation _09_ ∈ _Sn_ (we use the notation of Section A.3.1), such that 

**==> picture [231 x 11] intentionally omitted <==**

Of course, it may happen that there exists more than one permutation for which the inequalities (3.23) hold, namely if _Xi_ ( _9_ ) = _Xj_ ( _9_ ) for some _i_ /= _j_ . In this case, we choose any of these permutations. Finally, for each _9_ ∈ K we set 

**==> picture [174 x 12] intentionally omitted <==**

In this way[10] we obtain random variables _Xk_[∗][satisfying] _[ X]_ 1[∗][≤⋅⋅⋅≤] _[X] n_[∗][. For example, it] holds 

**==> picture [207 x 11] intentionally omitted <==**

**Remark 3.7.1.** It is worthwhile to mention that the _Xk_[∗][s are no longer independent nor] identical distributed. 

**Remark 3.7.2.** For a better understanding of the procedure, let us look at the case _n_ = 3. There exist 6 = 3! possible ways the _Xj_ ( _9_ )s may be ordered. For example, if _X_ 2( _9_ ) < _X_ 3( _9_ ) < _X_ 1( _9_ ), then set _09_ (1) = 2, _09_ (2) = 3, and _09_ (3) = 1 or, equivalently, _9_ ∈ _A0_ where _0_ (1) = 2, _0_ (2) = 3, and _0_ (3) = 1. Hence, in that example we have _X_ 1[∗][(] _[9]_[)][=] _[X]_[2][(] _[9]_[),] _[ X]_ 2[∗][(] _[9]_[)][=] _[X]_[3][(] _[9]_[), and] _[ X]_ 3[∗][(] _[9]_[)][=] _[X]_[1][(] _[9]_[). At the end, we get 6 subsets] _[ A][0]_[of] K where _09_ = _0_ for a given _0_ ∈ _S_ 3, that is, on each of these six sets, the same type of reordering is applied. 

**Definition 3.7.3.** The ordered random variables _X_ 1[∗][,] _[. . .]_[,] _[ X] n_[∗][are][called] **[order] statistics** of _X_ 1, _. . ._ , _Xn_ . 

**Remark 3.7.4.** Order statistics play an important role in Mathematical Statistics. For example, suppose at time _t_ = 0 we switch on _n_ light bulbs of the same type. Let us record the times 0 < _t_ 1[∗][<] _[t]_ 2[∗][<] _[. . .]_[<] _[t] n_[∗][, where some of the] _[ n]_[ bulbs burns out. Then] these times are nothing else than the order statistics of the life times _t_ 1, _. . ._ , _tn_ of the first, second, and so on light bulb. 

**10** Another way to describe the procedure of reordering is as follows. For each permutation _0_ let _A0_ ⊆ K be the set of those _9_ ∈ K for which _X0_ (1)( _9_ ) ≤⋅⋅⋅≤ _X0_ ( _n_ )( _9_ ), that is, where _0_ = _09_ . Then it follows _Xj_[∗][(] _[9]_[) =] _[ X][0]_[(] _[j]_[)][(] _[9]_[) whenever] _[ 9]_[ ∈] _[A][0]_[. Note that there are at most] _[ n]_[! different sets] _[ A][0]_[.] 

**143** 

3.7[⋆] Order Statistics 

Before we state and prove the main result of this section, let us recall that the _Xj_ s are assumed to be identically distributed. Consequently, all of them possess the same distribution function _F_ . That is, for all _j_ ≤ _n_ , we have 

**==> picture [100 x 12] intentionally omitted <==**

**Proposition 3.7.5.** _Let X_ 1, _. . ._ , _Xn be independent identically distributed random variables with distribution function F. Then for each k_ ≤ _n we have_ 

**==> picture [262 x 28] intentionally omitted <==**

**Proof:** Fix _t_ ∈ R. When does the event { _Xk_[∗][≤] _[t]_[}][occur?][To][answer][this,][for] _[i]_[≤] _[n]_ introduce disjoint sets _Ai_ as follows: the event _Ai_ occurs if and only if exactly _i_ of the _Xj_ s attain a value in (–∞, _t_ ]. More precisely, 

**==> picture [148 x 11] intentionally omitted <==**

Next, observe that the event { _Xk_[∗][≤] _[t]_[} occurs if and only if at least] _[ k]_[ of the] _[ X][j]_[s attain a] value in (–∞, _t_ ]. For example, it holds _X_ 1[∗][≤] _[t]_[if at least one of the] _[ X][j]_[s is less than or] equal to _t_ while we have _Xn_[∗][≤] _[t]_[ if] _[ X][j]_[≤] _[t]_[ for all] _[ j]_[≤] _[n]_[. Thus, by the definition of the] _[ A][i]_[s] the event { _Xk_[∗][≤] _[t]_[} coincides with][ �] _i[n]_ = _k[A][i]_[ . Consequently, since the] _[ A][i]_[s are disjoint, it] follows that 

**==> picture [218 x 28] intentionally omitted <==**

Let _Yj_ = 1(–∞, _t_ ]( _Xj_ ). Then _Yj_ = 1 if and only if _Xj_ ≤ _t_ while _Yj_ = 0 otherwise. Hence, the _Yj_ s are binomial distributed with parameters 1 and _p_ , where 

**==> picture [127 x 12] intentionally omitted <==**

Since the _Xj_ s are independent, so are the _Yj_ s and their sum[11] _Y_ 1 + ⋅⋅⋅ + _Yn_ is binomial distributed with parameters _n_ and _p_ = _F_ ( _t_ ). Note that the event _Ai_ occurs if and only if _Y_ 1 + ⋅⋅⋅ + _Yn_ = _i_ , which implies 

**==> picture [321 x 24] intentionally omitted <==**

Plugging eq. (3.26) into eq. (3.25) proves eq. (3.24). ∎ 

**11** Here we already use a result, which will be proved later on in Proposition 4.6.1. 

**144** 3 Random Variables and Their Distribution 

**Example 3.7.6.** Let us choose independently and according to the uniform distribution _n_ numbers _x_ 1, _. . ._ , _xn_ out of {1, _. . ._ , _N_ }. Here, the same number may be chosen more than one time. Given integers _m_ ≤ _N_ and _k_ ≤ _n_ , find the probability that the _k_ th largest number _xk_[∗][equals] _[ m]_[.] 

_Answer:_ The distribution function _F_ of the uniform distribution on {1, _. . ._ , _N_ } satisfies 

**==> picture [114 x 19] intentionally omitted <==**

Thus Proposition 3.7.5 implies 

**==> picture [161 x 29] intentionally omitted <==**

Because of { _xk_[∗][=] _[ m]_[} = {] _[x] k_[∗][≤] _[m]_[}][\][{] _[x] k_[∗][≤] _[m]_[ – 1} we obtain] 

**==> picture [246 x 48] intentionally omitted <==**

For example, roll a die four times and order the results in nondecreasing order as _x_ 1[∗][≤⋅⋅⋅≤] _[x]_ 4[∗][. What is the probability that] _[ x]_ 3[∗][equals 5 ?] _Answer:_ Let us apply the previous formula with _N_ = 6, _k_ = 3, and _n_ = 4. For _m_ = 1, _. . ._ , 6 this implies 

**==> picture [290 x 30] intentionally omitted <==**

The probabilities are 

|_m_|P{_x_∗<br>3 =_m_}|
|---|---|
|1|0.0162037|
|2|0.0949074|
|3|0.201389|
|4|0.280093|
|5|0.275463|
|6|0.131944|



thus, _x_ 3[∗][= 4 is most likely.] 

3.7[⋆] Order Statistics **145** 

Let us now turn to the case of _continuous_ random variables. That is, we assume that the random variables _Xj_ possess a distribution density _p_ satisfying 

**==> picture [126 x 34] intentionally omitted <==**

Again we remark that the preceding formula holds for all _j_ ≤ _n_ . Indeed, the _Xj_ s are identically distributed, hence they all have the same density. A natural question arises: what distribution density does _Xk_[∗][possess?] 

**Proposition 3.7.7.** _Suppose p is the common density of the Xjs. Let X_ 1[∗][≤⋅⋅⋅≤] _[X] n_[∗] _[be] the order statistics of the Xj. Then the distribution density pk of Xk_[∗] _[is given by]_ 

**==> picture [184 x 22] intentionally omitted <==**

**Proof:** It holds that 

**==> picture [318 x 62] intentionally omitted <==**

In fact, the index _i_ in the second sum of eq. (3.27) runs only from _k_ to _n_ – 1. Hence, shifting it by 1, this sum becomes 

**==> picture [178 x 29] intentionally omitted <==**

Because of 

**==> picture [166 x 23] intentionally omitted <==**

both sums in eq. (3.27) cancel out for _i_ = _k_ + 1, _. . ._ , _n_ , and it remains the term for _i_ = _k_ . Thus, we obtain 

**==> picture [180 x 49] intentionally omitted <==**

as asserted. 

**==> picture [7 x 6] intentionally omitted <==**

**146** 3 Random Variables and Their Distribution 

**Example 3.7.8.** Let us choose independently and according to the uniform distribution on [0, 1] numbers _x_ 1, _. . ._ , _xn_ . After reordering them, we get 0 ≤ _x_ 1[∗][≤⋅⋅⋅≤] _[x] n_[∗][≤][1.] Which distribution does _xk_[∗][possess?] 

_Answer:_ The density _p_ of the uniform distribution on [0, 1] is 1[0,1]. Furthermore, its distribution function _F_ is given by _F_ ( _t_ ) = _t_ for 0 ≤ _t_ ≤ 1. Thus, by Proposition 3.7.7, the density _pk_ coincides with 

**==> picture [194 x 22] intentionally omitted <==**

As already mentioned in Example 1.6.31, this is nothing else than the density of a beta distribution with parameters _k_ and _n_ – _k_ + 1. Hence, for all _k_ = 1, _. . . n_ and all 0 ≤ _a_ < _b_ ≤ 1, it follows that 

**==> picture [274 x 35] intentionally omitted <==**

**Example 3.7.9.** Let us investigate here the example that was already mentioned in Remark 3.7.4. At time _t_ = 0 we switch on _n_ electric bulbs of the same type. The times 0 < _t_ 1[∗][≤⋅⋅⋅≤] _[t] n_[∗][are those where we observe that some of the bulbs burns out. If] we assume that the lifetime of each bulb is exponentially distributed, what can we say about the distribution of the _t_[∗] _k_[s?] 

_Answer:_ Let _X_ 1, _. . ._ , _Xn_ be the lifetimes of the _n_ light bulbs. By assumption, they are independent and all exponentially distributed with some parameter _+_ > 0. Then the distribution of _tk_[∗][is that of] _[ X] k_[∗][. Furthermore, we have] _[ p]_[(] _[t]_[) =] _[ +]_[ e][–] _[+][t]_[ and] _[ F]_[(] _[t]_[) = 1 – e][–] _[+][t]_ for _t_ ≥ 0. By Proposition 3.7.7, the distribution density _pk_ of _Xk_[∗][equals] 

**==> picture [220 x 22] intentionally omitted <==**

For example, for _t_ 1[∗][, the time when we observe the first burnout of any of the bulbs,] this implies 

**==> picture [100 x 12] intentionally omitted <==**

that is, _t_ 1[∗][is] _[ E][+][n]_[-distributed.] 

## **3.8 Problems** 

**Problem 3.1.** The joint distribution of a random vector _X_[⃗] = ( _X_ 1, _X_ 2) is described by 

**==> picture [66 x 48] intentionally omitted <==**

3.8 Problems **147** 

Define another vector _Y_[⃗] = ( _Y_ 1, _Y_ 2) by _Y_ 1 := min{ _X_ 1, _X_ 2} and _Y_ 2 := max{ _X_ 1, _X_ 2}. Find the probability distribution of _Y_[⃗] = ( _Y_ 1, _Y_ 2). Are _Y_ 1 and _Y_ 2 independent? 

**Problem 3.2.** Let _X_[⃗] = ( _X_ 1, _X_ 2) be uniformly distributed on the square in R[2] with corner points (0, 1), (1, 0), (0, –1), and (–1, 0). Find the marginal distributions of _X_[⃗] . 

**Problem 3.3.** In a lottery, six numbers are chosen out of {1, _. . ._ , 49}. As usual in lotteries, chosen numbers are not replaced. Let _X_ 1, _. . ._ , _X_ 6 be the chosen numbers as they appeared. That is, _X_ 1 is the number chosen first while _X_ 6 is the number, which appeared last. 

1. Determine the joint distribution of the vector _X_[⃗] = ( _X_ 1, _. . ._ , _X_ 6), as well its marginal distributions. 

2. Argue why _X_ 1, _. . ._ , _X_ 6 are **not** independent. 

3. Reordering the six chosen numbers leads to the order statistics _X_ 1[∗][<][⋅⋅⋅<] _[X]_ 6[∗][.] Find the joint distribution of the vector ( _X_ 1[∗][,] _[. . .]_[,] _[ X]_ 6[∗][),][as][well][as][its][marginal] distributions. 

**Problem 3.4.** A random variable _X_ is geometric distributed. Given natural numbers _k_ and _n_ , show that 

**==> picture [123 x 10] intentionally omitted <==**

Why is this property called “lack of memory property”? 

**Problem 3.5.** A random variable is exponentially distributed. Prove 

**==> picture [113 x 10] intentionally omitted <==**

for all _t_ , _s_ ≥ 0. 

**Problem 3.6.** Two random variables _X_ and _Y_ are independent and geometrically distributed with parameters _p_ and _q_ for some 0 < _p_ , _q_ < 1. Evaluate P{ _X_ ≤ _Y_ ≤ 2 _X_ }. 

**Problem 3.7.** Suppose two independent random variables _X_ and _Y_ satisfy 

**==> picture [167 x 21] intentionally omitted <==**

Find the probabilities P{ _X_ ≤ _Y_ } and P{ _X_ = _Y_ }. 

**148** 3 Random Variables and Their Distribution 

**Problem 3.8.** Choose two numbers _b_ and _c_ independently, _b_ according to the uniform distribution on [–1, 1] and _c_ according to the uniform distribution on [0, 1]. Find the probability that the equation 

**==> picture [58 x 10] intentionally omitted <==**

does **not** possess a real solution. 

**Problem 3.9.** Use Problem 1.31 to prove the following: If _X_ is a random variable, then the number of points _t_ ∈ R with P{ _X_ = _t_ } > 0 is at most countably infinite. 

**Problem 3.10.** Suppose a fair coin is labeled with “0” and “1.” Toss the coin _n_ times. Let _X_ be the maximum observed value and _Y_ the sum of the _n_ values. Determine the joint distribution of ( _X_ , _Y_ ). Argue that _X_ and _Y_ are **not** independent. 

**Problem 3.11.** Suppose a random vector ( _X_ , _Y_ ) has the joint density function _p_ defined by 

**==> picture [147 x 29] intentionally omitted <==**

1. Find the value of the constant _c_ so that _p_ becomes a density function. 

2. Determine the density functions of _X_ and _Y_ . 

3. Evaluate P{ _X_ + _Y_ ≤ 1/2}. 

4. Are _X_ and _Y_ independent? 

**Problem 3.12.** Gambler _A_ has a biased coin with “head” having probability _p_ for some 0 < _p_ < 1, and gambler _B_ ’s coin is biased with “head” having probability _q_ for some 0 < _q_ < 1. _A_ and _B_ toss their coins simultaneously. Whoever lands on “head” first wins. If both gamblers observe “head” at the same time, then the game ends in a draw. Evaluate the probability that _A_ wins and the probability that the game ends in a draw. 

**Problem 3.13.** Randomly choose two integers _x_ 1 and _x_ 2 from 1 to 10. Let _X_ be the **minimum** of _x_ 1 and _x_ 2. Determine the distribution and the probability mass functions of _X_ in the two following cases: 

- The number chosen first is replaced. 

- The first number is not replaced. 

Evaluate in both cases P{2 ≤ _X_ ≤ 3} and P{ _X_ ≥ 8}. 

**Problem 3.14.** There are four balls labeled with “0” and three balls are labeled with “2” in an urn. Choose three balls without replacement. Let _X_ be the sum of the values on the three chosen balls. Find the distribution of _X_ . 

## **4 Operations on Random Variables** 

## **4.1 Mappings of Random Variables** 

This section is devoted to the following problem: let _X_ : K → R be a random variable and let _f_ : R → R be some function. Set _Y_ := _f_ ( _X_ ), that is, for all _9_ ∈ K we have _Y_ ( _9_ ) = _f_ ( _X_ ( _9_ )). Suppose the distribution of _X_ is known. Then the following question arises: 

## Which distribution does _Y_ = _f_ ( _X_ ) possess? 

For example, if _f_ ( _t_ ) = _t_[2] , and we know the distribution of _X_ , then we ask for the probability distribution of _X_[2] . Is it possible to compute this by easy methods? 

At the moment it is not clear at all whether _Y_ = _f_ ( _X_ ) is a random variable. Only if this is valid, the probability distribution P _Y_ is well-defined. For arbitrary functions _f_ this need not to be true, they have to satisfy the following additional property. 

**Definition 4.1.1.** A function _f_ : R → R is called **measurable** if for _B_ ∈B(R) the preimage _f_[–1] ( _B_ ) is a Borel set as well. 

**Remark 4.1.2.** This is a purely technical condition for _f_ , which will not play an important role later on. All functions of interest, for example, piecewise continuous, monotone, pointwise limits of continuous functions, and so on, are measurable. 

The measurability of _f_ is needed to prove the following result. 

**Proposition 4.1.3.** _Let X_ : K → R _be a random variable. If f_ : R → R _is measurable, then Y_ = _f_ ( _X_ ) _is a random variable as well._ 

**Proof:** Take a Borel set _B_ ∈B(R). Then 

**==> picture [122 x 13] intentionally omitted <==**

with _B_[′] := _f_[–1] ( _B_ ). We assumed _f_ to be measurable, which implies _B_[′] ∈B(R), and hence, since _X_ is a random variable, we conclude _Y_[–1] ( _B_ ) = _X_[–1] ( _B_[′] ) ∈A. The Borel set _B_ was arbitrary, thus, as asserted, _Y_ is a random variable. ∎ 

There does not exist a general method for the description of P _Y_ in terms of P _X_ . Only for some special functions, for example, for linear functions or for strictly monotone and differentiable, there exist general rules for the computation of P _Y_ . Nevertheless, quite often we are able to determine P _Y_ directly. Mostly the following two approaches turn out to be helpful. 

**150** 4 Operations on Random Variables 

If _X_ is **discrete** with values in _D_ := { _x_ 1, _x_ 2, _. . ._ }, then _Y_ = _f_ ( _X_ ) maps the sample space K into _f_ ( _D_ ) = { _f_ ( _x_ 1), _f_ ( _x_ 2), _. . ._ }. Problems arise if _f_ is not one-to-one. In this case one has to combine those _xj_ s that are mapped onto the same element in _f_ ( _D_ ). For example, if _X_ is uniformly distributed on _D_ = {–2, –1, 0, 1, 2} and _f_ ( _x_ ) = _x_[2] , then _Y_ = _X_[2] has values in _f_ ( _D_ ) = {0, 1, 4}. Combining –1 and 1 and –2 and 2 leads to 

**==> picture [255 x 44] intentionally omitted <==**

The case of one-to-one functions _f_ is easier to handle because then 

**==> picture [162 x 11] intentionally omitted <==**

and the distribution of _Y_ can be directly computed from that of _X_ . 

For **continuous** _X_ one tries to determine the distribution function _FY_ of _Y_ . Recall that this was defined as 

**==> picture [122 x 11] intentionally omitted <==**

If we are able to compute _FY_ , then we are almost done because then we get the distribution density _q_ of _Y_ as derivative of _FY_ . 

For instance, if _f_ is increasing, we get _FY_ easily by 

**==> picture [130 x 11] intentionally omitted <==**

with inverse function _f_[–1] (cf. Problem 4.15). 

The following examples demonstrate how we compute the distribution of _f_ ( _X_ ) in some special cases. 

**Example 4.1.4.** Assume the random variable _X_ is N (0, 1)-distributed. Which distribution does _Y_ := _X_[2] possess? 

_Answer:_ Of course, _FY_ ( _t_ ) = P{ _Y_ ≤ _t_ } = 0 when _t_ ≤ 0. Consequently, it suffices to determine _FY_ ( _t_ ) for _t_ > 0. Then 

**==> picture [226 x 77] intentionally omitted <==**

where 

**==> picture [134 x 34] intentionally omitted <==**

**151** 

4.1 Mappings of Random Variables 

Differentiating _FY_ with respect to _t_ , the chain rule and the fundamental theorem of Calculus lead to 

**==> picture [186 x 50] intentionally omitted <==**

Hereby, in the last step, we used A(1/2) =[√] _0_ . Consequently, _Y_ possesses the density function 

**==> picture [131 x 29] intentionally omitted <==**

But this is the density of a A2, 21[-distribution.][Therefore,][we][obtained][the][following] result, which we, because of its importance, state as a separate proposition. 

**Proposition 4.1.5.** _If X is_ N (0, 1) _-distributed, then X_[2] _is_ A2, 21 _[-distributed or, equivalently,] distributed according to 7_ 1[2] _[.]_ 

**Example 4.1.6.** Let _U_ be uniformly distributed on [0, 1]. Which distribution does _Y_ := 1/ _U_ possess? 

_Answer:_ Again we determine _FY_ . From P{ _X_ ∈ (0, 1]} = 1 we derive P( _Y_ ≥ 1) = 1, thus, _FY_ ( _t_ ) = 0 if _t_ < 1. Therefore, we only have to regard numbers _t_ ≥ 1. Here we have 

**==> picture [162 x 24] intentionally omitted <==**

Hence, the density function _q_ of _Y_ is given by 

**==> picture [100 x 30] intentionally omitted <==**

**Example 4.1.7 (Random walk on** Z **).** A particle is located at the point 0 of Z. In a first step it moves either to –1 or to +1. In the second step it jumps, independently of the first move, again to the left or to the right. Thus, after two steps it is located either at –2, 0, or 2. Hereby we assume that _p_ is the probability for jumps to the right, hence 1– _p_ for jumps to the left. This procedure is repeated arbitrarily often. Let _Sn_ be the position of the particle after _n_ jumps or, equivalently, after _n_ steps.[1] The (random) sequence ( _Sn_ ) _n_ ≥0 is called a (next-neighbor) **random walk** on Z, where by the construction P{ _S_ 0 = 0} = 1. 

> **1** _Sn_ can also be viewed as the loss or win after _n_ games, where _p_ is the probability to win one dollar in a single game, while 1 – _p_ is the probability to lose one dollar. 

**152** 4 Operations on Random Variables 

After _n_ steps the possible positions of the particle are in 

**==> picture [122 x 9] intentionally omitted <==**

In other words, _Sn_ is a random variable with values in _Dn_ . Which distribution does _Sn_ possess? To answer this question define 

**==> picture [66 x 21] intentionally omitted <==**

The random variable _Yn_ attains values in {0, 1, _. . ._ , _n_ } and, moreover, _Yn_ = _m_ if the position of the particle after _n_ steps is 2 _m_ – _n_ , that is, if it jumped _m_ times to the right and _n_ – _m_ times to the left. To see this, take _m_ = 0, hence _Sn_ = – _n_ , which can only be achieved if all jumps were to the left. If _m_ = 1, then _Sn_ = – _n_ + 2, that is, there were _n_ – 1 jumps to the left and 1 to the right. The same argument applies for all _m_ ≤ _n_ . 

This observation tells us that _Yn_ is _Bn_ , _p_ -distributed, that is, 

**==> picture [192 x 24] intentionally omitted <==**

Since _Yn_ = 2[1][(] _[S][n]_[ +] _[ n]_[), if] _[ k]_[ ∈] _[D][n]_[, then it follows that] 

**==> picture [294 x 24] intentionally omitted <==**

For even _n_ we have 0 ∈ _Dn_ , thus one may ask for the probability of _Sn_ = 0, that is, for the probability that the particle returns to its starting point after _n_ steps. Applying (4.1) with _k_ = 0 gives 

**==> picture [124 x 24] intentionally omitted <==**

hence, if _p_ = 1/2, then 

**==> picture [146 x 25] intentionally omitted <==**

An application of Stirling’s formula (1.51) implies 

**==> picture [228 x 29] intentionally omitted <==**

**==> picture [177 x 18] intentionally omitted <==**

**153** 

4.1 Mappings of Random Variables 

**Example 4.1.8.** Suppose _X_ is _B_[–] _n_ , _p_[-distributed, that is,] 

**==> picture [204 x 24] intentionally omitted <==**

Let _Y_ = _X_ – _n_ . Which probability distribution does _Y_ possess? 

_Answer:_ An easy transformation (cf. formula (1.34)) leads to 

**==> picture [307 x 24] intentionally omitted <==**

for all _k_ = 0, 1, _. . ._ 

_Additional question:_ Which random experiment does _Y_ describe? 

_Answer:_ We perform a series of random trials where each time we may obtain either failure or success. Hereby, the success probability is _p_ ∈ (0, 1). Then the event { _Y_ = _k_ } occurs if and only if we observe the _n_ th success in trial _k_ + _n_ . 

We conclude this section with the investigation of the following problem. Suppose _X_ 1, _. . ._ , _Xn_ are independent random variables. Given _n_ measurable functions _f_ 1, _. . ._ , _fn_ from R to R, we define “new” random variables _Y_ 1, _. . ._ , _Yn_ by 

**==> picture [94 x 10] intentionally omitted <==**

It is intuitively clear that then _Y_ 1, _. . ._ , _Yn_ are also independent; the values of _Yi_ only depend on those of _Xi_ , thus the independence should be preserved. For example, if _X_ 1 and _X_ 2 are independent, then this should also be valid for _X_ 1[2][and 2] _[X]_[2][.] The next result shows that this is indeed true. 

**Proposition 4.1.9.** _Let X_ 1, _. . ._ , _Xn be independent random variables and let_ ( _fi_ ) _[n] i_ =1 _[be] measurable functions from_ R _to_ R _. Then f_ 1( _X_ 1), _. . ._ , _fn_ ( _Xn_ ) _are independent as well._ 

**Proof:** Choose arbitrary Borel sets _B_ 1, _. . ._ , _Bn_ in R and set _Ai_ := _fi_[–1][(] _[B][i]_[),][1][≤] _[i]_[≤] _[n]_[.] With this notation, an _9_ ∈ K satisfies _fi_ ( _Xi_ ( _9_ )) ∈ _Bi_ if and only if _Xi_ ( _9_ ) ∈ _Ai_ . Hence, an application of the independence of _Xi_ (use 3.14 with the _Xi_ s and the _Ai_ s) leads to 

**==> picture [260 x 27] intentionally omitted <==**

The _Bi_ s were chosen arbitrarily, thus the random variables _f_ 1( _X_ 1), _. . ._ , _fn_ ( _Xn_ ) are independent as well. ∎ 

**Remark 4.1.10.** Without proof we still mention that the independence of random variables is preserved whenever they are put together into disjoint groups. For example, 

**154** 4 Operations on Random Variables 

if _X_ 1, _. . ._ , _Xn_ are independent, then so are _f_ ( _X_ 1, _. . ._ , _Xk_ ) and _g_ ( _Xk_ +1, _. . ._ , _Xn_ ) for suitable functions _f_ and _g_ . Assume we roll a die five times and let _X_ 1, _. . ._ , _X_ 5 be the results. Then these random variables are independent, but so are also the two random variables max{ _X_ 1, _X_ 2} and _X_ 3 + _X_ 4 + _X_ 5 or the three _X_ 1, max{ _X_ 2, _X_ 3} and min{ _X_ 4, _X_ 5}. 

## **4.2 Linear Transformations** 

Let _a_ and _b_ real numbers with _a_ /= 0. Given a random variable _X_ set _Y_ := _aX_ + _b_ , that is, _Y_ arises from _X_ by a linear transformation. We ask now for the probability distribution of _Y_ . 

**Proposition 4.2.1.** _Define Y_ = _aX_ + _b with a_ , _b_ ∈ R _and a_ /= 0 _. (a) In respective of a_ > 0 _or a_ < 0 _,_ 

**==> picture [212 x 24] intentionally omitted <==**

_t_ – _b If a_ < 0 _and FX is continuous at[t]_[–] _a[b][, then F][Y]_[(] _[t]_[) = 1 –] _[ F][X]_ � _a_ � _. (b) Let X be a continuous random variable with density p. Then Y is also continuous with density q given by_ 

**==> picture [224 x 24] intentionally omitted <==**

**Proof:** Let us first treat the case _a_ > 0. Then we get 

**==> picture [204 x 24] intentionally omitted <==**

as asserted. 

In the case _a_ < 0 we conclude as follows: 

**==> picture [230 x 21] intentionally omitted <==**

If _FX_ is continuous at _[t]_[–] _a[b]_[, then][ P] � _X_ = _[t]_[–] _a[b]_ � = 0, hence 

**==> picture [222 x 24] intentionally omitted <==**

completing the proof of part (a). Suppose now that _p_ is a density function of _X_ , that is, 

**==> picture [152 x 34] intentionally omitted <==**

**155** 

4.2 Linear Transformations 

If _a_ > 0, by part (a) and the change of variables _x_ = _[y]_[–] _a[b]_[, we get] 

**==> picture [268 x 38] intentionally omitted <==**

Thus, _q_ is a density of _Y_ . 

If _a_ < 0, the same change of variables[2] leads to 

**==> picture [260 x 78] intentionally omitted <==**

This being true for all _t_ ∈ R completes the proof. ∎ 

**Example 4.2.2.** Let _X_ be N (0, 1)-distributed. Given _a_ /= 0 and _,_ ∈ R, we ask for the distribution of _Y_ := _a X_ + _,_ . 

_Answer:_ The random variable _X_ is assumed to be continuous with density 

**==> picture [71 x 23] intentionally omitted <==**

We apply eq. (4.3) with _b_ = _,_ to deduce that the density _q_ of _Y_ equals 

**==> picture [170 x 24] intentionally omitted <==**

That is, the random variable _Y_ is N ( _,_ , | _a_ |[2] )-distributed. In particular, if _3_ > 0 and _,_ ∈ R, then _3 X_ + _,_ is distributed according to N ( _,_ , _3_[2] ). 

_Additional question:_ Suppose _Y_ is N ( _,_ , _3_[2] )-distributed. Which probability distribution does _X_ := _[Y] 3_[–] _[,]_ possess? 

_Answer:_ Formula (4.3) immediately implies that _X_ is standard normally distributed. 

Because of the importance of the previous observation, we formulate it as proposition. 

**Proposition 4.2.3.** _Suppose ,_ ∈ R _and 3_ > 0 _. Then the following are equivalent:_ 

_X is_ N (0, 1) _-distributed_ ⇐⇒ _3X_ + _, is distributed according to_ N ( _,_ , _3_[2] ) _._ 

> **2** Observe that now _a_ < 0, hence the order of integration changes and a minus sign appears. 

**156** 4 Operations on Random Variables 

**Corollary 4.2.4.** _Let_ I _be the Gaussian_ I _-function introduced in eq._ (1.62) _. For each interval_ [ _a_ , _b_ ] _,_ 

**==> picture [174 x 23] intentionally omitted <==**

**Proof:** This is a direct consequence of Proposition 4.2.3. Indeed, if _X_ is standard normally distributed, then 

**==> picture [246 x 50] intentionally omitted <==**

as asserted. 

∎ 

Let _X_ be an N ( _,_ , _3_[2] )-distributed random variable. The next result shows that _X_ with high probability (more than 99.7%) attains values in [ _,_ –3 _3_ , _,_ +3 _3_ ]. Therefore, in most cases, one may assume that _X_ maps into [ _,_ – 3 _3_ , _,_ + 3 _3_ ]. This observation is usually called 3 _3_ **-rule** . 

**Corollary 4.2.5 (** 3 _3_ **-rule).** _If X is distributed according to_ N ( _,_ , _3_[2] ) _, then_ 

**==> picture [226 x 10] intentionally omitted <==**

**Proof:** By virtue of Corollary 4.2.4, for each _c_ > 0 

**==> picture [128 x 11] intentionally omitted <==**

hence the desired estimates follow by 

**==> picture [216 x 10] intentionally omitted <==**

**==> picture [7 x 6] intentionally omitted <==**

**Example 4.2.6.** Let _U_ be uniformly distributed on [0, 1]. What is the probability distribution of _aU_ + _b_ if _a_ /= 0 and _b_ ∈ R? 

_Answer:_ The distribution density _p_ of _U_ is given by _p_ ( _t_ ) = 1 if 0 ≤ _t_ ≤ 1 and _p_ ( _t_ ) = 0 otherwise. Therefore, the density _q_ of _aU_ + _b_ equals 

**==> picture [97 x 30] intentionally omitted <==**

Assume first _a_ > 0. Then _q_ ( _t_ ) = 1/ _a_ if and only if _b_ ≤ _t_ ≤ _a_ + _b_ and _q_ ( _t_ ) = 0 otherwise. Consequently, _aU_ + _b_ is uniformly distributed on [ _b_ , _a_ + _b_ ]. 

**157** 

4.3 Coin Tossing versus Uniform Distribution 

If, in contrast, _a_ < 0, then _q_ ( _t_ ) = 1/| _a_ | if and only if _a_ + _b_ ≤ _t_ ≤ _b_ and _q_ ( _t_ ) = 0 otherwise. Hence, now _aU_ + _b_ is uniformly distributed on [ _a_ + _b_ , _b_ ]. 

It is easy to see that the reversed implications are also true. That is, we have 

**==> picture [285 x 29] intentionally omitted <==**

**Corollary 4.2.7.** _A random variable X is uniformly distributed on_ [0, 1] _if and only if_ 1– _X d is so. In particular, if U is uniformly distributed on_ [0, 1] _, then U_ = 1 – _U._ 

**Example 4.2.8.** Suppose a random variable _X_ is A _!_ , _"_ -distributed for some _!_ , _"_ > 0 and let _a_ > 0. Which distribution does _aX_ possess? 

_Answer:_ The distribution density _p_ of _X_ satisfies _p_ ( _t_ ) = 0 if _t_ ≤ 0 and, if _t_ > 0, then 

**==> picture [95 x 23] intentionally omitted <==**

An application of eq. (4.3) implies that the density _q_ of _aX_ is given by _q_ ( _t_ ) = 0 if _t_ ≤ 0 and, if _t_ > 0, then 

**==> picture [262 x 27] intentionally omitted <==**

Thus, _aX_ is A _a!_ , _"_ -distributed. 

In the case of the exponential distribution _E+_ = A1/ _+_ ,1 the previous result implies the following: if _a_ > 0, then a random variable _X_ is _E+_ -distributed if and only if _aX_ possesses an _E+_ / _a_ distribution. 

## **4.3 Coin Tossing versus Uniform Distribution** 

## **4.3.1 Binary Fractions** 

We start this section with the following statement: each real number _x_ ∈ [0, 1) may be represented as binary fraction _x_ = 0. _x_ 1 _x_ 2 ⋅⋅⋅ , where _xk_ ∈ {0, 1}. This is a shortened way to express that 

**==> picture [46 x 28] intentionally omitted <==**

The representation of _x_ as binary fraction is in general not unique. For example, 

**==> picture [197 x 20] intentionally omitted <==**

**158** 4 Operations on Random Variables 

Check this by computing the infinite sums in both cases. 

It is not difficult to prove that exactly those _x_ ∈ [0, 1) admit two different representations, which may be written as _x_ = _k_ /2 _[n]_ for some _n_ ∈ N and some _k_ = 1, 3, 5, _. . ._ , 2 _[n]_ – 1. 

To make the binary representation unique we declare the following: 

**Convention 4.1.** _If a number x_ ∈ [0, 1) _admits the representations_ 

**==> picture [250 x 9] intentionally omitted <==**

_then we always choose the former one. In other words, there do not exist numbers x_ ∈ [0, 1) _whose binary representation consists from a certain point only of_ 1 _s._ 

How do we get the binary fraction for a given _x_ ∈ [0, 1) ? 

1 1 The procedure is not difficult. First, one checks whether _x_ < 2[or] _[x]_[≥] 2[.][In][the] former case one takes _x_ 1 = 0 and in the latter _x_ 1 = 1. 

By this choice it follows that 0 ≤ _x_ – _[x]_ 2[1][<] 2[1][.][In][the][next][step][one][asks][whether] _x_ – _[x]_ 2[1][<] 4[1][or] _[ x]_[ –] _[x]_ 2[1][≥] 4[1][. Depending on this one chooses either] _[ x]_[2][=][0 or] _[ x]_[2][=][1. This] choice implies 0 ≤ _x_ – _[x]_ 2[1][–] _[x]_ 2[2][2][<] 4[1][, and if this difference belongs either to [0,] 8[1][) or to] [ 8[1][,] 4[1][), then] _[ x]_[3][=][0 or] _[ x]_[3][=][1, respectively. Proceeding further in that way leads to the] binary fraction representing _x_ . 

After that heuristic method we now present a mathematically more exact way. To this end, for each _n_ ≥ 1, we divide the interval [0, 1) into 2 _[n]_ intervals of length 2[–] _[n]_ . We start with _n_ = 1 and divide [0, 1) into the two intervals 

**==> picture [142 x 20] intentionally omitted <==**

In the second step we divide each of the two intervals _I_ 0 and _I_ 1 further into two parts of equal length. In this way we obtain the four intervals 

**==> picture [296 x 21] intentionally omitted <==**

Observe that the left corner point of _Ia_ 1 _a_ 2 equals _a_ 1/2 + _a_ 2/4, that is, 

**==> picture [190 x 35] intentionally omitted <==**

It is clear now how to proceed. Given _n_ ≥ 1 and numbers _a_ 1, _. . ._ , _an_ ∈ {0, 1}, set 

**==> picture [242 x 35] intentionally omitted <==**

4.3 Coin Tossing versus Uniform Distribution **159** 

In this way, we obtain 2 _[n]_ disjoint intervals of length 2[–] _[n]_ where the left corner points are 0. _a_ 1 _a_ 2 ⋅⋅⋅ _an_ . 

The following lemma makes the above heuristic method more precise. 

**Lemma 4.3.1.** _For all a_ 1, _. . ._ , _an_ ∈ {0, 1} _the intervals in definition_ (4.4) _are characterized by_ 

**==> picture [180 x 11] intentionally omitted <==**

_Verbally, a number in_ [0, 1) _belongs to Ia_ 1 ⋅⋅⋅ _an if and only if its first n digits in the binary fraction are a_ 1, _. . ._ , _an._ 

**Proof:** Assume first _x_ ∈ _Ia_ 1 ⋅⋅⋅ _an_ . If _a_ := 0. _a_ 1 ⋅⋅⋅ _an_ denotes the left corner point of _Ia_ 1, _..._ , _an_ , by definition _a_ ≤ _x_ < _a_ + 1/2 _[n]_ or, equivalently, 0 ≤ _x_ – _a_ < 1/2 _[n]_ . Therefore, the binary fraction of _x_ – _a_ is of the form 0.00 ⋅⋅⋅ 0 _bn_ +1 ⋅⋅⋅ with certain numbers _bn_ +1, _bn_ +2, _. . ._ ∈ {0, 1}. This yields 

**==> picture [156 x 10] intentionally omitted <==**

Thus, as asserted, the first _n_ digits in the representation of _x_ are _a_ 1, _. . ._ , _an_ . 

Conversely, if _x_ can be written as _x_ = 0. _x_ 1 _x_ 2 ⋅⋅⋅ with _x_ 1 = _a_ 1, _. . ._ , _xn_ = _an_ , then _a_ ≤ _x_ where, as above, _a_ denotes the left corner point of _Ia_ 1 ⋅⋅⋅ _an_ . Moreover, by Convention 4.3.1 at least one of the _xk_ s, _k_ > _n_ , has to be zero. Consequently, 

**==> picture [129 x 27] intentionally omitted <==**

that is, we have _a_ ≤ _x_ < _a_ + 2[1] _[n]_[or, equivalently,] _[ x]_[ ∈] _[I][a]_[1][⋅⋅⋅] _[a][n]_[as asserted.] 

∎ 

A direct consequence of Lemma 4.3.1 is as follows. 

**Corollary 4.3.2.** _For each n_ ≥ 1 _the_ 2 _[n] sets Ia_ 1 ⋅⋅⋅ _an form a disjoint partition of_ [0, 1) _, that is,_ 

**==> picture [218 x 23] intentionally omitted <==**

_provided that_ ( _a_ 1, _. . ._ , _an_ ) /= ( _a_[′] 1[,] _[ . . .]_[ ,] _[ a] n_[′][)] _[. Furthermore,]_ 

**==> picture [180 x 24] intentionally omitted <==**

**160** 4 Operations on Random Variables 

## **4.3.2 Binary Fractions of Random Numbers** 

We saw above each number _x_ ∈ [0, 1) admits a representation _x_ = 0. _x_ 1 _x_ 2 ⋅⋅⋅ with certain _xk_ ∈ {0, 1}. What does happen if we choose a number _x_ randomly, say according to the uniform distribution on [0, 1] ? Then the _xk_ s in the binary fraction are also random, with values in {0, 1}. How are they distributed? 

The mathematical formulation of this question is as follows: let _U_ : K → R be a random variable uniformly distributed on [0, 1]. If _9_ ∈ K, write[3] 

**==> picture [252 x 28] intentionally omitted <==**

In this way we obtain infinitely many random variables _Xk_ : K → {0, 1}. 

Which distribution do these random variables possess? Answer gives the next proposition. 

**Proposition 4.3.3.** _If k_ ∈ N _, then_ 

**==> picture [228 x 20] intentionally omitted <==**

_Furthermore, given n_ ≥ 1 _, the random variables X_ 1, _. . ._ , _Xn are independent._ 

**Proof:** By assumption P _U_ is the uniform distribution on [0, 1]. Thus, the finite additivity of P _U_ , Corollary 4.3.2 and eq. (1.45) imply 

**==> picture [238 x 62] intentionally omitted <==**

Since _Xk_ attains only two different values, P{ _Xk_ = 1} = 1/2 as well, proving the first part. 

We want to verify that for all _n_ ≥ 1 the random variables _X_ 1, _. . ._ , _Xn_ are independent. Equivalently, according to Proposition 3.6.16, the following has to be proven: if _a_ 1, _. . ._ , _an_ ∈ {0, 1}, then 

**==> picture [280 x 10] intentionally omitted <==**

By eq. (4.6) the right-hand side of eq. (4.7) equals 

**==> picture [178 x 33] intentionally omitted <==**

**3** Note that P{ _U_ ∈ [0, 1)} = 1. Thus, without losing generality, we may assume _U_ ( _9_ ) ∈ [0, 1). 

**161** 

4.3 Coin Tossing versus Uniform Distribution 

To compute the left-hand side of eq. (4.7), note that Lemma 4.3.1 implies that we have _X_ 1 = _a_ 1 up to _Xn_ = _an_ if and only if _U_ attains a value in _Ia_ 1 ⋅⋅⋅ _an_ . The intervals _Ia_ 1 ⋅⋅⋅ _an_ are of length 2[–] _[n]_ , hence by eq. (1.45) (recall that P _U_ is the uniform distribution on [0, 1]), 

**==> picture [242 x 20] intentionally omitted <==**

Thus, for all _a_ 1, _. . ._ , _an_ ∈ {0, 1} eq. (4.7) is valid, and, as asserted, the random variables _X_ 1, _. . ._ , _Xn_ are independent. ∎ 

To formulate the previous result in a different way, let us introduce the following notation. 

**Defnition 4.3.4.** An infnite sequence _X_ ~~1~~ , _X_ ~~2~~ , _. . ._ of random variables is said to be **independent** provided that any finite collection of the _Xk_ s is independent. 

**Remark 4.3.5.** Since any subcollection of independent random variables is independent as well, the independence of _X_ 1, _X_ 2, _. . ._ is equivalent to the following. For all _n_ ≥ 1 the random variables _X_ 1, _. . ._ , _Xn_ are independent, that is, for all _n_ ≥ 1 and all Borel sets _B_ 1, _. . ._ , _Bn_ it follows that 

**==> picture [210 x 9] intentionally omitted <==**

**Remark 4.3.6.** In view of Definition 4.3.4 the basic observation in Example 3.6.17 may now be formulated in the following way. If we toss a (maybe biased) coin, labeled with “0” and “1,” infinitely often and if we let _X_ 1, _X_ 2, _. . ._ be the results of the single tosses, then this infinite sequence of random variables is independent with P{ _Xk_ = 0} = 1 – _p_ and P{ _Xk_ = 1} = _p_ . In particular, for a fair coin the _Xk_ s possess the following properties: 

(a) If _k_ ∈ N, then P{ _Xk_ = 0} = P{ _Xk_ = 1} = 1/2. 

(b) _X_ 1, _X_ 2, _. . ._ is an infinite sequence of independent random variables. 

This observation leads us to the following definition. 

**Definition 4.3.7.** An infinite sequence _X_ 1, _X_ 2, _. . ._ of **independent** random variables with values in {0, 1} satisfying 

**==> picture [172 x 10] intentionally omitted <==**

## is said to be a **model for tossing a fair coin infinitely often** . 

Consequently, Proposition 4.3.3 asserts that the random variables _X_ 1, _X_ 2, _. . ._ defined by eq. (4.5) serve as model for tossing a fair coin infinitely often. 

**162** 4 Operations on Random Variables 

## **4.3.3 Random Numbers Generated by Coin Tossing** 

We saw in Proposition 4.3.3 that choosing a random number in [0, 1] leads to a model for tossing a fair coin infinitely often. Our aim is now to investigate the converse question. That is, we are given an infinite random sequence of zeros and ones and we want to construct a uniformly distributed number in [0, 1]. The precise mathematical question is as follows: suppose we are given an infinite sequence ( _Xk_ ) _k_ ≥1 of independent random variables with 

**==> picture [260 x 10] intentionally omitted <==**

Is it possible to construct from these _Xk_ s a uniform distributed _U_ ? The next proposition answers this question to the affirmative. 

**Proposition 4.3.8.** _Let X_ 1, _X_ 2, _. . . be an_ _**arbitrary** sequence of independent random variables satisfying eq._ (4.8) _. If U is defined by_ 

**==> picture [118 x 28] intentionally omitted <==**

_then this random variable is uniformly distributed on_ [0, 1] _._ 

**Proof:** In order to prove that _U_ is uniformly distributed on [0, 1], we have to show that, if _t_ ∈ [0, 1), then 

**==> picture [200 x 10] intentionally omitted <==**

We start the proof of eq. (4.9) with the following observation: suppose the binary fraction of some _t_ ∈ [0, 1) is 0. _t_ 1 _t_ 2 ⋅⋅⋅ for certain _ti_ ∈ {0, 1}. If _s_ = 0. _s_ 1 _s_ 2 ⋅⋅⋅ , then _s_ < _t_ if and only if there is an _n_ ∈ N so that the following is satisfied[4] : 

**==> picture [178 x 9] intentionally omitted <==**

Fix _t_ ∈ [0, 1) for a moment and set 

**==> picture [206 x 10] intentionally omitted <==**

> **4** In the case _n_ = 1 this says _s_ 1 = 0 and _t_ 1 = 1. 

**163** 

4.3 Coin Tossing versus Uniform Distribution 

Of course, _An_ ( _t_ ) ∩ _Am_ ( _t_ ) = ∅ whenever _n_ /= _m_ and, moreover, _An_ ( _t_ ) /= ∅ if and only if _tn_ = 1. Furthermore, by the previous remark 

**==> picture [123 x 29] intentionally omitted <==**

Finally, if _An_ ( _t_ ) /= ∅, that is, if _tn_ = 1, then 

**==> picture [246 x 34] intentionally omitted <==**

In the last step we used both properties of the _Xk_ s, that is, they are independent and satisfy P{ _Xk_ = 0} = P{ _X_ = 1} = 1/2. 

Summing up, we get 

**==> picture [209 x 63] intentionally omitted <==**

This “almost” proves eq. (4.9). It remains to show that P{ _U_ < _t_ } = P{ _U_ ≤ _t_ } or, equivalently, P{ _U_ = _t_ } = 0. To verify this we use the continuity of P from above. Then 

**==> picture [214 x 33] intentionally omitted <==**

Consequently, eq. (4.9) holds for all _t_ ∈ [0, 1) and, as asserted, _U_ is uniformly distributed on [0, 1]. ∎ 

**Remark 4.3.9.** Another possibility to write _U_ is as binary fraction 

**==> picture [144 x 10] intentionally omitted <==**

Consequently, in order to construct a random number _u_ in [0, 1] one may proceed as follows: toss a fair coin with “0” and “1” infinitely often and take the obtained sequence as binary fraction of _u_ . The _u_ obtained in this way is uniformly distributed on [0, 1]. 

Of course, in practice one tosses a coin not infinitely often. One stops the procedure after _N_ trials for some “large” _N_ . In this way one gets a number _u_ , which is “almost” uniformly distributed on [0, 1]. 

**164** 4 Operations on Random Variables 

Then how does one construct _n_ independent numbers _u_ 1, _. . ._ , _un_ , all uniformly distributed on [0, 1] ? The answer is quite obvious. Take _n_ coins and toss them. As functions of independent observations the generated _u_ 1, _. . ._ , _un_ are independent as well and, by the construction, each of these numbers is uniformly distributed on [0, 1]. Another way is to toss the same coin _n_ times “infinitely often,” thus getting _n_ infinite sequences of zeroes and ones. 

## **4.4 Simulation of Random Variables** 

Proposition 4.3.8 provides us with a technique to simulate a uniformly distributed random variable _U_ by tossing a fair coin. The aim of this section is to find a suitable function _f_ : [0, 1] → R, so that the transformed random variable _X_ = _f_ ( _U_ ) possesses a given probability distribution. 

**Example 4.4.1.** Typical questions of this kind are as follows: find a function _f_ so that _X_ = _f_ ( _U_ ) is standard normally distributed. Does there exist another function _g_ : [0, 1] → R for which _g_ ( _U_ ) is _Bn_ , _p_ -distributed? 

Suppose for a moment we already found such functions _f_ and _g_ . According to Remark 4.3.9, we construct independent numbers _u_ 1, _. . ._ , _un_ , uniformly distributed on [0, 1], and set _xi_ = _f_ ( _ui_ ) and _yi_ = _g_ ( _ui_ ). In this way we get either _n_ standard normally distributed numbers _x_ 1, _. . ._ , _xn_ or _n_ binomial distributed numbers _y_ 1, _. . ._ , _yn_ . Moreover, by Proposition 4.1.9 these numbers are independent. In this way we may simulate independent random numbers possessing a given probability distribution. 

We start with simulating **discrete** random variables. Thus suppose we are given real numbers _x_ 1, _x_ 2, _. . ._ and _pk_ ≥ 0 with[�][∞] _k_ =1 _[p][k]_[= 1, and we look for a random variable] _X_ = _f_ ( _U_ ) such that 

**==> picture [122 x 10] intentionally omitted <==**

One possible way to find such a function _f_ is as follows: divide [0, 1) into disjoint intervals _I_ 1, _I_ 2, _. . ._ of length | _Ik_ | = _pk_ , _k_ = 1, 2, _. . ._ . Since[�][∞] _k_ =1 _[p][k]_[= 1, such intervals exist.] For example, take _I_ 1 = [0, _p_ 1) and 

**==> picture [146 x 30] intentionally omitted <==**

With these intervals _Ik_ we define _f_ : [0, 1] → R by 

**==> picture [218 x 10] intentionally omitted <==**

**165** 

4.4 Simulation of Random Variables 

or, equivalently, 

**==> picture [213 x 28] intentionally omitted <==**

Then the following is true. 

**Proposition 4.4.2.** _Let U be uniformly distributed on_ [0, 1] _, and set X_ = _f_ ( _U_ ) _with f defined by eq._ (4.10) _or eq._ (4.11) _. Then_ 

**==> picture [118 x 10] intentionally omitted <==**

**Proof:** Using that _U_ is uniformly distributed on [0, 1], this is an easy consequence of eq. (1.45) in view of 

**==> picture [192 x 10] intentionally omitted <==**

**==> picture [7 x 6] intentionally omitted <==**

**Remark 4.4.3.** Note that the concrete shape of the intervals[5] _Ik_ is not important at all. They only have to satisfy | _Ik_ | = _pk_ , _k_ = 1, 2, _. . ._ . Moreover, these intervals need not necessarily to be disjoint; a “small” overlap does not influence the assertion. Indeed, it suffices that P{ _U_ ∈ _Ik_ ∩ _Il_ } = 0 whenever _k_ /= _l_ . For example, if always #( _Ik_ ∩ _Il_ ) < ∞, _k_ /= _l_ , then the construction works as well. In particular, we may choose also _Ik_ = _k_ –1 _i_ =1 _[p][i]_[,][ �] _[k] i_ =1 _[p][i]_ . �� � 

**Example 4.4.4.** We want to simulate a random variable _X_ , which is uniformly distributed on { _x_ 1, _. . ._ , _xN_ }. How to proceed? 

_Answer:_ Divide the interval [0, 1) into _N_ intervals _I_ 1, _. . ._ , _IN_ of length _N_ 1[.][For][ex-] ample, choose _Ik_ := � _kN_ –1[,] _N[k]_ �, _k_ = 1, _. . ._ , _N_ . If _f_ =[�] _[N] k_ =1 _[x][k]_[ 1] _[I] k_[, then] _[ X]_[=] _[ f]_[(] _[U]_[) is uniformly] distributed on { _x_ 1, _. . ._ , _xN_ }. 

**Example 4.4.5.** Suppose we want to simulate a number _k_ ∈ N0, which is Pois _+_ - distributed. Set 

**==> picture [180 x 32] intentionally omitted <==**

where the left-hand sum is supposed to be zero if _k_ = 0. Choose randomly a number _u_ ∈ [0, 1] and take the _k_ with _u_ ∈ _Ik_ . Then _k_ is the number we are interested in. 

**5** They do not even need to be intervals. 

**166** 4 Operations on Random Variables 

Our next aim is to simulate **continuous** random variables. More precisely, suppose we are given a probability density _p_ . Then we look for a function _f_ : [0, 1] → R such that _p_ is the density of _X_ = _f_ ( _U_ ), that is, that 

**==> picture [236 x 34] intentionally omitted <==**

To this end set 

**==> picture [227 x 34] intentionally omitted <==**

Thus, _F_ is the distribution function of the random variable _X_ , which we are going to construct. 

Suppose first that _F_ is one-to-one on a finite or infinite interval ( _a_ , _b_ ), so that _F_ ( _x_ ) = 0 if _x_ < _a_ , and _F_ ( _x_ ) = 1 if _x_ > _b_ . Since _F_ is continuous, the inverse function _F_[–1] exists and maps (0, 1) to ( _a_ , _b_ ). 

**Proposition 4.4.6.** _Let p be a probability density and define F by eq._ (4.12) _. Suppose F satisfies the above condition. If X_ = _F_[–1] ( _U_ ) _, then_ 

**==> picture [124 x 33] intentionally omitted <==**

_that is, p is a density of X._ 

**Proof:** First note that the assumptions about _F_ imply that _F_ is increasing on ( _a_ , _b_ ). Hence, if _t_ ∈ R, then 

**==> picture [274 x 23] intentionally omitted <==**

Here we used 0 ≤ _F_ ( _t_ ) ≤ 1 and P{ _U_ ≤ _s_ } = _s_ whenever 0 ≤ _s_ ≤ 1. This completes the proof. ∎ 

But what do we do if _F_ does not satisfy the above assumption? For example, this happens if _p_ ( _x_ ) = 0 on an interval _I_ = ( _!_ , _"_ ) and _p_ ( _x_ ) > 0 on some left- and right-hand intervals[6] of _I_ . In this case _F_[–1] does not exist, and we have to modify the construction.[7] 

> **6** Take, for instance, _p_ with _p_ ( _x_ ) = 2[1][if] _[ x]_[ ∈][[0, 1] and if] _[ x]_[ ∈][[1, 2], and] _[ p]_[(] _[x]_[) = 0 otherwise.] 

> **7** All subsequent distribution functions _F_ possess an inverse function on a suitable interval ( _a_ , _b_ ). Thus, Proposition 4.4.6 applies in almost all cases of interest. Therefore, to whom the statements about pseudo-inverse functions look too complicated, you may skip them. 

**167** 

4.4 Simulation of Random Variables 

**Definition 4.4.7.** Let _F_ be defined by eq. (4.13). Then we set 

**==> picture [162 x 10] intentionally omitted <==**

The function _F_[–] , mapping [0, 1) to [–∞, ∞), is called the **pseudo-inverse** of _F_ . 

**Remark 4.4.8.** If 0 < _s_ < 1, then _F_[–] ( _s_ ) ∈ R while _F_[–] (0) = –∞. Moreover, whenever _F_ is increasing on some interval _I_ , then _F_[–] ( _s_ ) = _F_[–1] ( _s_ ) for _s_ ∈ _I_ . 

**Lemma 4.4.9.** _The pseudo-inverse function F_[–] _possesses the following properties._ 1. _If s_ ∈ (0, 1) _and t_ ∈ R _, then_ 

**==> picture [132 x 10] intentionally omitted <==**

2. _Given t_ ∈ (0, 1) _we have_ 

**==> picture [214 x 10] intentionally omitted <==**

**Proof:** The equality _F_ ( _F_[–] ( _s_ )) = _s_ is a direct consequence of the continuity of _F_ . Indeed, if there are _tn_ ↘ _F_[–] ( _s_ ) with _F_ ( _tn_ ) = _s_ , then 

**==> picture [101 x 14] intentionally omitted <==**

The second part of the first assertion follows by the definition of _F_[–] . 

Now let us come to the proof of property (4.14). If _F_[–] ( _s_ ) ≤ _t_ , then the monotonicity of _F_ as well as _F_ ( _F_[–] ( _s_ )) = _s_ lead to _s_ = _F_ ( _F_[–] ( _s_ )) ≤ _F_ ( _t_ ). 

Conversely, if _s_ ≤ _F_ ( _t_ ), then _F_[–] ( _s_ ) ≤ _F_[–] ( _F_ ( _t_ )) ≤ _t_ by the first part, thus, property (4.14) is proved. ∎ 

Now choose a uniform distributed _U_ and set _X_ = _F_[–] ( _U_ ). Since P{ _U_ = 0} = 0, we may assume that _X_ attains values in R. 

**Proposition 4.4.10.** _Let p be a probability density, that is, we have p_ ( _x_ ) ≥ 0 _and_ ∞ �–∞ _[p]_[(] _[x]_[)] _[dx]_[=][1] _[. Define F][by eq.]_[ (4.13)] _[ and let F]_[–] _[be its pseudo-inverse. Take U][uniform] on_ [0, 1] _and set X_ = _F_[–] ( _U_ ) _. Then p is a distribution density of the random variable X._ 

**Proof:** Using property (4.14) it follows 

**==> picture [296 x 10] intentionally omitted <==**

which completes the proof. 

∎ 

**168** 4 Operations on Random Variables 

**Remark 4.4.11.** Since _F_[–] = _F_[–1] whenever the inverse function exists, Proposition 4.4.6 is a special case of Proposition 4.4.10. 

**Example 4.4.12.** Let us simulate an N (0, 1)-distributed random variable, that is, we are looking for a function _f_ : (0, 1) → R such that for uniformly distributed _U_ 

**==> picture [164 x 34] intentionally omitted <==**

The distribution function 

**==> picture [98 x 33] intentionally omitted <==**

is one-to-one from R → (0, 1), hence Proposition 4.4.6 applies, and I[–1] ( _U_ ) is a standard normal random variable. 

How does one get an N ( _,_ , _3_[2] )-distributed random variable? If _X_ is standard normal, by Proposition 4.2.3 the transformed variable _3X_ + _,_ is N ( _,_ , _3_[2] )-distributed. Consequently, _3_ I[–1] ( _U_ ) + _,_ possesses the desired distribution. 

How do we find _n_ independent N ( _,_ , _3_[2] )-distributed numbers _x_ 1, _. . ._ , _xn_ ? To achieve this, choose _u_ 1, _. . ._ , _un_ in [0, 1] according to the construction presented in Remark 4.3.9 and set _xi_ = _3_ I[–1] ( _ui_ ) + _,_ , 1 ≤ _i_ ≤ _n_ . 

**Example 4.4.13.** Our next aim is to simulate an _E+_ -distributed (exponentially distributed) random variable. Here 

**==> picture [94 x 30] intentionally omitted <==**

which satisfies the assumptions of Proposition 4.4.6 on the interval (0, ∞). Its inverse _F_[–1] maps (0, 1) to (0, ∞) and equals 

**==> picture [130 x 22] intentionally omitted <==**

Therefore, if _U_ is uniformly distributed on [0, 1], then _X_ = –[ln(1] _+_[–] _[U]_[)] is _E+_ distributed. This is true for any uniformly distributed random variable _U_ . By Corollary 4.2.7 the random variable 1 – _U_ has the same distribution as _U_ , hence, setting 

**==> picture [126 x 22] intentionally omitted <==**

_Y_ is _E+_ distributed as well. 

**169** 

4.5 Addition of Random Variables 

**Example 4.4.14.** Let us simulate a random variable with Cauchy distribution (cf. Definition 1.6.33). The distribution function _F_ is given by 

**==> picture [204 x 24] intentionally omitted <==**

hence _X_ := tan( _0U_ – _[0]_ 2[) possesses a Cauchy distribution.] 

**Example 4.4.15.** Finally, let us give an example where Proposition 4.4.10 applies and Proposition 4.4.6 does not. Suppose we want to simulate a random variable _X_ with distribution function _F_ defined by 

**==> picture [228 x 70] intentionally omitted <==**

Direct computations imply 

**==> picture [110 x 41] intentionally omitted <==**

hence, if _X_ is defined by 

**==> picture [129 x 14] intentionally omitted <==**

then P{ _X_ ≤ _t_ } = _F_ ( _t_ ) with _F_ defined by eq. (4.15). In other words, _X_ is acting as follows. Choose by random a number _u_ ∈ [0, 1]. If _u_ ≤ 2[1][, then] _[ X]_[(] _[u]_[) = 2] _[u]_[ while for] _[ u]_[ >] 2[1][we take] _X_ ( _u_ ) = 2 _u_ + 1. 

## **4.5 Addition of Random Variables** 

Suppose we are given two random variables _X_ and _Y_ , both mapping from K into R. As usual, their sum _X_ + _Y_ is defined by 

**==> picture [146 x 10] intentionally omitted <==**

The main question we investigate in this section is as follows: suppose we know the probability distributions of _X_ and _Y_ . Is there a way to compute the distribution of _X_ + _Y_ ? For example, if we roll a die twice, _X_ is the result of the first roll, _Y_ that of the second, then we know P _X_ and P _Y_ . But how do we get P _X_ + _Y_ ? 

**170** 4 Operations on Random Variables 

Before we treat this question, we have to be sure that _X_ + _Y_ is also a random variable. This is not obvious at all. Otherwise, the probability distribution of _X_ + _Y_ is not defined and our question does not make sense. 

**Proposition 4.5.1.** _If X and Y are random variables, then so is X_ + _Y._ 

**Proof:** We start the proof with the following observation. For two real numbers _a_ and _b_ holds _a_ < _b_ if and only if there is a rational number _q_ ∈ Q such that _a_ < _q_ and _b_ > _q_ . Therefore, given _t_ ∈ R, it follows that 

**==> picture [292 x 41] intentionally omitted <==**

By assumption, _X_ and _Y_ are random variables. Hence, for each _q_ ∈ Q, 

**==> picture [248 x 11] intentionally omitted <==**

which by the properties of _3_ -fields implies _Cq_ := _Aq_ ∩ _Bq_ ∈A. With this notation we may write eq. (4.16) as 

**==> picture [140 x 23] intentionally omitted <==**

The _3_ -field A is closed under countable union, thus, since Q is countably infinite and _Cq_ ∈A, it follows that[�] _q_ ∈Q _[C][q]_[∈A][. Therefore, we have proven that, if] _[ t]_[∈][R][, then] 

**==> picture [122 x 9] intentionally omitted <==**

Proposition 3.1.6 lets us conclude that, as asserted, _X_ + _Y_ is a random variable . ∎ 

**Remark 4.5.2.** In view of Proposition 4.5.1 the following _question_ makes sense: does there exist a general approach to evaluate P _X_ + _Y_ by virtue of P _X_ and of P _Y_ ? 

_Answer:_ Such a general way does not exist. The deeper reason behind this is that, in order to get P _X_ + _Y_ , one has to know the joint distribution of ( _X_ , _Y_ ). And as we saw in Section 3.5, in general, the knowledge of P _X_ and P _Y_ does not suffice to determine their joint distribution, hence generally we also do not know P _X_ + _Y_ . 

**171** 

4.5 Addition of Random Variables 

The next example emphasizes the previous remark. 

**Example 4.5.3.** Let _X_ , _Y_ , _X_[′] , and _Y_[′] be as in Example 3.5.8, that is, 

**==> picture [221 x 82] intentionally omitted <==**

Then P _X_ = P _X_ ′ and P _Y_ = P _Y_ ′ , but 

**==> picture [269 x 44] intentionally omitted <==**

Thus, _X_ and _X_[′] as well as _Y_ and _Y_[′] are identically distributed, but the sums _X_ + _Y_ and _X_[′] + _Y_[′] are not. 

On the other hand, as we saw in Proposition 3.6.5, the joint distribution is uniquely determined by the marginal ones, provided the random variables are independent. Therefore, for **independent** random variables _X_ and _Y_ , the distribution of _X_ + _Y_ is determined by those of _X_ and _Y_ . The question remains, how P _X_ + _Y_ can be computed. 

## **4.5.1 Sums of Discrete Random Variables** 

We first consider an important special case, namely that _X_ and _Y_ attain values in Z. Here we have 

**Proposition 4.5.4 (Convolution formula for** Z **-valued random variables).** _Let X and Y be two independent random variables with values in_ Z _. If k_ ∈ Z _, then_ 

**==> picture [170 x 28] intentionally omitted <==**

**Proof:** Fix _k_ ∈ Z and define _Bk_ ⊆ Z × Z by 

**==> picture [122 x 10] intentionally omitted <==**

**172** 4 Operations on Random Variables 

Then we get 

**==> picture [257 x 11] intentionally omitted <==**

with joint distribution P( _X_ , _Y_ ). Proposition 3.6.9 asserts that for independent _X_ and _Y_ and _B_ ⊆ Z × Z, 

**==> picture [229 x 24] intentionally omitted <==**

We apply this formula with _B_ = _Bk_ , and by eq. (4.17) we obtain 

**==> picture [238 x 59] intentionally omitted <==**

as asserted. 

∎ 

**Example 4.5.5.** Two independent random variables _X_ and _Y_ are distributed according to P{ _X_ = _j_ } = P{ _Y_ = _j_ } = 1/2 _[j]_ , _j_ = 1, 2, _. . ._ . Determine the probability distribution of _X_ – _Y_ . 

_Solution_ : First note that P{ _X_ = _j_ } = P{ _Y_ = _j_ } = 0 for _j_ ≤ 0. Hence, given _k_ ∈ Z, an application of Proposition 4.5.4 to _X_ and – _Y_ yields 

**==> picture [286 x 27] intentionally omitted <==**

If _k_ ≥ 0, then P{ _Y_ = _i_ – _k_ } = 0 for _i_ ≤ _k_ , thus 

**==> picture [258 x 61] intentionally omitted <==**

For _k_ < 0 it follows that 

**==> picture [230 x 28] intentionally omitted <==**

We combine both cases and obtain 

**==> picture [120 x 23] intentionally omitted <==**

**173** 

4.5 Addition of Random Variables 

Which random experiment does _X_ – _Y_ describe? Suppose player _A_ and _B_ both toss a fair coin. Let _X_ be the number of necessary trials for _A_ to observe the first “head.” Similarly, _Y_ describes how often _B_ has to toss his coin to get the first “head.” Thus, the value of _X_ – _Y_ tells us how many trials later (or earlier) player _A_ got his first “head” than _B_ got his one. 

For example, if _B_ got his first “head” one trial earlier than _A_ , then _X_ – _Y_ = 1. The probability that this occurs equals 1/6. 

One special case of Proposition 4.5.4 is of particular interest. 

**Proposition 4.5.6 (Convolution formula for** N0 **-valued random variables).** _Let X and Y be two independent random variables with values in_ N0 _. If k_ ∈ N0 _, then it follows that_ 

**==> picture [166 x 30] intentionally omitted <==**

**Proof:** Regard _X_ and _Y_ as Z-valued random variables with P{ _X_ = _i_ } = P{ _Y_ = _i_ } = 0 for all _i_ = –1, –2 _. . ._ . If _k_ ∈ N0, then Proposition 4.5.4 lets us conclude that 

**==> picture [280 x 30] intentionally omitted <==**

Here we used P{ _X_ = _i_ } = 0 for _i_ < 0 and P{ _Y_ = _k_ – _i_ } = 0 if _i_ > _k_ . For _k_ < 0 it follows that P{ _X_ + _Y_ = _k_ } = 0 because in this case P{ _Y_ = _k_ – _i_ } = 0 for all _i_ ≥ 0. This completes the proof. ∎ 

**Example 4.5.7.** Let _X_ and _Y_ be two independent random variables, both uniformly distributed on {1, 2, _. . ._ , _N_ }. Which probability distribution does _X_ + _Y_ possess? 

_Answer:_ Of course, _X_ + _Y_ attains only values in {2, 3, _. . ._ , 2 _N_ }. Hence, P{ _X_ + _Y_ = _k_ } is only of interest for 2 ≤ _k_ ≤ 2 _N_ . Here we get 

**==> picture [217 x 22] intentionally omitted <==**

where _Ik_ is defined by 

**==> picture [280 x 10] intentionally omitted <==**

**174** 4 Operations on Random Variables 

To verify eq. (4.18) use that for _i_ ∉ _Ik_ either P{ _X_ = _i_ } = 0 or P{ _Y_ = _k_ – _i_ } = 0. It is not difficult to prove that 

**==> picture [143 x 29] intentionally omitted <==**

which leads to 

**==> picture [161 x 42] intentionally omitted <==**

If _N_ = 6, then _X_ + _Y_ may be viewed as the sum of two rolls of a die. Here the above formula leads to the values of P{ _X_ + _Y_ = _k_ }, _k_ = 2, _. . ._ , 12, which we, by a direct approach, already computed in Example 3.2.15. 

Finally, let us shortly discuss the case of two arbitrary independent discrete random variables. Assume that _X_ and _Y_ have values in at most countable infinite sets _D_ and _E_ , respectively. Then _X_ + _Y_ maps into 

**==> picture [122 x 10] intentionally omitted <==**

Note that _D_ + _E_ is also at most countably infinite. 

Under these assumptions the following is valid. 

**Proposition 4.5.8.** _Suppose X and Y are two independent discrete random variables with values in the (at most) countably infinite sets D and E, respectively. For z_ ∈ _D_ + _E it follows that_ 

**==> picture [198 x 23] intentionally omitted <==**

**Proof:** For fixed _z_ ∈ _D_ + _E_ define _Bz_ ⊆ _D_ × _E_ by _Bz_ := {( _x_ , _y_ ) : _x_ + _y_ = _z_ }. Using this notation we get 

**==> picture [168 x 12] intentionally omitted <==**

where again P( _X_ , _Y_ ) denotes the joint distribution of _X_ and _Y_ . Now we may proceed as in the proof of Proposition 4.5.4. The independence of _X_ and _Y_ implies 

**==> picture [184 x 23] intentionally omitted <==**

proving the proposition. 

**==> picture [7 x 6] intentionally omitted <==**

**175** 

4.5 Addition of Random Variables 

**Remark 4.5.9.** If _D_ = _E_ = Z, then Proposition 4.5.8 implies Proposition 4.5.4, while for _D_ = _E_ = N0 we rediscover Proposition 4.5.6. 

## **4.5.2 Sums of Continuous Random Variables** 

In this section we investigate the following question: let _X_ and _Y_ be two continuous random variables with density functions _p_ and _q_ . Is _X_ + _Y_ continuous as well, and if this is so, how do we compute its density? 

To answer this question we need a special type of composing two functions. 

**Definition 4.5.10.** Let _f_ and _g_ be two Riemann integrable functions from R to R. Their **convolution** _f_ ⋆ _g_ is defined by 

**==> picture [246 x 33] intentionally omitted <==**

**Remark 4.5.11.** The convolution is a commutative operation, that is, 

**==> picture [53 x 10] intentionally omitted <==**

This follows by the change of variables _u_ = _x_ – _y_ in eq. (4.19), thus 

**==> picture [290 x 32] intentionally omitted <==**

**Remark 4.5.12.** For general functions _f_ and _g_ the integral in eq. (4.19) does not always exist for all _x_ ∈ R. The investigation of this question requires facts and notations[8] from Measure Theory; therefore, we will not treat it here. We only state a special case, which suffices for our later purposes. Moreover, for concrete functions _f_ and _g_ it is mostly easy to check for which _x_ ∈ R the value ( _f_ ⋆ _g_ )( _x_ ) exists. 

**Proposition 4.5.13.** _Let p and q be two probability densities and suppose that at least one of them is bounded. Then_ ( _p_ ⋆ _q_ )( _x_ ) _exists for all x_ ∈ R _._ 

**Proof:** Say _p_ is bounded, that is, there is a constant _c_ ≥ 0 such that 0 ≤ _p_ ( _z_ ) ≤ _c_ for all _z_ ∈ R. Since _q_ ( _y_ ) ≥ 0, if _x_ ∈ R, then 

**==> picture [184 x 33] intentionally omitted <==**

**8** For example, exists “almost everywhere.” 

**176** 4 Operations on Random Variables 

This proves that ( _p_ ⋆ _g_ )( _x_ ) exists for all _x_ ∈ R. 

Since _p_ ⋆ _q_ = _q_ ⋆ _p_ , the same argument applies if _q_ is bounded. ∎ 

The next result provides us with a formula for the evaluation of the density function of _X_ + _Y_ for independent continuous _X_ and _Y_ . 

**Proposition 4.5.14 (Convolution formula for continuous random variables).** _Let X and Y be two independent random variables with distribution densities p and q. Then X_ + _Y is continuous as well, and its density r may be computed by_ 

**==> picture [146 x 33] intentionally omitted <==**

**Proof:** We have to show that _r_ = _p_ ⋆ _q_ satisfies 

**==> picture [246 x 24] intentionally omitted <==**

Fix _t_ ∈ R for a moment and define _Bt_ ⊆ R[2] by 

**==> picture [116 x 12] intentionally omitted <==**

Then we get 

**==> picture [257 x 11] intentionally omitted <==**

To compute the right-hand side of eq. (4.21) we use Proposition 3.6.18. It asserts that the joint distribution P( _X_ , _Y_ ) of independent _X_ and _Y_ is given by ( _u_ , _y_ ) ↦ _p_ ( _u_ ) _q_ ( _y_ ), that is, if _B_ ⊆ R[2] , then 

**==> picture [122 x 29] intentionally omitted <==**

Choosing _B_ = _Bt_ in the last formula, eq. (4.21) may now be written as 

**==> picture [298 x 37] intentionally omitted <==**

**177** 

4.6 Sums of Certain Random Variables 

Next we change the variables in the inner integral as follows[9] : _u_ = _x_ – _y_ , hence d _u_ = d _x_ . Then the right-hand integrals in eq. (4.22) coincide with 

**==> picture [238 x 73] intentionally omitted <==**

Hereby we used that _p_ and _q_ are non-negative, so that we may interchange the integrals by virtue of Proposition A.5.5. Thus, eq. (4.20) is satisfied, which completes the proof. ∎ 

## **4.6 Sums of Certain Random Variables** 

Let us start with the investigation of the sum of independent **binomial distributed** random variables. Here the following is valid. 

**Proposition 4.6.1.** _Let X and Y be two independent random variables, accordingly Bn_ , _p and Bm_ , _p distributed for some n_ , _m_ ≥ 1 _, and some p_ ∈ [0, 1] _. Then X_ + _Y is Bn_ + _m_ , _p-distributed._ 

**Proof:** By Proposition 4.5.6 we get that for 0 ≤ _k_ ≤ _m_ + _n_ 

**==> picture [266 x 67] intentionally omitted <==**

To evaluate the sum we apply Vandermonde’s identity (Proposition A.3.8), which asserts 

**==> picture [114 x 31] intentionally omitted <==**

This leads to 

**==> picture [160 x 24] intentionally omitted <==**

and _X_ + _Y_ is _Bn_ + _m_ , _p_ -distributed. 

∎ 

**9** Note that in the inner integral _y_ is a constant. 

**178** 4 Operations on Random Variables 

_Interpretation:_ In a first experiment we toss a biased coin _n_ times and in a second one _m_ times. We combine these two experiments to one and toss the coin now _n_ + _m_ times. Then we observe exactly _k_ times “head” during the _n_ + _m_ trials if there is some _j_ ≤ _k_ so that we had _j_ “heads” among the first _n_ trials and _k_ – _j_ among the second _m_ ones. Finally, we have to sum the probabilities of all these events over _j_ ≤ _k_ . 

**Corollary 4.6.2.** _Let X_ 1, _. . ._ , _Xn be independent B_ 1, _p-distributed, that is,_ 

**==> picture [216 x 11] intentionally omitted <==**

_Then their sum X_ 1 + ⋅⋅⋅ + _Xn is Bn_ , _p-distributed._ 

**Proof:** Apply Proposition 4.6.1 successively, first to _X_ 1 and _X_ 2, then to _X_ 1 + _X_ 2 and _X_ 3, and so on. ∎ 

**Remark 4.6.3.** Observe that 

**==> picture [132 x 11] intentionally omitted <==**

Corollary 4.6.2 justifies the interpretation of the binomial distribution given in Section 1.4.3. Indeed, the event { _Xj_ = 1} occurs if in trial _j_ we observe success. Thus, _X_ 1, _. . ._ , _Xn_ equals the number of successes in _n_ independent trials. Hereby, the success probability is P{ _Xj_ = 1} = _p_ . 

In the literature the following notation is common. 

**Definition 4.6.4.** A sequence _X_ 1, _. . ._ , _Xn_ of independent _B_ 1, _p_ -distributed random ~~variables is called a~~ ~~**Bernoulli trial** or~~ ~~**Bernoulli process** with success probability~~ _p_ ∈ [0, 1]. 

With these notations, Corollary 4.6.2 may now be formulated as follows: Let _X_ 1, _X_ 2, _. . ._ be a Bernoulli trial with success probability _p_ . Then for _n_ ≥ 1, 

**==> picture [228 x 24] intentionally omitted <==**

Let _X_ and _Y_ be two independent **Poisson distributed** random variables. Which distribution does _X_ + _Y_ possess? The next result answers this question. 

**Proposition 4.6.5.** _Let X and Y be independent Pois+- and Pois,-distributed for some +_ > 0 _and ,_ > 0 _, respectively. Then X_ + _Y is Pois+_ + _,-distributed._ 

**Proof:** Proposition 4.5.6 and the binomial theorem (cf. Proposition A.3.7) imply 

**179** 

4.6 Sums of Certain Random Variables 

**==> picture [221 x 104] intentionally omitted <==**

Consequently, as asserted, _X_ + _Y_ is Pois _+_ + _,_ -distributed. 

∎ 

_Interpretation:_ The number of phone calls arriving per day at some call centers _A_ and _B_ are Poisson distributed with parameters[10] _+_ and _,_ . Suppose that these two centers have different customers, that is, we assume that the number of calls in _A_ and _B_ is independent of each other. Proposition 4.6.5 asserts that the number of calls arriving per day either in _A_ or in _B_ is again Poisson distributed, yet now with parameter _+_ + _,_ . 

**Example 4.6.6.** This example deals with the distribution of raisins in a set of dough. More precisely, suppose we have _N_ pounds of dough and therein are _n_ raisins uniformly distributed. Choose by random a one-pound piece of dough. Find the probability that there are _k_ ≥ 0 raisins in the chosen piece. 

_Approach 1:_ Since the raisins are uniformly distributed in the dough, the probability that a single raisin is in the chosen piece equals 1/ _N_ . Hence, if _X_ is the number of raisins in that piece, it is _Bn_ , _p_ -distributed with _p_ = 1/ _N_ . Assuming that _N_ is big, the random variable _X_ is approximately Pois _+_ -distributed with _+_ = _n_ / _N_ , that is, 

**==> picture [134 x 23] intentionally omitted <==**

Note that _+_ = _n_ / _N_ coincides with the average number of raisins per pound dough. 

_Approach 2:_ Assume that we took in the previous model _N_ →∞, that is, we have an “infinite” amount of dough and “infinitely” many raisins. Which distribution does _X_ , the number of raisins in a one-pound piece, now possess? 

First we have to determine what it means that the amount of dough is “infinite” and that the raisins are uniformly distributed[11] therein. This is expressed by the following conditions: 

- (a) The mass of dough is unbelievably huge, hence, whenever we choose two different pieces, the numbers of raisins in each of these pieces are independent of each other. 

> **10** Later on, in Proposition 5.1.16, we will see that _+_ and _,_ are the mean values of arriving calls per day. 

> **11** Note that the multivariate uniform distribution only makes sense (cf. Definition 1.8.10) if the underlying set has a finite volume. 

**180** 4 Operations on Random Variables 

- (b) The fact that the raisins are uniformly distributed is expressed by the following condition: suppose the number of raisins in a one-pound piece is _n_ ≥ 0. If this piece is split into two pieces, say _K_ 1 and _K_ 2 of weight _!_ and 1 – _!_ pounds, then the probability that a single raisin (of the _n_ ) is in _K_ 1 equals _!_ , and that it is in _K_ 2 is 1 – _!_ . 

Fix 0 < _!_ < 1 and choose in a first step a piece _K_ 1 of _!_ pounds and in a second one another piece _K_ 2 of weight 1 – _!_ . Let _X_ 1 and _X_ 2 be the number of raisins in each of the two pieces. By condition (a), the random variables _X_ 1 and _X_ 2 are independent. If _X_ := _X_ 1 + _X_ 2, then _X_ is the number of raisins in a randomly chosen one-pound piece. Suppose now _X_ = _n_ , that is, there are _n_ raisins in the one-pound piece. Then by condition (b), the probability for _k_ raisins in _K_ 1 is described by the binomial distribution _Bn_ , _!_ . Recall that the success probability for a single raisin is _!_ , thus, _X_ 1 = _k_ means, we have _k_ times success. This may be formulated as follows: for 0 ≤ _k_ ≤ _n_ , 

**==> picture [267 x 23] intentionally omitted <==**

Rewriting eq. (4.23) leads to 

**==> picture [291 x 37] intentionally omitted <==**

Observe that in contrast to eq. (4.23), eq. (4.24) remains valid if P{ _X_ = _n_ } = 0. Indeed, if P{ _X_ = _n_ } = 0, by Proposition 4.5.6, the event { _X_ 1 = _k_ , _X_ 2 = _n_ – _k_ } has probability zero as well. 

The independence of _X_ 1 and _X_ 2 and eq. (4.24) imply that, if _n_ = 0, 1, _. . ._ and _k_ = 0, _. . ._ , _n_ , then 

**==> picture [216 x 24] intentionally omitted <==**

Seting _k_ = _n_ , we get 

**==> picture [248 x 10] intentionally omitted <==**

while for _n_ ≥ 1 and _k_ = _n_ – 1 we obtain 

**==> picture [276 x 11] intentionally omitted <==**

In particular, from eq. (4.25) follows P{ _X_ 2 = 0} > 0. If this probability would be zero, then this would imply P{ _X_ = _n_ } = 0 for all _n_ ∈ N0, which is impossible in view of P{ _X_ ∈ N0} = 1. 

**181** 

4.6 Sums of Certain Random Variables 

In a next step we solve eqs. (4.25) and (4.26) with respect to P{ _X_ = _n_ } and make them equal. Doing so, for _n_ ≥ 1 we get 

**==> picture [271 x 48] intentionally omitted <==**

where _+_ ≥ 0 is defined by 

**==> picture [225 x 23] intentionally omitted <==**

Do we have _+_ > 0 ? If _+_ = 0, then P{ _X_ 2 = 1} = 0 and by eq. (4.26) follows P{ _X_ = _n_ } = 0 for _n_ ≥ 1. Consequently, P{ _X_ = 0} = 1, which says that there are no raisins in the dough. We exclude this trivial case, thus it follows that _+_ > 0. 

Finally, a successive application of eq. (4.27) implies for _n_ ∈ N0[12] 

**==> picture [234 x 22] intentionally omitted <==**

leading to 

**==> picture [226 x 27] intentionally omitted <==**

that is, we have P{ _X_ 1 = 0} = e[–] _[!+]_ . Plugging this into eq. (4.29) gives 

**==> picture [94 x 22] intentionally omitted <==**

and _X_ 1 is Poisson distributed with parameter _!+_ . 

Let us interchange now the roles of _X_ 1 and _X_ 2, hence also of _!_ and 1– _!_ . An application of the first step to _X_ 2 tells us that it is Poisson distributed, but now with parameter (1 – _!_ ) _+_[′] , where in view of eq. (4.28) _+_[′] is given by[13] 

**==> picture [152 x 24] intentionally omitted <==**

Thus, _X_ 2 is Pois(1– _!_ ) _+_ -distributed. 

> **12** If _n_ = 0, the equation holds by trivial reason. 

> **13** Observe that we have to replace _X_ 2 by _X_ 1 and 1 – _!_ by _!_ . 

**182** 4 Operations on Random Variables 

Since _X_ 1 and _X_ 2 are independent, Proposition 4.6.5 applies, hence _X_ = _X_ 1 + _X_ 2 is Pois _+_ -distributed or, equivalently, 

**==> picture [220 x 23] intentionally omitted <==**

**Remark 4.6.7.** Which role does the parameter _+_ > 0 play in this model? As already mentioned, Proposition 5.1.16 will tell us that _+_ is the average number of raisins per pound dough. Thus, if _1_ > 0 and we ask for the number of raisins in a piece of _1_ pounds, then this number is Pois _1+_ -distributed[14] , that is, 

**==> picture [182 x 23] intentionally omitted <==**

Assume a dough contains on the average 20 raisins per pound. Let _X_ be number of raisins in a bread baked of five pounds dough. Then _X_ is Pois100-distributed and 

**==> picture [233 x 42] intentionally omitted <==**

_Additional question:_ Suppose we buy two loaves of bread baked from _1_ pounds dough each. What is the probability that one of these two loaves contains at least twice as many raisins than the other one? 

_Answer:_ Let _X_ be the number of raisins in the first loaf, and _Y_ is the number of raisins in the second one. By assumption, _X_ and _Y_ are independent, and both are Pois _1+_ -distributed, where as before _+_ > 0 is the average number of raisins per pound dough. The probability we are interested in is 

**==> picture [242 x 9] intentionally omitted <==**

It follows 

**==> picture [284 x 62] intentionally omitted <==**

**14** Because on average there are _1+_ raisins in a piece of _1_ pounds. 

**183** 

4.6 Sums of Certain Random Variables 

If the average number of raisins per pound is _+_ = 20, and if the loaves are baked from _1_ = 5 pounds dough, then this probability is approximatively 

**==> picture [152 x 11] intentionally omitted <==**

If _1_ = 1, that is, the loaves are made from one-pound dough each, then 

**==> picture [138 x 10] intentionally omitted <==**

Now we investigate the distribution of the sum of two independent **negative binomial distributed** random variables. Recall that _X_ is _B_[–] _n_ , _p_[-distributed if] 

**==> picture [208 x 23] intentionally omitted <==**

**Proposition 4.6.8.** _Let X and Y be independent accordingly B_[–] _n_ , _p[and B]_[–] _m_ , _p[distributed] for some n_ , _m_ ≥ 1 _. Then X_ + _Y is B_[–] _n_ + _m_ , _p[-distributed.]_ 

**Proof:** We derive from Example 4.1.8 that, if _k_ ∈ N0, then 

**==> picture [296 x 24] intentionally omitted <==**

An application of Proposition 4.5.6 to _X_ – _n_ and _Y_ – _m_ implies 

**==> picture [276 x 67] intentionally omitted <==**

To compute the last sum we use Proposition A.5.3, which asserts that 

**==> picture [126 x 31] intentionally omitted <==**

Consequently, for each _k_ ∈ N0, 

**==> picture [193 x 23] intentionally omitted <==**

Another application of eq. (4.2) (this time with _n_ + _m_ ) leads to 

**==> picture [305 x 24] intentionally omitted <==**

This completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

**184** 4 Operations on Random Variables 

**Corollary 4.6.9.** _Let X_ 1, _. . ._ , _Xn be independent Gp-distributed (geometric distributed) random variables. Then their sum X_ 1 + ⋅⋅⋅ + _Xn is B_[–] _n_ , _p[-distributed.]_ 

**Proof:** Use _Gp_ = _B_[–] 1, _p_[and apply Proposition 4.6.8] _[ n]_[ times.] 

∎ 

_Interpretation:_ The following two experiments are completely equivalent: one is to play the same game as long as one observes success for the _n_ th time. The other experiment is, after each success to start a new game, as long as one observes success in the _n_ th (and last) game. Here we assume that all _n_ games are executed independently and possess the same success probability. 

Let _U_ and _V_ be two independent random variables, both **uniformly distributed** on [0, 1]. Which distribution density does _X_ + _Y_ possess? 

**Proposition 4.6.10.** _The sum of two independent random variables U and V, uniformly distributed on_ [0, 1] _, has the density r defined by_ 

**==> picture [227 x 41] intentionally omitted <==**

**Proof:** The distribution densities _p_ and _q_ of _U_ and _V_ are given by _p_ ( _x_ ) = _q_ ( _x_ ) = 1 if 0 ≤ _x_ ≤ 1 and _p_ ( _x_ ) = _q_ ( _x_ ) = 0 otherwise. Proposition 4.5.14 asserts that _U_ + _V_ has density _r_ = _p_ ⋆ _q_ computed by 

**==> picture [170 x 32] intentionally omitted <==**

But, _p_ ( _x_ – _y_ ) = 1 if and only if 0 ≤ _x_ – _y_ ≤ 1 or, equivalently, if and only if _x_ – 1 ≤ _y_ ≤ _x_ . Taking into account the restriction 0 ≤ _y_ ≤ 1, it follows _p_ ( _x_ – _y_ ) _q_ ( _y_ ) = 1 if and only if _y_ ∈ � max{ _x_ – 1, 0}, min{ _x_ , 1}�. In particular, _r_ ( _x_ ) = 0 for _x_ ∉ [0, 2], and if 0 ≤ _x_ ≤ 2, then 

**==> picture [128 x 10] intentionally omitted <==**

It is not difficult to see that _r_ may also be written as in eq. (4.30). This completes the proof. ∎ 

**Application:** Suppose we choose independently and according to the uniform distribution two numbers _u_ 1 and _u_ 2 in [0, 1]. Then the probability that _a_ ≤ _u_ 1 + _u_ 2 ≤ _b_ equals � _ab[r]_[(] _[x]_[) d] _[x]_[ with] _[ r]_[ given by eq. (4.30). For example,] 

**==> picture [208 x 26] intentionally omitted <==**

**185** 

4.6 Sums of Certain Random Variables 

We investigate now the sum of two **gamma distributed** random variables. Recall that the density of a A _!_ , _"_ -distributed random variable is given by 

**==> picture [104 x 24] intentionally omitted <==**

if _x_ > 0, while _p!_ , _"_ ( _x_ ) = 0 otherwise. 

**Proposition 4.6.11.** _Let X_ 1 _and X_ 2 _be two independent random variables distributed according to_ A _!_ , _"_ 1 _and_ A _!_ , _"_ 2 _, respectively. Then X_ 1 + _X_ 2 _is_ A _!_ , _"_ 1+ _"_ 2 _-distributed._ 

**Proof:** If _r_ denotes the density of _X_ 1 + _X_ 2, Proposition 4.5.14 implies 

**==> picture [293 x 32] intentionally omitted <==**

and we have to show that _r_ = _p!_ , _"_ 1+ _"_ 2 . 

It is easy to see that _r_ ( _x_ ) = 0 if _x_ ≤ 0, hence it suffices to evaluate eq. (4.31) for _x_ > 0. Since _p!_ , _"_ 2 ( _x_ – _y_ ) = 0 if _y_ > _x_ , 

**==> picture [255 x 73] intentionally omitted <==**

Changing the variable as _u_ := _y_ / _x_ , hence d _y_ = _x_ d _u_ , we obtain 

**==> picture [290 x 52] intentionally omitted <==**

where _B_ denotes the beta function defined by eq. (1.58). Equation (1.59) yields 

**==> picture [222 x 24] intentionally omitted <==**

hence, if _x_ > 0, then by eqs. (4.32) and (4.33) it follows that _r_ ( _x_ ) = _p!_ , _"_ 1+ _"_ 2 ( _x_ ). This completes the proof. ∎ 

Recall that the **Erlang distribution** is defined as _E+_ , _n_ = A _+_ –1, _n_ . Thus, Proposition 4.6.11 implies the following corollary. 

**Corollary 4.6.12.** _Let X and Y be independent and distributed according to E+_ , _n and E+_ , _m, respectively. Then their sum X_ + _Y is E+_ , _n_ + _m-distributed._ 

**186** 4 Operations on Random Variables 

Another corollary of Proposition 4.5.14 (or of Corollary 4.6.12) describes the sum of independent **exponentially distributed** random variables. 

**Corollary 4.6.13.** _Let X_ 1, _. . ._ , _Xn be independent E+-distributed. Then their sum X_ 1 + ⋅⋅⋅ + _Xn is Erlang distributed with parameters + and n._ 

**Proof:** Recall that _E+_ = _E+_ ,1. By Corollary 4.6.12 _X_ 1 + _X_ 2 is _E+_ ,2-distributed. Proceeding in this way, every time applying Corollary 4.6.12 leads to the desired result. ∎ 

**Example 4.6.14.** The lifetime of light bulbs is assumed to be _E+_ -distributed for a certain _+_ > 0. At time zero we switch on a first bulb. In the moment it burns out, we replace it by a second one of the same type. If the second burns out, we replace it by a third one, and so on. Let _Sn_ be the moment when the _n_ th light bulb burns out. Which distribution does _Sn_ possess? 

_Answer:_ Let _X_ 1, _X_ 2, _. . ._ be the lifetimes of the first, second, and so on light bulb. Then _Sn_ = _X_ 1 + ⋅⋅⋅ + _Xn_ . Since the light bulbs are assumed to be of the same type, the random variables _Xj_ are all _E+_ -distributed. Furthermore, the different lifetimes do not influence each other, thus, we may assume that the _Xj_ s are independent. Now Corollary 4.6.13 lets us conclude that _Sn_ is Erlang distributed with parameters _+_ and _n_ , hence, if _t_ > 0, by Proposition 1.6.25 we get 

**==> picture [283 x 35] intentionally omitted <==**

**Example 4.6.15.** We continue the preceding example, but ask now a different question. How often do we have to change light bulbs before some given time _T_ > 0 ? 

_Answer:_ Let _Y_ be the number of changes necessary until time _T_ . Then for _n_ ≥ 0 the event { _Y_ = _n_ } occurs if and only if _Sn_ ≤ _T_ , but _Sn_ +1 > _T_ . Hereby, we use the notation of Example 4.6.14. In other words, 

**==> picture [294 x 13] intentionally omitted <==**

Since { _Sn_ +1 ≤ _T_ } ⊆ { _Sn_ ≤ _T_ }, by eq. (4.34) follows that 

**==> picture [192 x 72] intentionally omitted <==**

**187** 

4.6 Sums of Certain Random Variables 

Let us still mention an important equivalent random “experiment”: customers arrive at the post office randomly. We assume that the times between their arrivals are independent and _E+_ -distributed. Then _Sn_ is the time when the _n_ th customer arrives. Hence, under these assumptions, the number of arriving customers until a certain time _T_ > 0 is Poisson distributed with parameter _+T_ . 

We investigate now the sum of two independent **chi-squared distributed** random variables. Recall Definition 1.6.26: A random variable _X_ is _7n_[2][-distributed][if][it][is][A] 2, _[n]_ 2[-] distributed. Hence, Proposition 4.6.11 implies the following result. 

**Proposition 4.6.16.** _Suppose that X is 7n_[2] _[-distributed][and][that][Y][is][7] m_[2] _[-distributed][for] some n_ , _m_ ≥ 1 _. If X and Y are independent, then X_ + _Y is 7n_[2] + _m[-distributed.]_ 

**Proof:** Because of Proposition 4.6.11, the sum _X_ + _Y_ is A2, _n_ 2[+] _[m]_ 2[=] _[ 7] n_[2] + _m_[-distributed. This] proves the assertion. ∎ 

Proposition 4.6.16 has the following important consequence. 

**Proposition 4.6.17.** _Let X_ 1, _. . ._ , _Xn be a sequence of independent_ N (0, 1) _-distributed random variables. Then X_ 1[2][+][⋅⋅⋅][+] _[ X] n_[2] _[is][ 7] n_[2] _[-distributed.]_ 

**Proof:** Proposition 4.1.5 asserts that the random variables _Xj_[2][are] _[ 7]_ 1[2][-distributed. Fur-] thermore, because of Proposition 4.1.9 they are also independent. Thus a successive application of Proposition 4.6.16 proves the assertion. ∎ 

Our next and final aim in this section is to investigate the distribution of the sum of two independent **normally distributed** random variables. Here the following important result is valid. 

**Proposition 4.6.18.** _Let X_ 1 _and X_ 2 _be two independent random variables distributed according to_ N ( _,_ 1, _3_ 1[2][)] _[ and]_[ N][(] _[,]_[2][,] _[ 3]_ 2[2][)] _[. Then X]_[1][ +] _[ X]_[2] _[ is]_[ N][(] _[,]_[1][ +] _[ ,]_[2][,] _[ 3]_ 1[2][+] _[ 3]_ 2[2][)] _[-distributed.]_ 

**Proof:** In a first step we treat a special case, namely _,_ 1 = _,_ 2 = 0 and _3_ 1 = 1. To simplify the notation, set _+_ = _3_ 2. Thus we have to prove the following: if _X_ 1 and _X_ 2 are N (0, 1)and N (0, _+_[2] )-distributed, then _X_ 1 + _X_ 2 is N (0, 1 + _+_[2] )-distributed. 

Let _p_ 0,1 and _p_ 0, _+_ 2 be the corresponding densities introduced in eq. (1.47). Then we have to prove that 

**==> picture [215 x 12] intentionally omitted <==**

**188** 4 Operations on Random Variables 

To verify this start with 

**==> picture [272 x 48] intentionally omitted <==**

We use 

**==> picture [205 x 90] intentionally omitted <==**

with _!_ := (1 + _+_[–2] )[1/2] . Plugging this transformation into eq. (4.36) leads to 

**==> picture [265 x 32] intentionally omitted <==**

Next change the variables by _u_ := _!y_ – _x_ / _!_ , thus, d _y_ = d _u_ / _!_ , and observe that _!+_ = (1 + _+_[2] )[1/2] . Then the right-hand side of eq. (4.37) transforms to 

**==> picture [148 x 32] intentionally omitted <==**

∞ Hereby, we used Proposition 1.6.6 asserting �–∞[e][–] _[u]_[2][/2][ d] _[u]_[=] √2 _0_ . This proves the validity of eq. (4.35). 

In a second step we treat the general case, that is, _X_ 1 is N ( _,_ 1, _3_ 1[2][)-][and] _[X]_[2][is] _N_ ( _,_ 2, _3_ 2[2][)-distributed. Set] 

**==> picture [146 x 22] intentionally omitted <==**

By Proposition 4.2.3, the random variables _Y_ 1 and _Y_ 2 are standard normal and, moreover, because of Proposition 4.1.9, also independent. Thus, the sum _X_ 1 + _X_ 2 may be represented as 

**==> picture [184 x 10] intentionally omitted <==**

where _Z_ = _Y_ 1 + _+Y_ 2 with _+_ = _3_ 2/ _3_ 1. 

**189** 

4.7 Products and Quotients of Random Variables 

An application of the first step shows that _Z_ is N (0, 1 + _+_[2] )-distributed. Hence, Proposition 4.2.3 implies the existence of a standard normally distributed _Z_ 0 such that _Z_ = (1 + _+_[2] )[1/2] _Z_ 0. Summing up, _X_ 1 + _X_ 2 may now be written as 

**==> picture [241 x 15] intentionally omitted <==**

and another application of Proposition 4.2.3 lets us conclude that, as asserted, the sum _X_ 1 + _X_ 2 is N ( _,_ 1 + _,_ 2, _3_ 1[2][+] _[ 3]_ 2[2][)-distributed.] ∎ 

## **4.7 Products and Quotients of Random Variables** 

Let _X_ and _Y_ be two random variables mapping a sample space K into R. Then their product _X_ ⋅ _Y_ and their quotient _X_ / _Y_ (assume _Y_ ( _9_ ) /= 0 for _9_ ∈ K) are defined by 

**==> picture [248 x 24] intentionally omitted <==**

The aim of this section is to investigate the distribution of such products and quotients. We restrict ourselves to continuous _X_ and _Y_ because, later on, we will only deal with products and quotients of those random variables. Furthermore, we omit the proof of the fact that products and fractions are random variables as well. The proofs of these permanent properties are not complicated and follow the ideas used in the proof of Proposition 4.5.1. Thus, our interest are products _X_ ⋅ _Y_ and quotients _X_ / _Y_ for independent _X_ and _Y_ , where, to simplify the computations, we suppose P{ _Y_ > 0} = 1. 

We start with the investigation of **products** of continuous random variables. Thus, let _X_ and _Y_ be two random variables with distribution densities _p_ and _q_ . Since we assumed P{ _Y_ > 0} = 1, we may choose the density _q_ such that _q_ ( _x_ ) = 0 if _x_ ≤ 0. 

**Proposition 4.7.1.** _Let X and Y be two independent random variables possessing the_ ⋅ _stated properties. Then X Y is continuous as well, and its density r may be calculated by_ 

**==> picture [246 x 24] intentionally omitted <==**

**Proof:** For _t_ ∈ R we evaluate P{ _X_ ⋅ _Y_ ≤ _t_ }. To this end fix _t_ ∈ R and set 

**==> picture [144 x 10] intentionally omitted <==**

As in the proof of Proposition 4.5.14, it follows that 

**==> picture [278 x 41] intentionally omitted <==**

**190** 4 Operations on Random Variables 

In the inner integral of eq. (4.39) we change the variables by _x_ := _u y_ , hence d _x_ = _y_ d _u_ . Notice that in the inner integral _y_ is a constant. After this change of variables the right-hand integral in eq. (4.39) becomes[15] 

**==> picture [282 x 35] intentionally omitted <==**

This being valid for all _t_ ∈ R, the function _r_ is a density of _X_ ⋅ _Y_ . ∎ 

**Example 4.7.2.** Let _U_ and _V_ be two independent random variables uniformly distributed on [0, 1]. Which probability distribution does _U_ ⋅ _V_ possess? 

_Answer:_ We have _p_ ( _y_ ) = _q_ ( _y_ ) = 1 if 0 ≤ _y_ ≤ 1, and _p_ ( _y_ ) = _q_ ( _y_ ) = 0 otherwise. Furthermore, 0 ≤ _U_ ⋅ _V_ ≤ 1, hence its density _r_ satisfies _r_ ( _x_ ) = 0 if _x_ ∉ [0, 1]. For _x_ ∈ [0, 1] we apply formula (4.38) and obtain 

**==> picture [270 x 34] intentionally omitted <==**

Consequently, if 0 < _a_ < _b_ ≤ 1, then 

**==> picture [296 x 35] intentionally omitted <==**

In particular, it follows that 

**==> picture [245 x 10] intentionally omitted <==**

Our next objective are **quotients** of random variables _X_ and _Y_ . We denote their densities by _p_ and _q_ , thereby assuming _q_ ( _x_ ) = 0 if _x_ ≤ 0. Then we get 

**Proposition 4.7.3.** _Let X and Y be independent with_ P{ _Y_ > 0} = 1 _. Then their quotient X_ / _Y has the density r given by_ 

**==> picture [134 x 33] intentionally omitted <==**

**Proof:** The proof of Proposition 4.7.3 is quite similar to that of 4.7.1. Therefore, we present only the main steps. Setting 

**==> picture [140 x 10] intentionally omitted <==**

**15** The interchange of the integrals is justified by Proposition A.5.5. Note that _p_ and _q_ are nonnegative. 

**191** 

4.7 Products and Quotients of Random Variables 

we obtain 

**==> picture [278 x 36] intentionally omitted <==**

We change the variables in the inner integral of eq. (4.41) by putting _x_ = _u_ / _y_ . After that we interchange the integrals and arrive at 

**==> picture [100 x 34] intentionally omitted <==**

for all _t_ ∈ R. This proves that _r_ is a density of _X_ / _Y_ . 

∎ 

**Example 4.7.4.** Let _U_ and _V_ be as in Example 4.7.2. We investigate now their quotient _U_ / _V_ . By Proposition 4.7.3 its density _r_ can be computed by 

**==> picture [201 x 35] intentionally omitted <==**

in the case 0 ≤ _x_ ≤ 1. If 1 ≤ _x_ < ∞, then _p_ ( _xy_ ) = 0 if _y_ > 1/ _x_ , and it follows that 

**==> picture [78 x 36] intentionally omitted <==**

for those _x_ . Combining both cases, the density _r_ of _U_ / _V_ may be written as 

**==> picture [100 x 41] intentionally omitted <==**

_Question:_ Does there exist an easy geometric explanation for _r_ ( _x_ ) = 21[in][the][case] 0 ≤ _x_ ≤ 1 ? 

_Answer:_ If _t_ > 0, then 

**==> picture [189 x 11] intentionally omitted <==**

where 

**==> picture [136 x 11] intentionally omitted <==**

If 0 < _t_ ≤ 1, then _At_ is a triangle in [0, 1][2] with area vol2( _At_ ) = 2 _[t]_[. The independence of] _U_ and _V_ implies (cf. Example 3.6.21) that P( _U_ , _V_ ) is the uniform distribution on [0, 1][2] , hence 

**==> picture [191 x 20] intentionally omitted <==**

leading to _r_ ( _t_ ) = _FU_[′] / _V_[(] _[t]_[) =] 2[1][for those] _[ t]_[.] 

**192** 4 Operations on Random Variables 

## **4.7.1 Student’s** _**t**_ **-Distribution** 

Let us use Proposition 4.7.3 to compute the density of a distribution, which plays a crucial role in Mathematical Statistics. 

**Proposition 4.7.5.** _Let X be_ N (0, 1) _-distributed and Y be independent of X and 7n_[2] _[-] distributed for some n_ ≥ 1 _. Define the random variable Z as_ 

**==> picture [264 x 87] intentionally omitted <==**

_Then Z possesses the density r given by_ 

**Proof:** In a first step we determine the density of √ _Y_ with _Y_ distributed according to _7n_[2][. If] _[ t]_[>][ 0, then] 

**==> picture [244 x 37] intentionally omitted <==**

Thus, if _t_ > 0, then the density _q_ of ~~√~~ _Y_ equals 

**==> picture [257 x 53] intentionally omitted <==**

Of course, we have _q_ ( _t_ ) = 0 if _t_ ≤ 0. 

In a second step we determine the density ˜ _r_ of _Z_[˜] = _Z_ / ~~[√]~~ _n_ = _X_ / ~~√~~ _Y_ . An application 1 of Proposition 4.7.3 for _p_ ( _x_ ) = ~~√~~ 2 _0_[e][–] _[x]_[/2][ and] _[ q]_[ given in eq. (4.43) leads to] 

**==> picture [283 x 72] intentionally omitted <==**

Change the variables in the last integral by _v_ = _y_ 2[2][(1 +] _[x]_[2][).][Then] _[y]_[=] (1+ ~~√~~ _x_[2] 2) _v_[1/2][and,] 1 consequently, d _y_ = ~~√~~ 2 _[v]_[–1/2][ (1 +] _[ x]_[2][)][–1/2][ d] _[v]_[. Inserting this into eq. (4.44) shows that] 

**193** 

4.7 Products and Quotients of Random Variables 

**==> picture [256 x 65] intentionally omitted <==**

In a third step, we finally obtain the density _r_ of _Z_ . Since _Z_ = ~~[√]~~ _n Z_[˜] , formula (4.3) applies with _b_ = 0 and _a_ =[√] _n_ . Thus, by eq. (4.45) for ˜ _r_ , as asserted, 

**==> picture [277 x 29] intentionally omitted <==**

**Definition 4.7.6.** The probability measure on (R, B(R)) with density _r_ , given by eq. (4.42), is called **tn** - **distribution** or **Student’s t-distribution** with _n_ degrees of freedom. A random variable _Z_ is said to be **tn-distributed** or **t-distributed** with _n_ degrees of freedom, provided its probability distribution is a _tn_ -distribution, that ~~is, for~~ ~~_a_ <~~ ~~_b_~~ 

**==> picture [202 x 35] intentionally omitted <==**

**Remark 4.7.7.** The _t_ 1-distribution coincides with the Cauchy distribution introduced in 1.6.33. Observe that A(1/2) =[√] _0_ and A(1) = 1. 

In view of Definition 4.7.6, we may now formulate Proposition 4.7.5 as follows. 

**Proposition 4.7.8.** _If X and Y are independent and_ N (0, 1) _- and 7n_[2] _[distributed,][then] X_ ~~√~~ _Y_ / _n[is t][n][-distributed.]_ 

Proposition 4.6.17 leads still to another version of Proposition 4.7.5: 

**Proposition 4.7.9.** _If X_ , _X_ 1, _. . ._ , _Xn are independent_ N (0, 1) _-distributed, then_ 

**==> picture [47 x 31] intentionally omitted <==**

_is tn-distributed._ 

**194** 4 Operations on Random Variables 

**Corollary 4.7.10.** _If X and Y are independent and_ N (0, 1) _-distributed, then X_ /| _Y_ | _possesses a Cauchy distribution._ 

**Proof:** An application of Proposition 4.7.9 with _n_ = 1 and _X_ 1 = _Y_ implies that _X_ /| _Y_ | is _t_ 1-distributed. We saw in Remark 4.7.7 the _t_ 1 and the Cauchy distribution coincide, thus, _X_ /| _Y_ | is also Cauchy distributed. ∎ 

## **4.7.2** _**F**_ **-Distribution** 

We present now another important class of probability measures or probability distributions playing a central role in Mathematical Statistics. 

**Proposition 4.7.11.** _For two natural numbers m and n let X and Y be independent and 7m_[2] _[- and][ 7] n_[2] _[-distributed. Then Z]_[:=] _[X] Y_[/] / _[m] n[has the distribution density r defined as]_ 

**==> picture [271 x 35] intentionally omitted <==**

˜ **Proof:** We first evaluate the density _r_ of _Z_[˜] = _X_ / _Y_ . To this end we apply Proposition 4.7.3 with functions _p_ and _q_ given by 

**==> picture [265 x 22] intentionally omitted <==**

whenever _x_ , _y_ > 0. Then we get 

**==> picture [295 x 71] intentionally omitted <==**

2 We replace in eq. (4.47) the variable _y_ by _u_ = _y_ (1+ _x_ )/2, thus, d _y_ = 1+ _x_[d] _[u]_[. Inserting this] into eq. (4.47), the last expression transforms to 

**==> picture [195 x 64] intentionally omitted <==**

**195** 

4.7 Products and Quotients of Random Variables 

Because of _Z_ = _[n] m_[⋅] _[Z]_[˜][, we obtain the density] _[ r]_[ of] _[ Z]_[ by Proposition 1.7.17. Indeed, then] 

**==> picture [231 x 27] intentionally omitted <==**

as asserted. ∎ 

**Remark 4.7.12.** Using relation (1.59) between the beta and the gamma functions, the density _r_ of _Z_ may also be written as 

**==> picture [170 x 27] intentionally omitted <==**

**Definition 4.7.13.** The probability measure on (R, B(R)) with density _r_ defined by eq. (4.46) is called **Fisher–Snecedor distribution** or **F-distribution** (with _m_ and _n_ degrees of freedom). 

A random variable _Z_ is **F-distributed** (with _m_ and _n_ degrees of freedom), provided its probability distribution is an _F_ -distribution. Equivalently, if 0 ≤ _a_ < _b_ , ~~then~~ 

**==> picture [238 x 35] intentionally omitted <==**

The random variable _Z_ is also said to be **Fm** , **n-distributed** . 

With this notation, Proposition 4.7.11 may now be formulated as follows: 

**Proposition 4.7.14.** _If two independent random variables X and Y are 7m_[2] _[-][and][7] n_[2] _distributed, then[X] Y_[/] / _[m] n[is F][m]_[,] _[n][-distributed.]_ 

Finally, Proposition 4.6.17 implies the following version of the previous result. 

**Proposition 4.7.15.** _Let X_ 1, _. . ._ , _Xm_ , _Y_ 1, _. . ._ , _Yn be independent_ N (0, 1) _-distributed. Then_ 

**==> picture [43 x 28] intentionally omitted <==**

_is Fm_ , _n-distributed._ 

**Corollary 4.7.16.** _If a random variable Z is Fm_ , _n-distributed, then_ 1/ _Z possesses an Fn_ , _m distribution._ 

**Proof:** This is an immediate consequence of Proposition 4.7.11. 

∎ 

**196** 4 Operations on Random Variables 

## **4.8 Problems** 

**Problem 4.1.** Let _U_ be uniformly distributed on [0, 1]. Which distributions do the following random variables possess 

**==> picture [214 x 21] intentionally omitted <==**

**Problem 4.2 (Generating functions)** . Let _X_ be a random variable with values in N0. For _k_ ∈ N0 let _pk_ = P{ _X_ = _k_ }. Then its **generating function** _>X_ is defined by 

**==> picture [70 x 28] intentionally omitted <==**

1. Show that _>X_ ( _t_ ) exists if | _t_ | ≤ 1. 

2. Let _X_ and _Y_ be two independent random variables with values in N0. Prove that then 

**==> picture [65 x 8] intentionally omitted <==**

3. Compute _>X_ in each of the following cases: 

   - (a) _X_ is uniformly distributed on {1, _. . ._ , _N_ } for some _N_ ≥ 1. 

   - (b) _X_ is _Bn_ , _p_ -distributed for some _n_ ≥ 1 and _p_ ∈ [0, 1]. 

   - (c) _X_ is Pois _+_ -distributed for some _+_ > 0. 

   - (d) _X_ is _Gp_ -distributed for a certain 0 < _p_ < 1. 

   - (e) _X_ is _B_[–] _n_ , _p_[-distributed.] 

**Problem 4.3.** Roll two dice simultaneously. Let _X_ be result of the first die and _Y_ that of the second one. Is it possible to falsify these two dice in such a way so that _X_ + _Y_ is uniformly distributed on {2, _. . ._ , 12}? It is not assumed that both dice are falsified in the same way. 

_Hint:_ One possible way to answer this question is as follows: investigate the generating functions of _X_ and _Y_ and compare their product with the generating function of the uniform distribution on {2, _. . ._ , 12}. 

**Problem 4.4.** Let _X_ 1, _. . ._ , _Xn_ be a sequence of independent identically distributed random variables with common distribution function _F_ and distribution density _p_ , that is, 

**==> picture [176 x 34] intentionally omitted <==**

4.8 Problems **197** 

Define random variables _X_ ∗ and _X_[∗] by 

**==> picture [215 x 10] intentionally omitted <==**

1. Determine the distribution functions and densities of _X_ ∗ and _X_[∗] . 

2. Describe the distribution of the random variable _X_ ∗ in the case that the _Xj_ s are exponentially distributed with parameter _+_ > 0. 

3. Suppose now the _Xj_ s are uniformly distributed on [0, 1]. Describe the distribution of _X_ ∗ and _X_[∗] in this case. 

**Problem 4.5.** Find a function _f_ from (0, 1) to R such that 

**==> picture [126 x 20] intentionally omitted <==**

for _U_ uniformly distributed on [0, 1]. 

**Problem 4.6.** Let _U_ be uniform distributed on [0, 1]. Find functions _f_ and _g_ such that _X_ = _f_ ( _U_ ) and _Y_ = _g_ ( _U_ ) have the distribution densities _p_ and _q_ with 

**==> picture [253 x 40] intentionally omitted <==**

**Problem 4.7.** Let _X_ and _Y_ be independent random variables with 

**==> picture [166 x 20] intentionally omitted <==**

How is _X_ + _Y_ distributed? 

**Problem 4.8.** The number of customers visiting a shop per day is Poisson distributed with parameter _+_ > 0. The probability that a single customer buys something equals _p_ for a given 0 ≤ _p_ ≤ 1. Let _X_ be the number of customers per day buying some goods. Determine the distribution of _X_ . 

_Remark:_ We assume that the decision whether or not a single customer buys something is independent of the number of daily visitors. 

A different way to formulate the above question is as follows: let _X_ 0, _X_ 1, _. . ._ be independent random variables with P{ _X_ 0 = 0} = 1, 

**==> picture [214 x 11] intentionally omitted <==**

**198** 4 Operations on Random Variables 

for a certain _p_ ∈ [0, 1]. Furthermore, let _Y_ be a Poisson-distributed random variable with parameter _+_ > 0, independent of the _Xj_ . Determine the distribution of 

**==> picture [48 x 31] intentionally omitted <==**

_Hint:_ Use the “infinite” version of the law of total probability as stated in Problem 2.4. 

**Problem 4.9.** Suppose _X_ and _Y_ are independent and exponentially distributed with parameter _+_ > 0. Find the distribution densities of _X_ – _Y_ and _X_ / _Y_ . 

**Problem 4.10.** Two random variables _U_ and _V_ are independent and uniformly distributed on [0, 1]. Given _n_ ∈ N, find the distribution density of _U_ + _n V_ . 

**Problem 4.11.** Let _X_ and _Y_ be independent random variable distributed according to Pois _+_ and Pois _,_ , respectively. Given _n_ ∈ N0 and some _k_ ∈ {0, _. . ._ , _n_ }, prove 

**==> picture [242 x 26] intentionally omitted <==**

_+_ with _p_ = _+_ + _,_[.] 

_Reformulation of the preceding problem:_ An owner of two stores, say store _A_ and store _B_ , observes that the number of customers in each of these stores is independent and Pois _+_ and Pois _,_ distributed. One day he was told that there were _n_ customers in both stores together. What is the probability that _k_ of the _n_ customers were in store _A_ , hence _n_ – _k_ in store _B_ ? 

**Problem 4.12.** Let _X_ and _Y_ be independent standard normal variables. Show that _X_ / _Y_ is Cauchy distributed. 

_Hint:_ Use Corollary 4.7.10 and the fact that the vectors ( _X_ , _Y_ ), (– _X_ , _Y_ ), ( _X_ , – _Y_ ), and (– _X_ , – _Y_ ) are identically distributed. Note that the probability distribution of each of these two-dimensional vectors is the (two-dimensional) standard normal distribution. 

**Problem 4.13.** Let _X_ and _Y_ be independent _Gp_ -distributed. Find the probability distribution of _X_ – _Y_ . 

_Hint:_ Compare Example 4.5.5. There we evaluated the distribution of _X_ – _Y_ if _p_ = 2[1][.] 

**Problem 4.14.** Let _U_ and _V_ be as in Example 4.7.2. Find an analytic (or geometric) explanation for 

**==> picture [142 x 10] intentionally omitted <==**

proved in (4.40). 

_Hint:_ Use that the vector ( _U_ , _V_ ) is uniformly distributed on [0, 1][2] . 

4.8 Problems **199** 

**Problem 4.15.** Suppose _X_ is a random variable with values in ( _a_ , _b_ ) ⊆ R and with density _p_ . Let _f_ from ( _a_ , _b_ ) → R be (strictly) monotone and differentiable. Give a formula for _q_ , the density of _f_ ( _X_ ). 

_Hint:_ Investigate the cases of decreasing and increasing functions _f_ separately. Use this formula to evaluate the density of e _[X]_ and of e[–] _[X]_ for a N (0, 1)distributed _X_ . 

## **5 Expected Value, Variance, and Covariance** 

## **5.1 Expected Value** 

## **5.1.1 Expected Value of Discrete Random Variables** 

What is an expected value (also called mean value or expectation) of a random variable? How is it defined? Which property of the random variable does it describe and how it can be computed? Does every random variable possess an expected value? To approach the solution of these questions, let us start with an example. 

**Example 5.1.1.** Suppose _N_ students attend a certain exam. The number of possible points is 100. Given _j_ = 0, 1, _. . ._ , 100, let _nj_ be the number of students who achieved _j_ points. Now choose randomly, according to the uniform distribution (a single student is chosen with probability 1/ _N_ ), one student. Name him or her _9_ , and define _X_ ( _9_ ) as the number of points that the chosen student achieved. Then _X_ is a random variable with values in _D_ = {0, 1, _. . ._ , 100}. How is _X_ distributed? Since _X_ has values in _D_ , its distribution is described by the probabilities 

**==> picture [251 x 19] intentionally omitted <==**

As expected value of _X_ we take the average number _A_ of points in this exam. How is _A_ evaluated? The easiest way to do this is 

**==> picture [152 x 31] intentionally omitted <==**

where the _pj_ s are defined by eq. (5.1). If we write E _X_ for the expected value (or mean value) of _X_ , and if we assume that this value coincides with _A_ , then the preceding equation says 

**==> picture [187 x 31] intentionally omitted <==**

where the _xj_ = _j_ , _j_ = 0, _. . ._ , 100 denote the possible values of _X_ . 

In view of this example, the following definition for the expected value of a discrete random variable _X_ looks feasible. Suppose _X_ has values in _D_ = { _x_ 1, _x_ 2, _. . ._ }, and let _pj_ = P{ _X_ = _xj_ }, _j_ = 1, 2, _. . ._ . Then the expected value E _X_ of _X_ is given by 

**==> picture [239 x 29] intentionally omitted <==**

5.1 Expected Value **201** 

Unfortunately, the sum in eq. (5.2) does not always exist. In order to overcome this difficulty, let us recall some basic facts about infinite series of real numbers. 

A sequence ( _!j_ ) _j_ ≥1 of real numbers is called **summable** , provided its sequence of partial sums ( _sn_ ) _n_ ≥1 with _sn_ =[�] _[n] j_ =1 _[!][j]_[ converges in][ R][. Then one defines] 

**==> picture [66 x 29] intentionally omitted <==**

If the sequence of partial sums diverges, nevertheless, in some cases we may assign to the infinite series a limit. If either lim _n_ →∞ _sn_ = –∞ or lim _n_ →∞ _sn_ = ∞, then we write ∞ � _j_ =1 _[!][j]_[=][–][∞][or][ �][∞] _j_ =1 _[!][j]_[=][∞][, respectively. In particular, if] _[ !][j]_[≥][0 for] _[ j]_[∈][N][, then the] sequence of partial sums is nondecreasing, which implies that only two different cases may occur: Either[�][∞] _j_ =1 _[!][j]_[< ∞][(in this case the sequence is summable) or][ �][∞] _j_ =1 _[!][j]_[=][ ∞][.] Let ( _!j_ ) _j_ ≥1 be an arbitrary sequence of real numbers. If[�][∞] _j_ =1[|] _[!][j]_[|][<][∞][,][then][it][is] called **absolutely summable** . Note that each absolutely summable sequence is summable. This is a direct consequence of Cauchy’s convergence criterion. The converse implication is wrong, as can be seen by considering ((–1) _[n]_ / _n_ ) _n_ ≥1. 

Now we are prepared to define the expected value of a non-negative random variable. 

**Definition 5.1.2.** Let _X_ be a discrete random variable with values in { _x_ 1, _x_ 2, _. . ._ } for some _xj_ ≥ 0. Equivalently, the random variable _X_ is discrete with _X_ ≥ 0. Then the **expected value** of _X_ is defined by 

**==> picture [210 x 29] intentionally omitted <==**

**Remark 5.1.3.** Since _xj_ P{ _X_ = _xj_ } ≥ 0 for non-negative _X_ , for those random variables the sum in eq. (5.3) is always well-defined, but may be infinite. That is, each nonnegative discrete random variable _X_ possesses an expected value E _X_ ∈ [0, ∞]. 

Let us now turn to the case of arbitrary (not necessarily non-negative) random variables. The next example shows which problems may arise. 

**Example 5.1.4.** We consider the probability measure introduced in Example 1.3.6 and choose a random variable _X_ with values in Z distributed according to the probability measure in this example. In other words, 

**==> picture [127 x 21] intentionally omitted <==**

**202** 5 Expected Value, Variance, and Covariance 

If we try to evaluate the expected value of _X_ by formula (5.2), then this leads to the undetermined expression 

**==> picture [253 x 67] intentionally omitted <==**

To exclude phenomenons as in Example 5.1.4, we suppose that a random variable has to meet the following condition. 

**Definition 5.1.5.** Let _X_ be discrete with values in { _x_ 1, _x_ 2, _. . ._ } ⊂ R. Then the expected value of _X_ **exists** , provided that 

**==> picture [224 x 29] intentionally omitted <==**

We mentioned above that an absolutely summable sequence is summable. Hence, under assumption (5.4), the sum in the subsequent definition is a well-defined real number. 

**Definition 5.1.6.** Let _X_ be a discrete random variable satisfying E| _X_ | < ∞. Then its **expected value** is defined as 

**==> picture [88 x 29] intentionally omitted <==**

As before, _x_ 1, _x_ 2, _. . ._ are the possible values of _X_ . 

**Example 5.1.7.** We start with an easy example that demonstrates how to compute the expected value in concrete cases. If the distribution of a random variable _X_ is defined as P{ _X_ = –1} = 1/6, P{ _X_ = 0} = 1/8, P{ _X_ = 1} = 3/8, and P{ _X_ = 2} = 1/3, then its expected value equals 

**==> picture [248 x 33] intentionally omitted <==**

**203** 

5.1 Expected Value 

**Example 5.1.8.** The next example shows that E _X_ = ∞ may occur even for quite natural random variables. Thus, let us come back to the model presented in Example 1.4.39. There we developed a strategy how to win always one dollar in a series of games. The basic idea was, after losing a game, next time one doubles the amount in the pool. As in Example 1.4.39, let _X_ ( _k_ ) be the amount of money needed when winning for the first time in game _k_ . We obtained 

**==> picture [167 x 12] intentionally omitted <==**

Recall that 0 < _p_ < 1 is the probability to win a single game. We ask for the expected value of money needed to apply this strategy. It follows 

**==> picture [283 x 27] intentionally omitted <==**

If the game is fair, that is, if _p_ = 1/2, then this leads to 

**==> picture [88 x 28] intentionally omitted <==**

because of (2 _[k]_ – 1)/2 _[k]_ → 1 as _k_ →∞. This yields E _X_ = ∞ for all[1] _p_ ≤ 1/2. 

Let us sum up: if _p_ ≤ 1/2 (which is the case in all provided games), the obtained result tells us that the average amount of money needed, to use this strategy, is arbitrarily large. The owners of gambling casinos know this strategy as well. Therefore, they limit the possible amount of money in the pool. For example, if the largest possible stakes is N dollars, then the strategy breaks down as soon as one loses _n_ games for some _n_ with 2 _[n]_ > _N_ . And, as our calculations show, on average this always happens. 

**Remark 5.1.9.** If _p_ > 1/2, then the average amount of money needed is finite, and it can be calculated by 

**==> picture [242 x 55] intentionally omitted <==**

## **5.1.2 Expected Value of Certain Discrete Random Variables** 

The aim of this section is to compute the expected value of the most interesting discrete random variables. We start with uniformly distributed ones. 

**1** If _p_ ≤ 1/2 then 1 – _p_ ≥ 1/2, hence the sum in eq. (5.5) becomes bigger and, therefore, it also diverges. 

**204** 5 Expected Value, Variance, and Covariance 

**Proposition 5.1.10.** _Let X be uniformly distributed on the set_ { _x_ 1, _. . ._ , _xN_ } _of real numbers. Then it follows that_ 

**==> picture [205 x 31] intentionally omitted <==**

_That is,_ E _X is the arithmetic mean of the xjs._ 

**Proof:** This is an immediate consequence of P{ _X_ = _xj_ } = 1/ _N_ , implying 

**==> picture [244 x 31] intentionally omitted <==**

**Remark 5.1.11.** For general discrete random variables _X_ with values _x_ 1, _x_ 2, _. . ._ , their expected value E _X_ may be regarded as a weighted (the weights are the _pj_ s) mean of the _xj_ s. 

**Example 5.1.12.** Let _X_ be uniformly distributed on {1, _. . ._ , 6}. Then _X_ is a model for rolling a fair die. Its expected value is, as is well known, 

**==> picture [114 x 21] intentionally omitted <==**

Next we determine the expected value of a binomial distributed random variable. 

**Proposition 5.1.13.** _Let X be binomial distributed with parameters n and p. Then we get_ 

**==> picture [194 x 10] intentionally omitted <==**

**Proof:** The possible values of _X_ are 0, _. . ._ , _n_ . Thus, it follows that 

**==> picture [188 x 95] intentionally omitted <==**

5.1 Expected Value **205** 

Shifting the index from _k_ – 1 to _k_ in the last sum implies 

**==> picture [162 x 82] intentionally omitted <==**

This completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

**Remark 5.1.14.** The previous result tells us the following: if we perform _n_ independent trials of an experiment with success probability _p_ , then on the average we will observe _np_ times success. 

**Example 5.1.15.** One kilogram of a radioactive material consists of _N_ atoms. The atoms decay independently of each other and, moreover, the lifetime of each of the atoms is exponentially distributed with some parameter _+_ > 0. We ask for the time _T_ 0 > 0, at which, on the average, half of the atoms are decayed. _T_ 0 is usually called radioactive half-life. 

_Answer:_ If _T_ > 0, then the probability that a single atom decays before time _T_ is given by 

**==> picture [105 x 12] intentionally omitted <==**

Since the atoms decay independently, the number of atoms decaying before time _T_ is _BN_ , _p_ ( _T_ )-distributed. Therefore, by Proposition 5.1.13, the expected value of decayed atoms equals _N_ ⋅ _p_ ( _T_ ) = _N_ (1 – e _[+][T]_ ). Hence, _T_ 0 has to satisfy 

**==> picture [73 x 21] intentionally omitted <==**

leading to _T_ 0 = ln 2/ _+_ . Conversely, if we know _T_ 0 and want to determine _+_ , then _+_ = ln 2/ _T_ 0. Consequently, the probability that a single atom decays before time _T_ > 0 can also be described by 

**==> picture [151 x 12] intentionally omitted <==**

Next, we determine the expected value of _Poisson distributed_ random variables. 

**Proposition 5.1.16.** _For some +_ > 0 _, let X be distributed according to_ Pois _+. Then it follows that_ E _X_ = _+._ 

**206** 5 Expected Value, Variance, and Covariance 

**Proof:** The possible values of _X_ are 0, 1, _. . ._ . Hence, the expected value is given by 

**==> picture [223 x 28] intentionally omitted <==**

which transforms by a shift of the index to 

**==> picture [124 x 28] intentionally omitted <==**

This proves the assertion. 

∎ 

_Interpretation:_ Proposition 5.1.16 explains the role of the parameter _+_ in the definition of the Poisson distribution. Whenever certain numbers are Poisson distributed, then _+_ > 0 is the average of the observed values. For example, if the number of accidents per week is known to be Pois _+_ -distributed, then the parameter _+_ is determined by the average number of accidents per week in the past. Or, as we already mentioned in Example 4.6.6, the number of raisins in a piece of _1_ pounds of dough is Pois _+1_ -distributed, where _+_ is the proportion of raisins per pound dough, hence _+1_ is the average number of raisins per _1_ pounds. 

**Example 5.1.17.** Let us once more take a look at Example 4.6.15. There we considered light bulbs with _E+_ -distributed lifetime. Every time a bulb burned out, we replaced it by a new one of the same type. It turned out that the number of necessary replacements until time _T_ > 0 was Pois _+T_ -distributed. Consequently, by Proposition 5.1.16, on average, until time _T_ we have to change the light bulbs _+ T_ times. 

Finally, we compute the expected value of a negative binomial distributed random variable. According to Definition 1.4.41, a random variable _X_ is _B_[–] _n_ , _p_[-distributed if] 

**==> picture [202 x 24] intentionally omitted <==**

or, equivalently, if 

**==> picture [267 x 24] intentionally omitted <==**

**Proposition 5.1.18.** _Suppose X is B_[–] _n_ , _p[-distributed for some n]_[ ≥][1] _[ and p]_[ ∈][(0, 1)] _[. Then]_ 

**==> picture [36 x 21] intentionally omitted <==**

5.1 Expected Value **207** 

**Proof:** Using eq. (5.8), the expected value of _X_ is computed as 

**==> picture [281 x 60] intentionally omitted <==**

To evaluate the two sums in eq. (5.9) we use Proposition A.5.2, which asserts 

**==> picture [218 x 28] intentionally omitted <==**

for | _x_ | < 1. Applying this with _x_ = _p_ – 1 (recall 0 < _p_ < 1), 

**==> picture [268 x 27] intentionally omitted <==**

Next we differentiate eq. (5.10) with respect to _x_ and obtain 

**==> picture [114 x 27] intentionally omitted <==**

which, multiplying both sides by _x_ , gives 

**==> picture [227 x 28] intentionally omitted <==**

Letting _x_ = _p_ – 1 in eq. (5.12), the first sum in eq. (5.9) becomes 

**==> picture [282 x 28] intentionally omitted <==**

Finally, we combine eqs. (5.9), (5.11), and (5.13) and obtain 

**==> picture [89 x 24] intentionally omitted <==**

as claimed. 

**==> picture [7 x 6] intentionally omitted <==**

**Remark 5.1.19.** Proposition 5.1.18 asserts that on average the _n_ th success occurs in trial _n_ / _p_ . For example, rolling a die, on average, the first appearance of number “6” will be in trial 6, the second in trial 12, and so on. 

**208** 5 Expected Value, Variance, and Covariance 

**Corollary 5.1.20.** _If X is geometric distributed with parameter p, then_ 

**==> picture [192 x 23] intentionally omitted <==**

**Proof:** Recall that _Gp_ = _B_[–] 1, _p_[, hence] _[ X]_[is] _[ B]_[–] 1, _p_[-distributed, and][ E] _[X]_[=] _p_[1][by Proposition] 5.1.18. ∎ 

**Alternative proof of Corollary 5.1.20:** Suppose _X_ is _Gp_ -distributed. Then we write 

**==> picture [177 x 75] intentionally omitted <==**

Solving this equation with respect to E _X_ proves eq. (5.14) as asserted. Observe that this alternative proof is based upon the knowledge of E _X_ < ∞. Otherwise, we could not solve the equation with respect to E _X_ . But, because of 0 < _p_ < 1, this fact is an easy consequence of 

**==> picture [112 x 28] intentionally omitted <==**

## **5.1.3 Expected Value of Continuous Random Variables** 

Let _X_ be a continuous random variable with distribution density _p_ , that is, if _t_ ∈ R, then 

**==> picture [88 x 34] intentionally omitted <==**

E _X_ in this case? 

To answer this question, let us present formula (5.3) in an equivalent way. Suppose _X_ maps K into a set _D_ ⊂ R, which is either finite or countably infinite. Let _p_ : R → [0, 1] be the probability mass function of _X_ introduced in eq. (3.4). Then the expected value of _X_ may also be written as 

**==> picture [66 x 22] intentionally omitted <==**

In this form, the preceding formula suggests that in the continuous case the sum should be replaced by an integral. This can made more precise by approximating 

5.1 Expected Value **209** 

continuous random variables by discrete ones. But this is only a heuristic explanation; for a precise approach, deeper convergence theorems for random variables are needed. Therefore, we do not give more details here, we simply replace sums by integrals. 

Doing so, for continuous random variables the following approach for the definition of E _X_ might be taken. If _p_ : R → [0, ∞) is the distribution density of _X_ , set 

**==> picture [213 x 32] intentionally omitted <==**

However, here we have a similar problem as in the discrete case, namely that the integral in eq. (5.15) need not exist. Therefore, let us give a short digression about the integrability of real functions. 

_b_ Let _f_ : R → R be a function such that for all _a_ < _b_ the integral � _a[f]_[(] _[x]_[)d] _[x]_[is][a] well-defined real number. Then 

**==> picture [235 x 35] intentionally omitted <==**

provided **both** limits on the right-hand side of eq. (5.16) exist. In this case we call _f_ **integrable** (in the Riemann sense) on R. 

If _f_ ( _x_ ) ≥ 0, _x_ ∈ R, then the limit lim _ab_ →→∞–∞ � _ab[f]_[(] _[x]_[) d] _[x]_[ always exists in a generalized] sense, that is, it may be finite (then _f_ is integrable) or infinite, then this is expressed ∞ by �–∞ _[f]_[(] _[x]_[) d] _[x]_[ =][ ∞][.] 

If �–∞∞[|] _[f]_[(] _[x]_[)][|][ d] _[x]_[ < ∞][, then] _[ f]_[is said to be] **[ absolutely integrable]**[, and as in the case] of infinite series, absolutely integrable function are integrable. Note that _x_ ↦ sin _x_ / _x_ is integrable, but not absolutely integrable. 

After this preparation, we come back to the definition of the expected value for continuous random variables. 

**Definition 5.1.21.** Let _X_ be a random variable with distribution density _p_ . If _p_ ( _x_ ) = 0 for _x_ < 0, or, equivalently, P{ _X_ ≥ 0} = 1, then the **expected value** of _X_ is defined by 

**==> picture [203 x 33] intentionally omitted <==**

Observe that under these conditions upon _p_ or _X_ , we have _x p_ ( _x_ ) ≥ 0. Therefore, the integral in eq. (5.17) is always well-defined, but might be infinite. In this case we write E _X_ = ∞. 

**210** 5 Expected Value, Variance, and Covariance 

Let us turn now to the case of R-valued random variables. The following example shows that the integral in eq. (5.15) may not exist, hence, in general, without an additional assumption the expected value cannot be defined by eq. (5.15). 

**Example 5.1.22.** A random variable _X_ is supposed to possess the density (check that this is indeed a density function) 

**==> picture [97 x 29] intentionally omitted <==**

If we try to evaluate E _X_ by virtue of eq. (5.15), then, because of 

**==> picture [259 x 76] intentionally omitted <==**

we observe an undetermined expression. Thus, there is no meaningful way to introduce an expected value for _X_ . 

We enforce the existence of the integral by the following condition. 

**Definition 5.1.23.** Let _X_ be a (real-valued) random variable with distribution density _p_ . We say the expected value of _X_ **exists** , provided _p_ satisfies the following integrability condition[2] : 

**==> picture [219 x 33] intentionally omitted <==**

Condition (5.18) says nothing but that _f_ ( _x_ ) := _x p_ ( _x_ ) is absolutely integrable. Hence, as mentioned above, _f_ is integrable, and the integral in the following definition is well-defined. 

**Definition 5.1.24.** Suppose condition (5.18) is satisfied. Then the **expected value** of _X_ is defined by 

**==> picture [78 x 32] intentionally omitted <==**

**2** At this point it is not clear that the right-hand integral is indeed the expected value of | _X_ |. This will follow later on by Proposition 5.1.36. Nevertheless, we use this notation before giving a proof. 

5.1 Expected Value **211** 

## **5.1.4 Expected Value of Certain Continuous Random Variables** 

We start with computing the expected value of a _uniformly distributed_ (continuous) random variable. 

**Proposition 5.1.25.** _Let X be uniformly distributed on the finite interval I_ = [ _!_ , _"_ ] _. Then_ 

**==> picture [50 x 21] intentionally omitted <==**

_that is, the expected value is the midpoint of the interval I._ 

**Proof:** The distribution density of _X_ is the function _p_ defined as _p_ ( _x_ ) = ( _"_ – _!_ )[–1] if _x_ ∈ _I_ , and _p_ ( _x_ ) = 0 if _x_ ∉ _I_ . Of course, _X_ possesses an expected value,[3] which can be evaluated by 

**==> picture [274 x 36] intentionally omitted <==**

This proves the proposition. 

∎ 

Next we determine the expected value of a _gamma distributed_ random variable. 

**Proposition 5.1.26.** _Suppose X is_ A _!_ , _"-distributed with !_ , _"_ > 0 _. Then its expected value is_ 

**==> picture [40 x 10] intentionally omitted <==**

**Proof:** Because of P{ _X_ ≥ 0} = 1, its expected value is well-defined and computed by 

**==> picture [264 x 71] intentionally omitted <==**

The change of variables _u_ := _x_ / _!_ transforms eq. (5.19) into 

**==> picture [206 x 34] intentionally omitted <==**

where we used eq. (1.48) in the last step. This completes the proof. 

∎ 

**3** | _x_ | _p_ ( _x_ ) is bounded and nonzero only on a finite interval. 

**212** 5 Expected Value, Variance, and Covariance 

**Corollary 5.1.27.** _Let X be E+-distributed for a certain +_ > 0 _. Then_ 

**==> picture [35 x 21] intentionally omitted <==**

**Proof:** Note that _E+_ = A _+_ –1,1. ∎ 

**Example 5.1.28.** The lifetime of a special type of light bulbs is exponentially distributed. Suppose the average lifetime constitutes 100 units of time. This implies _+_ = 1/100, hence, if _X_ describes the lifetime, then 

**==> picture [122 x 12] intentionally omitted <==**

For example, the probability that the light bulb burns longer than 200 time units equals 

**==> picture [172 x 11] intentionally omitted <==**

**Remark 5.1.29.** If we evaluate in the previous example 

**==> picture [124 x 11] intentionally omitted <==**

then we see that in general P{ _X_ ≥ E _X_ } /= 1/2. Thus, in this case, the expected value is different from the **median** of _X_ defined as a real number _M_ satisfying P{ _X_ ≥ _M_ } ≥ 1/2 and P{ _X_ ≤ _M_ } ≥ 1/2. In particular, if _FX_ satisfies the condition of Proposition 4.4.6, then the median is uniquely determined by _M_ = _FX_[–1][(1/2), i.e., by][ P][{] _[X]_[≤] _[M]_[}][=][1/2. It] is easy to see that the above phenomenon appears for all exponentially distributed random variables. Indeed, if _X_ is _E+_ -distributed, then _M_ = ln 2/ _+_ while, as we saw, E _X_ = 1/ _+_ . 

**Corollary 5.1.30.** _If X is 7n_[2] _[-distributed, then]_ 

**==> picture [34 x 8] intentionally omitted <==**

**==> picture [348 x 12] intentionally omitted <==**

Which expected value does a beta distributed random variable possess? The next proposition answers this question. 

**Proposition 5.1.31.** _Let X be_ B _!_ , _"-distributed for certain !_ , _"_ > 0 _. Then_ 

**==> picture [50 x 21] intentionally omitted <==**

5.1 Expected Value **213** 

**Proof:** Using eq. (1.60), by eq. (5.17) we obtain, as asserted, 

**==> picture [273 x 82] intentionally omitted <==**

**Example 5.1.32.** Suppose we choose independently _n_ numbers _x_ 1, _. . ._ , _xn_ uniformly distributed on [0, 1] and order them by their size. Then we get the order statistics 0 ≤ _x_ 1[∗][≤⋅⋅⋅≤] _[x] n_[∗][≤][1. According to Example 3.7.8, if 1][≤] _[k]_[≤] _[n]_[, then the number] _[x] k_[∗][is] B _k_ , _n_ – _k_ +1-distributed. Thus Proposition 5.1.31 implies that the average value of _xk_[∗][, that] is, of the _k_ th largest number, equals 

**==> picture [92 x 23] intentionally omitted <==**

In particular, the expected value of the smallest number is _n_ +11[while that of the largest] one is _n n_ +1[.] 

Does a Cauchy distributed random variable possess an expected value? Here we obtain the following. 

**Proposition 5.1.33.** _If X Cauchy distributed, then_ E _X does not exist._ 

**Proof:** First observe that we may not use Definition 5.17. The distribution density of _X_ is given by _p_ ( _x_ ) = _0_[1][⋅] 1+1 _x_[2][, hence, it does not satisfy] _[ p]_[(] _[x]_[)][=][0 for] _[ x]_[<][0. Consequently,] we have to check whether condition (5.18) is satisfied. Here we get 

**==> picture [253 x 33] intentionally omitted <==**

Thus, E| _X_ | = ∞, that is, _X_ does not possess an expected value. 

**==> picture [7 x 6] intentionally omitted <==**

Finally, we determine the expected value of normally distributed random variables. 

**Proposition 5.1.34.** _If X is_ N ( _,_ , _3_[2] ) _-distributed, then_ 

**==> picture [34 x 9] intentionally omitted <==**

**214** 5 Expected Value, Variance, and Covariance 

**Proof:** First, we check whether the expected value exists. The density of _X_ is given by eq. (1.47), hence 

**==> picture [254 x 109] intentionally omitted <==**

where we used the well-known fact[4] that for all _k_ ∈ N0 

**==> picture [74 x 33] intentionally omitted <==**

The expected value E _X_ is now evaluated in a similar way by 

**==> picture [271 x 108] intentionally omitted <==**

The function _f_ ( _v_ ) := _v_ e[–] _[v]_[2][/2] is odd, that is, _f_ (– _v_ ) = – _f_ ( _v_ ), thus �–∞∞ _[f]_[(] _[v]_[) d] _[v]_[=][0, and the] first integral in eq. (5.20) vanishes. To compute the second integral use Proposition 1.6.6 and obtain 

**==> picture [152 x 32] intentionally omitted <==**

This completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

**Remark 5.1.35.** Proposition 5.1.34 justifies the notation “expected value” for the parameter _,_ in the definition of the probability measure N ( _,_ , _3_[2] ). 

**4** See either [Spi08] or use that for all _k_ ≥ 1 one has sup _u_ >0 _u[k]_ e[–] _[u]_ < ∞. 

**215** 

5.1 Expected Value 

## **5.1.5 Properties of the Expected Value** 

In this section we summarize the main properties of the expected value. They are valid for both discrete and continuous random variables. But, unfortunately, within the framework of this book it is not possible to prove most of them in full generality. To do so one needs an integral (Lebesgue integral) �K _[f]_[d][P][ of functions] _[ f]_[:][K][→][R][ for] some probability space (K, A, P). Then E _X_ = �K _[X]_[d][P][, and all subsequent properties of] _X_ ↦ E _X_ follow from those of the (Lebesgue) integral. 

**Proposition 5.1.36.** _The expected value of random variables owns the following properties:_ 

- (1) _The expected value of X only depends on its probability distribution_ P _X, not on the way how X is defined. That is, if X_ = _[d] Y for two random variables X and Y, then_ E _X_ = E _Y._ 

- (2) _If X is with probability_ 1 _constant, that is, there is some c_ ∈ R _with_ P( _X_ = _c_ ) = 1 _, then_ E _X_ = _c ._ 

- (3) _The expected value is linear: let X and Y be two random variables possessing an expected value and let a_ , _b_ ∈ R _. Then_ E( _aX_ + _bY_ ) _exists as well and, moreover,_ 

E( _aX_ + _bY_ ) = _a_ E _X_ + _b_ E _Y_ . 

- (4) _Suppose X is a discrete random variable with values in x_ 1, _x_ 2, _. . . . Given a function f from_ R _to_ R _, the expected value_ E _f_ ( _X_ ) _exists if and only if_ 

**==> picture [103 x 28] intentionally omitted <==**

_and, moreover, then_ 

**==> picture [218 x 28] intentionally omitted <==**

- (5) _If X is continuous with density p, then for any measurable function f_ : R → R _the expected value_ E _f_ ( _X_ ) _exists if and only if_ 

**==> picture [92 x 32] intentionally omitted <==**

_In this case it follows that_ 

**==> picture [212 x 33] intentionally omitted <==**

**216** 5 Expected Value, Variance, and Covariance 

- (6) _For_ _**independent** X and Y possessing an expected value, the expected value of X_ ⋅ _Y exists as well and, moreover,_ 

E[ _X Y_ ] = E _X_ ⋅ E _Y_ . 

- (7) _Write X_ ≤ _Y provided that X_ ( _9_ ) ≤ _Y_ ( _9_ ) _for all 9_ ∈ K _. If in this sense_ | _X_ | ≤ _Y for some Y with_ E _Y_ < ∞ _, then_ E| _X_ | < ∞ _and, hence,_ E _X exists._ 

- (8) _Suppose_ E _X and_ E _Y exist. Then X_ ≤ _Y implies_ E _X_ ≤ E _Y. In particular, if X_ ≥ 0 _, then_ E _X_ ≥ 0 _._ 

**Proof:** We only prove properties (1), (2), (4), and (8). Some of the other properties are not difficult to verify in the case of discrete random variables, for example, (3), but because the proofs are incomplete, we do not present them here. We refer to [Bil12], [Dur10] or [Kho07] for the proofs of the remaining properties. 

We begin with the proof of (1). If _X_ and _Y_ are identically distributed, then either both are discrete or both are continuous. If they are discrete, and P _X_ ( _D_ ) = 1 for an at _d_ most countably infinite set _D_ , then _X_ = _Y_ implies P _Y_ ( _D_ ) = 1. Moreover, by the same argument P _X_ ({ _x_ }) = P _Y_ ({ _x_ }) for any _x_ ∈ _D_ . Hence, in view of Definition 5.1.2, E _X_ exists if and only if E _Y_ does so. Moreover, if this is valid, then E _X_ = E _Y_ by the same argument. 

In the continuous case we argue as follows. Let _p_ be a density of _X_ . By _X_ = _[d] Y_ it follows that 

**==> picture [196 x 34] intentionally omitted <==**

Thus, _p_ is also a distribution density of _Y_ and, consequently, in view of Definition 5.1.23, the expected value of _X_ exists if and only if this is the case for _Y_ . Moreover, by Definition 5.1.24 we get E _X_ = E _Y_ . 

Next we show that (2) is valid. Thus, suppose P{ _X_ = _c_ } = 1 for some _c_ ∈ R. Then _X_ is discrete with P _X_ ( _D_ ) = 1 where _D_ = { _c_ }, and by Definition 5.1.2 we obtain 

**==> picture [108 x 10] intentionally omitted <==**

as asserted. 

To prove (4) we assume that _X_ has values in _D_ = { _x_ 1, _x_ 2, _. . ._ }. Then _Y_ = _f_ ( _X_ ) maps into _f_ ( _D_ ) = { _y_ 1, _y_ 2, _. . ._ }. Given _j_ ∈ N let _Dj_ = { _xi_ : _f_ ( _xi_ ) = _yj_ }. Thus, 

**==> picture [152 x 25] intentionally omitted <==**

**217** 

5.1 Expected Value 

Consequently, since _Dj_ ∩ _Dj_ ′ = ø if _j_ /= _j_[′] , by[�][∞] _j_ =1 _[D][j]_[=] _[ D]_[ we get] 

**==> picture [241 x 67] intentionally omitted <==**

This proves the first part of (4). The second part follows by exactly the same arguments (replace | _yj_ | by _yj_ ). Therefore, we omit its proof. 

We finally prove (8). To this end we first show the second part, that is, E _X_ ≥ 0 for _X_ ≥ 0. If _X_ is discrete, then _X_ attains values in _D_ , where _D_ consists only of non-negative real numbers. Hence, _xj_ P{ _X_ = _xj_ } ≥ 0, which implies E _X_ ≥ 0. If _X_ is continuous, in view of _X_ ≥ 0, we may choose its density _p_ such that _p_ ( _x_ ) = 0 if _x_ < 0. Then ∞ E _X_ = �0 _[p]_[(] _[x]_[)d] _[x]_[ ≥][0.] 

Suppose now _X_ ≤ _Y_ . Setting _Z_ = _Y_ – _X_ , by the first step follows E _Z_ ≥ 0. But, property (3) implies E _Z_ = E _Y_ – E _X_ , from which we derive E _X_ ≤ E _Y_ as asserted. Note that by assumption E _X_ and E _Y_ are real numbers, so that E _Y_ – E _X_ is not an undetermined expression. ∎ 

**Remark 5.1.37.** Properties (4) and (5) of the previous proposition, applied with _f_ ( _x_ ) = | _x_ |, lead to 

**==> picture [206 x 33] intentionally omitted <==**

as we already stated in conditions (5.4) and (5.18). 

**Corollary 5.1.38.** _If_ E _X exists, then shifting X by ,_ = E _X, it becomes centralized (the expected value is zero)._ 

**Proof:** If _Y_ = _X_ – _,_ , then properties (2) and (3) of Proposition 5.1.36 imply 

**==> picture [154 x 10] intentionally omitted <==**

as asserted. 

∎ 

An important consequence of (8) in Proposition 5.1.36 reads as follows. 

**Corollary 5.1.39.** _If_ E _X exists, then_ 

**==> picture [51 x 9] intentionally omitted <==**

**218** 5 Expected Value, Variance, and Covariance 

**Proof:** For all _9_ ∈ K follows that 

**==> picture [100 x 10] intentionally omitted <==**

that is, we have –| _X_ | ≤ _X_ ≤ | _X_ |. We apply now (3) and (8) of Proposition 5.1.36 and conclude that 

**==> picture [234 x 10] intentionally omitted <==**

Since | _a_ | ≤ _c_ for _a_ , _c_ ∈ R is equivalent to – _c_ ≤ _a_ ≤ _c_ , the desired estimate is a consequence of inequalities (5.23) with _a_ = E _X_ and _c_ = E| _X_ |. ∎ 

We now present some examples that show how Proposition 5.1.36 may be used to evaluate certain expected values. 

**Example 5.1.40.** Suppose we roll _n_ fair dice. Let _Sn_ be the sum of the observed values. What is the expected value of _Sn_ ? 

_Answer:_ If _Xj_ denotes the value of die _j_ , then _X_ 1, _. . ._ , _Xn_ are uniformly distributed on {1, _. . ._ , 6} with E _Xj_ = 7/2 and, moreover, _Sn_ = _X_ 1 + ⋅⋅⋅ + _Xn_ . Thus, property (3) lets us conclude that 

**==> picture [200 x 21] intentionally omitted <==**

**Example 5.1.41.** In Example 4.1.7 we investigated the random walk of a particle on Z. Each time it jumped with probability _p_ either one step to the right or with probability 1 – _p_ one step to the left. _Sn_ denoted the position of the particle after _n_ steps. What is the expected position after _n_ steps? 

_Answer:_ We proved that _Sn_ = 2 _Yn_ – _n_ with a _Bn_ , _p_ -distributed random variable _Yn_ . Proposition 5.1.13 implies E _Yn_ = _np_ , hence the linearity of the expected value leads to 

**==> picture [154 x 10] intentionally omitted <==**

For _p_ = 1/2 we obtain the (not very surprising) result E _Sn_ = 0. 

_Alternative approach:_ If _Xj_ is the size of jump _j_ , then P{ _Xj_ = –1} = 1 – _p_ and P{ _Xj_ = +1} = _p_ . Hence, E _Xj_ = (–1)(1 – _p_ ) + 1 ⋅ _p_ = 2 _p_ – 1, and because of _Sn_ = _X_ 1 + ⋅⋅⋅ + _Xn_ we get E _Sn_ = _n_ E _X_ 1 = _n_ (2 _p_ – 1) as before. 

The next example demonstrates how property (4) of Proposition 5.1.36 may be used. 

**Example 5.1.42.** Let _X_ be Pois _+_ -distributed. Find E _X_[2] . 

_Solution:_ Property (4) of Proposition 5.1.36 implies 

**==> picture [235 x 28] intentionally omitted <==**

5.1 Expected Value **219** 

We shift the index of summation in the right-hand sum by 1 and get 

**==> picture [199 x 28] intentionally omitted <==**

By Proposition 5.1.16, the first sum coincides with _+_ E _X_ = _+_[2] , while the second one gives _+_ Pois _+_ (N0) = _+_ ⋅ 1 = _+_ . Adding both values leads to 

**==> picture [54 x 10] intentionally omitted <==**

The next example rests upon an application of properties (3), (4) and (6) in Proposition 5.1.36. 

**Example 5.1.43.** Compute E _X_[2] for _X_ being _Bn_ , _p_ -distributed. 

_Solution:_ Let _X_ 1, _. . ._ , _Xn_ be independent _B_ 1, _p_ -distributed random variables. Then Corollary 4.6.2 asserts that _X_ = _X_ 1 + ⋅⋅⋅ + _Xn_ is _Bn_ , _p_ -distributed. Therefore, it suffices to evaluate E _X_[2] with _X_ = _X_ 1 + ⋅⋅⋅ + _Xn_ . Thus, property (3) of Proposition 5.1.36 implies 

**==> picture [166 x 29] intentionally omitted <==**

If _i_ /= _j_ , then _Xi_ and _Xj_ are independent, hence property (6) applies and yields 

**==> picture [120 x 12] intentionally omitted <==**

For _i_ = _j_ , property (4) gives 

**==> picture [158 x 14] intentionally omitted <==**

Combining both cases leads to 

**==> picture [272 x 30] intentionally omitted <==**

**Example 5.1.44.** Let _X_ be _Gp_ -distributed. Compute E _X_[2] . _Solution:_ We claim that 

**==> picture [201 x 23] intentionally omitted <==**

To prove this, let us start with 

**==> picture [258 x 28] intentionally omitted <==**

**220** 5 Expected Value, Variance, and Covariance 

We evaluate the right-hand sum by the following approach. If | _x_ | < 1, then 

**==> picture [59 x 28] intentionally omitted <==**

Differentiating both sides of this equation leads to 

**==> picture [83 x 28] intentionally omitted <==**

Next we multiply this equation by _x_ and arrive at 

**==> picture [75 x 28] intentionally omitted <==**

Another time differentiating of both functions on { _x_ ∈ R : | _x_ | < 1} implies 

**==> picture [125 x 27] intentionally omitted <==**

If we use the last equation with _x_ = 1 – _p_ , then by eq. (5.25) 

**==> picture [194 x 24] intentionally omitted <==**

as we claimed in eq. (5.24). 

In the next example we us property (5) of Proposition 5.1.36. 

**Example 5.1.45.** Let _U_ be uniformly distributed on [0, 1]. Which expected value does √ _U_ possess? 

_Solution:_ By property (5) it follows that 

**==> picture [200 x 35] intentionally omitted <==**

Here _p_ = 1[0,1] denotes the distribution density of _U_ . 

**221** 

5.1 Expected Value 

Another approach is as follows. Because of 

**==> picture [144 x 14] intentionally omitted <==**

for 0 ≤ _t_ ≤ 1, the density _q_ of √ _U_ is given by _q_ ( _x_ ) = 2 _x_ , 0 ≤ _x_ ≤ 1, and _q_ ( _x_ ) = 0, otherwise. Thus, 

**==> picture [134 x 35] intentionally omitted <==**

Let us present now an interesting example called **Coupon collector’s problem** . It was first mentioned in 1708 by A. De Moivre. We formulate it in a present-day version. 

**Example 5.1.46.** A company produces cornflakes. Each pack contains a picture. We assume that there are _n_ different pictures and that they are equally likely. That is, when buying a pack, the probability to get a certain fixed picture is 1/ _n_ . How many packs of cornflakes have to be bought on the average before one gets all possible _n_ pictures? 

An equivalent formulation of the problem is as follows. In an urn are _n_ balls numbered from 1 to _n_ . One chooses balls out of the urn with replacement. How many balls have to be chosen on average before one observes all _n_ numbers? 

_Answer:_ Assume we already have _k_ different pictures for some _k_ = 0, 1, _. . ._ , _n_ – 1. Let _Xk_ be the number of necessary purchases to obtain a new picture, that is, to get one which we do not have. Since each pack contains a picture, 

**==> picture [57 x 10] intentionally omitted <==**

If _k_ ≥ 1, then there are still _n_ – _k_ pictures that one does not possess. Hence, _Xk_ is geometric distributed with success probability _pk_ = ( _n_ – _k_ )/ _n_ . If _Sn_ = _X_ 0 + ⋅⋅⋅ + _Xn_ –1, then _Sn_ is the totality of necessary purchases. By Corollary 5.1.20 we obtain 

**==> picture [156 x 22] intentionally omitted <==**

Note that E _X_ 0 = 1, thus the previous formula also holds in this case. Then the linearity of the expected value implies 

**==> picture [203 x 60] intentionally omitted <==**

**222** 5 Expected Value, Variance, and Covariance 

Consequently, on average, one needs _n_[�] _[n] k_ =1 _k_ 1[purchases to obtain a complete collec-] tion of all pictures. 

For example, if _n_ = 50, on average, we have to buy 225 packs, if _n_ = 100, then 519, for _n_ = 200, on average, there are 1176 purchases necessary, if _n_ = 300, then 1885, if _n_ = 400 we have to buy 2628 packs, and, finally, if _n_ = 500 we need to buy 3397 ones. 

1 **Remark 5.1.47.** As _n_ →∞, the harmonic series[�] _[n] k_ =1 _k_[behaves][like][ln] _[ n]_[.][More] precisely (cf. [Lag13] or [Spi08], Problem 12, Chapter 22) 

**==> picture [222 x 30] intentionally omitted <==**

where _#_ denotes Euler’s constant, which is approximately 0.57721. Therefore, for large _n_ , the average number of necessary purchases is approximately _n_ [ln _n_ + _#_ ]. For example, if _n_ = 300, then the approximative value is 1884.29, leading also to 1885 necessary purchases. 

## **5.2 Variance** 

## **5.2.1 Higher Moments of Random Variables** 

**Definition 5.2.1.** Let _n_ ≥ 1 be some integer. A random variable _X_ possesses an ~~**nth moment** , provided that E|~~ ~~_X_ |~~ _[n]_ ~~< ∞. We also say~~ ~~_X_ has a fnite~~ ~~**absolute nth**~~ **moment** . If this is so, then E _X[n]_ exists, and it is called **nth moment** of _X_ . 

**Remark 5.2.2.** Because of | _X_ | _[n]_ = | _X[n]_ |, the assumption E| _X_ | _[n]_ < ∞ implies the existence of the _n_ th moment E _X[n]_ . 

Note that a random variable _X_ has a first moment if and only if the expected value of _X_ exists, cf. conditions (5.4) and (5.18). Moreover, then the first moment coincides with E _X_ . 

**Proposition 5.2.3.** _Let X be either a discrete random variable with values in_ { _x_ 1, _x_ 2, _. . ._ } _and with pj_ = P{ _X_ = _xj_ } _, or let X be continuous with density p. If n_ ≥ 1 _, then_ 

**==> picture [274 x 33] intentionally omitted <==**

5.2 Variance **223** 

_Consequently, X possesses a finite absolute nth moment if and only if either the sum or the integral in eq._ (5.27) _are finite. If this is satisfied, then_ 

**==> picture [176 x 33] intentionally omitted <==**

**Proof:** Apply properties (4) and (5) in Proposition 5.1.36 with _f_ ( _x_ ) = | _x_ | _[n]_ or _f_ ( _x_ ) = _x[n]_ , respectively. ∎ 

**Example 5.2.4.** Let _U_ be uniformly distributed on [0, 1]. Then 

**==> picture [132 x 35] intentionally omitted <==**

For the subsequent investigations, we need the following elementary lemma. 

**Lemma 5.2.5.** _If_ 0 < _!_ < _", then for all x_ ≥ 0 

**==> picture [48 x 10] intentionally omitted <==**

**Proof:** If 0 ≤ _x_ ≤ 1, by _x["]_ ≥ 0 follows that 

**==> picture [62 x 11] intentionally omitted <==**

and the inequality is valid. 

If _x_ > 1, then _!_ < _"_ implies _x[!]_ < _x["]_ , hence also for those _x_ we arrive at 

**==> picture [66 x 11] intentionally omitted <==**

which proves the lemma. 

**==> picture [7 x 6] intentionally omitted <==**

**Proposition 5.2.6.** _Suppose a random variable X has a finite absolute nth moment. Then X possesses all mth moments with m_ < _n._ 

**Proof:** Suppose E| _X_ | _[n]_ < ∞ and choose an _m_ < _n_ . For fixed _9_ ∈ K we apply Lemma 5.2.5 with _!_ = _m_ , _"_ = _n_ and _x_ = | _X_ ( _9_ )|. Doing so, we obtain 

**==> picture [90 x 10] intentionally omitted <==**

and this being true for all _9_ ∈ K implies | _X_ | _[m]_ ≤ | _X_ | _[n]_ + 1. Hence, property (7) of Proposition 5.1.36 yields 

**==> picture [147 x 10] intentionally omitted <==**

**224** 5 Expected Value, Variance, and Covariance 

Consequently, as asserted, _X_ possesses also an absolute _m_ th moment. 

**Remark 5.2.7.** There exist much stronger estimates between different absolute moments of _X_ . For example, Hölder’s inequality asserts that for any 0 < _!_ ≤ _"_ 

**==> picture [96 x 21] intentionally omitted <==**

**==> picture [7 x 6] intentionally omitted <==**

The case _n_ = 2 and _m_ = 1 in Proposition 5.2.6 is of special interest. Here we get the following useful result. 

**Corollary 5.2.8.** _If X possesses a finite second moment, then_ E| _X_ | < ∞ _, that is, its expected value exists._ 

Let us state another important consequence of Proposition 5.2.6. 

**Corollary 5.2.9.** _Suppose X has a finite absolute nth moment. Then for any b_ ∈ R _we also have_ E | _X_ + _b_ | _[n]_ < ∞ _._ 

**Proof:** An application of the binomial theorem (Proposition A.3.7) implies 

**==> picture [174 x 29] intentionally omitted <==**

Hence, using properties (3) and (7) of Proposition 5.1.36, we obtain 

**==> picture [151 x 29] intentionally omitted <==**

Note that Proposition 5.2.6 implies E| _X_ | _[k]_ < ∞ for all _k_ < _n_ . This ends the proof. ∎ 

**Example 5.2.10.** Let _X_ be A _!_ , _"_ -distributed with parameters _!_ , _"_ > 0. Which moments does _X_ possess, and how can they be computed? 

_Answer:_ In view of _X_ ≥ 0 it suffices to investigate E _X[n]_ . For all _n_ ≥ 1 it follows that 

**==> picture [229 x 61] intentionally omitted <==**

In particular, _X_ has moments of any order _n_ ≥ 1. 

**225** 

5.2 Variance 

In the case of an _E+_ -distributed random variable _X_ we have _!_ = 1/ _+_ and _"_ = 1, hence 

**==> picture [44 x 21] intentionally omitted <==**

**Example 5.2.11.** Suppose a random variable is _tn_ -distributed. Which moments does _X_ possess? 

_Answer:_ We already know that a _t_ 1-distributed random variable does not possess a first moment. Recall that _X_ is _t_ 1-distributed if it is Cauchy distributed. And in Proposition 5.1.33 we proved E| _X_ | = ∞ for Cauchy distributed random variables. 

But what can be said if _n_ ≥ 2 ? 

According to Definition 4.7.6, the random variable _X_ has the density _p_ with 

**==> picture [183 x 29] intentionally omitted <==**

If _m_ ∈ N, then 

**==> picture [197 x 32] intentionally omitted <==**

Hence, _X_ has an _m_ th moment, if and only if the integral 

**==> picture [291 x 34] intentionally omitted <==**

**==> picture [243 x 27] intentionally omitted <==**

thus, there are constants 0 < _c_ 1 < _c_ 2 (depending on _n_ , but not on _x_ ) such that 

**==> picture [250 x 27] intentionally omitted <==**

for large _x_ , that is, if _x_ > _x_ 0 for a suitable _x_ 0 ∈ R. 

∞ Recall that �1 _x_[–] _[!]_ d _x_ < ∞ if and only if _!_ > 1. Having this in mind, in view of eq. (5.28) and by the estimates in (5.29) we get E| _X_ | _[m]_ < ∞ if and only if _n_ – _m_ + 1 > 1, that is, if and only if _m_ < _n_ . 

Summing up, a _tn_ -distributed random variable has moments of order 1, _. . ._ , _n_ – 1, but no moments of order greater than or equal _n_ . 

**226** 5 Expected Value, Variance, and Covariance 

Finally, let us investigate the moments of normally distributed random variables. 

**Example 5.2.12.** How do we calculate E _X[n]_ for an N (0, 1)-distributed random variable? 

_Answer:_ Well-known properties of the exponential function imply 

**==> picture [224 x 33] intentionally omitted <==**

for all _n_ ∈ N. Thus, a normally distributed random variable possesses moments of any order. These moments are evaluated by 

**==> picture [182 x 32] intentionally omitted <==**

If _n_ is an odd integer, then _x_ ↦ _x[n]_ e[–] _[x]_[2][/2] is an odd function, hence E _X[n]_ = 0 for these _n_ . Therefore, it suffices to investigate even _n_ = 2 _m_ with _m_ ∈ N. Here we get 

**==> picture [130 x 34] intentionally omitted <==**

which, by the change of variables _y_ := _x_[2] /2, thus _x_ = ~~[√]~~ 2 _y_ with d _x_ = ~~√~~ 12 _[y]_[–1/2][ d] _[y]_[,] transforms into 

**==> picture [198 x 34] intentionally omitted <==**

By A(1/2) =[√] _0_ and an application of eq. (1.48) we finally obtain 

**==> picture [206 x 90] intentionally omitted <==**

## **5.2.2 Variance of Random Variables** 

Let _X_ be a random variable with finite second moment. As we saw in Corollary 5.2.8, then its expected value _,_ := E _X_ exists. Furthermore, letting _b_ = – _,_ , by Corollary 5.2.9, 

5.2 Variance **227** 

we also have E| _X_ – _,_ |[2] < ∞. After this preparation we can introduce the variance of a random variable. 

**Definition 5.2.13.** Let _X_ be a random variable possessing a finite second moment. If _,_ := E _X_ , then its **variance** is defined as 

**==> picture [122 x 12] intentionally omitted <==**

_Interpretation:_ The expected value _,_ of a random variable is its main characteristic. It tells us around which value the observations of _X_ have to be expected. But it does not tell us how far away from _,_ these observations will be on average. Are they concentrated around _,_ or are they widely dispersed? This behavior is described by the variance. It is defined as the average quadratic distance of _X_ to its mean value. If V _X_ is small, then we will observe realizations of _X_ quite near to its mean. Otherwise, if V _X_ is large, then it is very likely to observe values of _X_ far away from its expected value. 

How do we evaluate the variance in concrete cases? We answer this question for discrete and continuous random variables separately. 

**Proposition 5.2.14.** _Let X be a random variable with finite second moment and let ,_ ∈ R _be its expected value. Then it follows that_ 

**==> picture [280 x 33] intentionally omitted <==**

_in the discrete and continuous case, respectively. Hereby, x_ 1, _x_ 2, _. . . are the possible values of X and pj_ = P{ _X_ = _xj_ } _in the discrete case, while p denotes the density of X in the continuous case._ 

**Proof:** The assertion follows directly by an application of properties (4) and (5) of Proposition 5.1.36 to _f_ ( _x_ ) = ( _x_ – _,_ )[2] . ∎ 

Before we present concrete examples, let us state and prove certain properties of the variance, which will simplify the calculations later on. 

**Proposition 5.2.15.** _Assume X and Y are random variables with finite second moment. Then the following are valid._ 

- (i) _We have_ 

**==> picture [200 x 11] intentionally omitted <==**

**228** 5 Expected Value, Variance, and Covariance 

(ii) _If_ P{ _X_ = _c_ } = 1 _for some c_ ∈ R _, then_[5] V _X_ = 0 _._ (iii) _For a_ , _b_ ∈ R _follows that_ 

**==> picture [81 x 11] intentionally omitted <==**

(iv) _In the case of_ _**independent** X and Y one has_ 

**==> picture [88 x 10] intentionally omitted <==**

**Proof:** Let us begin with the proof of (i). With _,_ = E _X_ we obtain 

**==> picture [218 x 28] intentionally omitted <==**

This proves (i). 

To verify (ii) we use property (2) in Proposition 5.1.36. Then _,_ = E _X_ = _c_ , hence P{ _X_ – _,_ = 0} = 1. Another application of property (2) leads to 

**==> picture [78 x 11] intentionally omitted <==**

as asserted. 

Next we prove (iii). If _a_ , _b_ ∈ R, then E( _aX_ + _b_ ) = _a_ E _X_ + _b_ by the linearity of the expected value. Consequently, 

**==> picture [246 x 15] intentionally omitted <==**

Thus (iii) is valid. 

To prove (iv) observe that, if _,_ := E _X_ and _-_ := E _Y_ , then E( _X_ + _Y_ ) = _,_ + _-_ , and hence 

**==> picture [280 x 45] intentionally omitted <==**

By Proposition 4.1.9 the independence of _X_ and _Y_ implies that of _X_ – _,_ and _Y_ – _-_ . Therefore, from property (6) in Proposition 5.1.36 we derive 

**==> picture [283 x 11] intentionally omitted <==**

Plugging this into eq. (5.32) completes the proof of (iv). 

**==> picture [7 x 6] intentionally omitted <==**

> **5** The converse implication is also true. If V _X_ = 0, then _X_ is constant with probability 1. 

5.2 Variance **229** 

## **5.2.3 Variance of Certain Random Variables** 

Our first objective is to describe the variance of a random variable uniformly distributed on a finite set. 

**Proposition 5.2.16.** _If X is uniformly distributed on_ { _x_ 1, _. . ._ , _xN_ } _, then_ 

**==> picture [85 x 31] intentionally omitted <==**

_N where , is given by ,_ = _N_[1] � _j_ =1 _[x][j]_[ .] 

**Proof:** Because of _pj_ = _N_[1][, 1][≤] _[j]_[≤] _[N]_[, this is a direct consequence of eq. (5.30). Recall] that _,_ was computed in eq. (5.6). ∎ 

**Example 5.2.17.** Suppose _X_ is uniformly distributed on {1, _. . ._ , 6}. Then E _X_ = 7/2, and we get 

**==> picture [263 x 52] intentionally omitted <==**

Thus, when rolling a die once, the variance is given by[35] 12[.] 

Now assume that we roll the die _n_ times. Let _X_ 1, _. . ._ , _Xn_ be the results of the single rolls. The _Xj_ s are independent, hence, if _Sn_ = _X_ 1 + ⋅⋅⋅ + _Xn_ denotes the sum of the _n_ trials, then by (iv) in Proposition 5.2.15 it follows that 

**==> picture [199 x 20] intentionally omitted <==**

The next proposition examines the variance of binomial distributed random variables. 

**Proposition 5.2.18.** _If X is Bn_ , _p-distributed, then_ 

**==> picture [206 x 10] intentionally omitted <==**

**Proof:** Let _X_ be _Bn_ , _p_ -distributed. In Example 5.1.44 we found E _X_[2] = _n_[2] _p_[2] + _np_ (1 – _p_ ). Moreover, E _X_ = _np_ by Proposition 5.1.13. Thus, from formula (5.31) we derive 

**==> picture [222 x 11] intentionally omitted <==**

as asserted. 

∎ 

**230** 5 Expected Value, Variance, and Covariance 

**Corollary 5.2.19.** _Binomial distributed random variables have maximal variance (with n fixed) if p_ = 1/2 _._ 

**Proof:** The function _p_ ↦ _np_ (1 – _p_ ) becomes maximal for _p_ = 2[1][. In the extreme cases] _p_ = 0 and _p_ = 1 the variance is zero. ∎ 

Next we determine the variance of Poisson distributed random variables. 

**Proposition 5.2.20.** _Let X be_ Pois _+-distributed for some +_ > 0 _. Then_ 

**==> picture [34 x 8] intentionally omitted <==**

**Proof:** In Example 5.1.42 we computed E _X_[2] = _+_[2] + _+_ . Furthermore, by Proposition 5.1.16 we know that E _X_ = _+_ . Thus, by eq. (5.31) we obtain, as asserted, 

**==> picture [245 x 11] intentionally omitted <==**

Next, we compute the variance of a geometric distributed random variable. 

**Proposition 5.2.21.** _Let X be Gp-distributed for some_ 0 < _p_ < 1 _. Then its variance equals_ 

**==> picture [50 x 22] intentionally omitted <==**

**Proof:** In Example 5.1.44 we found E _X_[2] = 2– _p_[2] _p_[,][and][by][eq.][(5.14)][we][have][E] _[X]_[ =] _p_[1][.] Consequently, formula (5.31) implies 

**==> picture [116 x 26] intentionally omitted <==**

as asserted. 

**==> picture [7 x 6] intentionally omitted <==**

**Corollary 5.2.22.** _If X is B_[–] _n_ , _p[-distributed, then]_ 

**==> picture [51 x 23] intentionally omitted <==**

**Proof:** Let _X_ 1, _. . ._ , _Xn_ be independent _Gp_ -distributed random variables. By Corollary 4.6.9 their sum _X_ := _X_ 1 + ⋅⋅⋅ + _Xn_ is _B_[–] _n_ , _p_[-distributed, hence property (iv) in Proposition] 5.2.15 lets us conclude that 

**==> picture [298 x 22] intentionally omitted <==**

_Interpretation:_ The smaller _p_ becomes the bigger is the variance of a geometrically or negative binomially distributed random variable (for _n_ fixed). This is not surprising, 

5.2 Variance **231** 

because the smaller _p_ is, the larger is the expected value, and the values of _X_ may be very far from 1/ _p_ (success is very unlikely). 

We consider now variances of continuous random variables. Let us begin with uniformly distributed ones. 

**Proposition 5.2.23.** _Let X be uniformly distributed on an interval_ [ _!_ , _"_ ] _. Then it follows that_ 

**==> picture [61 x 22] intentionally omitted <==**

**Proof:** We know by Proposition 5.1.25 that E _X_ = ( _!_ + _"_ )/2. In order to apply formula (5.31), we still have to compute the second moment E _X_[2] . Here we obtain 

**==> picture [198 x 36] intentionally omitted <==**

Consequently, formula (5.31) lets us conclude that 

**==> picture [180 x 76] intentionally omitted <==**

This completes the proof. 

∎ 

In the case of gamma distributed random variables, the following is valid. 

**Proposition 5.2.24.** _If X is_ A _!_ , _"-distributed, then_ 

**==> picture [42 x 12] intentionally omitted <==**

**Proof:** Recall that E _X_ = _!"_ by Proposition 5.1.26. Furthermore, in Example 5.2.10 we evaluated E _X[n]_ for a gamma distributed _X_ . Taking _n_ = 2 implies 

**==> picture [74 x 12] intentionally omitted <==**

and, hence, by eq. (5.31), 

**==> picture [179 x 12] intentionally omitted <==**

as asserted. 

∎ 

**232** 5 Expected Value, Variance, and Covariance 

**Corollary 5.2.25.** _If X is E+-distributed, then_ 

**==> picture [40 x 21] intentionally omitted <==**

**Proof:** Because of _E+_ = A 1 _+_[,1][, this directly follows from Proposition 5.2.24.] 

∎ 

**Corollary 5.2.26.** _For a 7n_[2] _[-distributed X holds]_ 

**==> picture [38 x 7] intentionally omitted <==**

**Proof:** Let us give two alternative proofs of the assertion. The first one uses Proposition 5.2.24 and _7n_[2][=][ A] 2, _[n]_ 2[.] 

The second proof is longer, but maybe more interesting. Let _X_ 1, _. . ._ , _Xn_ be independent N (0, 1)-distributed random variables. Proposition 4.6.17 implies that _X_ 1[2][+][⋅⋅⋅][+] _[X] n_[2][is] _[ 7] n_[2][-distributed, thus property (iv) of Proposition 5.2.15 applies and leads] to 

**==> picture [130 x 12] intentionally omitted <==**

In Example 5.2.12 we evaluated the moments of an N (0, 1)-distributed random variable. In particular, E _X_ 1[2][= 1 and,][ E][(] _[X]_ 1[2][)][2][=][ E] _[X]_ 1[4][= 3!! = 3, hence] 

**==> picture [184 x 12] intentionally omitted <==**

as claimed. 

∎ 

Finally we determine the variance of a normal random variable. 

**Proposition 5.2.27.** _If X is_ N ( _,_ , _3_[2] ) _-distributed, then it follows that_ 

**==> picture [38 x 9] intentionally omitted <==**

**Proof:** Of course, this could be proven by computing the integral 

**==> picture [106 x 32] intentionally omitted <==**

We prefer a different approach that avoids the calculation of integrals. Because of Proposition 4.2.3, the random variable _X_ may be represented as _X_ = _3X_ 0 + _,_ for a standard normal _X_ 0. Applying (iii) in Proposition 5.2.15 gives 

**==> picture [202 x 11] intentionally omitted <==**

**233** 

5.3 Covariance and Correlation 

But E _X_ 0 = 0, and by Example 5.2.12 we have E _X_ 0[2][= 1, thus] 

**==> picture [66 x 9] intentionally omitted <==**

Plugging this into eq. (5.34) proves V _X_ = _3_[2] . 

∎ 

**Remark 5.2.28.** The previous result explains why the parameter _3_[2] of an N ( _,_ , _3_[2] )- distribution is called “variance.” 

## **5.3 Covariance and Correlation** 

## **5.3.1 Covariance** 

Suppose we know or we conjecture that two given random variables _X_ and _Y_ are dependent. The aim of this section is to introduce a quantity that measures their degree of dependence. Such a quantity should tell us whether the random variables are strongly or only weakly dependent. Furthermore, we want to know what kind of dependence we observe. Do larger values of _X_ trigger larger values of _Y_ or is it the other way round? To illustrate these questions let us come back to the experiment presented in Example 2.2.5. 

**Example 5.3.1.** In an urn are _n_ balls labeled with “0” and another _n_ balls labeled with “1.” Choose two balls out of the urn **without** replacement Let _X_ be the number appearing on the first ball and _Y_ that on the second. Then _X_ and _Y_ are dependent (check this), but it is intuitively clear that if _n_ becomes larger, then their dependence diminishes. We ask for a quantity that tells us their degree of dependence. This measure should decrease as _n_ increases and it should tend to zero as _n_ →∞. 

Moreover, if _X_ = 1 occurred, then there remained in the urn more balls with “0” than with “1,” and the probability of the event { _Y_ = 0} increases. Thus, larger values of _X_ make smaller values of _Y_ more likely. 

Before we are able to introduce such a “measure of dependence,” we need some preparation. 

**Proposition 5.3.2.** _If two random variables X and Y possess a finite second moment, then the expected value of their product X Y exists._ 

**Proof:** We use the elementary estimate | _ab_ | ≤ _[a]_[2][+] 2 _[b]_[2] valid for _a_ , _b_ ∈ R. Thus, if _9_ ∈ K, then 

**==> picture [120 x 22] intentionally omitted <==**

**234** 5 Expected Value, Variance, and Covariance 

that is, we have 

**==> picture [208 x 22] intentionally omitted <==**

By assumption 

**==> picture [146 x 25] intentionally omitted <==**

consequently, because of estimate (5.35), property (7) in Proposition 5.1.36 applies and tells us that E| _XY_ | < ∞. Thus, E[ _XY_ ] exists as asserted. ∎ 

How do we compute E[ _XY_ ] for given _X_ and _Y_ ? In Section 4.5 we observed that the distribution of _X_ + _Y_ does not only depend on the distributions of _X_ and _Y_ . We have to know their **joint** distribution, that is, the distribution of the vector ( _X_ , _Y_ ). And the same is true for products and the expected value of the product. 

**Example 5.3.3.** Let us again investigate the random variables _X_ , _Y_ , _X_[′] , and _Y_[′] introduced in Example 3.5.8. Recall that they satisfied 

**==> picture [190 x 93] intentionally omitted <==**

Then P _X_ = P _X_ ′ as well as P _Y_ = P _Y_ ′ , but 

**==> picture [238 x 45] intentionally omitted <==**

This example tells us that we have to know the joint distribution in order to compute E[ _XY_ ]. The knowledge of the marginal distributions does not suffice. 

To evaluate E[ _XY_ ] we need the following two-dimensional generalization of formulas (5.21) and (5.22). 

**Proposition 5.3.4.** _Let X and Y be two random variables and let f_ : R[2] → R _be some function._ 

**235** 

5.3 Covariance and Correlation 

1. _Suppose X and Y are discrete with values in_ { _x_ 1, _x_ 2, _. . ._ } _and in_ { _y_ 1, _y_ 2, _. . ._ } _. Set pij_ = P{ _X_ = _xi_ , _Y_ = _yj_ } _. If_ 

**==> picture [234 x 29] intentionally omitted <==**

_then Ef_ ( _X_ , _Y_ ) _exists and can be computed by_ 

**==> picture [104 x 29] intentionally omitted <==**

2. _Let f_ : R[2] → R _be continuous_[6] _. If p_ : R[2] → R _is the joint density of_ ( _X_ , _Y_ ) _(recall Definition 3.5.15), then_ 

**==> picture [253 x 32] intentionally omitted <==**

_implies the existence of_ E _f_ ( _X_ , _Y_ ) _, which can be evaluated by_ 

**==> picture [239 x 33] intentionally omitted <==**

**Remark 5.3.5.** The previous formulas extend easily to higher dimensions. That is, if ⃗ _X_ = ( _X_ 1, _. . ._ , _Xn_ ) is an _n_ -dimensional random vector with (joint) distribution density _p_ : R _[n]_ → R, then for continuous[7] _f_ : R _[n]_ → R one has 

**==> picture [276 x 22] intentionally omitted <==**

provided the integral exists. The case of discrete _X_ 1, _. . ._ , _Xn_ is treated in a similar way. If _X_[⃗] maps into the finite or uncountably infinite set _D_ ⊂ R _[n]_ , then 

**==> picture [173 x 22] intentionally omitted <==**

> **6** In fact we need only a measurability in the sense of 4.1.1, but this time for functions _f_ from R[2] to R. For our purposes “continuity” of _f_ suffices. 

> **7** cf. the remark for _n_ = 2. 

**236** 5 Expected Value, Variance, and Covariance 

If we apply Proposition 5.3.4 with _f_ : ( _x_ , _y_ ) ↦ _x_ ⋅ _y_ , then we obtain the following formulas for the evaluation of E[ _XY_ ]. Hereby, we assume that conditions (5.36) or (5.37) are satisfied. 

**Corollary 5.3.6.** _In the notation of Proposition 5.3.4 the following are valid:_ 

**==> picture [248 x 32] intentionally omitted <==**

_in the discrete and in the continuous case, respectively._ 

After all these preparations we are now in position to introduce the covariance of two random variables. 

**Definition 5.3.7.** Let _X_ and _Y_ be two random variables with finite second moments. Setting _,_ = E _X_ and _-_ = E _Y_ , the **covariance** of _X_ and _Y_ is defined as 

**==> picture [120 x 10] intentionally omitted <==**

**Remark 5.3.8.** Apply Corollary 5.2.9 and Proposition 5.3.2 to see that the covariance is well-defined for random variables with finite second moment. Furthermore, in view of Proposition 5.3.4, the covariance may be computed as 

**==> picture [130 x 29] intentionally omitted <==**

in the discrete case (recall that _pij_ = P{ _X_ = _xi_ , _Y_ = _yj_ }), and as 

**==> picture [174 x 32] intentionally omitted <==**

in the continuous one. 

**Example 5.3.9.** Let us once more consider the random variables _X_ , _Y_ , _X_[′] , and _Y_[′] in Example 3.5.8 or Example 5.3.3, respectively. Each of the four random variables has the expected value 1/2. Therefore, we obtain 

**==> picture [266 x 50] intentionally omitted <==**

**237** 

5.3 Covariance and Correlation 

while 

**==> picture [262 x 50] intentionally omitted <==**

The following proposition summarizes the main properties of the covariance. 

**Proposition 5.3.10.** _Let X and Y be random variables with finite second moments. Then the following are valid._ 

- (1) Cov( _X_ , _Y_ ) = Cov( _Y_ , _X_ ) . 

- (2) Cov( _X_ , _X_ ) = V _X_ . 

- (3) _The covariance is bilinear, that is, for X_ 1 _, X_ 2 _and real numbers a_ 1 _and a_ 2 

**==> picture [199 x 10] intentionally omitted <==**

_and, analogously,_ 

**==> picture [198 x 10] intentionally omitted <==**

_for random variables Y_ 1, _Y_ 2 _and real numbers b_ 1, _b_ 2 _._ 

- (4) _The covariance may also evaluated by_ 

**==> picture [226 x 10] intentionally omitted <==**

- (5) Cov( _X_ , _Y_ ) = 0 _for independent X and Y._ 

**Proof:** Properties (1) and (2) follow directly from the definition of the covariance. Let us verify (3). Setting _,_ 1 = E _X_ 1 and _,_ 2 = E _X_ 2, the linearity of the expected value implies 

**==> picture [118 x 10] intentionally omitted <==**

Hence, if _-_ = E _Y_ , then 

**==> picture [269 x 42] intentionally omitted <==**

This proves the first part of (3). The second part can be proven in the same way or one uses Cov( _X_ , _Y_ ) = Cov( _Y_ , _X_ ) and the first part of (3). 

**238** 5 Expected Value, Variance, and Covariance 

Next we prove eq. (5.39). With _,_ = E _X_ and _-_ = E _Y_ by 

**==> picture [143 x 10] intentionally omitted <==**

we get that 

**==> picture [246 x 26] intentionally omitted <==**

This proves (4) by the definition of _,_ and _-_ . 

Finally, we verify (5). If _X_ and _Y_ are independent, then by Proposition 4.1.9 this is also true for _X_ – _,_ and _Y_ – _-_ . Thus, property (6) of Proposition 5.1.36 applies and leads to 

**==> picture [296 x 13] intentionally omitted <==**

Therefore, the proof is completed. 

**==> picture [7 x 6] intentionally omitted <==**

**Remark 5.3.11.** Quite often the computation of Cov( _X_ , _Y_ ) can be simplified by the use of eq. (5.39). For example, consider _X_ and _Y_ in Example 3.5.8. In Example 5.3.3 we found E[ _XY_ ] = 1/6. Since E _X_ = E _Y_ = 1/2, by eq. (5.39) we immediately get 

**==> picture [106 x 21] intentionally omitted <==**

We obtained the same result in Example 5.3.9 with slightly more efforts. 

Property (5) in Proposition 5.3.10 is of special interest. It asserts Cov( _X_ , _Y_ ) = 0 for independent _X_ and _Y_ . One may ask now whether this characterizes independent random variables. More precisely, are the random variables _X_ and _Y_ independent if and only if Cov( _X_ , _Y_ ) = 0 ? 

The answer is negative as the next example shows. 

**Example 5.3.12.** The joint distribution of _X_ and _Y_ is given by the following table: 

**==> picture [100 x 75] intentionally omitted <==**

Of course, E _X_ = E _Y_ = 0 and, moreover, 

**==> picture [228 x 21] intentionally omitted <==**

**239** 

5.3 Covariance and Correlation 

which by eq. (5.39) implies Cov( _X_ , _Y_ ) = 0. On the other hand, Proposition 3.6.9 tells us that _X_ and _Y_ are **not** independent. For example, P{ _X_ = 0, _Y_ = 0} = 5[1][while] P{ _X_ = 0}P{ _Y_ = 0} = 25[4][.] 

Example 5.3.12 shows that Cov( _X_ , _Y_ ) = 0 is in general weaker than the independence of _X_ and _Y_ . Therefore, the following definition makes sense. 

**Definition 5.3.13.** Two random variables _X_ and _Y_ satisfying Cov( _X_ , _Y_ ) = 0 are said to be **uncorrelated** . Otherwise, if Cov( _X_ , _Y_ ) /= 0, then _X_ and _Y_ are **correlated** . 

More generally, a sequence _X_ 1, _. . ._ , _Xn_ of random variables is called (pairwise) **uncorrelated** , if Cov( _Xi_ , _Xj_ ) = 0 whenever _i_ /= _j_ . 

Using this notation, property (5) in Proposition 5.3.10 may now be formulated in the following way: 

**==> picture [216 x 20] intentionally omitted <==**

**Example 5.3.14.** Let _A_ , _B_ ∈A be two events in a probability space (K, A, P) and let 1 _A_ and 1 _B_ be their indicator functions as introduced in Definition 3.6.14. How can we compute Cov(1 _A_ , 1 _B_ ) ? 

_Answer:_ Since E1 _A_ = P( _A_ ), we get 

**==> picture [236 x 26] intentionally omitted <==**

This tells us that 1 _A_ and 1 _B_ are uncorrelated if and only if the events _A_ and _B_ are independent. But as we saw in Proposition 3.6.15, this happens if and only if the random variables 1 _A_ and 1 _B_ are independent. In other words, two indicator functions are independent if and only if they are uncorrelated. 

Finally we consider the covariance of two continuous random variables. 

**Example 5.3.15.** Suppose a random vector ( _X_ , _Y_ ) is uniformly distributed on the unit ball of R[2] . Then the joint density of ( _X_ , _Y_ ) is given by 

**==> picture [105 x 29] intentionally omitted <==**

**240** 5 Expected Value, Variance, and Covariance 

We proved in Example 3.5.19 that _X_ and _Y_ possess the distribution densities 

**==> picture [250 x 29] intentionally omitted <==**

The function _y_ ↦ _y_ (1 – _y_[2] )[1/2] is odd. Consequently, because we integrate over an interval symmetric around the origin, 

**==> picture [142 x 35] intentionally omitted <==**

By the same argument we obtain 

**==> picture [260 x 47] intentionally omitted <==**

and these two assertions imply Cov( _X_ , _Y_ ) = 0. Hence, _X_ and _Y_ are uncorrelated, but as we already observed in Example 3.6.19, they are not independent. 

## **5.3.2 Correlation Coefficient** 

The question arises whether or not the covariance is the quantity that we are looking for, that is, which measures the degree of dependence. The answer is only partially affirmative. Why? Suppose _X_ and _Y_ are dependent. If _a_ is a nonzero real number, then a natural demand is that the degree of dependence between _X_ and _Y_ should be the same as that between _a X_ and _Y_ . But 

Cov( _aX_ , _Y_ ) = _a_ Cov( _X_ , _Y_ ) , 

thus, if _a_ /= 1, then the measure of dependence would increase or decrease. To overcome this drawback, we normalize the covariance in the following way. 

**Definition 5.3.16.** Let _X_ and _Y_ be random variables with finite second moments. Furthermore, we assume that neither _X_ nor _Y_ are constant with probability 1, that is, we have V _X_ > 0 and V _Y_ > 0. Then the quotient 

**==> picture [215 x 24] intentionally omitted <==**

is called of _X_ and _Y_ . 

**241** 

5.3 Covariance and Correlation 

To verify a crucial property of the correlation coefficient we need the following version of the Cauchy–Schwarz inequality. 

**Proposition 5.3.17 (Cauchy–Schwarz inequality).** _For any two random variables X and Y with finite second moments it follows that_ 

**==> picture [231 x 16] intentionally omitted <==**

**Proof:** By property (8) of Proposition 5.1.36 we have 

**==> picture [261 x 11] intentionally omitted <==**

for any _+_ ∈ R. To proceed further, we have to assume[8] E _X_[2] > 0 and E _Y_[2] > 0. The latter assumption allows us to choose _+_ as 

**==> picture [57 x 25] intentionally omitted <==**

If we apply inequality (5.42) with this _+_ , then we obtain 

**==> picture [245 x 25] intentionally omitted <==**

which easily implies (recall that we assumed E _X_[2] > 0) 

**==> picture [109 x 15] intentionally omitted <==**

To complete the proof, we use Corollary 5.1.39 and get 

**==> picture [144 x 15] intentionally omitted <==**

as asserted. 

**==> picture [7 x 6] intentionally omitted <==**

**Corollary 5.3.18.** _The correlation coefficient satisfies_ 

**==> picture [68 x 10] intentionally omitted <==**

**Proof:** Let as before _,_ = E _X_ and _-_ = E _Y_ . Applying inequality (5.41) to _X_ – _,_ and _Y_ – _-_ leads to 

**==> picture [242 x 30] intentionally omitted <==**

> **8** The Cauchy–Schwarz inequality remains valid for E _X_[2] = 0 or E _Y_[2] = 0. In this case follows P{ _X_ = 

> 0} = 1 or P{ _Y_ = 0} = 1, hence P{ _XY_ = 0} = 1 and E[ _XY_ ] = 0. 

**242** 5 Expected Value, Variance, and Covariance 

or, equivalently, 

**==> picture [192 x 13] intentionally omitted <==**

By the definition of _1_ ( _X_ , _Y_ ) given in eq. (5.40), this implies –1 ≤ _1_ ( _X_ , _Y_ ) ≤ 1 as asserted. 

∎ 

_Interpretation:_ For uncorrelated _X_ and _Y_ we have _1_ ( _X_ , _Y_ ) = 0. In particular, this is valid if _X_ and _Y_ are independent. On the contrary, _1_ ( _X_ , _Y_ ) /= 0 tells us that _X_ and _Y_ are dependent. Thereby, values near to zero correspond to weak dependence, while _1_ ( _X_ , _Y_ ) near to 1 or –1 indicate a strong dependence. The strongest possible dependence is when _Y_ = _aX_ for some _a_ /= 0. Then _1_ ( _X_ , _Y_ ) = 1 if _a_ > 0 while _1_ ( _X_ , _Y_ ) = –1 for _a_ < 0. 

**Definition 5.3.19.** Two random variables _X_ and _Y_ are said to be **positively cor-** ~~**related** if~~ ~~_1_ (~~ ~~_X_ ,~~ ~~_Y_ ) > 0. In the case that~~ ~~_1_ (~~ ~~_X_ ,~~ ~~_Y_ ) < 0, they are said to be~~ ~~**negatively**~~ **correlated** . 

_Interpretation: X_ and _Y_ are positively correlated, provided that larger (or smaller) values of _X_ make larger (or smaller) values of _Y_ more likely. This does **not** mean that a larger _X_ -value always implies a larger _Y_ -value. Only that the probability for those larger values increases. And in the same way, if _X_ and _Y_ are negatively correlated, then larger values of _X_ make smaller _Y_ -values more likely. Let us explain this with two typical examples. Choose by random a person _9_ in the audience. Let _X_ ( _9_ ) be his height and _Y_ ( _9_ ) his weight. Then _X_ and _Y_ will surely be positively correlated. But this does not necessarily mean that each taller person has a bigger weight. Another example of negatively correlated random variables could be as follows: _X_ is the average number of cigarettes that a randomly chosen person smokes per day and _Y_ is his lifetime. 

**Example 5.3.20.** Let us come back to Example 5.3.1: in an urn are _n_ balls labeled with “0”and _n_ labeled with “1.” One chooses two balls without replacement. Then _X_ is the value of the first ball, _Y_ that of the second. How does the correlation coefficient of _X_ and _Y_ depend on _n_ ? 

_Answer:_ The joint distribution of _X_ and _Y_ is given by the following table: 

**==> picture [71 x 59] intentionally omitted <==**

5.4 Problems **243** 

Direct computations show E _X_ = E _Y_ = 1/2 and V _X_ = V _Y_ = 1/4. Moreover, it easily follows E[ _XY_ ] = 4 _nn_ ––21[, hence] 

**==> picture [136 x 21] intentionally omitted <==**

and the correlation coefficient equals 

**==> picture [110 x 33] intentionally omitted <==**

If _n_ →∞, then _1_ ( _X_ , _Y_ ) is of order[–] 2 _n_[1][. Hence, if] _[ n]_[ is large, then the random variables] _[ X]_ and _Y_ are “almost” uncorrelated. 

Since _1_ ( _X_ , _Y_ ) < 0, the two random variables are negatively correlated. Why? This was already explained in Example 5.3.1: an occurrence of _X_ = 1 makes _Y_ = 0 more likely, while the occurrence of _X_ = 0 increases the likelihood of _Y_ = 1. Some word about the case _n_ = 1. Here _Y_ is completely determined by the value of _X_ , expressed by _1_ ( _X_ , _Y_ ) = –1. 

## **5.4 Problems** 

## **Problem 5.1.** 

1. Put successively and independently of each other _n_ particles into _N_ boxes. Thereby, each box is equally likely. How many boxes remain empty on average? _Hint:_ Define random variables _X_ 1, _. . ._ , _XN_ as follows: set _Xi_ = 1 if box _i_ remains 

empty and _Xi_ = 0, otherwise. 

2. Fifty persons write randomly (according to the uniform distribution), and independently of each other, one of the 26 letters in the alphabet on a sheet of paper. On average, how many different letters appear? 

**Problem 5.2.** Let (K, A, P) be a probability space. Given (not necessarily disjoint) events _A_ 1, _. . ._ , _An_ in A and real numbers _!_ 1, _. . ._ , _!n_ , define _X_ : K → R by[9] . 

**==> picture [62 x 29] intentionally omitted <==**

1. Why is _X_ a random variable? 

2. Prove 

**==> picture [261 x 30] intentionally omitted <==**

How does V _X_ simplify for independent events _A_ 1, _. . ._ , _An_ ? 

**9** For the definition indicator functions 1 _Ai_ see eq. (3.20). 

**244** 5 Expected Value, Variance, and Covariance 

**Problem 5.3.** Suppose a fair “die” has _k_ faces labeled by the numbers from 1 to _k_ . 

1. How often one has to roll the die on the average before the first “1” shows up? 

2. Suppose one rolls the die exactly _k_ times. Let _pk_ be the probability that “1” appears exactly once and _qk_ is the probability that “1” shows up at least once. Compute _pk_ and _qk_ and determine their behavior as _k_ →∞, that is, find lim _k_ →∞ _pk_ and lim _k_ →∞ _qk_ . 

## **Problem 5.4.** 

1. Let _X_ be a random variable with values in N0 = {0, 1, 2, _. . ._ }. Prove that 

**==> picture [77 x 28] intentionally omitted <==**

2. Suppose now that _X_ is continuous with P{ _X_ ≥ 0} = 1. Verify 

**==> picture [149 x 28] intentionally omitted <==**

**Problem 5.5.** Let _X_ be an N0-valued random variable with 

P{ _X_ = _k_ } = _q_[–] _[k]_ , _k_ = 1, 2, _. . ._ 

for some _q_ ≥ 2. 

- (a) Why we have to suppose _q_ ≥ 2, although[�][∞] _k_ =1 _[q]_[–] _[k]_[< ∞][for] _[ q]_[ >][ 1 ?] 

- (b) Determine P{ _X_ = 0} ? 

- (c) Compute E _X_ by the formula in Problem 5.4. 

- (d) Compute E _X_ directly by E _X_ =[�][∞] _k_ =0 _[k]_[ P][{] _[X]_[=] _[ k]_[}.] 

**Problem 5.6.** Two independent random variables _X_ and _Y_ with third moment satisfy E _X_ = E _Y_ = 0. Prove that then 

**==> picture [96 x 11] intentionally omitted <==**

**Problem 5.7.** A random variable _X_ is Pois _+_ -distributed for some _+_ > 0. Evaluate 

**==> picture [126 x 24] intentionally omitted <==**

**Problem 5.8.** In a lottery are randomly chosen 6 of 49 numbers. Let _X_ be the largest number of the 6 ones. Show that 

**==> picture [242 x 30] intentionally omitted <==**

Evaluate E _X_ if _X_ is the smallest number of the 6 chosen. 

5.4 Problems **245** 

_Hint:_ Either one modifies the calculations for the maximal value suitably or one reduces the second problem to the first one by an easy algebraic operation. 

**Problem 5.9.** A fair coin is labeled by “0” on one side and with “1” on the other one. Toss it four times. Let _X_ be the sum of the two first tosses and _Y_ be the sum of all four ones. Determine the joint distribution of _X_ and _Y_ . Evaluate Cov( _X_ , _Y_ ) as well as _1_ ( _X_ , _Y_ ). 

**Problem 5.10.** In an urn are five balls, two labeled by “0” and three by “1.” Choose two balls without replacement. Let _X_ be the number on the first ball and _Y_ that on the second. 

1. Determine the distribution of the random vector ( _X_ , _Y_ ) as well as its marginal distributions. 

2. Compute _1_ ( _X_ , _Y_ ). 

3. Which distribution does _X_ + _Y_ possess? 

**Problem 5.11.** Among 40 students are 30 men and 10 women. Also, 25 of the 30 men and 8 of the 10 women passed an exam successfully. Choose randomly, according to the uniform distribution, one of the 40 students. Let _X_ = 0 if the chosen person is a man, and _X_ = 1 if it is a woman. Furthermore, set _Y_ = 0 if the person failed the exam, and _Y_ = 1 if she or he passed. 

1. Find the joint distribution of _X_ and _Y_ . 

2. Are _X_ and _Y_ independent? If not, evaluate Cov( _X_ , _Y_ ). 

3. Are _X_ and _Y_ negatively or positively correlated? What does it express, when _X_ and _Y_ are positively or negatively correlated? 

**Problem 5.12.** Let (K, A, P) be a probability space. Prove for any two events _A_ and _B_ in A the estimate 

**==> picture [110 x 21] intentionally omitted <==**

Is it possible to improve the upper bound 4[1][?] 

**Problem 5.13.** (Problem of Luca Pacioli in 1494; the first correct solution was found by Blaise Pascal in 1654) Two players, say _A_ and _B_ , are playing a fair game consisting of several rounds. The first player who wins six rounds wins the game and the stakes of 20 Taler that have been bet throughout the game. However, one day the game is interrupted and must be stopped. If player A has won five rounds and player B has won three rounds, how should the stakes be divided fairly among the players? 

**246** 5 Expected Value, Variance, and Covariance 

**Problem 5.14.** In Example 5.1.46 we computed the average number of necessary purchases to get all _n_ pictures. Let _m_ be an integer with 1 ≤ _m_ < _n_ . How many purchases are necessary on average to possess _m_ of the _n_ pictures? 

For _n_ even choose _m_ = _n_ /2 and for _n_ odd take _m_ = ( _n_ – 1)/2. Let _Mn_ be the average number of purchases to get _m_ pictures, that is, to get half of the pictures. Determine 

**==> picture [38 x 21] intentionally omitted <==**

_Hint:_ Use eq. (5.26). 

**Problem 5.15.** Compute E| _X_ |[2] _[n]_[+1] for a standard normal distributed _X_ and _n_ = 0, 1, _. . ._ . 

**Problem 5.16.** Suppose _X_ has the density 

**==> picture [96 x 30] intentionally omitted <==**

for some _!_ < –1. 

1. Determine _c!_ such that _p_ is a density. 

2. For which _n_ ≥ 1 does _X_ possess an _n_ th moment? 

**Problem 5.17.** Let _U_ be uniform distributed on an interval [ _!_ , _"_ ]. Show that for _n_ ≥ 1 

**==> picture [142 x 22] intentionally omitted <==**

**Problem 5.18.** Let _X_ 1, _. . ._ , _Xn_ be random variables with finite second moment and with E _Xj_ = 0. Show that 

**==> picture [265 x 29] intentionally omitted <==**

**Problem 5.19.** Show 

**==> picture [39 x 20] intentionally omitted <==**

for a hypergeometric distributed random variable _X_ with 

**==> picture [162 x 29] intentionally omitted <==**

**Problem 5.20.** Let _X_ be N (0, 1)-distributed. Determine V _X_[3] and V _X_[4] . 

5.4 Problems **247** 

**Problem 5.21.** Given a non-negative random variable _X_ , define _>X_ from [0, ∞) to [0, ∞] by _>X_ ( _t_ ) = E _t[X]_ . Then _>X_ is called **generating function** of _X_ (see [GS01b], Section 5.1). 

- (1) Suppose _X_ has values in N0. Show that, if _t_ ≥ 0, then this “new” definition of the generating function coincides with the one given in Problem 4.2. 

- (2) Let _X_ 1, _. . ._ , _Xn_ be independent and non-negative. For _!j_ ≥ 0, 1 ≤ _j_ ≤ _n_ , let 

**==> picture [95 x 9] intentionally omitted <==**

Prove 

**==> picture [121 x 11] intentionally omitted <==**

- (3) Find _>X_ for an exponentially distributed _X_ . 

## **6 Normally Distributed Random Vectors** 

## **6.1 Representation and Density** 

In Example 3.4.3 we considered a two-dimensional random vector ( _X_ 1, _X_ 2), where _X_ 1 was the height of a randomly chosen person and _X_ 2 was his weight. From experience and in view of the central limit theorem (cf. Section 7), it is quite reasonable to assume that _X_ 1 and _X_ 2 are normally distributed. Suppose we are able to determine their expected values and their variances. However, this is not sufficient to describe the experiment. Why? The random variables _X_ 1 and _X_ 2 are surely dependent, and the most interesting problem is to describe their degree of dependence. This cannot be done based only on the knowledge of their distributions. What we really need to know is their joint distribution. Therefore, we not only have to suppose _X_ 1 and _X_ 2 to be normal, but the generated vector ( _X_ 1, _X_ 2) has to be as well. 

But what does it mean that a random vector is normally distributed? This section is devoted to answer this and related questions. 

Let us first recall the univariate case, investigated in Example 4.2.2 and in the subsequent Proposition 4.2.3. The main observation was that a random variable _Y_ is normally distributed if and only if it may be written as 

**==> picture [196 x 10] intentionally omitted <==**

for some _a_ /= 0, _,_ ∈ R, and a standard normal random variable _X_ . 

Let now _Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) be an _n_ -dimensional random vector. We want to represent it in the same way as _Y_ in eq. (6.1). Consequently, we have to replace _X_ by a multivariate standard normal vector and the function _x_ ↦ _ax_ + _,_ by a suitable mapping from R _[n]_ to R _[n]_ . But which kind of mapping this should be and what is an _n_ -dimensional standard normal vector? 

Let us begin by answering the second question. Therefore, recall the definition of the multivariate standard normal distribution N (0, 1)[⊗] _[n]_ introduced in Definition 1.9.16. This probability measure on (R _[n]_ , B(R _[n]_ )) was given by 

**==> picture [232 x 68] intentionally omitted <==**

with _B_ ∈ B(R _[n]_ ). Thus, a random vector _X_[⃗] should be standard normal distributed whenever its probability distribution is N (0, 1)[⊗] _[n]_ . Let us formulate this as a definition. 

**249** 

6.1 Representation and Density 

**Definition 6.1.1.** A random vector _X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) is **standard normally** (distributed) if its probability distribution satisfies P _X_ ⃗ = N (0, 1)[⊗] _[n]_ . 

To make this definition more descriptive, let us state some equivalent properties. 

**Proposition 6.1.2.** _For a random vector X_[⃗] = ( _X_ 1, _. . ._ , _Xn_ ) _the following are equivalent:_ ⃗ 1. _X is standard normal._ 

2. _If B_ ∈B(R _[n]_ ) _, then_ 

**==> picture [129 x 28] intentionally omitted <==**

3. _The coordinate mappings X_ 1, _. . ._ , _Xn are (univariate) standard normal distributed and independent. That is, for all tj_ ∈ R _,_ 1 ≤ _j_ ≤ _n,_ 

**==> picture [207 x 50] intentionally omitted <==**

**Proof:** Taking into account the definition of N (0, 1)[⊗] _[n]_ , this is an immediate consequence of Propositions 3.6.5 and 3.6.18. Compare also the considerations in Example 3.6.22. ∎ 

An adequate substitute for _x_ ↦ _ax_ + _,_ in representation (6.1) is still undetermined. Which mappings in R _[n]_ should be considered? 

Observe that _x_ ↦ _ax_ + _,_ is affine linear from R to R. The counterpart in R _[n]_ is of the form _x_ ↦ _Ax_ + _,_ , where _A_ is a linear mapping in R _[n]_ and _,_ ∈ R _[n]_ . Linear mappings in R _[n] n_ are described by _n_ × _n_ matrices _A_ = � _!ij_ � _i_ , _j_ =1[and act as follows:] 

**==> picture [224 x 35] intentionally omitted <==**

Consequently, the suitable generalization of _x_ ↦ _ax_ + _,_ is the mapping _x_ ↦ _Ax_ + _,_ with an _n_ × _n_ matrix _A_ and _,_ ∈ R _[n]_ . The condition _a_ /= 0 transfers to det( _A_ ) /= 0 or, equivalently, _A_ has to be **regular** , that is, the generated mapping is one-to-one from R _[n]_ onto R _[n]_ . Here and in the sequel we will use results and notations as presented in Section A.4. 

Now we are in position to define normally (distributed) random vectors. 

**250** 6 Normally Distributed Random Vectors 

**Definition 6.1.3.** A random vector _Y_[⃗] is said to be **normally distributed** (or simply, normal) provided there exists a regular _n_ × _n_ matrix _A_ and a vector _,_ ∈ R _[n]_ such that 

**==> picture [187 x 13] intentionally omitted <==**

for some standard normal _X_[⃗] . 

**Remark 6.1.4.** Let us reformulate Definition 6.1.3 due to its importance. A random vec- _n_ tor _Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) is normal if and only if there exists a regular matrix _A_ = � _!ij_ � _i_ , _j_ =1 and a vector _,_ = ( _,_ 1, _. . ._ , _,n_ ) such that 

**==> picture [122 x 30] intentionally omitted <==**

with _X_ 1, _. . ._ , _Xn_ independent N (0, 1)-distributed. 

**Example 6.1.5.** Suppose the three-dimensional random vector _Y_[⃗] = ( _Y_ 1, _Y_ 2, _Y_ 3) is defined by 

**==> picture [214 x 25] intentionally omitted <==**

with N (0, 1)-distributed independent _X_ 1, _X_ 2, _X_ 3. Then _Y_[⃗] is normally distributed. Observe that it may be represented in the form of eq. (6.2) with _A_ given by 

**==> picture [78 x 40] intentionally omitted <==**

and with _,_ = (4, –2, 5). Moreover, we have det( _A_ ) = 9, hence _A_ is regular. 

Given a normal vector _Y_[⃗] , how do we get the standard normal _X_[⃗] in representation (6.2)? The next proposition answers this question. 

**Proposition 6.1.6.** _A random vector Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) _is normal if and only if there exists a regular n_ × _n matrix B_ = ( _"ij_ ) _[n] i_ , _j_ =1 _[and a vector][ -]_[ = (] _[-]_[1][,] _[ . . .]_[ ,] _[ -][n]_[)][ ∈][R] _[n][ such that the random] variables Xi, defined by_ 

**==> picture [124 x 30] intentionally omitted <==**

_are independent standard normal._ 

**251** 

6.1 Representation and Density 

**Proof:** This is a direct consequence of the following observation. One has _Y_[⃗] = _AX_[⃗] + _,_ if and only if _X_[⃗] may be represented as _X_[⃗] = _A_[–1][ ⃗] _Y_ – _A_[–1] _,_ . Therefore, the assertion follows by choosing _B_ and _-_ such that _B_ = _A_[–1] and _-_ = – _A_[–1] _,_ . ∎ 

**Example 6.1.7.** For the random vector _Y_[⃗] investigated in Example 6.1.5, the generated independent standard normal random variables _X_ 1, _X_ 2, and _X_ 3 may be represented as follows: 

**==> picture [217 x 45] intentionally omitted <==**

Suppose _Y_[⃗] = _AX_[⃗] + _,_ is a normal vector. How can we evaluate its distribution density? To answer this question, we introduce the following function. Let _R_ > 0 be an _n_ × _n_ - matrix and _,_ ∈ R _[n]_ . The inverse matrix of _R_ is _R_[–1] , and to simplify the notation, set | _R_ | = det( _R_ ). Observe that _R_ > 0 implies | _R_ | > 0. With these notations we define a function _p,_ , _R_ from R _[n]_ to R by 

**==> picture [276 x 24] intentionally omitted <==**

Now we are prepared to answer the above question about the density of _Y_[⃗] . 

**Proposition 6.1.8.** _Suppose the normal vector Y is represented as in eq. (6.2) with regu-_[⃗] _lar A and ,_ ∈ R _[n] . Define the positive matrix R by R_ = _AA[T] . Then p,_ , _R, as given in eq._ (6.3) _, is the distribution density of Y. In other words, if B_[⃗] ∈B(R _[n]_ ) _, then_ 

**==> picture [191 x 30] intentionally omitted <==**

**Proof:** Because _Y_[⃗] = _AX_[⃗] + _,_ with _X_[⃗] standard normal, Proposition 6.1.2 implies 

**==> picture [180 x 47] intentionally omitted <==**

for any Borel set _B_ ⊆ R _[n]_ . Hereby, _B_ – _,_ denotes the set { _b_ – _,_ : _b_ ∈ _B_ }. 

In the next step we change the variables by setting _x_ = _Ay_ + _,_ . Then d _x_ = |det( _A_ )| d _y_ , where by assumption det( _A_ ) /= 0 and, moreover, we have _y_ ∈ _A_[–1] ( _B_ – _,_ ) if and only if _x_ ∈ _B_ . Therefore, the last integral transforms to 

**252** 6 Normally Distributed Random Vectors 

**==> picture [269 x 29] intentionally omitted <==**

Proposition A.4.1 implies _R_ > 0 and, moreover, 

**==> picture [212 x 12] intentionally omitted <==**

Since | _R_ | = det( _R_ ) > 0, this leads to | _R_ |[1/2] = |det( _A_ )|, that is, to 

**==> picture [213 x 12] intentionally omitted <==**

Note that 

**==> picture [266 x 18] intentionally omitted <==**

which by 

**==> picture [189 x 20] intentionally omitted <==**

implies 

**==> picture [244 x 13] intentionally omitted <==**

Plugging eqs. (6.5) and (6.6) into eq. (6.4), we get 

**==> picture [94 x 29] intentionally omitted <==**

with _p,_ , _R_ as in eq. (6.3). This completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

**Remark 6.1.9.** How does Proposition 6.1.8 look like for _n_ = 1 ? Here _Y_ = _aX_ + _,_ , that is, _A_ = � _a_ �, and since _A_ has to be regular, this implies _a_ /= 0. Hence we get _R_ = _AA[T]_ = � _a_[2][�] , _R_[–1] = � _a_[–2][�] and | _R_ |[1/2] = | _a_ |. Thus, the density of _Y_ is given by 

**==> picture [282 x 24] intentionally omitted <==**

This coincides with the result obtained in Example 4.2.2. 

In view of Proposition 6.1.8 we will use the following notation. 

**253** 

6.1 Representation and Density 

**Definition 6.1.10.** A normal vector _Y_[⃗] is said to be N ( _,_ , _R_ )-distributed if _p,_ , _R_ is its density, that is, if 

**==> picture [191 x 30] intentionally omitted <==**

**Remark 6.1.11.** It follows from Proposition A.4.2 that, given **any** _,_ ∈ R _[n]_ and **any** _R_ > 0, there exists a normal vector _Y_[⃗] that is N ( _,_ , _R_ )-distributed. Indeed, write _R_ > 0 as _R_ = _AA[T]_ and set _Y_[⃗] = _AX_[⃗] + _,_ with _X_[⃗] standard normal. Then _Y_[⃗] is N ( _,_ , _R_ )-distributed by Proposition 6.1.8. 

{Distributions of R _[n]_ -valued normal vectors} ⇐⇒ { _,_ ∈ R _[n]_ , _R_ > 0} 

**Example 6.1.12.** Assume 

**==> picture [164 x 9] intentionally omitted <==**

for _X_ 1, _X_ 2 independent N (0, 1)-distributed. Then we get 

**==> picture [132 x 29] intentionally omitted <==**

which implies 

**==> picture [276 x 30] intentionally omitted <==**

Thus, _Y_[⃗] is N ( _,_ , _R_ )-distributed with _,_ = (3, –2) and _R_ as in eq. (6.7). 

Which density does _Y_[⃗] possess? To answer this, we have to compute det( _R_ ) and _R_[–1] . One easily gets det( _R_ ) = 9. The inverse matrix of _R_ equals 

**==> picture [76 x 29] intentionally omitted <==**

Therefore, the distribution density _p,_ , _R_ of _Y_[⃗] = ( _Y_ 1, _Y_ 2) is given by 

**254** 

6 Normally Distributed Random Vectors 

**==> picture [337 x 191] intentionally omitted <==**

**----- Start of picture text -----**<br>
p, , R ( x 1,  x 2) = 6 [1] 0 [exp] – 2 [1] [R] [–1][(] [x] [1][ – 3,] [ x] [2][ + 2), (] [x] [1][ – 3,] [ x] [2][ + 2)]<br>= a 6 [1] 0 [exp] – 18 [1] [5(] [x] [1][ – 3)][2][ – 2(] [x] [1][ – 3)(] [x] [2][ + 2) + 2(] [x] [2][ + 2)][2] i . (6.8)<br>2<br>0<br>–2<br>0<br>2<br>–4<br>4<br>6 –6<br>**----- End of picture text -----**<br>


**Figure 6.1:** The density given by eq. (6.8). 

For later purposes we have to name the probability measures on (R _[n]_ , B(R _[n]_ )) appearing as distributions of normal vectors. 

**Definition 6.1.13.** Given _,_ ∈ R _[n]_ and _R_ > 0, the probability measure N ( _,_ , _R_ ) on (R _[n]_ , B(R _[n]_ )) is defined by 

1 – 2[1] _[R]_[–1][(] _[x]_[–] _[,]_[),(] _[x]_[–] _[,]_[)] N ( _,_ , _R_ )( _B_ ) = _p_ ~~_,_ ,~~ ~~_R_~~ ( _x_ ) d _x_ = (2 _0_ ) ~~_[n]_[/2]~~ | _R_ | ~~[1/2]~~ e d _x_ . _B B_ 

N ( _,_ , _R_ ) is called a **multivariate normal distribution** with[1] expected value _,_ and covariance matrix _R_ . 

According to Definition 6.1.13, we may now formulate Proposition 6.1.8 as follows: 

**Proposition 6.1.14.** _Let Y_[⃗] _be a random vector. Then the following are equivalent._ ⃗ 1. _Y is_ N ( _,_ , _R_ ) _-distributed._ 

2. P _Y_ ⃗ = N ( _,_ , _R_ ) _._ 

3. _There is a regular n_ × _n matrix A with R_ = _AA[T] such that Y_[⃗] = _AX_[⃗] + _,._ 

**Remark 6.1.15.** The case _R_ = _In_ (as in Section A.4 we denote the identity matrix in R _[n]_ by _In_ ) and _,_ = 0 is of special interest. Because _In_[–1][=] _[ I][n]_[ and det(] _[I][n]_[) = 1, we get] 

**==> picture [140 x 23] intentionally omitted <==**

**1** Why they are named in this way will become clear in the next section. 

**255** 

6.1 Representation and Density 

This tells us that N (0, _In_ ) is nothing else as the multivariate standard normal distribution introduced in Definition 1.9.16. Written as formula, this means 

**==> picture [87 x 10] intentionally omitted <==**

More generally, in view of eq. (1.75) it follows that 

**==> picture [99 x 12] intentionally omitted <==**

where ⃗ _,_ = ( _,_ , _. . ._ , _,_ ) ∈ R _[n]_ and _3_ > 0. In other words, 

**==> picture [294 x 29] intentionally omitted <==**

For later purposes, the next result is of importance. 

**Proposition 6.1.16.** _Suppose a normal vector Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) _may be written as_ 

**==> picture [30 x 11] intentionally omitted <==**

_with an_ N (0, _In_ ) _-distributed (standard normal) X_[⃗] _and a unitary matrix U. Then its coordinate mappings Y_ 1, _. . ._ , _Yn are independent standard normal random variables._ 

**Proof:** The random vector _Y_[⃗] is N (0, _UU[T]_ )-distributed. But _U_ is unitary, hence, _UU[T]_ = _In_ and _Y_[⃗] is N (0, _In_ ) or, equivalently, standard normally distributed. Then the assertion follows by Proposition 6.1.2. ∎ 

**Example 6.1.17.** For _(_ ∈ [0, 2 _0_ ) define the 2 × 2 matrix _U_ by 

**==> picture [90 x 29] intentionally omitted <==**

The matrix _U_ is unitary and by Proposition 6.1.16 the vector _Y_[⃗] = _UX_[⃗] is standard normal. In other words, given independent standard normal _X_ 1 and _X_ 2, for each _(_ ∈ [0, 2 _0_ ) the random variables 

**==> picture [224 x 9] intentionally omitted <==**

are independent and standard normally distributed as well. 

**256** 6 Normally Distributed Random Vectors 

## **6.2 Expected Value and Covariance Matrix** 

We start with the following definition. 

**Definition 6.2.1.** Let _Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) be a random vector such that E| _Yj_ | < ∞ for all 1 ≤ _j_ ≤ _n_ . Then the vector 

E _Y_[⃗] := (E _Y_ 1, _. . ._ , E _Yn_ ) = ( _,_ 1, _. . ._ , _,n_ ) 

is called the (multivariate) **expected value** of _Y_[⃗] - If E _Y_[2] _j_[< ∞][, 1][ ≤] _[j]_[ ≤] _[n]_[, then the matrix] _n n_ Cov _Y_ ⃗ := �Cov( _Yi_ , _Yj_ )� _i_ , _j_ =1[=] �E( _Yi_ – _,i_ )( _Yj_ – _,j_ )� _i_ , _j_ =1 is said to be the **covariance matrix** of _Y_[⃗] . 

**Remark 6.2.2.** It is important to notice that both E _Y_[⃗] and the covariance matrix Cov _Y_ ⃗ depend only on the distribution of _Y_[⃗] . That is, whenever P _Y_ ⃗1 = P _Y_ ⃗2 , then 

**==> picture [138 x 15] intentionally omitted <==**

The next proposition describes the (multivariate) expected value and the covariance matrix of a normally distributed vector. 

**Proposition 6.2.3.** _Assume Y_[⃗] = _AX_[⃗] + _, for some regular matrix A and ,_ ∈ R _[n] . Define R_ = � _rij_ � _ni_ , _j_ =1 _[as R]_[ =] _[ AA][T][. Then the following is valid.]_ 

- _n_ 

- (1) _We have_ E _Y_[⃗] = _, and_ Cov _Y_ ⃗ = �Cov( _Yi_ , _Yj_ )� _i_ , _j_ =1[=] _[ R.]_ 

- ⃗ 

- (2) _Given a_ ∈ R _[n] , a_ /= 0 _, then Y_ , _a is a normal random variable with expected value_ � � 

- ⟨ _,_ , _a_ ⟩ _and variance_ ⟨ _Ra_ , _a_ ⟩ _._ 

- (3) _The coordinate mappings Yi are_ N � _,i_ , _rii_ � _-distributed,_ 1 ≤ _i_ ≤ _n, that is, the marginal distributions of Y_[⃗] _are the probability measures_ N ( _,i_ , _rii_ ) _._ 

**Proof:** By assumption 

**==> picture [240 x 29] intentionally omitted <==**

hence, the linearity of the expected value and E _Xj_ = 0 imply 

**==> picture [154 x 30] intentionally omitted <==**

This proves E _Y_[⃗] = (E _Y_ 1, _. . ._ , E _Yn_ ) = _,_ . 

**257** 

6.2 Expected Value and Covariance Matrix 

Let us now verify the second part of property (1). Using _,j_ = E _Yj_ , by representation (6.10) we get 

**==> picture [244 x 64] intentionally omitted <==**

The _Xj_ s are independent N (0, 1)-distributed, hence 

**==> picture [83 x 29] intentionally omitted <==**

leading to 

**==> picture [113 x 29] intentionally omitted <==**

To see this, recall that _R_ = _AA[T]_ , hence _rij_ =[�] _[n] k_ =1 _[!][ik][!][jk]_[.][This][proves][Cov] _Y_[⃗][=] _[R]_[as] asserted. 

To verify property (2) we first treat a special case, namely that the vector is standard normally distributed. So suppose that _X_[⃗] is N (0, _In_ )-distributed. In this case, property (2) asserts the following. For any _b_ ∈ R _[n]_ , _b_ /= 0, 

**==> picture [263 x 18] intentionally omitted <==**

If _b_ = ( _b_ 1, _. . ._ , _bn_ ), then 

**==> picture [98 x 30] intentionally omitted <==**

with _Zj_ = _bjXj_ . The random variables _Z_ 1, _. . ._ , _Zn_ are independent and, moreover, by Proposition 4.2.3, the _Zj_ s are N (0, _b_[2] _j_[)-distributed. Proposition 4.6.18 implies that] 

**==> picture [193 x 30] intentionally omitted <==**

In view of[�] _[n] j_ =1 _[b]_[2] _j_[=][ |] _[b]_[|][2][ this proves assertion (6.11).] Let us now turn to the general case. Recall that 

**==> picture [45 x 13] intentionally omitted <==**

**258** 6 Normally Distributed Random Vectors 

and _R_ = _AA[T]_ . If _a_ ∈ R _[n]_ is a nonzero vector, then we take the scalar product with respect to _a_ on both sides of the last equation and obtain 

**==> picture [174 x 18] intentionally omitted <==**

⃗ An application of statement (6.11) with _b_ = _A[T] a_ lets us conclude that _X_ , _A[T] a_ is � � ⃗ N (0, | _A[T] a_ |[2] )-distributed, that is, _Y_ , _a_ is N (⟨ _,_ , _a_ ⟩ , | _A[T] a_ |[2] )-distributed. Here we used � � that _A_ , hence also _A[T]_ , are regular, so that _a_ /= 0 yields _b_ = _A[T] a_ /= 0, and statement (6.11) applies. Assertion (2) follows now by 

**==> picture [173 x 18] intentionally omitted <==**

Property (3) is an immediate consequence of the second one. An application of property (2) to the _i_ th unit vector _ei_ = (0, _. . ._ , 0, 1 , 0, _. . ._ , 0) in R _[n]_ leads on one side to ���� _i_ 

**==> picture [96 x 18] intentionally omitted <==**

and on the other side to 

**==> picture [180 x 10] intentionally omitted <==**

Thus, by property (2), for each _i_ ≤ _n_ the random variable _Yi_ s is N ( _,i_ , _rii_ )-distributed. This completes the proof. ∎ 

**Corollary 6.2.4.** _If Y_[⃗] _is_ N ( _,_ , _R_ ) _-distributed, then_ E _Y_[⃗] = _, and CovY_ ⃗ _= R._ 

**Proof:** Choose any regular _n_ × _n_ matrix _A_[˜] such that _R_ = _A_[˜] _A_[˜] _[T]_ . The existence of such an _A_[˜] is proved in Proposition A.4.2. Set _Z_[⃗] = _A_[˜] _X_[⃗] + _,_ for some standard normal vector _X_[⃗] . Then _Y_[⃗] as well as _Z_[⃗] are both N ( _,_ , _R_ )-distributed, hence _Z_[⃗] = _[d] Y_[⃗] . Proposition 6.2.3 implies E _Z_[⃗] = _,_ and Cov _Z_ ⃗ = _R_ . Consequently, by Remark 6.2.2 follows 

**==> picture [158 x 15] intentionally omitted <==**

which completes the proof. 

∎ 

In view of property Corollary 6.2.4 we will use the following notation. 

**Definition 6.2.5.** If _Y_[⃗] is N ( _,_ , _R_ ), distributed, then the parameters _,_ and _R_ are ~~called the (multivariate)~~ ~~**expected value** and the~~ ~~**covariance matrix** of~~ ~~_Y_~~[⃗] ~~,~~ respectively. 

**259** 

6.2 Expected Value and Covariance Matrix 

**Remark 6.2.6.** We proved above that for any normal vector _Y_[⃗] the coordinate mappings ⃗ _Yi_ = _Y_ , _ei_ are normal as well. The converse is not valid. There are random vectors _Y_[⃗] � � with all random variables _Y_ ⃗ , _ei_ normal, 1 ≤ _i_ ≤ _n_ , but _Y_[⃗] is not so. � � 

In contrast to this remark, the following is valid. 

**Proposition 6.2.7.** _If Y_ ⃗ , _a is normal_ _**for all** nonzero a_ ∈ R _[n] , then Y_[⃗] _is normal as well._ � � 

_Idea of the proof._ By assumption, for each _a_ /= 0 there are real numbers _,a_ and _3a_ > 0 ⃗ such that _Y_ , _a_ is N ( _,a_ , _3a_[2][)-distributed. In order to prove the proposition, one has to] � � show that there are a _,_ ∈ R _[n]_ with _,a_ = ⟨ _,_ , _a_ ⟩ and an _R_ > 0 such that _3a_[2][=][⟨] _[Ra]_[,] _[ a]_[⟩][,] _a_ ∈ R _[n]_ . The existence of the vector _,_ easily follows from 

**==> picture [230 x 18] intentionally omitted <==**

using the fact that each linear mapping from R _[n]_ to R is of the form _a_ ↦ ⟨ _a_ , _,_ ⟩ for a suitable _,_ ∈ R _[n]_ . 

The existence of an _R_ > 0 with _3a_[2][=][⟨] _[Ra]_[,] _[ a]_[⟩][is][consequence][of][a][representation] theorem for positive quadratic forms on R _[n]_ . To this end, one has to show that _a_ ↦ _3a_[2] ⃗ 2 is a positive quadratic form, which follows by using _3a_[2][=][ E] _Y_ , _a_ . � � 

As we saw above (cf. Proposition 5.3.10), independent random variables are uncorrelated. On the other hand, Examples 5.3.12 and 5.3.15 showed the existence of uncorrelated variables that are not independent. Thus, in general, the property of being uncorrelated is weaker than that of being independent. 

One of the basic features of normal vectors is that for them uncorrelated coordinate mappings are already independent. This somehow explains why in the common speech these properties are synonymies. 

**Proposition 6.2.8.** _Let Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) _be a normally distributed vector. Then the following are equivalent._ 

- (1) _Y_ 1, _. . ._ , _Yn are independent._ 

- (2) _Y_ 1, _. . ._ , _Yn are uncorrelated._ 

- (3) _The covariance matrix_ Cov _Y_ ⃗ _is a diagonal matrix._ 

**Proof:** The implication (1) ⇒ (2) follows by Proposition 5.3.10. If the _Yj_ s are uncorrelated, then this tells us that Cov( _Yi_ , _Yj_ ) = 0 whenever _i_ /= _j_ . Thus, Cov _Y_ ⃗ is a diagonal matrix, which proves (2) ⇒ (3). 

It remains to verify (3) ⇒ (1). Thus assume that _Y_[⃗] is N ( _,_ , _R_ ) distributed, where _R_ > 0 is a diagonal matrix. Let _r_ 11, _. . ._ , _rnn_ be the entries of _R_ at the diagonal. Define _A_ as diagonal matrix with _r_ 11[1/2][,] _[ . . .]_[ ,] _[ r] nn_[1/2][on the diagonal. Note that] _[ R]_[>][0 implies] _[ r] ii_[>][0,] hence _A_ is well-defined. Of course, then _AA[T]_ = _R_ , hence _Y_[⃗] has the same distribution as the the vector ( _Z_ 1, _. . ._ , _Zn_ ) with 

**260** 6 Normally Distributed Random Vectors 

**==> picture [110 x 14] intentionally omitted <==**

where _X_ 1, _. . ._ , _Xn_ are independent standard normal. Proposition 4.1.9 lets us conclude _d_ ⃗ that _Z_ 1, _. . ._ , _Zn_ are independent normal random variables. But since _Y_[⃗] = _Z_ , the random variables _Y_ 1, _. . ._ , _Yn_ are independent as well[2] . ∎ 

**Remark 6.2.9.** Another property, being equivalent to those in Proposition 6.2.8, is as follows. The density function of _Y_[⃗] is 

**==> picture [226 x 23] intentionally omitted <==**

Note that | _R_ | = det( _R_ ) = _r_ 11 ⋅⋅⋅ _rnn_ . 

Finally, we investigate the case of two-dimensional normal vectors more thoroughly. Thus assume _Y_[⃗] = ( _Y_ 1, _Y_ 2) is a normal vector. Then the covariance matrix _R_ is given by 

**==> picture [124 x 30] intentionally omitted <==**

Let _3_ 1[2][and] _[ 3]_ 2[2][be the variance of] _[ Y]_[1][and] _[ Y]_[2][, respectively, and let] _[ 1]_[:=] _[1]_[(] _[Y]_[1][,] _[ Y]_[2][) be their] correlation coefficient. Because of 

**==> picture [188 x 12] intentionally omitted <==**

we may rewrite _R_ as 

**==> picture [86 x 29] intentionally omitted <==**

This implies det( _R_ ) = _3_ 1[2] _[3]_ 2[2][(1 –] _[ 1]_[2][). Since] _[ 3]_ 1[2][>][0, the matrix] _[ R]_[ is positive if and only if] | _1_ | < 1. The inverse matrix _R_[–1] can be computed by Cramer’s rule as 

**==> picture [246 x 35] intentionally omitted <==**

Consequently, 

**==> picture [232 x 26] intentionally omitted <==**

**2** Indeed, use the characterization of independent random variables given in Proposition 3.6.5. The condition stated there depends only on the joint distribution. 

**261** 

6.2 Expected Value and Covariance Matrix 

If _,_ = ( _,_ 1, _,_ 2) = (E _Y_ 1, E _Y_ 2) denotes the expected value of _Y_[⃗] , then for _a_ 1 < _b_ 1 and _a_ 2 < _b_ 2, 

**==> picture [294 x 172] intentionally omitted <==**

Compare this with the case of **independent** _Y_ 1 and _Y_ 2. Here it follows that 

It is worthwhile to mention that in both cases (dependent and independent) the marginal distributions are the same, namely N ( _,_ 1, _3_ 1[2][)][and][N][(] _[,]_[2][,] _[ 3]_ 2[2][).][A][comparison][of] eqs. (6.12) and (6.13) shows clearly the influence of the correlation coefficient to the density (Fig. 6.2). 

**==> picture [345 x 194] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2<br>–4 0 –4 0<br>–2 –2<br>0 0<br>2 –2 2 –2<br>4 4<br>2 2<br>–4 0 –4 0<br>–2 –2<br>0 0<br>2 –2 2 –2<br>4 4<br>**----- End of picture text -----**<br>


**Figure 6.2:** _,_ 1 = _,_ 2 = 0, _3_ 1 = 2, _3_ 2 = 1 and _1_ = 0, _1_ = 1/4, _1_ = 3/4, and _1_ = –1/2 from top left to bottom right. 

**262** 6 Normally Distributed Random Vectors 

## **6.3 Problems** 

**Problem 6.1.** Let _Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) be an arbitrary (not necessarily normal) random vector. 

1. Show that E| _Yj_ | < ∞, 1 ≤ _j_ ≤ _n_ , if and only if E| _Y_[⃗] | < ∞. Here | _Y_[⃗] | denotes the Euclidean distance of _Y_[⃗] . 

2. Let _A_ be an arbitrary _n_ × _n_ matrix. Prove that 

**==> picture [62 x 12] intentionally omitted <==**

provided that E| _Y_[⃗] | < ∞. 

3. Show that E| _Yj_ |[2] < ∞, 1 ≤ _j_ ≤ _n_ , if and only if E| _Y_[⃗] |[2] < ∞. 

4. Suppose E| _Y_[⃗] |[2] < ∞. Let Cov _Y_ ⃗ be the covariance matrix of _Y_[⃗] . Prove that Cov _Y_ ⃗ is non-negative definite, that is, 

**==> picture [101 x 12] intentionally omitted <==**

**Problem 6.2.** Let _X_[⃗] = ( _X_ 1, _X_ 2) be a two-dimensional standard normal vector. Compute 

**==> picture [110 x 12] intentionally omitted <==**

_Hint:_ Compare the proof of Proposition 1.6.6. 

**Problem 6.3.** Let _X_ 1, _. . ._ , _Xn_ + _m_ be a sequence of independent standard normal random _n_ variables. For an _n_ × _n_ matrix _A_ = � _!ij_ � _i_ , _j_ =1[and an] _[ m]_[ ×] _[ m]_[ matrix] _[ B]_[ = (] _["][kl]_[)] _k[m]_ , _l_ =1[define two] normal vectors _Y_[⃗] and _Z_[⃗] by 

**==> picture [152 x 29] intentionally omitted <==**

1 ≤ _i_ ≤ _n_ and 1 ≤ _k_ ≤ _m_ . Let ( _Y_[⃗] , _Z_[⃗] ) be the ( _n_ + _m_ )-dimensional vector 

**==> picture [130 x 13] intentionally omitted <==**

Why is ( _Y_[⃗] , _Z_[⃗] ) normal? Show that the covariance matrix Cov( _Y_ ⃗ , _Z_ ⃗) is given by 

**==> picture [108 x 29] intentionally omitted <==**

6.3 Problems **263** 

**Problem 6.4.** Let _X_ 1, _X_ 2, and _X_ 3 be three standard normal independent random variables. Define the random vector _Y_[⃗] by 

**==> picture [165 x 13] intentionally omitted <==**

1. Argue why _Y_[⃗] is normal. Determine its expected value, its covariance matrix, and the correlation coefficients _1_ ( _Yi_ , _Yj_ ), 1 ≤ _i_ < _j_ ≤ 3. 

2. Determine the distribution density of _Y_[⃗] . 

**Problem 6.5.** The random vector _Y_[⃗] = ( _Y_ 1, _. . ._ , _Yn_ ) is N ( _,_ , _R_ )-distributed for some _,_ ∈ R _[n]_ and _R_ > 0. Determine the distribution of _Y_ 1 + ⋅⋅⋅ + _Yn_ . 

**Problem 6.6.** Prove the following assertion: If _Y_[⃗] is N (0, _R_ )-distributed, then there exist an orthonormal basis ( _fj_ ) _[n] j_ =1[in][R] _[n]_[,][positive][numbers] _[+]_[1][,] _[ . . .]_[ ,] _[ +][n]_[and][independent] N (0, 1)-distributed _._ 1, _. . ._ , _.n_ such that 

**==> picture [203 x 29] intentionally omitted <==**

_Hint:_ Use the principal axis transformation for symmetric matrices and the fact that unitary matrices map an orthonormal basis onto an orthonormal basis. 

Conclude from eq. (6.14) the following: If _Y_[⃗] is N (0, _R_ )-distributed, then there are ⃗ ⃗ _a_ 1, _. . ._ , _an_ in R _[n]_ such that _Y_ , _a_ 1 , _. . ._ , _Y_ , _an_ is a sequence of independent standard � � � � normal random variables. 

**Problem 6.7.** The _n_ -dimensional vector _Y_[⃗] is distributed according to _N_ ( _,_ , _R_ ). For some regular _n_ × _n_ matrix _S_ define _Z_[⃗] by _Z_[⃗] := _S Y_[⃗] . Is _Z_[⃗] normal? If this is so, determine the expected value and the covariance matrix of _Z_[⃗] . 

**Problem 6.8.** Let _X_[⃗] = ( _X_ 1, _X_ 2) be standard normal. Define random variables _Y_ 1 and _Y_ 2 by 

**==> picture [183 x 23] intentionally omitted <==**

Why are _Y_ 1 and _Y_ 2 also independent and standard normal? 

## **7 Limit Theorems** 

Probability Theory does not have the ability to predict the occurrence or nonoccurrence of a single event in a random experiment; besides, this event occurs either with probability one or with probability zero. For example, Probability Theory does not give any information about the next result when rolling a die, it does not predict the numbers appearing next week on the lottery nor is it able to foresee the lifetime of a component in a machine. Such statements are impossible within the theory. The theory is only able to say that some events are more likely and others are less likely. For instance, when rolling a die twice, it is more likely that the sum of both rolls will be “7” than “2.” Nevertheless, next when we roll the die the sum may be “2,” not “7.” The event “the sum is 2” is not impossible, only less likely. 

In contrast, Probability Theory provides us with very precise and far-reaching information about the behavior of the results when we execute “many” identical random experiments. As already said, we cannot tell anything about the expected number on a die when we roll it once, but we are able to say a lot about the frequency of the number “6” when rolling a die many times, namely that, on average, this number will appear in one of six cases (provided the die is fair). In this example, certain laws of Probability Theory, which we will present in this section, are operating. These laws are only applicable in the case of many experiments, not in that of a single one. 

Limit theorems in Probability Theory belong to the most beautiful and most important assertions within this theory. They are always the highlight of a lecture about advanced Probability Theory. However, their proofs require a longer comprehensive mathematical explanation, which is impossible to give here within the frame of this book. For those who are interested in knowing more about this topic, they may look into one of the more advanced books, such as [Bil12], [Dur10], or [Kho07]. Although the proofs of the limit theorems are mostly quite complicated, they are very important, and their consequences influence our daily lives. Moreover, great parts of Mathematical Statistics are based on these results. Therefore, we decided to state here the crucial assertions without proving most of them. Thus, our main focus is to present the most important limit theorems, to explain them in detail, and to give examples that show how they apply. If possible, we give some hint as to how the results are derived, but mostly we must resign to prove them. 

## **7.1 Laws of Large Numbers** 

## **7.1.1 Chebyshev’s Inequality** 

Our first objective is to prove Chebyshev’s inequality. To do so, we need the following lemma. 

7.1 Laws of Large Numbers **265** 

**Lemma 7.1.1.** _Let Y be a non-negative random variable. Then for each +_ > 0 _it follows that_ 

**==> picture [206 x 21] intentionally omitted <==**

**Proof:** Let us first treat the case that _Y_ is discrete. Since _Y_ ≥ 0, its possible values _y_ 1, _y_ 2, _. . ._ are nonnegative real numbers. Therefore, we get 

**==> picture [155 x 61] intentionally omitted <==**

Solving the inequality for P{ _Y_ ≥ _+_ } proves inequality (7.1). 

The proof of estimate (7.1) for continuous _Y_ uses similar methods. If _q_ denotes the distribution density of _Y_ , by _Y_ ≥ 0 we may suppose _q_ ( _y_ ) = 0 for _y_ < 0. Then, as in the discrete case, we conclude that 

**==> picture [229 x 34] intentionally omitted <==**

From this inequality (7.1) follows directly. 

∎ 

**Remark 7.1.2.** Sometimes it is useful to apply inequality (7.1) in a slightly modified way. For example, if _Y_ ≥ 0 and _!_ > 0, then one derives 

**==> picture [122 x 21] intentionally omitted <==**

Or, if _Y_ is real valued, then for _+_ ∈ R we obtain 

**==> picture [181 x 24] intentionally omitted <==**

Now we are in a position to state and to prove Chebyshev’s inequality. 

**Proposition 7.1.3 (Chebyshev’s inequality).** _Let X be a random variable with finite second moment. Then, if c_ > 0 _, it follows that_ 

**==> picture [220 x 21] intentionally omitted <==**

**266** 7 Limit Theorems 

**Proof:** Setting _Y_ := | _X_ – E _X_ |[2] , we have _Y_ ≥ 0 and E _Y_ = V _X_ . Now apply inequality (7.1) to _Y_ with _+_ = _c_[2] . This leads to 

**==> picture [244 x 21] intentionally omitted <==**

and estimate (7.2) is proven. 

**==> picture [7 x 6] intentionally omitted <==**

_Interpretation:_ Inequality (7.2) quantifies the interpretation of V _X_ as a measure for the dispersion of _X_ . The smaller V _X_ , the less the values of _X_ vary around its expected value E _X_ . 

**Remark 7.1.4.** Another way to formulate inequality (7.2) is as follows. If _*_ > 0, then 

**==> picture [118 x 21] intentionally omitted <==**

To see this, apply inequality (7.2) with _c_ = _*_ (V _X_ )[1/2] . 

**Example 7.1.5.** Roll a fair die _n_ times. We are interested in the relative frequency of the occurrence of the event _A_ := {6}. Recall that this frequency was defined in eq. (1.1). Moreover, we claimed in this section that lim _n_ →∞ _rn_ ( _A_ ) = P( _A_ ) = 61[. Is it possible][to] estimate the probability for | _rn_ ( _A_ ) – 6[1][|][ being bigger than some given] _[ c]_[ >][ 0 ?] 

_Answer:_ Define the random variable _X_ as the absolute frequency of the occurrence of _A_ , that is, we have _X_ = _k_ for some _k_ = 0, _. . ._ , _n_ provided that _A_ occurred exactly _k_ times. Then _X_ is binomial distributed with parameters _n_ and _p_ = 1/6. To see this, define “success” as appearance of “6.” Consequently, the relative frequency can be represented as _rn_ ( _A_ ) = _[X] n_[. An application of eqs. (5.7) and (5.33) gives] 

**==> picture [264 x 22] intentionally omitted <==**

Thus, inequality (7.2) leads to 

**==> picture [121 x 24] intentionally omitted <==**

If, for example, _n_ = 10[3] , and if we choose _c_ = 1/36, then Chebyshev’s inequality yields 

**==> picture [160 x 24] intentionally omitted <==**

For the absolute frequency this means 

**==> picture [109 x 11] intentionally omitted <==**

**267** 

7.1 Laws of Large Numbers 

Let us interpret the result. Suppose we roll a fair die 1000 times. Then, with a probability of at least 82%, the frequency of “6” will be between 139 and 194. 

Let us present a second quite similar example. 

**Example 7.1.6.** Roll a fair die _n_ times and let _Sn_ be the sum of the _n_ results. Then _Sn_ = _X_ 1+ ⋯ + _Xn_ , where _X_ 1, _. . ._ , _Xn_ are uniformly distributed on {1, _. . ._ , 6} and independent. By Example 5.2.17 we know that 

**==> picture [267 x 21] intentionally omitted <==**

hence 

**==> picture [148 x 23] intentionally omitted <==**

An application of inequality (7.2) leads then to 

**==> picture [107 x 24] intentionally omitted <==**

For example, if _n_ = 10[3] and _c_ is chosen as _c_ = 0.1, then 

**==> picture [118 x 24] intentionally omitted <==**

The interpretation of this result is as in the previous example. With a probability larger than 70% the sum of 1000 rolls of a fair die will be a number between 3400 and 3600. 

## **7.1.2** ⋆ **Infinite Sequences of Independent Random Variables** 

Whenever one wants to describe the limit behavior of random variables or random events, one needs a model for the infinite performance of random experiments. Otherwise, we cannot investigate limits or other related quantities. This is comparable with similar investigations in Calculus. In order to analyze limits, infinite sequences are necessary, not finite ones. Thus, for the examination of limits of random variables we need an infinite sequence _X_ 1, _X_ 2, _. . ._ of random variables, which are, on one hand, independent in the sense of Definition 4.3.4 and, on the other hand, possess some given probability distributions. 

**Example 7.1.7.** In order to describe the infinite tossing of a fair coin we need independent random variables _X_ 1, _X_ 2, _. . ._ such that P{ _Xj_ = 0} = P{ _Xj_ = 1} = 2[1][. Or, similarly,] for a model of rolling a die infinitely often we need infinitely many independent random variables all uniformly distributed on {1, _. . ._ , 6}. 

**268** 7 Limit Theorems 

In Proposition 4.3.3 we presented the construction of independent ( _Xj_ )[∞] _j_ =1[distrib-] uted according to _B_ 1,1/2. This technique can be extended to more general sequences of random variables, but it is quite complicated. Another, much smarter way is to use so-called infinite product measures. Their existence follows by a deep theorem due to A. N. Kolmogorov. As a consequence one gets the following result, which cannot be proven within the framework of this book. We refer to [Kho07], Chapter 5, §2, for further reading. 

**Proposition 7.1.8.** _Let_ P1, P2, _. . . be arbitrary probability measures on_ (R, B(R)) _. Then there are a probability space_ (K, A, P) _and an infinite sequence of random variables Xj_ : K → R _such that the following holds._ 

1. _The probability distribution of Xj is_ P _j, j_ = 1, 2, _. . . . That is, for all j_ ≥ 1 _and all B_ ∈B(R) _it follows that_ 

**==> picture [71 x 11] intentionally omitted <==**

2. _The random variables X_ 1, _X_ 2, _. . . are independent in the sense of Definition 4.3.4. This says, for all n_ ≥ 1 _and all Bj_ ∈B(R) _it follows that_ 

**==> picture [275 x 10] intentionally omitted <==**

Of special interest is the case P1 = P2 = ⋯ = P0 for a certain probability measure P0 on R. Then the previous proposition implies the following. 

**Corollary 7.1.9.** _Given an arbitrary probability measure_ P0 _on_ B(R) _, there are random variables X_ 1, _X_ 2, _. . . such that for all n_ ≥ 1 _and all Bj_ ∈B(R) 

**==> picture [172 x 10] intentionally omitted <==**

**Example 7.1.10.** Choosing as P0 the uniform distribution on [0, 1], the previous corollary ensures the existence of (independent) random variables _X_ 1, _X_ 2, _. . ._ such that for all _n_ ≥ 1 and all 0 ≤ _aj_ < _bj_ ≤ 1 

**==> picture [194 x 29] intentionally omitted <==**

The sequence _X_ 1, _X_ 2, _. . ._ models the independent choosing of infinitely many numbers uniformly distributed in [0, 1]. 

**Remark 7.1.11.** One may ask whether the kind of independence in Definition 4.3.4 suffices for later purposes. Recall, we only require _X_ 1, _. . ._ , _Xn_ to be independent for all (finite) _n_ ≥ 1. Maybe one would expect a condition that involves the whole infinite sequence, not only a finite part of it. The answer is that such a condition for the whole 

**269** 

7.1 Laws of Large Numbers 

sequence is a consequence of Definition 4.3.4. Namely, if _B_ 1, _B_ 2, _. . ._ are Borel sets in R, then, by the continuity of probability measures from above, it follows that 

**==> picture [269 x 49] intentionally omitted <==**

In particular, this implies 

**==> picture [282 x 30] intentionally omitted <==**

**Example 7.1.12.** Let _X_ 1, _X_ 2, _. . ._ be a sequence of independent _E+_ -distributed random variables for some _+_ > 0. Given real numbers _!j_ > 0, we ask for the probability of 

**==> picture [97 x 10] intentionally omitted <==**

_Answer:_ If we apply eq. (7.3) with _aj_ = 0 and with _bj_ = _!j_ , then we get 

**==> picture [227 x 29] intentionally omitted <==**

Of special interest are sequences ( _!j_ ) _j_ ≥1 such that the infinite product converges, that is, for these sequences ( _!j_ ) _j_ ≥1 we have[�][∞] _j_ =1 �1 – e[–] _[+!][j]_ � > 0. This happens if and only if 

**==> picture [264 x 35] intentionally omitted <==**

Because of 

**==> picture [71 x 21] intentionally omitted <==**

by the limit comparison test for infinite series, condition (7.4) holds if and only if 

**==> picture [58 x 29] intentionally omitted <==**

If, for example, _!j_ = _c_ ⋅ ln( _j_ + 1) for some _c_ > 0, then 

**==> picture [96 x 29] intentionally omitted <==**

**270** 7 Limit Theorems 

This sum is known to be finite if and only if _+c_ > 1, that is, if _c_ > 1/ _+_ . Another way to formulate this observation is as follows. It holds 

**==> picture [290 x 31] intentionally omitted <==**

and this probability is positive if and only if _c_ > 1/ _+_ . 

## **7.1.3** ⋆ **Borel–Cantelli Lemma** 

The aim of this section is to present one of the most useful tools for the investigation of the limit behavior of infinite sequences of random variables and events. Let (K, A, P) be a probability space and let _A_ 1, _A_ 2, _. . ._ be a sequence of events in A. Then two typical questions arise. What is the probability that there exists some _n_ ∈ N such that all events _Am_ with _m_ ≥ _n_ occur? The other related question asks for the probability that infinitely many of the events _An_ occur. 

To explain why these questions are of interest, let us once more regard Example 4.1.7 of the random walk. Here _Sn_ denotes the integer where the particle is located after _n_ random jumps. For example, letting _An_ := { _9_ ∈ K : _Sn_ ( _9_ ) > 0}, then the existence of an _n_ ∈ N, such that _Am_ occurs for all _m_ ≥ _n_ , says that the particle from a certain (random) moment attains only positive numbers and never goes back to the negative ones. Or, if we investigate the events _Bn_ := { _9_ ∈ K : _Sn_ ( _9_ ) = 0}, then the _Bn_ s occur infinitely often if and only if the particle returns to zero infinitely often. Equivalently, there are (random) _n_ 1 < _n_ 2 < ⋯ with _Snj_ ( _9_ ) = 0. 

To formulate the two previous questions more precisely, let us introduce the following two events. 

**==> picture [220 x 10] intentionally omitted <==**

**==> picture [277 x 50] intentionally omitted <==**

**Remark 7.1.14.** Let us characterize when the lower and the upper limit occur. 

1. An element _9_ ∈ K belongs to lim inf _n_ →∞ _An_ if and only if there is an _n_ ∈ N such that _9_ ∈[�][∞] _m_ = _n[A][m]_[, that is, if it is an element of] _[ A][m]_[for] _[ m]_[≥] _[n]_[. In other words, the] lower limit occurs if there is an[1] _n_ ∈ N such that after _n_ the events _Am_ always occur. 

> **1** Note that this _n_ is random, that is, it may depend on the chosen _9_ ∈ K. 

7.1 Laws of Large Numbers **271** 

Therefore, we say that lim inf _n_ →∞ _An_ occurs if the _An_ s **finally always** occur. Thus, 

**==> picture [203 x 18] intentionally omitted <==**

2. An element _9_ ∈ K belongs to lim sup _n_ →∞ _An_ if and only if for each _n_ ∈ N there is an _m_ ≥ _n_ such that _9_ ∈ _Am_ . But this is nothing else as to say that the number of _An_ s with _9_ ∈ _An_ is infinite. Therefore, the upper limit consists of those elements for which we have **infinitely often** _9_ ∈ _An_ . Note that also these events may be different for different _9_ s. Thus, 

**==> picture [235 x 24] intentionally omitted <==**

**Example 7.1.15.** Suppose a fair coin is labeled on one side with “0” and on the other side with “1.” We toss it infinitely often. Let _An_ occur if the _n_ th toss is “1.” Then lim inf _n_ →∞ _An_ occurs if after a certain number of tosses “1” always shows up. On the other hand, lim sup _n_ →∞ _An_ occurs if and only if the number “1” appears infinitely often. 

Let us formulate and prove some easy properties of the lower and upper limit. 

**Proposition 7.1.16.** _If A_ 1, _A_ 2, _. . . are subsets of_ K _, then_ 

**==> picture [275 x 40] intentionally omitted <==**

**Proof:** We prove these properties in the interpretation of the lower and upper limit given in Remark 7.1.14. 

Suppose that _9_ ∈ lim inf _n_ →∞ _An_ . Then for some _n_ ≥ 1 it follows that _9_ ∈ _Am_ , _m_ ≥ _n_ . Of course, then the number of events with _9_ ∈ _An_ is infinite, which implies _9_ ∈ lim sup _n_ →∞ _An_ . This proves (1). 

Observe that we have _9_ ∉ lim sup _n_ →∞ _An_ if and only if _9_ ∈ _An_ for only finitely many _n_ ∈ N. Equivalently, there is an _n_ ≥ 1 such that whenever _m_ ≥ _n_ , then _9_ ∉ _Am_ , or, that _9_ ∈ _A[c] m_[. In other words, this happens if and only if] _[ 9]_[ ∈][lim inf] _[n]_[→∞] _[A][c] n_[. This proves] the left-hand identity in (2). The second one follows by the same arguments. One may also prove this by applying the left-hand identity with _A[c] n_[.] ∎ 

Before we can formulate the main result in this section, we have to define when an infinite sequence of events is independent. 

**272** 7 Limit Theorems 

**Definition 7.1.17.** A sequence of events _A_ 1, _A_ 2, _. . ._ in A is said to be **independent** ~~provided that for all~~ ~~_n_ ≥ 1 the events~~ ~~_A_~~ 1 ~~,~~ ~~_. . ._ ,~~ ~~_A_~~ _n_ ~~are independent in the sense of~~ Definition 2.2.12. 

**Remark 7.1.18.** Using the method for the proof of eq. (7.3) one may deduce the following “infinite” version of independence. For independent _A_ 1, _A_ 2, _. . ._ follows that 

**==> picture [96 x 29] intentionally omitted <==**

**Remark 7.1.19.** According to Proposition 3.6.7, the independence of random variables and events are linked as follows. 

The random variables _X_ 1, _X_ 2, _. . ._ are independent in the sense of Definition 4.3.4 if and only if for all Borel sets _B_ 1, _B_ 2, _. . ._ in R the preimages _X_ 1[–1][(] _[B]_[1][),] _[ X]_ 2[–1][(] _[B]_[2][),] _[. . .]_[are] independent events as introduced in Definition 7.1.17. 

Now we are in the position to state and prove the main result of this section. 

**Proposition 7.1.20 (Borel–Cantelli lemma).** _Let_ (K, A, P) _be a probability space and let An_ ∈A _, n_ = 1, 2, _. . . ._ 

1. _If_[�][∞] _n_ =1[P][(] _[A][n]_[)][ < ∞] _[, then this implies]_ 

**==> picture [203 x 16] intentionally omitted <==**

2. _For_ _**independent** A_ 1, _A_ 2, _. . . the following is valid. If_[�][∞] _n_ =1[P][(] _[A][n]_[) =][ ∞] _[, then]_ 

**==> picture [74 x 15] intentionally omitted <==**

**Proof:** We start with proving the first assertion. Thus, take arbitrary subsets _An_ ∈A satisfying[�][∞] _n_ =1[P][(] _[A][n]_[)][ < ∞][. Write] 

**==> picture [76 x 28] intentionally omitted <==**

with _Bn_ :=[�][∞] _m_ = _n[A][m]_[. Since] _[ B]_[1][⊇] _[B]_[2][⊇⋯][, property (7) in Proposition 1.2.1 applies, and] together with (5) in the same proposition this leads to 

**==> picture [268 x 27] intentionally omitted <==**

7.1 Laws of Large Numbers **273** 

If _!_ 1, _!_ 2, _. . ._ are non-negative numbers with[�][∞] _n_ =1 _[!][n]_[<][∞][,][then][it][is][known][that] �∞ _m_ = _n[!][m]_[→][0][as] _[n]_[→∞][.][Applying][this][observation][to] _[!][n]_[=][P][(] _[A][n]_[),][assertion][(7.5)][is] a direct consequence of estimate (7.6). Thus, the first part is proven. 

To prove the second assertion we investigate the probability of the complementary event. Here we have 

**==> picture [108 x 28] intentionally omitted <==**

An application of (5) in Proposition 1.2.1 implies 

**==> picture [246 x 27] intentionally omitted <==**

Fix _n_ ∈ N and for _k_ ≥ _n_ set _Bk_ :=[�] _[k] m_ = _n[A] m[c]_[. Then] _[ B][n]_[⊇] _[B][n]_[+1][⊇⋯][, hence by property (7)] in Proposition 1.2.1 it follows that 

**==> picture [240 x 30] intentionally omitted <==**

Here we used in the last step that, according to Proposition 2.2.15, the events _A[c]_ 1[,] _[ A][c]_ 2[,] _[. . .]_[are independent as well. Next we apply the elementary inequality] 

**==> picture [97 x 9] intentionally omitted <==**

for _x_ = P( _Am_ ), and because of[�][∞] _m_ = _n_[P][(] _[A][m]_[) =][ ∞][we arrive at] 

**==> picture [184 x 30] intentionally omitted <==**

Plugging this into estimate (7.7) finally implies 

**==> picture [203 x 19] intentionally omitted <==**

as asserted. 

**==> picture [7 x 6] intentionally omitted <==**

**Remark 7.1.21.** The second assertion in Proposition 7.1.20 remains valid under the weaker condition of pairwise independence. But then the proof becomes more complicated. 

**274** 7 Limit Theorems 

**Corollary 7.1.22.** _Let An_ ∈A _be_ _**independent** events. Then the following are equivalent._ 

**==> picture [154 x 60] intentionally omitted <==**

**Example 7.1.23.** Let ( _Un_ ) _n_ ≥1 be a sequence of independent random variables, uniformly distributed on [0, 1]. Given positive real numbers ( _!n_ ) _n_ ≥1, we define events _An_ by setting _An_ := { _Un_ ≤ _!n_ }. Since the _Un_ s are independent, so are the events _An_ , and Corollary 7.1.22 applies. Because of P( _An_ ) = _!n_ this leads to 

**==> picture [193 x 29] intentionally omitted <==**

or, equivalently, to 

**==> picture [193 x 29] intentionally omitted <==**

For example, we have 

**==> picture [299 x 12] intentionally omitted <==**

**Example 7.1.24.** Let ( _Xn_ ) _n_ ≥1 be a sequence of independent N (0, 1)-distributed random variables and let _cn_ > 0. What probability does the event, to observe infinitely often {| _Xn_ | ≥ _cn_ } , possess? 

_Answer:_ It holds 

**==> picture [228 x 34] intentionally omitted <==**

where 

**==> picture [114 x 33] intentionally omitted <==**

Setting _8_ ( _t_ ) := _t_[–1] e[–] _[t]_[2][/2] , _t_ > 0, then 

**==> picture [188 x 24] intentionally omitted <==**

**275** 

7.1 Laws of Large Numbers 

hence l’Hôpital’s rule implies 

**==> picture [156 x 24] intentionally omitted <==**

The limit comparison test for infinite series tells us that[�][∞] _n_ =1 _[>]_[(] _[c][n]_[)][<][∞][if and only if] �∞ _n_ =1 _[8]_[(] _[c][n]_[)][ < ∞][. Thus, by the definition of] _[ 8]_[ the following are equivalent.] 

**==> picture [187 x 29] intentionally omitted <==**

In other words, we have 

**==> picture [251 x 30] intentionally omitted <==**

For example, if _cn_ = _c_ ~~√~~ ln _n_ for some _c_ > 0, then 

**==> picture [140 x 29] intentionally omitted <==**

if and only if _c_ > ~~√~~ 2. In particular, this yields the following interesting fact: 

**==> picture [152 x 12] intentionally omitted <==**

while for each _c_ > 2 

**==> picture [155 x 12] intentionally omitted <==**

From this we derive 

**==> picture [155 x 25] intentionally omitted <==**

**Example 7.1.25.** In a lottery 6 of 49 numbers are randomly chosen. Find the probability to have infinitely often the six chosen numbers on your lottery ticket. 

_Answer:_ Let _An_ be the event to have in the _n_ th drawing the six chosen numbers on the ticket. We saw (compare Example 1.4.3) that 

**==> picture [90 x 25] intentionally omitted <==**

**276** 7 Limit Theorems 

Consequently, it follows[�][∞] _n_ =1[P][(] _[A][n]_[)] = ∞, and since the _An_ s are independent, Proposition 7.1.20 implies 

**==> picture [105 x 10] intentionally omitted <==**

Therefore, the event to win infinitely often has probability 1. One does only not play long enough! 

**Remark 7.1.26.** Corollary 7.1.22 shows particularly that for independent _An_ s either 

**==> picture [171 x 16] intentionally omitted <==**

Because of Proposition 7.1.16 the same is valid for the lower limit. Here operate socalled 0-1 laws, which, roughly spoken, assert the following. Whenever the occurrence or nonoccurrence of an event is independent of the first finitely many results, then such events occur either with probability 0 or 1. For example, the occurrence or nonoccurrence of the lower or upper limit is completely independent of what had happened during the first _n_ results, _n_ ≥ 1. 

## **7.1.4 Weak Law of Large Numbers** 

Given random variables _X_ 1, _X_ 2, _. . ._ let 

**==> picture [210 x 10] intentionally omitted <==**

be the sum of the first _n_ values. One of the most important questions in Probability Theory is that about the behavior of _Sn_ as _n_ →∞. Suppose we play a series of games and _Xj_ denotes the loss or the gain in game _j_ ≥ 1. Then _Sn_ is nothing else than the total loss or gain after _n_ games. Also recall the random walk presented in Example 4.1.7. Set _Xj_ = –1 if in step _j_ the particle jumps to the left and _Xj_ = 1, otherwise. Then _Sn_ is the point in Z where the particle is located after _n_ jumps. 

Let us come back to the general case. We are given arbitrary independent and identical distributed random variables _X_ 1, _X_ 2, _. . ._ . Recall that “identically distributed” says that they possess all the same probability distribution. Set _Sn_ = _X_ 1 + ⋯ + _Xn_ . A first result gives some information about the behavior of the arithmetic mean _Sn_ / _n_ as _n_ →∞. 

**Proposition 7.1.27 (Weak law of large numbers).** _Let X_ 1, _X_ 2, _. . . be independent identically distributed random variables with (common) expected value ,_ ∈ R _. If %_ > 0 _, then it follows that_ 

**==> picture [106 x 24] intentionally omitted <==**

**277** 

7.1 Laws of Large Numbers 

**Proof:** We prove the result with only an additional condition, namely that _X_ 1, and hence all _Xj_ , possess a finite second moment. The result remains true without this condition, but then its proof becomes significantly more complicated. 

From (3) in Proposition 5.1.36 we derive 

**==> picture [254 x 24] intentionally omitted <==**

Furthermore, by the independence of the _Xj_ s, property (iv) in Proposition 5.2.15 also gives 

**==> picture [172 x 24] intentionally omitted <==**

Consequently, inequality (7.2) implies 

**==> picture [145 x 24] intentionally omitted <==**

and the desired assertion follows by 

**==> picture [167 x 24] intentionally omitted <==**

∎ 

**Remark 7.1.28.** The type of convergence appearing in Proposition 7.1.27 is usually called **convergence in probability** . More precisely, given random variables _Y_ 1, _Y_ 2, _. . ._ , they converge in probability to some random variable _Y_ provided that for each _%_ > 0 

**==> picture [99 x 14] intentionally omitted <==**

Hence, in this language the weak law of large numbers asserts that _Sn_ / _n_ converges in probability to a random variable _Y_ , which is the constant _,_ . 

_Interpretation of Proposition 7.1.27 :_ Fix _%_ > 0 and define events _An_ , _n_ ≥ 1, by 

**==> picture [134 x 24] intentionally omitted <==**

Then Proposition 7.1.27 implies lim _n_ →∞ P( _An_ ) = 1. Hence, given _$_ > 0, then there is an _n_ 0 = _n_ 0( _%_ , _$_ ) such that P( _An_ ) ≥ 1– _$_ whenever _n_ ≥ _n_ 0. In other words, if _n_ is sufficiently large, then with high probability (recall, _,_ is the expected value of the _Xj_ s) 

**==> picture [98 x 30] intentionally omitted <==**

**278** 7 Limit Theorems 

This confirms once more the interpretation of the expected value as (approximative) arithmetic mean of the observed values, provided that we execute the same experiment arbitrarily often and the results do not depend on each other. 

## **7.1.5 Strong Law of Large Numbers** 

Proposition 7.1.27 does not imply _Sn_ / _n_ → _,_ in the usual sense. It only asserts the convergence of _Sn_ / _n_ in probability, which, in general, does not imply a pointwise convergence. The following theorem shows that, nevertheless, a strong type of convergence takes place. The proof of this result is much more complicated than that of Proposition 7.1.27. Therefore, we cannot present it in the scope of this book, and we refer to [Dur10], Section 2.4, for a proof. 

**Proposition 7.1.29 (Strong law of large numbers).** _Let X_ 1, _X_ 2, _. . . be a sequence of independent identically distributed random variables with expected value ,_ = E _X_ 1 _. If Sn is defined by eq._ (7.8) _, then_ 

**==> picture [129 x 24] intentionally omitted <==**

**Remark 7.1.30.** Given random variables _Y_ 1, _Y_ 2, _. . ._ and _Y_ , one says that the _Yn_ s converge to _Y_ **almost surely** , if 

**==> picture [214 x 18] intentionally omitted <==**

Thus, Proposition 7.1.29 asserts that _Sn_ / _n_ converges almost surely to a random variable _Y_ , which is constant _,_ . 

**Remark 7.1.31.** Proposition 7.1.29 allows the following interpretation. There exists a subset K0 in the sample space K with P(K0) = 1 such that for all _9_ ∈ K0 and all _%_ > 0, there is an _n_ 0 = _n_ 0( _%_ , _9_ ) with 

**==> picture [62 x 24] intentionally omitted <==**

whenever _n_ ≥ _n_ 0. 

In other words, with probability one the following happens: given _%_ > 0, then there is a certain _n_ 0 depending on _9_ , hence being random, such that for _n_ ≥ _n_ 0 the arithmetic mean _Sn_ / _n_ is in an _%_ -neighborhood of _,_ and never leaves it again. 

Let us emphasize once more that _Sn_ / _n_ is random, hence _Sn_ / _n_ may attain different values for a different series of experiments. Nevertheless, starting from a certain point, which may be different for different experiments, the arithmetic mean of the first _n_ results will be in ( _,_ – _%_ , _,_ + _%_ ). 

7.1 Laws of Large Numbers **279** 

When we introduced probability measures in Section 1.1.3, we claimed that the number P( _A_ ) may be regarded as limit of the relative frequencies of the occurrence of _A_ . As a first consequence of Proposition 7.1.29 we show that this is indeed true. 

**Proposition 7.1.32.** _Suppose a random experiment is described by a probability space_ (K, A, P) _. Execute this experiment arbitrarily often. Given an event A_ ∈A _, let rn_ ( _A_ ) _be the relative frequency of A in n trials as defined in eq._ (1.1) _. Then almost surely_ 

**==> picture [73 x 14] intentionally omitted <==**

**Proof:** Define random variables _X_ 1, _X_ 2, _. . ._ as follows. Set _Xj_ = 1 if _A_ occurs in trial _j_ , while _Xj_ = 0 otherwise. Since the experiments are executed independently of each other, the _Xj_ s are independent as well. Moreover, we execute every time exactly the same experiment, hence the _Xj_ s are also identically distributed. 

By the definition of the _Xj_ s, 

**==> picture [46 x 21] intentionally omitted <==**

Thus, it remains to evaluate _,_ = E _Xj_ . To this end observe that the _Xj_ s are _B_ 1, _p_ - distributed with success probability _p_ = P( _A_ ). Recall that _Xj_ = 1 if and only if _A_ occurs in experiment _j_ , and since the experiment is described by (K, A, P), the probability for _Xj_ being one is P( _A_ ). Consequently, E _Xj_ = P( _A_ ). 

Proposition 7.1.29 now implies that almost surely 

**==> picture [140 x 21] intentionally omitted <==**

This completes the proof. 

∎ 

What does happen in the case that the _Xj_ s do not possess an expected value? Does then _Sn_ / _n_ converge nevertheless? If this is so, could we take this limit as a “generalized” expected value? The next proposition shows that such an approach does not work. 

**Proposition 7.1.33.** _Let X_ 1, _X_ 2, _. . . be independent and identically distributed with_ E| _X_ 1| = ∞ _. Then it follows that_ 

**==> picture [131 x 24] intentionally omitted <==**

For example, if we take an independent sequence ( _Xj_ ) _j_ ≥1 of Cauchy distributed random variables, then their arithmetic means _Sn_ / _n_ will diverge almost surely. 

**280** 7 Limit Theorems 

**Remark 7.1.34.** Why does one need a **weak** law of large numbers when there exists a **strong** one? This question is justified, and in fact, in the situation described in this book the weak law is a consequence of the strong one, thus, it is not necessarily needed. 

The situation is different if one investigates independent, but not necessarily identically distributed, random variables. Then there are sequences _X_ 1, _X_ 2, _. . ._ satisfying the weak law but not the strong one.[2] 

Let us state two applications of Proposition 7.1.29, one taken from Numerical Mathematics, the other from Number Theory. 

**Example 7.1.35 (Monte Carlo method for integrals).** Suppose we are given a quite “complicated” function _f_ : [0, 1] _[n]_ → R. The task is to find the numerical value of 

**==> picture [188 x 36] intentionally omitted <==**

For large _n_ this can be a highly nontrivial problem. One way to overcome this difficulty is to use a probabilistic approach that is based on the strong law of large numbers. 

To this end, choose an independent sequence _U_[⃗] 1, _U_[⃗] 2, _. . ._ of random vectors uniformly distributed on [0, 1] _[n]_ . For example, such a sequence can be constructed as follows. Take independent _U_ 1, _U_ 2, _. . ._ uniformly distributed on[3] [0, 1] and build random vectors by _U_[⃗] 1 = ( _U_ 1, _. . ._ , _Un_ ), _U_[⃗] 2 = ( _Un_ +1, _. . ._ , _U_ 2 _n_ ), and so on. 

**Proposition 7.1.36.** _As above, let U_[⃗] 1, _U_[⃗] 2, _. . . be independent random vectors uniformly distributed on_ [0, 1] _[n] . Given an integrable function f_ : [0, 1] _[n]_ → R _, then, with probability one,_ 

**==> picture [130 x 34] intentionally omitted <==**

**Proof:** Set _Xj_ := _f_ ( _U_[⃗] _j_ ), _j_ = 1, 2, _. . ._ . By construction, the _Xj_ s are independent and identically distributed random variables. Proposition 3.6.18 implies (compare also Example 3.6.21) that the distribution densities of the random vectors _U_[⃗] _j_ are given by 

**==> picture [96 x 29] intentionally omitted <==**

> **2** In the case of nonidentically distributed _Xj_ s one investigates if _n_[1] � _nj_ =1[(] _[X][j]_[–][ E] _[X][j]_[) converges][to zero] either in probability (weak law) or almost surely (strong law). 

> **3** Use the methods developed in Section 4.4 to construct such _Uj_ s. 

**281** 

7.1 Laws of Large Numbers 

As already mentioned in Remark 5.3.5, formula (5.38), stated for a function of two variables, also holds for functions of _n_ variables, _n_ ≥ 1 arbitrary. This implies 

**==> picture [180 x 30] intentionally omitted <==**

Thus, Proposition 7.1.29 applies and leads to 

**==> picture [274 x 40] intentionally omitted <==**

as asserted. 

∎ 

**Remark 7.1.37.** The numerical application of the preceding proposition is as follows. Choose independent numbers _u_[(] _i[j]_[)][, 1][≤] _[i]_[≤] _[n]_[, 1][≤] _[j]_[≤] _[N]_[, uniformly distributed on [0, 1]] and set 

**==> picture [128 x 31] intentionally omitted <==**

Proposition 7.1.36 asserts that _RN_ ( _f_ ) converges almost surely to � _f_ ( _x_ ) d _x_ . Thus, if [0,1] _[n] N_ ≥ 1 is large, then _RN_ ( _f_ ) may be taken as approximative value for � _f_ ( _x_ ) d _x_ . [0,1] _[n]_ 

If we apply Proposition 7.1.36 to the indicator function of a Borel set _B_ ⊆ [0, 1] _[n]_ , that is, we choose _f_ = 1 _B_ with 1 _B_ as in Definition 3.6.14, then with probability 1 it follows that 

**==> picture [276 x 34] intentionally omitted <==**

This provides us with a method to determine the volume vol _n_ ( _B_ ), even for quite “complicated” Borel sets _B_ ⊆ R _[n]_ . 

**Example 7.1.38 (Normal numbers).** As we saw in Section 4.3.1, each _x_ ∈ [0, 1) admits a representation as binary fraction _x_ = 0. _x_ 1 _x_ 2 ⋯ with _xj_ ∈ {0, 1}. Take some fixed _x_ ∈ [0, 1) with binary representation _x_ = 0. _x_ 1 _x_ 2 ⋯ . Then one may ask whether in the binary representation of _x_ one of the numbers 0 or 1 occurs more frequently than the other one. Or do both numbers possess the same frequency, at least on average? 

To investigate this question, for _n_ ∈ N set 

_a_[0] _n_[(] _[x]_[) := #{] _[k]_[ ≤] _[n]_[ :] _[ x][k]_[= 0}] and _a_[1] _n_[(] _[x]_[) := #{] _[k]_[ ≤] _[n]_[ :] _[ x][k]_[= 1} ,] _x_ = 0. _x_ 1 _x_ 2 ⋯ 

Thus, _a_[0] _n_[(] _[x]_[)][is][the][frequency][of][the][number][0][among][the][first] _[n]_[positions][in][the] representation of _x_ . 

**282** 7 Limit Theorems 

**Definition 7.1.39.** A number _x_ ∈ [0, 1) is said to be **normal** (with respect to base 2) if 

lim _a_[0] _n_[(] _[x]_[)] = lim _a_[1] _n_[(] _[x]_[)] =[1] _n_ →∞ _n n_ →∞ _n_ 2[.] 

In other words, a number _x_ ∈ [0, 1) is normal with respect to base 2 if, on average, in its binary representation the frequency of 0, and hence also of 1, equals 1/2. Are there many normal numbers as, for example, _x_ = 0.0101010 ⋯ or maybe only a few ones? Answer gives the next proposition. 

**Proposition 7.1.40.** _Let_ P _be the uniform distribution on_ [0, 1] _. Then there is a subset M_ ⊆ [0, 1) _with_ P( _M_ ) = 1 _such that all x_ ∈ _M are normal with respect to base_ 2 _._ 

**Proof:** Define random variables _Xk_ : [0, 1) → R, _k_ = 0, 1, _. . ._ , by _Xk_ ( _x_ ) := _xk_ whenever _x_ = 0. _x_ 1 _x_ 2 ⋯ . Proposition 4.3.3 tells us that the _Xk_ s are independent with P{ _Xk_ = 0} = 1/2 and P{ _Xk_ = 1} = 1/2. Recall that the underlying probability measure P on [0, 1] is the uniform distribution. By the definition of the _Xk_ s it follows that 

**==> picture [228 x 12] intentionally omitted <==**

Since E _X_ 1 = 1/2, Proposition 7.1.29 implies the existence of a subset _M_ ⊆ [0, 1) with P( _M_ ) = 1 such that for _x_ ∈ _M_ it follows that 

**==> picture [142 x 22] intentionally omitted <==**

Since _a_[0] _n_[(] _[x]_[) =] _[ n]_[ –] _[ a]_[1] _n_[(] _[x]_[), this completes the proof.] 

**==> picture [7 x 6] intentionally omitted <==**

**Remark 7.1.41.** The previous considerations do not depend on the fact that the base of the representation was 2. It extends easily to representations with respect to any base _b_ ≥ 2. Here, the definition of normal numbers has to be extended slightly. Fix _b_ ≥ 2. Each _x_ ∈ [0, 1) admits the representation _x_ = 0. _x_ 1 _x_ 2 ⋯ where _xj_ ∈ {0, _. . ._ , _b_ –1} provided _xk_ that _x_ =[�][∞] _k_ =1 _b[k]_[. To make this representation unique we do not allow representations] _x_ = 0. _x_ 1 _x_ 2 ⋯ where for some _k_ 0 ∈ N we have _xk_ = _b_ – 1 whenever _k_ ≥ _k_ 0. 

Then a number _x_ is said to be normal with respect to the base _b_ ≥ 2 if for all _ℓ_ = 0, _. . . b_ – 1 

**==> picture [177 x 22] intentionally omitted <==**

Similar methods as used in the proof of Proposition 7.1.40 show that there is a set _Mb_ ⊂ [0, 1] with P( _Mb_ ) = 1 such that all _x_ ∈ _Mb_ are normal with respect to base _b_ . 

**283** 

7.2 Central Limit Theorem 

Letting _M_ =[�][∞] _b_ =2 _[M][b]_[, then property (5) (Boole’s inequality) in Proposition 1.2.1 easily] gives P( _M_ ) = 1. Numbers _x_ ∈ _M_ are **completely normal** , which says that they are normal for any base _b_ ≥ 2. Again we see that with respect to the uniform distribution on [0, 1] almost all numbers are completely normal. 

## **7.2 Central Limit Theorem** 

Why does the normal distribution play such an important role in Probability Theory and why are so many observed random phenomenons normally distributed? The reason for this is the central limit theorem, which we are going to present in this section. 

Regard a sequence of independent and identically distributed random variables ( _Xj_ ) _j_ ≥1 with finite second moment. As in eq. (7.8) let _Sn_ be the sum of _X_ 1, _. . ._ , _Xn_ . For example, if _Xj_ is the loss or gain in the _j_ th game, then _Sn_ is the total loss or gain after _n_ games. Which probability distribution does _Sn_ possess? Theoretically, this can be evaluated by the convolution formulas stated in Section 4.5. But practically, this is mostly impossible; imagine, we want to determine the distribution of the sum of 100 rolls with a fair die. Therefore, one is very interested in asymptotic statements about the distribution of _Sn_ . 

To get a clue about possible asymptotic distributions of _Sn_ , take independent _B_ 1, _p_ - distributed _Xj_ s. In this case, the distribution of _Sn_ is known to be _Bn_ , _p_ . 

For example, if _p_ = 0.4 and _n_ = 30, then P{ _Sn_ = _k_ } = _Bn_ , _p_ ({ _k_ }), _k_ = 0, _. . ._ , 30, may be described in Fig. 7.1. 

The summit of the diagram occurs at _k_ = 12, which is the expected value of _S_ 30. Enlarging the number of trials leads to a shift of the summit to the right. At the same time, the height of the summit becomes smaller. 

The shape of the diagram in Figure 7.1 lets us suggest that sums of independent, identically distributed random variables are “almost” normally distributed. If this is so, which expected value and which variance would the approximating normal distribution possess? 

**==> picture [18 x 128] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.14<br>0.12<br>0.10<br>0.08<br>0.06<br>0.04<br>0.02<br>0.00<br>**----- End of picture text -----**<br>


**==> picture [173 x 129] intentionally omitted <==**

**Figure 7.1:** Probability mass function of _Bn_ , _p_ , _n_ = 30 and _p_ = 0.4. 

**284** 7 Limit Theorems 

Let us investigate this question in the general setting. Thus, we are given a sequence ( _Xj_ ) _j_ ≥1 of independent identically distributed random variables with finite second moment and with _,_ = E _X_ 1 and _3_[2] = V _X_ 1 > 0. If, as before, _Sn_ = _X_ 1 + ⋯ + _Xn_ , then 

**==> picture [116 x 11] intentionally omitted <==**

Consequently, if we conjecture that _Sn_ is “approximative” normally distributed, then the normalized sum ( _Sn_ – _n,_ )/ _3_ ~~[√]~~ _n_ should be “approximative” N (0, 1)-distributed. Recall that Propositions 5.1.36 and 5.2.15 imply 

**==> picture [176 x 24] intentionally omitted <==**

The question about the possible limit of the normalized sums ( _Sn_ – _n,_ )/ _3_ ~~[√]~~ _n_ remained open for long time. In 1718 Abraham de Moivre investigated the limit behavior for a special case of binomial distributed random variables. As limit he found some infinite series, not a concrete function. In 1808 the American scientist and mathematician Robert Adrain published a paper where for the first time the normal distribution occurred. A year later, independently of the former work, Carl Friedrich Gauß used the normal distribution for error estimates. In 1812 Pierre-Simon Laplace proved that the normalized sums of independent binomial distributed random variables approximate the normal distribution. Later on, Andrei Andreyevich Markov, Aleksandr Mikhailovich Lyapunov, Jarl Waldemar Lindeberg, Paul Lévy, and other mathematicians continued the work of De Moivre and Laplace. In particular, they showed that the normal distribution occurs **always** as a limit, not only for binomial distributed random variables. The only assumption is that the random variables possess a finite second moment. We refer to the very interesting book [Fis11] for further reading about the history of normal approximation. 

It remains the question in which sense does ( _Sn_ – _n,_ )/ _3_ ~~[√]~~ _n_ converge to the standard normal distribution. To answer this we have to introduce the concept of the **convergence in distribution** . 

**Definition 7.2.1.** Let _Y_ 1, _Y_ 2, _. . ._ and _Y_ be random variables with distribution functions[4] _F_ 1, _F_ 2, _. . ._ and _F_ . The sequence ( _Yn_ ) _n_ ≥1 **converges** to _Y_ **in distribution** provided that 

**==> picture [278 x 15] intentionally omitted <==**

D In this case one writes _Yn_ �→ _Y_ . 

**4** _Fn_ ( _t_ ) = P{ _Yn_ ≤ _t_ }, _t_ ∈ R. 

7.2 Central Limit Theorem **285** 

**Remark 7.2.2.** An alternative way to formulate property (7.9) is as follows: 

**==> picture [225 x 14] intentionally omitted <==**

Without proof we state two other characterizations of convergence in distribution. 

D **Proposition 7.2.3.** _One has Yn_ �→ _Y if and only if for all bounded continuous functions f_ : R → R 

**==> picture [84 x 15] intentionally omitted <==**

_Furthermore, this is also equivalent to_ 

**==> picture [115 x 16] intentionally omitted <==**

_for all closed subsets A_ ⊆ R _._ 

If the distribution function of _Y_ is continuous, that is, we have P{ _Y_ = _t_ } = 0 for all D _t_ ∈ R, then _Yn_ �→ _Y_ is equivalent to lim _n_ →∞ _Fn_ ( _t_ ) = _F_ ( _t_ ) for **all** _t_ ∈ R. Besides, in this case, the type of convergence is stronger as the next proposition shows. 

**Proposition 7.2.4.** _Let Y_ 1, _Y_ 2, _. . . and Y be random variables with_ P{ _Y_ = _t_ } = 0 _for all_ D _t_ ∈ R _. Then Yn_ �→ _Y implies that the distribution functions converge uniformly, that is,_ 

**==> picture [194 x 38] intentionally omitted <==**

We have now all notations and definitions that are necessary to formulate the central limit theorem. Mostly, this theorem is proved via properties of so-called characteristic functions (see Chapter 3 of [Dur10] for such a proof). For alternative proofs using properties of moment generating functions we refer to [Ros14] and [Gha05]. 

**Proposition 7.2.5 (Central limit theorem).** _Let_ ( _Xj_ ) _j_ ≥1 _be a sequence of independent identically distributed random variables with finite second moment. Let , be the expected value of the Xjs and let 3_[2] > 0 _be their variance. Then for the sums Sn_ = _X_ 1 + ⋯ + _Xn it follows that_ 

**286** 7 Limit Theorems 

**==> picture [204 x 24] intentionally omitted <==**

_Here Z is an_ N (0, 1) _-distributed random variable._ 

Since the limit _Z_ in statement (7.10) is a continuous random variable, Proposition 7.2.4 applies, and the central limit theorem may also be formulated as follows. 

**Proposition 7.2.6.** _Suppose_ ( _Xj_ ) _j_ ≥1 _and Sn are as in Proposition 7.2.5. Then it follows that_ 

**==> picture [284 x 75] intentionally omitted <==**

**Remark 7.2.7.** Recall that I denotes the distribution function of the standard normal distribution as introduced in eq. (1.62). Thus, another way to write eq. (7.11) is as follows: 

**==> picture [154 x 24] intentionally omitted <==**

Our next objective is another reformulation of eq. (7.12). If we set _a_[′] = _a 3_[√] _n_ + _n,_ and _b_[′] = _b 3_[√] _n_ + _n,_ , then these numbers depend on _n_ ∈ N. But since the convergence in eq. (7.12) is uniform, we may replace _a_ and _b_ by _a_[′] and _b_[′] , respectively and obtain 

**==> picture [295 x 24] intentionally omitted <==**

Here, as before, _Z_ denotes a standard normally distributed random variable. For a final reformulation set 

**==> picture [74 x 11] intentionally omitted <==**

Then eq. (7.13) is equivalent to 

**==> picture [273 x 18] intentionally omitted <==**

By Proposition 4.2.3, the random variables _Zn_ are N ( _n,_ , _n3_[2] )-distributed, which allows us to interpret eq. (7.13), or eq. (7.14), as follows. If _,_ = E _Xj_ and _3_[2] = V _Xj_ , then for large _n_ , the sum _Sn_ is “approximative” N � _n,_ , _n3_[2][�] -distributed. 

**287** 

7.2 Central Limit Theorem 

In other words, for –∞≤ _a_ < _b_ ≤∞ it follows that 

**==> picture [180 x 24] intentionally omitted <==**

_Interpretation:_ We emphasize once more that the central limit theorem is valid for **all** sequences of independent identically distributed random variables possessing a second moment. For example, it is true for _Xj_ s that are binomial distributed, for _Xj_ s being exponentially distributed, and so on. Thus, no matter how the random variables with second moment are distributed, all their normalized sums possess the same limit, the normal distribution. This explains the outstanding role of the normal distribution. 

The deeper reason for this phenomenon is that _Sn_ may be viewed as the superposition of many “small” independent errors or perturbations, all of the same kind.[5] Although each perturbation is distributed according to P _X_ 1 , the independent superposition of the perturbations leads to the fact that the final result is approximative normally distributed. This explains why so many random phenomena may be described by normally distributed random variables. 

**Remark 7.2.8 (Continuity correction).** A slight technical problem arises in the case of discrete random variables _Xj_ . Then the _Sn_ s are discrete as well, hence their distribution functions _Fn_ have jumps. If these noncontinuous _Fn_ s approximate the continuous function I, then there occur certain errors at the points where the jumps of _Fn_ are. To understand the problem, assume that the _Xj_ s possess values in Z, then _Sn_ is also Z-valued, hence for any 0 ≤ _h_ < 1, and all integers _k_ < _l_ , it follows that 

**==> picture [145 x 10] intentionally omitted <==**

Consequently, for each such number _h_ , the value 

**==> picture [136 x 24] intentionally omitted <==**

may be taken as normal approximation of the above probability. Which number _h_ < 1 should be chosen? 

To answer this question observe the following. If _l_ < _m_ < _k_ , then 

**==> picture [196 x 10] intentionally omitted <==**

> **5** The central limit theorem also holds for not necessarily identically distributed random variables provided that all “errors” become uniformly small. That is, one has to exclude that certain errors are dominating the other ones. 

**288** 7 Limit Theorems 

which is approximated by 

**==> picture [290 x 24] intentionally omitted <==**

Thus, in order to get neither an overlap nor a gap between _m_ +1– _h_ – _n,_ and _m_ + _h_ – _n,_ , it is customary to choose _h_ = 0.5. This leads to the following definition. 

**Definition 7.2.9.** Suppose _X_ 1, _X_ 2, _. . ._ are independent identically distributed with values in Z. Then the corrected normal approximation is given by 

**==> picture [216 x 24] intentionally omitted <==**

It is called **continuity correction** or **histogram correction** for the normal approximation. In a similar way, one corrects the approximation for infinite ~~intervals by~~ 

**==> picture [114 x 24] intentionally omitted <==**

and by 

**==> picture [275 x 24] intentionally omitted <==**

The next result tells us that the continuity correction is only needed for small _n_ s. 

**Proposition 7.2.10.** _For all x_ ∈ R _and h_ ∈ R _it follows that_ 

**==> picture [174 x 24] intentionally omitted <==**

**Proof:** The mean value theorem of Calculus implies the existence of an intermediate value _._ in � _x_ – _3_ | _h_ ~~[√]~~ |– _nn,_ , _[x]_[+] _3_[|] _[h]_ ~~[√]~~[|][–] _n[n][,]_ � such that 

**==> picture [180 x 24] intentionally omitted <==**

Using 

**==> picture [110 x 23] intentionally omitted <==**

this proves the asserted estimate. 

**==> picture [7 x 6] intentionally omitted <==**

7.2 Central Limit Theorem **289** 

**Remark 7.2.11.** An application of Proposition 7.2.10 with _x_ = _k_ or _x_ = _l_ , and with _h_ = ±0.5, shows that the improvement by the continuity correction is at most of order _n_[–1/2] . Thus, it is no longer needed for large _n_ . 

**Example 7.2.12.** Roll a fair die _n_ times. Let _Sn_ be the sum of the _n_ rolls. In view of eq. (7.14), this sum _Sn_ is approximately N � 72 _n_[,][35] 12 _[n]_ � distributed. In other words, it follows that 

**==> picture [249 x 35] intentionally omitted <==**

Moreover, this convergence takes place uniformly for all _a_ < _b_ . Therefore, at least for large _n_ , the right-hand side of the last equation may be taken as approximative value of the left-hand one. 

At first, we consider an example with a small number of trials. We roll a die three times and ask for the probability of the event {7 ≤ _S_ 3 ≤ 8}. Let us compare the exact value 

**==> picture [112 x 21] intentionally omitted <==**

with the one we get by applying the central limit theorem. Without continuity correction, the approximative value is 

**==> picture [184 x 30] intentionally omitted <==**

while an application of the continuity correction leads to 

**==> picture [206 x 29] intentionally omitted <==**

We see the improvement using the continuity correction. 

Next we treat an example with large _n_ . Let us investigate once more Example 7.1.6, but this time from the point of view of the central limit theorem. Choose again _n_ = 10[3] , _a_ = – ~~√~~[100] 35000 ~~√~~ 12[and] _[ b]_[ =] ~~√~~[100] 35000 ~~√~~ 12[. Then it follows that] 

**==> picture [205 x 35] intentionally omitted <==**

As we see, the use of the central limit theorem improves considerably the bound 0, 709 obtained by Chebyshev’s inequality. 

**Example 7.2.13.** We investigate once more the model of a random walk on Z as presented in Example 4.1.7. What does the central limit theorem imply in this case? To 

**290** 7 Limit Theorems 

simplify the calculations let us assume _p_ = 1/2, that is, jumps to the left and to the right are equally likely. Thus, if _Xj_ = –1 if the particle jumps to the left in step _j_ and _Xj_ = 1 otherwise, then P{ _Xj_ = –1} = P{ _Xj_ = 1} = 1/2 and _Sn_ = _X_ 1 + ⋯ + _Xn_ is the position of the particle after _n_ jumps. Moreover, by assumption the _Xj_ s are independent and, of course, identically distributed. Thus, the central limit theorem applies with _,_ = E _X_ 1 = 0 and with _3_[2] = V _X_ 1 = 1. Consequently, _Sn_ is approximately N (0, _n_ )-distributed. More precisely, we have 

**==> picture [180 x 35] intentionally omitted <==**

For instance, if _a_ = –2 and _b_ = 2, then it follows that 

**==> picture [238 x 35] intentionally omitted <==**

Keep in mind that the possible values of _Sn_ are between – _n_ and _n_ . But in realness, with probability greater than 0.95, the position of the particle will be in the much smaller interval [–2[√] _n_ , 2[√] _n_ ]. 

**Example 7.2.14 (Round-off errors).** Many calculations in a bank, for instance of interest, lead to amounts that are not integral in cents. In this case the bank rounds the calculated value either up or down, whether the remainder is larger or smaller than 0.5 cents. For example, if the calculations lead to $12.837, then the bank transfers $12.84. Thus, in this case, the bank loses 0.3 cents. This seems to be a small amount, but if, for example, the bank performs 10[6] calculations per day, the total loss or gain could sum up to an amount of $5000.00. But does this really happen? 

_Answer:_ Theoretically, the rounding procedure could lead to huge losses or gains of the bank. But, as the central limit theorem shows, in reality such a scenario is extremely unlikely. To make this more precise, we use the following model. Let _Xj_ be the loss or gain (in cents) of the bank in calculation _j_ . Then the _Xj_ are independent and uniformly distributed on [–0.5, 0.5]. Thus, the total loss or gain after _n_ calculations equals _Sn_ = _X_ 1 + ⋯ + _Xn_ . By Propositions 5.1.25 and 5.2.23 we know that 

**==> picture [144 x 21] intentionally omitted <==**

hence, if _a_ < _b_ , the central limit theorem implies 

**==> picture [191 x 35] intentionally omitted <==**

**291** 

7.2 Central Limit Theorem 

For example, if _n_ = 10[6] , then taking _a_ = √12 and _b_ = ∞, this leads to 

**==> picture [269 x 36] intentionally omitted <==**

which is an extremely small probability. By symmetry, it also follows that 

**==> picture [198 x 35] intentionally omitted <==**

In a similar way one obtains 

**==> picture [245 x 26] intentionally omitted <==**

This shows that even for many calculations, in our case 10[6] ones, the probability for a loss or gain of more than $5 is very unlikely. Recall that theoretically an amount of $5000.00 would be possible. 

## **Special Cases of the Central Limit Theorem:** 

_Binomial distributed random variables:_ In 1738 De Moivre, and later on in 1812 Laplace, investigated the normal approximation of binomial distributed[6] random variables. This was the starting point for the investigation of general central limit theorems. Let us state their result. 

**Proposition 7.2.15 (De Moivre–Laplace theorem).** _Let Xj be independent B_ 1, _pdistributed random variables. Then their sums Sn_ = _X_ 1 + ⋯ + _Xn satisfy_ 

**==> picture [272 x 35] intentionally omitted <==**

**Proof:** Recall that for a _B_ 1, _p_ -distributed random variable _X_ we have _,_ = E _X_ = _p_ and _3_[2] = V _X_ = _p_ (1 – _p_ ). Consequently, Proposition 7.2.6 applies and leads to eq. (7.16). ∎ 

**Remark 7.2.16.** By Corollary 4.6.2 we know that _Sn_ = _X_ 1 + ⋯ + _Xn_ is _Bn_ , _p_ -distributed. Consequently, eq. (7.16) may also be written as 

**==> picture [189 x 35] intentionally omitted <==**

> **6** De Moivre investigated sums of _B_ 1,1/2-distributed random variables while Laplace treated _B_ 1, _p_ - distributed ones for general 0 ≤ _p_ ≤ 1. 

**292** 7 Limit Theorems 

where 

**==> picture [158 x 30] intentionally omitted <==**

Another way to formulate the De Moivre–Laplace theorem is as follows. For “large” _n_ , _Sn_ is approximative N ( _np_ , _np_ (1 – _p_ ))-distributed. That is, if 0 ≤ _l_ < _m_ ≤ _n_ , then 

**==> picture [294 x 29] intentionally omitted <==**

Since the sums _Sn_ are integer-valued, the continuity correction should be applied for small _n_ s, that is, on the right-hand side of eq. (7.17) the numbers _m_ and _l_ should be replaced by _m_ + 0.5 and _l_ by _l_ – 0.5, respectively. 

**Example 7.2.17.** Play a series of games with success probability 0 < _p_ < 1. Let _!_ ∈ (0, 1) be a given security probability, and _m_ ∈ N is some integer. How many games one has to play in order to have with probability greater than or equal to 1 – _!_ at least _m_ times success? 

_Answer:_ Define random variables _Xj_ by setting _Xj_ = 1 when winning game _j_ , while _Xj_ = 0 in the case of losing it. Then the _Xj_ s are independent and _B_ 1, _p_ -distributed. Hence, if _Sn_ = _X_ 1 + ⋯ _Xn_ , then the above question may be formulated as follows. What is the smallest _n_ ∈ N for which 

**==> picture [212 x 9] intentionally omitted <==**

By Corollary 4.6.2, the sum _Sn_ is _Bn_ , _p_ -distributed and, therefore, estimate (7.18) transforms to 

**==> picture [230 x 28] intentionally omitted <==**

Thus, the “exact” answer to the above question is as follows. Choose the minimal _n_ ≥ 1 for which estimate (7.19) is valid. 

**Remark 7.2.18.** For large _m_ it may be a difficult task to determine the minimal _n_ satisfying estimate (7.19). Therefore, one looks for an “approximative” approach via Proposition 7.2.15. Rewriting estimate (7.18) as 

**==> picture [157 x 29] intentionally omitted <==**

**293** 

7.2 Central Limit Theorem 

an “approximative” condition for _n_ is 

**==> picture [196 x 30] intentionally omitted <==**

Given _"_ ∈ (0, 1), let us define[7] _u"_ by I( _u"_ ) = _"_ . Consequently, the approximative solution of the above question is to choose the minimal _n_ ≥ 1 satisfying 

**==> picture [212 x 23] intentionally omitted <==**

For “small” _n_ we have to modify the previous approach slightly. Here we have to use the continuity correction. In view of eq. (7.15) the condition is now 

leading to 

**==> picture [229 x 87] intentionally omitted <==**

Let us explain Remark 7.2.18 with the help of a concrete example. 

**Example 7.2.19.** Find the minimal _n_ ≥ 1 such that, rolling a fair die _n_ times, one observes with probability greater than or equal to 0.9 at least 100 times the number 6 ? The “exact” answer is, choose the minimal _n_ ≥ 1 satisfying 

**==> picture [125 x 29] intentionally omitted <==**

Numerical calculations give that the left-hand side equals 0.897721 if _n_ = 670, and it is 0.900691 if _n_ = 671. Thus, in order to observe, with probability greater than 0.9, the number “6” at least 100 times, one has to roll the die at least 671 times. 

Let us compare this result with the one that we obtain by the approximative approach. First we approximate _Sn_ directly, that is, without applying the continuity correction. Here estimate (7.20) says that we have to look for the minimal _n_ ≥ 1 satisfying 

**==> picture [224 x 23] intentionally omitted <==**

> **7** Later on, in Section 8.4.3, these numbers _u"_ will play an important role; compare also Definition 8.4.5. 

**294** 7 Limit Theorems 

Since 

**==> picture [197 x 23] intentionally omitted <==**

the smallest _n_ satisfying estimate (7.22) is 666. 

Applying the continuity correction, by estimate (7.21), condition (7.22) has to be replaced by 

**==> picture [116 x 24] intentionally omitted <==**

The left-hand side equals 1.27757 for _n_ = 671 and 1.29387 if _n_ = 672. Consequently, this type of approximation gives the (more precise) value _n_ = 672 for the minimal number of necessary rolls of the die. 

_Poisson distributed random variables:_ Let _X_ 1, _X_ 2, _. . ._ be independent and Pois _+_ - distributed. By Propositions 5.1.16 and 5.2.20 we know 

**==> picture [102 x 10] intentionally omitted <==**

Thus, in this case Proposition 7.2.6 reads as follows. 

**Proposition 7.2.20.** _Let_ ( _Xj_ ) _j_ ≥1 _be independent Pois+-distributed. Then the sums Sn_ = _X_ 1 + ⋯ + _Xn satisfy_ 

**==> picture [264 x 35] intentionally omitted <==**

**Remark 7.2.21.** By Proposition 4.6.5, the sum _Sn_ is Pois _+n_ -distributed, hence eq. (7.23) transforms to 

**==> picture [256 x 35] intentionally omitted <==**

where 

**==> picture [144 x 24] intentionally omitted <==**

Another way to express this is as follows. If 0 ≤ _l_ < _m_ < ∞, then 

**==> picture [179 x 28] intentionally omitted <==**

**295** 

7.2 Central Limit Theorem 

**Remark 7.2.22.** Choosing in eq. (7.24) the numbers as _a_ = –∞, _b_ = 0 and _+_ = 1, we get 

**==> picture [83 x 29] intentionally omitted <==**

which is interesting in its own right. Taking _a_ = –∞ and _bn_ =[√] _n_ yields 

**==> picture [165 x 36] intentionally omitted <==**

hence, because of 

**==> picture [107 x 36] intentionally omitted <==**

we obtain 

**==> picture [80 x 30] intentionally omitted <==**

_Gamma distributed random variables:_ Finally, we investigate sums of gamma distributed random variables. Here the central limit theorem leads to the following result. 

**Proposition 7.2.23.** _Let X_ 1, _X_ 2, _. . . be independent_ A _!_ , _"-distributed random variables. Then their sums Sn_ = _X_ 1 + ⋯ + _Xn satisfy_ 

**==> picture [267 x 35] intentionally omitted <==**

**Proof:** Propositions 5.1.26 and 5.2.24 tell us that the expected value and the variance of the _Xj_ s are given by _,_ = E _X_ 1 = _!"_ and _3_[2] = V _X_ 1 = _!_[2] _"_ . Therefore, eq. (7.25) follows by an application of Proposition 7.2.6. ∎ 

**Remark 7.2.24.** Note that Proposition 4.6.11 implies that _Sn_ is A _!_ , _n"_ -distributed. Thus, setting 

**==> picture [145 x 29] intentionally omitted <==**

eq. (7.25) leads to 

**==> picture [208 x 38] intentionally omitted <==**

**296** 7 Limit Theorems 

Another way to express this is as follows. If 0 ≤ _a_ < _b_ , then 

**==> picture [235 x 35] intentionally omitted <==**

Two cases of Proposition 7.2.23, or of Remark 7.2.24, are of special interest. (a) For _n_ ≥ 1 let _Sn_ be a _7n_[2][-distributed random variable. Then it follows that] 

**==> picture [177 x 35] intentionally omitted <==**

- (b) If _Sn_ is distributed according to the Erlang distribution _E+_ , _n_ , then we get 

**==> picture [182 x 35] intentionally omitted <==**

For _+_ = 1 this implies (set _a_ = –∞ and _b_ = 0) that 

**==> picture [193 x 35] intentionally omitted <==**

## **Additional Remarks:** 

(1) We play a series of the same game. Suppose in each game we may lose or win a certain amount of money. A natural condition for this game (among friends) is it should be fair. But **what does it mean that a game is fair** ? Is this the case if 

- (i) the average loss or gain in each single game is zero or is it fair if 

- (ii) the probability that, after _n_ games, the total loss or gain is positive, tends to 1/2 as _n_ tends to infinity? 

The mathematical formulation of the previous question is as follows. Let _X_ 1, _X_ 2, _. . ._ denote the win or loss in the first game, the second one, and so on. Then the _Xj_ s are independent identically distributed random variables. The above question reads now as follows. Is the game fair if 

- (i) the expected value _,_ = E _X_ 1 satisfies _,_ = 0 or is this the case if 

- (ii) the sum _Sn_ := _X_ 1 + ⋯ + _Xn_ fulfills 

**==> picture [236 x 20] intentionally omitted <==**

In the sequel we have to exclude the trivial case P{ _Xj_ = 0} = 1, that is, in each game one neither wins nor loses some money. Of course, then eq. (7.26) does not hold. 

At a first glance one might believe that the two possible definitions of fairness describe the same fact. But this is not so as one may see in an example in [Fel68], 

7.2 Central Limit Theorem **297** 

Chapter X, §4. There one finds a sequence of independent random variables _X_ 1, _X_ 2, _. . ._ with E _X_ 1 = 0, however 

**==> picture [76 x 14] intentionally omitted <==**

In particular, this tells us that, in general, condition (i) does not imply condition (ii). The next result clarifies the relation between these two definitions of fairness in the case that the random variables possess a finite second moment. 

**Proposition 7.2.25.** _Let X_ 1, _X_ 2, _. . . be independent and identically distributed with expected value ,. Assume_ P{ _Xj_ = 0} < 1 _._ 

1. _Then eq._ (7.26) _always implies ,_ = 0 _. That is, a fair game in the sense of (ii) also satisfies condition (i)._ 

2. _Conversely, if_ E| _X_ 1|[2] < ∞ _, then (ii) is a consequence of (i). Hence, assuming the existence of a second moment, conditions (i) and (ii) are equivalent._ 

**Proof:** We prove the contraposition of the first statement. Thus, suppose that (i) does not hold, that is, we have _,_ /= 0. Without losing generality we may assume _,_ > 0. Otherwise, investigate – _X_ 1, – _X_ 2, _. . ._ . An application of Proposition 7.1.27 with _%_ = _,_ /2 yields 

**==> picture [228 x 24] intentionally omitted <==**

Since ��� _Snn_[–] _[ ,]_ ��� ≤ _,_ /2 implies _Snn_[≥] _[,]_[/2, hence] _[ S][n]_[≥][0, it follows that] 

**==> picture [123 x 24] intentionally omitted <==**

Consequently, from eq. (7.27) we derive 

**==> picture [76 x 14] intentionally omitted <==**

hence eq. (7.26) cannot be valid. This proves the first part of the proposition. 

We prove now the second assertion. Thus, suppose _,_ = 0 as well as the existence of the variance _3_[2] = V _X_ 1. Note that _3_[2] > 0. Why? If a random variable _X_ satisfies E _X_ = 0 and V _X_ = 0, then necessarily P{ _X_ = 0} = 1. But, since we assumed P{ _X_ 1 = 0} < 1, we cannot have _3_[2] = V _X_ 1 = 0. 

Thus, Proposition 7.2.6 applies and leads to 

**==> picture [235 x 34] intentionally omitted <==**

The proof for P{ _Sn_ ≤ 0} → 1/2 follows in the same way, thus eq. (7.26) is valid. This completes the proof. ∎ 

∎ 

**298** 7 Limit Theorems 

(2) **How fast does** _[S] 3[n]_ ~~[√]~~[–] _[n] n[,]_ **[converge]**[to][a][normally][distributed][random][variable?] Before we answer this question, we have to determine how this speed is measured. In view of Proposition 7.2.6 we use the following quantity depending on _n_ ≥ 1: 

**==> picture [172 x 35] intentionally omitted <==**

Doing so, the following classical result holds (see [Dur10], Section 3.4.4, for a proof). 

**Proposition 7.2.26 (Berry–Esséen theorem).** _Let X_ 1, _X_ 2, _. . . be independent identically distributed random variables with finite third moment, that is, with_ E| _X_ 1|[3] < ∞ _. If ,_ = E _X_ 1 _and 3_[2] = V _X_ 1 > 0 _, then it follows that_ 

**==> picture [290 x 35] intentionally omitted <==**

_Here C_ > 0 _denotes a universal constant._ 

**Remark 7.2.27.** The order _n_[–1/2] in estimate (7.28) is optimal and cannot be improved. This can be seen by the following example. Take independent random variables _X_ 1, _X_ 2, _. . ._ with P{ _Xj_ = –1} = P{ _Xj_ = 1} = 1/2. Hence, in this case _,_ = 0 and _3_[2] = 1. Then one has 

**==> picture [280 x 35] intentionally omitted <==**

Assertion (7.29) is a consequence of the fact that, if _n_ is even, then the function _t_ ↦ P � ~~√~~ _Snn_[≤] _[t]_ � has a jump of order _n_[–1/2] at zero. This follows by the calculations in Example 4.1.7. On the other hand, _t_ ↦ I( _t_ ) is continuous, hence the maximal difference between these two functions is at least the half of the height of the jump. 

**Remark 7.2.28.** The exact value of the constant _C_ > 0 appearing in estimate (7.28) is, in spite of intensive investigations, still unknown. At present, the best-known estimates are 0.40973 < _C_ < 0.478. 

## **7.3 Problems** 

**Problem 7.1.** Let _A_ 1, _A_ 2, _. . ._ and _B_ 1, _B_ 2, _. . ._ be two sequences of events in a probability space (K, A, P). Prove that 

**==> picture [185 x 16] intentionally omitted <==**

7.3 Problems **299** 

Is this also valid for the intersection? That is, does one have 

**==> picture [187 x 15] intentionally omitted <==**

**Problem 7.2.** Let ( _Xn_ ) _n_ ≥1 be a sequence of independent _E+_ -distributed random variables. Characterize sequences ( _cn_ ) _n_ ≥1 of positive real numbers for which 

**==> picture [125 x 11] intentionally omitted <==**

**Problem 7.3.** Let _f_ : [0, 1] → R be a continuous function. Its **Bernstein polynomial** _B[f] n_[of degree] _[ n]_[ is defined by] 

**==> picture [196 x 28] intentionally omitted <==**

Show that Proposition 7.1.29 implies the following. If P is the uniform distribution on [0, 1], then 

**==> picture [144 x 18] intentionally omitted <==**

_Remark:_ Using methods from Calculus, one may even show the uniform convergence, that is, 

**==> picture [112 x 19] intentionally omitted <==**

**Problem 7.4.** Roll a fair die 180 times. What is the probability that the number “6” occurs less than or equal to 25 times. Determine this probability by the following three methods: 

- Directly via the binomial distribution. 

- Approximative by virtue of the central limit theorem. 

- Approximative by applying the continuity correction. 

**Problem 7.5.** Toss a fair coin 16 times. Compute the probability to observe exactly eight times “head” by the following methods. 

- Directly via the binomial distribution. 

- Approximative by applying the continuity correction. 

Why does one not get a reasonable result using the normal approximation directly, that is, without continuity correction? 

**300** 7 Limit Theorems 

**Problem 7.6.** Let _X_ 1, _X_ 2, _. . ._ be a sequence of independent _Gp_ -distributed random variables, that is, for some 0 < _p_ < 1 one has 

**==> picture [149 x 13] intentionally omitted <==**

1. What does the central limit theorem tell us in this case about the behavior of the sums _Sn_ = _X_ 1 + ⋯ _Xn_ ? 

2. For two real numbers _a_ < _b_ set 

**==> picture [165 x 29] intentionally omitted <==**

Show that 

**==> picture [182 x 35] intentionally omitted <==**

_Hint:_ Use Corollary 4.6.9 and investigate _Sn_ – _n_ . 

## **8 Mathematical Statistics** 

## **8.1 Statistical Models** 

## **8.1.1 Nonparametric Statistical Models** 

The main objective of Probability Theory is to describe and analyze random experiments by means of a suitable probability space (K, A, P). Here it is always assumed that the probability space is known, in particular, that the describing probability measure, P, is identified. 

## **Probability Theory:** 

Description of a random experiment and its properties by a probability space. The distribution of the outcomes is assumed to be _known_ . 

Mathematical Statistics deals mainly with the reverse question: one executes an experiment, that is, one draws a sample (e.g., one takes a series of measurements of an item or one interrogates several people), and, on the basis of the observed sample, one wants to derive as much information as possible about the (unknown) underlying probability measure P. Sometimes the precise knowledge of P is not needed; it may suffice to know a certain parameter of P. 

## **Mathematical Statistics:** 

As a result of a statistical experiment, a (random) sample is observed. On its basis, conclusions are drawn about the unknown underlying probability distribution. 

Let us state the mathematical formulation of the task: first we mention that it is standard practice in Mathematical Statistics to denote the describing probability space by (X , F , P). As before, X is the sample space (the set that contains all possible outcomes of the experiment), and F is a suitable _3_ -field of events. The probability measure P describes the experiment, that is, P( _A_ ) is the probability of observing a sample belonging to _A_ , but recall that P is unknown. 

Based on theoretical considerations or on long-time experience, quite often we are able to restrict the entirety of probability measures in question. Mathematically, that means that we choose a set **P** of probability measures on (X , F ), which contains what we believe to be the “correct” P. Thereby, it is not impossible that **P** is the set of **all** probability measures, but for most statistical methods it is very advantageous to take **P** as small as possible. On the other hand, the set **P** cannot be chosen too small, because we have to be sure that the “correct” P is really contained in **P** . Otherwise, the obtained results are either false or imprecise. 

**302** 8 Mathematical Statistics 

**Definition 8.1.1.** A subset **P** of probability measures on (X , F ) is called a **dis-** ~~**tribution assumption** , that is, one assumes that the underlying P belongs~~ to **P** . 

After having fixed the distribution assumption **P** , one now regards only probability measures P ∈ **P** or, equivalently, measures not in **P** are sorted out. 

To get information about the unknown probability measure, one performs a statistical experiment or analyzes some given data. In both cases, the result is a random **sample** _x_ ∈X . The task of Mathematical Statistics is to get information about P ∈ **P** , based on the observed sample _x_ ∈X . A suitable way to describe the problem is as follows. 

**Definition 8.1.2.** A (nonparametric) **statistical model** is a collection of probability spaces (X , F , P) with P ∈ **P** . Here, X and F are fixed, and P varies through the ~~distribution assumption~~ ~~**P** . One writes for the model~~ 

**==> picture [156 x 9] intentionally omitted <==**

Let us illustrate the previous definition with two examples. 

**Example 8.1.3.** In an urn are white and black balls of an unknown ratio. Let _(_ ∈ [0, 1] be the (unknown) proportion of white balls, hence 1 – _(_ is that of the black ones. In order to get some information about _(_ , one randomly chooses _n_ balls with replacement. The result of this experiment, or the sample, is a number _k_ ∈ {0, _. . ._ , _n_ }, the frequency of observed white balls. Thus, the sample space is X = {0, _. . ._ , _n_ } and as _3_ -field we may choose, as always for finite sample spaces, the powerset P(X ). The possible probability measures describing this experiment are binomial distributions _Bn_ , _(_ with 0 ≤ _(_ ≤ 1. Consequently, the distribution assumption is 

**==> picture [88 x 11] intentionally omitted <==**

Summing up, the statistical model describing the experiment is 

**==> picture [286 x 11] intentionally omitted <==**

Next, we consider an important example from quality control. 

**Example 8.1.4.** A buyer obtains from a trader a delivery of _N_ machines. Among them _M_ ≤ _N_ are defective. The buyer does not know the value of _M_ . To determine it, he 

**303** 

8.1 Statistical Models 

randomly chooses _n_ machines from the delivery and checks them. The result, or the sample, is the number 0 ≤ _m_ ≤ _n_ of defective machines among the _n_ tested. 

Thus, the sample space is X = {0, _. . ._ , _n_ }, F = P(X ), and the probability measures in question are hypergeometric ones. Therefore, the distribution assumption is 

**==> picture [115 x 11] intentionally omitted <==**

where _HN_ , _M_ , _n_ denotes the hypergeometric distribution with parameters _N_ , _M_ , and _n_ , as introduced in Definition 1.4.25. 

Before we proceed further, we consider a particularly interesting case of statistical model, which describes the **n-fold independent repetition** of a single experiment. To explain this model, let us investigate the following easy example. 

**Example 8.1.5.** We are given a die that looks biased. To check this, we roll it _n_ times and record the sequence of numbers appearing in each of the trials. Thus, our sample space is X = {1, _. . ._ , 6} _[n]_ , and the observed sample is _x_ = ( _x_ 1, _. . ._ , _xn_ ), with 1 ≤ _xk_ ≤ 6. Let _(_ 1, _. . ._ , _(_ 6 be the probabilities for 1 to 6. Then we want to check whether _(_ 1 = ⋅⋅⋅ = _(_ 6 = 1/6, that is, whether P0 given by P0({ _k_ }) = _(k_ , 1 ≤ _k_ ≤ 6, is the uniform distribution. What are the possible probability measures on (X , P(X )) describing the statistical experiment? Since the results of different rolls are independent, the describing measure P is of the form P = P[⊗] 0 _[n]_ with 

**==> picture [262 x 13] intentionally omitted <==**

and where the _mk_ s denote the frequency of the number 1 ≤ _k_ ≤ 6 in the sequence _x_ . Consequently, the natural distribution assumption is 

**==> picture [199 x 12] intentionally omitted <==**

Suppose we are given a probability space (X0, F0, P0) with unknown P0 ∈ **P** 0. Here, **P** 0 denotes a set of probability measures on (X0, F0), hopefully containing the “correct” P0. We call (X0, F0, P0)P0∈ **P** 0 the **initial model** . In Example 8.1.5, the initial model is X0 = {1, _. . ._ , 6}, while **P** 0 is the set of all probability measures on (X0, P(F0)). 

In order to determine P0, we execute _n_ independent trials according to P0. The result, or the observed sample, is a vector _x_ = ( _x_ 1, _. . ._ , _xn_ ) with _xi_ ∈X0. Consequently, the natural sample space is X = X0 _[n]_[.] 

Which statistical model does this experiment describe? To answer this question, let us recall the basic results in Section 1.9, where exactly those problems have been investigated. As _3_ -field F we choose the _n_ times product _3_ -field of F0, that is, 

**==> picture [83 x 23] intentionally omitted <==**

**304** 8 Mathematical Statistics 

and the describing probability measure P is of the form P[⊗] 0 _[n]_[, that ist, it is the] _[ n]_[-fold] product of P0. Recall that, according to Definition 1.9.5, the product P[⊗] 0 _[n]_ is the unique probability measure on (X , F ) satisfying 

**==> picture [162 x 12] intentionally omitted <==**

whenever _Aj_ ∈F0. 

Since we assumed P0 ∈ **P** 0, the possible probability measures are P[⊗] 0 _[n]_ with P0 ∈ **P** 0. 

Let us summarize what we obtained until now. 

**Definition 8.1.6.** The statistical model for the **n-fold independent repetition** of an experiment, determined by the initial model (X0, F0, P0)P0∈ **P** 0 , is given by 

**==> picture [67 x 11] intentionally omitted <==**

where X = X0 _[n]_[,][F][denotes][the][product] _[3]_[-field][of][the][F][0][s,][and][P][⊗] 0 _[n]_ is the _n_ -fold product measure of P0. 

**Remark 8.1.7.** Of course, the main goal in the model of _n_ -fold repetition is to get some knowledge about P0. To obtain the desired information, we perform _n_ independent trials, each time observing a value distributed according to P0. Altogether, the sample is a vector _x_ = ( _x_ 1, _. . ._ , _xn_ ), which is now distributed according to P[⊗] 0 _[n]_[.] 

The two following examples explain Definition 8.1.6. 

**Example 8.1.8.** A coin is labeled on one side with “0” and on the other side with “1.” There is some evidence that the coin is biased. To check this, let us execute the following statistical experiment: toss the coin _n_ times and record the sequence of zeroes and ones. Thus, the observed sample is some _x_ = ( _x_ 1, _. . ._ , _xn_ ), with each _xk_ being either “0” or “1.” 

Our initial model is given by X0 = {0, 1} and P0 = _B_ 1, _(_ for a certain (unknown) _(_ ∈ [0, 1]. Then the experiment is described by X = {0, 1} _[n]_ and **P** = { _B_[⊗] 1, _([n]_[:][0][≤] _[(]_[≤][1}.] Note that 

**==> picture [174 x 15] intentionally omitted <==**

**Example 8.1.9.** A company produces a new type of light bulbs with an unknown distribution of the lifetime. To determine it, _n_ light bulbs are switched on at the same time. Let _t_ = ( _t_ 1, _. . ._ , _tn_ ) be the times when the bulbs burn through. Then our sample is the vector _t_ ∈ (0, ∞) _[n]_ . 

8.1 Statistical Models **305** 

By long-time experience one knows the lifetime of each light bulb is exponentially distributed. Thus, the initial model is (R, B(R), **P** 0) with **P** 0 = { _E+_ : _+_ > 0}. Consequently, the experiment of testing _n_ light bulbs is described by the model 

**==> picture [176 x 12] intentionally omitted <==**

where **P** 0 = { _E+_ : _+_ > 0}. Recall that _E+_[⊗] _[n]_ is the probability measure on (R _[n]_ , B(R _[n]_ )) with density _p_ ( _t_ 1, _. . ._ , _tn_ ) = _+[n]_ e[–] _[+]_[(] _[t]_[1][+][⋅⋅⋅][+] _[t][n]_[)] for _tj_ ≥ 0. 

## **8.1.2 Parametric Statistical Models** 

In all of our previous examples there was a parameter that parametrized the probability measures in **P** in natural way. In Example 8.1.3, this is the parameter _(_ ∈ [0, 1], in Example 8.1.4, the probability measures are parametrized by _M_ ∈ {0, _. . ._ , _N_ }, in Example 8.1.8 the parameter is also _(_ ∈ [0, 1], and, finally, in Example 8.1.9 the natural parameter is _+_ > 0. Therefore, from now on, we assume that there is a **parameter set** C such that **P** may be represented as 

**==> picture [67 x 10] intentionally omitted <==**

**Definition 8.1.10.** A **parametric statistical model** is defined as 

**==> picture [54 x 10] intentionally omitted <==**

with parameter set C. Equivalently, we suppose that the distribution assumption **P** , appearing in Definition 8.1.2, may be represented as **P** = {P _(_ : _(_ ∈ C} . 

In this notation, the parameter sets in Examples 8.1.3, 8.1.4, 8.1.8, and 8.1.9 are C = [0, 1], C = {0, _. . ._ , _N_ }, C = [0, 1], and C = (0, ∞), respectively. 

**Remark 8.1.11.** It is worthwhile mentioning that the parameter can be quite general; for example, it can be a vector _(_ = ( _(_ 1, _. . ._ , _(k_ ), so that in fact there are _k_ unknown parameters _(j_ , combined to a single vector _(_ . For instance, in Example 8.1.5, the unknown parameters are _(_ 1, _. . ._ , _(_ 6, thus, the parameter set is given by 

**==> picture [195 x 10] intentionally omitted <==**

Let us present two further examples with slightly more complicated parameter sets. 

**306** 8 Mathematical Statistics 

**Example 8.1.12.** We are given an item of unknown length. It is measured by an instrument of an unidentified precision. We assume that the instrument is unbiased, that is, on average, it shows the correct value. In view of the central limit theorem we may suppose that the measurements are distributed according to a normal distribution N ( _,_ , _3_[2] ). Here _,_ is the “correct” length of the item, and _3_ > 0 reflects the precision of the measuring instrument. A small _3_ > 0 says that the instrument is quite precise, while large _3_ s correspond to inaccurate instruments. Consequently, by the distribution assumption the initial model is given as 

**==> picture [112 x 14] intentionally omitted <==**

In order to determine _,_ (and maybe also _3_ ) we measure the item _n_ times by the same method. As a result we obtain a random sample _x_ = ( _x_ 1, _. . ._ , _xn_ ) ∈ R _[n]_ . Thus, our model describing this experiment is 

**==> picture [150 x 15] intentionally omitted <==**

Because of eq. (6.9), the model may also be written as 

**==> picture [142 x 15] intentionally omitted <==**

⃗ with _,_ = ( _,_ , _. . ._ , _,_ ) ∈ R _[n]_ , and with diagonal matrix _3_[2] _In_ . The unknown parameter is ( _,_ , _3_[2] ), taken from the parameter set R × (0, ∞). 

**Example 8.1.13.** Suppose now we have two different items of lengths _,_ 1 and _,_ 2. We take _m_ measurements of the first item and _n_ of the second one. Thereby, we use different instruments with maybe different degrees of precision. All measurements are taken independently of each other. As a result we get a vector ( _x_ , _y_ ) ∈ R _[m]_[+] _[n]_ , where _x_ = ( _x_ 1, _. . ._ , _xm_ ) are the values of the first _m_ measurements and _y_ = ( _y_ 1, _. . ._ , _yn_ ) those of the second _n_ one. As before we assume that the _xi_ s are distributed according to N ( _,_ 1, _3_ 1[2][), and the] _[ y][j]_[s according to][ N][(] _[,]_[2][,] _[ 3]_ 2[2][). We neither know] _[ ,]_[1][and] _[ ,]_[2][nor] _[ 3]_ 1[2][and] _3_ 2[2][. Thus, the sample space is][ R] _[m]_[+] _[n]_[and the vectors (] _[x]_[,] _[ y]_[) are distributed according to] N (( _,_ ⃗1, ⃗ _,_ 2), _R3_ 12[,] _[3]_ 2[2][) with diagonal matrix] _[ R][3]_ 1[2][,] _[3]_ 2[2][having] _[ 3]_ 1[2][on its first] _[ m]_[ entries and] _[ 3]_ 2[2][on] the remaining _n_ ones. 

Note that by Definition 1.9.5, 

**==> picture [194 x 15] intentionally omitted <==**

This is valid because, if _A_ ∈B(R _[m]_ ) and _B_ ∈B(R _[n]_ ), then it follows that 

**==> picture [242 x 15] intentionally omitted <==**

**307** 

8.2 Statistical Hypothesis Testing 

The parameter set in this example is given as R[2] × (0, ∞)[2] , hence the statistical model may be written as 

**==> picture [261 x 16] intentionally omitted <==**

## **8.2 Statistical Hypothesis Testing** 

## **8.2.1 Hypotheses and Tests** 

We start with a parametric statistical model (X , F , P _(_ ) _(_ ∈C. Suppose the parameter set C is split up into disjoint subsets C0 and C1. The aim of a test is to decide, on the basis of the observed sample, whether or not the “true” parameter _(_ belongs to C0 or to C1. Let us explain the problem with two examples. 

**Example 8.2.1.** Consider once more the situation described in Example 8.1.4. Assume there exists a critical value _M_ 0 ≤ _N_ such that the buyer accepts the delivery if the number _M_ of defective machines satisfies _M_ ≤ _M_ 0. Otherwise, if _M_ > _M_ 0, the buyer rejects it and sends the machines back to the trader. In this example the parameter set is C = {0, _. . ._ , _N_ }. Letting C0 = {0, _. . ._ , _M_ 0} and C1 = { _M_ 0 +1, _. . ._ , _N_ }, the question about acceptance or rejection of the delivery is equivalent to whether _M_ ∈ C0 or _M_ ∈ C1. Assume now the buyer checked _n_ of the _N_ machines and found _m_ defective machines. On the basis of this observation, the buyer has to decide about acceptance or rejection, or, equivalently, about _M_ ∈ C0 or _M_ ∈ C1. 

**Example 8.2.2.** Let us consider once more Example 8.1.13. There we had two measuring instruments, both being unbiased. Consequently, the expected values _,_ 1 and _,_ 2 are the correct lengths of the two items. The parameter set was C = R[2] × (0, ∞)[2] . Suppose we conjecture that both items are of equal length, that is, we conjecture _,_ 1 = _,_ 2. Letting 

**==> picture [157 x 12] intentionally omitted <==**

and C1 = C\C0, to prove or disprove the conjecture, we have to check whether ( _,_ 1, _,_ 2, _3_ 1[2][,] _[ 3]_ 2[2][) belongs to][ C][0][ or to][ C][1][.] 

On the other hand, if we want to know whether or not the first item is smaller than the second one, then we have to choose 

**==> picture [216 x 13] intentionally omitted <==**

and to check whether or not ( _,_ 1, _,_ 2, _3_ 1[2][,] _[ 3]_ 2[2][) belongs to][ C][0][.] 

An exact mathematical formulation of the previous problems is as follows. 

**308** 8 Mathematical Statistics 

**Definition 8.2.3.** Let (X , F , P _(_ ) _(_ ∈C be a parametric statistical model and suppose C = C0 ∪ C1 with C0 ∩ C1 = ø. 

~~Then the~~ ~~**hypothesis** or, more precisely,~~ ~~**null hypothesis** H0 says that for the~~ “correct” _(_ ∈ C one has _(_ ∈ C0. This is expressed by writing H0 : _(_ ∈ C0 . 

The **alternative hypothesis** H1 says _(_ ∈ C1. This is formulated as H1 : _(_ ∈ C1 . 

After the hypothesis is set, one executes a statistical experiment. Here the order is important: first one has to set the hypothesis, then test it, not vice versa. If the hypothesis is chosen on the basis of the observed results, then, of course, the sample will confirm it. 

Say the result of the experiment is some sample _x_ ∈X . One of the fundamental problems in Mathematical Statistics is to decide, on the basis of the observed sample, about acceptance or rejection of H0. The mathematical formulation of the problem is as follows. 

**Definition 8.2.4.** A (hypothesis) **test T** for checking H0 (against H1) is a disjoint partition **T** = (X0, X1) of the sample space X . The set X0 is called the **region of** ~~**acceptance** while X~~ 1 ~~is said to be the~~ ~~**critical region**~~[1] ~~or~~ ~~**region of rejection** .~~ By mathematical reasoning we have to assume X0 ∈F , which of course implies X1 ∈F as well. 

**Remark 8.2.5.** A hypothesis test **T** = (X0, X1) operates as follows: if the statistical experiment leads to a sample _x_ ∈X1, then we reject H0. But, if we get an _x_ ∈X0, then this does not contradict the hypothesis, and for now we may furthermore work with it. 

**Important comment:** If we observe an _x_ ∈X0, then this does **not** say that H0 is correct. It only asserts that we failed to reject it or that there is a lack of evidence against it. 

Let us illustrate the procedure with Example 8.2.1. 

**Example 8.2.6.** By the choice of C0 and C1, the hypothesis H0 is given by 

**==> picture [190 x 10] intentionally omitted <==**

To test H0 against H1, the sample space X = {0, _. . ._ , _n_ } is split up into the two regions X0 := {0, _. . ._ , _m_ 0} and X1 := { _m_ 0 + 1, _. . ._ , _n_ } with some (for now) arbitrary number _m_ 0 ∈ {0, _. . ._ , _n_ }. If among the checked _n_ machines _m_ are defective with some _m_ > _m_ 0, 

**1** Sometimes also called “critical section.” 

**309** 

8.2 Statistical Hypothesis Testing 

then _m_ ∈X1, hence one rejects H0. In this case the buyer refuses to take the delivery and sends it back to the trader. On the other hand, if _m_ ≤ _m_ 0, then _m_ ∈X0, which does not contradict H0, and the buyer will accept the delivery and pay for it. Of course, the key question is how to choose the value _m_ 0 in a proper way. 

**Remark 8.2.7.** Sometimes tests are also defined as mappings _>_ : X → {0, 1}. The link between these two approaches is immediately clear. Starting with _>_ the hypothesis test **T** = (X0, X1) is constructed by X0 = { _x_ ∈X : _>_ ( _x_ ) = 0} and X1 = { _x_ ∈X : _>_ ( _x_ ) = 1}. Conversely, if **T** = (X0, X1) is a given test, then set _>_ ( _x_ ) = 0 if _x_ ∈X0 and _>_ ( _x_ ) = 1 for _x_ ∈X1. The advantage of this approach is that it allows us to define socalled **randomized tests** . Here _>_ : X → [0, 1]. Then, as before, X0 = { _x_ ∈X : _>_ ( _x_ ) = 0} and X1 = { _x_ ∈X : _>_ ( _x_ ) = 1}. If 0 < _>_ ( _x_ ) < 1, then 

**==> picture [146 x 11] intentionally omitted <==**

That is, for certain observations _x_ ∈X , an additional random experiment (e.g., tossing a coin) decides whether we accept or reject H0. Randomized tests are useful in the case of finite or countably infinite sample spaces. 

When applying a test **T** = (X0, X1) to check the null hypothesis H0 : _(_ ∈ C0, two different types of errors may occur. 

**Definition 8.2.8.** An **error of the first kind** or **type I error** occurs if H0 is true but one observes a sample _x_ ∈X1, hence rejects H0. 

Type I error = incorrect rejection of a true null hypothesis 

In other words, a type I error happens if the “true” _(_ is in C0, but we observe an _x_ ∈X1. 

**Definition 8.2.9.** An **error of the second kind** or **type II error** occurs if H0 ~~is false, but the observed sample lies in X0, hence we do not reject the false~~ hypothesis H0. 

Type II error = failure to reject a false null hypothesis 

Consequently, a type II error occurs if the “true” _(_ is in C1, but the observed sample is an element of the region of acceptance X0. 

**310** 8 Mathematical Statistics 

**Example 8.2.10.** In the context of Example 8.2.6 a type I error occurs if the delivery was well, but among the checked machines were more than _m_ 0 defective, so that the buyer rejects the delivery. Since the trader was not able to sell a proper delivery, this error is also called the **risk of the trader** . 

On the other hand, a type II error occurs if the delivery is not in good order, but among the checked machines were only a few defective ones (less than or equal to _m_ 0). Thus, the buyer accepts the bad delivery and pays for it. Therefore, this type of error is also called the **risk of the buyer** . 

## **8.2.2 Power Function and Significance Tests** 

The power of a test is described by its power function defined as follows. 

**Definition 8.2.11.** Let **T** = (X0, X1) be a test for H0 : _(_ ∈ C0 against H1 : _(_ ∈ C1. The function _"_ **T** from C to [0, 1] defined as 

_"_ **T** ( _(_ ) := P _(_ (X1) 

is called the **power function** of the test **T** . 

**Remark 8.2.12.** If _(_ ∈ C0, that is, if H0 is true, then _"_ **T** ( _(_ ) = P _(_ (X1) is the probability that X1 occurs or, equivalently, that a type I error happens. 

On the contrary, if _(_ ∈ C1, that is, H0 is false, then 1 – _"_ **T** ( _(_ ) = P _(_ (X0) is the probability that X0 occurs or, equivalently, that a type II error appears. 

Thus, a “good” test should satisfy the following conditions: the power function _"_ **T** attains small values on C0 and/or 1– _"_ **T** has small values on C1. Then the probabilities for the occurrence of type I and/or type II errors are not too big.[2] 

**Example 8.2.13.** What is the power function of the test presented in Example 8.2.6? Recall that C = {0, _. . ._ , _N_ } and X1 = { _m_ 0 + 1, _. . ._ , _n_ }. Hence, _"_ **T** maps {0, _. . ._ , _N_ } to [0, 1] in the following way: 

**==> picture [254 x 30] intentionally omitted <==**

> **2** In the literature the power function is sometimes defined in a slightly different way. If _(_ ∈ C0, then it is as in our Definition 8.2.11 while for _(_ ∈ C1 one defines it as 1 – _"_ **T** ( _(_ ). Moreover, for 1 – _"_ **T** one finds the notations **operation characteristics** or **oc-function** . 

**311** 

8.2 Statistical Hypothesis Testing 

Thus, the maximal probability for a type I error is given by 

**==> picture [166 x 30] intentionally omitted <==**

while the maximal probability for a type II error equals 

**==> picture [174 x 29] intentionally omitted <==**

**Remark 8.2.14.** The previous example already illustrates the **dilemma of hypothesis testing** . To minimize the type I error one has to choose _m_ 0 as large as possible. But increasing _m_ 0 enlarges the type II error. 

This dilemma occurs always in the theory of hypothesis testing. In order to minimize the probability of a type I error, the critical region X1 has to be chosen as small as possible. But making X1 smaller enlarges X0, hence the probability for the occurrence of a type II error increases. In the extreme case, if X1 = ø, hence X0 = X , then a type I error I cannot occur at all. In the context of Example 8.2.6 that means the buyer accepts all deliveries and the trader takes no risk. 

On the other hand, to minimize the occurrence of a type II error, the region of acceptance X0 has to be as small as possible. In the extreme case, if we choose X0 = ø, then a type II error cannot occur because we always reject the hypothesis. In the context of Example 8.2.6 this says the buyer rejects all deliveries. In this way he avoids buying any delivery of bad quality, but he also never gets a proper one. Thus the buyer takes no risk. 

It is pretty clear that both extreme cases presented above are very absurd. Therefore, one has to find a suitable compromise. The approach for such a compromise is as follows: in a first step one chooses tests where the probability of a type I error is bounded from above. And in a second step, among all these tests satisfying this bound, one takes the one that minimizes the probability of a type II error. More precisely, we will investigate tests satisfying the following condition. 

**Definition 8.2.15.** Suppose we are given a number _!_ ∈ (0, 1), the so-called **significance level** . A test **T** = (X0, X1) for testing the hypothesis H0 : _(_ ∈ C0 against H1 : _(_ ∈ C1 is said to be an _!_ **-significance test** (or shorter _!_ **-test** ), provided the probability for the occurrence of a type I error is bounded by _!_ . That is, the test has to satisfy 

sup _"_ **T** ( _(_ ) = sup P _(_ (X1) ≤ _!_ . _(_ ∈C0 _(_ ∈C0 

**312** 8 Mathematical Statistics 

**Interpretation:** The significance level _!_ is assumed to be small. Typical choices are _!_ = 0.1 or _!_ = 0.01. Let **T** be an _!_ -significance test and assume that H0 is true. If we observe now a sample in the critical region X1, then an event occurred with probability less than or equal to _!_ , that is, a very unlikely event has been observed. Therefore, we can be very sure that this could not happen provided that H0 would be true, and we reject this hypothesis. The probability that we made a mistake is less than or equal to _!_ , hence very small. 

Recall that _!_ -significance tests admit no bound for the probability of a type II error. Therefore, we look for those _!_ -significance tests that minimize the probability for a type II error. 

**Definition 8.2.16.** Let **T** 1 and **T** 2 be two _!_ -significance tests for checking H0 against H1. If their power functions satisfy 

**==> picture [102 x 11] intentionally omitted <==**

then we say that **T** 1 is (uniformly) **more powerful** than **T** 2. 

A (uniformly) **most powerful** _!_ -test **T** is one that is more powerful than all other _!_ -tests. 

**Remark 8.2.17.** Note that _"_ **T** 1 ( _(_ ) ≥ _"_ **T** 2 ( _(_ ) implies 1 – _"_ **T** 1 ( _(_ ) ≤ 1 – _"_ **T** 2 ( _(_ ), hence if **T** 1 is more powerful than **T** 2, then, according to Remark 8.2.12, the probability for the occurrence of a type II error is smaller for **T** 1 than it is for **T** 2. Therefore, a most powerful _!_ -test is the one that minimizes the probability of occurrence of a type II error. 

**Remark 8.2.18.** The question about existence and uniqueness of most powerful _!_ - tests is treated in the Neyman–Pearson lemma and its consequences. We will not discuss that problem here; instead we will construct most powerful tests in concrete situations. See [CB02], Chapter 8.3.2, for a detailed discussion of the Neyman–Pearson lemma and its consequences. 

We start with the construction of such tests in the hypergeometric case. Here we have the following. 

**Proposition 8.2.19.** _If the statistical model is_ (X , P(X ), _HM_ , _N_ , _n_ ) _M_ =0, _..._ , _N with_ X = {0, _. . ._ , _n_ } _, then a most powerful !-test for testing M_ ≤ _M_ 0 _against M_ > _M_ 0 _is given by_ **T** = (X0, X1) _, where_ X0 = {0, _. . ._ , _m_ 0} _, and m_ 0 _is defined by_ 

**==> picture [176 x 63] intentionally omitted <==**

8.2 Statistical Hypothesis Testing **313** 

**Proof:** The proof of Proposition 8.2.19 needs the following lemma. 

**Lemma 8.2.20.** _The power function, defined by eq._ (8.1) _, is a nondecreasing function on the set_ {0, _. . ._ , _N_ } _._ 

**Proof:** Suppose we get a delivery of _N_ machines containing _M_ defective ones. Now there are not only defective machines within the delivery, but also _M_[˜] – _M_ false ones for some _M_[˜] ≥ _M_ . We take a sample of size _n_ and test these machines. Let _X_ be the number of defective machines and let _X_[˜] be the number of machines that are either defective or false. Of course, we have _X_ ≤ _X_[˜] implying P( _X_ > _m_ 0) ≤ P( _X_[˜] > _m_ 0). Note that _X_ is _HN_ , _M_ , _n_ -distributed while _X_[˜] is distributed according to _HN_ , _M_ ˜ , _n_ . These observations lead to 

**==> picture [231 x 30] intentionally omitted <==**

This being true for all _M_ ≤ _M_[˜] proves that _"_ **T** is nondecreasing. ∎ 

Let us come back to the proof of Proposition 8.2.19. Set X0 := {0, _. . ._ , _m_ 0}, thus X1 = { _m_ 0 + 1, _. . ._ , _n_ } for some (at the moment arbitrary) _m_ 0 ≤ _n_ . Because of Lemma 8.2.20, the test **T** = (X0, X1) is an _!_ -significance test if and only if it satisfies 

**==> picture [227 x 31] intentionally omitted <==**

To minimize the probability for the occurrence of a type II error, we have to choose X1 as large as possible or, equivalently, _m_ 0 as small as possible, that is, if we replace _m_ 0 by _m_ 0 –1, then the new test is no longer an _!_ -test. Thus, in order that **T** is an _!_ -test that minimizes the probability for a type II error, the number _m_ 0 has to be chosen such that 

**==> picture [213 x 30] intentionally omitted <==**

This completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

**Example 8.2.21.** A buyer gets a delivery of 100 machines. In the case that there are strictly more than 10 defective machines in the delivery, he will reject it. Thus, his hypothesis is H0 : _M_ ≤ 10. In order to test H0, he chooses 15 machines and checks them. Let _m_ be the number of defective machines among the checked ones. For which _m_ does he reject the delivery with significance level _!_ = 0.01? 

**314** 8 Mathematical Statistics 

_Answer:_ We have _N_ = 100, _M_ 0 = 10, and _n_ = 15. Since _!_ = 0.01, by 

**==> picture [274 x 30] intentionally omitted <==**

it follows that the optimal choice is _m_ 0 = 4. Consequently, we have X0 = {0, _. . ._ , 4}, thus, X1 = {5, _. . ._ , 15}. If there are 5 or even more defective machines among the tested 15 ones, then the buyer should reject the delivery. The probability that his decision is wrong is less than or equal to 0.01. 

What can be said about the probability for a type II error? For this test we have 

**==> picture [100 x 30] intentionally omitted <==**

hence 

**==> picture [114 x 29] intentionally omitted <==**

Since _"_ **T** is nondecreasing, 1 – _"_ **T** is nonincreasing, and the probability for a type II error becomes maximal for _M_ = 11. Recall that C0 = {0, _. . ._ , 10} and, therefore, C1 = {11, _. . ._ , 100}. Thus, an upper bound for the probability of a type II error is given by 

**==> picture [280 x 29] intentionally omitted <==**

This tells us that even in the case of most powerful tests the likelihood for a type II error may be quite large. Even if the number of defective machines is big , this error may occur with higher probability. For example, we have 

**==> picture [204 x 10] intentionally omitted <==**

**Important Remark:** An _!_ -significance test provides us with quite precise information when rejecting the hypothesis H0. In contrast, when we observe a sample _x_ ∈X0, then the only information we get is that we failed to reject H0, thus, we must continue to regard it as true. Consequently, whenever fixing the null hypothesis, we have to fix it in a way that either a type I error has the most serious consequences or that we can achieve the greatest information by rejecting H0. Let us explain this with two examples. 

**Example 8.2.22.** A certain type of food sometimes contains a special kind of poison. Suppose there are _,_ milligrams poison in one kilogram of the food. If _,_ > _,_ 0, then 

**315** 

8.3 Tests for Binomial Distributed Populations 

eating this becomes dangerous while for _,_ ≤ _,_ 0 it is unproblematic. How do we successfully choose the hypothesis when testing some sample of the food? We could take either H0 : _,_ > _,_ 0 or H0 : _,_ ≤ _,_ 0. Which is the right choice? 

_Answer:_ The correct choice is H0 : _,_ > _,_ 0. Why? If we reject H0, then we can be very sure that the food is not poisoned and may be eaten. The probability that someone will be poisoned is less than _!_ . A type II error occurs if the food is harmless, but we discard it because our test tells us that it is poisoned. That results in a loss for the company that produced it, but no one will suffer from poisoning. If we had chosen H0 : _,_ ≤ _,_ 0, then a type II error occurs if H0 is false, that is, the food is poisoned, but our test says that it is eatable. Of course, this error is much more serious, and we have no control in regards to its probability. 

**Example 8.2.23.** Suppose the height of 18-year-old males in the US is normally distributed with expected value _,_ and variance _3_[2] > 0. We want to know whether the average height is above or below 6 feet. There is strong evidence that we will have _,_ ≤ 6, but we cannot prove this. To do so, we execute a statistical experiment and choose randomly _n_ males of age 18 and measure their height. Which hypothesis should be checked? If we take H0 : _,_ ≤ 6, then it is very likely that our experiment will lead to a result that does not contradict this hypothesis, resulting in a small amount of information gained. But, if we work with the hypothesis H0 : _,_ > 6, then a rejection of this hypothesis tells us that H0 is very likely wrong, and we may say the conjecture is true with high probability, namely that we have _,_ ≤ 6. Here the probability that our conclusion is wrong is very small. 

## **8.3 Tests for Binomial Distributed Populations** 

Because of its importance we present tests for binomial distributed populations in a separate section. The starting point is the problem described in Examples 8.1.3 and 8.1.8. In a single experiment we may observe either “0” or “1,” but we do not know the probabilities for the occurrence of these events. To obtain some information about the unknown probabilities we execute _n_ independent trials and record how often “1” occurs. This number is _Bn_ , _(_ -distributed for some 0 ≤ _(_ ≤ 1. Hence, the describing statistical model is given by 

**==> picture [268 x 11] intentionally omitted <==**

**Two-Sided Tests:** We want to check whether the unknown parameter _(_ satisfies _(_ = _(_ 0 or _(_ /= _(_ 0 for some given _(_ 0 ∈ [0, 1]. Thus, C0 = { _(_ 0} and C1 = [0, 1]\{ _(_ 0}. In other words, the null and the alternative hypothesis are 

**==> picture [127 x 10] intentionally omitted <==**

respectively. 

**316** 8 Mathematical Statistics 

To construct a suitable _!_ -significance test for checking H0 we introduce two numbers _n_ 0 and _n_ 1 as follows. Note that these numbers are dependent on _(_ 0 and, of course, also on _!_ . 

**==> picture [283 x 149] intentionally omitted <==**

**Proposition 8.3.1.** _Regard the statistical model_ (8.2) _and let_ 0 < _!_ < 1 _be a significance level. The hypothesis test_ **T** = (X0, X1) _with_ 

**==> picture [302 x 10] intentionally omitted <==**

_is an !-significance test to check_ H0 : _(_ = _(_ 0 _against_ H1 : _(_ /= _(_ 0 _. Here n_ 0 _and n_ 1 _are defined as in eqs._ (8.3) _and_ (8.4) _._ 

**Proof:** Since C0 consists only of the point { _(_ 0}, an arbitrary test **T** = (X0, X1) is an _!_ -significance test if and only if _Bn_ , _(_ 0 (X1) ≤ _!_ . Now let **T** be as in the formulation of the proposition. By the definition of the numbers _n_ 0 and _n_ 1 we obtain 

**==> picture [282 x 32] intentionally omitted <==**

that is, as claimed, the test **T** := (X0, X1) is an _!_ -significance test. Note that the region X1 is chosen maximal. In fact, neither _n_ 0 can be enlarged nor _n_ 1 can be made smaller. ∎ 

**Remark 8.3.2.** In this test the critical region X1 consists of two parts or tails. Therefore, this type of hypothesis test is called **two-sided test** . 

**Example 8.3.3.** In an urn is an unknown number of white and black balls. Let _(_ ∈ [0, 1] be the proportion of white balls. We conjecture that there are as many white as black balls in the urn. That is, the null hypothesis is H0 : _(_ = 0.5. To test this hypothesis we 

**317** 

8.3 Tests for Binomial Distributed Populations 

choose one after the other 100 balls with replacement. In order to determine _n_ 0 and _n_ 1 in this situation let _>_ be defined as 

**==> picture [117 x 32] intentionally omitted <==**

Numerical calculations give 

_>_ (37) = 0.00331856, _>_ (38) = 0.00601649, _>_ (39) = 0.0104894 

_>_ (40) = 0.0176001, _>_ (41) = 0.028444, _>_ (42) = 0.044313 

_>_ (43) = 0.0666053, _>_ (44) = 0.096674, _>_ (45) = 0.135627 

_>_ (46) = 0.184101, _>_ (47) = 0.242059, _>_ (48) = 0.30865, 

_>_ (49) = 0.382177, _>_ (50) = 0.460205 . 

If the significance level is chosen as _!_ = 0.1 we see that _>_ (42) ≤ 0.05, but _>_ (43) > 0.05. Hence, by the definition of _n_ 0 in eq. (8.3), it follows that _n_ 0 = 42. By symmetry, for _n_ 1 defined in eq. (8.4), we get _n_ 1 = 58. Consequently, the regions of acceptance and rejection are given by 

**==> picture [258 x 10] intentionally omitted <==**

For example, if we observe during 100 trials _k_ white balls for some _k_ < 42 or some _k_ > 58, then we may be quite sure that our null hypothesis is wrong, that is, the number of white and black balls is significantly different. This assertion is 90% sure. 

If we want to be more secure about the conclusion, we have to choose a smaller significance level. For example, if we take _!_ = 0.01, the values of _>_ imply _n_ 0 = 37 and _n_ 1 = 63, hence 

**==> picture [260 x 10] intentionally omitted <==**

Again we see that a smaller bound for the probability of a type I error leads to an enlargement of X0, thus, to an increase of the chance for a type II error. 

**One-Sided Tests:** Now the null hypothesis is H0 : _(_ ≤ _(_ 0 for some _(_ 0 ∈ [0, 1]. In the context of Example 8.1.3 we claim that the proportion of white balls in the urn does not exceed _(_ 0. For instance, if _(_ 0 = 1/2, then we want to test whether or not the number of white balls is less than or equal to that of black ones. 

Before we present a most powerful test for this situation let us define a number _n_ 0 depending on _(_ 0 and on the significance level 0 < _!_ < 1. 

**318** 8 Mathematical Statistics 

**==> picture [270 x 73] intentionally omitted <==**

Now we are in a position to state the most powerful one-sided _!_ -test for a binomial distributed population. 

**Proposition 8.3.4.** _Suppose_ X = {0, _. . ._ , _n_ } _, and let_ (X , P(X ), _Bn_ , _(_ ) _(_ ∈[0,1] _be the statistical model describing a binomial distributed population. Given_ 0 < _!_ < 1 _, define n_ 0 _by eq._ (8.5) _and set_ X0 = {0, _. . ._ , _n_ 0} _, hence_ X1 = { _n_ 0 + 1, _. . ._ , _n_ } _. Then_ **T** = (X0, X1) _is the most powerful !-test to check the null hypothesis_ H0 : _(_ ≤ _(_ 0 _against_ H1 : _(_ > _(_ 0 _._ 

**Proof:** With an arbitrary 0 ≤ _n_[′] ≤ _n_ define the region of acceptance X0 of a test **T** by X0 = {0, _. . ._ , _n_[′] }. Then its power function is given by 

**==> picture [280 x 30] intentionally omitted <==**

To proceed further we need the following lemma. 

**Lemma 8.3.5.** _The power function_ (8.6) _is nondecreasing in_ [0, 1] _._ 

**Proof:** Suppose in an urn there are white, red, and black balls. Their proportions are _(_ 1, _(_ 2 – _(_ 1 and 1– _(_ 2 for some 0 ≤ _(_ 1 ≤ _(_ 2 ≤ 1. Choose _n_ balls with replacement. Let _X_ be the number of chosen white balls, and _Y_ is the number of balls that were either white or red. Then _X_ is _Bn_ , _(_ 1 -distributed, while _Y_ is distributed according to _Bn_ , _(_ 2 . Moreover, _X_ ≤ _Y_ , hence it follows that P( _X_ > _n_[′] ) ≤ P( _Y_ > _n_[′] ), which leads to 

**==> picture [210 x 28] intentionally omitted <==**

This being true for all _(_ 1 ≤ _(_ 2 completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

An application of Lemma 8.3.5 implies that the above test **T** is an _!_ -significance test if and only if 

**==> picture [192 x 30] intentionally omitted <==**

In order to minimize the probability of a type II error, we have to choose X0 as small as possible. That is, if we replace _n_[′] by _n_[′] – 1, the modified test is no longer an _!_ -test. 

**319** 

8.4 Tests for Normally Distributed Populations 

Thus, the optimal choice is _n_[′] = _n_ 0 where _n_ 0 is defined by eq. (8.5). This completes the proof of Proposition 8.3.4. ∎ 

**Example 8.3.6.** Let us come back to the problem investigated in Example 8.1.3. Our null hypothesis is H0 : _(_ ≤ 1/2, that is, we claim that at most half of the balls are white. To test H0, we choose 100 balls and record their color. Let _k_ be the number of observed white balls. For which _k_ must we reject H0 with a security of 90%? 

_Answer:_ Since 

**==> picture [259 x 29] intentionally omitted <==**

for _!_ = 0.1 the number _n_ 0 in eq. (8.5) equals _n_ 0 = 56. Consequently, the region of acceptance for the best 0.1-test is given by X0 = {0, _. . ._ , 56}. Thus, whenever there are 57 or more white balls among the chosen 100 the hypothesis has to be rejected. The probability for a wrong decision is less than or equal to 0.1. 

Making the significance level smaller, for example, taking _!_ = 0.01, this implies _n_ 0 = 63. Hence, if the number of white balls is 64 or larger, a rejection of H0 is 99% sure. 

**Remark 8.3.7.** Example 8.3.6 emphasizes once more the **dilemma** of hypothesis testing. The price one pays for higher security, when rejecting H0, is the increase of the likelihood of a type II error. For instance, replacing _!_ = 0.1 by _!_ = 0.01 in the previous example leads to an enlargement of X0 from {0, _. . ._ , 56} to {0, _. . ._ , 63}. Thus, if we observe 60 white balls, we reject H0 in the former case, but we cannot reject it in the latter one. This once more stresses the fact that an observation of an _x_ ∈X0 does not guarantee that H0 is true. It only means that the observed sample does not allow us to reject the hypothesis. 

## **8.4 Tests for Normally Distributed Populations** 

During this section we always assume X = R _[n]_ . That is, our samples are vectors _x_ = ( _x_ 1, _. . ._ , _xn_ ) with _xj_ ∈ R. Given a sample _x_ ∈ R _[n]_ , we derive from it the following quantities that will soon play a crucial role. 

**Definition 8.4.1.** If _x_ = ( _x_ 1, _. . ._ , _xn_ ) ∈ R _[n]_ , then we set 

**==> picture [289 x 30] intentionally omitted <==**

**320** 8 Mathematical Statistics 

The number _x_ ¯ is said to be the **sample mean** of _x_ , while _s_[2] _x_[and] _[3] x_[2][are][said][to] ~~be the~~ ~~**unbiased sample variance** and the~~ ~~**(biased) sample variance** of the~~ vector _x_ , respectively. 

Analogously, if _X_ = ( _X_ 1, _. . ._ , _Xn_ ) is an _n_ -dimensional random vector,[3] then we define the corresponding expressions pointwise. For instance, we have 

**==> picture [250 x 30] intentionally omitted <==**

## **8.4.1 Fisher’s Theorem** 

We are going to prove important properties of normally distributed populations. They turn out to be the basis for all hypothesis tests in the normally distributed case. The starting point is a crucial lemma going back to Ronald Aylmer Fisher. 

**Lemma 8.4.2 (Fisher’s lemma).** _Let Y_ 1, _. . ._ , _Yn be independent_ N (0, 1) _-distributed rann dom variables and let B_ = � _"ij_ � _i_ , _j_ =1 _[be][a][unitary][n]_[×] _[n][matrix.][The][random][variables] Z_ 1, _. . ._ , _Zn are defined as_ 

**==> picture [106 x 30] intentionally omitted <==**

_They possess the following properties._ 

- _(i) The variables Z_ 1, _. . ._ , _Zn are also independent and_ N (0, 1) _-distributed._ 

- _(ii) For m_ < _n let the quadratic form Q on_ R _[n] be defined by_ 

**==> picture [84 x 30] intentionally omitted <==**

_Then Q is independent of all Z_ 1, _. . ._ , _Zm and distributed according to 7n_[2] – _m[.]_ 

**Proof:** Assertion (i) was already proven in Proposition 6.1.16. 

> **3** To simplify the notation, now and later on, we denote random vectors by _X_ , not by _X_[⃗] as we did before. This should not lead to confusion. 

**321** 

8.4 Tests for Normally Distributed Populations 

Let us verify (ii). The matrix _B_ is unitary, thus it preserves the length of vectors in R _[n]_ . Applying this to _Y_ = ( _Y_ 1, _. . ._ , _Yn_ ) and _Z_ = _BY_ gives 

**==> picture [148 x 30] intentionally omitted <==**

which leads to 

**==> picture [216 x 12] intentionally omitted <==**

By virtue of (i) the random variables _Z_ 1, _. . ._ , _Zn_ are independent, hence by eq. (8.8) and Remark 4.1.10 the quadratic form _Q_ is independent of _Z_ 1, _. . ._ , _Zm_ . 

Recall that _Zm_ +1, _. . ._ , _Zn_ are independent N (0, 1)-distributed. Thus, in view of eq. (8.8), Proposition 4.6.17 implies that _Q_ is _7n_[2] – _m_[-distributed.][Observe][that] _[Q]_[is][the] sum of _n_ – _m_ squares. ∎ 

Now we are in a position to state and prove one of the most important results in Mathematical Statistics. 

**Proposition 8.4.3 (Fisher’s theorem).** _Suppose X_ 1, _. . ._ , _Xn are independent and distributed according to_ N ( _,_ , _3_[2] ) _for some ,_ ∈ R _and some 3_[2] > 0 _. Then the following are valid:_ 

**==> picture [249 x 77] intentionally omitted <==**

_where sX_ := +� _s_[2] _X[. Furthermore,][X and s]_[¯][2] _X[are independent random variables.]_ 

**Proof:** Let us begin with the proof of assertion (8.9). Since the _Xj_ s are independent and N ( _,_ , _3_[2] )-distributed, by Proposition 4.6.18 their sum _X_ 1 + ⋅⋅⋅ + _Xn_ possesses an _X_ N¯ (is _n,_ N,¯ _n_ ( _,3_ ,[2] _3_ ) distribution. Consequently, an application of Proposition 4.2.3 implies that[2] / _n_ )-distributed, hence, another application of Proposition 4.2.3 tells us that _3X_ /– ~~[√]~~ _,n_[is standard normal. This completes the proof of statement (8.9).] We turn now to the verification of the remaining assertions. Letting 

**==> picture [224 x 21] intentionally omitted <==**

**322** 8 Mathematical Statistics 

the random variables _Y_ 1, _. . ._ , _Yn_ are independent N (0, 1)-distributed. Moreover, their (unbiased) sample variance may be calculated by 

**==> picture [298 x 73] intentionally omitted <==**

To proceed further, set _b_ 1 := ( _n_[–1/2] , _. . ._ , _n_[–1/2] ), and note that _b_ 1 is a normalized _n_ -dimensional vector, that is, we have | _b_ 1|2 = 1. Let _E_ ⊆ R _[n]_ be the ( _n_ – 1)-dimensional subspace consisting of elements that are perpendicular to _b_ 1. Choosing an orthonormal basis _b_ 2, _. . ._ , _bn_ in _E_ , then, by the choice of _E_ , the vectors _b_ 1, _. . ._ , _bn_ form an orthonormal basis in R _[n]_ . If _bi_ = ( _"i_ 1, _. . ._ , _"in_ ), 1 ≤ _i_ ≤ _n_ , let _B_ be the _n_ × _n_ -matrix with entries _"ij_ , that is, the vectors _b_ 1, _. . ._ , _bn_ are the rows of _B_ . Since ( _bi_ ) _[n] i_ =1[are orthonormal,] _B_ is unitary. 

As in Lemma 8.4.2, define _Z_ 1, _. . ._ , _Zn_ by 

**==> picture [106 x 29] intentionally omitted <==**

and the quadratic form _Q_ (with _m_ = 1) as 

**==> picture [70 x 29] intentionally omitted <==**

Because of Lemma 8.4.2, the quadratic form _Q_ is _7n_[2] –1[-distributed and, furthermore, it] is independent of _Z_ 1. By the choice of _B_ and of _b_ 1, 

**==> picture [92 x 13] intentionally omitted <==**

hence _Z_ 1 = _n_[1/2] _Y_[¯] , and by eq. (8.13) this leads to 

**==> picture [135 x 30] intentionally omitted <==**

This observation implies ( _n_ – 1) _s_[2] _Y_[is] _[ 7] n_[2] –1[-distributed and, moreover, (] _[n]_[ – 1)] _[s]_[2] _Y_[and] _[ Z]_[1] are independent, thus also _s_[2] _Y_[and] _[ Z]_[1][.] 

8.4 Tests for Normally Distributed Populations **323** 

¯ The choice of the _Yj_ s in eq. (8.12) immediately implies _Y_[¯] = _X3_ – _,_[, hence] 

**==> picture [249 x 33] intentionally omitted <==**

which proves assertion (8.10). 

Recall that _Z_ 1 = _n_[1/2][ ¯] _Y_ = _n_[1/2] _[X]_[¯] _3_[–] _[,]_[, which leads to] _[X]_[¯][=] _[n]_[–1/2] _[ 3][Z]_[1][+] _[ ,]_[. Thus, because] of Proposition 4.1.9, the independence of _s_[2] _Y_[=] _[s]_[2] _X_[/] _[3]_[2][and] _[ Z]_[1][implies that] _[ s]_[2] _X_[and] _[X]_[¯][ are] independent as well. 

¯ It remains to prove statement (8.11). We already know that _V_ :=[√] _n X3_ – _,_[is standard] normal, and _W_ := ( _n_ – 1) _s_[2] _X_[/] _[3]_[2][is] _[7] n_[2] –1[-distributed.][Since][they][are][independent,][by] Proposition 4.7.8, applied with _n_ – 1, we get 

**==> picture [176 x 33] intentionally omitted <==**

This implies assertion (8.11) and completes the proof of the proposition. 

∎ 

**Remark 8.4.4.** It is important to mention that the random variables _X_ 1, _. . ._ , _Xn_ satisfy the assumptions of Proposition 8.4.3 if and only if the vector ( _X_ 1, _. . ._ , _Xn_ ) is N ( _,_ , _3_[2] )[⊗] _[n]_ - distributed or, equivalently, if its probability distribution is N ( _,_ ⃗, _3_[2] _In_ ). 

## **8.4.2 Quantiles** 

Quantiles may be defined in a quite general way. However, we will restrict ourselves to those quantiles that will be used later on. The first quantiles we consider are those of the standard normal distribution. 

**Definition 8.4.5.** Let I be the distribution function of N (0, 1), as it was introduced in Definition 1.62. For a given _"_ ∈ (0, 1), the _"_ -quantile _z"_ of the standard ~~normal distribution is the unique real number satisfying~~ 

**==> picture [172 x 13] intentionally omitted <==**

Another way to define _z"_ is as follows. Let _X_ be a standard normal random variable. Then _z"_ is the unique real number such that 

**==> picture [58 x 12] intentionally omitted <==**

The following properties of _z"_ will be used later on. 

**324** 8 Mathematical Statistics 

**Proposition 8.4.6.** _Let X be standard normally distributed. Then the following are valid_ 

1. _We have z"_ ≤ 0 _for "_ ≤ 1/2 _and z"_ > 0 _for "_ > 1/2 _._ 

2. P{ _X_ ≥ _z"_ } = 1 – _"._ 

3. _If_ 0 < _"_ < 1 _, then z_ 1– _"_ = – _z"_ . 

4. _For_ 0 < _!_ < 1 _we have_ P{| _X_ | ≥ _z_ 1– _!_ /2} = _!_ . 

**Proof:** The first property easily follows by I(0) = 1/2, hence I( _t_ ) > 1/2 if and only if _t_ > 0. 

Let _X_ be standard normal. Then P{ _X_ ≥ _z"_ } = 1 – P{ _X_ ≤ _z"_ } = 1 – _"_ , which proves the second assertion. 

Since – _X_ is standard normal as well, by 2. it follows that 

**==> picture [180 x 11] intentionally omitted <==**

hence _z_ 1– _"_ = – _z"_ as asserted. 

To prove the fourth assertion note that properties 2 and 3 imply 

**==> picture [174 x 12] intentionally omitted <==**

**==> picture [180 x 28] intentionally omitted <==**

Here we used 1 – _!_ /2 > 1/2 implying _z_ 1– _!_ /2 > 0, hence the events { _X_ ≤ – _z_ 1– _!_ /2} and { _X_ ≥ _z_ 1– _!_ /2} are disjoint. ∎ 

The next quantile, needed later on, is that of a _7n_[2][distribution.] 

**Definition 8.4.7.** Let _X_ be distributed according to _7n_[2][and let 0][ <] _[ "]_[ <][ 1. The unique] (positive) number _7n_[2] ; _"_[satisfying] 

P{ _X_ ≤ _7n_[2] ; _"_[} =] _[ "]_ is called _"_ -quantile of the _7n_[2][-distribution.] 

Two other, equivalent, ways to introduce these quantiles are as follows. 1. If _X_ 1, _. . ._ , _Xn_ are independent standard normal, then 

**==> picture [111 x 14] intentionally omitted <==**

**325** 

8.4 Tests for Normally Distributed Populations 

2. The quantile _7n_[2] ; _"_[satisfies] 

**==> picture [136 x 26] intentionally omitted <==**

For later purposes we mention also the following property. If 0 < _!_ < 1, then for any _7n_[2][-distributed random variable] _[ X]_[,] 

**==> picture [107 x 14] intentionally omitted <==**

In a similar way we define now the quantiles of Student’s _tn_ and of Fisher’s _Fm_ , _n_ distributions. For their descriptions we refer to Definitions 4.7.6 and 4.7.13, respectively. 

**Definition 8.4.8.** Let _X_ be _tn_ -distributed and let _Y_ be distributed according to _Fm_ , _n_ . For _"_ ∈ (0, 1) the _"_ -quantiles _tn_ ; _"_ and _Fm_ , _n_ ; _"_ of the _tn_ - and _Fm_ , _n_ -distributions are the ~~unique numbers satisfying~~ 

**==> picture [165 x 12] intentionally omitted <==**

**Remark 8.4.9.** Let _X_ be _tn_ distributed. Then – _X_ is _tn_ distributed as well, hence P{ _X_ ≤ _s_ } = P{– _X_ ≤ _s_ } for _s_ ∈ R. Therefore, as in the case of the normal distribution, we get – _tn_ ; _"_ = _tn_ ;1– _"_ , and also 

**==> picture [250 x 11] intentionally omitted <==**

**Remark 8.4.10.** Another way to introduce the quantiles of the _Fm_ , _n_ -distribution is as follows. Let _X_ and _Y_ be independent and distributed according to _7m_[2][and] _[7] n_[2][,] respectively. The quantile _Fm_ , _n_ ; _"_ is the unique number satisfying 

**==> picture [94 x 24] intentionally omitted <==**

If _s_ > 0, then 

**==> picture [207 x 24] intentionally omitted <==**

which immediately implies 

**==> picture [71 x 24] intentionally omitted <==**

**326** 8 Mathematical Statistics 

## **8.4.3** _**Z**_ **-Tests or Gauss Tests** 

Suppose we have an item of unknown length. In order to get some information about its length, we measure the item _n_ times with an instrument of known accuracy. As sample we get a vector _x_ = ( _x_ 1, _. . ._ , _xn_ ), where _xj_ is the value obtained in the _j_ th measurement. These measurements were executed independently, thus, we may assume that the _xj_ s are independent N ( _,_ , _3_ 0[2][)-distributed with known] _[ 3]_ 0[2][>][0 and unknown] length _,_ ∈ R. Therefore, the describing statistical model is 

**==> picture [232 x 15] intentionally omitted <==**

From the hypothesis, two types of tests apply in this case. We start with the so-called **one-sided Z-test** (also called one-sided Gauss test). Here the null hypothesis is H0 : _,_ ≤ _,_ 0, where _,_ 0 ∈ R is a given real number. Consequently, the alternative hypothesis is H1 : _,_ > _,_ 0, that is, C0 = (–∞, _,_ 0] while C1 = ( _,_ 0, ∞). In the above context this says that we claim that the length of the item is less than or equal to a given _,_ 0, and to check this we measure the item _n_ times. 

**Proposition 8.4.11.** _Let !_ ∈ (0, 1) _be a given security level. Then_ **T** = (X0, X1) _with_ 

**==> picture [150 x 18] intentionally omitted <==**

_and with_ 

**==> picture [150 x 18] intentionally omitted <==**

_is an !-significance test to check_ H0 _against_ H1 _. Here z_ 1– _! denotes the_ (1 – _!_ ) _-quantile introduced in Definition 8.4.5._ 

**Proof:** The assertion of Proposition 8.4.11 says that 

**==> picture [157 x 19] intentionally omitted <==**

To verify this, let us choose an arbitrary _,_ ≤ _,_ 0 and define _S_ : R _[n]_ → R by 

**==> picture [230 x 22] intentionally omitted <==**

Regard _S_ as a random variable on the probability space (R _[n]_ , B(R _[n]_ ), N ( _,_ , _3_ 0[2][)][⊗] _[n]_[). Then,] by property (8.9), it is standard normally distributed.[4] Consequently, 

**4** This fact is crucial. For better understanding, here is a more detailed reasoning. Define random variables _Xj_ on the probability space (R _[n]_ , B(R _[n]_ ), N ( _,_ , _3_ 0[2][)][⊗] _[n]_[)][by] _[X][j]_[(] _[x]_[)][=] _[x][j]_[,][where] _[x]_[=][(] _[x]_[1][,] _[ . . .]_[ ,] _[ x][n]_[).] Then the random vector _X_ = ( _X_ 1, _. . ._ , _Xn_ ) is the identity on R _[n]_ , hence N ( _,_ , _3_ 0[2][)][⊗] _[n]_[-distributed. In view] of Remark 8.4.4 and by ¯ _X_ ( _x_ ) – _, S_ ( _x_ ) = √ _n_ , _3_ 0 

assertion (8.9) applies for _S_ , that is, it is N (0, 1)-distributed. 

**327** 

8.4 Tests for Normally Distributed Populations 

**==> picture [247 x 12] intentionally omitted <==**

Since _,_ ≤ _,_ 0, we have 

**==> picture [236 x 34] intentionally omitted <==**

hence, by eq. (8.16), it follows that 

**==> picture [219 x 12] intentionally omitted <==**

This completes the proof. 

∎ 

What does the power function of the _Z_ -test in Proposition 8.4.11 look like? If _S_ is as in eq. (8.15), then, according to Definition 8.2.11, 

**==> picture [263 x 79] intentionally omitted <==**

In particular, _"_ **T** is increasing on R with _"_ **T** ( _,_ 0) = _!_ . Moreover, we see that _"_ **T** ( _,_ ) < _!_ if _,_ < _,_ 0, and _"_ **T** ( _,_ ) > _!_ for _,_ > _,_ 0. 

**==> picture [197 x 122] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.0<br>0.8<br>0.6<br>0.4<br>0.2<br>1 2 3 4<br>**----- End of picture text -----**<br>


**Figure 8.1:** Power function of **T** with _!_ = 0.05, _,_ 0 = 2, _3_ 0 = 1, and _n_ = 10. 

**328** 8 Mathematical Statistics 

While the critical region of a one-sided _Z_ -test is an interval, in the case of the **twosided Z-test** it is the union of two intervals. Here the null hypothesis is H0 : _,_ = _,_ 0, hence the alternative hypothesis is given as H1 : _,_ /= _,_ 0. 

**Proposition 8.4.12.** _The test_ **T** = (X0, X1) _, where_ 

**==> picture [238 x 18] intentionally omitted <==**

_and_ X1 = R _[n]_ \X0 _, is an !-significance test to check_ H0 : _,_ = _,_ 0 _against_ H1 : _,_ /= _,_ 0 _._ 

**Proof:** Since here C0 = { _,_ 0}, the proof becomes easier than in the one-sided case. We only have to verify that 

**==> picture [217 x 12] intentionally omitted <==**

Regarding _S_ , defined by 

**==> picture [76 x 23] intentionally omitted <==**

as random variable on (R _[n]_ , B(R _[n]_ ), N ( _,_ 0, _3_ 0[2][)][⊗] _[n]_[), by the same arguments as in the pre-] vious proof, it is standard normally distributed. Thus, using assertion 4 of Proposition 8.4.6, we obtain 

**==> picture [240 x 12] intentionally omitted <==**

Of course, this completes the proof. 

**==> picture [7 x 6] intentionally omitted <==**

## **8.4.4** _**t**_ **-Tests** 

The problem is similar to the one considered in the case of the _Z_ -test. But, there is one important difference. We do no longer assume that the variance is known, which will be so in most cases. Therefore, this test is more realistic than the _Z_ -test. 

The starting point is the statistical model 

**==> picture [148 x 13] intentionally omitted <==**

Observe that the unknown parameter is now a vector ( _,_ , _3_[2] ) ∈ R × (0, ∞). We begin by investigating the **one-sided t-test** . Given some _,_ 0 ∈ R, the null hypothesis is as before, that is, we have H0 : _,_ ≤ _,_ 0. In the general setting that means C0 = (–∞, _,_ 0] × (0, ∞), while C1 = ( _,_ 0, ∞) × (0, ∞) 

**329** 

8.4 Tests for Normally Distributed Populations 

To formulate the next result, let us shortly recall the following notations. If _s_[2] _x_ denotes the unbiased sample variance, as defined in eq. (8.7), then we set _sx_ := +� _s_[2] _x_ . Furthermore, _tn_ –1;1– _!_ denotes the (1– _!_ )-quantile of the _tn_ –1-distribution, as introduced in Definition 8.4.8. 

**Proposition 8.4.13.** _Given !_ ∈ (0, 1) _, the regions_ X0 _and_ X1 _in_ R _[n] are defined by_ 

**==> picture [160 x 18] intentionally omitted <==**

_and_ X1 = R _[n]_ \X0 _. With this choice of_ X0 _and_ X1 _, the test_ **T** = (X0, X1) _is an !-significance test for_ H0 : _,_ ≤ _,_ 0 _against_ H1 : _,_ > _,_ 0 _._ 

**Proof:** Given _,_ ≤ _,_ 0, define the random variable _S_ on (R _[n]_ , B(R _[n]_ ), N ( _,_ , _3_[2] )[⊗] _[n]_ ) as 

**==> picture [113 x 22] intentionally omitted <==**

Property (8.11) implies that _S_ is _tn_ –1-distributed, hence by the definition of the quantile _tn_ –1;1– _!_ , it follows that 

**==> picture [158 x 12] intentionally omitted <==**

From _,_ ≤ _,_ 0 we easily derive 

**==> picture [119 x 11] intentionally omitted <==**

thus, as asserted, 

**==> picture [252 x 19] intentionally omitted <==**

**==> picture [7 x 6] intentionally omitted <==**

As in the case of the _Z_ -test, the null hypothesis of the **two-sided t-test** is H0 : _,_ = _,_ 0 for some _,_ 0 ∈ R. Again, we do not assume that the variance is known. 

A two-sided _t_ -test with significance level _!_ may be constructed as follows. 

**Proposition 8.4.14.** _Given !_ ∈ (0, 1) _, define regions_ X0 _and_ X1 _in_ R _[n] by_ 

**==> picture [163 x 24] intentionally omitted <==**

_and_ X1 = R _[n]_ \X0 _. Then_ **T** = (X0, X1) _is an !-significance test for_ H0 : _,_ = _,_ 0 _against_ H1 : _,_ /= _,_ 0 _._ 

**330** 8 Mathematical Statistics 

Proposition 8.4.14 is proven by similar methods, as we have used for the proofs of Propositions 8.4.12 and 8.4.13. Therefore, we decline to prove it here. 

**Example 8.4.15.** We claim a certain workpiece has a length of 22 inches. Thus, the null hypothesis is H0 : _,_ = 22. To check H0, we measure the piece 10 times under the same conditions. The 10 values we obtained are (in inches) 

**==> picture [284 x 8] intentionally omitted <==**

Do these values allow us to reject the hypothesis or do they confirm it? We have 

**==> picture [284 x 23] intentionally omitted <==**

If we choose the security level _!_ = 0.05, we have to investigate the quantile _t_ 9;0.975, which equals _t_ 9;0.975 = 2.26. This lets us conclude the observed vector _x_ = ( _x_ 1, _. . ._ , _x_ 10) belongs to X1, and we may reject H0. Consequently, with a security of 95% we may say, _,_ /= 22. 

**Remark 8.4.16.** If we plug these 10 values into a mathematical program, the result will be a number _!_ 0 = 0.00128927. What does this number tell us? It says the following. If we have chosen a significance level _!_ with _!_ > _!_ 0, then we have to reject H0. But, if the chosen _!_ satisfies _!_ < _!_ 0, then we fail to reject H0. In our case we had _!_ = 0.05 > 0.00128927 = _!_ 0, hence we may reject H0. 

## **8.4.5** _**7**_ **[2] -Tests for the Variance** 

The aim of this section is to get some information about the (unknown) variance of a normal distribution. Again we have to distinguish between the following two cases. The expected value is known or, otherwise, the expected value is unknown. 

Let us start with the former case, that is, we assume that the _expected value is known_ to be some _,_ 0 ∈ R. Then the statistical model is (R _[n]_ , B(R _[n]_ ), N ( _,_ 0, _3_[2] )[⊗] _[n]_ ) _3_ 2>0. In the **one-sided** _7_ **[2] -test** , the null hypothesis is H0 : _3_[2] ≤ _3_ 0[2][, for some given] _[ 3]_ 0[2][>][0,] while in the **two-sided** _7_ **[2] -test** we claim that H0 : _3_[2] = _3_ 0[2][.] 

**Proposition 8.4.17.** _In the one-sided setting, an !-significance 7_[2] _-test_ **T** = (X0, _X_ 1) _is given by_ 

**==> picture [166 x 35] intentionally omitted <==**

**331** 

8.4 Tests for Normally Distributed Populations 

_For the two-sided case, choose_ 

**==> picture [202 x 35] intentionally omitted <==**

_to obtain an !-significance test. In both cases the critical region is_ X1 := R _[n]_ \X0 _._ 

**Proof:** We prove the assertion only in the (slightly more difficult) one-sided case. For an arbitrarily chosen _3_[2] ≤ _3_ 0[2][, let][ N][(] _[,]_[0][,] _[ 3]_[2][)][⊗] _[n]_[be the underlying probability measure.] We define now the random variables _Xj_ : R _[n]_ → R as _Xj_ ( _x_ ) = _xj_ for _x_ = ( _x_ 1, _. . ._ , _xn_ ). Then the _Xj_ s are independent N ( _,_ 0, _3_[2] )-distributed. The normalization _Yj_ := _Xj_ – _3,_ 0 leads to independent standard normal _Yj_ s. Thus, if 

**==> picture [114 x 30] intentionally omitted <==**

then by Proposition 4.6.17, the random variable _S_ is _7n_[2][-distributed. By the definition of] quantiles, we arrive at 

**==> picture [161 x 12] intentionally omitted <==**

Since _3_[2] ≤ _3_ 0[2][, it follows that] 

**==> picture [118 x 13] intentionally omitted <==**

hence N ( _,_ 0, _3_[2] )[⊗] _[n]_ (X1) ≤ _!_ . This proves, as asserted, that **T** = (X0, X1) is an _!_ -significance test. ∎ 

Let us now turn to the case where the _expected value is unknown_ . Here the statistical model is given by 

**==> picture [148 x 14] intentionally omitted <==**

In the **one-sided case** , the parameter set C = R × (0, ∞) splits up into C = C0 ∪ C1 with 

**==> picture [170 x 13] intentionally omitted <==**

## In the **two-sided case** we have 

**==> picture [205 x 12] intentionally omitted <==**

**332** 8 Mathematical Statistics 

**Proposition 8.4.18.** _In the one-sided case, an !-significance test_ **T** = (X0, _X_ 1) _is given by_ 

**==> picture [154 x 26] intentionally omitted <==**

_In the two-sided case, choose the region of acceptance as_ 

**==> picture [184 x 26] intentionally omitted <==**

_to get an !-significance test. Again, the critical regions are given by_ X1 := R _[n]_ \X0 _._ 

**Proof:** The proof is very similar to the one of Proposition 8.4.17, but with some important difference. Here we have to set 

**==> picture [113 x 23] intentionally omitted <==**

Then property (8.10) applies, and it lets us conclude that _S_ is _7n_[2] –1[-distributed, provided] that N ( _,_ , _3_[2] )[⊗] _[n]_ is the true probability measure. After that observation the proof is completed as the one of Proposition 8.4.17. ∎ 

## **8.4.6 Two-Sample** _**Z**_ **-Tests** 

The two-sample _Z_ -test compares the parameters of two different populations. Suppose we are given two different series of data, say _x_ = ( _x_ 1, _. . ._ , _xm_ ) and _y_ = ( _y_ 1, _. . ._ , _yn_ ), which were obtained independently by executing _m_ experiments of the first kind and _n_ of the second one. Combine both series to a single vector ( _x_ , _y_ ) ∈ R _[m]_[+] _[n]_ . 

A typical example for the described situation is as follows. A farmer grows grain on two different acres. On one acre he added fertilizer, on the other one he did not. Now he wants to figure out whether or not adding fertilizer influenced the amount of grain gathered. Therefore, he measures the amount of grain on the first acre at _m_ different spots and those on the second one at _n_ spots. The aim is to compare the mean values in both series of experiments. 

We suppose that the samples _x_ 1, _. . ._ , _xm_ of the first population are independent and _N_ ( _,_ 1, _3_ 1[2][)-distributed, while the] _[ y]_[1][,] _[ . . .]_[ ,] _[ y][n]_[ of the second population are independ-] ent and N ( _,_ 2, _3_ 2[2][)-distributed. Typical questions are as follows. Do we have] _[ ,]_[1][=] _[ ,]_[2][ or,] maybe, only _,_ 1 ≤ _,_ 2? One may also ask whether or not _3_ 1[2][=] _[ 3]_ 2[2][or, maybe, only] _[ 3]_ 1[2][≤] _[3]_ 2[2][.] To apply the two-sample _Z_ -test, one has to suppose the variances _3_ 1[2][and] _[3]_ 2[2][as] known. This reduces the number of parameters from 4 to 2, namely to _,_ 1 and _,_ 2 in R. Thus, the describing statistical model is given by 

**==> picture [282 x 15] intentionally omitted <==**

**333** 

8.4 Tests for Normally Distributed Populations 

Recall that N ( _,_ 1, _3_ 1[2][)][⊗] _[m]_[⊗N][(] _[,]_[2][,] _[ 3]_ 2[2][)][⊗] _[n]_[denotes][the][multivariate][normal][distribution] with expected value ( ~~�~~ _,_ 1, _. . ._ ~~��~~ , _,_ ~~�~~ 1, _,_ ~~�~~ 2, _. . ._ ~~��~~ , _,_ ~~�~~ 2) and covariance matrix _R_ = ( _rij_ ) _[m] i_ , _j_[+] =1 _[n]_[, where] _m n rii_ = _3_ 1[2][if 1][ ≤] _[i]_[ ≤] _[m]_[, and] _[ r][ii]_[=] _[ 3]_ 2[2][if] _[ m]_[ <] _[ i]_[ ≤] _[m]_[ +] _[ n]_[. Furthermore,] _[ r][ij]_[= 0 if] _[ i]_[/=] _[ j]_[.] 

**Proposition 8.4.19.** _The statistical model is that in_ (8.18) _. To test_ H0 : _,_ 1 ≤ _,_ 2 _against_ H1 : _,_ 1 > _,_ 2 _, set_ 

**==> picture [200 x 30] intentionally omitted <==**

_and_ X1 = R _[m]_[+] _[n]_ \X0 _. Then the test_ **T** = (X0, X1) _is an !-significance test for checking_ H0 _against_ H1 _._ 

_To test_ H0 : _,_ 1 = _,_ 2 _against_ H1 : _,_ 1 /= _,_ 2 _, let_ 

**==> picture [205 x 30] intentionally omitted <==**

_and_ X1 = R _[m]_[+] _[n]_ \X0 _. Then the test_ **T** = (X0, X1) _is an !-significance test for checking_ H0 _against_ H1 _._ 

**Proof:** Since the proof of the two-sided case is very similar to that of the one-sided one, we only prove the first assertion. Thus, let us assume that H0 is valid, that is, we have _,_ 1 ≤ _,_ 2. Then we have to verify that 

**==> picture [246 x 12] intentionally omitted <==**

To prove this, we investigate the random variables _Xi_ and _Yj_ defined as _Xi_ ( _x_ , _y_ ) = _xi_ and _Yj_ ( _x_ , _y_ ) = _yj_ . Since the underlying probability space is 

**==> picture [182 x 12] intentionally omitted <==**

these random variables are independent and distributed according to N ( _,_ 1, _3_ 1[2][)][and] N ( _,_ 2, _3_ 2[2][), respectively. Consequently,] _[X]_[¯][is][ N] _,_ 1, _3m_ 1[2] -distributed, while _Y_[¯] is distrib� � uted according to N _,_ 2, _3n_ 2[2] . By the construction, _X_[¯] and _Y_[¯] are independent as well, � � and moreover since – _Y_[¯] is N – _,_ 2, _3n_ 2[2] -distributed, we conclude that the distribution � � of _X_[¯] – _Y_[¯] equals N _,_ 1 – _,_ 2, _3m_ 1[2][+] _3n_ 2[2] . Therefore, the mapping _S_ : R _[m]_[+] _[n]_ → R defined by � � 

**==> picture [219 x 27] intentionally omitted <==**

**334** 8 Mathematical Statistics 

is standard normal. By the definition of the quantiles, this leads to 

**==> picture [296 x 12] intentionally omitted <==**

Since we assumed H0 to be correct, that is, we suppose _,_ 1 ≤ _,_ 2, it follows that 

**==> picture [300 x 31] intentionally omitted <==**

Hence 

**==> picture [142 x 10] intentionally omitted <==**

which by eq. (8.20) implies estimate (8.19). This completes the proof of this part of the proposition. ∎ 

## **8.4.7 Two-Sample** _**t**_ **-Tests** 

The situation is similar as in the two-sample _Z_ -test, yet with one important difference. The variances _3_ 1[2][and] _[ 3]_ 2[2][of the two populations are no longer known. Instead, we have] to assume that they coincide, that is, we suppose 

**==> picture [56 x 12] intentionally omitted <==**

Therefore, there are three unknown parameters, the expected values _,_ 1, _,_ 2, and the common variance _3_[2] . Thus, the statistical model describing this situation is given by 

**==> picture [298 x 15] intentionally omitted <==**

To simplify the formulation of the next statement, introduce _T_ : R _[m]_[+] _[n]_ → R as 

**==> picture [319 x 33] intentionally omitted <==**

**Proposition 8.4.20.** _Let the statistical model be as in_ (8.21) _. If_ 

**==> picture [166 x 13] intentionally omitted <==**

_and_ X1 = R _[m]_[+] _[n]_ \X0 _, then_ **T** = (X0, X1) _is an !-significance test for_ H0 : _,_ 1 ≤ _,_ 2 _against_ H1 : _,_ 1 > _,_ 2 _._ 

_On the other hand, the test_ _**T**_ = (X0, X1) _with_ 

**==> picture [178 x 12] intentionally omitted <==**

_and_ X1 = R _[m]_[+] _[n]_ \X0 _is an !-significance test for_ H0 : _,_ 1 = _,_ 2 _against_ H1 : _,_ 1 /= _,_ 2 _._ 

**335** 

8.4 Tests for Normally Distributed Populations 

**Proof:** This time we prove the two-sided case, that is, the null hypothesis is given by H0 : _,_ 1 = _,_ 2. 

Let the random vectors _X_ = ( _X_ 1, _. . ._ , _Xm_ ) and _Y_ = ( _Y_ 1, _. . ._ , _Yn_ ) on R _[m]_[+] _[n]_ be defined with _Xi_ s and _Yj_ s as in the proof of Proposition 8.4.19, that is, we have _X_ ( _x_ , _y_ ) = _x_ and _Y_ ( _x_ , _y_ ) = _y_ . Then by Proposition 4.1.9 and Remark 4.1.10, the unbiased sample variances 

**==> picture [218 x 30] intentionally omitted <==**

are independent as well. Furthermore, by virtue of statement (8.10), the random variables 

**==> picture [110 x 23] intentionally omitted <==**

are distributed according to _7m_[2] –1[and] _[ 7] n_[2] –1[, respectively. Proposition 4.6.16 implies that] 

**==> picture [138 x 21] intentionally omitted <==**

is _7m_[2] + _n_ –2[-distributed. Since] _[ s]_[2] _X_[and] _[X]_[¯][ as well as] _[ s]_[2] _Y_[and] _[Y]_[¯][are independent, by Propos-] ition 8.4.3, this is also so for _S_ ([2] _X_ , _Y_ )[and] _[X]_[¯][ –] _[Y]_[¯][. As in the proof of Proposition 8.4.19, it] follows that _X_[¯] – _Y_[¯] is distributed according to N _,_ 1 – _,_ 2, _3m_ 1[2][+] _3n_ 2[2] . Assume now that � � H0 is true, that is, we have _,_ 1 = _,_ 2. Then the last observation implies that _3_ ~~[√]~~ √ _mmn_ + _n_[(][ ¯] _[X]_[–][ ¯] _[Y]_[)] is a standard normally distributed random variable and, furthermore, independent of _S_[2] ( _X_ , _Y_ )[. Thus, by Proposition 4.7.8, the distribution of the quotient] 

**==> picture [128 x 30] intentionally omitted <==**

where _S_ ( _X_ , _Y_ ) := +� _S_ ([2] _X_ , _Y_ )[, is] _[ t][m]_[+] _[n]_[–2][-distributed. If] _[ T]_[ is as in eq. (8.22), then it is not diffi-] cult to prove that _Z_ = _T_ ( _X_ , _Y_ ). Therefore, by the definition of _X_ and _Y_ , the mapping _T_ is a _tm_ + _n_ –2-distributed random variable on R _[m]_[+] _[n]_ , endowed with the probability measure P _,_ 1, _,_ 2, _3_ 2 = N ( _,_ 1, _3_[2] )[⊗] _[m]_ ⊗N ( _,_ 2, _3_[2] )[⊗] _[n]_ . By eq. (8.14) this implies 

**==> picture [264 x 13] intentionally omitted <==**

as asserted. 

∎ 

**336** 8 Mathematical Statistics 

## **8.4.8** _**F**_ **-Tests** 

In this final section about tests we compare the variances of two normally distributed sample series. Since the proofs of the assertions follow the schemes presented in the previous propositions, we decline to verify them here. We only mention the facts that play a crucial role during the proofs. 

1. If _X_ 1, _. . ._ , _Xm_ and _Y_ 1, _. . ._ , _Yn_ are independent and distributed according to N ( _,_ 1, _3_ 1[2][) and][ N][(] _[,]_[2][,] _[ 3]_ 2[2][), then] 

**==> picture [204 x 30] intentionally omitted <==**

are _7m_[2][and] _[7] n_[2][-distributed][and][independent.][Consequently,][the][quotient] _[V] W_[/] / _[m] n_[is] _Fm_ , _n_ -distributed. 

2. For _X_ 1, _. . ._ , _Xm_ and _Y_ 1, _. . ._ , _Yn_ independent and standard normal, the random variables 

**==> picture [113 x 27] intentionally omitted <==**

are independent and distributed according to _7m_[2] –1[and] _[7] n_[2] –1[,][respectively.][Thus,] assuming _3_ 1 = _3_ 2, the quotient _s_[2] _X_[/] _[s]_[2] _Y_[possesses an] _[ F][m]_[–1,] _[n]_[–1][-distribution.] 

When applying an _F_ -test, as before, two different cases have to be considered. (K) The expected values _,_ 1 and _,_ 2 of the two populations are **known** . Then the statistical model is given by 

**==> picture [230 x 16] intentionally omitted <==**

(U) The expected values are **unknown** . This case is described by the statistical model 

**==> picture [260 x 16] intentionally omitted <==**

In both cases the null hypothesis may either be H0 : _3_ 1[2][≤] _[3]_ 2[2][in][the][one-sided][case] or H0 : _3_ 1[2][=] _[3]_ 2[2][in the two-sided one. The regions of acceptance in each of the four] different cases are given by the following subsets of R _[m]_[+] _[n]_ , and always X1 = R _[m]_[+] _[n]_ \X0. _Case 1:_ H0 : _3_ 1[2][≤] _[3]_ 2[2][and] _[ ,]_[1][,] _[ ,]_[2][ are known.] 

**==> picture [204 x 29] intentionally omitted <==**

**337** 

8.5 Point Estimators 

_Case 2:_ H0 : _3_ 1[2][=] _[ 3]_ 2[2][and] _[ ,]_[1][,] _[ ,]_[2][ are known.] 

**==> picture [249 x 30] intentionally omitted <==**

_Case 3:_ H0 : _3_ 1[2][≤] _[3]_ 2[2][and] _[ ,]_[1][,] _[ ,]_[2][ are unknown.] 

**==> picture [161 x 29] intentionally omitted <==**

_Case 4:_ H0 : _3_ 1[2][=] _[ 3]_ 2[2][and] _[ ,]_[1][,] _[ ,]_[2][ are unknown.] 

**==> picture [219 x 29] intentionally omitted <==**

## **8.5 Point Estimators** 

Starting point is a parametric statistical model (X , F , P _(_ ) _(_ ∈C. Assume we execute a statistical experiment and observe a sample _x_ ∈X . The aim of this section is to show how this observation leads to a “good” estimation of the unknown parameter _(_ ∈ C. 

**Example 8.5.1.** Suppose the statistical model is (R _[n]_ , B(R _[n]_ ), N ( _,_ , _3_ 0[2][)][⊗] _[n]_[)] _[,]_[∈][R][for][some] known _3_ 0[2][>][ 0. Thus, the unknown parameter is the expected value] _[ ,]_[ ∈][R][. To estimate] it, we execute _n_ independent measurements and get _x_ = ( _x_ 1, _. . ._ , _xn_ ) ∈ R _[n]_ . Knowing this vector _x_ , what is a “good” estimation for _,_ ? An intuitive approach is to define the ˆ point estimator _,_ : R _[n]_ → R as 

**==> picture [174 x 30] intentionally omitted <==**

ˆ ¯ In other words, if the observed sample is _x_ , then we take its sample mean _,_ ( _x_ ) = _x_ as estimation for _,_ . An immediate question is whether _,_ ˆ is a “good” estimator for _,_ . Or do there exist maybe “better” (more precise) estimators for _,_ ? 

Before we investigate such and similar questions, the problem has to be generalized slightly. Sometimes it happens that we are not interested in the concrete value of the parameter _(_ ∈ C. We only want to know the value _#_ ( _(_ ) derived from _(_ . Thus, for some ˆ function _#_ : C → R we want to find a “good” estimator _#_ : X → R for _#_ ( _(_ ). In other words, if we observe a sample _x_ ∈X , then we take ˆ _#_ ( _x_ ) as estimation for the (unknown) value _#_ ( _(_ ). However, in most cases the function _#_ is not needed. That is, here we have _#_ ( _(_ ) = _(_ , and we look for a good estimator _(_[ˆ] : X → C for _(_ . 

Let us state an example where a nontrivial function _#_ plays a role. 

**338** 8 Mathematical Statistics 

**Example 8.5.2.** Let (R _[n]_ , B(R _[n]_ ), N ( _,_ , _3_[2] )[⊗] _[n]_ )( _,_ , _3_ 2)∈R×(0,∞) be the statistical model. Thus, the unknown parameter is the two-dimensional vector ( _,_ , _3_[2] ). But, in fact we are only interested in _,_ , not in the pair ( _,_ , _3_[2] ). That is, if 

**==> picture [146 x 11] intentionally omitted <==**

then we want to find an estimation for _#_ ( _,_ , _3_[2] ). 

Analogously , if we only want an estimation for _3_[2] , then we choose _#_ as 

**==> picture [148 x 11] intentionally omitted <==**

After these preliminary considerations, we state now the precise definition of an estimator. 

**Definition 8.5.3.** Let (X , F , P _(_ ) _(_ ∈C be a parametric statistical model and let _#_ : ˆ C → R be a function of the parameter. A mapping _#_ : X → R is said to be a **point estimator** (or simply **estimator** ) for _#_ ( _(_ ) if, given _t_ ∈ R, the set { _x_ ∈X : _#_ ˆ( _x_ ) ≤ _t_ } belongs to the _3_ -field F . In other words, ˆ _#_ is a random variable defined on X . 

The interpretation of this definition is as follows. If one observes the sample _x_ ∈X , then ˆ _#_ ( _x_ ) is an estimation for _#_ ( _(_ ). For example, if one measures a workpiece four times and gets 22.03, 21.87, 22.11, and 22, 15 inches as results, then using the estimator _,_ ˆ in Example 8.5.2, the estimation for the mean value equals 22.04 inches. 

## **8.5.1 Maximum Likelihood Estimation** 

Let (X , F , P _(_ ) _(_ ∈C be a parametric statistical model. There exist several methods to construct “good” point estimators for the unknown parameter _(_ . In this section we present the probably most important of these methods, the so-called **maximum likelihood principle** . 

To understand this principle, the following easy example may be helpful. 

**Example 8.5.4.** Suppose the parameter set consists of two elements, say C = {0, 1}. Moreover, also the sample space X has cardinality two, that is, X = { _a_ , _b_ }. Then the problem is as follows. Depending on the observation _a_ or _b_ , we have to choose either 0 or 1 as estimation for _(_ . 

For example, let us assume that P0({ _a_ }) = 1/4, hence P0({ _b_ }) = 3/4, and P1({ _a_ }) = P1({ _b_ }) = 1/2. Say, an experiment has outcome “a.” What would be a good estimation for _(_ in this case? Should we take “0” or “1”? The answer is, we should choose “1.” Why? Because the sample “a” fits better to P1 than to P0. By the same argument, we 

8.5 Point Estimators **339** 

should take “0” as an estimation if we observe “b.” Thus, the point estimator for _(_ is given by _(_[ˆ] ( _a_ ) = 1 and _(_[ˆ] ( _b_ ) = 0. 

Which property characterizes the estimator _(_[ˆ] in Example 8.5.4? To answer this question, fix _x_ ∈X and look at the function 

**==> picture [217 x 10] intentionally omitted <==**

If _x_ = _a_ , this function becomes maximal for _(_ = 1, while for _x_ = _b_ it attains its maximal value at _(_ = 0. Consequently, the estimator _(_[ˆ] could also be defined as follows. For each fixed _x_ ∈X , choose as estimation the _(_ ∈ C, for which the function (8.23) becomes maximal. But this is exactly the approach of the maximum likelihood principle. 

In order to describe this principle in the general setting, we have to introduce the notion of the likelihood function. Let us first assume that the sample space X consists of **at most countably many elements** . 

**Definition 8.5.5.** The function _p_ from C × X to R defined as 

**==> picture [138 x 11] intentionally omitted <==**

**==> picture [288 x 10] intentionally omitted <==**

We come now to the case where all probability measures P _(_ are **continuous** . Thus, we assume that the statistical model is (R _[n]_ , B(R _[n]_ ), P _(_ ) _(_ ∈C and, moreover, each P _(_ is continuous, that is, it has a density mapping R _[n]_ to R. This density is not only a function of _x_ ∈ R _[n]_ , it also depends on the probability measure P _(_ , hence on _(_ ∈ C. Therefore, we denote the densities by _p_ ( _(_ , _x_ ). In other words, for each _(_ ∈ C and each box _Q_ ⊆ R _[n]_ as in eq. (1.65) we have 

**==> picture [294 x 36] intentionally omitted <==**

**Definition 8.5.6.** The function _p_ : C × R _[n]_ → R satisfying eq. (8.24) for all boxes _Q_ ~~and all~~ ~~_(_ ∈ C is said to be the~~ ~~**likelihood function** of the statistical model~~ (R _[n]_ , B(R _[n]_ ), P _(_ ) _(_ ∈C. 

For a better understanding of Definitions 8.5.5 and 8.5.6, let us give some examples of likelihood functions. 

**340** 8 Mathematical Statistics 

1. First take (X , P(X ), _Bn_ , _(_ )0≤ _(_ ≤1 with X = {0, _. . ._ , _n_ } from Section 8.3. Then its likelihood function equals 

**==> picture [273 x 23] intentionally omitted <==**

2. Consider the statistical model (X , P(X ), _HN_ , _M_ , _n_ ) _M_ =0, _..._ , _N_ investigated in Example 8.1.4. Then its likelihood function is given by 

**==> picture [272 x 29] intentionally omitted <==**

3. The likelihood function of the model (N _[n]_ 0[,][ P][(][N] _[n]_ 0[), Pois][⊗] _+[n]_[)] _[+]_[>][0][investigated][in][Ex-] ample 8.5.21 is 

**==> picture [269 x 24] intentionally omitted <==**

4. The likelihood function of (R _[n]_ , B(R _[n]_ ), N ( _,_ , _3_[2] )[⊗] _[n]_ )( _,_ , _3_ 2)∈R×(0,∞) from Example 8.1.12 can be calculated by 

**==> picture [277 x 25] intentionally omitted <==**

Here, as before, let ⃗ _,_ = ( _,_ , _. . ._ , _,_ ). 

5. The likelihood function of (R _[n]_ , B(R _[n]_ ), _E+_[⊗] _[n]_[)] _[+]_[>][0][from Example 8.1.9 may be repres-] ented as 

**==> picture [261 x 30] intentionally omitted <==**

**Definition 8.5.7.** Let (X , F , P _(_ ) _(_ ∈C be a parametric statistical model with likelihood function _p_ : C × X → R. An estimator _(_[ˆ] : X → C is said to be a **maximum likelihood estimator (MLE)** for _(_ ∈ C provided that, for each _x_ ∈X , the following ~~is satisfed:~~ 

**==> picture [92 x 18] intentionally omitted <==**

**341** 

8.5 Point Estimators 

**Remark 8.5.8.** Another way to define the MLE is as follows[5] : 

**==> picture [135 x 20] intentionally omitted <==**

How does one find the MLE for concrete statistical models? One observation is that the logarithm is an increasing function. Thus, the likelihood function _p_ ( ⋅, _x_ ) becomes maximal at a certain parameter _(_ ∈ C if ln _p_ ( ⋅, _x_ ) does so. 

**Definition 8.5.9.** Let (X , F , P _(_ ) _(_ ∈C be a statistical model and let _p_ : C × X → R be its likelihood function. Suppose _p_ ( _(_ , _x_ ) > 0 for all ( _(_ , _x_ ). Then the function 

**==> picture [146 x 10] intentionally omitted <==**

is called **log-likelihood function** of the model. 

Thus, _(_[ˆ] is an MLE if and only if 

**==> picture [135 x 20] intentionally omitted <==**

or, equivalently, if 

**==> picture [96 x 18] intentionally omitted <==**

**Example 8.5.10.** If _p_ is the likelihood function in eq. (8.25), then the log-likelihood function equals 

**==> picture [312 x 10] intentionally omitted <==**

Here _c_ ∈ R denotes a certain constant independent of _(_ . 

**Example 8.5.11.** The log-likelihood function of _p_ in eq. (8.29) is well-defined for _+_ > 0 and _tj_ ≥ 0. For those _+_ s and _tj_ s it is given by 

**==> picture [159 x 10] intentionally omitted <==**

To proceed further we assume now that the parameter set C is a subset of R _[k]_ for some _k_ ≥ 1. That is, each parameter _(_ consists of _k_ unknown components, that is, it may be 

> **5** If _f_ is a real-valued function with domain _A_ , then _x_ = arg max _f_ ( _y_ ) if _x_ ∈ _A_ and _f_ ( _x_ ) ≥ _f_ ( _y_ ) for all _y_ ∈ _A y_ ∈ _A_ . In other words, _x_ is one of the points in the domain _A_ where _f_ attains its maximal value. 

**342** 8 Mathematical Statistics 

written as _(_ = ( _(_ 1, _. . ._ , _(k_ ) with _(j_ ∈ R. Furthermore, suppose that for each fixed _x_ ∈X the log-likelihood function _L_ ( ⋅, _x_ ) is continuously differentiable[6] on C. Then points _(_[∗] ∈ C where _L_ ( ⋅, _x_ ) becomes maximal must satisfy 

**==> picture [242 x 23] intentionally omitted <==**

In particular, this is true for the MLE _(_[ˆ] ( _x_ ). If for each _x_ ∈X the log-likelihood function _L_ ( ⋅, _x_ ) is continuously differentiable on C ⊆ R _[k]_ , then the MLE _(_[ˆ] satisfies 

**==> picture [141 x 22] intentionally omitted <==**

**Example 8.5.12.** Let us determine the MLE for the log-likelihood function in eq. (8.30). Here we have C = [0, 1] ⊆ R, hence the MLE _(_[ˆ] : {0, _. . ._ , _n_ } → [0, 1] has to satisfy 

**==> picture [139 x 25] intentionally omitted <==**

This easily gives _(_[ˆ] ( _k_ ) = _n[k]_[, that is, the MLE in this case is defined by] 

**==> picture [102 x 21] intentionally omitted <==**

Let us interpret this result. In an urn are white and black balls of unknown proportion. Let _(_ be the proportion of white balls. To estimate _(_ , draw _n_ balls out of the urn, with replacement. Assume _k_ of the chosen balls are white. Then _(_[ˆ] ( _k_ ) = _n[k]_[is the MLE for the] unknown proportion _(_ of white balls. 

**Example 8.5.13.** The logarithm of the likelihood function _p_ in eq. (8.28) equals 

**==> picture [252 x 30] intentionally omitted <==**

with some constant _c_ ∈ R, independent of _,_ and of _3_[2] . Thus, here C ⊆ R[2] , hence, if _(_[∗] = ( _,_[∗] , _3_[2][∗] ) denotes the pair satisfying eq. (8.31), then 

**==> picture [279 x 23] intentionally omitted <==**

**6** The partial derivatives exist and are continuous. 

8.5 Point Estimators **343** 

Now 

**==> picture [203 x 35] intentionally omitted <==**

which implies _,_[∗] = _n_[1] � _nj_ =1 _[x][j]_[=] _[x]_[¯][.] ¯ The derivative of _L_ with respect to _3_[2] , taken at _,_[∗] = _x_ , equals 

**==> picture [169 x 30] intentionally omitted <==**

It becomes zero at _3_[2][∗] satisfying 

**==> picture [104 x 30] intentionally omitted <==**

where _3x_[2][was defined in eq. (8.7). Combining these observations, we see that the only] ¯ pair _(_[∗] = ( _,_[∗] , _3_[2][∗] ) satisfying eq. (8.31) is given by ( _x_ , _3x_[2][).][Consequently,][as][MLE][for] _(_ = ( _,_ , _3_[2] ) we obtain 

**==> picture [152 x 14] intentionally omitted <==**

**Remark 8.5.14.** Similar calculations as in the previous examples show that the MLE for the likelihood functions in eqs. (8.27) and (8.29) coincide with 

**==> picture [223 x 28] intentionally omitted <==**

Finally, we present two likelihood functions where we have to determine their maximal values directly. Note that the above approach via the log-likelihood function does not apply if the parameter set C is either finite or countably infinite. In this case a derivative of _L_ ( ⋅, _x_ ) does not make sense, hence we cannot determine points where it vanishes. 

The first problem is the one we discussed in Remark 1.4.27. A retailer gets a delivery of _N_ machines. Among the _N_ machines are _M_ defective ones. Since _M_ is unknown, the retailer wants a “good” estimate for it. Therefore, he chooses by random _n_ machines and tests them. Suppose he observes _m_ defective machines among the tested. Does this lead to an estimation of the number _M_ of defective machines? The next proposition answers this question. 

**344** 8 Mathematical Statistics 

**Proposition 8.5.15.** _The statistical model is given by_ (X , P(X ), _HM_ , _N_ , _n_ ) _M_ =0, _..._ , _N. Then the MLE M for M is of the form_[ˆ] 

**==> picture [107 x 31] intentionally omitted <==**

_Here_ [ ⋅ ] _denotes the integer part of a real number, for example,_ [1.2] = 1 _or_ [ _0_ ] = 3 _._ 

**Proof:** The likelihood function _p_ was determined in eq. (8.26) as 

**==> picture [212 x 29] intentionally omitted <==**

First note that _p_ ( _M_ , _m_ ) /= 0 if and only if _M_ ∈ { _m_ , _. . ._ , _N_ – _n_ + _m_ } and, therefore, it suffices to investigate _p_ ( _M_ , _m_ ) for _M_ s in this region. Thus, if _M_ – 1 ≥ _m_ , then easy calculations lead to 

**==> picture [264 x 23] intentionally omitted <==**

By eq. (8.32) it follows that we have _p_ ( _M_ , _m_ ) ≥ _p_ ( _M_ – 1, _m_ ) if and only if 

**==> picture [184 x 10] intentionally omitted <==**

Elementary transformations show the last estimate is equivalent to 

**==> picture [72 x 9] intentionally omitted <==**

which happens if and only if _M_ ≤ _[m]_[(] _[N] n_[+][1)] . 

Consequently, _M_ ↦ _p_ ( _M_ , _m_ ) is nondecreasing on �0, _. . ._ , � _m_ ( _Nn_ +1) ��, and it is nonincreasing on �� _m_ ( _Nn_ +1) � , _. . ._ , _N_ ]�. Thus, if _m_ < _n_ , then the likelihood function _M_ ↦ _p_ ( _M_ , _m_ ) becomes maximal for _M_[∗] = � _m_ ( _Nn_ +1) �, and the MLE is given by 

**==> picture [165 x 24] intentionally omitted <==**

If _m_ = _n_ , then _M_ ↦ _p_ ( _M_ , _m_ ) is nonincreasing on {0, _. . ._ , _N_ }, hence in this case the likelihood function attains its maximal value at _M_ = _N_ , that is, _M_[ˆ] ( _n_ ) = _N_ . ∎ 

**Example 8.5.16.** A retailer gets a delivery of 100 TV sets for further selling. He chooses by random 15 sets and tests them. If there is exactly one defective TV set among the 15 tested, then the estimation for the number of defective sets in the delivery is 6. If he observes 2 defective sets, the estimation is 13, for 4 it is 26, and if there are even 

8.5 Point Estimators **345** 

6 defective TV sets among the 15 chosen, then the estimation is that 40 sets of the delivery are defective. 

Finally we come back to the question asked in Remark 1.4.29. In order to estimate the number _N_ of fish in a pond one catches _M_ of them, marks them and puts them back into the pond. After some time one catches fish again, this time _n_ of them. Among them _m_ are marked. Does this number _m_ lead to a “good” estimation of the number of fish in the pond? To describe this problem we choose as statistical model 

**==> picture [96 x 11] intentionally omitted <==**

where X = {0, _. . ._ , _n_ }. Here _HN_ , _M_ , _n_ denotes the hypergeometric probability measure introduced in Definition 1.4.25. Thus, in this case the likelihood function is given by 

**==> picture [213 x 29] intentionally omitted <==**

In the sequel we have to exclude _m_ = 0; in this case there does not exist a reasonable estimation for _N_ . 

**Proposition 8.5.17.** _If_ 1 ≤ _m_ ≤ _n , then the MLE N for N is_[ˆ] 

**==> picture [206 x 24] intentionally omitted <==**

**Proof:** The proof is quite similar to that of Proposition 8.5.15. Since 

**==> picture [164 x 23] intentionally omitted <==**

it easily follows that the inequality _p_ ( _N_ , _m_ ) ≥ _p_ ( _N_ – 1, _m_ ) is valid if and only if _N_ ≤ _[Mn] m_[.] Therefore, _N_ ↦ _p_ ( _N_ , _m_ ) is nondecreasing if _N_ ≤ � _Mnm_ � and nonincreasing for the remaining _N_ . This immediately shows that the MLE is given by eq. (8.33). ∎ 

**Example 8.5.18.** An unknown number of balls are in an urn. In order to estimate this number, we choose 50 balls from the urn and mark them. We put back the marked balls and mix the balls in the urn thoroughly. Then we choose another 30 balls from the urn. If there are 7 marked among the 30, then the estimation for the number of balls in the urn is 214. In the case of two marked balls, the estimation equals 750 while in the case of 16 marked balls we estimate that there are 93 balls in the urn. 

**346** 8 Mathematical Statistics 

## **8.5.2 Unbiased Estimators** 

Let us come back to the general setting. We are given a function _#_ : C → R and look for a “good” estimation for _#_ ( _(_ ). If _#_ ˆ( _x_ ) is the estimation, in most cases it will not be the correct value _#_ ( _(_ ). Sometimes the estimate is larger than _#_ ( _(_ ), sometimes one observes an _x_ ∈X for which _#_ ˆ( _x_ ) is smaller than the true value. For example, if the retailer in Example 8.5.16 gets every week a delivery of 100 TV sets, then sometimes his estimation for the number of defective sets will be bigger than the true value, sometimes smaller. Since he only pays for the nondefective sets, sometimes he pays too much, sometimes too less. Therefore, a crucial condition for a good estimator should be that, on average, it meets the correct value. That is, in the long run the loss and the gain of the retailer should balance. In other words, the estimator should not be biased by a systematic error. 

In view of Proposition 7.1.29, this condition for the estimator _#_ ˆ may be formulated as follows. If _(_ ∈ C is the “true” parameter, then the expected value of ˆ _#_ should be _#_ ( _(_ ). To make this more precise[7] we need the following notation. 

**Definition 8.5.19.** Let (X , F , P _(_ ) _(_ ∈C be a statistical model and let _X_ : X → R be a random variable. We write E _(X_ whenever the expected value of _X_ is taken with respect to P _(_ . Similarly, in this case define 

**==> picture [80 x 12] intentionally omitted <==**

as variance of _X_ . Of course, we have to assume that the expected value and/or the variance exist. 

**Remark 8.5.20.** If _X_ is discrete with values in { _t_ 1, _t_ 2, _. . ._ }, then 

**==> picture [92 x 29] intentionally omitted <==**

The case of continuous _X_ is slightly more difficult because here we have to describe the density function of _X_ with respect to P _(_ . 

To become acquainted with Definition 8.5.19, the two following examples may be helpful. The first one deals with the discrete case, the second with the continuous one. 

> **7** How the expected value is defined? Note that we do not have only one probability measure, but many different ones. 

**347** 

8.5 Point Estimators 

**Example 8.5.21.** Suppose the daily number of customers in a shopping center is Poisson distributed with unknown parameter _+_ > 0. To estimate this parameter, we record the number of customers on _n_ different days. Thus, the sample we obtain is a vector _k_[⃗] = ( _k_ 1, _. . ._ , _kn_ ) with _kj_ ∈ N0, where _kj_ is the number of customers on day _j_ . The describing statistical model is given by (N _[n]_ 0[,][ P][(][N] _[n]_ 0[), Pois][⊗] _+[n]_[)] _[+]_[>][0][ with distribution Pois] _[+]_[.] Let _X_ : N _[n]_ 0[→][R][ be defined by] 

**==> picture [226 x 30] intentionally omitted <==**

Which value does E _+X_ possess? 

_Answer:_ If we choose Pois[⊗] _+[n]_ as probability measure, then all _Xj_ s defined by _Xj_ ( _k_ 1, _. . ._ , _kn_ ) := _kj_ are Pois _+_ -distributed (and independent, but this is not needed here). Note that _Xj_ is nothing else as the number of customers at day _j_ . Hence, by Proposition 5.1.16, the expected value of _Xj_ is _+_ , and since _X_ = _n_ 1 � _nj_ =1 _[X][j]_[,][we][finally] obtain 

**==> picture [192 x 35] intentionally omitted <==**

**Example 8.5.22.** Take 

**==> picture [144 x 14] intentionally omitted <==**

as the statistical model. Thus, the parameter is of the form ( _,_ , _3_[2] ) for some _,_ ∈ R and ¯ _3_[2] > 0. Define _X_ : R _[n]_ → R by _X_ ( _x_ ) = _x_ . If the underlying measure is N ( _,_ , _3_[2] )[⊗] _[n]_ , then[8] _X_ is N ( _,_ , _3_[2] / _n_ )-distributed. Consequently, in view of Propositions 5.1.34 and 5.2.27 we obtain 

**==> picture [130 x 22] intentionally omitted <==**

Using the notation introduced in Definition 8.5.19, the above-mentioned requirement for “good” estimators may now be formulated more precisely. 

**Definition 8.5.23.** An estimator ˆ _#_ : X → R is said to be an **unbiased** estimator for _#_ : C → R provided that for each _(_ ∈ C 

**==> picture [120 x 11] intentionally omitted <==**

> **8** Compare the first part of the proof of Proposition 8.4.3. 

**348** 8 Mathematical Statistics 

**Remark 8.5.24.** In view of Proposition 7.1.29, an estimator ˆ _#_ is unbiased if it possesses the following property: observe _N_ independent samples _x_[1] , _. . ._ , _x[N]_ of a statistical experiment. Suppose that _(_ ∈ C is the “true” parameter (according to which the _x[j]_ s are distributed). Then 

**==> picture [132 x 36] intentionally omitted <==**

Thus, on average, the estimator ˆ _#_ meets approximately the correct value. 

**Example 8.5.25.** Let us investigate whether the estimator in Example 8.5.12 is unbiased.estimatorThe _(_[ˆ] acts asstatistical model is (X , P(X ), _Bn_ , _(_ )0≤ _(_ ≤1, where X = {0, _. . ._ , _n_ } and the 

**==> picture [102 x 21] intentionally omitted <==**

Setting _Z_ := _n (_[ˆ] , then _Z_ is the identity on X , hence _Bn_ , _(_ -distributed. Proposition 5.1.13 implies E _(Z_ = _n (_ , thus, 

**==> picture [232 x 14] intentionally omitted <==**

Equation (8.34) holds for all _(_ ∈ [0, 1], that is, _(_[ˆ] is an unbiased estimator for _(_ . 

**Example 8.5.26.** Next we come back to the problem presented in Example 8.5.21. The number of customers per day is Pois _+_ -distributed with an unknown parameter _+_ > 0. The data of _n_ days are combined in a vector _k_[ˆ] = ( _k_ 1, _. . ._ , _kn_ ) ∈ N _[n]_ 0[. Then the parameter] _+_ > 0 is estimated by _+_[ˆ] defined as 

**==> picture [125 x 30] intentionally omitted <==**

## Is this estimator for _+_ unbiased? 

_Answer:_ Yes, it is unbiased. Observe that _+_[ˆ] coincides with the random variable _X_ investigated in Example 8.5.21. There we proved E _+_ = _+_ , hence, if _+_ > 0, then we have 

**==> picture [35 x 13] intentionally omitted <==**

**Example 8.5.27.** We are given certain data _x_ 1, _. . ._ , _xn_ , which are known to be normally distributed and independent, and where the expected value _,_ and the variance _3_[2] of the underlying probability measure are unknown. Thus, the describing statistical model is 

**==> picture [216 x 14] intentionally omitted <==**

8.5 Point Estimators **349** 

The aim is to find unbiased estimators for _,_ and for _3_[2] . Let us begin with estimating _,_ . That is, if _#_ is defined by _#_ ( _,_ , _3_[2] ) = _,_ , then we want to construct an unbiased estimator _#_ ˆ for _#_ . Let us take the MLE ˆ _#_ defined as 

**==> picture [156 x 29] intentionally omitted <==**

Due to the calculations in Example 8.5.22 we obtain 

**==> picture [87 x 14] intentionally omitted <==**

This holds for all _,_ and _3_[2] , hence ˆ _#_ is an unbiased estimator for _,_ = _#_ ( _,_ , _3_[2] ). 

How to find a suitable estimator for _3_[2] ? This time the function _#_ has to be chosen as _#_ ( _,_ , _3_[2] ) := _3_[2] . With _s_[2] _x_[defined in eq. (8.7) set] 

**==> picture [161 x 30] intentionally omitted <==**

Is this an unbiased estimator for _3_[2] ? To answer this we use property (8.10) of Proposition 8.4.3. It asserts that the random variable _x_ ↦ ( _n_ – 1) _3[s]_[2] _[x]_[2][is] _[7] n_[2] –1[-distributed,] provided it is defined on (R _[n]_ , B(R _[n]_ ), N ( _,_ , _3_[2] )[⊗] _[n]_ ). Consequently, by Corollary 5.1.30 it follows that 

**==> picture [103 x 25] intentionally omitted <==**

Using the linearity of the expected value, we finally obtain 

**==> picture [91 x 14] intentionally omitted <==**

Therefore, ˆ _#_ ( _x_ ) = _s_[2] _x_[is an unbiased][9][ estimator for] _[ 3]_[2][.] 

**Remark 8.5.28.** Taking the estimator ˆ _#_ ( _x_ ) = _3x_[2][in the previous example, then, in view] of _3x_[2][=] _[n] n_[–][1] _[s] x_[2][, it follows that] 

**==> picture [74 x 20] intentionally omitted <==**

Thus, the estimator ˆ _#_ ( _x_ ) = _3x_[2][is biased. But note that] 

**==> picture [76 x 20] intentionally omitted <==**

> **9** This explains why _s_[2] _x_[is called] **[ unbiased]**[ sample variance.] 

**350** 8 Mathematical Statistics 

hence, if the sample size _n_ is big, then this estimator is “almost” unbiased. One says in this case the sequence of estimators (in dependence on _n_ ) is asymptotically unbiased. 

The next example is slightly more involved, but of great interest in application. 

**Example 8.5.29.** The lifetime of light bulbs is supposed to be exponentially distributed with some unknown parameter _+_ > 0. To estimate _+_ we switch on _n_ light bulbs and record the times _t_ 1, _. . ._ , _tn_ when they burn out. Thus, the observed sample is a vector _t_ = ( _t_ 1, _. . ._ , _tn_ ) in (0, ∞) _[n]_ . As estimator for _+_ we choose 

**==> picture [85 x 24] intentionally omitted <==**

Is this an unbiased estimator for _+_ ? 

_Answer:_ The statistical model describing this experiment is (R _[n]_ , B(R _[n]_ ), _E+_[⊗] _[n]_[)] _[+]_[>][0][. If] the random variables _Xj_ are defined by _Xj_ ( _t_ ) := _tj_ , then they are independent and _E+_ - distributed. Because of Proposition 4.6.13, their sum _X_ :=[�] _[n] j_ =1 _[X][j]_[ possesses an Erlang] distribution with parameters _n_ and _+_ . An application of eq. (5.22) in Proposition 5.1.36 for _f_ ( _x_ ) := _[n] x_[implies] 

**==> picture [166 x 33] intentionally omitted <==**

A change of variables _s_ := _+x_ transforms the last integral into 

**==> picture [277 x 34] intentionally omitted <==**

This tells us that, _+_[ˆ] is **not** unbiased estimator for _+_ . But, as mentioned in Remark 8.5.28 for _3x_[2][, the sequence of estimators is asymptotically unbiased as] _[ n]_[ →∞][.] 

**Remark 8.5.30.** If we replace the estimator in Example 8.5.29 by 

**==> picture [186 x 26] intentionally omitted <==**

then the previous calculations imply 

**==> picture [106 x 21] intentionally omitted <==**

Hence, from this small change we get an unbiased estimator _+_[ˆ] for _+_ . 

Observe that the calculations in Example 8.5.29 were only valid for _n_ ≥ 2. If _n_ = 1, then the expected value of _+_[ˆ] does not exist. 

**351** 

8.5 Point Estimators 

## **8.5.3 Risk Function** 

Let (X , F , P _(_ ) _(_ ∈C be a parametric statistical model. Furthermore, _#_ : C → R is a funcˆ tion of the parameter and _#_ : X → C is an estimator for _#_ . Suppose _(_ ∈ C is the true parameter and we observe some _x_ ∈X . Then, in general, we will have _#_ ( _(_ ) /= _#_ ˆ( _x_ ), and the quadratic error | _#_ ( _(_ ) – _#_ ˆ( _x_ )|[2] occurs. Other ways to measure the error are possible and useful, but we restrict ourselves to the quadratic distance. In this way we get the so-called **loss function** _L_ : C × X → R of ˆ _#_ defined by 

**==> picture [94 x 11] intentionally omitted <==**

In other words, if _(_ is the correct parameter and our sample is _x_ ∈X , then, using _#_ ˆ as the estimator, the (quadratic) error or loss will be _L_ ( _(_ , _x_ ). On average, the (quadratic) loss is evaluated by E _(_ | _#_ ( _(_ ) – ˆ _#_ |[2] . 

**Definition 8.5.31.** The function _R_ describing this average loss of ˆ _#_ is said to be the **risk function** of the estimator ˆ _#_ . It is defined by 

**==> picture [130 x 12] intentionally omitted <==**

Before giving some examples of risk functions, let us rewrite _R_ as follows. 

**Proposition 8.5.32.** _If (_ ∈ C _, then it follows that_ 

**==> picture [231 x 12] intentionally omitted <==**

**Proof:** The assertion is a consequence of 

**==> picture [226 x 29] intentionally omitted <==**

Because of 

**==> picture [117 x 10] intentionally omitted <==**

this implies eq. (8.35). ∎ 

ˆ **Definition 8.5.33.** The function _(_ ↦ | _#_ ( _(_ ) – E _(#_ |[2] , which appears in eq. (8.35), is said to be the **bias** or the **systematic error** of the estimator ˆ _#_ . 

**352** 8 Mathematical Statistics 

**Corollary 8.5.34.** _A point estimator #_ ˆ _is unbiased if and only if for all (_ ∈ C _its bias is zero. Moreover, if this is so, then its risk function is given by_ 

**==> picture [92 x 10] intentionally omitted <==**

**Remark 8.5.35.** Another way to formulate eq. (8.35) is as follows. The risk function of an estimator consists of two parts. One part is the systematic error, which does not occur for unbiased estimators. And the second part is given by V _(#_ ˆ. Thus, the smaller the bias and/or V _(#_ ˆ become, the smaller is the risk to get a wrong estimation for _#_ ( _(_ ), and the better is the estimator. 

**Example 8.5.36.** Let us determine the risk functions for the two estimators presented in Example 8.5.27. The estimator ˆ _#_ for _,_ was given by ˆ _#_ ( _x_ ) = _x_ ¯. Since this is an unbiased estimator, by Corollary 8.5.34, its risk function is computed as 

**==> picture [90 x 14] intentionally omitted <==**

The random variable _x_ ↦ _x_ ¯ is N ( _,_ , _3_[2] / _n_ )-distributed, hence 

**==> picture [73 x 23] intentionally omitted <==**

There are two interesting facts about this risk function. First, it does not depend on the parameter _,_ that we want to estimate. And secondly, if _n_ →∞, then the risk tends to zero. In other words, the bigger the sample size, the less becomes the risk for a wrong estimation. 

Next we evaluate the risk function of the estimator ˆ _#_ ( _x_ ) = _s_[2] _x_[. As we saw in Example] 8.5.29, this ˆ _#_ is also an unbiased estimator for _3_[2] , hence 

**==> picture [90 x 13] intentionally omitted <==**

By eq. (8.10) we know that _[n] 3_[–][2][1] _[s]_[2] _x_[is] _[ 7] n_[2] –1[-distributed, hence Corollary 5.2.26 implies] 

**==> picture [114 x 24] intentionally omitted <==**

From this one easily derives 

**==> picture [206 x 24] intentionally omitted <==**

Here, the risk function depends heavily on the parameter _3_[2] that we want to estimate. Furthermore, if _n_ →∞, then also in this case the risk tends to zero. 

8.5 Point Estimators **353** 

**Example 8.5.37.** Finally, regard the statistical model (X , P(X ), _Bn_ , _(_ )0≤ _(_ ≤1, where X = {0, _. . ._ , _n_ }. In order to estimate _(_ ∈ [0, 1], we take, as in Example 8.5.25, the estimator _(_[ˆ] ( _k_ ) = _n[k]_[. There it was shown that the estimator is unbiased, hence, by Corollary] 8.5.34, it follows that 

**==> picture [109 x 13] intentionally omitted <==**

If _X_ is the identity on X , by Proposition 5.2.18, its variance equals V _(X_ = _n (_ (1 – _(_ ). Since _(_[ˆ] = _[X] n_[this implies] 

**==> picture [146 x 21] intentionally omitted <==**

Consequently, the risk function becomes maximal for _(_ = 1/2, while for _(_ = 0 or _(_ = 1 it vanishes. 

We saw in Corollary 8.5.34 that _R_ ( _(_ , ˆ _#_ ) = V _(#_ ˆ for unbiased ˆ _#_ . Thus, for such estimators inequality (7.2) implies 

**==> picture [142 x 22] intentionally omitted <==**

that is, the smaller _V(#_ ˆ is, the greater is the chance to estimate a value near the correct one. This observation leads to the following definition. 

**Definition 8.5.38.** Let _#_ ˆ1 and _#_ ˆ2 be two unbiased estimators for _#_ ( _(_ ). Then _#_ ˆ1 is said to be **uniformly better** than ˆ _#_ 2 provided that 

**==> picture [109 x 11] intentionally omitted <==**

An unbiased estimator ˆ _#_ ∗ is called the **uniformly best estimator** if it is uniformly better than all other unbiased estimators for _#_ ( _(_ ). 

**Example 8.5.39.** We observe values that, for some _b_ > 0, are uniformly distributed on [0, _b_ ]. But the number _b_ > 0 is unknown. In order to estimate it, one executes _n_ independent trials and obtains as sample _x_ = ( _x_ 1, _. . ._ , _xn_ ). As point estimators for _b_ > 0 one may either choose 

**==> picture [180 x 28] intentionally omitted <==**

**354** 8 Mathematical Statistics 

According to Problem 8.4, the estimators _b_[ˆ] 1 and _b_[ˆ] 2 are both unbiased. Furthermore, not too difficult calculations show that 

**==> picture [150 x 24] intentionally omitted <==**

Therefore, V _bb_[ˆ] 1 ≤ V _bb_[ˆ] 2 for all _b_ > 0. This tells us that _b_[ˆ] 1 is uniformly better than _b_[ˆ] 2. 

**Remark 8.5.40.** A very natural question is whether there exists a lower bound for the precision of an estimator. In other words, are there estimators for which the risk function becomes arbitrarily small? The answer depends heavily on the inherent information in the statistical model. To explain this let us come back once more to Example 8.5.4. 

Suppose we had P0({ _a_ }) = 1 and P1({ _b_ }) = 1. Then the occurrence of “a” would tell us with 100% security that _(_ = 0 is the correct parameter. The risk for the corresponding estimator is then zero. On the contrary, if P0({ _a_ }) = P0({ _b_ }) = 1/2, then the occurrence of “a” tells us nothing about the correct parameter. 

To make the previous observation more precise, we have to introduce some quantity that measures the information contained in a statistical model. 

**Definition 8.5.41.** Let (X , F , P _(_ ) _(_ ∈C be a statistical model with log-likelihood function _L_ introduced in Definition 8.5.9. For simplicity, assume C ⊆ R. Then the function _I_ : C → R defined by 

**==> picture [70 x 26] intentionally omitted <==**

is called the **Fisher information** of the model. Of course, we have to suppose that the derivatives and the expected value exist. 

**Example 8.5.42.** Let us investigate the Fisher information for the model treated in Example 8.5.13. There we had 

**==> picture [257 x 29] intentionally omitted <==**

Fix _3_[2] and take the derivative with respect to _,_ . This leads to 

**==> picture [60 x 23] intentionally omitted <==**

**355** 

8.6 Confidence Regions and Intervals 

hence 

**==> picture [87 x 26] intentionally omitted <==**

¯ Recall that _x_ is N ( _,_ , _3_[2] / _n_ )-distributed, hence the expected value of |¯ _x_ – _,_ |[2] is nothing else than the variance of _x_ ¯, that is, it is _3_[2] / _n_ . Consequently, 

**==> picture [139 x 26] intentionally omitted <==**

The following result answers the above question: how precise can an estimator become at the most? 

**Proposition 8.5.43 (Rao–Cramér–Frechet).** _Let_ (X , F , P _(_ ) _(_ ∈C _be a parametric model for which the Fisher information I_ : C → R _exists. If (_[ˆ] _is an unbiased estimator for (, then_ 

**==> picture [217 x 22] intentionally omitted <==**

**Remark 8.5.44.** Estimators _(_[ˆ] that attain the lower bound in estimate (8.36) are said to be **efficient** . That is, for those estimators holds V _((_[ˆ] = 1/ _I_ ( _(_ ) for all _(_ ∈ C. In other words, efficient estimators possess the best possible accuracy. 

In view of Examples 8.5.36 and 8.5.42, for normally distributed populations the ˆ ¯ estimator _,_ ( _x_ ) = _x_ is an efficient estimator for _,_ . Other efficient estimators are those investigated in Examples 8.5.26 and 8.5.12. On the other hand, the estimator for _3_[2] in Example 8.5.27 is not efficient. But it can be shown that _s_[2] _x_[is a uniformly best estimator] for _3_[2] , that is, there do not exist efficient estimators in this case. 

## **8.6 Confidence Regions and Intervals** 

Point estimations provide us with a single value _(_ ∈ C. Further work or necessary decisions are then based on this estimated parameter. The disadvantages of this approach are that we have no knowledge about the precision of the obtained value. Is the estimated parameter far away from the true one or maybe very near? To explain the problem, let us come back to the situation described in Example 8.5.16. If the retailer observes 4 defective TV sets among 15 tested, then he estimates that there are 26 defective sets in the delivery of 100. But he does not know how precise his estimation of 26 is. Maybe there are much more defective sets in the delivery, or maybe less than 26. The only information he has is that the estimates are correct on average. But this does not say anything about the accuracy of a single estimate. 

**356** 8 Mathematical Statistics 

This disadvantage of point estimators is avoided when estimating a certain set of parameters, not only a single point. Then the true parameter is contained with great probability in this randomly chosen region. In most cases, these regions will be intervals of real or natural numbers. 

**Definition 8.6.1.** Suppose we are given a parametric statistical model (X , F , P _(_ ) _(_ ∈C. A mapping _C_ : X →P(C) is called an **interval estimator** ,[10] ~~provided for fxed~~ ~~_(_ ∈ C~~ { _x_ ∈X : _(_ ∈ _C_ ( _x_ )} ∈F . (8.37) 

**Remark 8.6.2.** Condition (8.37) is quite technical and will play no role later on. But it is necessary because otherwise the next definition does not make sense. 

**Definition 8.6.3.** Let _!_ be a real number in (0, 1). Suppose an interval estimator _C_ : X →P(C) satisfies for each _(_ ∈ C the condition 

**==> picture [221 x 11] intentionally omitted <==**

Then _C_ is said to be a 100(1 – _!_ )% **interval estimator** .[11] The sets _C_ ( _x_ ) ⊆ C with _x_ ∈X are called **100** ( **1** – _!_ )% **confidence regions** or **confidence intervals** .[12] 

How does an interval estimator apply? Suppose _(_ ∈ C is the “true” parameter. In a statistical experiment, one obtains some sample _x_ ∈X distributed according to P _(_ . In dependence of the observed sample _x_ , we choose a set _C_ ( _x_ ) of parameters. Then with probability greater than or equal to 1– _!_ , the observed _x_ ∈X leads to a region _C_ ( _x_ ) that contains the true parameter _(_ . 

**Remark 8.6.4.** It is important to say that the region _C_ ( _x_ ) **is random, not the unknown parameter** _(_ ∈ C. Metaphorically speaking, a fish (the true parameter _(_ ) is in a pond at some fixed but unknown spot. We execute a certain statistical experiment to get some information about the place where the fish is situated. In dependence of the result of the experiment, we throw a net into the pond. Doing so, we know that with probability greater than or equal to 1 – _!_ , the result of the experiment leads to a net that catches the fish. In other words, the position of the fish is not random, it is the observed sample, hence also the thrown net. 

> **10** Better notation would be “region estimator” because _C_ ( _x_ ) ⊆ C may be an arbitrary subset, not necessarily an interval, but “interval estimator” is commonly accepted, therefore, we use it here also. **11** Also 1 – _!_ estimator. 

> **12** Also 1 – _!_ confidence regions or intervals. 

**357** 

8.6 Confidence Regions and Intervals 

**Remark 8.6.5.** It is quite self-evident that one should try to choose the confidence regions as small as possible, without violating condition (8.38). If we are not interested in “small” confidence regions, then we could always chose _C_ ( _x_ ) = C. This is not forbidden, but completely useless. 

_Construction of confidence regions:_ For a better understanding of the subsequent construction, let us shortly recall the main assertions about hypothesis tests from a slightly different point of view. 

Let (X , F , P _;_ ) _;_ ∈C be a statistical model. We choose a fixed, but arbitrary, _(_ ∈ C. With this chosen _(_ , we formulate the null hypothesis as H0 : _;_ = _(_ . The alternative hypothesis is then H1 : _;_ /= _(_ . Let **T** = (X0, X1) be an _!_ -significance test for H0 against H1. Because the hypothesis, hence also the test, depends on the chosen _(_ ∈ C, we denote the null hypothesis by H0( _(_ ) and write **T** ( _(_ ) = (X0( _(_ ), X1( _(_ )) for the test. That is, H0( _(_ ) : _;_ = _(_ and **T** ( _(_ ) is an _!_ -significance test for H0( _(_ ). With this notation set 

**==> picture [228 x 10] intentionally omitted <==**

**Example 8.6.6.** Choose the hypothesis and the test as in Proposition 8.4.12. The statistical model is then given by (R _[n]_ , B(R _[n]_ ), N ( _-_ , _3_ 0[2][)][⊗] _[n]_[)] _[-]_[∈][R][,][where][this][time][we][denote] the unknown expected value by _-_ . For some fixed, but arbitrary, _,_ ∈ R let 

**==> picture [142 x 10] intentionally omitted <==**

The _!_ -significance test **T** ( _,_ ) constructed in Proposition 8.4.12 possesses the region of acceptance 

**==> picture [162 x 24] intentionally omitted <==**

Thus,estimatein ~~[√]~~ this _n_ ���case, _x_ ¯ _3_ –0 _,_ ��� ≤the _z_ 1– _!_ set/2. That is, given _C_ ( _x_ ) in eq. (8.39) _x_ ∈ Rconsists _n_ , then _C_ of( _x_ those) is the interval _,_ ∈ R that satisfy the 

**==> picture [153 x 21] intentionally omitted <==**

Let us come back to the general situation. The statistical model is (X , F , P _;_ ) _;_ ∈C. Given _(_ ∈ C let **T** ( _(_ ) be an _!_ -significance test for H0( _(_ ) against H1( _(_ ) where H0( _(_ ) is the hypothesis H0( _(_ ) : _;_ = _(_ . Given _x_ ∈X define _C_ ( _x_ ) ⊆ C by eq. (8.39). Then the following is valid. 

**Proposition 8.6.7.** _Let_ _**T**_ ( _(_ ) _be as above an !-significance test for_ H0( _(_ ) _against_ H1( _(_ ) _. Define C_ ( _x_ ) _by eq._ (8.39) _where_ X0( _(_ ) _denotes the region of acceptance of_ _**T**_ ( _(_ ) _. Then the mapping x_ ↦ _C_ ( _x_ ) _from_ X _into_ P(C) _is a_ 100(1 – _!_ )% _interval estimator. Hence,_ { _C_ ( _x_ ) : _x_ ∈X } _is a collection of_ 100(1 – _!_ )% _confidence regions._ 

**358** 8 Mathematical Statistics 

**Proof:** By assumption, **T** ( _(_ ) is an _!_ -significance test for H0( _(_ ). The definition of those tests tells us that 

**==> picture [176 x 10] intentionally omitted <==**

Given _(_ ∈ C and _x_ ∈X , by the construction of _C_ ( _x_ ), one has _(_ ∈ _C_ ( _x_ ) if and only if _x_ ∈X0( _(_ ). Combining these two observations, given _(_ ∈ C, then it follows that 

**==> picture [258 x 10] intentionally omitted <==**

This completes the proof. 

∎ 

**Example 8.6.8.** Proposition 8.6.7 implies that the intervals _C_ ( _x_ ) in Example 8.6.6 are 1 – _!_ confidence intervals. That is, if we execute an experiment or if we analyze some data, then with probability greater than or equal to 1 – _!_ we will observe values _x_ = ( _x_ 1, _. . ._ , _xn_ ) such that the “true” parameter _,_ satisfies 

**==> picture [136 x 22] intentionally omitted <==**

For example, if we choose _!_ = 0.05 and observe the nine values 

**==> picture [197 x 9] intentionally omitted <==**

¯ then _x_ = 9.9222. The variance _3_ 0 is not known, therefore we use its estimation by _s_[2] _x_[,] that is, we take _3_ 0 as _sx_ = 0.330824. Because of _z_ 1– _!_ /2 = _z_ 0.975 = 1.95996, with security of 95% we finally get 

**==> picture [86 x 10] intentionally omitted <==**

In the next example we describe the confidence intervals generated by the _t_ -test treated in Proposition 8.4.12. 

**Example 8.6.9.** The statistical model is 

**==> picture [146 x 13] intentionally omitted <==**

By Proposition 8.4.12 an _!_ -significance test **T** ( _,_ ) is given by the region of acceptance 

**==> picture [172 x 24] intentionally omitted <==**

**359** 

8.6 Confidence Regions and Intervals 

From this one easily derives 

**==> picture [177 x 49] intentionally omitted <==**

Let us explain the result by the concrete sample investigated in Example 8.4.15. There ¯ we had _x_ = 22.072, _sx_ = 0.07554248, and _n_ = 10. For _!_ = 0.05, the quantile of _t_ 9 equals _t_ 9;0.975 = 2, 26. From this we derive [22.016 , 22.126] as 95% confidence interval. 

Verbally this says with a security of 95% we observed those _x_ 1, _. . ._ , _x_ 10 for which _,_ ∈ _C_ ( _x_ ) = [22.016, 22.126]. 

The next example shows how Proposition 8.6.7 applies in the case of discrete probability measures. 

**Example 8.6.10.** The statistical model is (X , P(X ), _Bn_ , _(_ )0≤ _(_ ≤1 where the sample space is X = {0, _. . ._ , _n_ }. Our aim is to construct confidence regions _C_ ( _k_ ) ⊆ [0, 1], _k_ = 0, _. . ._ , _n_ , such that 

**==> picture [116 x 11] intentionally omitted <==**

In order to get these confidence regions, we use Proposition 8.6.7. As shown in Proposition 8.3.1, the region of acceptance X0( _(_ ) of an _!_ -significance test **T** ( _(_ ), where H0 : _;_ = _(_ , is given by 

**==> picture [106 x 10] intentionally omitted <==**

Here, the numbers _n_ 0( _(_ ) and _n_ 1( _(_ ) were defined by 

**==> picture [194 x 35] intentionally omitted <==**

and 

**==> picture [200 x 35] intentionally omitted <==**

Applying Proposition 8.6.7, the sets 

_C_ ( _k_ ) := { _(_ ∈ [0, 1] : _k_ ∈X0( _(_ )} = { _(_ ∈ [0, 1] : _n_ 0( _(_ ) ≤ _k_ ≤ _n_ 1( _(_ )} , _k_ = 0, _. . ._ , _n_ , 

**360** 8 Mathematical Statistics 

are 1 – _!_ confidence regions. By the definition of _n_ 0( _(_ ) and of _n_ 1( _(_ ), given _k_ ≤ _n_ , then a number _(_ ∈ [0, 1] satisfies _n_ 0( _(_ ) ≤ _k_ ≤ _n_ 1( _(_ ) if and only if at the same time 

**==> picture [196 x 66] intentionally omitted <==**

In other words, observing _k_ ≤ _n_ , then the corresponding 1 – _!_ confidence region is given by 

**==> picture [312 x 12] intentionally omitted <==**

These sets are called the 100(1 – _!_ )% **Clopper–Pearson** intervals or also **exact confidence intervals** for the binomial distribution. 

Let us consider the following concrete example. In an urn are white and black balls with an unknown proportion _(_ of white balls. In order to get some information about _(_ , we choose randomly 500 balls with replacement. Say, 220 of the chosen balls are white. What is the 90% confidence interval for _(_ based on this observation? 

_Answer:_ We have _n_ = 500 and the observed _k_ equals 220. Consequently, the confidence interval _C_ (220) consists of those _(_ ∈ [0, 1] for which at the same time 

**==> picture [172 x 10] intentionally omitted <==**

where 

**==> picture [286 x 31] intentionally omitted <==**

Numerical calculations tell us that 

_f_ (0.4777) = 0.0500352 ≈ 0.05 as well as _g_ (0.4028) = 0.0498975 ≈ 0.05 . 

Therefore, a 90% confidence interval _C_ (220) is given by 

**==> picture [105 x 10] intentionally omitted <==**

For _n_ = 1000 and 440 observed white balls similar calculations lead to the smaller, hence more significant, interval 

**==> picture [106 x 10] intentionally omitted <==**

**361** 

8.6 Confidence Regions and Intervals 

**Remark 8.6.11.** The previous example already indicates that the determination of the Clopper–Pearson intervals becomes quite complicated for large _n_ . Therefore, one looks for “approximative” intervals. Background for the construction is the central limit theorem in the form presented in Proposition 7.2.15. For _Sn_ s distributed according to _Bn_ , _(_ it implies 

**==> picture [156 x 30] intentionally omitted <==**

or, equivalently, 

**==> picture [195 x 29] intentionally omitted <==**

Here _z_ 1– _!_ /2 are the quantiles introduced in Definition 8.4.5. Thus, an “approximative” region of acceptance, testing the hypothesis “the unknown parameter is _(_ ,” is given by 

**==> picture [264 x 29] intentionally omitted <==**

An application of Proposition 8.6.7 leads to certain confidence regions, but these are not very useful. Due to the term � _(_ (1 – _(_ ) on the right-hand side of eq. (8.41), it is not possible, for a given _k_ ≤ _n_ , to describe explicitly those _(_ s for which _k_ ∈X0( _(_ ). To overcome this difficulty, we change X0( _(_ ) another time by replacing _(_ on the righthand side by its MLE _(_[ˆ] ( _k_ ) = _n[k]_[. That is, we replace eq. (8.41) by] 

**==> picture [186 x 35] intentionally omitted <==**

Doing so, an application of Proposition 8.6.7 leads to the “approximative” confidence intervals _C_[˜] ( _k_ ), _k_ = 0, _. . ._ , _n_ , defined as 

**==> picture [284 x 36] intentionally omitted <==**

**Example 8.6.12.** We investigate once more Example 8.6.10. Among 500 chosen balls we observed 220 white ones. This observation led to the “exact” 90% confidence interval _C_ (220) = (0.4028, 0.4777). 

Let us compare this result with the interval we get by using the approximative approach. Since the quantile _z_ 1– _!_ /2 for _!_ = 0.1 equals _z_ 0.95 = 1.64485, the left and the 

**362** 8 Mathematical Statistics 

right endpoints of the interval (8.42) with _k_ = 220 are evaluated by 

|220<br>500 – 1.64485⋅<br>~~�~~<br>220<br>500 + 1.64485⋅<br>~~�~~|220⋅280<br>5003<br>= 0.4035<br>and<br><br>220⋅280<br>5003<br>= 0.4765 .|
|---|---|



Thus, the “approximative” 90% confidence interval is _C_[˜] (220) = (0.4035, 0.4765), which does not defer very much from _C_ (220) = (0.4028, 0.4777). 

In the case of 1000 trials and 440 white balls, the endpoints of a confidence interval are evaluated by 

**==> picture [187 x 51] intentionally omitted <==**

That is, _C_[˜] (440) = (0.4142, 0.4659) compared with _C_ (440) = (0.4139, 0.4664). 

**Example 8.6.13.** A few days before an election 1000 randomly chosen people are questioned for whom they will vote next week, either candidate _A_ or candidate _B_ . 540 of the interviewed people answered that they will vote for candidate _A_ , the remaining 460 favor candidate _B_ . Find a 90% sure confidence interval for the expected result of candidate _A_ in the election. 

_Solution_ : We have _n_ = 1000, _k_ = 540, and _!_ = 0.1 The quantile of level 0.95 of the standard normal distribution equals _z_ 0.95 = 1.64485 (compare Example 8.6.12). This leads to [0.514, 0.566] as “approximative” 90% confidence interval for the expected result of candidate _A_ . 

If one questions another 1000 randomly chosen people, another confidence interval will occur. But, on average, in 9 of 10 cases a questioning of 1000 people will lead to an interval containing the correct value. 

## **8.7 Problems** 

**Problem 8.1.** For some _b_ > 0 let P _b_ be the uniform distribution on [0, _b_ ]. The precise value of _b_ > 0 is unknown. We claim that _b_ ≤ _b_ 0 for a certain _b_ 0 > 0. Thus, the hypotheses are 

**==> picture [130 x 10] intentionally omitted <==**

**363** 

8.7 Problems 

To test H0, we chose randomly _n_ numbers _x_ 1, _. . ._ , _xn_ distributed according to P _b_ . Suppose the region of acceptance X0 of a hypothesis test **T** _c_ is given by 

**==> picture [126 x 16] intentionally omitted <==**

for some _c_ > 0. 

1. Determine those _c_ > 0 for which **T** _c_ is an _!_ -significance test of level _!_ < 1. 

2. Suppose **T** _c_ is an _!_ -significance test. For which of those _c_ > 0 does the probability for a type II error become minimal? 

3. Determine the power function of the _!_ -test **T** _c_ that minimizes the probability of the occurrence of a type II error. 

**Problem 8.2.** For _(_ > 0 let P _(_ be the probability measure with density _p(_ defined by 

**==> picture [108 x 30] intentionally omitted <==**

1. Check whether the _p(_ s are probability density functions. 

2. In order to get information about _(_ we execute _n_ independent trials according to P _(_ . Which statistical model describes this experiment? 

3. Find the maximum likelihood estimator for _(_ . 

**Problem 8.3.** The lifetime of light bulbs is exponentially distributed with unknown parameter _+_ > 0. In order to determine _+_ we switch on _n_ light bulbs and record the number of light bulbs that burn out until a certain time _T_ > 0. Determine a statistical model that describes this experiment. Find the MLE for _+_ . 

**Problem 8.4.** Consider the statistical model in Example 8.5.39, that is, (R _[n]_ , B(R _[n]_ ), P[⊗] _b[n]_[)] _[b]_[>][0][with][uniform][distribution][P] _[b]_[on][[0,] _[ b]_[].][There][are][two][natural] estimators for _b_ > 0, namely _b_[ˆ] 1 and _b_[ˆ] 2 defined by 

**==> picture [283 x 28] intentionally omitted <==**

Prove that _b_[ˆ] 1 and _b_[ˆ] 2 possess the following properties. 

1. The estimators _b_[ˆ] 1 and _b_[ˆ] 2 are unbiased. 

2. One has 

**==> picture [149 x 24] intentionally omitted <==**

**Problem 8.5.** In a questioning of 2000 randomly chosen people 1420 answered that they regularly use the Internet. Find an “approximative” 90% confidence interval for 

**364** 8 Mathematical Statistics 

the proportion of people using the Internet regularly. Determine the inequalities that describe the exact intervals in eq. (8.40). 

**Problem 8.6.** How do the confidence intervals in eq. (8.40) look like for _k_ = 0 or _k_ = _n_ ? 

**Problem 8.7.** Suppose the statistical model is (X , P(X ), _HN_ , _M_ , _n_ ) _M_ ≤ _N_ with X = {0, _. . ._ , _n_ } and with the hypergeometric distributions _HN_ , _M_ , _n_ introduced in Definition 1.4.25. 

1. For some _M_ 0 ≤ _M_ the hypotheses are H0 : _M_ = _M_ 0 against H1 : _M_ /= _M_ 0. Find (optimal) numbers 0 ≤ _m_ 0 ≤ _m_ 1 ≤ _n_ such that X0 = { _m_ 0, _. . ._ , _m_ 1} is the region of acceptance of an _!_ -significance test **T** for H0 against H1. 

   - _Hint:_ Modify the methods developed in Proposition 8.2.19 and compare the construction of two-sided tests for a binomial distributed population. 

2. Use Proposition 8.6.7 to derive from X0 confidence intervals _C_ ( _m_ ), 0 ≤ _m_ ≤ _n_ , of level _!_ for the unknown parameter _M_ . 

   - _Hint:_ Follow the methods in Example 8.6.10 for the binomial distribution. 

**Problem 8.8.** Use Proposition 8.6.7 to derive from Propositions 8.4.17 and 8.4.18 confidence intervals for the unknown variance of a normal distributed population. 

## **A Appendix** 

## **A.1 Notations** 

Throughout the book we use the following standard notations: 

1. The **natural numbers** starting at 1 are always denoted by N. In the case 0 is included we write N0. 

2. As usual the **integers** Z are given by Z = { _. . ._ , –2, –1, 0, 1, 2, _. . ._ } . 

3. By R we denote the field of **real numbers** endowed with the usual algebraic operations and its natural order. The subset Q ⊂ R is the union of all **rational numbers** , that is, of numbers _m_ / _n_ where _m_ , _n_ ∈ Z and _n_ /= 0. 

4. Given _n_ ≥ 1 let R _[n]_ be the _n_ **-dimensional Euclidean vector space** , that is, 

**==> picture [125 x 11] intentionally omitted <==**

Addition and scalar multiplication in R _[n]_ are carried out coordinate-wise, 

**==> picture [215 x 10] intentionally omitted <==**

and if _!_ ∈ R, then 

**==> picture [82 x 10] intentionally omitted <==**

## **A.2 Elements of Set Theory** 

Given a set _M_ its **powerset** P( _M_ ) consists of all subsets of _M_ . In the case that _M_ is finite we have #(P( _M_ )) = 2[#(] _[M]_[)] , where #( _A_ ) denotes the **cardinality** (number of elements) of a finite set _A_ . 

If _A_ and _B_ are subsets of _M_ , written as _A_ , _B_ ⊆ _M_ or also as _A_ , _B_ ∈P( _M_ ), their **union** and their **intersection** are, as usual, defined by 

_A_ ∪ _B_ = { _x_ ∈ _M_ : _x_ ∈ _A_ or _x_ ∈ _B_ } and _A_ ∩ _B_ = { _x_ ∈ _M_ : _x_ ∈ _A_ and _x_ ∈ _B_ } . 

Of course, it always holds that 

**==> picture [181 x 8] intentionally omitted <==**

In the same way, given subsets _A_ 1, _A_ 2, _. . ._ of _M_ their union[�][∞] _j_ =1 _[A][j]_[and their intersec-] tion[�][∞] _j_ =1 _[A][j]_[ is the set of those] _[ x]_[ ∈] _[M]_[ that belong to at least one of the] _[ A][j]_[ or that belong] to all _Aj_ , respectively. 

**366** A Appendix 

Quite often we use the **distributive law** for intersection and union. This asserts 

**==> picture [110 x 35] intentionally omitted <==**

Two sets _A_ and _B_ are said to be **disjoint**[1] provided that _A_ ∩ _B_ = ø. A sequence of sets _A_ 1, _A_ 2, _. . ._ is called disjoint[2] whenever _Ai_ ∩ _Aj_ = ø if _i_ /= _j_ . 

An element _x_ ∈ _M_ belongs to the **set difference** _A_ \ _B_ provided that _x_ ∈ _A_ but _x_ ∉ _B_ . Using the notion of the **complementary set** _B[c]_ := { _x_ ∈ _M_ : _x_ ∉ _B_ }, the set difference may also be written as 

**==> picture [58 x 11] intentionally omitted <==**

Another useful identity is 

**==> picture [71 x 10] intentionally omitted <==**

Conversely, the complementary set may be represented as the set difference _B[c]_ = _M_ \ _B_ . We still mention the obvious ( _B[c]_ ) _[c]_ = _B_ . 

Finally we introduce the **symmetric difference** _A_ B _B_ of two sets _A_ and _B_ as 

**==> picture [248 x 10] intentionally omitted <==**

Note that an element _x_ ∈ _M_ belongs to _A_ B _B_ if and only if _x_ belongs exactly to one of the sets _A_ or _B_ . 

**De Morgan’s rules** are very important and assert the following: 

**==> picture [190 x 36] intentionally omitted <==**

Given sets _A_ 1, _. . ._ , _An_ their **Cartesian product** _A_ 1 × ⋅⋅⋅× _An_ is defined by 

**==> picture [158 x 11] intentionally omitted <==**

Note that #( _A_ 1 × ⋯× _An_ ) = #( _A_ 1) ⋯ #( _An_ ). 

Let _S_ be another set, for example, _S_ = R, and let _f_ : _M_ → _S_ be some mapping from _M_ to _S_ . Given a subset _B_ ⊆ _S_ , we denote the **preimage** of _B_ with respect to _f_ by 

**==> picture [229 x 12] intentionally omitted <==**

> **1** Sometimes called “mutually exclusive.” 

> **2** More precisely, one should say “pairwise disjoint.” 

**367** 

A Appendix 

In other words, an element _x_ ∈ _M_ belongs to _f_[–1] ( _B_ ) if and only if its image with respect to _f_ is an element of _B_ . 

We summarize some crucial properties of the preimage in a proposition. 

**Proposition A.2.1.** _Let f_ : _M_ → _S be a mapping from M into another set S._ 

(1) _f_[–1] (ø) = ø _and f_[–1] ( _S_ ) = _M._ 

(2) _For any subsets Bj_ ⊆ _S the following equalities are valid:_ 

**==> picture [276 x 35] intentionally omitted <==**

**Proof:** We only prove the left-hand equality in eq. (A.2). The right-hand one is proved by the same methods. Furthermore, assertion (1) follows immediately. 

Take _x_ ∈ _f_[–1][��] _j_ ≥1 _[B][j]_ �. This happens if and only if 

**==> picture [197 x 23] intentionally omitted <==**

is satisfied. But this is equivalent to the existence of a certain _j_ 0 ≥ 1 with _f_ ( _x_ ) ∈ _Bj_ 0 . By definition of the preimage the last statement may be reformulated as follows: there exists a _j_ 0 ≥ 1 such that _x_ ∈ _f_[–1] ( _Bj_ 0 ). But this implies 

**==> picture [203 x 23] intentionally omitted <==**

Consequently, an element _x_ ∈ _M_ satisfies condition (A.3) if and only if property (A.4) holds. This proves the left-hand identity in formulas (A.2). ∎ 

## **A.3 Combinatorics** 

## **A.3.1 Binomial Coefficients** 

A one-to-one mapping _0_ from {1, _. . ._ , _n_ } to {1, _. . ._ , _n_ } is called a **permutation** (of order _n_ ). Any permutation reorders the numbers from 1 to _n_ as _0_ (1), _0_ (2), _. . ._ , _0_ ( _n_ ) and, vice versa, each reordering of these numbers generates a permutation. One way to write a permutations is 

**==> picture [122 x 30] intentionally omitted <==**

1 2 3 For example, if _n_ = 3, then _0_ = is equivalent to the order 2, 3, 1 or to 2 3 1 � � _0_ (1) = 2, _0_ (2) = 3 and _0_ (3) = 1. 

**368** A Appendix 

Let _Sn_ be the set of all permutations of order _n_ . Then one may ask for #( _Sn_ ) or, equivalently, for the number of possible orderings of the numbers {1, _. . ._ , _n_ }. To treat this problem we need the following definition. 

**Definition A.3.1.** For _n_ ∈ N we define _n_ **-factorial** by setting 

**==> picture [92 x 9] intentionally omitted <==**

Furthermore, let 0! = 1. 

Now we may answer the question about the cardinality of _Sn_ . 

**Proposition A.3.2.** _We have_ 

**==> picture [194 x 9] intentionally omitted <==**

_or, equivalently, there are n_ ! _different ways to order n distinguishable objects._ 

**Proof:** The proof is done by induction over _n_ . If _n_ = 1 then #( _S_ 1) = 1 = 1! and eq. (A.5) is valid. 

Now suppose that eq. (A.5) is true for _n_ . In order to prove eq. (A.5) for _n_ + 1 we split _Sn_ +1 as follows: 

**==> picture [54 x 29] intentionally omitted <==**

where 

**==> picture [192 x 10] intentionally omitted <==**

Each _0_ ∈ _Ak_ generates a one-to-one mapping _0_ ˜ from {1, _. . ._ , _n_ } onto the set {1, _. . ._ , _k_ – 1, _k_ + 1, _. . ._ , _n_ } by letting _0_ ˜ ( _j_ ) = _0_ ( _j_ ), 1 ≤ _j_ ≤ _n_ . Vice versa, each such _0_ ˜ defines a permutation _0_ ∈ _Ak_ by setting _0_ ( _j_ ) = _0_ ˜ ( _j_ ), _j_ ≤ _n_ , and _0_ ( _n_ + 1) = _k_ . Consequently, since eq. (A.5) holds for _n_ we get #( _Ak_ ) = _n_ !. Furthermore, the _Ak_ s are disjoint, and 

**==> picture [168 x 29] intentionally omitted <==**

hence eq. (A.5) also holds for _n_ + 1. This completes the proof. ∎ 

Next we treat a tightly related problem. Say we have _n_ different objects and we want to distribute them into two disjoint groups, one having _k_ elements, the other _n_ – _k_ . Hereby it is of no interest in which order the elements are distributed, only the composition of the two sets matters. 

A Appendix **369** 

**Example A.3.3.** There are 52 cards in a deck that are distributed to two players, so that each of them gets 26 cards. For this game it is only important which cards each player has, not in which order the cards were received. Here _n_ = 52 and _k_ = _n_ – _k_ = 26. 

The main question is: how many ways can _n_ elements be distributed, say the numbers from 1 to _n_ , into one group of _k_ elements and into another of _n_ – _k_ elements? In the above example, that is how many ways can 52 cards be distributed into two groups of 26. 

To answer this question we use the following auxiliary model. Let us take any permutation _0_ ∈ _Sn_ . We place the numbers _0_ (1), _. . ._ , _0_ ( _k_ ) into group 1 and the remaining _0_ ( _k_ + 1), _. . ._ , _0_ ( _n_ ) into group 2. In this way we obtain all possible distributions but many of them appear several times. Say two permutations _0_ 1 and _0_ 2 are equivalent if (as sets) 

**==> picture [150 x 9] intentionally omitted <==**

Of course, this also implies 

**==> picture [180 x 10] intentionally omitted <==**

and two permutations generate the same partition if and only if they are equivalent. Equivalent permutations are achieved by taking one fixed permutation _0_ , then permuting { _0_ (1), _. . ._ , _0_ ( _k_ )} and also { _0_ ( _k_ + 1), _. . ._ , _0_ ( _n_ )}. Consequently, there are exactly _k_ !( _n_ – _k_ )! permutations that are equivalent to a given one. Summing up, we get that there are _k_ !( _nn_ –! _k_ )![different classes of equivalent permutations. Setting] 

**==> picture [69 x 24] intentionally omitted <==**

we see the following. 

_n_ There are � _k_ � different ways to distribute _n_ objects into one group of _k_ and into another one of _n_ – _k_ elements. 

The numbers � _nk_ � are called **binomial coefficients** , read “ _n_ chosen _k_ .” We let � _nk_ � = 0 in case of _k_ > _n_ or _k_ < 0. 

**Example A.3.4.** A digital word of length _n_ consists of _n_ zeroes or ones. Since at every position we may have either 0 or 1, there are 2 _[n]_ different words of length _n_ . How many of these words possess exactly _k_ ones or, equivalently, _n_ – _k_ zeroes? To answer this put all positions where there is a “1” into a first group and those where there is a “0” into a second one. In this way the numbers from 1 to _n_ are divided into two different groups 

**370** A Appendix 

of size _k_ and _n_ – _k_ , respectively. But we already know how many such partitions exist, namely � _nk_ �. As a consequence we get 

_n_ There are � _k_ � words of length _n_ possessing exactly _k_ ones and _n_ – _k_ zeroes. 

The next proposition summarizes some crucial properties of binomial coefficients. 

**Proposition A.3.5.** _Let n be a natural number, k_ = 0, _. . ._ , _n and let r_ ≥ 0 _be an integer. Then the following equations hold:_ 

**==> picture [268 x 92] intentionally omitted <==**

**Proof:** Equations (A.6) and (A.7) follow immediately by the definition of the binomial _n_ –1 coefficients. Note that eq. (A.7) also holds if _k_ = _n_ because we agreed that � _n_ � = 0. An iteration of eq. (A.7) leads to 

**==> picture [92 x 31] intentionally omitted <==**

Replacing in the last equation _n_ by _n_ + _r_ as well as _k_ by _n_ we obtain the left-hand identity (A.8). The right-hand equation follows by inverting the summation, that is, one replaces _j_ by _n_ – _j_ . ∎ 

**Remark A.3.6.** Equation (A.7) allows a graphical interpretation by **Pascal’s triangle** . _n n_ –1 _n_ –1 The coefficient � _k_ � in the _n_ th row follows by summing the two values � _k_ –1� and � _k_ � _n_ above � _k_ � in the ( _n_ – 1)th row. 

**==> picture [250 x 88] intentionally omitted <==**

Next we state and prove the important binomial theorem. 

**371** 

A Appendix 

**Proposition A.3.7 (Binomial theorem).** _For real numbers a and b and any n_ ∈ N0 _,_ 

**==> picture [228 x 28] intentionally omitted <==**

**Proof:** The binomial theorem is proved by induction over _n_ . If _n_ = 0, then eq. (A.9) holds trivially. 

Suppose now that eq. (A.9) has been proven for _n_ – 1. Our aim is to verify that it is also true for _n_ . Using that the expansion holds for _n_ – 1 we get 

**==> picture [228 x 170] intentionally omitted <==**

where we used eq. (A.7) in the last step . 

∎ 

The following property of binomial coefficients plays an important role when introducing the hypergeometric distribution (compare Proposition 1.4.24). It is also used during the investigation of sums of independent binomial distributed random variables (compare Proposition 4.6.1). 

**Proposition A.3.8 (Vandermonde’s identity).** _If k, m, and n in_ N0 _, then_ 

**==> picture [230 x 32] intentionally omitted <==**

**Proof:** An application of the binomial theorem leads to 

**==> picture [248 x 28] intentionally omitted <==**

**372** A Appendix 

On the other hand, another use of Proposition A.3.7 implies[3] 

**==> picture [290 x 98] intentionally omitted <==**

The coefficients in an expansion of a polynomial are unique. Hence, in view of eqs. (A.11) and (A.12), we get for all _k_ ≤ _m_ + _n_ the identity 

**==> picture [114 x 31] intentionally omitted <==**

Hereby note that both sides of eq. (A.10) become zero whenever _k_ > _n_ + _m_ . This completes the proof. ∎ 

Our next objective is to generalize the binomial coefficients. In view of 

**==> picture [123 x 24] intentionally omitted <==**

for _k_ ≥ 1 and _n_ ∈ N the **generalized binomial coefficient** is introduced as 

**==> picture [251 x 24] intentionally omitted <==**

The next lemma shows the tight relation between generalized and “ordinary” binomial coefficients. 

**Lemma A.3.9.** _For k_ ≥ 1 _and n_ ∈ N _,_ 

**==> picture [106 x 24] intentionally omitted <==**

> **3** When passing from line 2 to line 3 the order of summation is changed. One no longer sums over the rectangle [0, _m_ ] × [0, _n_ ]. Instead one sums along the diagonals, where _i_ + _j_ = _k_ . 

A Appendix **373** 

**Proof:** By definition of the generalized binomial coefficient we obtain 

**==> picture [271 x 51] intentionally omitted <==**

This completes the proof. 

∎ 

–1 – _n_ For example, Lemma A.3.9 implies � _k_ � = (–1) _[k]_ and � 1 � = – _n_ . 

## **A.3.2 Drawing Balls out of an Urn** 

Assume that there are _n_ balls labeled from 1 to _n_ in an urn. We draw _k_ balls out of the urn, thus observing a sequence of length _k_ with entries from {1, _. . ._ , _n_ }. How many different results (sequences) may be observed? To answer this question we have to decide the arrangement of drawing. Do we or do we not replace the chosen ball? Is it important in which order the balls were chosen or is it only of importance which balls were chosen at all? Thus, we see that there are four different ways to answer this question (replacement or nonreplacement, recording the order or nonrecording). 

**Example A.3.10.** Let us regard the drawing of two balls out of four, that is, _n_ = 4 and _k_ = 2. Depending on the different arrangements the following results may be observed. Note, for example, that in the two latter cases (3, 2) does not appear because it is identical to (2, 3). 

Replacement and order is important 

Nonreplacement and order is important 

|(1,|1)|(1,|2)|(1,|3)|(1,|4)|
|---|---|---|---|---|---|---|---|
|(2,|1)|(2,|2)|(2,|3)|(2,|4)|
|(3,|1)|(3,|2)|(3,|3)|(3,|4)|
|(4,|1)|(4,|2)|(4,|3)|(4,|4)|



⋅ (1, 2) (1, 3) (1, 4) ⋅ (2, 1) (2, 3) (2, 4) ⋅ (3, 1) (3, 2) (3, 4) ⋅ (4, 1) (4, 2) (4, 3) 

16 different results 

12 different results 

Replacement and order is not important 

Nonreplacement and order is not important 

|(1,|1)|(1,|2)|(1,|3)|(1,|4)|
|---|---|---|---|---|---|---|---|
|⋅||(2,|2)|(2,|3)|(2,|4)|
|⋅||⋅||(3,|3)|(3,|4)|
|⋅||⋅||⋅||(4,|4)|



|⋅|(1,|2)|(1,|3)|(1,|4)|
|---|---|---|---|---|---|---|
|⋅|⋅||(2,|3)|(2,|4)|
|⋅|⋅||⋅||(3,|4)|
|⋅|⋅||⋅||⋅||



10 different results 

6 different results 

**374** A Appendix 

Let us come back now to the general situation of _n_ different balls from which we choose _k_ at random. 

## _Case 1_ : **Drawing with replacement and taking the order into account.** 

We have _n_ different possibilities for the choice of the first ball and since the chosen ball is placed back there are also _n_ possibilities for the second one and so on. Thus, there are _n_ possibilities for each of the _k_ balls, leading to the following result. 

The number of different results in this case is _n[k]_ 

**Example A.3.11.** Letters in Braille, a scripture for blind people, are generated by dots or nondots at six different positions. How many letters may be generated in that way? 

_Answer:_ It holds that _n_ = 2 (dot or no dot) at _k_ = 6 different positions. Hence, the number of possible representable letters is 2[6] = 64. In fact, there are only 63 possibilities because we have to rule out the case of no dots at all 6 positions. 

## _Case 2_ : **Drawing without replacement and taking the order into account.** 

This case only makes sense if _k_ ≤ _n_ . There are _n_ possibilities to choose the first ball. After that there are still _n_ – 1 balls in the urn. Hence there are only _n_ – 1 possibilities for the second choice, _n_ – 2 for the third, and so on. Summing up we get the following. 

The number of possible results in this case equals 

**==> picture [129 x 22] intentionally omitted <==**

**Example A.3.12.** In a lottery 6 numbers are chosen out of 49. Of course, the chosen numbers are not replaced. If we record the numbers as they appear (not putting them in order) how many different sequences of six numbers exist? 

_Answer:_ Here we have _n_ = 49 and _k_ = 6. Hence the wanted number equals 

**==> picture [139 x 21] intentionally omitted <==**

## _Case 3_ : **Drawing with replacement not taking the order into account.** 

This case is more complicated and requires a different point of view. We count how often each of the _n_ balls was chosen during the _k_ trials. Let _k_ 1 ≥ 0 be the frequency of the first ball, _k_ 2 ≥ 0 that of the second one, and so on. In this way we obtain _n_ non-negative integers _k_ 1, _. . ._ , _kn_ satisfying 

**==> picture [70 x 10] intentionally omitted <==**

A Appendix **375** 

Indeed, since we choose _k_ balls, the frequencies have to sum to _k_ . Consequently, the number of possible results when drawing _k_ of _n_ balls with replacement and not taking the order into account coincides with 

**==> picture [257 x 12] intentionally omitted <==**

In order to determine the cardinality (A.14) we use the following auxiliary model: 

Let _B_ 1, _. . ._ , _Bn_ be _n_ boxes. Given _n_ nonnegative integers _k_ 1, _. . ._ , _kn_ , summing to _k_ , we place exactly _k_ 1 dots into _B_ 1, _k_ 2 dots into _B_ 2, and so on. At the end we distributed _k_ nondistinguishable dots into _n_ different boxes. Thus, we see that the value of (A.14) coincides with the number of different possibilities to distribute _k_ nondistinguishable dots into _n_ boxes. Now assume that the boxes are glued together; on the very left we put box _B_ 1, on its right we put box _B_ 2 and continue in this way up to box _Bn_ on the very right. In this way we obtain _n_ + 1 dividing walls, two outer and _n_ – 1 inner ones. Now we get all possible distributions of _k_ dots into _n_ boxes by shuffling the _k_ dots and the _n_ – 1 inner dividing walls. For example, if we get the order _w_ , _w_ , _d_ , _d_ , _w . . ._ , then this means that there are no dots in _B_ 1 and _B_ 2, but there are two dots in _B_ 3. 

Summing up, we have _N_ = _n_ + _k_ – 1 objects, _k_ of them are dots and _n_ – 1 are walls. As we know there are � _Nk_ � different ways to order these _N_ objects. Hence we arrived at the following result. 

The number of possibilities to distribute _k_ anonymous dots into _n_ boxes equals 

**==> picture [110 x 24] intentionally omitted <==**

It coincides with #{( _k_ 1, _. . ._ , _kn_ ) , _kj_ ∈ N0 , _k_ 1 + ⋅⋅⋅ + _kn_ = _k_ } as well as with the number of different results when choosing _k_ balls out of _n_ **with replacement and not taking order into account** . 

**Example A.3.13.** Dominoes are marked on each half either with no dots, one dot or up to six dots. Hereby the dominoes are symmetric, that is, a tile with three dots on the left-hand side and two ones on the right-hand one is identical with one having two dots on the left-hand side and three dots on the right-hand one. How many different dominoes exist? 

_Answer:_ It holds _n_ = 7 and _k_ = 2, hence the number of different dominoes equals 

**==> picture [98 x 24] intentionally omitted <==**

_Case 4_ : **Drawing without replacement not taking the order into account.** 

**376** A Appendix 

Here we also have to assume _k_ ≤ _n_ . We already investigated this case when we introduced the binomial coefficients. The _k_ chosen numbers are put in group 1, the _n_ remaining _n_ – _k_ balls in group 2. As we know there are � _k_ � ways to split the _n_ numbers into such two groups. Hence we obtained the following. 

The number of different results in this case is � _nk_ � 

**Example A.3.14.** If the order of the six numbers is not taken into account in Example A.3.12, that is, we ignore which number was chosen first, which second, and so on the number of possible results equals 

**==> picture [130 x 24] intentionally omitted <==**

Let us summarize the four different cases in a table. Here **O** and **NO** stand for recording or nonrecording of the order while **R** and **NR** represent replacement or nonreplacement. 

**==> picture [74 x 63] intentionally omitted <==**

## **A.3.3 Multinomial Coefficients** 

_n_ The binomial coefficient � _k_ � describes the number of possibilities to distribute _n_ objects into two groups of _k_ and _n_ – _k_ elements. What happens if we have not only two groups but _m_ ≥ 2 ? Say the first group has _k_ 1 elements, the second has _k_ 2 elements, and so on, up to the _m_ th group that has _km_ elements. Of course, if we distribute _n_ elements the _kj_ have to satisfy 

**==> picture [72 x 10] intentionally omitted <==**

Using exactly the same arguments as in the case where _m_ = 2 we get the following. 

There exists exactly _k_ 1!⋅⋅⋅ _n_ ! _km_ ![different ways to distribute] _[ n]_[ elements into] _[ m]_[ groups of] sizes _k_ 1, _k_ 2, _. . ._ , _km_ where _k_ 1 + ⋅⋅⋅ + _km_ = _n_ . 

**==> picture [273 x 24] intentionally omitted <==**

and call � _k_ 1, _...n_ , _km_ � a **multinomial coefficient** , read “ _n_ chosen _k_ 1 up to _km_ .” 

**377** 

A Appendix 

**Remark A.3.15.** If _m_ = 2, then _k_ 1 + _k_ 2 = _n_ , and 

**==> picture [160 x 24] intentionally omitted <==**

**Example A.3.16.** A deck of cards for playing skat consists of 32 cards. Three players each gets 10 cards; the remaining two cards (called “skat”) are placed on the table. How many different distributions of the cards exist? 

_Answer:_ Let us first define what it means for two distribution of cards to be identical. Say, this happens if each of the three players has exactly the same cards as in the previous game. Therefore, the remaining two cards on the table are also identical. Hence we distribute 32 cards into 4 groups possessing 10, 10, 10, and 2 elements. Consequently, the number of different distributions equals[4] 

**==> picture [192 x 24] intentionally omitted <==**

**Remark A.3.17.** One may also look at multinomial coefficients from a different point of view. Suppose we are given _n_ balls of _m_ different colors. Say there are _k_ 1 balls of color 1, _k_ 2 balls of color 2, up to _km_ balls of color _m_ where, of course, _k_ 1 + ⋯ + _km_ = _n_ . Then there exist 

**==> picture [54 x 24] intentionally omitted <==**

different ways to order these _n_ balls. This is followed by the same arguments as we used in Example A.3.4 for _m_ = 2. 

For instance, given 3 blue, 4 red and 2 white balls, then there are 

**==> picture [104 x 24] intentionally omitted <==**

different ways to order them. 

Finally, let us still mention that in the literature one sometimes finds another (equivalent) way for the introduction of the multinomial coefficients. Given nonnegative integers _k_ 1, _. . ._ , _km_ with _k_ 1 + ⋯ + _km_ = _n_ , it follows that 

**==> picture [320 x 23] intentionally omitted <==**

A direct proof of this fact is easy and left as an exercise. 

**4** The huge size of this number explains why playing skat never becomes boring. 

**378** A Appendix 

There is a combinatorial interpretation of the expression on the right-hand side of eq. (A.16). To reorder _n_ balls of _m_ different colors, one chooses first the _k_ 1 positions _n_ for balls of color 1. There are � _k_ 1� ways to do this. Thus, there remain _n_ – _k_ 1 possible positions for balls of color 2, and there are � _n_ – _k_ 2 _k_ 1� possible choices for this, and so on. Note that at the end there remain _km_ positions for _km_ balls; hence, the last term on the right-hand side of eq. (A.16) equals 1. 

Let us come now to the announced generalization of Proposition A.3.7. 

**Proposition A.3.18 (Multinomial theorem).** _Let n_ ≥ 0 _. Then for any m_ ≥ 1 _and real numbers x_ 1, _. . ._ , _xm,_ 

**==> picture [281 x 34] intentionally omitted <==**

**Proof:** Equality (A.17) is proved by induction. In contrast to the proof of the binomial theorem, now induction is done over _m_ , the number of summands. 

If _m_ = 1 the assertion is valid by trivial reasons. 

Suppose now eq. (A.17) holds for _m_ , all _n_ ≥ 1 and all real numbers _x_ 1, _. . ._ , _xm_ . We have to show the validity of eq. (A.17) for _m_ + 1 and all _n_ ≥ 1. Given real numbers _x_ 1, _. . ._ , _xm_ +1 and _n_ ≥ 1 set _y_ := _x_ 1 + ⋅⋅⋅ + _xm_ . Using A.3.7, by the validity of eq. (A.17) for _m_ and all _n_ – _j_ , 0 ≤ _j_ ≤ _n_ , we obtain 

**==> picture [220 x 77] intentionally omitted <==**

Replacing _j_ by _km_ +1 and combining both sums leads to 

**==> picture [231 x 34] intentionally omitted <==**

hence eq. (A.17) is also valid for _m_ + 1. This completes the proof. 

∎ 

**Remark A.3.19.** The number of summands in eq. (A.17) equals[5][ �] _[n]_[+] _[m] n_[–1] �. 

> **5** Compare case 3 in Section A.3.2. 

A Appendix **379** 

## **A.4 Vectors and Matrices** 

The aim of this section is to summarize results and notations about vectors and matrices used throughout this book. For more detailed reading we refer to any book about Linear Algebra, for example, [Axl15]. 

Given two vectors _x_ and _y_ in R _[n]_ , their[6] **scalar product** is defined as 

**==> picture [211 x 30] intentionally omitted <==**

If _x_ ∈ R _[n]_ , then 

**==> picture [112 x 38] intentionally omitted <==**

denotes the **Euclidean distance** of _x_ to 0. Thus, | _x_ | may also be regarded as the **length** of the vector _x_ . In particular, we have | _x_ | > 0 for all nonzero _x_ ∈ R _[n]_ . 

_n_ Any matrix _A_ = � _!ij_ � _i_ , _j_ =1[of][real][numbers] _[!][ij]_[generates][a] **[linear]**[7] **[mapping]**[(also] denoted by _A_ ) via 

**==> picture [286 x 35] intentionally omitted <==**

_n_ Conversely, any linear mapping _A_ : R _[n]_ → R _[n]_ defines a matrix � _!ij_ � _i_ , _j_ =1[by representing] _Aej_ ∈ R _[n]_ as 

**==> picture [137 x 12] intentionally omitted <==**

Here _ej_ = (0, _. . ._ , 0, ����1 , 0 _. . ._ , 0) denotes the _j_ th unit vector in R _[n]_ . With this generated _j_ 

_n_ matrix � _!ij_ � _i_ , _j_ =1[the linear mapping] _[ A]_[ acts as stated in eq. (A.18). Consequently, we may] always identify linear mappings in R _[n]_ with _n_ × _n_ -matrices � _!ij_ � _ni_ , _j_ =1[.] A matrix _A_ is said to be **regular**[8] if the generated linear mapping is one-to-one, that is, if _Ax_ = 0 implies _x_ = 0. This is equivalent to the fact that the determinant det( _A_ ) is nonzero. 

> **6** Sometimes also called “dot-product”. 

> **7** A mapping _A_ : R _[n]_ → R _[n]_ is said to be linear if _A_ ( _!x_ + _"y_ ) = _!Ax_ + _"Ay_ for all _!_ , _"_ ∈ R and _x_ , _y_ ∈ R _[n]_ . 

> **8** Sometimes also called **nonsingular** or **invertible** . 

**380** A Appendix 

_n_ Let _A_ = � _!ij_ � _i_ , _j_ =1[be][an] _[n]_[×] _[n]_[matrix.][Then][its] **[transposed]**[matrix][is][defined][as] _A[T]_ := � _!ji_ � _ni_ , _j_ =1[. With this notation it follows for] _[ x]_[,] _[ y]_[ ∈][R] _[n]_[ that] 

**==> picture [75 x 18] intentionally omitted <==**

A matrix _A_ with _A_ = _A[T]_ is said to be **symmetric** . In other words, _A_ satisfies 

**==> picture [120 x 10] intentionally omitted <==**

_n_ An _n_ × _n_ matrix _R_ = � _rij_ � _i_ , _j_ =1[is] **[ positive definite]**[ (or shorter,] **[ positive]**[) provided it is] symmetric and that 

**==> picture [186 x 30] intentionally omitted <==**

We will write _R_ > 0 in this case. In particular, each positive matrix _R_ is regular and its determinant satisfies det( _R_ ) > 0. 

Let _A_ = � _!ij_ � _ni_ , _j_ =1[be an arbitrary regular] _[ n]_[ ×] _[ n]_[ matrix. Set] 

**==> picture [195 x 11] intentionally omitted <==**

that is, the entries _rij_ of _R_ are computed by 

**==> picture [116 x 29] intentionally omitted <==**

**Proposition A.4.1.** _Suppose the matrix R is defined by eq._ (A.19) _for some regular A. Then it follows that R_ > 0 _._ 

**Proof:** Because of 

**==> picture [152 x 20] intentionally omitted <==**

the matrix _R_ is symmetric. Furthermore, for _x_ ∈ R _[n]_ with _x_ /= 0 we obtain 

**==> picture [184 x 18] intentionally omitted <==**

Hereby we used that for a regular _A_ the transposed matrix _A[T]_ is regular too. Consequently, if _x_ /= 0, then _A[T] x_ /= 0, thus | _A[T] x_ | > 0. This completes the proof. ∎ 

∎ 

**381** 

A Appendix 

The **identity matrix** _In_ is defined as _n_ × _n_ matrix with entries _$ij_ , 1 ≤ _i_ , _j_ ≤ _n_ , where 

**==> picture [211 x 29] intentionally omitted <==**

Of course, _Inx_ = _x_ for _x_ ∈ R _[n]_ . 

Given a regular _n_ × _n_ matrix _A_ , there is unique matrix _B_ such that _A B_ = _In_ . _B_ is called the **inverse matrix** of _A_ and denoted by _A_[–1] . Recall that also _A_[–1] _A_ = _In_ and, moreover, ( _A[T]_ )[–1] = ( _A_[–1] ) _[T]_ . 

An _n_ × _n_ matrix _U_ is said to be **unitary** or **orthogonal** provided that 

**==> picture [66 x 11] intentionally omitted <==**

with identity matrix _In_ . Another way to express this is either that _U[T]_ = _U_[–1] or, equivalently, that _U_ satisfies 

**==> picture [119 x 10] intentionally omitted <==**

In particular, for each _x_ ∈ R _[n]_ it follows 

**==> picture [125 x 11] intentionally omitted <==**

that is, _U_ preserves the length of vectors in R _[n]_ . 

It is easy to see that an _n_ × _n_ matrix _U_ is unitary if and only if its column vectors _u_ 1, _. . ._ , _un_ form an orthonormal basis in R _[n]_ . That is, � _ui_ , _uj_ � = _$ij_ with _$ij_ s as in (A.20). This characterization of unitary matrices remains valid when we take the column vectors instead of those generated by the rows. 

We saw in Proposition A.4.1 that each matrix _R_ of the form (A.19) is positive. Next we prove that conversely, each _R_ > 0 may be represented in this way. 

**Proposition A.4.2.** _Let R be an arbitrary positive n_ × _n matrix. Then there exists a regular matrix A such that R_ = _A A[T] ._ 

**Proof:** Since _R_ is symmetric, we may apply the principal axis transformation for symmetric matrices. It asserts that there exists a diagonal matrix[9] _D_ and a unitary matrix _U_ such that 

**==> picture [46 x 10] intentionally omitted <==**

Let _$_ 1, _. . ._ , _$n_ be the entries of _D_ at its diagonal. From _R_ > 0 we derive _$j_ > 0, 1 ≤ _j_ ≤ _n_ . To see this fix _j_ ≤ _n_ and set _x_ := _Uej_ where as above _ej_ denotes the _j_ th unit vector in R _[n]_ . 

> **9** The entries _dij_ of _D_ satisfy _dij_ = 0 if _i_ /= _j_ . 

**382** A Appendix 

Then _U[T] x_ = _ej_ , hence 

**==> picture [222 x 18] intentionally omitted <==**

Because of _$j_ > 0 we may define _D_[1/2] as diagonal matrix with entries _$_[1/2] _j_ on its diagonal. Setting _A_ := _UD_[1/2] , because of ( _D_[1/2] ) _[T]_ = _D_[1/2] it follows that 

**==> picture [110 x 12] intentionally omitted <==**

Since |det( _A_ )|[2] = det( _A_ )det( _A[T]_ ) = det( _R_ ) > 0, the matrix _A_ is regular, and this completes the proof. ∎ 

**Remark A.4.3.** Note that representation (A.19) is **not** unique. Indeed, whenever _R_ = _A A[T]_ , then we also have _R_ = ( _AV_ )( _AV_ ) _[T]_ for any unitary matrix _V_ . 

## **A.5 Some Analytic Tools** 

The aim of this section is to present some special results of Calculus that play an important role in the book. Hereby we restrict ourselves to those topics that are maybe less known and that are not necessarily taught in a basic Calculus course. For a general introduction to Calculus, including those topics as convergence of power series, fundamental theorem of Calculus, mean-value theorem, and so on, we refer to the books [Spi08] and [Ste15]. 

We start with a result that is used in the proof of Poisson’s limit theorem 1.4.22. From Calculus it is well known that for _x_ ∈ R 

**==> picture [212 x 20] intentionally omitted <==**

The probably easiest proof of this fact is via the approach presented in [Spi08]. There the logarithm function is defined by ln _t_ = �1 _t s_ 1[d] _[s]_[,] _[ t]_[>][ 0. Hence, l’Hôpital’s rule implies] 

**==> picture [121 x 19] intentionally omitted <==**

From this eq. (A.21) easily follows by the continuity of the exponential function. The next proposition may be viewed as a slight generalization of eq. (A.21). 

**Proposition A.5.1.** _Let_ ( _xn_ ) _n_ ≥1 _be a sequence of real numbers with_ lim _n_ →∞ _xn_ = _x for some x_ ∈ R _. Then we get_ 

**==> picture [82 x 20] intentionally omitted <==**

**Proof:** Because of eq. (A.21) it suffices to verify that 

**==> picture [238 x 24] intentionally omitted <==**

**383** 

A Appendix 

Since the sequence ( _xn_ ) _n_ ≥1 is converging, it is bounded. Consequently, there is a _c_ > 0 such that for all _n_ ≥ 1, we have | _xn_ | ≤ _c_ . Of course, we may also assume | _x_ | ≤ _c_ . Fix for a moment _n_ ≥ 1 and set 

**==> picture [122 x 19] intentionally omitted <==**

The choice of _c_ > 0 yields | _a_ | ≤ 1 + _c_ / _n_ as well as | _b_ | ≤ 1 + _c_ / _n_ . Hence it follows 

**==> picture [245 x 61] intentionally omitted <==**

Here _C_ > 0 is some constant that exists since (1 + _c_ / _n_ ) _[n]_[–1] converges to e _[c]_ . By the definition of _a_ and _b_ , 

**==> picture [195 x 24] intentionally omitted <==**

Since _xn_ → _x_ , this immediately implies eq. (A.22) and proves the proposition. 

∎ 

Our next objective is to present some properties of power series and of the functions generated by them. Hereby we restrict ourselves to such assertions that we will use in this book. For further reading we refer to Part IV in [Spi08]. 

Let ( _ak_ ) _k_ ≥0 be a sequence of real numbers. Then its **radius of convergence** _r_ ∈ [0, ∞] is defined by 

**==> picture [80 x 31] intentionally omitted <==**

Hereby we let 1/0 := ∞ and 1/∞ := 0. If 0 < _r_ ≤∞ and | _x_ | < _r_ , then the infinite series 

**==> picture [206 x 27] intentionally omitted <==**

converges (even absolutely). Hence the function _f_ generated by eq. (A.23) is welldefined on its **region of convergence** { _x_ ∈ R : | _x_ | < _r_ }. We say that _f_ is represented as a **power series** on { _x_ ∈ R : | _x_ | < _r_ }. 

**384** A Appendix 

The function _f_ defined by eq. (A.23) is infinitely often differentiable on its region of convergence and 

**==> picture [308 x 61] intentionally omitted <==**

(compare [Spi08], §27, Thm. 6) 

The coefficients _n_ !� _n_ + _kk_ � _an_ + _k_ in the series representation of the _n_ th derivative _f_[(] _[n]_[)] possess the same radius of convergence as the original sequence ( _ak_ ) _k_ ≥0. This is easy to see for _n_ = 1. The general case then follows by induction. 

Furthermore, eq. (A.24) implies _an_ = _f_[(] _[n]_[)] (0)/ _n_ ! , which, in particular, tells us that given _f_ , the coefficients ( _ak_ ) _k_ ≥0 in representation (A.23) are unique. 

**Proposition A.5.2.** _If n_ ≥ 1 _and_ | _x_ | < 1 _then it follows_ 

**==> picture [220 x 28] intentionally omitted <==**

**Proof:** Using the formula to add a geometric series and applying �–1 _k_ � = (–1) _[k]_ yields for | _x_ | < 1 that 

**==> picture [135 x 28] intentionally omitted <==**

Consequently Proposition A.5.2 holds for _n_ = 1. 

Assume now we have proven the proposition for _n_ – 1, that is, if | _x_ | < 1, then 

**==> picture [113 x 28] intentionally omitted <==**

Differentiating this equality on the region { _x_ : | _x_ | < 1} implies 

**==> picture [287 x 28] intentionally omitted <==**

Direct calculations give 

**==> picture [256 x 51] intentionally omitted <==**

**385** 

A Appendix 

which together with eq. (A.26) leads to 

**==> picture [94 x 28] intentionally omitted <==**

This completes the proof of Proposition A.5.2. 

∎ 

The next proposition may be viewed as a counterpart to eq. (A.10) in the case of generalized binomial coefficients. 

**Proposition A.5.3.** _For k_ ≥ 0 _and m_ , _n_ ∈ N _,_ 

**==> picture [125 x 31] intentionally omitted <==**

**Proof:** The proof is similar to that of Proposition A.3.8. Using Proposition A.5.2 we represent the function (1 + _x_ )[–] _[n]_[–] _[m]_ as power series in two different ways. On the one hand for | _x_ | < 1 we have the representation 

**==> picture [232 x 28] intentionally omitted <==**

and on the other hand 

**==> picture [294 x 77] intentionally omitted <==**

As observed above the coefficients in a power series are uniquely determined. Thus, the coefficients in eqs. (A.27) and (A.28) have to coincide, which implies 

**==> picture [122 x 32] intentionally omitted <==**

as asserted. 

∎ 

Let _f_ : R _[n]_ → R be a function. How does one define the integral �R _[n][ f]_[(] _[x]_[) d] _[x]_[?][To] simplify the notation let us restrict ourselves to the case _n_ = 2. The main problems already become clear in this case and the obtained results easily extend to higher dimensions. 

**386** A Appendix 

The easiest way to introduce the integral of a function of two variables is as follows: 

**==> picture [162 x 36] intentionally omitted <==**

In order for this double integral to be well-defined we have to assume the existence of the inner integral for each fixed _x_ 1 ∈ R and then the existence of the integral of the function 

**==> picture [86 x 32] intentionally omitted <==**

Doing so the following question arises immediately: why do we not define the integral in reversed order, that is, first integrating via _x_ 1 and then with respect to _x_ 2? 

To see the difficulties that may appear let us consider the following example. 

**Example A.5.4.** The function _f_ : R[2] → R is defined as follows (Fig. A.1): If either _x_ 1 < 0 or _x_ 2 < 0 set _f_ ( _x_ 1, _x_ 2) = 0. If _x_ 1, _x_ 2 ≥ 0 define _f_ by 

**==> picture [158 x 47] intentionally omitted <==**

We immediately see that 

**==> picture [317 x 160] intentionally omitted <==**

**----- Start of picture text -----**<br>
∞ f ( x 1,  x 2) d x 2 = 0 for all  x 1 ∈ R , hence ∞⎡ ∞ f ( x 1,  x 2) d x 2⎤ d x 1 = 0 .<br>� � �<br>0 0 ⎣0 ⎦<br>4 0<br>–1<br>3<br>+1<br>2<br>0<br>1<br>0 1 2 3 4<br>**----- End of picture text -----**<br>


**Figure A.1:** The function _f_ . 

**387** 

A Appendix 

On the other side it follows 

**==> picture [283 x 52] intentionally omitted <==**

leading to 

**==> picture [242 x 35] intentionally omitted <==**

Example A.5.4 shows that neither the definition of the integral of functions of several variables nor the interchange of integrals are unproblematic. Fortunately, we have the following positive result (see [Dur10], Section 1.7, for more information). 

**Proposition A.5.5 (Fubini’s theorem).** _If f_ ( _x_ 1, _x_ 2) ≥ 0 _for all_ ( _x_ 1, _x_ 2) ∈ R[2] _, then one may interchange the order of integration. In other words,_ 

**==> picture [285 x 35] intentionally omitted <==**

_Hereby we do not exclude that one of the two, hence also the other, iterated integral is infinite._ 

_Furthermore, in the general case (f may attain also negative values) equality_ (A.29) _holds provided that one of the iterated integrals, for example,_ 

**==> picture [110 x 35] intentionally omitted <==**

_is finite. Due to the first part then we also have_ 

**==> picture [134 x 36] intentionally omitted <==**

Whenever a function _f_ on R[2] satisfies one of the two assumptions in Proposition A.5.5, then by 

**==> picture [268 x 36] intentionally omitted <==**

**388** A Appendix 

the integral of _f_ is well-defined. Given a subset _B_ ⊆ R[2] we set 

**==> picture [118 x 29] intentionally omitted <==**

provided the integral exists. Recall that 1 _B_ denotes the indicator function of _B_ introduced in eq. (3.20). 

For example, let _K_ 1 be the unit circle in R[2] , that is, _K_ 1 = {( _x_ 1, _x_ 2) : _x_ 1[2][+] _[ x]_ 2[2][≤][1}, then] it follows 

**==> picture [151 x 51] intentionally omitted <==**

Or, if _B_ = {( _x_ 1, _x_ 2, _x_ 3) ∈ R[3] : _x_ 1 ≤ _x_ 2 ≤ _x_ 3}, we have 

**==> picture [182 x 35] intentionally omitted <==**

**Remark A.5.6.** Proposition A.5.5 is also valid for infinite double series. Let _!ij_ be real numbers either satisfying _!ij_ ≥ 0 or[�][∞] _i_ =0 �∞ _j_ =0[|] _[!][ij]_[|][ < ∞][, then this implies] 

**==> picture [130 x 29] intentionally omitted <==**

Even more generally, if the sets _Ik_ ⊆ N[2] 0[,] _[ k]_[ ∈][N][0][, form a disjoint partition of][ N][2] 0[, then] 

**==> picture [86 x 30] intentionally omitted <==**

For example, if _Ik_ = {( _i_ , _j_ ) ∈ N[2] : _i_ + _j_ = _k_ }, then 

**==> picture [145 x 32] intentionally omitted <==**

## **Bibliography** 

- [Art64] Emil Artin. _The Gamma Function_ . Athena Series: Selected Topics in Mathematics, Holt, Rinehart and Winston, New York-Toronto-London, 1964. 

- [Axl15] Sheldon Axler. _Linear Algebra Done Right_ . Springer International Publishing, Cham Heidelberg, New York, Dordrecht, London, 3rd edition, 2015. 

- [Bil12] Patrick Billingsley. _Probability and Measure_ . John Wiley and Sons, Inc., Hoboken, 4th edition, 2012. 

- [CB02] George Casella and Roger L. Berger. _Statistical Inference_ . Duxburg Press, Pacific Grove, CA, 2nd edition, 2002. 

- [Mor16] Samuel G. Moreno. _A Short and Elementary Proof of the Basel Problem._ College Math. J. 47 (2016), 134–135. 

- [Coh13] Donald L. Cohn. _Measure Theory_ . Birkhäuser Advanced Texts. Birkhäuser, Springer, New York, 2nd edition, 2013. 

- [Dud02] Richard M. Dudley. _Real Analysis and Probability_ . Cambridge University Press, Cambridge, 2002. 

- [Dur10] Richard Durrett. _Probability: Theory and Examples_ . Cambridge University Press, New York, 4th edition, 2010. 

- [Fel68] William Feller. _An Introduction to Probability Theory and its Applications_ , volume 1. John Wiley and Sons, New York-London-Sydney, 1968. 

- [Fis11] Hans Fischer. _A History of the Central Limit Theorem_ . Ergebnisse der Mathematik und ihrer Grenzgebiete. Springer, New York, 2011. 

- [Gha05] Saeed Ghahramani. _Fundamentals of Probability_ . Pearson Education, Inc., Upper Saddle River, NJ, 3rd edition, 2005. 

- [GS01a] Geoffrey R. Grimmett and David R. Stirzacker. _One Thousand Exercises in Probability_ . Oxford University Press, Oxford, New York, 1st edition, 2001. 

- [GS01b] Geoffrey R. Grimmett and David R. Stirzacker. _Probability and Random Processes_ . Oxford University Press, Oxford, New York, 3rd edition, 2001. 

- [Kho07] Davar Khoshnevisan. _Probability_ . Graduate Studies in Mathematics, 80. American Mathematical Society, New York, 2007. 

- [Kol33] Andrey Nikolajewitsch Kolmogorov. _Grundbegriffe der Wahrscheinlichkeitsrechnung_ . Ergebnisse der Mathematik und ihrer Grenzgebiete. Julius Springer, Berlin, 1933. 

- [Lag13] Jeffrey C. Lagarias. _Euler’s Constant: Euler’s Work and Modern Developments._ Bull. Amer. Math. Soc. (N.S.) 50 (2013), 527–628. 

- [Pao06] Marc S. Paolella. _Fundamental Probability. A Computational Approach_ . John Wiley and Sons, Chichester, 2006. 

- [Ros14] Sheldon Ross. _A First Course in Probability_ . Pearson Education Limited, Essex, 9th edition, 2014. 

- [Spi08] Michael Spivak. _Calculus_ . Publish or Perish, Houston, TX, 4th edition, 2008. 

- [Ste15] James Stewart. _Calculus_ . Cengage Learning, Boston, 8th edition, 2015. 

## **Index** 

Absolute _n_ th moment – of a random variable 222 _!_ -significance test 312 – most powerful 312 

Banach’s matchbox problem 39 Bayes’ formula 92 Bernoulli trial 178 Bernstein polynomial 299 Berry-Esséen theorem 298 Bertrand paradox 84 B _!_ , _"_ , beta distribution 55 Beta distribution 55 Beta function 54 Bias – of an estimator 352 Binary fraction 157 Binomial coefficient 369 – generalized 372 Binomial distribution 23 Binomial theorem 371 _Bn_ , _p_ , binomial distribution 23 _B_[–] _n_ , _p_[, negative binomial distribution][37] Boole’s inequality 9 Borel _3_ -field – on R 5 – on R _[n]_ 65 Borel set – in R 5 – in R _[n]_ 65 Borel-Cantelli lemma 272 Box – _n_ -dimensional 64 Buffon’s needle test 70 

Cantor set 45 Cardinality of a set 365 Cartesian product 366 Cauchy distribution 57 Cauchy-Schwarz inequality 241 Central limit theorem 286 – for A-distributed random variables 295 – for binomial random variables 291 – for Poisson random variables 294 Chebyshev’s inequality 265 Chi-squared distribution 54 _7_[2] -distribution 54 

_7_[2] -tests 

– known expected value 331 – unknown expected value 332 Clopper-Pearson intervals 360 Complementary set 366 Completely normal numbers 283 Conditional distribution 90 Conditional probability 90 Confidence intervals 356 Confidence regions 356 Continuity correction – for normal approximation 288 Continuity of a probability measure – from above 9 – from below 9 Continuous random variable 110 Convergence – almost surely 278 – in distribution 284 – in probability 277 Convolution – of two functions 175 Convolution formula – continuous random variables 176 – N0-valued random variables 173 – Z-valued random variables 171 Coordinate mappings – of a random vector 119 Correlated random variables 239 Correlation coefficient 241 Coupon collector’s problem 221 Covariance – of two random variables 236 Covariance matrix – of a normal vector 258 – of a random vector 256 Critical region 308 Cumulative distribution function – of a probability measure 57 – of a random variable 114 De Morgan’s rules 366 Density – of a probability measure – multivariate 65 – univariate 42 

**392** Index 

Density function 

– of a probability measure 

– multivariate 64 

– univariate 40 – of a random variable 110 – of a random vector 128 Dependence of events 95 Dilemma – of hypothesis testing 311 Dirac measure 18 Discrete random variable 110 Disjoint sets 366 Distribution – of a random variable 109 – of a random vector 121 Distribution assumption 302 Distribution density – of a random variable 110 – of a random vector 128 Distribution function – of a probability measure 57 – of a random variable 114 Drawing with replacement – no order 374 – with order 374 Drawing without replacement – no order 375 – with order 374 

_E+_ , exponential distribution 51 Elementary event 2 _E+_ , _n_ , Erlang distribution 52 Erlang distribution 52 Error – of the first kind 309 – of the second kind 309 Error function – Gaussian 59 Estimator 338 – efficient 355 – maximum likelihood 341 – unbiased 347 – uniformly best 353 Euclidean distance – in R _[n]_ 379 Euler’s constant 222 Event 2 – certain 2 – impossible 2 

Expected value 

– of continuous random variables 210 – of discrete random variables 202 – of non-negative random variables 

– continuous case 209 

– discrete case 201 – of random vectors 256 Exponential distribution 51 

Factorial 368 _F_ -distribution 195 Finite additivity 6 Fisher information 354 Fisher’s – lemma 320 – theorem 321 Fisher-Snecedor distribution 195 Frequency – absolute 6 – relative 6 _F_ -tests 336 Fubini’s theorem 387 Function – absolutely integrable 209 – integrable 209 

A _!_ , _"_ , gamma distribution 51 Gamma function 48 Gauss test – one-sided 326 – two-sided 328 Gaussian error function 59 Gaussian I-function 58 Generalized binomial coefficient 372 Generated _3_ -field 4 Generating function – of a non-negative random variable 247 – of an N0-valued random variable 196 Geometric distribution 34 _Gp_ , geometric distribution 34 

Histogram correction – for normal approximation 288 _HN_ , _M_ , _n_ , hypergeometric distribution 31 Hypergeometric distribution 31 Hypothesis – alternative 308 – null 308 Hypothesis test 308 

**393** 

Index 

Identically distributed 109 Inclusion-exclusion formula 80 Independence – of _n_ events 98 – of infinitely many events 272 – of two events 95 Independent random variables 131 – continuous case 138 – discrete case 134 – infinitely many 161 Independent repetition – of an experiment 303 Indicator function – of a set 136 Inequality – Boole’s 9 – Cauchy-Schwarz 241 – Chebyshev’s 265 Initial model – of a statistical experiment 303 Interval estimator 356 

Joint density – of _n_ random variables 128 Joint distribution – of _n_ random variables 121 

Laplace distribution 19 Law – of multiplication 87 – of total probability 90 Lemma – Borel-Cantelli 272 – Fisher’s 320 Likelihood function – continuous case 339 – discrete case 339 Log-likelihood function 341 Lower limit – of events 270 

Marginal distributions – of a random vector 122 – continuous case 129 – discrete case 124 Matchbox problem 39 Matrix – identity matrix 381 – inverse 381 – invertible 379 – non-singular 379 

– orthogonal 381 – positive definite 380 – regular 379 – symmetric 380 – unitary 381 Maximum likelihood estimator 341 Measurable function 149 Median – of a random variable 212 MLE 341 Moments – of a random variable 222 Monte Carlo method 280 Monty Hall problem 81 Multinomial – coefficient 376 – random vector 127 – theorem 378 Multinomial distribution 25 

N, natural numbers 365 N0, natural numbers with zero 365 Needle test 70 Negative binomial distribution 37 Negatively correlated 242 N ( _,_ , _R_ ), normal distribution – multivariate 254 N ( _,_ , _3_[2] ), normal distribution – univariate 47 Normal distribution – multivariate 254 – univariate 47 Normal numbers 282 

Occurrence – of an event 2 Occurrence of events – finally always 271 – infinitely often 271 Order statistics 142 Pairwise independence 97 Paradox – of Bertrand 84 – of Chevalier de Méré 81 Parameter set 305 Pascal’s triangle 370 Permutation 367 Point estimator 338 Point measure 18 Pois _+_ , Poisson distribution 28 

**394** Index 

Poisson distribution 28 Poisson’s limit theorem 28 Positively correlated 242 Power function – of a test 310 Power series 383 Powerset 365 Preimage 367 Principal axis transformation 381 Probabilities 

– _a posteriori_ 92 – _a priori_ 92 Probability density function – multivariate 64 – univariate 40 Probability distribution 7 – of a random variable 109 

– continuous case 113 

– discrete case 111 – of a random vector 121 Probability mass function 111 Probability measure 7 – continuous 

– multivariate 65 

– univariate 42 – discrete 17 Probability space 8 Product _3_ -field 72 Product measure 73 

– of continuous probabilities 76 – of discrete probabilities 74 Pseudo-inverse – of a distribution function 167 

Q, rational numbers 365 Quantile – _7n_[2][-distribution][324] – _Fm_ , _n_ -distribution 325 – standard normal distribution 323 

– _tn_ -distribution 325 

R, real numbers 365 Radius of convergence 383 Raisins in dough 179 Random experiment 1 Random real number 106 Random variable 106 – continuous 110 – discrete 110 – real-valued 106 

– singularly continuous 114 – vector valued 119 Random variables – identically distributed 109 – independent 131 Random vector 119 – multinomial distributed 127 – N ( _,_ , _R_ )-distributed 253 – normally distributed 250 – standard normally distributed 249 Random walk – (next neighbor) on Z 152 Randomized test 309 Reduction – of the sample space 88 Region – of acceptance 308 – of rejection 308 Region of convergence 383 Risk function – of an estimator 351 R _[n]_ , _n_ -dimensional Euclidian space 365 Round-off errors 290 

Sample – random 302 Sample mean 320 Sample space 1 Sample variance – biased 320 – unbiased 320 Scalar product – of two vectors 379 Sequence – absolutely summable 201 – summable 201 Set difference 366 _3_ -additivity 7 _3_ -field 3 – generated 4 Significance level 312 Significance test 312 – for a binomial population – one-sided 317 – two-sided 315 – for a hypergeometric population – one-sided 313 – two-sided 364 

Index **395** 

Simulation – of a random variable – continuous case 166 – discrete case 164 Standard normal distribution – multivariate 79, 255 – univariate 48 Statistical model – non-parametric 302 – parametric 305 Stirling’s formula – for _n_ -factorial 50 – for the A-function 50 Strong law of large numbers 278 Student’s _t_ -distribution 193 Success probability 24 Symmetric difference 366 Systematic error – of an estimator 352 

_t_ -distribution 193 _t_ -test – one-sided 329 – two-sided 329 Theorem – Berry-Esséen 298 – binomial 371 – De Moivre-Laplace 291 – Fisher’s 321 – Fubini’s 387 – multinomial 378 

– Poisson’s limit 28 

– Rao-Cramér-Frechet 355 

3 _3_ -rule 156 Tossing a coin – infinitely often 161 Two-sample _t_ -tests 334 Two-sample _Z_ -tests 332 Type I error 309 Type II error 309 

Unbiased estimator 347 Uncorrelated random variables 239 Uniform distribution – on a finite set 19 – on a set in R _[n]_ 68 – on an interval 44 Uniformly best estimator 353 Upper limit – of events 270 

Vandermonde’s identity 371 Variance – of a random variable 227 Volume – _n_ -dimensional 66 

Weak law of large numbers 277 

Z, integers 365 _Z_ -test – one-sided 326 

- two-sided 328 

